---
name: python-fastapi
description: >
  FastAPI-specific patterns for contract-first async Python services with a
  clean domain boundary. Use this skill for any task involving FastAPI —
  routers, controllers, Depends, lifespan, app wiring, composition roots, or
  testing. Use it whenever someone mentions FastAPI, APIRouter, Depends,
  dependency injection, a composition root, lifespan/on_event startup,
  contract-first or OpenAPI-driven code generation, DTOs generated from a
  spec, separating controllers from domain logic, or app-level exception
  handlers. Use it when implementing generated controller stubs, wiring a new
  service through the composition root, or deciding between constructor
  injection and FastAPI Depends. Prefer this skill over generic FastAPI habits
  even when the user does not say "contract-first" — most of our FastAPI
  services follow this architecture. Always active alongside senior-pythonista
  and python-hexagonal — never in isolation.
---

# python-fastapi

FastAPI is our async service framework when the team wants first-class
OpenAPI docs, `Depends`-based composition, and Pydantic-native request/response
handling. Like Sanic, our FastAPI services are **contract-first**: the OpenAPI
spec is authored by hand, and DTOs plus controller stubs are generated from it.

FastAPI's defaults pull toward *code-first* (write functions, let FastAPI emit
the spec) and toward putting wiring inside `Depends`. This skill deliberately
inverts both: the **spec is the source of truth**, and domain wiring lives in a
**hand-rolled composition root**, not in framework DI. `Depends` is used only
for per-request concerns.

Assumes: `senior-pythonista` and `python-hexagonal` are active. Ports, adapters,
and the composition root come from there; this skill covers how they attach to
FastAPI's lifespan and `Depends`.

If you know Sanic in this codebase, read [SANIC_DIFF.md](./SANIC_DIFF.md) first —
it is a one-page map of what changes and, crucially, *why* each thing is
idiomatic FastAPI rather than a port of Sanic habits.

---

## The Two Ideas That Matter Most

Everything in this skill serves two separations. Hold these in your head and
most decisions answer themselves:

1. **Domain wiring vs. framework DI.** The object graph (services → repos →
   pool) is assembled once, by hand, in a *composition root*. FastAPI's
   `Depends` never constructs domain objects — it only hands out things the
   composition root already built, plus genuinely per-request values (auth,
   a unit of work).

2. **Controllers vs. domain logic.** A controller is an adapter: it receives a
   validated request, delegates to a domain service, and maps the result to a
   DTO. No business rules, no pricing math, no ownership policy inline. Those
   live in the domain, and the domain signals problems by *raising* — the app
   translates exceptions to HTTP centrally.

---

## The Contract-First Workflow

The OpenAPI spec is the **source of truth**. Code is derived from it, never the
reverse. The spec lives in the repo alongside the service.

```
openapi.yaml                          ← source of truth, authored by hand
    │
    ├── external DTO generator ──────► dtos.py                       (read-only, committed)
    │
    └── external controller generator ─► controllers/xxx_controller_base.py  (read-only, committed)
                                              │
                                              └── engineer implements ─► controllers/xxx_controller.py
```

The exact generators and flags vary by project — check the project README.
Conceptually there are two: one that turns schemas into Pydantic DTOs, and one
that turns paths into a controller base class. Both outputs are **read-only and
committed**. When the spec changes, regenerate both, then update the
implementation subclass to match any changed signatures.

> **Not using codegen?** For small services or endpoints with no contract, the
> idiomatic FastAPI form is function controllers with `Depends`-injected
> services — see [PATTERNS.md](./PATTERNS.md) ("Function Controllers"). The
> rule of thumb: **codegen present ⇒ class controller + constructor injection;
> hand-written ⇒ function controller + Depends.** Both still source services
> from the one composition root.

---

## Controller Architecture (codegen path)

FastAPI has no native class-based routing, so the **generated base class builds
its own `APIRouter`** and binds each route to one of its methods. The engineer
subclass takes domain services through its constructor and implements the
methods. The composition root instantiates the subclass and mounts its router.

### Generated base — read-only

