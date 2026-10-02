---
name: python-hexagonal
description: >
  Hexagonal (ports and adapters) architecture for Python: business logic that
  never imports I/O, ports declared as ABCs or Protocols, adapters injected at
  a composition root, and in-memory fakes in tests.
  Use this skill when building or refactoring a Python service, domain module,
  or library that touches a database, HTTP API, queue, filesystem, or clock.
  Use it when someone mentions ports and adapters, hexagonal or clean or onion
  architecture, domain and infrastructure layers, repository pattern,
  dependency injection, a composition root, in-memory fakes or test doubles,
  whether a port should be a Protocol or an ABC, or how to make Python code
  testable without mocking. Use it when a task says "structure this service",
  "separate business logic from the database", or "this is untestable".
  Activate alongside senior-pythonista — never in isolation. Do NOT apply it to
  one-off scripts, notebooks, trivial lambdas, or Django code — see
  python-django.
---

# Python Hexagonal Architecture

Business logic sits in the centre. Every piece of I/O is behind a port.
Adapters live outside and are injected in. Tests substitute in-memory adapters
and never touch the network, the disk, or a database.

Assumes: `senior-pythonista` is active. Typing, Pydantic modelling, error
handling, and the ruff + ty gate come from there and are not repeated here.

## When This Skill Applies

Apply it when the code has a reason to be tested in isolation from I/O:

| Shape of work | Apply? |
|---|---|
| Service with a database, API, or queue behind it | Yes |
| Domain module with non-trivial business rules | Yes |
| Library that wraps an external system | Yes |
| Sanic / FastAPI service | Yes — see those skills for the wiring |
| Django app | No — see `python-django` |
| One-off script, notebook, glue lambda | No |
| Pure computation with no I/O at all | Ports unnecessary; keep the pure functions |

Ceremony without a boundary to protect is waste. If nothing impure is being
held at arm's length, you do not need a port.

---

## The Three Layers

```
src/
└── <package>/
    ├── models.py        # Pydantic domain models (frozen)
    ├── ports.py         # Protocol definitions — the "ports"
    ├── rules.py         # Pure functions — no I/O, no state
    ├── services.py      # Business logic, depends only on ports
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

The dependency rule has one direction: `infrastructure` imports `domain`.
`domain` never imports `infrastructure`. If you find yourself adding an import
that points the other way, the abstraction belongs in `ports.py`.

---

## 1. Declaring a Port

A port names something the domain needs. There are two ways to declare one, and
the choice turns on a single question:

> **Must the implementer be able to satisfy this port without knowing it exists?**

| Answer | Declare the port as |
|---|---|
| Yes — a library, a published API, adapters written by other people | `Protocol` |
| No — you own the port and every adapter, in one tree | `abc.ABC` |

### Protocol — when the implementer must stay ignorant

```python
from collections.abc import Sequence
from typing import Protocol


class OrderRepository(Protocol):
    def get(self, order_id: int) -> Order | None: ...
    def save(self, order: Order) -> None: ...
    def list_pending(self) -> Sequence[Order]: ...
```

Structural typing costs the implementer nothing. An adapter satisfies the port
without importing it, and a class written long before the port existed can be
passed in unchanged. That is the entire value of a Protocol, and it is only
worth something when you do not control the implementer.

The price is that the relationship is invisible. Nothing in the adapter file
says which port it satisfies, "find implementations" returns nothing, and a
missing method surfaces wherever the adapter is assigned to the port, which may
be nowhere near either file.

### ABC — when you own both sides

```python
from abc import ABC, abstractmethod
from collections.abc import Sequence


class OrderRepository(ABC):
    @abstractmethod
    def get(self, order_id: int) -> Order | None: ...

    @abstractmethod
    def save(self, order: Order) -> None: ...

    @abstractmethod
    def list_pending(self) -> Sequence[Order]: ...
```

Inside a modulith the ignorance a Protocol buys is worth nothing, because you
wrote every adapter and they sit in the same repository. Naming the port in the
class declaration buys three things back:

- **Navigation.** "Go to implementations" works, in the IDE and in `grep`,
  because the port's name appears in the adapter. With a bare Protocol you
  search for a method name and hope.
- **Introspection.** `issubclass`, `__subclasses__()`, and registry lookups
  work at runtime. Diagnostics, plugin discovery, and startup checks need this.
- **Loud, early failure.** Instantiating an incomplete adapter raises
  `TypeError` naming every method still missing, at the moment the composition
  root builds it. A structural mismatch says nothing at runtime and waits for
  the type checker to be run.

**Inheriting the port does not violate the dependency rule.** Infrastructure
importing the domain is the permitted direction; only the reverse is forbidden.
An adapter that inherits its port is still an adapter.

### Choosing

| Situation | Port style |
|---|---|
| The repository already uses one consistently | That one |
| Library, framework, or anything with third-party implementers | `Protocol` |
| The adapter is a class you did not write | `Protocol` |
| The adapter must already inherit something — Django `Model`, SQLAlchemy `Base` | `Protocol`, to avoid a metaclass conflict |
| Modulith: you own the port and every adapter | `ABC` |
| Several adapters share behaviour worth writing once | `ABC` |

The first row outranks the rest. A codebase carrying both styles costs more to
read than either style costs to write.

### Keep an ABC Abstract

An ABC used as a port is an interface, not a base class. Abstract methods only,
unless there is behaviour every adapter genuinely shares. A `retry` helper or a
connection field on the port is a base class in disguise, and the next adapter
will inherit something it never wanted.

### The Middle Ground

A Protocol can also be inherited from explicitly:

```python
class PostgresOrderRepository(OrderRepository):   # OrderRepository is a Protocol
    ...
