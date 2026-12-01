---
name: senior-pythonista
description: >
  Production-quality Python engineering: hexagonal architecture, Pydantic-first
  modelling, full type hints, and ruff + ty static analysis.
  Use this skill for ANY Python task — writing, reviewing, refactoring, or
  debugging — regardless of domain (business logic, ML, optimisation, data
  wrangling, APIs, CLIs, scripts, lambdas). Use it when someone mentions .py
  files, Python packages, pytest, Pydantic, FastAPI, Django, pandas, or any
  Python library. Use it when a PR review involves Python. Use it when someone
  asks how to structure a Python module, service, or repository. This is the
  base skill that all other python-* skills extend — always activate it first,
  even when a more specific python-* skill is also active.
---

# Senior Pythonista

The universal foundation for all Python work. Every role (SWE, data scientist,
OR expert, MLE) and every framework skill builds on top of this one. Read this
first, always.

## Core Principles

1. **Respect existing structure** — Follow conventions already established in the repo
2. **Pydantic-first** — Validate at the edges; immutable models throughout
3. **Type everything** — No untyped function signatures, ever
4. **Inject dependencies** — Anything impure is named and passed in, never reached for;
   for full ports-and-adapters structure load `python-hexagonal`
5. **Scepticism of pandas** — A DataFrame is not a domain object; see below
6. **Static analysis gates** — `ruff` and `ty` pass before any task is complete

---

## Workflow

### 1. Orient Before You Write

```bash
cat .python-version      # Determines which language features are available
cat pyproject.toml       # Linting config, dependencies, project metadata
ls tests/                # Understand test layout before writing any test code
```

Identify: module naming conventions, import style (absolute vs relative),
existing base classes or protocols, test fixture patterns in `conftest.py`.

**Never invent a convention that conflicts with what already exists.**

### 2. Type Hints — Non-Negotiable

```python
# Union types (3.10+)
def process(value: str | int | None) -> list[str]: ...

# Type parameters (3.12+)
def find[T](items: Sequence[T], pred: Callable[[T], bool]) -> T | None: ...

# Protocols for structural typing — the implementer need not import them
# (for I/O ports specifically, `python-hexagonal` covers Protocol vs ABC)
from typing import Protocol

class Readable(Protocol):
    def read(self) -> str: ...

# collections.abc for collection types — not typing.*
from collections.abc import Sequence, Mapping, Callable, Iterator

# Literal for constrained strings
from typing import Literal
Status = Literal["pending", "running", "done", "failed"]
```

Never use `Any` without a comment explaining why it is unavoidable.
Never use string annotations (`"MyClass"`). On Python 3.14+ annotations are
evaluated lazily, so forward references work as bare names. On 3.13 and older,
add `from __future__ import annotations` when forward references are needed.

### 3. Pydantic Models

Pydantic is the validation layer for **everything that crosses a boundary** —
API payloads, config, solver inputs/outputs, ML feature vectors, CLI args.

```python
from pydantic import BaseModel, Field, ConfigDict, field_validator


class Order(BaseModel):
    model_config = ConfigDict(frozen=True)   # Immutable by default

    id: int = Field(gt=0)
    sku: str = Field(min_length=3, max_length=50)
    quantity: int = Field(ge=1)
    price_cents: int = Field(ge=0)

    @field_validator("sku")
    @classmethod
    def normalise_sku(cls, v: str) -> str:
        return v.upper().strip()
```

**Immutable (`frozen=True`) unless you have an explicit reason for mutation.**
Use `model_copy(update={...})` for "modified" instances.

For settings / environment config:

```python
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(frozen=True)

    database_url: str = Field(alias="DATABASE_URL")
    api_key: str = Field(alias="API_KEY")
    debug: bool = Field(default=False, alias="DEBUG")

    model_config = ConfigDict(env_file=".env", frozen=True)
```

### 4. Dependency Boundaries

Impure work — a database, an HTTP call, the clock, the filesystem, randomness —
is named as a parameter and passed in. It is never reached for from inside the
code that makes decisions.

```python
# ❌ the decision and the I/O are welded together
def is_expired(sub: Subscription) -> bool:
    return sub.ends_at < datetime.now(UTC)

# ✅ the decision is pure; the caller supplies the impure part
def is_expired(sub: Subscription, now: datetime) -> bool:
    return sub.ends_at < now
```

For a class, dependencies arrive through `__init__`, typed as an abstract port,
so tests can substitute an in-memory implementation:

```python
class OrderService:
    def __init__(self, orders: OrderRepository) -> None:
        self._orders = orders
```

That is the floor and it applies to every Python task. **Structuring a service
into domain and infrastructure layers, naming ports, and wiring a composition
root is the `python-hexagonal` skill — load it for service and library work.**
Do not impose that structure on a script, a notebook, or Django code.

### 5. Pandas Scepticism

Pandas is permitted. It is not a default.

