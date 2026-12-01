# Sanic Testing Patterns

Sanic services test at two levels: handlers via the Sanic test client,
and domain logic via pure unit tests (no Sanic involved).

---

## Setup

```toml
# pyproject.toml
[tool.pytest.ini_options]
addopts = "-ra -q --strict-markers"
testpaths = ["tests/unit", "tests/workflow"]
asyncio_mode = "auto"   # pytest-asyncio: no @pytest.mark.asyncio needed
```

The test clients come from the `sanic-testing` package — add it to the test
dependency group. It attaches two clients to every app:

| Client | Type | Use |
|--------|------|-----|
| `app.asgi_client` | `SanicASGITestClient` | `async` tests — `await app.asgi_client.get(...)` |
| `app.test_client` | `SanicTestClient` | sync tests only — starts a real server; its calls are not awaitable |

Both are properties, not methods. Use `asgi_client` in async tests.

---

## Test App Factory

Create a minimal app instance for tests — real blueprints, fake services:

```python
# tests/conftest.py
import pytest
import sanic
from myservice.blueprints.orders_api import OrdersApi
from tests.fakes.services import FakeOrderService, FakeInventoryService


@pytest.fixture
def fake_order_service() -> FakeOrderService:
    return FakeOrderService()


@pytest.fixture
def fake_inventory_service() -> FakeInventoryService:
    return FakeInventoryService()


@pytest.fixture
def app(
    fake_order_service: FakeOrderService,
    fake_inventory_service: FakeInventoryService,
) -> sanic.Sanic:
    app = sanic.Sanic("test", test_mode=True)

    bp = OrdersApi(
        name="orders",
        order_service=fake_order_service,
        inventory_service=fake_inventory_service,
    )
    app.blueprint(bp)

    return app
```

---

## Fake Services

Write fakes for service layer interfaces. These live in `tests/fakes/`:

```python
# tests/fakes/services.py
from myservice.domain.models import Order, OrderLine
from myservice.domain.services import OrderService


class FakeOrderService:
    """In-memory implementation of OrderService interface."""

    def __init__(self) -> None:
        self._orders: dict[str, Order] = {}
        self._next_id = 1

    async def get(self, auth_context, order_id: str) -> Order | None:
        return self._orders.get(order_id)

    async def list_for_customer(self, auth_context, customer_id: str) -> list[Order]:
        return [o for o in self._orders.values() if o.customer_id == customer_id]

    async def create(self, auth_context, customer_id: str, sku: str, quantity: int) -> Order:
        order = Order(
            id=str(self._next_id),
            customer_id=customer_id,
            sku=sku,
            quantity=quantity,
            status="pending",
        )
        self._orders[order.id] = order
        self._next_id += 1
        return order

    # Test helpers — not part of the interface
    def seed(self, order: Order) -> None:
        self._orders[order.id] = order
```

---

## Handler Tests (Sanic Test Client)

```python
# tests/workflow/test_orders_api.py
import pytest
import sanic
from sanic_testing.testing import SanicASGITestClient
from myservice.domain.models import Order
from tests.fakes.services import FakeOrderService


@pytest.fixture
def client(app: sanic.Sanic) -> SanicASGITestClient:
    return app.asgi_client


async def test_list_orders_returns_200(
    client: SanicASGITestClient,
    fake_order_service: FakeOrderService,
) -> None:
    fake_order_service.seed(
        Order(id="1", customer_id="user-99", sku="WIDGET-A", quantity=2, status="pending")
    )

    _, response = await client.get(
        "/orders/",
        headers={"Authorization": "Bearer test-token"},
    )

    assert response.status == 200
    data = response.json
    assert len(data) == 1
    assert data[0]["id"] == "1"


async def test_get_order_returns_404_when_not_found(
    client: SanicASGITestClient,
) -> None:
    _, response = await client.get(
        "/orders/nonexistent/",
        headers={"Authorization": "Bearer test-token"},
    )

    assert response.status == 404


async def test_create_order_returns_201(
    client: SanicASGITestClient,
    fake_order_service: FakeOrderService,
) -> None:
    _, response = await client.post(
        "/orders/",
        json={"sku": "WIDGET-A", "quantity": 2},
        headers={"Authorization": "Bearer test-token"},
    )

    assert response.status == 201
    assert response.json["status"] == "pending"


async def test_create_order_rejects_invalid_body(
    client: SanicASGITestClient,
) -> None:
    _, response = await client.post(
        "/orders/",
        json={"sku": "", "quantity": -1},
        headers={"Authorization": "Bearer test-token"},
    )

    assert response.status == 422
```

---

## Auth Context in Tests

`get_auth_context` will extract from the request headers. In tests, always
pass a token header — use a fixture that generates a valid test token
or monkeypatches `get_auth_context`:

```python
# tests/conftest.py
import pytest
from unittest.mock import patch
from myservice.infrastructure.auth import AuthContext


@pytest.fixture(autouse=True)
def mock_auth_context():
    """Provide a consistent auth context for all handler tests."""
    test_context = AuthContext(user_id="user-99", roles=["user"])
    with patch("myservice.infrastructure.auth.get_auth_context", return_value=test_context):
        yield test_context
```

This is one of the agreed uses of `patch` — it targets infrastructure,
not code you own for business logic.

---

## Unit Tests — Pure Domain Logic

Domain services, mappers, and rules have no Sanic dependency.
Test them directly without the test client:

```python
# tests/unit/domain/test_order_service.py
import pytest
from myservice.domain.services import OrderService
from tests.fakes.repositories import FakeOrderRepository


@pytest.fixture
def order_repo() -> FakeOrderRepository:
    return FakeOrderRepository()


@pytest.fixture
def order_service(order_repo: FakeOrderRepository) -> OrderService:
    return OrderService(repository=order_repo)


async def test_create_order_sets_pending_status(
    order_service: OrderService,
    order_repo: FakeOrderRepository,
) -> None:
    from tests.fakes.auth import fake_auth_context

    order = await order_service.create(
        auth_context=fake_auth_context(),
        customer_id="user-1",
        sku="WIDGET-A",
        quantity=2,
    )

    assert order.status == "pending"
    assert order_repo.get(order.id) is not None


# tests/unit/mappers/test_order_mapper.py
def test_mapper_converts_domain_to_presentation() -> None:
    from myservice.domain.models import Order
    from myservice.mappers import OrderMapper

    order = Order(id="1", customer_id="c-1", sku="WIDGET-A", quantity=2, status="pending")
    presentation = OrderMapper.to_presentation(order)

    assert presentation.id == "1"
    assert presentation.status == "pending"
```

---

## What Level to Test What

| Concern | Test level | Tool |
|---|---|---|
| Handler routing, status codes, response shape | `tests/workflow/` | Sanic test client |
| Auth enforcement, 403 paths | `tests/workflow/` | Sanic test client + mock auth |
| Domain service logic | `tests/unit/` | Direct call, fake repo |
| Mapper correctness | `tests/unit/` | Direct call, no fixtures |
| Pydantic schema validation | `tests/unit/` | Direct instantiation |
| Generated schemas | Do not test — trust the generator |
