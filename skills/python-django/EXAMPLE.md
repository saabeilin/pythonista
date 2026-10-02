# Complete Django Example

A complete worked example: an Orders API with views, ORM models, repository,
domain service, and tests. No DRF. Pydantic at the boundary.

---

## File Structure

```
myproject/
├── orders/
│   ├── domain/
│   │   ├── models.py          # Pydantic domain models
│   │   ├── ports.py           # Protocol definitions
│   │   ├── rules.py           # Pure functions
│   │   └── services.py        # Business logic
│   ├── infrastructure/
│   │   └── db/
│   │       ├── models.py      # Django ORM models
│   │       └── repositories.py
│   ├── views/
│   │   ├── utils.py           # parse_body, response helpers
│   │   └── orders.py          # FBV + CBV
│   ├── urls.py
│   ├── admin.py
│   └── apps.py
└── tests/
    ├── conftest.py
    ├── factories.py
    └── django/
        └── orders/
            ├── test_views.py
            └── test_repositories.py
```

---

## `orders/domain/models.py`

```python
from __future__ import annotations
from typing import Literal
from pydantic import BaseModel, ConfigDict, Field

Status = Literal["pending", "approved", "shipped", "cancelled"]


class OrderLine(BaseModel):
    model_config = ConfigDict(frozen=True)
    sku: str
    quantity: int = Field(ge=1)
    unit_price_cents: int = Field(ge=0)


class Order(BaseModel):
    model_config = ConfigDict(frozen=True)
    id: int | None = None    # None before first save
    customer_id: int
    status: Status = "pending"
    lines: list[OrderLine] = Field(default_factory=list)

    @property
    def total_cents(self) -> int:
        return sum(l.unit_price_cents * l.quantity for l in self.lines)
```

---

## `orders/infrastructure/db/models.py`

```python
from django.db import models


class Order(models.Model):
    customer_id = models.IntegerField(db_index=True)
    status = models.CharField(max_length=20, default="pending", db_index=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        ordering = ["-created_at"]

    def __str__(self) -> str:
        return f"Order #{self.pk} ({self.status})"


class OrderLine(models.Model):
    order = models.ForeignKey(Order, related_name="lines", on_delete=models.CASCADE)
    sku = models.CharField(max_length=50)
    quantity = models.IntegerField()
    unit_price_cents = models.IntegerField()
```

---

## `orders/infrastructure/db/repositories.py`

```python
from __future__ import annotations
from django.db import transaction
from orders.domain.models import Order as DomainOrder, OrderLine as DomainLine
from orders.infrastructure.db import models as db


class DjangoOrderRepository:

    def get(self, order_id: int) -> DomainOrder | None:
        try:
            row = db.Order.objects.prefetch_related("lines").get(pk=order_id)
        except db.Order.DoesNotExist:
            return None
        return self._to_domain(row)

    def list_by_status(self, status: str) -> list[DomainOrder]:
        rows = db.Order.objects.filter(status=status).prefetch_related("lines")
        return [self._to_domain(row) for row in rows]

    def save(self, order: DomainOrder) -> DomainOrder:
        with transaction.atomic():
            if order.id is None:
                row = db.Order.objects.create(
                    customer_id=order.customer_id,
                    status=order.status,
                )
                db.OrderLine.objects.bulk_create([
                    db.OrderLine(
                        order=row,
                        sku=line.sku,
                        quantity=line.quantity,
                        unit_price_cents=line.unit_price_cents,
                    )
                    for line in order.lines
                ])
            else:
                db.Order.objects.filter(pk=order.id).update(
                    status=order.status,
                    customer_id=order.customer_id,
                )
                row = db.Order.objects.prefetch_related("lines").get(pk=order.id)

        return self._to_domain(row)

    def _to_domain(self, row: db.Order) -> DomainOrder:
        return DomainOrder(
            id=row.pk,
            customer_id=row.customer_id,
            status=row.status,  # type: ignore[arg-type]
            lines=[
                DomainLine(
                    sku=line.sku,
                    quantity=line.quantity,
                    unit_price_cents=line.unit_price_cents,
                )
                for line in row.lines.all()
            ],
        )
```

---

## `orders/views/utils.py`

```python
import json
from django.http import HttpRequest, JsonResponse
from pydantic import BaseModel, ValidationError


def parse_body[T: BaseModel](
    request: HttpRequest,
    schema: type[T],
) -> tuple[T | None, JsonResponse | None]:
    try:
        return schema.model_validate_json(request.body), None
    except ValidationError as exc:
        return None, JsonResponse({"errors": exc.errors()}, status=422)
    except (json.JSONDecodeError, UnicodeDecodeError):
        return None, JsonResponse({"error": "invalid JSON"}, status=400)


def ok(data: dict | list) -> JsonResponse:
    return JsonResponse(data)

def created(data: dict) -> JsonResponse:
    return JsonResponse(data, status=201)

def no_content() -> JsonResponse:
    return JsonResponse({}, status=204)

def not_found(msg: str = "not found") -> JsonResponse:
    return JsonResponse({"error": msg}, status=404)
```

---

## `orders/views/orders.py`

