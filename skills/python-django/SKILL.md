---
name: python-django
description: >
  Django-specific patterns and architecture for production codebases. Use this
  skill for any task involving Django — views, models, ORM queries, URLs, settings,
  middleware, admin, migrations, or testing with pytest-django. Use it when someone
  asks how to structure a Django app, handle a request without DRF, write a
  repository with the ORM, validate with Pydantic in a Django view, manage
  transactions, or test a Django endpoint. Always active alongside
  senior-pythonista — never in isolation. Do NOT load python-hexagonal for
  Django work — Django requires pragmatic compromise, and this skill encodes
  where those compromises are acceptable. It overrides python-hexagonal wherever
  the two disagree.
---

# python-django

Django patterns for production codebases. Django is a framework with strong
opinions, and fighting them has a cost. This skill encodes where we hold the
hexagonal boundary, where we let it slide, and why.

Assumes: `senior-pythonista` is active. `python-hexagonal` does **not** apply
here — where it and this skill disagree, this skill wins.

---

## The Django Compromise

Django's ORM, admin, migrations, and signal system all assume that models
are central and shared. Strict hexagonal architecture fights this at every turn.

Our position:

> **Try** to keep Django models inside the repository layer.
> **Accept** that this boundary will occasionally leak.
> **Never** put business logic in views or models.
> **Always** validate at the boundary with Pydantic.

The rule is a recommendation enforced by discipline, not by the framework.
When a Django model escapes the repository, note it — don't silently normalise it.

---

## Project Structure

```
myapp/
├── domain/
│   ├── models.py          # Pydantic domain models (frozen) — NOT Django models
│   ├── ports.py           # Protocol definitions
│   └── services.py        # Business logic — no Django imports here
├── infrastructure/
│   ├── db/
│   │   ├── models.py      # Django ORM models
│   │   └── repositories.py  # ORM queries, returns domain models at boundary
│   └── config.py          # pydantic-settings for non-Django config
├── views/
│   ├── orders.py          # FBV or CBV — thin, no logic
│   └── utils.py           # parse_body(), json_response() helpers
├── urls.py
├── admin.py
└── apps.py
```

Django ORM models live in `infrastructure/db/models.py`.
Domain Pydantic models live in `domain/models.py`.
Views know about domain models; they do not import ORM models directly.

---

## Views — No DRF, Pydantic at the Boundary

We do not use DRF. Views parse requests with Pydantic, call a service or
use case, and return a `JsonResponse`. Keep views thin — they are adapters.

### Function-Based Views (simple endpoints)

```python
# views/orders.py
import json
from django.http import HttpRequest, JsonResponse
from django.views.decorators.http import require_POST
from pydantic import BaseModel, Field, ValidationError

from myapp.domain.services import OrderService
from myapp.infrastructure.db.repositories import DjangoOrderRepository


class CreateOrderRequest(BaseModel):
    customer_id: int = Field(gt=0)
    sku: str = Field(min_length=1)
    quantity: int = Field(ge=1)


@require_POST
def create_order(request: HttpRequest) -> JsonResponse:
    try:
        payload = CreateOrderRequest.model_validate_json(request.body)
    except ValidationError as exc:
        return JsonResponse({"errors": exc.errors()}, status=422)

    service = OrderService(repository=DjangoOrderRepository())
    order = service.create(
        customer_id=payload.customer_id,
        sku=payload.sku,
        quantity=payload.quantity,
    )
    return JsonResponse({"id": order.id, "status": order.status}, status=201)
```

### Class-Based Views (CRUD resources, multiple methods)

Use CBVs when an endpoint handles multiple HTTP methods on the same resource:

```python
from django.views import View


class OrderView(View):
    def setup(self, request: HttpRequest, *args: object, **kwargs: object) -> None:
        super().setup(request, *args, **kwargs)
        self.service = OrderService(repository=DjangoOrderRepository())

    def get(self, request: HttpRequest, order_id: int) -> JsonResponse:
        order = self.service.get(order_id)
        if order is None:
            return JsonResponse({"error": "not found"}, status=404)
        return JsonResponse({"id": order.id, "status": order.status})

    def delete(self, request: HttpRequest, order_id: int) -> JsonResponse:
        self.service.cancel(order_id)
        return JsonResponse({}, status=204)
```

### Shared View Utilities

```python
# views/utils.py
import json
from django.http import HttpRequest, JsonResponse
from pydantic import BaseModel, ValidationError


def parse_body[T: BaseModel](request: HttpRequest, schema: type[T]) -> tuple[T | None, JsonResponse | None]:
    """Parse and validate request body. Returns (payload, None) or (None, error_response)."""
    try:
        return schema.model_validate_json(request.body), None
    except ValidationError as exc:
        return None, JsonResponse({"errors": exc.errors()}, status=422)
    except json.JSONDecodeError:
        return None, JsonResponse({"error": "invalid JSON"}, status=400)
```

---

## Repository Pattern — ORM Lives Here

The repository is where Django ORM is used freely. It is the only layer
that imports ORM models. The public interface returns domain Pydantic models.

