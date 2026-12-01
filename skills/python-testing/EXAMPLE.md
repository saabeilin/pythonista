# Complete Test Suite Example

A full test suite for the fulfilment service introduced in `python-hexagonal`
→ `EXAMPLE.md`. Read that first to understand the production code being tested.

This example demonstrates every pattern in this skill in one cohesive story.

---

## Directory Layout

```
tests/
├── conftest.py                    # Project-wide fixtures
├── fakes/
│   ├── __init__.py
│   └── repositories.py           # InMemory* adapters — imported everywhere
├── builders.py                    # OrderBuilder
├── unit/                          # mirrors src/, default pytest target
│   └── fulfilment/
│       ├── conftest.py
│       ├── test_rules.py          # Pure function tests (no fixtures)
│       └── test_services.py       # Unit-level service tests
├── workflow/                      # default pytest target
│   └── test_order_lifecycle.py   # Scenario/subcutaneous tests (class-based)
└── e2e/                           # excluded from plain pytest
    └── fulfilment/
        └── test_export.py         # Real filesystem I/O
```

---

## `tests/fakes/repositories.py`

```python
"""In-memory adapters. Import from here in all tests."""

from collections.abc import Sequence
from dataclasses import dataclass, field

from src.fulfilment.models import Order
from src.fulfilment.ports import Notifier


class InMemoryOrderRepository:
    def __init__(self) -> None:
        self._store: dict[int, Order] = {}

    def get(self, order_id: int) -> Order | None:
        return self._store.get(order_id)

    def save(self, order: Order) -> None:
        self._store[order.id] = order

    def list_by_status(self, status: str) -> Sequence[Order]:
        return [o for o in self._store.values() if o.status == status]

    def all(self) -> Sequence[Order]:
        return list(self._store.values())


class InMemoryStockChecker:
    def __init__(self, stock: dict[str, int] | None = None) -> None:
        self._stock: dict[str, int] = stock or {}

    def set(self, sku: str, qty: int) -> None:
        self._stock[sku] = qty

    def available(self, sku: str) -> int:
        return self._stock.get(sku, 0)


@dataclass
class InMemoryNotifier:
    shipped: list[Order] = field(default_factory=list)
    cancelled: list[Order] = field(default_factory=list)

    def notify_shipped(self, order: Order) -> None:
        self.shipped.append(order)

    def notify_cancelled(self, order: Order) -> None:
        self.cancelled.append(order)

    def was_notified_shipped(self, order_id: int) -> bool:
        return any(o.id == order_id for o in self.shipped)
```

---

## `tests/builders.py`

```python
from typing import Self

from src.fulfilment.models import Order, OrderLine


class OrderBuilder:
    """Fluent builder for test orders. Keeps test arrange sections readable."""

    def __init__(self) -> None:
        self._id = 1
        self._customer_id = 99
        self._lines: list[OrderLine] = [
            OrderLine(sku="WIDGET-A", quantity=1, unit_price_cents=500)
        ]
        self._status = "pending"

    def with_id(self, order_id: int) -> Self:
        self._id = order_id
        return self

    def with_line(self, sku: str, qty: int, price: int = 500) -> Self:
        self._lines.append(OrderLine(sku=sku, quantity=qty, unit_price_cents=price))
        return self

    def as_picking(self) -> Self:
        self._status = "picking"
        return self

    def as_shipped(self) -> Self:
        self._status = "shipped"
        return self

    def build(self) -> Order:
        return Order(
            id=self._id,
            customer_id=self._customer_id,
            lines=self._lines,
            status=self._status,  # ty: ignore[invalid-argument-type]
        )
```

---

## `tests/conftest.py`

```python
"""Project-wide fixtures — available to all test modules."""
import pytest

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
```

---

## `tests/unit/fulfilment/conftest.py`

```python
"""Fulfilment-specific fixtures that compose the project-wide ones."""
from collections.abc import Callable

import pytest

from src.fulfilment.models import Order, OrderLine
from src.fulfilment.services import FulfilmentService
from tests.fakes.repositories import (
    InMemoryNotifier,
    InMemoryOrderRepository,
    InMemoryStockChecker,
)


@pytest.fixture
def service(
    orders: InMemoryOrderRepository,
    stock: InMemoryStockChecker,
    notifier: InMemoryNotifier,
) -> FulfilmentService:
    return FulfilmentService(orders, stock, notifier)


@pytest.fixture
def make_order(
    orders: InMemoryOrderRepository,
) -> Callable[..., Order]:
    """Factory — creates and saves an order, auto-incrementing IDs."""
    next_id = 1

    def _make(
        status: str = "pending",
        sku: str = "WIDGET-A",
        quantity: int = 2,
    ) -> Order:
        nonlocal next_id
        order = Order(
            id=next_id,
            customer_id=99,
            lines=[OrderLine(sku=sku, quantity=quantity, unit_price_cents=500)],
            status=status,  # ty: ignore[invalid-argument-type]
        )
        orders.save(order)
        next_id += 1
        return order

    return _make
```

