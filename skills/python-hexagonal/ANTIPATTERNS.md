# Hexagonal Anti-Patterns

Boundary violations, and the ceremony that looks like architecture but is not.
Each entry states *why* it matters — understanding the reason prevents the
whole category.

---

## Boundary Violations

### ❌ Business logic that imports infrastructure

```python
# BAD — domain service directly imports a DB driver
from psycopg2 import connect

class OrderService:
    def approve(self, order_id: int) -> None:
        conn = connect(DATABASE_URL)   # untestable, couples layers
        ...
```

```python
# GOOD — depends only on a Protocol
class OrderService:
    def __init__(self, orders: OrderRepository) -> None:
        self._orders = orders
```

**Why:** The moment a domain class imports a driver, you cannot test the logic
without a real database. The hexagonal boundary exists to prevent this.

---

### ❌ Service constructs its own adapter

```python
# BAD — the dependency is hardcoded, the port is decorative
class OrderService:
    def __init__(self) -> None:
        self._orders = PostgresOrderRepository(create_connection(DATABASE_URL))
```

```python
# GOOD — the caller decides
class OrderService:
    def __init__(self, orders: OrderRepository) -> None:
        self._orders = orders
```

**Why:** Declaring a port and then instantiating a concrete adapter behind it
gives you all the indirection and none of the substitutability.

---

### ❌ Ambient time, randomness, and environment

```python
# BAD — the test must freeze the global clock to assert anything
class SubscriptionService:
    def is_expired(self, sub: Subscription) -> bool:
        return sub.ends_at < datetime.now(UTC)
```

```python
# GOOD — injected, or pushed into a pure function
def is_expired(sub: Subscription, now: datetime) -> bool:
    return sub.ends_at < now
```

**Why:** A function that returns a different answer on two identical calls is
doing I/O. Treat it like any other adapter.

---

### ❌ Driver exceptions escaping the adapter

```python
# BAD — the caller now depends on psycopg to handle an error
try:
    service.place_order(order)
except psycopg.errors.UniqueViolation:
    ...
```

**Why:** Catching a driver exception above the adapter reintroduces the
coupling the port removed. Translate at the boundary, raise a domain error.

---

## Ceremony Without Benefit

### ❌ A port with one implementation that will never have another

```python
# BAD — a port wrapping a pure function
class TotalCalculator(ABC):
    @abstractmethod
    def calculate(self, items: Sequence[OrderLine]) -> int: ...
```

```python
# GOOD — it does no I/O, so it is just a function
def calculate_total(items: Sequence[OrderLine]) -> int: ...
```

**Why:** Ports exist to hold I/O at arm's length. Abstracting pure computation
adds a layer that nothing can ever vary.

---

### ❌ Ports that mirror the database schema

```python
# BAD — one port per table, CRUD only
class OrderRowRepository(ABC):
    @abstractmethod
    def insert(self, row: dict) -> None: ...

    @abstractmethod
    def select_by_id(self, pk: int) -> dict: ...
```

**Why:** This is a driver with extra steps. A port expresses what the domain
needs, so `list_pending()` beats `select_where(status="pending")`, and `dict`
crossing the boundary means nothing was validated.

---

### ❌ The god port

```python
# BAD — too wide to fake, too vague to name a need
class DataAccess(ABC):
    def get_order(self, ...): ...
    def get_customer(self, ...): ...
    def get_shipment(self, ...): ...
    def get_invoice(self, ...): ...
    # ... 20 more
```

**Why:** Every test fake must implement all of it. Split by the use case that
needs it — narrow ports are the point.

---

### ❌ Empty layers created ahead of content

```
src/domain/entities/order.py       # one 12-line model
src/domain/value_objects/sku.py    # a str subclass
src/application/use_cases/...      # one method each
```

**Why:** Structure earns its place when there is something to separate. Start
with `models.py`, `ports.py`, `rules.py`, `services.py` and split when a file
gets large, not before.

---

### ❌ An ABC port that grew an implementation

```python
# BAD — the port now carries state and behaviour
class OrderRepository(ABC):
    def __init__(self, conn: Connection) -> None:
        self._conn = conn

    def _retry(self, fn): ...          # every adapter inherits this

    @abstractmethod
    def get(self, order_id: int) -> Order | None: ...
```

**Why:** A port is an interface. Once it holds a connection it has decided that
every adapter is a database, and the in-memory fake has to fake a connection to
inherit it. Shared retry logic belongs in a helper the adapters call.

---

### ❌ Both port styles in one codebase

```python
# BAD — same layer, two conventions, no rule to predict which
class OrderRepository(Protocol): ...
class ShipmentRepository(ABC): ...
```

**Why:** Readers cannot tell whether the adapter for a given port will name it
in its bases, so navigation stops being reliable, which was the reason to pick
ABC in the first place. Choose per repository, not per port. The only defensible
mix is a Protocol at a genuine third-party boundary inside an otherwise
ABC codebase, and it should be commented as such.

---

### ❌ Hexagonal dogma inside Django

```python
# BAD — an ORM model wrapped in a repository wrapped in a port,
# so that queryset laziness, transactions, and admin all break
```

**Why:** Django's ORM is an active record with the framework built around it.
See `python-django` for where the pragmatic compromises belong.

---

## Testing

### ❌ Mocking a port instead of faking it

```python
# BAD — asserts the mock was called, not that the system worked
repo = Mock(spec=OrderRepository)
service.approve(1)
repo.save.assert_called_once()
```

```python
# GOOD — assert the observable outcome against a real fake
repo = InMemoryOrderRepository()
repo.save(Order(id=1, status="pending"))
service.approve(1)
assert repo.get(1).status == "approved"
```

**Why:** The mock version passes even if `approve` saves the wrong object.
The fake version does not.

---

### ❌ A test that reaches past the port

```python
# BAD — the test knows there is a database
def test_approve(db_cursor):
    db_cursor.execute("INSERT INTO orders ...")
```

**Why:** Domain tests that need a database are integration tests wearing a
disguise. They are slow, order-dependent, and they stop testing the logic.
