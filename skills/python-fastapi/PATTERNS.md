# FastAPI Patterns

Load when wiring config, middleware, exception handlers, multiple controllers,
sub-applications, or when you are on the hand-written (no-codegen) path.

---

## Function Controllers (the no-codegen path)

When there is no contract to generate from, do not hand-write a class + router
base. Use the idiomatic FastAPI form: a module-level `APIRouter` and functions
that receive services through `Depends`. The service still comes from the one
composition root via a thin adapter.

```python
# controllers/reports_controller.py
import logging
from fastapi import APIRouter, Depends
from myservice.dependencies import get_report_service
from myservice.domain.services import ReportService
from myservice.dtos import ReportResponse
from myservice.infrastructure.auth import AuthContext, get_auth_context
from myservice.mappers.report_mapper import ReportMapper

logger = logging.getLogger(__name__)
router = APIRouter(prefix="/reports", tags=["reports"])


@router.get("/{report_id}", response_model=ReportResponse)
async def get_report(
    report_id: str,
    auth: AuthContext = Depends(get_auth_context),
    service: ReportService = Depends(get_report_service),
) -> ReportResponse:
    report = await service.get(auth.user_id, report_id)
    return ReportMapper.to_dto(report)
```

Mount it directly in `create_app()` (no instance needed, so it can be included
at construction time rather than in lifespan):

```python
def create_app() -> FastAPI:
    app = FastAPI(title="myservice", lifespan=lifespan)
    register_exception_handlers(app)
    app.include_router(reports_controller.router)
    return app
```

**When to use which:** codegen present ⇒ class controller + constructor
injection (services on `self`). Hand-written ⇒ function controller + `Depends`.
Never mix the two styles within one controller.

---

## Config

```python
# config.py
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", frozen=True)

    database_url: str = Field(alias="DATABASE_URL")
    log_level: str = Field(default="INFO", alias="LOG_LEVEL")
    debug: bool = Field(default=False, alias="DEBUG")
```

Build `Settings()` inside `lifespan` (or pass one in for tests) — never read
env vars scattered through the code.

---

## Domain Exceptions

The domain defines its own exception vocabulary. It imports nothing from
FastAPI — that is what lets the same services back a CLI or a worker.

```python
# domain/exceptions.py
class DomainError(Exception):
    """Base for all domain-level failures."""


class NotFoundError(DomainError):
    ...


class ForbiddenError(DomainError):
    """Caller is authenticated but not permitted to touch this resource."""


class ConflictError(DomainError):
    ...


class DomainValidationError(DomainError):
    ...
```

Services raise these. The app-level handlers in `exception_handlers.py`
(see SKILL.md) map them to status codes. Ownership checks belong here:

```python
# domain/services.py
async def get(self, user_id: str, order_id: str) -> Order:
    order = await self._repo.find(order_id)
    if order is None:
        raise NotFoundError(f"Order {order_id} not found")
    if order.customer_id != user_id:
        raise ForbiddenError(f"User {user_id} may not access order {order_id}")
    return order
```

The controller that calls this stays a single delegating line — the 403 and its
warning log are produced centrally.

---

## Multiple Controllers

Each domain area gets its own controller and router. They are instantiated
together in `create_app()`, synchronously; each pulls its services from the
container.

```python
def create_app(settings: Settings | None = None) -> FastAPI:
    container = build_container(settings or Settings())
    app = FastAPI(title="myservice", lifespan=_resource_lifespan(container))
    app.state.container = container
    register_exception_handlers(app)

    app.include_router(OrdersController(container.order_service).router)
    app.include_router(CustomersController(container.customer_service).router)
    return app
```

Controllers never import each other. Cross-domain work goes through services, or
through a coordinating service the container wires up — never controller to
controller.

---

## Middleware

Prefer `Depends` for request-scoped values you need *inside* handlers, and
middleware only for cross-cutting concerns that wrap the whole request
(correlation IDs, access logs, timing).

```python
# middleware.py
import uuid
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request


class CorrelationIdMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        request.state.correlation_id = (
            request.headers.get("X-Correlation-ID") or str(uuid.uuid4())
        )
        response = await call_next(request)
        response.headers["X-Correlation-ID"] = request.state.correlation_id
        return response


# app.py, in create_app()
app.add_middleware(CorrelationIdMiddleware)
```

Do not put auth in middleware — auth is a `Depends` so that individual routes
opt in and tests can override it.

---

## Catch-All Handler

Register a handler for the domain base class (and, if you want a safety net,
`Exception`) so nothing escapes as an unshaped 500:

```python
@app.exception_handler(Exception)
async def _unhandled(request: Request, exc: Exception) -> JSONResponse:
    logger.error(
        "Unhandled exception on %s %s: %s",
        request.method, request.url.path, exc, exc_info=True,
    )
    return JSONResponse(status_code=500, content={"error": "internal server error"})
```

Order matters only by specificity — FastAPI dispatches to the most specific
registered class, so keep `NotFoundError` etc. registered alongside this.

---

## Response Conventions

| Situation | Status | How |
|---|---|---|
| Retrieved resource | 200 | `return dto` (default status) |
| Created resource | 201 | `status_code=201` on the route; `return dto` |
| Updated resource | 200 | `return dto` |
| Deleted / action taken | 204 | `status_code=204`; return `None` |
| Not found | 404 | raise `NotFoundError` |
| Forbidden | 403 | raise `ForbiddenError` (empty body) |
| Conflict | 409 | raise `ConflictError` |
| Validation failure | 422 | raise `DomainValidationError`, or let FastAPI reject a bad body |

Note the split: **shape** (200/201/204) is declared on the route; **failure**
(404/403/409/422) is raised by the domain and mapped centrally. Controllers
almost never name a status code themselves beyond the created/no-content case.

---

## Health Check

Expose it in `create_app()`, outside any router, so it works even if a
controller fails to mount:

```python
@app.get("/health", tags=["ops"])
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

---

## Wiring in create_app, Not in lifespan

Controllers and routers are mounted in `create_app()`, synchronously, for both
the class and function paths. This works because **wiring is pure construction**
— no event loop required — once the composition root is synchronous (resources
connect lazily; see SKILL.md "The composition root"). Mounting at construction
time keeps `app.routes` and `/openapi.json` correct from the start and lets
tests build the app without running any startup.

`lifespan` is reserved for async resource lifecycle and is attached **only when
the container needs it**:

```python
def _resource_lifespan(container: Container):
    @contextlib.asynccontextmanager
    async def lifespan(app: FastAPI):
        # optional eager connect to fail fast:
        # await container.startup()
        yield
        await container.aclose()      # teardown only — never wiring
    return lifespan
```

Decide by the container, not by habit:

- **Container owns resources** (a pool, an engine, a background task, an
  external client with a session) → give it `aclose()` (and optionally
  `startup()`), and attach `_resource_lifespan(container)`.
- **Container is pure in-memory services** → no `aclose`, no `lifespan`.
  `create_app()` returns `FastAPI(title=...)` with routers mounted and nothing
  else. Adding a lifespan here would be ceremony with no resource to manage.

Either way, `@app.on_event` stays retired.
</content>
