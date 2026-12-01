# CLI Patterns

Advanced patterns for progress reporting, prompts, structured output, and testing.

---

## Progress and Feedback

### Simple progress bar

```python
import typer

with typer.progressbar(items, label="Processing orders") as progress:
    for item in progress:
        process(item)
```

### Progress bar with async work

`typer.progressbar` is a plain sync context manager and iterator, so it works
inside a coroutine: collect items first, then `await` each step in the loop.

```python
async def _reprocess(limit: int) -> None:
    container = await build_container()
    try:
        orders = await container.order_service.list_failed(limit=limit)

        with typer.progressbar(orders, label="Reprocessing") as progress:
            for order in progress:
                await container.order_service.reprocess(order.id)
    finally:
        await container.close()
```

Never call `asyncio.get_event_loop().run_until_complete()` here: the loop is
already running, so it raises `RuntimeError`, and on Python 3.14
`get_event_loop()` also raises when no loop is set. `asyncio.run()` in the
sync Typer command is the only entry point into async code.

For large async workloads where collecting first isn't practical,
use a manual counter instead:

```python
async def _reprocess(limit: int) -> None:
    container = await build_container()
    try:
        processed = 0
        async for order in container.order_service.stream_failed(limit=limit):
            await container.order_service.reprocess(order.id)
            processed += 1
            typer.echo(f"\rProcessed {processed} orders...", nl=False)
        typer.echo(f"\rDone. Processed {processed} orders.    ")
    finally:
        await container.close()
```

---

## User Confirmation

For destructive operations:

```python
@app.command()
def delete_stale_orders(
    older_than_days: Annotated[int, typer.Option()] = 90,
    yes: Annotated[bool, typer.Option("--yes", "-y", help="Skip confirmation")] = False,
) -> None:
    """Delete orders older than N days with no activity."""
    if not yes:
        typer.confirm(
            f"Delete all orders older than {older_than_days} days?",
            abort=True,   # raises typer.Abort() if user says no
        )
    asyncio.run(_delete_stale_orders(older_than_days))
```

The `--yes` / `-y` flag lets automation skip confirmation:

```bash
myservice-cli orders delete-stale --older-than-days 90 --yes
```

---

## Structured / Machine-Readable Output

When output may be consumed by scripts or CI:

```python
import json
import typer
from enum import Enum

class OutputFormat(str, Enum):
    text = "text"
    json = "json"


@app.command()
def list_failed(
    format: Annotated[OutputFormat, typer.Option()] = OutputFormat.text,
) -> None:
    """List failed orders."""
    asyncio.run(_list_failed(format))


async def _list_failed(format: OutputFormat) -> None:
    container = await build_container()
    try:
        orders = await container.order_service.list_failed()
        if format == OutputFormat.json:
            typer.echo(json.dumps([o.model_dump(mode="json") for o in orders]))
        else:
            for order in orders:
                typer.echo(f"{order.id}  {order.status}  {order.created_at.date()}")
    finally:
        await container.close()
```

Rule: JSON always to stdout, human text always to stdout,
errors and warnings always to stderr.

---

## Container Lifecycle Helper

Avoid repeating the `build / try / finally / close` pattern in every command.
Extract a context manager:

```python
# cli/container.py
import asyncio
from contextlib import asynccontextmanager
from collections.abc import AsyncIterator
from myservice.container import ApplicationContainer, build_container


@asynccontextmanager
async def container_context() -> AsyncIterator[ApplicationContainer]:
    container = await build_container()
    try:
        yield container
    finally:
        await container.close()


def run_with_container(coro):
    """Run an async function that receives a container. For use in Typer commands."""
    async def _inner(*args, **kwargs):
        async with container_context() as container:
            await coro(container, *args, **kwargs)
    asyncio.run(_inner())
```

Usage:

```python
@app.command()
def reprocess(limit: Annotated[int, typer.Option()] = 50) -> None:
    async def _work(container: ApplicationContainer) -> None:
        orders = await container.order_service.list_failed(limit=limit)
        for order in orders:
            await container.order_service.reprocess(order.id)
            typer.echo(f"✓ {order.id}")

    run_with_container(_work)
```

---

## Batch Processing Pattern

For commands that process many items, always support batching and
report progress clearly:

```python
async def _sync_customers(batch_size: int) -> None:
    async with container_context() as container:
        total = await container.customer_service.count_pending_sync()
        typer.echo(f"Syncing {total} customers in batches of {batch_size}")

        synced = failed = 0
        async for batch in container.customer_service.stream_pending(batch_size=batch_size):
            results = await asyncio.gather(
                *[container.customer_service.sync(c.id) for c in batch],
                return_exceptions=True,
            )
            for customer, result in zip(batch, results):
                if isinstance(result, Exception):
                    typer.echo(f"  ✗ {customer.id}: {result}", err=True)
                    failed += 1
                else:
                    synced += 1

        typer.echo(f"Done. Synced: {synced}, Failed: {failed}")
        if failed:
            raise typer.Exit(code=1)
```

---

## Testing CLI Commands

Test the async `_` functions directly — do not invoke Typer via the CLI runner
for service command logic:

```python
# tests/unit/cli/test_orders_commands.py
import pytest
from tests.fakes.containers import FakeApplicationContainer


@pytest.fixture
def fake_container() -> FakeApplicationContainer:
    return FakeApplicationContainer()


@pytest.mark.asyncio
async def test_reprocess_calls_service_for_each_failed_order(
    fake_container: FakeApplicationContainer,
    monkeypatch: pytest.MonkeyPatch,
) -> None:
    from cli.orders import _reprocess

    # Seed fake container with failed orders
    fake_container.order_service.seed_failed(order_ids=["o-1", "o-2"])

    # Patch build_container to return the fake
    monkeypatch.setattr("cli.orders.build_container", lambda: fake_container)

    await _reprocess(limit=10)

    assert fake_container.order_service.reprocessed == ["o-1", "o-2"]
```

For testing output format and argument parsing, use Typer's test runner:

```python
from typer.testing import CliRunner
from cli.main import app

runner = CliRunner()

def test_missing_required_argument_exits_with_error() -> None:
    result = runner.invoke(app, ["orders", "reprocess", "--limit", "-1"])
    assert result.exit_code != 0
```

Use the `CliRunner` only for argument parsing and exit code assertions —
not for testing business logic.
