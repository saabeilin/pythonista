# Quick Reference

Fast lookup during implementation. No explanations — just patterns.

---

## Type Hints

```python
# Primitives
def fn(x: int, y: str, z: float) -> bool: ...

# Optional
def fn(x: str | None = None) -> int | None: ...

# Collections — always collections.abc, not typing.*
from collections.abc import Sequence, Mapping, Callable, Iterator, AsyncIterator

def fn(items: Sequence[str]) -> Mapping[str, int]: ...

# Callable
def apply(fn: Callable[[int, str], bool]) -> None: ...

# Type parameters (3.12+)
def first[T](items: Sequence[T]) -> T | None: ...
def zip_map[K, V](keys: list[K], vals: list[V]) -> dict[K, V]: ...

# Protocol
from typing import Protocol

class Saveable(Protocol):
    def save(self) -> None: ...

# Literal
from typing import Literal
Status = Literal["pending", "approved", "cancelled"]

# TypedDict (for dict shapes you don't control)
from typing import TypedDict

class RawEvent(TypedDict):
    type: str
    payload: dict[str, object]

# Exhaustive matching — stdlib since 3.11, do not redefine
from typing import assert_never
```

---

## Pydantic

```python
from typing import Self

from pydantic import BaseModel, Field, ConfigDict, field_validator, model_validator

class Item(BaseModel):
    model_config = ConfigDict(frozen=True)

    id: int = Field(gt=0)
    sku: str = Field(min_length=1, max_length=50)
    price_cents: int = Field(ge=0)
    tags: list[str] = Field(default_factory=list)

    @field_validator("sku")
    @classmethod
    def normalise(cls, v: str) -> str:
        return v.upper().strip()

    @model_validator(mode="after")
    def check_price_tag_consistency(self) -> Self:
        if "sale" in self.tags and self.price_cents == 0:
            raise ValueError("Sale items must have a price")
        return self

# Copy with changes (immutable update)
updated = item.model_copy(update={"price_cents": 999})

# Settings
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", frozen=True)
    api_key: str = Field(alias="API_KEY")
    debug: bool = Field(default=False, alias="DEBUG")
```

---

## Pattern Matching

```python
# Structural
match event:
    case {"type": "order", "id": int(oid)}:
        handle_order(oid)
    case {"type": "cancel"}:
        handle_cancel()
    case _:
        # A dict is never exhausted, so assert_never does not apply here
        raise ValueError(f"Unknown event: {event!r}")

# With guard
match value:
    case int(x) if x < 0:
        return "negative"
    case int(x) if x == 0:
        return "zero"
    case int():
        return "positive"
    case str():
        return "string"
```

---

## Result Type

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Ok[T]: value: T

@dataclass(frozen=True)
class Err[E]: error: E

type Result[T, E] = Ok[T] | Err[E]

# Usage
def divide(a: float, b: float) -> Result[float, str]:
    if b == 0:
        return Err("division by zero")
    return Ok(a / b)

match divide(10, 0):
    case Ok(value=v): print(v)
    case Err(error=e): print(f"Error: {e}")
```

---

## Error Handling

```python
# Specific exceptions + chaining
try:
    result = parse(raw)
except (ValueError, KeyError) as exc:
    raise DomainError("Parse failed") from exc

# Logging
import logging
logger = logging.getLogger(__name__)
logger.error("Failed order %s: %s", order_id, exc, exc_info=True)
```

---

## Static Analysis Commands

```bash
ruff check --fix --output-format=concise .
ruff format .
ty check --output-format=concise
```

---

## Common Field Constraints

```python
Field(gt=0)          # > 0
Field(ge=0)          # >= 0
Field(lt=100)        # < 100
Field(le=100)        # <= 100
Field(min_length=1)  # non-empty string
Field(max_length=50) # bounded string
Field(pattern=r"^\d{4}$")  # regex
Field(default_factory=list)  # mutable default
```

---

## Checklist (copy-paste)

```
- [ ] .python-version read
- [ ] Existing conventions followed
- [ ] All functions fully typed
- [ ] Pydantic at every boundary
- [ ] No DataFrames crossing domain boundary
- [ ] Every I/O dependency behind an abstract port, injected
- [ ] ruff check --fix && ruff format — clean
- [ ] ty check — clean
- [ ] Tests exist; no excessive mocking
```
