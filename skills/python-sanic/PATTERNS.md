# Sanic Patterns

Load when wiring middleware, error handlers, listeners, config, or
setting up a new service from scratch.

---

## App Factory

Always use a `create_app()` factory — never a module-level `app` instance
that imports services at module load time:

```python
# app.py
import sanic
from myservice.config import Settings


def create_app(settings: Settings | None = None) -> sanic.Sanic:
    if settings is None:
        settings = Settings()

    app = sanic.Sanic("myservice")
    app.config.update(settings.model_dump())

    _register_listeners(app)
    _register_middleware(app)
    _register_error_handlers(app)

    return app


def _register_listeners(app: sanic.Sanic) -> None:
    from myservice.listeners import setup, teardown
    app.register_listener(setup, "before_server_start")
    app.register_listener(teardown, "after_server_stop")


def _register_middleware(app: sanic.Sanic) -> None:
    from myservice.middleware import request_logging, correlation_id
    app.middleware("request")(correlation_id)
    app.middleware("request")(request_logging)


def _register_error_handlers(app: sanic.Sanic) -> None:
    from myservice.exceptions import handle_unexpected_error
    app.error_handler.add(Exception, handle_unexpected_error)
```

---

## Listeners — Composition Root

```python
# listeners.py
import logging
import sanic
from myservice.infrastructure.db import create_pool
from myservice.infrastructure.db.repositories import (
    PostgresOrderRepository,
    PostgresInventoryRepository,
)
from myservice.domain.services import OrderService, InventoryService
from myservice.blueprints.orders_api import OrdersApi

logger = logging.getLogger(__name__)


async def setup(app: sanic.Sanic, loop) -> None:
    logger.info("Starting up...")
    pool = await create_pool(app.config["DATABASE_URL"])
    app.ctx.pool = pool

    order_repo = PostgresOrderRepository(pool)
    inventory_repo = PostgresInventoryRepository(pool)

    orders_bp = OrdersApi(
        name="orders",
        order_service=OrderService(order_repo),
        inventory_service=InventoryService(inventory_repo),
    )
    app.blueprint(orders_bp)
    logger.info("Startup complete")


async def teardown(app: sanic.Sanic, loop) -> None:
    logger.info("Shutting down...")
    await app.ctx.pool.close()
```

---

## Config

```python
# config.py
from pydantic import Field
from pydantic_settings import BaseSettings
from pydantic import ConfigDict


class Settings(BaseSettings):
    model_config = ConfigDict(env_file=".env", frozen=True)

    database_url: str = Field(alias="DATABASE_URL")
    log_level: str = Field(default="INFO", alias="LOG_LEVEL")
    debug: bool = Field(default=False, alias="DEBUG")
    workers: int = Field(default=1, alias="WORKERS")
```

---

## Middleware

### Correlation ID

Every request gets a correlation ID for log tracing:

```python
# middleware.py
import uuid
import sanic


async def correlation_id(request: sanic.Request) -> None:
    request.ctx.correlation_id = (
        request.headers.get("X-Correlation-ID") or str(uuid.uuid4())
    )


async def request_logging(request: sanic.Request) -> None:
    import logging
    logger = logging.getLogger("http.request")
    logger.info(
        "→ %s %s",
        request.method,
        request.path,
        extra={"correlation_id": getattr(request.ctx, "correlation_id", "-")},
    )
```

---

## Global Error Handler

Catch anything that escapes `handle_service_exceptions`:

```python
# exceptions.py
import logging
import sanic
import sanic.response

logger = logging.getLogger(__name__)


async def handle_unexpected_error(
    request: sanic.Request,
    exception: Exception,
) -> sanic.response.HTTPResponse:
    logger.error(
        "Unhandled exception on %s %s: %s",
        request.method,
        request.path,
        exception,
        exc_info=True,
    )
    return sanic.json({"error": "internal server error"}, status=500)
```

---

## `handle_service_exceptions` — Implementation Reference

The context manager that converts domain exceptions to HTTP responses.
Implemented once in `infrastructure/exceptions.py`, used in every handler:

```python
# infrastructure/exceptions.py
import contextlib
import logging
import sanic.response
from myservice.domain.exceptions import (
    NotFoundError,
    ForbiddenError,
    ConflictError,
    ValidationError as DomainValidationError,
)


@contextlib.asynccontextmanager
async def handle_service_exceptions(logger: logging.Logger):
    try:
        yield
    except NotFoundError as exc:
        logger.info("Not found: %s", exc)
        raise sanic.exceptions.NotFound(str(exc))
    except ForbiddenError as exc:
        logger.warning("Forbidden: %s", exc)
        raise sanic.exceptions.Forbidden(str(exc))
    except ConflictError as exc:
        logger.warning("Conflict: %s", exc)
        raise sanic.exceptions.SanicException(str(exc), status_code=409)
    except DomainValidationError as exc:
        logger.warning("Validation: %s", exc)
        raise sanic.exceptions.SanicException(str(exc), status_code=422)
```

---

## Response Conventions

| Situation | Status | Body |
|---|---|---|
| Created resource | 201 | `presentation.model_dump(mode="json")` |
| Retrieved resource | 200 | `presentation.model_dump(mode="json")` |
| Updated resource | 200 | `presentation.model_dump(mode="json")` |
| Deleted / action taken | 204 | `{}` |
| Not found | 404 | `{"error": "..."}` |
| Unauthorised | 403 | `{}` |
| Validation failure | 422 | `{"error": "..."}` |
| Conflict | 409 | `{"error": "..."}` |

---

## Multiple Blueprints

Each domain area gets its own blueprint class. They are registered together
in `before_server_start`:

```python
async def setup(app: sanic.Sanic, loop) -> None:
    pool = await create_pool(app.config["DATABASE_URL"])

    orders_bp = OrdersApi(
        name="orders",
        order_service=OrderService(PostgresOrderRepository(pool)),
    )
    customers_bp = CustomersApi(
        name="customers",
        customer_service=CustomerService(PostgresCustomerRepository(pool)),
    )

    app.blueprint(orders_bp)
    app.blueprint(customers_bp)
```

Blueprints do not import from each other. Cross-domain communication goes
through services, not blueprint-to-blueprint calls.

---

## Health Check

Every service exposes a health endpoint outside of any blueprint:

```python
# app.py — in create_app()
@app.get("/health")
async def health(_: sanic.Request) -> sanic.response.HTTPResponse:
    return sanic.json({"status": "ok"})
```