---

## `tests/unit/fulfilment/test_services.py`

```python
"""Behaviour tests for FulfilmentService."""
from collections.abc import Callable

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


# ── start_picking ─────────────────────────────────────────────────────────────

def test_start_picking_transitions_order_to_picking(
    service: FulfilmentService,
    orders: InMemoryOrderRepository,
    stock: InMemoryStockChecker,
    make_order: Callable[..., Order],
) -> None:
    order = make_order(status="pending", quantity=2)
    stock.set("WIDGET-A", qty=10)

    service.start_picking(order.id)

    assert orders.get(order.id).status == "picking"  # ty: ignore[missing-union-attribute]


def test_start_picking_raises_when_stock_insufficient(
    service: FulfilmentService,
    stock: InMemoryStockChecker,
    make_order: Callable[..., Order],
) -> None:
    order = make_order(quantity=5)
    stock.set("WIDGET-A", qty=2)           # Need 5, have 2

    with pytest.raises(InsufficientStockError, match="WIDGET-A"):
        service.start_picking(order.id)


def test_start_picking_raises_for_already_picking_order(
    service: FulfilmentService,
    make_order: Callable[..., Order],
    stock: InMemoryStockChecker,
) -> None:
    order = make_order(status="picking")   # Already in picking

    with pytest.raises(InvalidTransitionError):
        service.start_picking(order.id)


def test_start_picking_raises_for_unknown_order(
    service: FulfilmentService,
) -> None:
    with pytest.raises(ValueError, match="not found"):
        service.start_picking(order_id=9999)


# ── ship ─────────────────────────────────────────────────────────────────────

def test_ship_transitions_order_to_shipped(
    service: FulfilmentService,
    orders: InMemoryOrderRepository,
    make_order: Callable[..., Order],
) -> None:
    order = make_order(status="picking")

    service.ship(order.id)

    assert orders.get(order.id).status == "shipped"  # ty: ignore[missing-union-attribute]


def test_ship_sends_notification(
    service: FulfilmentService,
    notifier: InMemoryNotifier,
    make_order: Callable[..., Order],
) -> None:
    order = make_order(status="picking")

    service.ship(order.id)

    assert notifier.was_notified_shipped(order.id)


@pytest.mark.parametrize(
    "starting_status",
    ["pending", "shipped", "cancelled"],
    ids=["from_pending", "from_shipped", "from_cancelled"],
)
def test_ship_raises_for_non_picking_order(
    service: FulfilmentService,
    make_order: Callable[..., Order],
    starting_status: str,
) -> None:
    order = make_order(status=starting_status)

    with pytest.raises(InvalidTransitionError):
        service.ship(order.id)


# ── cancel ────────────────────────────────────────────────────────────────────

@pytest.mark.parametrize(
    "cancellable_status",
    ["pending", "picking"],
    ids=["cancel_pending", "cancel_picking"],
)
def test_cancel_succeeds_from_cancellable_statuses(
    service: FulfilmentService,
    orders: InMemoryOrderRepository,
    make_order: Callable[..., Order],
    cancellable_status: str,
) -> None:
    order = make_order(status=cancellable_status)

    service.cancel(order.id)

    assert orders.get(order.id).status == "cancelled"  # ty: ignore[missing-union-attribute]


def test_cancel_shipped_order_raises(
    service: FulfilmentService,
    make_order: Callable[..., Order],
) -> None:
    order = make_order(status="shipped")

    with pytest.raises(InvalidTransitionError):
        service.cancel(order.id)
```

---

## `tests/unit/fulfilment/test_rules.py`

