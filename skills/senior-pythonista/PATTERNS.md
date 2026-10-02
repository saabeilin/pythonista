# Patterns

Common implementation patterns. Load this file when implementing any of these concerns.

## Configuration Management

```python
from pydantic import Field, ConfigDict
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    """Load config from environment or .env file."""

    model_config = ConfigDict(env_file=".env", frozen=True)

    database_url: str = Field(alias="DATABASE_URL")
    api_key: str = Field(alias="API_KEY")
    worker_count: int = Field(default=4, alias="WORKER_COUNT", ge=1, le=64)
    debug: bool = Field(default=False, alias="DEBUG")


# Singleton — initialise once at startup, inject everywhere
_settings: Settings | None = None

def get_settings() -> Settings:
    global _settings
    if _settings is None:
        _settings = Settings()
    return _settings
```

---

## Async I/O

```python
import asyncio
from collections.abc import AsyncIterator
import httpx


# Always use a shared client — don't open one per request
class HttpAdapter:
    def __init__(self, base_url: str, timeout: float = 10.0) -> None:
        self._client = httpx.AsyncClient(base_url=base_url, timeout=timeout)

    async def close(self) -> None:
        await self._client.aclose()

    async def __aenter__(self) -> "HttpAdapter":
        return self

    async def __aexit__(self, *_: object) -> None:
        await self.close()

    async def get_json(self, path: str) -> dict[str, object]:
        response = await self._client.get(path)
        response.raise_for_status()
        return response.json()  # type: ignore[no-any-return]


# Async generator for streaming results
async def paginate(
    adapter: HttpAdapter,
    path: str,
    page_size: int = 100,
) -> AsyncIterator[list[dict[str, object]]]:
    page = 0
    while True:
        data = await adapter.get_json(f"{path}?page={page}&size={page_size}")
        items = data.get("items", [])
        if not items:
            return
        yield items  # type: ignore[misc]
        page += 1
```

---

## Result Type

Use when a failure is *expected and recoverable* — not for programmer errors.

```python
from dataclasses import dataclass
from typing import Generic, TypeVar, Never

T = TypeVar("T")
E = TypeVar("E")


@dataclass(frozen=True)
class Ok(Generic[T]):
    value: T


@dataclass(frozen=True)
class Err(Generic[E]):
    error: E


Result = Ok[T] | Err[E]


def assert_never(value: Never) -> Never:
    raise AssertionError(f"Unhandled case: {value!r}")


# Usage
def parse_quantity(raw: str) -> Result[int, str]:
    try:
        qty = int(raw)
    except ValueError:
        return Err(f"{raw!r} is not a valid integer")
    if qty < 1:
        return Err(f"Quantity must be ≥ 1, got {qty}")
    return Ok(qty)


# Callers use match — exhaustiveness is enforced by ty
result = parse_quantity(user_input)
match result:
    case Ok(value=qty):
        process(qty)
    case Err(error=msg):
        print(f"Error: {msg}")
    case _ as unreachable:
        assert_never(unreachable)
```

---

## Logging

```python
import logging

logger = logging.getLogger(__name__)   # Module-level; never root logger

# Use % formatting, not f-strings — deferred evaluation
logger.info("Processing order %s for customer %s", order_id, customer_id)
logger.warning("Retry %d/%d for %s", attempt, max_attempts, endpoint)
logger.error("Failed to save order %s: %s", order_id, exc, exc_info=True)

# Structured logging adapter (if project uses structlog)
import structlog
log = structlog.get_logger()
log.info("order.approved", order_id=order_id, amount_cents=amount)
```

---

## Retry with Exponential Backoff

```python
import time
import logging
from collections.abc import Callable
from typing import TypeVar

T = TypeVar("T")
logger = logging.getLogger(__name__)


def with_retry(
    fn: Callable[[], T],
    *,
    max_attempts: int = 3,
    base_delay: float = 1.0,
    backoff: float = 2.0,
    exceptions: tuple[type[Exception], ...] = (Exception,),
) -> T:
    for attempt in range(1, max_attempts + 1):
        try:
            return fn()
        except exceptions as exc:
            if attempt == max_attempts:
                raise
            delay = base_delay * backoff ** (attempt - 1)
            logger.warning(
                "Attempt %d/%d failed (%s); retrying in %.1fs",
                attempt, max_attempts, exc, delay,
            )
            time.sleep(delay)
    raise RuntimeError("unreachable")
```

---

## Context Managers for Resource Cleanup

```python
from contextlib import contextmanager
from collections.abc import Generator


@contextmanager
def managed_transaction(conn: Connection) -> Generator[Cursor, None, None]:
    cursor = conn.cursor()
    try:
        yield cursor
        conn.commit()
    except Exception:
        conn.rollback()
        raise
    finally:
        cursor.close()


# Usage
with managed_transaction(conn) as cursor:
    cursor.execute("INSERT INTO orders VALUES (%s)", (order_id,))
```
