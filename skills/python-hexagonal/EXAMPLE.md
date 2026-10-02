# Complete Example

A fully worked domain module demonstrating every principle in this skill.
Use this as a reference when starting a new module from scratch.

This is a module inside a modulith, so the ports are ABCs and the adapters name
them in their bases. For a library, or anywhere the implementer must not have
to import the port, declare the same ports as Protocols instead — see section 1
of the skill.

The example models a simple **fulfilment service** — realistic enough to
show real decisions without domain-specific complexity.

---

## Directory Structure

```
src/
└── fulfilment/
    ├── __init__.py
    ├── models.py        # Pydantic domain models
    ├── ports.py         # Protocol definitions
    ├── services.py      # Business logic
    └── rules.py         # Pure functions

tests/
├── fakes/
│   └── repositories.py  # In-memory adapters
└── fulfilment/
    ├── conftest.py
    └── test_services.py
```

---

## `src/fulfilment/models.py`

```python
"""Domain models for the fulfilment service."""

from __future__ import annotations

from typing import Literal

from pydantic import BaseModel, ConfigDict, Field, field_validator

Status = Literal["pending", "picking", "shipped", "cancelled"]


class OrderLine(BaseModel):
    model_config = ConfigDict(frozen=True)

    sku: str = Field(min_length=1, max_length=50)
    quantity: int = Field(ge=1)
    unit_price_cents: int = Field(ge=0)

    @field_validator("sku")
    @classmethod
    def normalise_sku(cls, v: str) -> str:
        return v.upper().strip()


class Order(BaseModel):
    model_config = ConfigDict(frozen=True)

    id: int = Field(gt=0)
    customer_id: int = Field(gt=0)
    lines: list[OrderLine]
    status: Status = "pending"

    @property
    def total_cents(self) -> int:
        return sum(l.unit_price_cents * l.quantity for l in self.lines)
```

---

## `src/fulfilment/ports.py`

```python
"""Port definitions — all I/O enters the domain through these."""

from __future__ import annotations

from abc import ABC, abstractmethod
from collections.abc import Sequence

from .models import Order


class OrderRepository(ABC):
    @abstractmethod
    def get(self, order_id: int) -> Order | None: ...

    @abstractmethod
    def save(self, order: Order) -> None: ...

    @abstractmethod
    def list_by_status(self, status: str) -> Sequence[Order]: ...


class StockChecker(ABC):
    @abstractmethod
    def available(self, sku: str) -> int: ...


class Notifier(ABC):
    @abstractmethod
    def notify_shipped(self, order: Order) -> None: ...
```

---

## `src/fulfilment/rules.py`

```python
"""Pure business rules — no I/O, no side effects, trivially testable."""

from __future__ import annotations

from collections.abc import Sequence

from .models import Order, OrderLine


def total_cents(lines: Sequence[OrderLine]) -> int:
    """Sum line totals."""
    return sum(l.unit_price_cents * l.quantity for l in lines)


def can_ship(order: Order) -> bool:
    """An order can ship only if it is in picking state."""
    return order.status == "picking"


def can_cancel(order: Order) -> bool:
    return order.status in ("pending", "picking")
```

---

## `src/fulfilment/services.py`

```python
"""Fulfilment domain service — orchestrates ports and rules."""

from __future__ import annotations

import logging

from .models import Order
from .ports import Notifier, OrderRepository, StockChecker
from .rules import can_cancel, can_ship

logger = logging.getLogger(__name__)


class InsufficientStockError(Exception):
    pass


class InvalidTransitionError(Exception):
    pass


class FulfilmentService:
    def __init__(
        self,
        orders: OrderRepository,
        stock: StockChecker,
        notifier: Notifier,
    ) -> None:
        self._orders = orders
        self._stock = stock
        self._notifier = notifier

    def start_picking(self, order_id: int) -> Order:
        order = self._require_order(order_id)
        if order.status != "pending":
            raise InvalidTransitionError(
                f"Order {order_id} is {order.status!r}, expected 'pending'"
            )
        for line in order.lines:
            available = self._stock.available(line.sku)
            if available < line.quantity:
                raise InsufficientStockError(
                    f"SKU {line.sku}: need {line.quantity}, have {available}"
                )
        updated = order.model_copy(update={"status": "picking"})
        self._orders.save(updated)
        logger.info("Order %s moved to picking", order_id)
        return updated

    def ship(self, order_id: int) -> Order:
        order = self._require_order(order_id)
        if not can_ship(order):
            raise InvalidTransitionError(
                f"Order {order_id} cannot be shipped from status {order.status!r}"
            )
        shipped = order.model_copy(update={"status": "shipped"})
        self._orders.save(shipped)
        self._notifier.notify_shipped(shipped)
        return shipped

    def cancel(self, order_id: int) -> Order:
        order = self._require_order(order_id)
        if not can_cancel(order):
            raise InvalidTransitionError(
                f"Order {order_id} cannot be cancelled from status {order.status!r}"
            )
        cancelled = order.model_copy(update={"status": "cancelled"})
        self._orders.save(cancelled)
        return cancelled

    def _require_order(self, order_id: int) -> Order:
        order = self._orders.get(order_id)
        if order is None:
            raise ValueError(f"Order {order_id} not found")
        return order
```

---

## `tests/fakes/repositories.py`

