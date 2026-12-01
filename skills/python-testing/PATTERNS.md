# Testing Patterns

Load this when building fixtures, working with DataFrames in tests, or
writing property-based tests.

---

## Fixture Hierarchy

```python
# tests/conftest.py — project-wide, available everywhere
@pytest.fixture
def orders() -> InMemoryOrderRepository:
    return InMemoryOrderRepository()

@pytest.fixture
def stock() -> InMemoryStockChecker:
    return InMemoryStockChecker()

@pytest.fixture
def notifier() -> InMemoryNotifier:
    return InMemoryNotifier()


# tests/unit/my_module/application/conftest.py — module-level
@pytest.fixture
def service(
    orders: InMemoryOrderRepository,
    stock: InMemoryStockChecker,
    notifier: InMemoryNotifier,
) -> FulfilmentService:
    return FulfilmentService(orders, stock, notifier)
```

Rule: promote a fixture to the **nearest** `conftest.py` where more than one
test file needs it. Do not hoist to root "just in case".

---

## Fixture Factory

Use when tests need multiple instances of the same shape with varying state:

```python
# tests/conftest.py
from collections.abc import Callable

@pytest.fixture
def make_order(
    orders: InMemoryOrderRepository,
) -> Callable[..., Order]:
    next_id = 1

    def _make(
        status: str = "pending",
        sku: str = "WIDGET-A",
        quantity: int = 2,
        customer_id: int = 99,
    ) -> Order:
        nonlocal next_id
        order = Order(
            id=next_id,
            customer_id=customer_id,
            lines=[OrderLine(sku=sku, quantity=quantity, unit_price_cents=500)],
            status=status,  # ty: ignore[invalid-argument-type]
        )
        orders.save(order)
        next_id += 1
        return order

    return _make
```

---

## Builder Pattern

Use for complex domain objects where factories would need too many parameters.
Builders make the test's intent obvious at a glance:

```python
# tests/builders.py
from typing import Self


class OrderBuilder:
    def __init__(self) -> None:
        self._id = 1
        self._customer_id = 99
        self._lines: list[OrderLine] = [
            OrderLine(sku="WIDGET-A", quantity=1, unit_price_cents=500)
        ]
        self._status: str = "pending"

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


# Test reads like a sentence
def test_shipped_order_cannot_be_cancelled(service: FulfilmentService) -> None:
    order = OrderBuilder().as_shipped().build()
    orders.save(order)
    with pytest.raises(InvalidTransitionError):
        service.cancel(order.id)
```

`factory_boy` is a formal alternative — hand-rolled builders are usually enough
and add zero dependencies.

---

## Side-Effect Recorder (Fake for Notifiers / Events)

```python
# tests/fakes/notifiers.py
from dataclasses import dataclass, field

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

## Pandera — DataFrame Schema Validation

Use Pandera to validate DataFrame schemas at boundaries and in tests.
`DataFrame[Schema]` is understood by `ty` — real static feedback, not `Any`.

```python
import pandera as pa
from pandera.typing import DataFrame, Series

class OrderSchema(pa.DataFrameModel):
    order_id: Series[int] = pa.Field(gt=0)
    quantity: Series[float] = pa.Field(ge=0.0)
    status: Series[str] = pa.Field(isin=["open", "closed", "cancelled"])

    class Config:
        coerce = True   # attempt dtype coercion before failing

# Annotate transform functions — Pandera validates at runtime
def process_orders(df: DataFrame[OrderSchema]) -> DataFrame[OrderSchema]:
    ...
```

In tests, assert schema compliance rather than raw column checks:

```python
def test_transform_produces_valid_schema(raw_df: pd.DataFrame) -> None:
    result = transform_orders(raw_df)
    OrderSchema.validate(result)   # raises SchemaError with a clear message on failure
```

For transformation tests, assert *structure and invariants*, not exact values:

```python
def test_transform_preserves_row_count(raw_df: pd.DataFrame) -> None:
    result = transform_orders(raw_df)
    assert len(result) == len(raw_df)

