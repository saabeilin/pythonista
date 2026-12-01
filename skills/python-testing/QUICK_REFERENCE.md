# Quick Reference

Fast lookup during test writing. No explanations — just patterns.

---

## Fixture Shapes

```python
# Basic
@pytest.fixture
def repo() -> InMemoryOrderRepository:
    return InMemoryOrderRepository()

# Composed
@pytest.fixture
def service(repo: InMemoryOrderRepository) -> OrderService:
    return OrderService(repo)

# Factory — returns a callable
@pytest.fixture
def make_order(repo: InMemoryOrderRepository) -> Callable[..., Order]:
    _id = 1
    def _make(status: str = "pending", customer_id: int = 1) -> Order:
        nonlocal _id
        order = Order(id=_id, customer_id=customer_id, status=status, lines=[])
        repo.save(order)
        _id += 1
        return order
    return _make

# Scoped
@pytest.fixture(scope="module")
def db_conn() -> Generator[Connection, None, None]:
    conn = create_connection()
    yield conn
    conn.close()

# Indirect parametrize
@pytest.fixture
def configured_svc(request: pytest.FixtureRequest) -> OrderService:
    return OrderService(max_retries=request.param)
```

---

## Parametrize

```python
@pytest.mark.parametrize(
    ("input", "expected"),
    [("a", 1), ("bb", 2), ("ccc", 3)],
    ids=["single", "double", "triple"],
)
def test_length(input: str, expected: int) -> None:
    assert len(input) == expected

# Indirect
@pytest.mark.parametrize("configured_svc", [1, 3], indirect=True)
def test_retries(configured_svc: OrderService) -> None: ...
```

---

## Exception Assertions

```python
with pytest.raises(ValueError):
    risky()

with pytest.raises(ValueError, match="Order 99 not found"):
    service.get(99)

# Inspect the exception
with pytest.raises(InsufficientStockError) as exc_info:
    service.start_picking(order_id)
assert exc_info.value.sku == "WIDGET-A"
```

---

## Monkeypatch

```python
# Env var
def test_reads_env(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("API_KEY", "secret")

# Object attribute
def test_uses_now(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setattr("src.services.datetime", fake_datetime)

# Time (freezegun)
@freeze_time("2025-06-01")
def test_created_at_is_today() -> None: ...

# Filesystem
def test_writes_file(tmp_path: Path) -> None:
    out = tmp_path / "result.csv"
    export(out)
    assert out.exists()
```

---

## HTTP Mocking (respx)

```python
@respx.mock
def test_api_call(respx_mock: respx.MockRouter) -> None:
    respx_mock.get("https://api.example.com/orders/1").mock(
        return_value=httpx.Response(200, json={"id": 1})
    )
    result = client.get_order(1)
    assert result.id == 1
```

---

## DataFrame Assertions

```python
# Schema
assert set(df.columns) >= {"id", "sku", "qty"}
assert str(df["id"].dtype) == "int64"

# No nulls
assert df["id"].notna().all()

# Value range
assert (df["qty"] >= 1).all()

# Row count
assert len(result) == len(source)

# Content (small DataFrames)
pd.testing.assert_frame_equal(result, expected, check_like=True)
```

---

## Marks

```python
@pytest.mark.slow           # Hits real I/O
@pytest.mark.integration    # Needs running infra
@pytest.mark.parametrize(...)
@pytest.mark.skip(reason="...")
@pytest.mark.xfail(reason="known bug #123")
```

---

## CLI Commands

```bash
pytest                          # Run all
pytest -x                       # Stop on first failure
pytest -m "not slow"            # Fast tests only
pytest -m slow                  # Integration suite only
pytest -k "test_approve"        # Name filter
pytest --tb=short               # Short tracebacks
pytest -v                       # Verbose (show test names)
pytest tests/unit/              # Specific directory
pytest tests/unit/test_orders.py::test_approve_order  # Specific test
pytest --co -q                  # List collected tests, no run
```

---

## pyproject.toml Snippet

```toml
[tool.pytest.ini_options]
addopts = "-ra -q --strict-markers"
testpaths = ["tests/unit", "tests/workflow"]   # e2e/ excluded by default
markers = [
    "integration: marks tests that require running external infrastructure",
]

[tool.ruff.lint]
extend-select = ["C901"]   # extend-select keeps ruff's default rules; select would replace them

[tool.ruff.lint.mccabe]
max-complexity = 10
```

---

## Pandera Schema

```python
import pandera as pa
from pandera.typing import DataFrame, Series

class OrderSchema(pa.DataFrameModel):
    order_id: Series[int] = pa.Field(gt=0)
    quantity: Series[float] = pa.Field(ge=0.0)
    status: Series[str] = pa.Field(isin=["open", "closed"])

    class Config:
        coerce = True

# In test
def test_output_is_valid(raw_df: pd.DataFrame) -> None:
    OrderSchema.validate(transform_orders(raw_df))
```

---

## Hypothesis

```python
from hypothesis import given, settings
import hypothesis.strategies as st

@given(st.integers(min_value=1, max_value=1000))
def test_quantity_always_positive(qty: int) -> None:
    line = OrderLine(sku="A", quantity=qty, unit_price_cents=100)
    assert total_cents([line]) > 0

# With Pandera strategy
@given(OrderSchema.strategy(size=10))
def test_transform_preserves_non_negative_qty(df: DataFrame[OrderSchema]) -> None:
    assert (transform_orders(df)["quantity"] >= 0).all()
```

---

## Checklist (copy-paste)

```
- [ ] find . -name "conftest.py" checked before writing new fixture or fake
- [ ] Tier chosen: unit/ | workflow/ | e2e/
- [ ] unit/ path mirrors src/ path
- [ ] Each test: one logical assertion
- [ ] e2e/ tests marked @pytest.mark.integration
- [ ] No patch() on code I own
- [ ] Parametrize has ids=
- [ ] Test names: test_<unit>_<condition>_<expected_outcome>
- [ ] pytest -x passes locally
- [ ] ruff check passes — CC ≤ 10
```
