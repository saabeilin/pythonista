# Wiring a FastAPI Service: Composition Root + App

## Problem/Feature Description

A logistics company is standing up a new internal **shipments** service on
FastAPI. The domain layer is already written — services, repositories, models,
and domain exceptions all exist and are tested. What is missing is the
application wiring: the composition root that assembles the object graph, the
app factory and its startup, the exception translation layer, and the
dependency plumbing that lets controllers reach the services.

The team's architecture separates **domain-level dependency injection** (a
hand-rolled composition root that owns the object graph) from **FastAPI's
request-scoped dependency injection** (`Depends`, used only for per-request
concerns). It also separates **wiring** (pure, synchronous construction of the
object graph, done in `create_app()`) from **resource lifecycle** (the async
open/close of a connection pool, which is the only thing `lifespan` is for).
Your job is to wire the service so both boundaries are respected.

There are two domain services (`ShipmentService`, `CarrierService`), each built
from a repository that needs a database engine. The engine is **constructed
synchronously** (it connects lazily) and is **disposed asynchronously** at
shutdown.

## Input Files

The following files define the existing domain and infrastructure. Extract them
before beginning. Do not modify them.

=============== FILE: shipmentsvc/__init__.py ===============

=============== FILE: shipmentsvc/config.py ===============
from __future__ import annotations
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", frozen=True)

    database_url: str = Field(default="postgres://localhost/shipments", alias="DATABASE_URL")
    log_level: str = Field(default="INFO", alias="LOG_LEVEL")

=============== FILE: shipmentsvc/domain/__init__.py ===============

=============== FILE: shipmentsvc/domain/exceptions.py ===============
from __future__ import annotations


class DomainError(Exception):
    """Base for all domain-level failures."""


class NotFoundError(DomainError):
    ...


class ForbiddenError(DomainError):
    ...


class ConflictError(DomainError):
    ...

=============== FILE: shipmentsvc/domain/models.py ===============
from __future__ import annotations
from pydantic import BaseModel, ConfigDict


class Shipment(BaseModel):
    model_config = ConfigDict(frozen=True)

    id: str
    owner_id: str
    status: str
    carrier_id: str

=============== FILE: shipmentsvc/domain/services.py ===============
from __future__ import annotations
from shipmentsvc.domain.exceptions import ForbiddenError, NotFoundError
from shipmentsvc.domain.models import Shipment


class ShipmentService:
    def __init__(self, repository) -> None:
        self._repository = repository

    async def get(self, user_id: str, shipment_id: str) -> Shipment:
        shipment = await self._repository.find(shipment_id)
        if shipment is None:
            raise NotFoundError(f"Shipment {shipment_id} not found")
        if shipment.owner_id != user_id:
            raise ForbiddenError(f"User {user_id} may not access shipment {shipment_id}")
        return shipment


class CarrierService:
    def __init__(self, repository) -> None:
        self._repository = repository

    async def list_active(self) -> list[str]:
        return await self._repository.active_carrier_ids()

=============== FILE: shipmentsvc/infrastructure/__init__.py ===============

=============== FILE: shipmentsvc/infrastructure/db.py ===============
from __future__ import annotations


class Engine:
    """Stub async engine. Constructed synchronously; connects lazily."""

    def __init__(self, dsn: str) -> None:
        self.dsn = dsn
        self.disposed = False

    async def dispose(self) -> None:
        self.disposed = True


def create_engine(database_url: str) -> Engine:
    """Synchronous construction — no connection is opened here."""
    return Engine(database_url)

=============== FILE: shipmentsvc/infrastructure/repositories.py ===============
from __future__ import annotations
from shipmentsvc.domain.models import Shipment
from shipmentsvc.infrastructure.db import Engine


class PostgresShipmentRepository:
    def __init__(self, engine: Engine) -> None:
        self._engine = engine

    async def find(self, shipment_id: str) -> Shipment | None:
        return None  # stub


class PostgresCarrierRepository:
    def __init__(self, engine: Engine) -> None:
        self._engine = engine

    async def active_carrier_ids(self) -> list[str]:
        return []  # stub

## Output Specification

Implement the wiring layer:

1. `shipmentsvc/composition.py` — a `Container` composition root that owns the
   object graph: constructed **synchronously** from `Settings`, it builds the
   engine (via `create_engine`), both repositories, and both services, and
   exposes the services. It must know nothing about HTTP/FastAPI. Expose the
   composition root as a plain synchronous function (e.g. `build_container`),
   **not** an async factory or context manager. Because it owns the engine, give
   it an async method to dispose it on shutdown.

2. `shipmentsvc/dependencies.py` — thin FastAPI dependency adapters that hand
   out the already-composed services from application state. They must not
   construct any domain objects themselves.

3. `shipmentsvc/exception_handlers.py` — a `register_exception_handlers(app)`
   function that maps the domain exceptions to HTTP responses at the app level
   (`NotFoundError` → 404, `ForbiddenError` → 403 with empty body,
   `ConflictError` → 409), logging appropriately.

4. `shipmentsvc/app.py` — a `create_app()` factory that **synchronously** builds
   the container, stores it on application state, registers the exception
   handlers, and exposes a `GET /health` endpoint returning `{"status": "ok"}`.
   All wiring happens in `create_app()` itself. Because the container owns an
   engine that must be disposed, attach a **minimal** `lifespan` whose only job
   is to dispose the container at shutdown — it must not build the container or
   do any wiring. Do not use `@app.on_event`.

The service should import cleanly and be runnable with
`uvicorn shipmentsvc.app:app`.
</content>