def test_transform_produces_no_nulls_in_key_columns(raw_df: pd.DataFrame) -> None:
    result = transform_orders(raw_df)
    assert result["order_id"].notna().all()
    assert result["quantity"].notna().all()

def test_transform_quantity_is_non_negative(raw_df: pd.DataFrame) -> None:
    result = transform_orders(raw_df)
    assert (result["quantity"] >= 0).all()
```

---

## Hypothesis — Property-Based Testing

Use Hypothesis to assert invariants rather than specific examples. Especially
valuable for data transformations, validation logic, and domain rules.

```python
from hypothesis import given, settings
import hypothesis.strategies as st

# Basic: any valid inputs should satisfy the invariant
@given(
    quantity=st.floats(min_value=0.0, max_value=1e6, allow_nan=False),
    unit_price=st.integers(min_value=0, max_value=100_000),
)
def test_total_cents_is_always_non_negative(quantity: float, unit_price: int) -> None:
    line = OrderLine(sku="TEST", quantity=int(quantity), unit_price_cents=unit_price)
    assert total_cents([line]) >= 0


# With Pandera strategy — generate valid DataFrames automatically
@given(OrderSchema.strategy(size=st.integers(min_value=1, max_value=50)))
def test_process_orders_never_produces_negative_quantity(
    df: DataFrame[OrderSchema],
) -> None:
    result = process_orders(df)
    assert (result["quantity"] >= 0).all()
```

Use `@settings(max_examples=200)` for critical paths, default (100) otherwise.

---

## Mutation Testing

Validates that your tests actually *catch* bugs. Introduces deliberate small
mutations (`>` → `>=`, removing a condition) and checks if tests fail.

```bash
pip install mutmut
mutmut run --paths-to-mutate src/my_module/domain/
mutmut results
```

Run on a **specific module**, not the whole codebase — it is slow by nature.
Use as a periodic audit, especially after a module reaches "good coverage."
80% coverage can still miss most mutations.

---

## External HTTP (respx)

```python
import respx
import httpx

@respx.mock
def test_client_parses_successful_response() -> None:
    respx.get("https://api.example.com/orders/1").mock(
        return_value=httpx.Response(200, json={"id": 1, "sku": "WIDGET-A"})
    )
    result = client.get_order(1)
    assert result.sku == "WIDGET-A"

@respx.mock
def test_client_raises_on_404() -> None:
    respx.get("https://api.example.com/orders/999").mock(
        return_value=httpx.Response(404, json={"error": "not found"})
    )
    with pytest.raises(OrderNotFoundError):
        client.get_order(999)
```

---

## Time Control

Pin time in any test touching timestamps, expiry logic, scheduling, or
time-based features:

```python
from freezegun import freeze_time

@freeze_time("2025-06-01 12:00:00")
def test_order_expires_after_24_hours() -> None:
    order = Order.create(expires_after_hours=24)
    assert order.is_expired_at(datetime(2025, 6, 2, 12, 0, 1))
```

---

## Scoped Fixtures

```python
# Reuse expensive resources across a module
@pytest.fixture(scope="module")
def db_connection() -> Generator[Connection, None, None]:
    conn = create_test_db()
    yield conn
    conn.close()

# Session-scoped settings — loaded once, never mutated
@pytest.fixture(scope="session")
def test_settings() -> Settings:
    return Settings(database_url="sqlite:///:memory:", api_key="test-key")
```

Scope ladder: `function` (default) → `class` → `module` → `package` → `session`.
Use the widest scope where the fixture is still safe to share — i.e. stateless
or explicitly reset between uses.

---

## Tooling Reference

| Tool | Purpose |
|---|---|
| `pytest` | Test runner, fixtures, parametrize, marks |
| `pytest-cov` | Coverage reporting |
| `hypothesis` | Property-based / invariant testing |
| `pandera` | DataFrame schema validation + Hypothesis strategies |
| `mutmut` | Mutation testing (periodic audit) |
| `freezegun` | Time pinning |
| `respx` | Async-native HTTP mocking |
| `ruff C901` | Cyclomatic complexity gate |
