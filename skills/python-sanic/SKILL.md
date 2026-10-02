---
name: python-sanic
description: >
  Sanic-specific patterns for contract-first async Python services. Use this
  skill for any task involving Sanic — blueprints, handlers, middleware, app
  wiring, or testing. Use it when someone mentions Sanic, blueprints, OpenAPI
  spec generation, datamodel-code-generator, the internal blueprint stub
  generator, get_auth_context, handle_service_exceptions, or mapper patterns.
  Use it when implementing generated blueprint stubs, adding new routes to an
  existing blueprint, or wiring a new service into a blueprint. Always active
  alongside senior-pythonista and python-hexagonal — never in isolation.
---

# python-sanic

Sanic is our primary async service framework. All services start from an
OpenAPI spec. Two code generators produce scaffolding — engineers implement
the scaffolding, never fight it.

Assumes: `senior-pythonista` and `python-hexagonal` are active. Ports, adapters,
and the composition root come from there; this skill covers the Sanic edge only.

---

## The Contract-First Workflow

The OpenAPI spec is the **source of truth**. Code is derived from it, never
the other way around. The spec lives in the repository alongside the service.

```
openapi.yaml                         ← source of truth, authored by hand
    │
    ├── datamodel-code-generator ──► schemas.py        (read-only, committed)
    │
    └── internal blueprint CLI ────► blueprints/xxx_blueprint.py  (read-only, committed)
                                          │
                                          └── engineer implements ──► blueprints/xxx_api.py
```

### Step 1 — Author or update the spec

OpenAPI 3.0 (not 3.1 — tooling support). The spec defines every request body,
response schema, path parameter, and status code. Nothing exists in code
that isn't in the spec first.

### Step 2 — Generate schemas

```bash
datamodel-codegen \
  --input openapi.yaml \
  --input-file-type openapi \
  --output schemas.py \
  --use-annotated \
  --field-constraints
```

`schemas.py` is **read-only**. Never edit it by hand. Regenerate when the
spec changes. Commit the generated file — it is part of the codebase.

### Step 3 — Generate blueprint stub

```bash
# Internal CLI — exact flags vary by project, check project README
tessl-gen blueprint openapi.yaml --out blueprints/orders_blueprint.py
```

The generated file is also **read-only**. It contains the base class with
route registration. Never edit it by hand.

### Step 4 — Implement the blueprint

Create an implementation class that inherits from the generated base.
This is the file engineers write and own.

When the spec changes: regenerate steps 2 and 3, then update the
implementation class to match any new or changed handler signatures.

---

## Blueprint Architecture

The generated base class wires routes to handler methods. The implementation
class injects services and implements the handlers.

```python
# blueprints/orders_api.py  ← engineer writes this

import typing
import logging
import sanic
import sanic.response

from myservice.blueprints.orders_blueprint import OrdersBlueprint  # generated
from myservice.schemas import CreateOrderRequest, OrderResponse     # generated
from myservice.domain.services import OrderService, InventoryService
from myservice.infrastructure.auth import get_auth_context
from myservice.infrastructure.exceptions import handle_service_exceptions
from myservice.mappers import OrderMapper

logger = logging.getLogger(__name__)


class OrdersApi(OrdersBlueprint):
    def __init__(
        self,
        name: str,
        order_service: OrderService,
        inventory_service: InventoryService,
        **kwargs: typing.Any,
    ) -> None:
        super().__init__(name=name, **kwargs)
        self.ctx.order_service = order_service
        self.ctx.inventory_service = inventory_service
```

---

## Handler Pattern

Every handler follows the same structure. Do not deviate from it.

```python
    async def _list_orders(self, request: sanic.Request) -> sanic.response.HTTPResponse:
        # 1. Auth — always first, always
        auth_context = get_auth_context(request)

        # 2. Service calls — wrapped in handle_service_exceptions
        async with handle_service_exceptions(logger):
            orders = await self.ctx.order_service.list_for_customer(
                auth_context=auth_context,
                customer_id=auth_context.user_id,
            )

        # 3. Map domain → presentation
        presentations = [OrderMapper.to_presentation(o) for o in orders]

        # 4. Serialise and return
        return sanic.json(
            [p.model_dump(mode="json") for p in presentations],
            status=200,
        )

    async def _get_order(self, request: sanic.Request, id_: str) -> sanic.response.HTTPResponse:
        auth_context = get_auth_context(request)

        async with handle_service_exceptions(logger):
            order = await self.ctx.order_service.get(
                auth_context=auth_context,
                order_id=id_,
            )

        # Authorisation check after retrieval
        if order.customer_id != auth_context.user_id:
            logger.warning("User %s not authorised for order %s", auth_context.user_id, id_)
            return sanic.json({}, status=403)

        return sanic.json(OrderMapper.to_presentation(order).model_dump(mode="json"), status=200)

    async def _create_order(self, request: sanic.Request) -> sanic.response.HTTPResponse:
        auth_context = get_auth_context(request)

        # Request body is already validated by generated middleware —
        # access via request.json or cast to generated schema
        body = CreateOrderRequest.model_validate(request.json)

        async with handle_service_exceptions(logger):
            order = await self.ctx.order_service.create(
                auth_context=auth_context,
                customer_id=auth_context.user_id,
                sku=body.sku,
                quantity=body.quantity,
            )

        return sanic.json(OrderMapper.to_presentation(order).model_dump(mode="json"), status=201)
```

