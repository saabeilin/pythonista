# Django Patterns

Common implementation patterns. Load when working on URLs, admin, middleware,
Celery, or multi-app structure.

---

## URL Organisation

```python
# myapp/urls.py — app-level
from django.urls import path
from myapp.views import orders, customers

urlpatterns = [
    path("orders/", orders.create_order, name="order-create"),
    path("orders/<int:order_id>/", orders.OrderView.as_view(), name="order-detail"),
    path("customers/<int:customer_id>/orders/", orders.CustomerOrdersView.as_view()),
]

# project/urls.py — root
from django.urls import path, include

urlpatterns = [
    path("api/v1/", include("myapp.urls")),
    path("admin/", admin.site.urls),
]
```

Namespace app URLs with `app_name` when multiple apps share a project:

```python
# myapp/urls.py
app_name = "orders"
urlpatterns = [...]

# Reverse: reverse("orders:order-detail", kwargs={"order_id": 1})
```

---

## Response Helpers

Centralise response shaping — views should not construct dicts inline:

```python
# views/utils.py
from django.http import JsonResponse
from pydantic import BaseModel


def ok(data: dict | list, status: int = 200) -> JsonResponse:
    return JsonResponse(data, status=status)


def created(data: dict) -> JsonResponse:
    return JsonResponse(data, status=201)


def no_content() -> JsonResponse:
    return JsonResponse({}, status=204)


def not_found(message: str = "not found") -> JsonResponse:
    return JsonResponse({"error": message}, status=404)


def unprocessable(errors: list) -> JsonResponse:
    return JsonResponse({"errors": errors}, status=422)


def server_error(message: str = "internal server error") -> JsonResponse:
    return JsonResponse({"error": message}, status=500)
```

---

## Authentication

For session-based auth (Django default):

```python
from django.contrib.auth.decorators import login_required
from django.utils.decorators import method_decorator

# FBV
@login_required
@require_GET
def my_view(request: HttpRequest) -> JsonResponse: ...

# CBV
@method_decorator(login_required, name="dispatch")
class MyView(View): ...
```

For token-based auth without DRF, use a simple middleware or decorator:

```python
# views/auth.py
import functools
from django.http import HttpRequest, JsonResponse
from myapp.infrastructure.db.repositories import DjangoTokenRepository


def require_token(view_func):
    @functools.wraps(view_func)
    def wrapper(request: HttpRequest, *args, **kwargs):
        token = request.headers.get("Authorization", "").removeprefix("Bearer ")
        if not DjangoTokenRepository().is_valid(token):
            return JsonResponse({"error": "unauthorized"}, status=401)
        return view_func(request, *args, **kwargs)
    return wrapper
```

---

## Django Admin

Admin is one of the agreed ORM-model-leak zones. Use it freely:

```python
# admin.py
from django.contrib import admin
from myapp.infrastructure.db.models import Order, OrderLine


class OrderLineInline(admin.TabularInline):
    model = OrderLine
    extra = 0
    readonly_fields = ("sku", "quantity", "unit_price_cents")


@admin.register(Order)
class OrderAdmin(admin.ModelAdmin):
    list_display = ("id", "customer_id", "status", "total_cents", "created_at")
    list_filter = ("status",)
    search_fields = ("customer_id",)
    readonly_fields = ("created_at", "updated_at")
    inlines = [OrderLineInline]

    def has_delete_permission(self, request, obj=None):
        return False   # Never delete orders from admin
```

---

## Middleware

```python
# infrastructure/middleware.py
import time
import logging

logger = logging.getLogger(__name__)


class RequestLoggingMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        start = time.monotonic()
        response = self.get_response(request)
        duration_ms = (time.monotonic() - start) * 1000
        logger.info(
            "http.request",
            extra={
                "method": request.method,
                "path": request.path,
                "status": response.status_code,
                "duration_ms": round(duration_ms, 2),
            },
        )
        return response


# settings.py
MIDDLEWARE = [
    "myapp.infrastructure.middleware.RequestLoggingMiddleware",
    ...
]
```

---

## Celery

Celery tasks receive primitive arguments — always pass PKs, never model instances.
Re-fetch from the DB inside the task:

```python
# tasks.py
from celery import shared_task
import logging

logger = logging.getLogger(__name__)


@shared_task(bind=True, max_retries=3, default_retry_delay=60)
def process_order_task(self, order_id: int) -> None:
    from myapp.infrastructure.db.repositories import DjangoOrderRepository
    from myapp.domain.services import OrderService

    repo = DjangoOrderRepository()
    service = OrderService(repository=repo)

    try:
        service.process(order_id)
    except Exception as exc:
        logger.error("Order processing failed: %s", exc, exc_info=True)
        raise self.retry(exc=exc)
```

```python
# celery.py (project root)
import os
from celery import Celery

os.environ.setdefault("DJANGO_SETTINGS_MODULE", "myproject.settings")
app = Celery("myproject")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()
```

```python
# settings.py
CELERY_BROKER_URL = env("CELERY_BROKER_URL")  # redis:// or amqp://
CELERY_RESULT_BACKEND = env("CELERY_RESULT_BACKEND")
CELERY_TASK_SERIALIZER = "json"
CELERY_ACCEPT_CONTENT = ["json"]
CELERY_TASK_TRACK_STARTED = True
```

---

## Signals (Use Sparingly)

Signals are a last resort — they make control flow invisible. Prefer explicit
service calls. When you must use them, convert ORM instances to domain
objects immediately:

```python
# signals.py
from django.db.models.signals import post_save
from django.dispatch import receiver
from myapp.infrastructure.db.models import Order as OrderORM
from myapp.infrastructure.db.repositories import DjangoOrderRepository


@receiver(post_save, sender=OrderORM)
def on_order_saved(sender, instance: OrderORM, created: bool, **kwargs) -> None:
    if not created:
        return
    # ORM model — repository boundary not enforced here
    repo = DjangoOrderRepository()
    order = repo._to_domain(instance)   # convert immediately
    # ... now work with domain model only
```

---

## Multi-App Projects

When a Django project has multiple apps, keep cross-app imports flowing
through domain models and services — never import ORM models from another app:

```python
# ✅ Cross-app through domain
from orders.domain.models import Order          # Pydantic model — fine
from orders.domain.services import OrderService # Service — fine

# ❌ Cross-app through ORM
from orders.infrastructure.db.models import Order  # ORM — never
```

Each app owns its ORM models completely. Shared data flows through domain
models or explicit service calls.