```python
from __future__ import annotations
from django.http import HttpRequest, JsonResponse
from django.views import View
from django.views.decorators.http import require_GET, require_POST
from pydantic import BaseModel, Field

from orders.domain.services import OrderService, OrderNotFoundError
from orders.infrastructure.db.repositories import DjangoOrderRepository
from orders.views.utils import parse_body, ok, created, not_found, no_content


class CreateOrderRequest(BaseModel):
    customer_id: int = Field(gt=0)
    sku: str = Field(min_length=1, max_length=50)
    quantity: int = Field(ge=1)
    unit_price_cents: int = Field(ge=0)


def _service() -> OrderService:
    return OrderService(repository=DjangoOrderRepository())


@require_POST
def create_order(request: HttpRequest) -> JsonResponse:
    payload, error = parse_body(request, CreateOrderRequest)
    if error:
        return error

    order = _service().create(
        customer_id=payload.customer_id,
        sku=payload.sku,
        quantity=payload.quantity,
        unit_price_cents=payload.unit_price_cents,
    )
    return created({"id": order.id, "status": order.status, "total_cents": order.total_cents})


class OrderView(View):
    def setup(self, request: HttpRequest, *args: object, **kwargs: object) -> None:
        super().setup(request, *args, **kwargs)
        self._service = _service()

    def get(self, request: HttpRequest, order_id: int) -> JsonResponse:
        order = self._service.get(order_id)
        if order is None:
            return not_found()
        return ok({"id": order.id, "status": order.status, "total_cents": order.total_cents})

    def delete(self, request: HttpRequest, order_id: int) -> JsonResponse:
        try:
            self._service.cancel(order_id)
        except OrderNotFoundError:
            return not_found()
        return no_content()


@require_GET
def list_orders(request: HttpRequest) -> JsonResponse:
    status = request.GET.get("status", "pending")
    orders = _service().list_by_status(status)
    return ok({"orders": [{"id": o.id, "status": o.status} for o in orders]})
```

---

## `tests/conftest.py`

```python
import pytest
from django.test import Client
from orders.infrastructure.db.repositories import DjangoOrderRepository
from orders.domain.services import OrderService


@pytest.fixture
def client() -> Client:
    return Client()


@pytest.fixture
def order_repository() -> DjangoOrderRepository:
    return DjangoOrderRepository()


@pytest.fixture
def order_service(order_repository: DjangoOrderRepository) -> OrderService:
    return OrderService(repository=order_repository)
```

---

## `tests/factories.py`

```python
import factory
from orders.infrastructure.db.models import Order as OrderORM, OrderLine as OrderLineORM


class OrderFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = OrderORM

    customer_id = factory.Sequence(lambda n: n + 1)
    status = "pending"


class OrderLineFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = OrderLineORM

    order = factory.SubFactory(OrderFactory)
    sku = "WIDGET-A"
    quantity = 1
    unit_price_cents = 500
```

---

## `tests/django/orders/test_views.py`

```python
import json
import pytest
from django.test import Client
from tests.factories import OrderFactory, OrderLineFactory


@pytest.mark.django_db
def test_create_order_returns_201_with_id(client: Client) -> None:
    payload = {"customer_id": 1, "sku": "WIDGET-A", "quantity": 2, "unit_price_cents": 500}

    response = client.post("/api/v1/orders/", json.dumps(payload), content_type="application/json")

    assert response.status_code == 201
    data = response.json()
    assert "id" in data
    assert data["status"] == "pending"
    assert data["total_cents"] == 1000


@pytest.mark.django_db
def test_create_order_rejects_zero_quantity(client: Client) -> None:
    payload = {"customer_id": 1, "sku": "WIDGET-A", "quantity": 0, "unit_price_cents": 500}

    response = client.post("/api/v1/orders/", json.dumps(payload), content_type="application/json")

    assert response.status_code == 422
    assert "errors" in response.json()


@pytest.mark.django_db
def test_get_order_returns_200(client: Client) -> None:
    order = OrderFactory.create(status="pending")

    response = client.get(f"/api/v1/orders/{order.pk}/")

    assert response.status_code == 200
    assert response.json()["id"] == order.pk


@pytest.mark.django_db
def test_get_nonexistent_order_returns_404(client: Client) -> None:
    response = client.get("/api/v1/orders/9999/")
    assert response.status_code == 404


@pytest.mark.django_db
def test_delete_order_returns_204(client: Client) -> None:
    order = OrderFactory.create(status="pending")

    response = client.delete(f"/api/v1/orders/{order.pk}/")

    assert response.status_code == 204


@pytest.mark.django_db
def test_list_orders_filters_by_status(client: Client) -> None:
    OrderFactory.create(status="pending")
    OrderFactory.create(status="pending")
    OrderFactory.create(status="shipped")

    response = client.get("/api/v1/orders/?status=pending")

    assert response.status_code == 200
    assert len(response.json()["orders"]) == 2
```

---

## `tests/django/orders/test_repositories.py`

```python
import pytest
from orders.domain.models import Order, OrderLine
from orders.infrastructure.db.repositories import DjangoOrderRepository


@pytest.mark.django_db
def test_repository_roundtrip_preserves_lines(
    order_repository: DjangoOrderRepository,
) -> None:
    order = Order(
        customer_id=1,
        lines=[OrderLine(sku="WIDGET-A", quantity=2, unit_price_cents=500)],
    )

    saved = order_repository.save(order)
    retrieved = order_repository.get(saved.id)  # type: ignore[arg-type]

    assert retrieved is not None
    assert len(retrieved.lines) == 1
    assert retrieved.lines[0].sku == "WIDGET-A"
    assert retrieved.total_cents == 1000


@pytest.mark.django_db
def test_repository_returns_none_for_missing_id(
    order_repository: DjangoOrderRepository,
) -> None:
    assert order_repository.get(order_id=99999) is None


@pytest.mark.django_db
def test_repository_list_by_status_excludes_other_statuses(
    order_repository: DjangoOrderRepository,
) -> None:
    order_repository.save(Order(customer_id=1, status="pending", lines=[]))
    order_repository.save(Order(customer_id=1, status="shipped", lines=[]))

    result = order_repository.list_by_status("pending")

    assert len(result) == 1
    assert result[0].status == "pending"
```
