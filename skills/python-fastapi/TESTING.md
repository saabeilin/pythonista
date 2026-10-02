# FastAPI Testing Patterns

FastAPI services test at two levels: controllers via `TestClient` /
`httpx.AsyncClient` with fake services and overridden dependencies, and domain
logic via pure unit tests (no FastAPI involved).

The two seams you exploit in tests mirror the two seams in the architecture:
**inject fake services through the composition root** (or the controller
constructor), and **override per-request dependencies via
`app.dependency_overrides`**.

---

## Setup

```toml
# pyproject.toml
[tool.pytest.ini_options]
addopts = "-ra -q --strict-markers"
testpaths = ["tests/unit", "tests/workflow"]
asyncio_mode = "auto"   # pytest-asyncio
```

---

## Test App: Real Controllers, Fake Services

Do not spin up the real `lifespan` (it wants a database). Build an app in the
test, mount the real controller with a fake service, and override auth.

```python
# tests/conftest.py
import pytest
from fastapi import FastAPI
from fastapi.testclient import TestClient
from myservice.controllers.orders_controller import OrdersController
from myservice.exception_handlers import register_exception_handlers
from myservice.infrastructure.auth import AuthContext, get_auth_context
from tests.fakes.services import FakeOrderService

TEST_AUTH = AuthContext(user_id="user-99", scopes=["read", "write"])


@pytest.fixture
def fake_order_service() -> FakeOrderService:
    return FakeOrderService()


@pytest.fixture
def app(fake_order_service: FakeOrderService) -> FastAPI:
    app = FastAPI()
    register_exception_handlers(app)
    # Real controller, fake service injected through the constructor —
    # exactly how the composition root would wire it.
    app.include_router(OrdersController(fake_order_service).router)
    # Override the per-request auth dependency.
    app.dependency_overrides[get_auth_context] = lambda: TEST_AUTH
    return app


@pytest.fixture
def client(app: FastAPI) -> TestClient:
    return TestClient(app)
```

`dependency_overrides` is the reason auth is a `Depends` and not a first line:
you replace it with a constant and never touch headers or JWTs in tests. To
test the *rejection* path, override it with a function that raises, or drop the
override and send no `Authorization` header.

---

## Fake Services

Fakes implement the service interface in memory. They live in `tests/fakes/`
and raise the same **domain** exceptions the real service would — that is what
exercises the app-level exception handlers.

```python
# tests/fakes/services.py
from myservice.domain.exceptions import ForbiddenError, NotFoundError
from myservice.domain.models import Order
from myservice.dtos import CreateOrderRequest


class FakeOrderService:
    def __init__(self) -> None:
        self._orders: dict[str, Order] = {}
        self._next_id = 1

    async def list_for_user(self, user_id: str) -> list[Order]:
        return [o for o in self._orders.values() if o.customer_id == user_id]

    async def get(self, user_id: str, order_id: str) -> Order:
        order = self._orders.get(order_id)
        if order is None:
            raise NotFoundError(f"Order {order_id} not found")
        if order.customer_id != user_id:
            raise ForbiddenError(f"User {user_id} may not access order {order_id}")
        return order

    async def create(self, user_id: str, data: CreateOrderRequest) -> Order:
        order = Order(
            id=str(self._next_id), customer_id=user_id,
            status="pending", total_cents=data.quantity * 100,
        )
        self._orders[order.id] = order
        self._next_id += 1
        return order

    # Test helper — not part of the interface
    def seed(self, order: Order) -> None:
        self._orders[order.id] = order
```

---

## Controller Tests

```python
# tests/workflow/test_orders_controller.py
from myservice.domain.models import Order


def test_list_orders_returns_only_callers_orders(client, fake_order_service):
    fake_order_service.seed(Order(id="1", customer_id="user-99", status="pending", total_cents=200))
    fake_order_service.seed(Order(id="2", customer_id="other", status="pending", total_cents=200))

    resp = client.get("/orders")

    assert resp.status_code == 200
    body = resp.json()
    assert [o["id"] for o in body] == ["1"]


def test_get_order_maps_not_found_to_404(client):
    resp = client.get("/orders/nope")
    assert resp.status_code == 404


def test_get_other_users_order_is_403(client, fake_order_service):
    fake_order_service.seed(Order(id="1", customer_id="someone-else", status="pending", total_cents=200))
    resp = client.get("/orders/1")
    assert resp.status_code == 403          # domain raised ForbiddenError


def test_create_order_returns_201(client):
    resp = client.post("/orders", json={"sku": "WIDGET-A", "quantity": 2})
    assert resp.status_code == 201
    assert resp.json()["status"] == "pending"


def test_create_order_rejects_invalid_body(client):
    resp = client.post("/orders", json={"sku": "", "quantity": -1})
    assert resp.status_code == 422          # FastAPI validates the typed body
```

Note there is no auth plumbing in these tests beyond the one override in the
fixture, and no assertion on `model_dump` — the 404/403/422 paths prove the
exception handlers and `response_model` are wired, which is what you actually
want to protect.

---

## Testing the Rejection of Auth

```python
def test_missing_token_is_403(app):
    # Drop the override so the real get_auth_context runs.
    app.dependency_overrides.pop(get_auth_context, None)
    client = TestClient(app, raise_server_exceptions=False)
    resp = client.get("/orders")
    assert resp.status_code == 403
```

---

## Unit Tests — Pure Domain

Services, mappers, and rules have no FastAPI dependency. Test them directly.
Because authorization lives in the service, its 403 policy is unit-testable
without any HTTP layer:

```python
# tests/unit/domain/test_order_service.py
import pytest
from myservice.domain.exceptions import ForbiddenError
from myservice.domain.services import OrderService
from tests.fakes.repositories import FakeOrderRepository


@pytest.fixture
def service() -> OrderService:
    return OrderService(FakeOrderRepository())


async def test_get_rejects_non_owner(service):
    await service._repo.seed_order(id="1", customer_id="owner")
    with pytest.raises(ForbiddenError):
        await service.get(user_id="intruder", order_id="1")
```

```python
# tests/unit/mappers/test_order_mapper.py
from myservice.domain.models import Order
from myservice.mappers.order_mapper import OrderMapper


def test_mapper_stringifies_ids():
    dto = OrderMapper.to_dto(Order(id="1", customer_id="c-1", status="pending", total_cents=200))
    assert dto.id == "1" and dto.customer_id == "c-1"
```

---

## Testing the Composition Root

You rarely need the real database, but you can verify the container wires the
graph without a live pool by passing a fake pool:

```python
def test_container_exposes_services():
    container = Container(pool=FakePool())
    assert isinstance(container.order_service, OrderService)
    assert isinstance(container.inventory_service, InventoryService)
```

---

## What Level to Test What

| Concern | Test level | Tool |
|---|---|---|
| Routing, status codes, response shape | `tests/workflow/` | `TestClient` + fake service |
| Auth rejection (403), authz mapping | `tests/workflow/` | `dependency_overrides` |
| Domain exception → HTTP status mapping | `tests/workflow/` | fake service raising domain errors |
| Domain service logic, ownership policy | `tests/unit/` | direct call, fake repo |
| Mapper correctness | `tests/unit/` | direct call |
| Body validation (422) | `tests/workflow/` | `TestClient` posting bad JSON |
| Container wiring | `tests/unit/` | direct instantiation, fake pool |
| Generated DTOs / controller base | Do not test — trust the generator |
</content>
