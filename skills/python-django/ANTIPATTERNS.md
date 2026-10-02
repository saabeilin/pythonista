# Django Anti-Patterns

Patterns that look reasonable in Django but cause real pain at scale.

---

## The DRF Trap

### ❌ Reaching for DRF

```python
# BAD — DRF serializer doing validation AND serialisation AND ORM calls
from rest_framework import serializers

class OrderSerializer(serializers.ModelSerializer):
    class Meta:
        model = Order
        fields = ["id", "customer_id", "status"]
```

DRF serializers conflate three concerns: schema validation, data transformation,
and ORM coupling. They make testing harder, not easier.

```python
# GOOD — Pydantic for validation, explicit mapping for serialisation
class CreateOrderRequest(BaseModel):
    customer_id: int = Field(gt=0)
    sku: str = Field(min_length=1)
    quantity: int = Field(ge=1)

def order_to_dict(order: Order) -> dict:
    return {"id": order.id, "status": order.status, "total_cents": order.total_cents}
```

---

## Views

### ❌ Business logic in views

```python
# BAD — the view is doing domain work
def create_order(request: HttpRequest) -> JsonResponse:
    data = json.loads(request.body)
    if data["quantity"] <= 0:
        return JsonResponse({"error": "bad quantity"}, status=400)
    if not Customer.objects.filter(pk=data["customer_id"]).exists():
        return JsonResponse({"error": "no customer"}, status=404)
    order = Order.objects.create(**data)
    send_confirmation_email(order)
    return JsonResponse({"id": order.pk})
```

```python
# GOOD — view delegates everything
def create_order(request: HttpRequest) -> JsonResponse:
    payload, error = parse_body(request, CreateOrderRequest)
    if error:
        return error
    order = order_service.create(payload.customer_id, payload.sku, payload.quantity)
    return created(order_to_dict(order))
```

---

### ❌ ORM queries in views

```python
# BAD — view directly queries the ORM
def order_detail(request: HttpRequest, order_id: int) -> JsonResponse:
    try:
        order = Order.objects.select_related("customer").get(pk=order_id)
    except Order.DoesNotExist:
        return JsonResponse({"error": "not found"}, status=404)
    return JsonResponse({"id": order.pk, "customer": order.customer.name})
```

The view now knows about ORM internals, `select_related`, and the ORM model
shape. Any schema change breaks the view directly.

---

### ❌ Ignoring request method in FBVs

```python
# BAD — handles all methods silently
def order_view(request, order_id):
    order = get_object_or_404(Order, pk=order_id)
    return JsonResponse({"id": order.pk})

# GOOD — explicit about accepted methods
@require_GET
def order_view(request: HttpRequest, order_id: int) -> JsonResponse: ...
```

---

## Models

### ❌ Business logic in Django models

```python
# BAD — model is doing domain work
class Order(models.Model):
    status = models.CharField(...)

    def approve(self):
        if self.status != "pending":
            raise ValueError("Can only approve pending orders")
        self.status = "approved"
        self.save()
        send_approval_email(self)   # side effect in a model!
```

Django models are persistence objects. Domain logic belongs in services,
domain rules belong in pure functions.

---

### ❌ Fat querysets used as data

```python
# BAD — returns a queryset; caller doesn't know it's lazy
def get_pending_orders(self):
    return Order.objects.filter(status="pending")   # lazy, not a list

# GOOD — evaluate at the repository boundary
def list_pending(self) -> list[DomainOrder]:
    return [self._to_domain(row) for row in Order.objects.filter(status="pending")]
```

Returning a queryset from a repository makes the caller responsible for
evaluation, filtering, and ORM awareness. It also makes mocking impossible.

---

### ❌ N+1 queries

```python
# BAD — one query per order
orders = Order.objects.filter(status="pending")
for order in orders:
    print(order.customer.name)   # N additional queries

# GOOD
orders = Order.objects.filter(status="pending").select_related("customer")
for order in orders:
    print(order.customer.name)   # 1 query total
```

Always `select_related` for ForeignKey, `prefetch_related` for M2M / reverse FK.
The Django Debug Toolbar is invaluable for catching this in development.

---

### ❌ Migrations with data logic

```python
# BAD — fragile, uses the current model state which changes over time
def forwards(apps, schema_editor):
    Order = apps.get_model("myapp", "Order")
    for order in Order.objects.all():
        order.status = order.status.lower()
        order.save()   # N queries

# GOOD — use update() and keep it simple
def forwards(apps, schema_editor):
    Order = apps.get_model("myapp", "Order")
    Order.objects.update(status=Lower("status"))
```

Data migrations that contain complex logic are a liability — they run once
and can never be easily tested or rolled back.

---

## Transactions

### ❌ `atomic()` in the service layer

```python
# BAD — service knows about transactions (infrastructure concern)
class OrderService:
    def approve(self, order_id: int) -> Order:
        with transaction.atomic():   # wrong layer
            order = self.repo.get(order_id)
            ...
```

```python
# GOOD — transaction lives in the repository
class DjangoOrderRepository:
    def save(self, order: Order) -> Order:
        with transaction.atomic():
            ...
```

---

### ❌ Signals for business logic

```python
# BAD — invisible control flow; hard to test; order of execution unclear
@receiver(post_save, sender=Order)
def on_order_saved(sender, instance, **kwargs):
    if instance.status == "approved":
        send_approval_email(instance)
        update_inventory(instance)
        notify_warehouse(instance)
```

This is business logic hidden in a framework hook. Test it? You have to
save an ORM instance and hope the signal fires. Move it to the service layer.

---

## Settings

### ❌ `os.environ` scattered through the codebase

```python
# BAD — unvalidated, untyped, invisible at startup
import os
API_KEY = os.environ.get("PAYMENT_API_KEY")   # None if not set; no error
```

```python
# GOOD — validated at startup, typed, fails fast
from myapp.infrastructure.config import AppSettings
settings = AppSettings()   # raises at import if required vars missing
```

---

### ❌ One settings file for all environments

```python
# BAD — everyone overwrites constants at the bottom; impossible to audit
DEBUG = True
...
# Local override
DEBUG = False
DATABASE_URL = "..."
```

```
# GOOD
settings/
├── base.py       # shared across all environments
├── local.py      # from .base import *
├── test.py       # from .base import * — SQLite, fast passwords
└── production.py # from .base import * — strict, no DEBUG
```
