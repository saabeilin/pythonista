# FastAPI Anti-Patterns

Most of these are Sanic reflexes or generic FastAPI habits that quietly erode
the two separations this skill exists to protect: domain wiring vs. framework
DI, and controllers vs. domain logic.

---

## Composition & DI

### ❌ Building domain objects inside `Depends`

```python
# BAD — Depends is constructing the graph per request
def get_order_service(request: Request) -> OrderService:
    pool = request.app.state.pool
    return OrderService(PostgresOrderRepository(pool))   # rebuilt every call
```

`Depends` adapters hand out what the composition root already built. Rebuilding
services per request re-creates repositories, defeats connection reuse, and
scatters wiring that should live in one `Container`.

```python
# GOOD
def get_order_service(request: Request) -> OrderService:
    return request.app.state.container.order_service
```

---

### ❌ Reaching for a DI framework

```python
# BAD — declaring the graph in a container library's DSL
class Container(containers.DeclarativeContainer):
    order_service = providers.Factory(OrderService, ...)
```

Our composition root is plain Python assembled in `lifespan`. A DI library adds
a dependency, leaks `Provide[...]`/`@inject` into controller signatures, and
hides the graph behind a DSL. Hand-wiring is explicit and greppable.

---

### ❌ `Depends(get_order_service)` inside a class controller

```python
# BAD — class controller re-fetching a service it already owns
class OrdersController(BaseOrdersController):
    async def list_orders(
        self,
        auth: AuthContext = Depends(get_auth_context),
        service: OrderService = Depends(get_order_service),   # wrong layer
    ):
        ...
```

On the class path the service is constructor-injected once and lives on
`self._order_service`. `Depends` is for per-request values only.

---

### ❌ Wiring in a startup hook (`@app.on_event` or `lifespan`)

```python
# BAD — deprecated hook, and wiring done in a startup event at all
@app.on_event("startup")
async def startup():
    app.state.container = await build_the_whole_graph()
    app.include_router(OrdersController(...).router)   # routes mounted late
```

Two problems. First, `@app.on_event` is deprecated. Second, and deeper: wiring
is pure construction — it belongs in `create_app()`, synchronously. Building the
container or mounting routers inside a startup hook defers `app.routes` and
`/openapi.json`, and forces tests through a startup they do not need.

```python
# GOOD — synchronous wiring in create_app; lifespan (if any) is teardown-only
def create_app(settings=None) -> FastAPI:
    container = build_container(settings or Settings())
    app = FastAPI(lifespan=_resource_lifespan(container))  # omit if resource-free
    app.state.container = container
    app.include_router(OrdersController(container.order_service).router)
    return app
```

Attach a `lifespan` only when the container owns resources to release, and let
it do nothing but call `container.aclose()`.

---

## Contract & Generation

### ❌ Code-first: writing routes, letting FastAPI emit the spec

```python
# BAD — the endpoint is the source of truth, spec is an afterthought
@router.get("/orders")
async def list_orders(): ...
# openapi.json is now whatever the code happens to produce
```

FastAPI makes code-first easy, which is exactly the trap. For contract-first
services the hand-authored `openapi.yaml` is the source of truth; DTOs and the
controller base are generated from it. Change the spec, regenerate, implement.

---

### ❌ Editing generated files

```python
# BAD — hand-editing dtos.py or *_controller_base.py
class OrderResponse(BaseModel):
    id: str
    internal_ref: str      # added by hand; lost on next regeneration
```

Generated files are overwritten on regeneration. Fix the spec or the generator
config, never the output.

---

## Controllers

### ❌ Business logic in the controller

```python
# BAD — pricing policy in an adapter
async def create_order(self, body: CreateOrderRequest, auth=Depends(get_auth_context)):
    price = body.quantity * body.unit_price
    if body.quantity > 10:
        price *= 0.9                      # domain rule in the wrong place
    order = await self._order_service.create(auth.user_id, price=price)
    return OrderMapper.to_dto(order)
```

Controllers are adapters: receive → delegate → map. Discounts, eligibility, and
ownership are domain rules. Pass the request through and let the service decide.

---

### ❌ Try/except around service calls

```python
# BAD — porting Sanic's per-call wrapping
async def get_order(self, order_id: str, auth=Depends(get_auth_context)):
    try:
        order = await self._order_service.get(auth.user_id, order_id)
    except NotFoundError:
        raise HTTPException(status_code=404)
    return OrderMapper.to_dto(order)
```

Let domain exceptions propagate. App-level handlers map them once. Inline
try/except duplicates the status map across every handler and drifts.

---

### ❌ Ownership checks and 403 in the controller

```python
# BAD — authorization policy inline, returning 403 by hand
order = await self._order_service.get_raw(order_id)
if order.customer_id != auth.user_id:
    return JSONResponse(status_code=403, content={})
```

Authorization is a domain decision. The service raises `ForbiddenError`; the
exception handler produces the 403 and logs the warning in one place.

---

### ❌ Returning 401

```python
# BAD
raise HTTPException(status_code=401)
```

Authentication is `get_auth_context` (missing/invalid token → 403 there).
A controller that has run past its auth dependency is authenticated; an access
failure is 403, never 401.

---

### ❌ Manual `model_dump` in the controller

```python
# BAD — bypassing response_model
return JSONResponse(content=OrderMapper.to_dto(order).model_dump(mode="json"))
```

Return the DTO and set `response_model` on the route. FastAPI serialises it and
enforces the contract. Manual dumping loses the undeclared-field guarantee and
reintroduces the Sanic ceremony FastAPI removes.

---

### ❌ Returning the domain object directly

```python
# BAD — response_model may hide it, but the intent is wrong
async def get_order(self, order_id: str, auth=Depends(get_auth_context)) -> OrderResponse:
    return await self._order_service.get(auth.user_id, order_id)   # a domain Order
```

Map first. Even when `response_model` coerces it, returning domain objects
couples the wire format to internal models and skips the mapper's single point
of change.

---

## State

### ❌ Mutable per-request state on the controller instance

```python
# BAD — controllers are singletons; this races across requests
class OrdersController(BaseOrdersController):
    def __init__(self, order_service):
        super().__init__()
        self._order_service = order_service
        self._current_user = None          # shared across concurrent requests

    async def list_orders(self, auth=Depends(get_auth_context)):
        self._current_user = auth.user_id  # race
```

One controller instance serves every request. `self` holds injected services
only. Per-request values come from the `auth` dependency / `request.state`.
</content>
