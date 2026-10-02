# Django Quick Reference

Fast lookup during implementation.

---

## View Skeletons

```python
# FBV — simple endpoint
from django.views.decorators.http import require_POST, require_GET

@require_POST
def create_order(request: HttpRequest) -> JsonResponse:
    payload, error = parse_body(request, CreateOrderRequest)
    if error:
        return error
    result = service.create(...)
    return created({"id": result.id})


# CBV — multiple methods on same resource
from django.views import View

class OrderView(View):
    def setup(self, request, *args, **kwargs):
        super().setup(request, *args, **kwargs)
        self.service = OrderService(DjangoOrderRepository())

    def get(self, request: HttpRequest, order_id: int) -> JsonResponse:
        order = self.service.get(order_id)
        return ok({"id": order.id}) if order else not_found()

    def patch(self, request: HttpRequest, order_id: int) -> JsonResponse:
        payload, error = parse_body(request, UpdateOrderRequest)
        if error:
            return error
        ...

    def delete(self, request: HttpRequest, order_id: int) -> JsonResponse:
        self.service.cancel(order_id)
        return no_content()
```

---

## parse_body Helper

```python
def parse_body[T: BaseModel](
    request: HttpRequest, schema: type[T]
) -> tuple[T | None, JsonResponse | None]:
    try:
        return schema.model_validate_json(request.body), None
    except ValidationError as exc:
        return None, JsonResponse({"errors": exc.errors()}, status=422)
    except json.JSONDecodeError:
        return None, JsonResponse({"error": "invalid JSON"}, status=400)
```

---

## ORM Patterns

```python
# Get or 404
from django.shortcuts import get_object_or_404
row = get_object_or_404(OrderORM, pk=order_id)

# Get or None
try:
    row = OrderORM.objects.get(pk=order_id)
except OrderORM.DoesNotExist:
    row = None

# Filter with related
rows = OrderORM.objects.filter(
    status="pending"
).select_related("customer").prefetch_related("lines")

# Bulk create
OrderLineORM.objects.bulk_create(line_instances)

# Bulk update
OrderORM.objects.filter(status="pending").update(status="processing")

# update_or_create
row, created = OrderORM.objects.update_or_create(
    pk=order.id,
    defaults={"status": order.status, "total_cents": order.total_cents},
)

# Exists check
OrderORM.objects.filter(customer_id=cid, status="pending").exists()

# Aggregate
from django.db.models import Sum, Count
total = OrderORM.objects.aggregate(total=Sum("total_cents"))["total"] or 0

# Annotations
from django.db.models import F, ExpressionWrapper, IntegerField
qs = OrderORM.objects.annotate(
    line_count=Count("lines"),
)
```

---

## Transactions

```python
from django.db import transaction

# Atomic block in repository
with transaction.atomic():
    row = OrderORM.objects.create(...)
    OrderLineORM.objects.bulk_create([...])

# Select for update
with transaction.atomic():
    row = OrderORM.objects.select_for_update().get(pk=order_id)

# on_commit hook — run after transaction commits
transaction.on_commit(lambda: send_confirmation_email.delay(order_id))
```

---

## URLs

```python
# urls.py
from django.urls import path, include
from myapp.views import orders

app_name = "orders"

urlpatterns = [
    path("", orders.create_order, name="create"),
    path("<int:order_id>/", orders.OrderView.as_view(), name="detail"),
]

# Reverse
from django.urls import reverse
url = reverse("orders:detail", kwargs={"order_id": 1})
```

---

## pytest-django

```python
@pytest.mark.django_db
def test_something(client: Client) -> None: ...

@pytest.mark.django_db(transaction=True)
def test_with_transactions() -> None: ...

# Common fixtures (pytest-django built-ins)
# client          — Django test client
# admin_client    — Logged-in admin test client
# rf              — RequestFactory
# db              — DB access without transaction reset
# django_db_setup — override to use real DB
```

---

## Settings Split

```
settings/
├── base.py
├── local.py      # from .base import *
├── test.py       # from .base import *; DATABASES = sqlite :memory:
└── production.py # from .base import *
```

```bash
# Run with specific settings
DJANGO_SETTINGS_MODULE=myproject.settings.test pytest
```

---

## Celery Task Skeleton

```python
@shared_task(bind=True, max_retries=3, default_retry_delay=60)
def my_task(self, entity_id: int) -> None:
    try:
        service.process(entity_id)
    except Exception as exc:
        raise self.retry(exc=exc)

# Dispatch
my_task.delay(entity_id=42)
my_task.apply_async(args=[42], countdown=30)
```

---

## Checklist

```
- [ ] No DRF imports
- [ ] Views: parse → delegate → respond only
- [ ] ORM imports only in infrastructure/db/
- [ ] Leaked ORM models commented # ORM model — boundary exception
- [ ] Querysets evaluated before leaving repository (list() or iteration)
- [ ] atomic() in repository, not service or view
- [ ] select_related / prefetch_related at query site
- [ ] ruff check + ty check pass
- [ ] Tests use @pytest.mark.django_db
```
