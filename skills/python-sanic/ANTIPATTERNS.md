# Sanic Anti-Patterns

---

## Contract & Generation

### ❌ Changing the spec to match the code

```python
# BAD — handler returns a field that isn't in the spec
return sanic.json({"id": order.id, "internal_ref": order._ref}, status=200)
```

The spec is the source of truth. If the response needs a new field, update
the spec first, regenerate, then implement. Never add fields to responses
that aren't defined in the spec — clients depend on the schema contract.

---

### ❌ Editing generated files

```python
# BAD — hand-editing schemas.py or *_blueprint.py
# schemas.py
class OrderResponse(BaseModel):
    id: str
    status: str
    my_extra_field: str   # ← added by hand, will be lost on next regeneration
```

Generated files are overwritten on every regeneration. Any manual edit is
silently destroyed. If the generated output is wrong, fix the spec or the
generator config — never the output.

---

### ❌ Code-first instead of contract-first

```python
# BAD — writing the handler, then retrofitting the spec
async def _create_order(self, request):
    # ... implemented first
    # spec updated later to match (or never)
```

The spec drives the interface. When spec and implementation diverge, clients
break silently. Write spec → generate → implement, always in that order.

---

## Handlers

### ❌ Skipping `get_auth_context`

```python
# BAD — no auth context extracted
async def _get_order(self, request: sanic.Request, id_: str) -> sanic.response.HTTPResponse:
    order = await self.ctx.order_service.get(order_id=id_)
    return sanic.json(order.model_dump(), status=200)
```

Every handler must call `get_auth_context(request)` first, pass it to every
service call, and check ownership where relevant.

---

### ❌ Business logic in handlers

```python
# BAD — handler is computing things the service should own
async def _create_order(self, request: sanic.Request) -> sanic.response.HTTPResponse:
    auth_context = get_auth_context(request)
    body = CreateOrderRequest.model_validate(request.json)

    # Discount logic does not belong here
    price = body.quantity * body.unit_price
    if body.quantity > 10:
        price *= 0.9
    if auth_context.is_premium:
        price *= 0.95

    order = await self.ctx.order_service.create(
        auth_context=auth_context,
        price=price,
        ...
    )
```

Handlers are adapters. Pricing rules, eligibility checks, and domain
decisions belong in the service layer. The handler's job is:
auth → parse → delegate → map → serialise.

---

### ❌ Unguarded service calls

```python
# BAD — service exception escapes the handler
async def _approve_order(self, request, id_):
    auth_context = get_auth_context(request)
    await self.ctx.order_service.approve(order_id=id_)   # raises on not found
    return sanic.json({}, status=200)
```

```python
# GOOD
async with handle_service_exceptions(logger):
    await self.ctx.order_service.approve(
        auth_context=auth_context,
        order_id=id_,
    )
```

---

### ❌ Returning domain objects directly

```python
# BAD — domain object serialised without mapping
async def _get_order(self, request, id_):
    auth_context = get_auth_context(request)
    order = await self.ctx.order_service.get(auth_context, id_)
    return sanic.json(order.__dict__, status=200)   # leaks internal structure
```

```python
# GOOD — map first, then serialise
presentation = OrderMapper.to_presentation(order)
return sanic.json(presentation.model_dump(mode="json"), status=200)
```

Domain models are internal. Presentation DTOs are the contract.
`model_dump(mode="json")` — not `__dict__`, not `model_dump()` without `mode`.

---

### ❌ Handling authentication in the handler

```python
# BAD — handler re-implementing auth logic
async def _get_order(self, request, id_):
    token = request.headers.get("Authorization", "").removeprefix("Bearer ")
    if not validate_token(token):
        return sanic.json({}, status=401)
```

Authentication is handled upstream (middleware or the generated base).
`get_auth_context(request)` extracts an already-validated context.
Handlers return 403 for authorisation failures — never 401.

---

### ❌ Storing mutable state on `self`

```python
# BAD — mutable state on the blueprint instance (shared across requests)
class OrdersApi(OrdersBlueprint):
    def __init__(self, ...):
        super().__init__(...)
        self.current_request_id = None   # shared across concurrent requests!

    async def _get_order(self, request, id_):
        self.current_request_id = request.id  # race condition
```

Blueprint instances are singletons. `self.ctx.*` is for services injected
at startup. Per-request state lives on `request` only.

---

## Mapper

### ❌ Mapping logic inside the handler

```python
# BAD — handler manually constructs the presentation
async def _list_orders(self, request):
    auth_context = get_auth_context(request)
    orders = await self.ctx.order_service.list(auth_context)
    return sanic.json(
        [{"id": str(o.id), "status": o.status, "total": o.total_cents} for o in orders],
        status=200,
    )
```

When the response schema changes, every handler that maps manually must be
found and updated. Centralise in a mapper — one place to update.

---

### ❌ `model_dump()` without `mode="json"`

```python
# BAD — datetime, UUID, Enum won't serialise correctly
return sanic.json(presentation.model_dump(), status=200)

# GOOD
return sanic.json(presentation.model_dump(mode="json"), status=200)
```

---

## App Wiring

### ❌ Instantiating services inside handlers

```python
# BAD — new service instance per request
async def _list_orders(self, request):
    auth_context = get_auth_context(request)
    service = OrderService(PostgresOrderRepository(get_db_connection()))
    orders = await service.list(auth_context)
```

Services are instantiated once at startup and injected into the blueprint
constructor. Handlers access them via `self.ctx.*`.

---

### ❌ Registering blueprints outside `before_server_start`

```python
# BAD — blueprint registered at module level; services not yet available
app = sanic.Sanic("myservice")
orders_bp = OrdersApi(
    name="orders",
    order_service=OrderService(PostgresOrderRepository(...)),  # DB not ready
)
app.blueprint(orders_bp)
```

Use `before_server_start` as the composition root — it runs after the event
loop is ready and connections can be established.
