# Anti-Patterns

Things that will get your PR rejected. Each entry states *why* it matters,
not just *what* to do — understanding the reason prevents the whole category.

---

## Data Boundaries

### ❌ DataFrame as domain object

```python
# BAD — DataFrame crosses service boundary
class PricingService:
    def calculate(self, orders: pd.DataFrame) -> pd.DataFrame:
        ...
```

```python
# GOOD — typed domain objects cross the boundary
class PricingService:
    def calculate(self, orders: Sequence[Order]) -> Sequence[PricedOrder]:
        ...
```

**Why:** DataFrames have no schema enforcement, no type safety, and no
self-documenting contract. Callers have no idea what columns are expected.

---

## Cohesion

### ❌ God service / fat controller

```python
# BAD — one class does everything
class AppService:
    def create_order(self): ...
    def send_email(self): ...
    def generate_pdf(self): ...
    def run_ml_prediction(self): ...
```

Split by cohesion: `OrderService`, `NotificationService`, `ReportService`.

Layering violations — domain code importing a driver, services building their
own adapters, ambient clocks — live in `python-hexagonal → ANTIPATTERNS.md`.

---

## Type System

### ❌ Missing type hints

```python
# BAD
def process(data):
    return data.upper()

# GOOD
def process(data: str) -> str:
    return data.upper()
```

**Why:** Type hints are documentation that the type-checker verifies.
Untyped code silently accumulates bugs.

---

### ❌ Overuse of `Any`

```python
# BAD — erases all type safety downstream
def parse(raw: Any) -> Any:
    ...

# GOOD — be specific; use type parameters (`def f[T](...)`) or overloads if needed
def parse(raw: str) -> dict[str, object]:
    ...
```

If `Any` is genuinely necessary (e.g. wrapping a dynamic third-party lib),
add a `# ty: ignore[<rule>]` comment naming the ty rule, with a brief
explanation. Never use a bare `# ty: ignore` or mypy-style codes such as
`# type: ignore[arg-type]`.

---

### ❌ String-quoted forward references

```python
# BAD
def get(self) -> "User": ...

# GOOD — Python 3.14+ evaluates annotations lazily (PEP 649/749)
def get(self) -> User: ...
```

On Python 3.13 and older, add `from __future__ import annotations` at the top
of the file instead of quoting the name. On 3.14+ the import is not needed.

---

## Python Pitfalls

### ❌ Mutable default arguments

```python
# BAD — list is shared across all calls
def append_to(item: str, target: list[str] = []) -> list[str]:
    target.append(item)
    return target

# GOOD
def append_to(item: str, target: list[str] | None = None) -> list[str]:
    if target is None:
        target = []
    target.append(item)
    return target
```

**Why:** The default is evaluated once at function definition, not per call.
All callers that omit `target` share the same list.

---

### ❌ Local imports (imports inside functions or classes)

```python
# BAD — import hidden inside a function
def process_orders(path: Path) -> list[Order]:
    import csv   # dependency discovered only at call time
    ...

# BAD — conditional import buried in a method
class ReportService:
    def generate_pdf(self) -> bytes:
        import pdfkit   # hidden dependency, not visible at module level
        ...

# GOOD — all imports at the top of the file
import csv
from pathlib import Path

def process_orders(path: Path) -> list[Order]:
    ...
```

**Why:** Local imports hide a module's dependency surface. Readers expect to see
every import at the top — a function that silently imports a package surprises
them and defeats static analysis tools. The import machinery lookup also runs on
every call (even though Python caches the result).

**Accepted exceptions (rare):**
- `TYPE_CHECKING` guard for type-only imports that would create circular
  dependencies at runtime:
  ```python
  from typing import TYPE_CHECKING
  if TYPE_CHECKING:
      from mymodule import HeavyType
  ```
- Breaking a genuine circular import that cannot be resolved by restructuring
- An optional heavy dependency (e.g. `torch`, `cv2`) that would penalise every
  startup even for users who never invoke that code path — document it with a
  comment explaining why.

---

### ❌ Bare `except`

```python
# BAD — silently catches KeyboardInterrupt and SystemExit
try:
    risky()
except:
    pass

# GOOD
try:
    risky()
except (ValueError, KeyError) as exc:
    logger.error("Failed: %s", exc)
```

---

### ❌ Exception swallowing

```python
# BAD — loses the original traceback
try:
    parse(raw)
except ValueError:
    raise RuntimeError("Parse failed")

# GOOD — chain with `from`
try:
    parse(raw)
except ValueError as exc:
    raise RuntimeError("Parse failed") from exc
```

---

### ❌ Exceptions as control flow for expected paths

```python
# BAD — expensive and misleading
def get_user(id: int) -> User:
    try:
        return db.find(id)
    except NotFoundError:
        return default_user()

# GOOD — explicit None or Result type
def get_user(id: int) -> User | None:
    return db.find(id)   # returns None when absent
```

---

## I/O and Side Effects

### ❌ I/O inside pure logic

```python
# BAD — impossible to test without hitting filesystem
def summarise() -> str:
    data = Path("data.csv").read_text()
    return data.split("\n")[0]

# GOOD — I/O injected
def summarise(reader: Callable[[Path], str], path: Path) -> str:
    data = reader(path)
    return data.split("\n")[0]
```

---

### ❌ Hardcoded configuration

```python
# BAD
DB_URL = "postgresql://localhost:5432/prod"

# GOOD
from src.infrastructure.config import get_settings
db_url = get_settings().database_url
```

---

## Testing

### ❌ Mocking implementation details

```python
# BAD — test breaks if internal method is renamed
with patch("src.services.OrderService._validate_stock"):
    service.approve(order_id)

# GOOD — test through the public port; use an in-memory adapter
repo = InMemoryOrderRepository()
repo.set_stock(sku="ABC", qty=0)   # arrange
service = OrderService(repo)
with pytest.raises(InsufficientStockError):
    service.approve(order_id)
```

---

### ❌ Tests that test the mock, not the behaviour

```python
# BAD — asserts the mock was called, not that the system worked
mock_repo.save.assert_called_once()

# GOOD — assert the observable outcome
assert repo.get(order_id).status == "approved"
```

---

### ❌ One massive test

```python
# BAD
def test_order_flow():
    # 80 lines that test creation, approval, cancellation, and refund
    ...

# GOOD — one logical scenario per test
def test_approve_order_sets_status_to_approved(): ...
def test_approve_nonexistent_order_raises_value_error(): ...
def test_cancel_approved_order_raises_invalid_state(): ...
```

---

## Pandas-Specific

### ❌ Silent dtype coercion

```python
# BAD — reads everything as object/float64; errors surface late
df = pd.read_csv(path)

# GOOD — declare types at ingestion
df = pd.read_csv(path, dtype={"order_id": "int64", "sku": "string"})
```

### ❌ Chained assignment

```python
# BAD — may or may not modify the original (SettingWithCopyWarning)
df["orders"][df["status"] == "pending"]["qty"] = 0

# GOOD — explicit loc
df.loc[df["status"] == "pending", "qty"] = 0
```

### ❌ Iterrows in a loop

```python
# BAD — defeats the purpose of vectorised operations
for _, row in df.iterrows():
    result.append(row["qty"] * row["price"])

# GOOD
totals = df["qty"] * df["price"]
```