```python
# controllers/orders_controller_base.py  ← generated, DO NOT EDIT
from fastapi import APIRouter, Depends
from myservice.dtos import CreateOrderRequest, OrderResponse
from myservice.infrastructure.auth import AuthContext, get_auth_context


class BaseOrdersController:
    def __init__(self) -> None:
        self.router = APIRouter(prefix="/orders", tags=["orders"])
        self.router.add_api_route(
            "", self.list_orders, methods=["GET"],
            response_model=list[OrderResponse],
        )
        self.router.add_api_route(
            "/{order_id}", self.get_order, methods=["GET"],
            response_model=OrderResponse,
        )
        self.router.add_api_route(
            "", self.create_order, methods=["POST"],
            response_model=OrderResponse, status_code=201,
        )

    async def list_orders(
        self, auth: AuthContext = Depends(get_auth_context),
    ) -> list[OrderResponse]:
        raise NotImplementedError

    async def get_order(
        self, order_id: str, auth: AuthContext = Depends(get_auth_context),
    ) -> OrderResponse:
        raise NotImplementedError

    async def create_order(
        self, body: CreateOrderRequest, auth: AuthContext = Depends(get_auth_context),
    ) -> OrderResponse:
        raise NotImplementedError
```

`add_api_route` on a **bound method** works because FastAPI reads the method's
signature with `self` already bound — it sees only `order_id`, `body`, `auth`.
That is why request bodies, path params, and `Depends` all just work on
instance methods.

### Engineer implementation — you write this

```python
# controllers/orders_controller.py  ← engineer writes this
import logging
from fastapi import Depends
from myservice.controllers.orders_controller_base import BaseOrdersController
from myservice.domain.services import OrderService
from myservice.dtos import CreateOrderRequest, OrderResponse
from myservice.infrastructure.auth import AuthContext, get_auth_context
from myservice.mappers.order_mapper import OrderMapper

logger = logging.getLogger(__name__)


class OrdersController(BaseOrdersController):
    def __init__(self, order_service: OrderService) -> None:
        super().__init__()               # base builds self.router
        self._order_service = order_service   # constructor-injected once

    async def list_orders(
        self, auth: AuthContext = Depends(get_auth_context),
    ) -> list[OrderResponse]:
        orders = await self._order_service.list_for_user(auth.user_id)
        return [OrderMapper.to_dto(o) for o in orders]

    async def get_order(
        self, order_id: str, auth: AuthContext = Depends(get_auth_context),
    ) -> OrderResponse:
        order = await self._order_service.get(auth.user_id, order_id)
        return OrderMapper.to_dto(order)

    async def create_order(
        self, body: CreateOrderRequest, auth: AuthContext = Depends(get_auth_context),
    ) -> OrderResponse:
        order = await self._order_service.create(auth.user_id, body)
        return OrderMapper.to_dto(order)
```

Note what is **absent**: no `try/except`, no manual status codes for the happy
path, no `model_dump`, no ownership `if` statements. Those are handled by the
exception layer, `response_model`, and the domain respectively.

---

## Dependency Injection: Composition Root + Thin Adapters

### The composition root

A plain-Python object that owns the whole graph. It imports no FastAPI. It is
built **once, synchronously**, from settings — construction is pure wiring, no
I/O. Exposed as a plain function, not an async context manager.

Resources connect **lazily**: build the engine/pool object synchronously (e.g.
SQLAlchemy's `create_async_engine`, which returns immediately and connects on
first use) rather than `await`ing a live connection at build time. That is what
keeps the composition root synchronous — see "App Wiring" for why it matters.

```python
# composition.py
from myservice.config import Settings
from myservice.domain.services import OrderService, InventoryService
from myservice.infrastructure.db import create_engine  # sync, lazy-connecting
from myservice.infrastructure.db.repositories import (
    PostgresOrderRepository, PostgresInventoryRepository,
)


class Container:
    """Composition root. Owns the object graph; knows nothing about HTTP."""

    def __init__(self, settings: Settings) -> None:
        self._engine = create_engine(settings.database_url)   # constructed, not connected
        order_repo = PostgresOrderRepository(self._engine)
        inventory_repo = PostgresInventoryRepository(self._engine)
        self.order_service = OrderService(order_repo)
        self.inventory_service = InventoryService(inventory_repo)

    async def aclose(self) -> None:
        """Release resources on shutdown. Present only because this container
        owns a pool; a container of pure in-memory services would omit it."""
        await self._engine.dispose()


def build_container(settings: Settings) -> Container:
    return Container(settings)
```

### Thin Depends adapters

`Depends` providers **never build** anything from scratch. They read what the
composition root already assembled off `app.state`:

```python
# dependencies.py
from fastapi import Request
from myservice.composition import Container
from myservice.domain.services import OrderService


def get_container(request: Request) -> Container:
    return request.app.state.container


def get_order_service(request: Request) -> OrderService:
    return request.app.state.container.order_service
```

