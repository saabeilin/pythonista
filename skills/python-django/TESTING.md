# Django Testing Patterns

Django tests are different from pure unit tests in the rest of the stack.
We use pytest-django with a real (SQLite) database — no repository mocking,
no elaborate fakes for the data layer. The DB is fast and isolated per test.

---

## Setup

```toml
# pyproject.toml
[tool.pytest.ini_options]
DJANGO_SETTINGS_MODULE = "myproject.settings.test"
addopts = "-ra -q --strict-markers"
testpaths = ["tests/unit", "tests/workflow", "tests/django"]
```

```python
# settings/test.py
from .base import *  # noqa: F403

DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": ":memory:",
    }
}
```

---

## Marks

```python
# Fast: no DB access
def test_parse_request_body_validates_with_pydantic() -> None: ...

# Needs DB
@pytest.mark.django_db
def test_repository_saves_and_retrieves_order() -> None: ...

# Needs DB + transactions
@pytest.mark.django_db(transaction=True)
def test_atomic_rollback_on_partial_failure() -> None: ...
```

Use `django_db` only where the test genuinely needs the ORM.
Pure domain logic and Pydantic validation tests need no mark.

---

## Fixtures

```python
# tests/django/conftest.py
import pytest
from django.test import Client

from myapp.infrastructure.db.repositories import DjangoOrderRepository
from myapp.domain.services import OrderService


@pytest.fixture
def client() -> Client:
    return Client()


@pytest.fixture
def auth_client(client: Client, django_user_model) -> Client:
    user = django_user_model.objects.create_user(
        username="testuser", password="password"
    )
    client.force_login(user)
    return client


@pytest.fixture
def order_repository() -> DjangoOrderRepository:
    return DjangoOrderRepository()


@pytest.fixture
def order_service(order_repository: DjangoOrderRepository) -> OrderService:
    return OrderService(repository=order_repository)
```

---

## View Tests (Django Test Client)

Test views through the test client — this is the right level for Django.
You are testing the full stack: URL routing → view → service → repository → DB.

```python
import json
import pytest
from django.test import Client


@pytest.mark.django_db
def test_create_order_returns_201(client: Client) -> None:
    payload = {"customer_id": 1, "sku": "WIDGET-A", "quantity": 2}

    response = client.post(
        "/orders/",
        data=json.dumps(payload),
        content_type="application/json",
    )

    assert response.status_code == 201
    data = response.json()
    assert data["status"] == "pending"
    assert "id" in data


@pytest.mark.django_db
def test_create_order_rejects_invalid_payload(client: Client) -> None:
    payload = {"customer_id": -1, "sku": "", "quantity": 0}

    response = client.post(
        "/orders/",
        data=json.dumps(payload),
        content_type="application/json",
    )

    assert response.status_code == 422
    assert "errors" in response.json()


@pytest.mark.django_db
def test_get_nonexistent_order_returns_404(client: Client) -> None:
    response = client.get("/orders/9999/")
    assert response.status_code == 404
```

---

## Repository Tests

Test the repository directly when the view test doesn't cover a specific
ORM behaviour (bulk operations, complex filters, transactions):

```python
import pytest
from myapp.domain.models import Order
from myapp.infrastructure.db.repositories import DjangoOrderRepository


@pytest.mark.django_db
def test_repository_returns_none_for_missing_order(
    order_repository: DjangoOrderRepository,
) -> None:
    result = order_repository.get(order_id=9999)
    assert result is None


@pytest.mark.django_db
def test_repository_list_by_status_excludes_other_statuses(
    order_repository: DjangoOrderRepository,
) -> None:
    order_repository.save(Order(id=1, customer_id=1, status="pending", total_cents=500))
    order_repository.save(Order(id=2, customer_id=1, status="shipped", total_cents=500))

    pending = order_repository.list_by_status("pending")

    assert len(pending) == 1
    assert pending[0].status == "pending"


@pytest.mark.django_db(transaction=True)
def test_save_rolls_back_on_integrity_error(
    order_repository: DjangoOrderRepository,
) -> None:
    from django.db import IntegrityError
    import pytest

    with pytest.raises(IntegrityError):
        order_repository.save_with_duplicate_id(order_id=1)

    # Verify DB is clean
    assert order_repository.get(order_id=1) is None
```

---

## Service Tests

Test service logic through the real repository where the scenario is
too complex for a view test but needs DB state:

```python
@pytest.mark.django_db
def test_service_raises_when_order_not_found(
    order_service: OrderService,
) -> None:
    from myapp.domain.services import OrderNotFoundError

    with pytest.raises(OrderNotFoundError):
        order_service.approve(order_id=9999)


@pytest.mark.django_db
def test_service_approve_persists_status_change(
    order_service: OrderService,
    order_repository: DjangoOrderRepository,
) -> None:
    order = order_repository.save(
        Order(id=1, customer_id=1, status="pending", total_cents=500)
    )

    order_service.approve(order.id)

    refreshed = order_repository.get(order.id)
    assert refreshed is not None
    assert refreshed.status == "approved"
```

---

## Domain / Pure Logic Tests (No DB)

Domain logic and Pydantic validation need no database — test them directly:

```python
def test_create_order_request_rejects_zero_quantity() -> None:
    from pydantic import ValidationError
    from myapp.views.orders import CreateOrderRequest

    with pytest.raises(ValidationError):
        CreateOrderRequest(customer_id=1, sku="WIDGET-A", quantity=0)


def test_order_total_cents_sums_lines() -> None:
    from myapp.domain.rules import total_cents
    from myapp.domain.models import OrderLine

    lines = [
        OrderLine(sku="A", quantity=2, unit_price_cents=300),
        OrderLine(sku="B", quantity=1, unit_price_cents=100),
    ]
    assert total_cents(lines) == 700
```

---

## Test Data — ORM Factories

Use `factory_boy` for Django model fixtures when view/repository tests
need DB rows that aren't the focus of the assertion:

```python
# tests/factories.py
import factory
from myapp.infrastructure.db.models import Order as OrderORM


class OrderFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = OrderORM

    customer_id = factory.Sequence(lambda n: n + 1)
    status = "pending"
    total_cents = 500


# In test
@pytest.mark.django_db
def test_list_pending_orders_excludes_shipped(client: Client) -> None:
    OrderFactory.create(status="pending")
    OrderFactory.create(status="shipped")

    response = client.get("/orders/?status=pending")

    assert response.status_code == 200
    assert len(response.json()["orders"]) == 1
```

---

## What NOT to Test Through the View

- ORM query correctness → test the repository directly
- Pure domain rules → test the function directly
- Pydantic schema validation → test the schema directly

The view test's job is: routing works, auth is enforced, status codes are correct,
response shape is right. Business logic correctness belongs one layer down.