```

This gives navigation and a completeness check at the class definition while
still letting anyone else satisfy the port structurally. It does not give
runtime abstractness: the Protocol body supplies `...` for anything missing, so
Python will instantiate an incomplete subclass without complaint. Reach for it
when a library port also needs to be navigable inside your own tree.

### Naming and Size, Whichever You Pick

**Name ports for what the domain needs, not for what the adapter is.**
`OrderRepository`, not `PostgresGateway`. The domain does not know Postgres
exists. A port named after its implementation has already leaked.

**Keep ports narrow.** A port with fifteen methods is a database, not a
boundary. Split by the use case that needs it.

With a Protocol, add `runtime_checkable` only when you genuinely need
`isinstance`; it checks method names and not signatures, so it buys less than
it appears to. An ABC gives you `isinstance` with no extra decoration.

---

## 2. Services Depend on Ports Only

```python
class OrderService:
    def __init__(self, orders: OrderRepository) -> None:
        self._orders = orders

    def approve(self, order_id: int) -> Order:
        order = self._orders.get(order_id)
        if order is None:
            raise OrderNotFoundError(order_id)
        approved = order.model_copy(update={"status": "approved"})
        self._orders.save(approved)
        return approved
```

Dependencies arrive through `__init__`, typed as the Protocol. Never
instantiate an adapter inside a service, never read a module-level singleton,
never import a driver into `services.py`.

The clock and randomness are I/O too:

```python
class Clock(ABC):
    @abstractmethod
    def now(self) -> datetime: ...
```

`datetime.now()` inside a service makes the service untestable without
freezing time globally. Inject it.

---

## 3. Pure Rules Carry the Logic

Push every decision that needs no I/O into `rules.py` as a pure function.

```python
def calculate_total(items: Sequence[OrderLine]) -> int:
    """Return total price in cents."""
    return sum(line.price_cents * line.quantity for line in items)


def is_eligible_for_discount(order: Order, customer: Customer) -> bool:
    return customer.tier == "premium" and order.total_cents >= 10_000
```

These need no fixtures, no fakes, and no setup. The more logic lives here, the
less needs a service test at all. A service that only orchestrates calls to
pure rules and ports is a service with very little left to go wrong.

---

## 4. Adapters Implement, They Do Not Decide

An adapter translates between the outside world and domain objects. It holds
no business rules.

```python
# infrastructure/db/repositories.py
class PostgresOrderRepository:
    def __init__(self, conn: Connection) -> None:
        self._conn = conn

    def get(self, order_id: int) -> Order | None:
        row = self._conn.execute(SELECT_ORDER, (order_id,)).fetchone()
        return Order.model_validate(dict(row)) if row else None

    def save(self, order: Order) -> None:
        self._conn.execute(UPSERT_ORDER, order.model_dump())
```

Whether this adapter inherits `OrderRepository` follows the rule in section 1.
Inside a modulith it should, so the link is visible and the class fails loudly
if a method is missing.

Validation into domain models happens **in the adapter**, at the edge. By the
time data reaches a service it is already a validated Pydantic model.

---

## 5. The Composition Root

Adapters are constructed in exactly one place: the entry point. Everything
below it receives what it needs.

```python
def build_order_service(settings: Settings) -> OrderService:
    conn = create_connection(settings.database_url)
    return OrderService(orders=PostgresOrderRepository(conn))
```

One place knows the concrete types. One place knows the settings. Framework
wiring differs per framework, so see `python-fastapi` or `python-sanic` for
how the composition root attaches to app startup.

---

## 6. Tests Use In-Memory Adapters, Not Mocks

```python
# tests/fakes/repositories.py
class InMemoryOrderRepository(OrderRepository):
    def __init__(self) -> None:
        self._store: dict[int, Order] = {}

    def get(self, order_id: int) -> Order | None:
        return self._store.get(order_id)

    def save(self, order: Order) -> None:
        self._store[order.id] = order

    def list_pending(self) -> Sequence[Order]:
        return [o for o in self._store.values() if o.status == "pending"]
```

A fake behaves like the real thing and is asserted through observable state.
A mock asserts that a method was called, which couples the test to the
implementation and passes even when the system is broken.

Write the fake once per port and reuse it across the suite. If a fake is hard
to write, the port is too wide.

Fakes inherit the port for the same reason adapters do. When the port grows a
method, every fake that has not caught up fails at construction with a message
naming it, instead of drifting quietly out of sync with production.

Mechanics of fixtures and factories: see `python-testing`.

---

## Checklist

Before marking an architecture task complete:

- [ ] No module under `domain/` imports anything from `infrastructure/`
- [ ] Every port is declared consistently — `ABC` in a modulith, `Protocol` for
      library boundaries — and named for the domain need, not the adapter
- [ ] No service constructs its own adapter or reads a global
- [ ] Clock, randomness, and environment are injected, not called directly
- [ ] Logic that needs no I/O lives in pure functions
- [ ] Adapters validate into domain models at the edge
- [ ] Concrete types are chosen in exactly one composition root
- [ ] Tests use in-memory adapters; mocks only for HTTP and the filesystem
- [ ] ABC ports carry `@abstractmethod` only, no shared implementation
- [ ] `ty check --output-format=concise` confirms adapters satisfy their ports

---

## Reference Files

Load these when the task demands it — do not pre-load all of them:

| File | Load when… |
|---|---|
| [PATTERNS.md](./PATTERNS.md) | Naming ports, laying out packages, wiring a composition root |
| [ANTIPATTERNS.md](./ANTIPATTERNS.md) | Reviewing a layering decision or unsure if a boundary is sound |
| [EXAMPLE.md](./EXAMPLE.md) | Need a complete worked module with ports, services, fakes, and tests |
