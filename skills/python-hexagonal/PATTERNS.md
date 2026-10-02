# Hexagonal Patterns

Layout, naming, and wiring decisions. Load when structuring a new package or
attaching adapters to an application.

---

## Package Layout

```
src/
└── <package>/
    ├── models.py          # Pydantic domain models (frozen)
    ├── services.py        # Business logic classes
    ├── ports.py           # Protocol definitions (the "ports")
    ├── rules.py           # Pure functions — no I/O
    ├── errors.py          # Domain exception hierarchy
    └── infrastructure/
        ├── db/
        │   └── repositories.py   # DB adapters implementing ports
        ├── http/
        │   └── clients.py        # External API adapters
        └── config.py             # pydantic-settings

tests/
└── fakes/
    └── repositories.py    # In-memory adapters used in tests
```

Split `models.py` into a `domain/` package once it exceeds a few hundred
lines. Do not create the package structure before there is content for it.

---

## Port Naming

| Port name | Verdict |
|---|---|
| `OrderRepository` | Good — names the domain need |
| `Clock` | Good — the capability, not the source |
| `PaymentGateway` | Good — the role the outside system plays |
| `PostgresOrderStore` | Bad — the domain does not know Postgres exists |
| `S3Client` | Bad — leaks the vendor into the centre |
| `DataAccessLayer` | Bad — too wide to fake, too vague to name a need |

Suffix conventions in use:

- `*Repository` — collection-like persistence for one aggregate
- `*Gateway` — a call out to another system
- `*Publisher` / `*Consumer` — message bus edges
- `Clock`, `IdGenerator`, `RandomSource` — ambient non-determinism

---

## Composition Root

The single place that knows concrete types. It reads settings, constructs
adapters, and hands them to services.

```python
# infrastructure/composition.py
from dataclasses import dataclass


@dataclass(frozen=True)
class Container:
    orders: OrderService
    shipments: ShipmentService


def build_container(settings: Settings) -> Container:
    conn = create_connection(settings.database_url)
    order_repo = PostgresOrderRepository(conn)
    carrier = HttpCarrierGateway(settings.carrier_url, settings.carrier_key)
    return Container(
        orders=OrderService(orders=order_repo),
        shipments=ShipmentService(orders=order_repo, carrier=carrier),
    )
```

Adapters are shared where they hold a pooled resource. Two services taking the
same repository instance is correct, not a smell.

Do not reach for a DI framework. A function that returns a frozen container is
explicit, typed, and debuggable. Framework-specific wiring lives in
`python-fastapi` and `python-sanic`.

---

## Injecting Ambient Non-Determinism

```python
from abc import ABC, abstractmethod
from datetime import UTC, datetime


class Clock(ABC):
    @abstractmethod
    def now(self) -> datetime: ...


class SystemClock(Clock):
    def now(self) -> datetime:
        return datetime.now(UTC)


class FrozenClock(Clock):
    def __init__(self, at: datetime) -> None:
        self._at = at

    def now(self) -> datetime:
        return self._at
```

The same shape covers `uuid4`, `random`, and reading environment variables.
Anything that returns a different answer on two identical calls is I/O.

---

## Domain Errors at the Boundary

Domain code raises domain exceptions. Adapters translate driver exceptions
into domain exceptions on the way in. Framework layers translate domain
exceptions into transport responses on the way out.

```python
# errors.py
class DomainError(Exception): ...


class OrderNotFoundError(DomainError):
    def __init__(self, order_id: int) -> None:
        super().__init__(f"Order {order_id} not found")
        self.order_id = order_id
```

```python
# infrastructure/db/repositories.py
def save(self, order: Order) -> None:
    try:
        self._conn.execute(UPSERT_ORDER, order.model_dump())
    except IntegrityError as exc:
        raise DuplicateOrderError(order.id) from exc
```

A `psycopg` exception escaping into a service means the boundary leaked.

---

## Read Models Bypass the Domain

Not every query needs to load an aggregate. A reporting endpoint that returns
a flat projection may query directly through a read port and return a Pydantic
DTO, skipping the domain entirely.

```python
class OrderSummaryQuery(ABC):
    @abstractmethod
    def pending_by_customer(self, customer_id: int) -> Sequence[OrderSummary]: ...
```

This is not a violation. The rule protects business logic from I/O, and a
projection with no business logic has nothing to protect.

---

## Async Ports

Ports are declared with the awaitedness the domain needs. Do not define both a
sync and an async version of the same port.

```python
class OrderRepository(ABC):
    @abstractmethod
    async def get(self, order_id: int) -> Order | None: ...

    @abstractmethod
    async def save(self, order: Order) -> None: ...
```

In-memory fakes stay `async` to match, even though they do no awaiting.

---

## Migrating a Port Between Styles

Protocol to ABC, when a boundary that was open turns out to be internal:

1. Change the base to `ABC` and decorate every method with `@abstractmethod`.
2. Add the port to each adapter's bases. The type checker still passes before
   you do this, so work through the adapters by searching for the port's
   methods one last time.
3. Run the composition root. Any adapter with a drifted signature now fails at
   construction rather than silently.

ABC to Protocol, when a port must be satisfied by code you do not own:

1. Change the base to `Protocol` and drop `@abstractmethod`.
2. Leave the existing adapters inheriting it. Explicit subclassing of a
   Protocol stays legal and keeps them navigable.
3. Delete any `issubclass` or `__subclasses__()` call that relied on the
   nominal link, or add `runtime_checkable` if `isinstance` is genuinely needed.