```python
# infrastructure/db/repositories.py
from django.db import transaction
from myapp.domain.models import Order          # Pydantic domain model
from myapp.domain.ports import OrderRepository  # Protocol
from myapp.infrastructure.db import models as db  # ORM models


class DjangoOrderRepository:
    """Implements OrderRepository using Django ORM."""

    def get(self, order_id: int) -> Order | None:
        try:
            row = db.Order.objects.get(pk=order_id)
        except db.Order.DoesNotExist:
            return None
        return self._to_domain(row)

    def list_by_status(self, status: str) -> list[Order]:
        rows = db.Order.objects.filter(status=status).select_related("customer")
        return [self._to_domain(row) for row in rows]

    def save(self, order: Order) -> Order:
        with transaction.atomic():
            row, _ = db.Order.objects.update_or_create(
                pk=order.id,
                defaults={
                    "customer_id": order.customer_id,
                    "status": order.status,
                    "total_cents": order.total_cents,
                },
            )
        return self._to_domain(row)

    def _to_domain(self, row: db.Order) -> Order:
        """Convert ORM row to domain model. Never expose this outside the repo."""
        return Order(
            id=row.pk,
            customer_id=row.customer_id,
            status=row.status,
            total_cents=row.total_cents,
        )
```

### When a Django Model Leaks (acceptable cases)

These are the agreed exceptions where a Django model escaping the repository
is acceptable:

- **Django admin** — admin classes directly reference ORM models; this is expected
- **Templates** — if rendering server-side HTML, ORM models in template context is fine
- **Celery tasks** — pass PKs across task boundaries, re-fetch inside the task
- **Django signals** — signal handlers receive ORM instances; convert to domain at the top of the handler

When this happens, add a comment: `# ORM model — repository boundary not enforced here`.

---

## Transactions

Move `transaction.atomic()` to the repository, not the view or service.
The service layer should be transaction-unaware:

```python
# ✅ In repository
def save_with_lines(self, order: Order, lines: list[OrderLine]) -> Order:
    with transaction.atomic():
        row = db.Order.objects.create(...)
        db.OrderLine.objects.bulk_create([...])
    return self._to_domain(row)

# ❌ In service — leaks infrastructure concern into domain
def create_order(self, ...) -> Order:
    with transaction.atomic():   # wrong layer
        ...
```

For select-for-update patterns:

```python
def get_for_update(self, order_id: int) -> Order | None:
    with transaction.atomic():
        try:
            row = db.Order.objects.select_for_update().get(pk=order_id)
        except db.Order.DoesNotExist:
            return None
        return self._to_domain(row)
```

---

## ORM Best Practices

```python
# Always select_related / prefetch_related at the query site — never in domain
rows = db.Order.objects.filter(
    status="pending"
).select_related("customer").prefetch_related("lines")

# Bulk operations — never loop-save
db.OrderLine.objects.bulk_create(line_rows, update_conflicts=True, ...)
db.Order.objects.filter(status="pending").update(status="processing")

# Force queryset evaluation at the repository boundary — never return a queryset
return list(db.Order.objects.filter(...))   # ✅ evaluated
return db.Order.objects.filter(...)         # ❌ lazy — leaks ORM into caller

# Use .only() for read-heavy list endpoints
rows = db.Order.objects.filter(status=status).only("id", "status", "total_cents")
```

---

## Async Views

Use async where the handler does async I/O (external HTTP, async cache).
Django ORM is sync — do not `await` ORM calls without `sync_to_async`:

```python
from asgiref.sync import sync_to_async
from django.views import View


class OrderView(View):
    async def get(self, request: HttpRequest, order_id: int) -> JsonResponse:
        # ORM must be wrapped
        order = await sync_to_async(self.service.get)(order_id)
        if order is None:
            return JsonResponse({"error": "not found"}, status=404)
        return JsonResponse({"id": order.id})
```

Prefer sync views unless you have a concrete async I/O reason.
Mixed sync/async in the same codebase is fine — Django handles both.

---

## Settings

Use `pydantic-settings` for any config that isn't Django-native:

```python
# infrastructure/config.py
from pydantic import Field
from pydantic_settings import BaseSettings
from pydantic import ConfigDict


class AppSettings(BaseSettings):
    model_config = ConfigDict(env_file=".env", frozen=True)

    payment_api_key: str = Field(alias="PAYMENT_API_KEY")
    feature_new_checkout: bool = Field(default=False, alias="FEATURE_NEW_CHECKOUT")
```

Django's own settings (`DATABASES`, `INSTALLED_APPS`, etc.) stay in `settings.py`.
Application-level config lives in `AppSettings`. Never read `os.environ` directly.

---

## Testing

See [TESTING.md](./TESTING.md) for full pytest-django patterns.

Short version:
- `pytest-django` with `@pytest.mark.django_db`
- SQLite in tests — fast, no external dependency
- Django test client for view tests — no need to test below HTTP for Django
- Real ORM in tests — no repository mocking needed since the DB is fast and isolated

---

## Checklist

- [ ] No DRF imports anywhere
- [ ] Views contain zero business logic
- [ ] Request bodies validated with Pydantic — not Django forms
- [ ] ORM model imports restricted to `infrastructure/db/`
- [ ] Any ORM model that escapes is commented `# ORM model — boundary exception`
- [ ] Querysets evaluated (via `list()` or iteration) before leaving repository
- [ ] `transaction.atomic()` at repository level, not view or service
- [ ] `select_related` / `prefetch_related` at query site
- [ ] `ruff check` and `ty check` pass

---

## References

| File | Load when… |
|---|---|
| [PATTERNS.md](./PATTERNS.md) | URL routing, admin, middleware, Celery, settings patterns |
| [ANTIPATTERNS.md](./ANTIPATTERNS.md) | Reviewing Django code or fighting framework pull |
| [TESTING.md](./TESTING.md) | Writing pytest-django tests, fixtures, test client usage |
| [EXAMPLE.md](./EXAMPLE.md) | Complete worked Django app with views, repo, and tests |
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | Fast ORM, URL, and view syntax lookup |