---

## Auth Pattern

`get_auth_context(request)` is **always the first line** of every handler,
no exceptions. It extracts and validates the caller's identity.

Auth failure before resource retrieval — 403, empty body, log a warning:

```python
auth_context = get_auth_context(request)
entity = await self.ctx.service.get_by_user(auth_context.user_id)
if not entity:
    logger.warning("Entity not found for user: %s", auth_context.user_id)
    return sanic.json({}, status=403)
```

Authorisation check after retrieval (ownership) — same pattern:

```python
if resource.owner_id != auth_context.user_id:
    logger.warning("User %s not authorised for resource %s", auth_context.user_id, resource_id)
    return sanic.json({}, status=403)
```

Never return 401 from a handler — authentication is handled upstream.
403 means authenticated but not permitted.

---

## Exception Handling

`handle_service_exceptions(logger)` is an async context manager that catches
domain exceptions from the service layer and converts them to HTTP responses.
Always wrap service calls with it:

```python
async with handle_service_exceptions(logger):
    result = await self.ctx.service.do_something(...)
```

If a service call can legitimately return nothing (not an error), do NOT
wrap it — check the return value explicitly:

```python
# Not an error path — don't use handle_service_exceptions
order = await self.ctx.order_service.find(order_id)
if order is None:
    return sanic.json({"error": "not found"}, status=404)
```

---

## Mapper Pattern

Domain objects never leave the service layer as-is. Map them to presentation
DTOs before serialising. Mappers are stateless classes with class methods:

```python
# mappers/order_mapper.py
from myservice.domain.models import Order
from myservice.schemas import OrderResponse  # generated


class OrderMapper:
    @classmethod
    def to_presentation(cls, order: Order) -> OrderResponse:
        return OrderResponse(
            id=str(order.id),
            customer_id=str(order.customer_id),
            status=order.status,
            total_cents=order.total_cents,
            created_at=order.created_at,
        )
```

Serialise with `model_dump(mode="json")` — this handles datetime, UUID,
and Enum serialisation correctly:

```python
return sanic.json(presentation.model_dump(mode="json"), status=200)

# Lists
return sanic.json([p.model_dump(mode="json") for p in presentations], status=200)
```

---

## App Wiring

Services are instantiated at startup and injected into blueprints.
Use `before_server_start` as the composition root:

```python
# app.py
import sanic
from myservice.blueprints.orders_api import OrdersApi
from myservice.infrastructure.db import create_pool
from myservice.infrastructure.db.repositories import PostgresOrderRepository
from myservice.domain.services import OrderService, InventoryService


def create_app() -> sanic.Sanic:
    app = sanic.Sanic("myservice")

    @app.before_server_start
    async def setup(app: sanic.Sanic, loop) -> None:
        pool = await create_pool(app.config.DATABASE_URL)
        order_repo = PostgresOrderRepository(pool)
        inventory_repo = PostgresInventoryRepository(pool)

        orders_bp = OrdersApi(
            name="orders",
            order_service=OrderService(order_repo),
            inventory_service=InventoryService(inventory_repo),
        )
        app.blueprint(orders_bp)

    @app.after_server_stop
    async def teardown(app: sanic.Sanic, loop) -> None:
        await app.ctx.pool.close()

    return app
```

---

## What Engineers Do vs What Is Generated

| File | Owner | Edit? |
|---|---|---|
| `openapi.yaml` | Engineer | Yes — source of truth |
| `schemas.py` | `datamodel-code-generator` | Never |
| `blueprints/xxx_blueprint.py` | Internal CLI | Never |
| `blueprints/xxx_api.py` | Engineer | Yes — implement handlers |
| `mappers/xxx_mapper.py` | Engineer | Yes |
| `domain/services.py` | Engineer | Yes |

---

## Checklist

- [ ] Spec updated before any code change to request/response shape
- [ ] Schemas regenerated after spec change
- [ ] Blueprint base regenerated after spec change
- [ ] `get_auth_context(request)` is the first line of every handler
- [ ] All service calls wrapped in `handle_service_exceptions(logger)`
- [ ] Domain objects mapped via `XxxMapper.to_presentation()` before response
- [ ] Response serialised with `model_dump(mode="json")`
- [ ] Generated files (`schemas.py`, `*_blueprint.py`) not edited by hand
- [ ] `ruff check` and `ty check` pass

---

## References

| File | Load when… |
|---|---|
| [PATTERNS.md](./PATTERNS.md) | App wiring, middleware, listeners, config, error handler setup |
| [ANTIPATTERNS.md](./ANTIPATTERNS.md) | Reviewing Sanic code or diagnosing handler bloat |
| [TESTING.md](./TESTING.md) | Testing handlers and services in Sanic |
| [EXAMPLE.md](./EXAMPLE.md) | Complete worked blueprint implementation |
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | Handler skeleton, mapper skeleton, wiring snippets |