**Before using pandas, ask:**
- Could this be a list comprehension, `itertools`, or a Pydantic model instead?
- Will this DataFrame cross a function boundary? (If yes — design smell.)
- Is the schema known at write-time? (If yes — use typed columns or Pydantic at ingestion.)

**When pandas is justified:**
```python
import pandas as pd

# ✅ Validate schema at ingestion, not at the caller
REQUIRED_COLUMNS = {"order_id", "sku", "quantity"}

def load_orders(path: Path) -> pd.DataFrame:
    df = pd.read_csv(path)
    missing = REQUIRED_COLUMNS - set(df.columns)
    if missing:
        raise ValueError(f"Missing columns: {missing}")
    df["order_id"] = df["order_id"].astype(int)
    df["quantity"] = df["quantity"].astype(int)
    return df

# ✅ Convert to domain objects before crossing into business logic
def to_order_lines(df: pd.DataFrame) -> list[OrderLine]:
    return [OrderLine(**row) for row in df.to_dict("records")]

# ❌ Never pass raw DataFrames into domain services or across API boundaries
def process(df: pd.DataFrame) -> pd.DataFrame:  # opaque, untypeable, fragile
    ...
```

For heavier wrangling needs, see `python-data-wrangling`.

### 6. Error Handling

```python
# Specific exceptions — never bare except
try:
    result = parse_config(raw)
except (ValueError, KeyError) as exc:
    logger.error("Config parsing failed: %s", exc)
    raise ConfigError("Invalid configuration") from exc

# Result type for expected failures (no exceptions as control flow)
from dataclasses import dataclass

@dataclass(frozen=True)
class Ok[T]:
    value: T

@dataclass(frozen=True)
class Err[E]:
    error: E

type Result[T, E] = Ok[T] | Err[E]

def parse_order_id(raw: str) -> Result[int, str]:
    try:
        return Ok(int(raw))
    except ValueError:
        return Err(f"Invalid order id: {raw!r}")

# Exhaustive matching — use the stdlib helper, do not redefine it
from typing import assert_never
```

### 7. Static Analysis — Always Last

```bash
ruff check --fix --output-format=concise .
ruff format .
ty check --output-format=concise
```

Fix every warning before marking a task complete. Do not suppress warnings
without a comment explaining why.

---

## Testing Philosophy

Testing is owned by everyone — SWEs, data scientists, OR experts, MLEs alike.

**The floor (applies everywhere):**
- pytest is the only test runner
- Tests must be fast by default; mark slow tests with `@pytest.mark.slow`
- Prefer in-memory adapters over mocks — mocks couple tests to implementation
- Pure functions are tested directly, no fixtures needed
- One logical assertion per test; descriptive test names

**Mechanics** (fixtures, parametrize, factories, conftest patterns):
→ See `python-testing` skill

**Non-deterministic testing** (solvers, ML models):
→ See `python-or-expert` or `python-data-scientist` skill

Mocking is acceptable for: external HTTP, system clock, filesystem paths
that must be specific. Use `pytest-mock` / `monkeypatch`, not `unittest.mock`
directly.

---

## Modern Python Cheat Sheet

```python
# Pattern matching (3.10+)
match event:
    case {"type": "order", "id": int(order_id)}:
        handle_order(order_id)
    case {"type": "cancel", "id": int(order_id)}:
        handle_cancel(order_id)
    case _:
        logger.warning("Unknown event: %s", event)

# Exception groups (3.11+)
if errors:
    raise ExceptionGroup("Validation failed", errors)

# Self type (3.11+)
from typing import Self
class Builder:
    def with_name(self, name: str) -> Self:
        self._name = name
        return self
```

---

## Checklist

Before marking any Python task complete:

- [ ] Read `.python-version` and `pyproject.toml`
- [ ] Examined existing conventions — not inventing new ones
- [ ] All imports are at the top of the file — no local imports inside functions or classes
- [ ] All functions and methods have complete type hints
- [ ] Data crossing boundaries validated with Pydantic
- [ ] Impure dependencies are injected, not reached for (see `python-hexagonal`)
- [ ] No pandas DataFrames passed across domain boundaries
- [ ] `ruff check --fix --output-format=concise . && ruff format .` — clean
- [ ] `ty check --output-format=concise` — clean
- [ ] Tests exist and require no excessive mocking

---

## Reference Files

Load these when the task demands it — do not pre-load all of them:

| File | Load when… |
|---|---|
| [TESTING.md](./TESTING.md) | Explaining testing philosophy or deciding what/how to test |
| [PATTERNS.md](./PATTERNS.md) | Implementing config, async, Result types, settings |
| [ANTIPATTERNS.md](./ANTIPATTERNS.md) | Reviewing code or unsure if an approach is sound |
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | Fast syntax lookup during implementation |

## Companion Skills

| Skill | Load when… |
|---|---|
| `python-hexagonal` | Building or refactoring a service, domain module, or I/O-bearing library |
| `python-testing` | Writing tests — fixtures, parametrize, factories, conftest |
| `python-django`, `python-fastapi`, `python-sanic`, `python-cli` | The project uses that framework |