`get_order_service` is only needed on the **function-controller path**. On the
class path, the service is already on `self` — you do not re-fetch it per
request. Use adapters for per-request concerns and for hand-written functions.

---

## App Wiring: Synchronous in create_app, lifespan Only for Resources

Wiring and resource lifecycle are two different jobs. Do not fuse them.

- **Wiring** — building the container, instantiating controllers, mounting
  routers — is pure construction. It needs no event loop and no async. Do it
  **synchronously in `create_app()`**, so routes exist the moment the app is
  built (correct `/openapi.json` and `/docs`, no startup ordering to reason
  about, controllers testable without touching `lifespan`).
- **Resource lifecycle** — draining a pool, stopping a background task — is the
  *only* thing that genuinely needs an async start/stop bracket. That, and only
  that, is what `lifespan` is for.

**Does the app even need a `lifespan`? It depends entirely on the container.**
If the container owns resources that need an async release, attach a *minimal*
lifespan that does nothing but call the container's lifecycle methods. If the
container is pure in-memory services, omit `lifespan` altogether.

```python
# app.py
import contextlib
from fastapi import FastAPI
from myservice.composition import Container, build_container
from myservice.config import Settings
from myservice.controllers.orders_controller import OrdersController
from myservice.exception_handlers import register_exception_handlers


def _resource_lifespan(container: Container):
    """A lifespan that does resource teardown ONLY — never wiring."""
    @contextlib.asynccontextmanager
    async def lifespan(app: FastAPI):
        # optional: await container.startup()  # eager connect to fail fast
        yield
        await container.aclose()
    return lifespan


def create_app(settings: Settings | None = None) -> FastAPI:
    settings = settings or Settings()
    container = build_container(settings)            # synchronous composition root

    # Attach a lifespan only because this container owns a pool to release.
    # A resource-free container would be: app = FastAPI(title="myservice")
    app = FastAPI(title="myservice", lifespan=_resource_lifespan(container))
    app.state.container = container    # so Depends adapters (function path) can reach it
    register_exception_handlers(app)

    # Wiring at construction time: instantiate controllers with services from
    # the container and mount their routers. No lifespan involved.
    app.include_router(OrdersController(container.order_service).router)

    @app.get("/health", tags=["ops"])
    async def health() -> dict[str, str]:
        return {"status": "ok"}

    return app


app = create_app()   # uvicorn myservice.app:app
```

Still **never `@app.on_event`** — it is deprecated. When you do need a lifecycle
bracket, `lifespan` is the tool; it is just far smaller than a Sanic
`before_server_start`, because wiring has moved out of it.

---

## Auth: a Dependency, Not a First Line

Sanic calls `get_auth_context(request)` as the first statement of every handler.
FastAPI's idiom is a **dependency in the signature** —
`auth: AuthContext = Depends(get_auth_context)`. FastAPI resolves it before the
method body runs; if it raises, the body never executes, and tests can swap it
via `app.dependency_overrides`.

```python
# infrastructure/auth.py
from dataclasses import dataclass
from fastapi import HTTPException, Request


@dataclass(frozen=True)
class AuthContext:
    user_id: str
    scopes: list[str]


async def get_auth_context(request: Request) -> AuthContext:
    token = request.headers.get("Authorization", "")
    if not token.startswith("Bearer "):
        raise HTTPException(status_code=403, detail="Missing auth token")
    user_id = token.removeprefix("Bearer ").split(":")[0]
    return AuthContext(user_id=user_id, scopes=["read", "write"])
```

Authentication (who are you?) is `get_auth_context`. **Authorization**
(may you touch *this*?) is a domain decision: the service raises
`ForbiddenError`, and the exception layer turns it into 403 — see below.
Controllers do not embed ownership `if`s and never return 401.

---

## Exceptions: Translate Centrally, Don't Wrap Everywhere

Sanic wraps every service call in `handle_service_exceptions`. FastAPI has a
first-class mechanism that is cleaner: **register exception handlers on the app
once**. Controllers then just call services and let domain exceptions
propagate. One place maps each domain error to a status and logs it.

