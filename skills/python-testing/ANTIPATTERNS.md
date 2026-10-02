# Testing Anti-Patterns

Why tests become a liability instead of an asset — and how to fix it.

---

## Fixture & Setup

### ❌ Duplicating fixtures that already exist

```python
# test_orders.py — BAD
@pytest.fixture
def order_repo():          # Already defined in tests/conftest.py!
    return InMemoryOrderRepository()
```

**Fix:** `find . -name "conftest.py" | xargs grep "def order_repo"` before
writing a new fixture.

---

### ❌ Fixtures that do too much

```python
# BAD — one fixture sets up the entire world
@pytest.fixture
def everything(db, cache, queue, mailer, settings, user, org, product):
    service = AppService(db, cache, queue, mailer)
    service.bootstrap(settings)
    service.seed_demo_data(user, org, product)
    return service
```

**Fix:** Compose small, single-responsibility fixtures. Tests should only
request what they actually need — unused dependencies are noise.

---

### ❌ Mutable shared state between tests

```python
# BAD — scope="session" on a stateful object
@pytest.fixture(scope="session")
def order_repo() -> InMemoryOrderRepository:
    return InMemoryOrderRepository()  # State leaks between tests!
```

**Fix:** Use `scope="function"` (default) for stateful fakes. Only use wider
scopes for genuinely stateless or explicitly reset resources.

---

### ❌ Fixtures that hide important setup

```python
# BAD — test has a magic "approved_order" fixture
def test_ship_approved_order(approved_order: Order) -> None:
    result = service.ship(approved_order.id)
    assert result.status == "shipped"
# Reader has no idea what state approved_order is in without hunting conftest
```

**Fix:** For tests where the *state of the input matters to the assertion*,
arrange explicitly in the test body or use a builder that reads clearly:

```python
def test_ship_transitions_from_approved_to_shipped(
    service: FulfilmentService,
    make_order: Callable[..., Order],
) -> None:
    order = make_order(status="approved")        # State is obvious

    result = service.ship(order.id)

    assert result.status == "shipped"
```

---

## Assertions

### ❌ Testing the mock, not the behaviour

```python
# BAD — asserting the internal call, not the outcome
def test_save_called_on_approval(mock_repo: Mock) -> None:
    service = OrderService(mock_repo)
    service.approve(order_id=1)
    mock_repo.save.assert_called_once()   # Tests implementation, not behaviour
```

**Fix:** Use an in-memory adapter and assert the observable state:

```python
def test_approval_persists_status_change(
    service: OrderService,
    orders: InMemoryOrderRepository,
    pending_order: Order,
) -> None:
    service.approve(pending_order.id)
    assert orders.get(pending_order.id).status == "approved"
```

---

### ❌ Multiple unrelated assertions in one test

```python
# BAD — four things tested, four possible failure reasons
def test_order_lifecycle(service, orders) -> None:
    order = service.create(customer_id=1)
    assert order.status == "pending"
    service.approve(order.id)
    assert orders.get(order.id).status == "approved"
    service.ship(order.id)
    assert orders.get(order.id).status == "shipped"
    service.cancel(order.id)  # This will fail — shipped can't be cancelled
    assert orders.get(order.id).status == "cancelled"
```

**Fix:** One logical scenario per test. Name each scenario explicitly.

---

### ❌ Asserting `True` on a complex expression

```python
# BAD — failure message is useless: "assert False"
assert any(o.status == "shipped" for o in orders.list_all())

# GOOD — failure message shows actual values
shipped = [o for o in orders.list_all() if o.status == "shipped"]
assert len(shipped) == 1, f"Expected 1 shipped order, got: {shipped}"
```

---

## Mocking

### ❌ Patching things you own

```python
# BAD — couples test to the import path of an internal function
with patch("src.services.order_service._validate_stock") as mock:
    mock.return_value = True
    service.approve(order_id=1)
```

**Fix:** If something is hard to test without patching your own code, it is a
design signal. Extract it behind a port and inject a fake.

---

### ❌ Patching at the wrong level

```python
# BAD — patches the source module, not where it's used
with patch("os.path.exists") as mock:
    ...

# GOOD — patch where the name is looked up
with patch("src.infrastructure.storage.os.path.exists") as mock:
    ...
```

---

### ❌ Overly broad exception catching in tests

```python
# BAD — test passes even if a completely different exception is raised
with pytest.raises(Exception):
    service.approve(order_id=999)

# GOOD — specific exception, optionally with message match
with pytest.raises(ValueError, match="Order 999 not found"):
    service.approve(order_id=999)
```

---

## Structure & Naming

### ❌ Opaque test names

```python
# BAD — what does this test?
def test_order_1(): ...
def test_service_works(): ...
def test_edge_case(): ...
```

```python
# GOOD — readable as a specification
def test_approve_nonexistent_order_raises_value_error(): ...
def test_ship_sends_notification_to_customer(): ...
def test_cancel_shipped_order_raises_invalid_transition_error(): ...
```

---

### ❌ Tests that duplicate production logic

```python
# BAD — computing the expected value the same way the function does
def test_total_is_correct(lines: list[OrderLine]) -> None:
    expected = sum(l.unit_price_cents * l.quantity for l in lines)  # same formula!
    assert total_cents(lines) == expected

# GOOD — use concrete hand-chosen values
def test_total_cents_multiplies_quantity_by_unit_price() -> None:
    lines = [OrderLine(sku="A", quantity=3, unit_price_cents=200)]
    assert total_cents(lines) == 600   # 3 × 200
```

---

### ❌ Tests that depend on execution order

```python
# BAD — test_b relies on state created by test_a
def test_a_creates_order(orders): ...
def test_b_ships_that_order(orders): ...  # Breaks if run alone or reordered
```

**Fix:** Every test arranges its own world from scratch using fixtures or
factory helpers.

---

### ❌ Slow tests without marks

```python
# BAD — hits real database, runs in unit suite, slows CI
def test_order_persisted_to_postgres(real_db): ...

# GOOD
@pytest.mark.slow
@pytest.mark.integration
def test_order_persisted_to_postgres(real_db): ...
```