```python
"""In-memory adapters for use in tests. Import from here — never from src/."""

from __future__ import annotations

from collections.abc import Sequence

from src.fulfilment.models import Order
from src.fulfilment.ports import Notifier, OrderRepository, StockChecker


class InMemoryOrderRepository(OrderRepository):
    def __init__(self) -> None:
        self._store: dict[int, Order] = {}

    def get(self, order_id: int) -> Order | None:
        return self._store.get(order_id)

    def save(self, order: Order) -> None:
        self._store[order.id] = order

    def list_by_status(self, status: str) -> Sequence[Order]:
        return [o for o in self._store.values() if o.status == status]


class InMemoryStockChecker(StockChecker):
    def __init__(self, stock: dict[str, int] | None = None) -> None:
        self._stock: dict[str, int] = stock or {}

    def set(self, sku: str, qty: int) -> None:
        self._stock[sku] = qty

    def available(self, sku: str) -> int:
        return self._stock.get(sku, 0)


class InMemoryNotifier(Notifier):
    def __init__(self) -> None:
        self.shipped: list[Order] = []

    def notify_shipped(self, order: Order) -> None:
        self.shipped.append(order)
```

---

## `tests/fulfilment/conftest.py`

```python
import pytest

from src.fulfilment.models import Order, OrderLine
from src.fulfilment.services import FulfilmentService
from tests.fakes.repositories import (
    InMemoryNotifier,
    InMemoryOrderRepository,
    InMemoryStockChecker,
)


@pytest.fixture
def orders() -> InMemoryOrderRepository:
    return InMemoryOrderRepository()


@pytest.fixture
def stock() -> InMemoryStockChecker:
    return InMemoryStockChecker()


@pytest.fixture
def notifier() -> InMemoryNotifier:
    return InMemoryNotifier()


@pytest.fixture
def service(
    orders: InMemoryOrderRepository,
    stock: InMemoryStockChecker,
    notifier: InMemoryNotifier,
) -> FulfilmentService:
    return FulfilmentService(orders, stock, notifier)


@pytest.fixture
def pending_order(orders: InMemoryOrderRepository) -> Order:
    order = Order(
        id=1,
        customer_id=42,
        lines=[OrderLine(sku="WIDGET-A", quantity=2, unit_price_cents=500)],
    )
    orders.save(order)
    return order
```

---

## `tests/fulfilment/test_services.py`

```python
import pytest

from src.fulfilment.models import Order
from src.fulfilment.services import (
    FulfilmentService,
    InsufficientStockError,
    InvalidTransitionError,
)
from tests.fakes.repositories import (
    InMemoryNotifier,
    InMemoryOrderRepository,
    InMemoryStockChecker,
)


# ── start_picking ────────────────────────────────────────────────────────────

def test_start_picking_transitions_to_picking(
    service: FulfilmentService,
    orders: InMemoryOrderRepository,
    stock: InMemoryStockChecker,
    pending_order: Order,
) -> None:
    stock.set("WIDGET-A", 10)
    result = service.start_picking(pending_order.id)
    assert result.status == "picking"
    assert orders.get(pending_order.id).status == "picking"  # type: ignore[union-attr]


def test_start_picking_raises_when_insufficient_stock(
    service: FulfilmentService,
    stock: InMemoryStockChecker,
    pending_order: Order,
) -> None:
    stock.set("WIDGET-A", 1)  # need 2
    with pytest.raises(InsufficientStockError, match="WIDGET-A"):
        service.start_picking(pending_order.id)


def test_start_picking_raises_for_non_pending_order(
    service: FulfilmentService,
    orders: InMemoryOrderRepository,
    stock: InMemoryStockChecker,
    pending_order: Order,
) -> None:
    stock.set("WIDGET-A", 10)
    service.start_picking(pending_order.id)   # → picking
    with pytest.raises(InvalidTransitionError):
        service.start_picking(pending_order.id)  # already picking


# ── ship ─────────────────────────────────────────────────────────────────────

def test_ship_sends_notification(
    service: FulfilmentService,
    orders: InMemoryOrderRepository,
    stock: InMemoryStockChecker,
    notifier: InMemoryNotifier,
    pending_order: Order,
) -> None:
    stock.set("WIDGET-A", 10)
    service.start_picking(pending_order.id)
    service.ship(pending_order.id)
    assert len(notifier.shipped) == 1
    assert notifier.shipped[0].id == pending_order.id


def test_ship_raises_when_order_still_pending(
    service: FulfilmentService,
    pending_order: Order,
) -> None:
    with pytest.raises(InvalidTransitionError):
        service.ship(pending_order.id)


# ── cancel ────────────────────────────────────────────────────────────────────

def test_cancel_pending_order(
    service: FulfilmentService,
    orders: InMemoryOrderRepository,
    pending_order: Order,
) -> None:
    result = service.cancel(pending_order.id)
    assert result.status == "cancelled"


def test_cancel_shipped_order_raises(
    service: FulfilmentService,
    stock: InMemoryStockChecker,
    pending_order: Order,
) -> None:
    stock.set("WIDGET-A", 10)
    service.start_picking(pending_order.id)
    service.ship(pending_order.id)
    with pytest.raises(InvalidTransitionError):
        service.cancel(pending_order.id)


# ── pure rules ────────────────────────────────────────────────────────────────

def test_total_cents_sums_lines() -> None:
    from src.fulfilment.rules import total_cents
    from src.fulfilment.models import OrderLine

    lines = [
        OrderLine(sku="A", quantity=2, unit_price_cents=100),
        OrderLine(sku="B", quantity=1, unit_price_cents=300),
    ]
    assert total_cents(lines) == 500
```

---

## What This Example Demonstrates

| Principle | Where |
|---|---|
| Pydantic frozen models | `models.py` |
| ABC ports, abstract methods only | `ports.py` |
| Pure rules, no I/O | `rules.py` |
| Domain service, injected deps | `services.py` |
| In-memory adapters | `tests/fakes/` |
| Fixture composition | `conftest.py` |
| One assertion per test | `test_services.py` |
| Immutable update (`model_copy`) | `services.py` |
| Exception chaining not shown — add `from exc` in real code | — |