```python
# exception_handlers.py
import logging
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse
from myservice.domain.exceptions import (
    NotFoundError, ForbiddenError, ConflictError, DomainValidationError,
)

logger = logging.getLogger(__name__)


def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(NotFoundError)
    async def _not_found(request: Request, exc: NotFoundError) -> JSONResponse:
        logger.info("Not found: %s", exc)
        return JSONResponse(status_code=404, content={"error": str(exc)})

    @app.exception_handler(ForbiddenError)
    async def _forbidden(request: Request, exc: ForbiddenError) -> JSONResponse:
        logger.warning("Forbidden: %s", exc)
        return JSONResponse(status_code=403, content={})

    @app.exception_handler(ConflictError)
    async def _conflict(request: Request, exc: ConflictError) -> JSONResponse:
        logger.warning("Conflict: %s", exc)
        return JSONResponse(status_code=409, content={"error": str(exc)})

    @app.exception_handler(DomainValidationError)
    async def _validation(request: Request, exc: DomainValidationError) -> JSONResponse:
        logger.warning("Validation: %s", exc)
        return JSONResponse(status_code=422, content={"error": str(exc)})
```

The payoff: controllers stay at four lines, the warning-on-authz-failure log
happens in exactly one place, and the status map is auditable at a glance.

---

## Serialization: Return the DTO, Let response_model Do the Rest

Sanic serialises by hand with `model_dump(mode="json")`. In FastAPI, **return
the DTO instance** and let the route's `response_model` validate and serialise
it. You never call `model_dump` in a controller. The mapper turns a domain
object into a DTO; FastAPI turns the DTO into JSON.

```python
order = await self._order_service.get(auth.user_id, order_id)
return OrderMapper.to_dto(order)     # response_model=OrderResponse handles JSON
```

`response_model` also *enforces* the contract: a field the DTO does not declare
cannot leak into the response, even if the domain object carries it.

---

## Mapper Pattern

Identical to Sanic. Domain objects never leave as-is; map them to DTOs.
Mappers are stateless classes with classmethods:

```python
# mappers/order_mapper.py
from myservice.domain.models import Order
from myservice.dtos import OrderResponse


class OrderMapper:
    @classmethod
    def to_dto(cls, order: Order) -> OrderResponse:
        return OrderResponse(
            id=str(order.id),
            customer_id=str(order.customer_id),
            status=order.status,
            total_cents=order.total_cents,
            created_at=order.created_at,
        )
```

---

## What Engineers Do vs. What Is Generated

| File | Owner | Edit? |
|---|---|---|
| `openapi.yaml` | Engineer | Yes — source of truth |
| `dtos.py` | DTO generator | Never |
| `controllers/xxx_controller_base.py` | Controller generator | Never |
| `controllers/xxx_controller.py` | Engineer | Yes — implement methods |
| `composition.py` | Engineer | Yes — the object graph |
| `dependencies.py` | Engineer | Yes — thin adapters only |
| `exception_handlers.py` | Engineer | Yes — status map |
| `mappers/xxx_mapper.py` | Engineer | Yes |
| `domain/*.py` | Engineer | Yes |
| `app.py` | Engineer | Yes — lifespan + create_app |

---

## Checklist

- [ ] Spec updated before any change to request/response shape
- [ ] DTOs and controller base regenerated after spec change
- [ ] Generated files (`dtos.py`, `*_controller_base.py`) not edited by hand
- [ ] Object graph built in a synchronous `build_container()`, not in `Depends`
- [ ] `Depends` adapters only read `app.state` — they construct nothing domain
- [ ] Controllers (codegen path) take services via `__init__`, store on `self`
- [ ] Controllers instantiated and routers mounted in `create_app()`, synchronously
- [ ] `lifespan` present only if the container owns resources; if so, it does teardown only (never `@app.on_event`)
- [ ] Auth via `Depends(get_auth_context)`; no 401 from controllers
- [ ] Authorization enforced by the domain raising `ForbiddenError`
- [ ] Domain exceptions mapped by app-level handlers, not per-call try/except
- [ ] Controllers return DTO instances; `response_model` set on every route
- [ ] No `model_dump` inside controllers
- [ ] `ruff check` and `ty check` pass

---

## References

| File | Load when… |
|---|---|
| [SANIC_DIFF.md](./SANIC_DIFF.md) | You know the Sanic skill and want the deltas + rationale |
| [PATTERNS.md](./PATTERNS.md) | Function-controller path, config, middleware, sub-apps, multiple controllers |
| [ANTIPATTERNS.md](./ANTIPATTERNS.md) | Reviewing FastAPI code or diagnosing DI/controller bloat |
| [TESTING.md](./TESTING.md) | Testing controllers, composition root, and dependency_overrides |
| [EXAMPLE.md](./EXAMPLE.md) | Complete worked service from spec to tests |
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | Controller/mapper/composition skeletons and codegen commands |
</content>
</invoke>