```python
"""Pure function tests — no fixtures needed."""
import pytest

from src.fulfilment.models import OrderLine
from src.fulfilment.rules import can_cancel, can_ship, total_cents


@pytest.mark.parametrize(
    ("lines", "expected_total"),
    [
        ([OrderLine(sku="A", quantity=1, unit_price_cents=100)], 100),
        ([OrderLine(sku="A", quantity=3, unit_price_cents=200)], 600),
        (
            [
                OrderLine(sku="A", quantity=2, unit_price_cents=100),
                OrderLine(sku="B", quantity=1, unit_price_cents=300),
            ],
            500,
        ),
    ],
    ids=["single_line", "quantity_multiplied", "multi_line"],
)
def test_total_cents(lines: list[OrderLine], expected_total: int) -> None:
    assert total_cents(lines) == expected_total


@pytest.mark.parametrize("status", ["picking"])
def test_can_ship_only_from_picking(status: str) -> None:
    from tests.builders import OrderBuilder
    order = OrderBuilder().as_picking().build()
    assert can_ship(order) is True


@pytest.mark.parametrize(
    "status",
    ["pending", "shipped", "cancelled"],
    ids=["pending", "shipped", "cancelled"],
)
def test_cannot_ship_from_other_statuses(status: str) -> None:
    from tests.builders import OrderBuilder
    order = OrderBuilder().with_id(1).build()
    order = order.model_copy(update={"status": status})
    assert can_ship(order) is False
```

---

## `tests/workflow/test_order_lifecycle.py`

Workflow tests use **class-based grouping** — each class tells a scenario story.
Fixtures are injected per-method; no shared mutable state between methods.

```python
"""Workflow/scenario tests — real domain logic, fake infrastructure."""
from collections.abc import Callable

import pytest

from src.fulfilment.models import Order
from src.fulfilment.services import FulfilmentService, InvalidTransitionError
from tests.fakes.repositories import InMemoryNotifier, InMemoryOrderRepository, InMemoryStockChecker


class TestOrderPickingWorkflow:
    """Happy path: pending → picking → shipped."""

    def test_pending_order_moves_to_picking_when_stock_available(
        self,
        service: FulfilmentService,
        orders: InMemoryOrderRepository,
        stock: InMemoryStockChecker,
        make_order: Callable[..., Order],
    ) -> None:
        order = make_order(status="pending", sku="WIDGET-A", quantity=2)
        stock.set("WIDGET-A", qty=10)

        service.start_picking(order.id)

        assert orders.get(order.id).status == "picking"  # ty: ignore[missing-union-attribute]

    def test_picking_order_ships_and_notifies_customer(
        self,
        service: FulfilmentService,
        notifier: InMemoryNotifier,
        make_order: Callable[..., Order],
    ) -> None:
        order = make_order(status="picking")

        service.ship(order.id)

        assert notifier.was_notified_shipped(order.id)


class TestOrderCancellationWorkflow:
    """Cancellation rules across statuses."""

    @pytest.mark.parametrize(
        "cancellable_status",
        ["pending", "picking"],
        ids=["cancel_pending", "cancel_picking"],
    )
    def test_order_can_be_cancelled_before_shipping(
        self,
        service: FulfilmentService,
        orders: InMemoryOrderRepository,
        make_order: Callable[..., Order],
        cancellable_status: str,
    ) -> None:
        order = make_order(status=cancellable_status)

        service.cancel(order.id)

        assert orders.get(order.id).status == "cancelled"  # ty: ignore[missing-union-attribute]

    def test_shipped_order_cannot_be_cancelled(
        self,
        service: FulfilmentService,
        make_order: Callable[..., Order],
    ) -> None:
        order = make_order(status="shipped")

        with pytest.raises(InvalidTransitionError):
            service.cancel(order.id)
```

---

## `tests/e2e/fulfilment/test_export.py`

E2E tests live in `e2e/` and are **excluded from plain `pytest`**.
Run with: `pytest tests/e2e/`

```python
"""E2E test — exercises real filesystem I/O. Excluded from default run."""
import pytest
from pathlib import Path

from src.fulfilment.export import export_orders_csv
from tests.builders import OrderBuilder


def test_export_creates_csv_file(tmp_path: Path) -> None:
    orders = [OrderBuilder().with_id(1).build(), OrderBuilder().with_id(2).build()]
    output = tmp_path / "orders.csv"

    export_orders_csv(orders, output)

    assert output.exists()


def test_export_csv_has_correct_headers(tmp_path: Path) -> None:
    output = tmp_path / "orders.csv"
    export_orders_csv([], output)

    first_line = output.read_text().splitlines()[0]
    assert first_line == "id,customer_id,status,total_cents"


def test_export_csv_row_count_matches_input(tmp_path: Path) -> None:
    orders = [OrderBuilder().with_id(i).build() for i in range(1, 6)]
    output = tmp_path / "orders.csv"

    export_orders_csv(orders, output)

    lines = output.read_text().strip().splitlines()
    assert len(lines) == 6  # header + 5 data rows
```
