# Complete CLI Examples

Two complete examples: a service management CLI and a standalone tool.

---

## Example 1 — Service Management CLI

A CLI for an orders service. Runs in the service environment,
uses `ApplicationContainer` to access domain services.

### File structure

```
cli/
├── __init__.py
├── main.py          # root Typer app, registers sub-apps
├── container.py     # container_context() helper
├── orders.py        # order management commands
└── customers.py     # customer management commands
```

### `cli/container.py`

```python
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
```

### `cli/orders.py`

```python
import asyncio
import json
from enum import Enum
from typing import Annotated

import typer

from cli.container import container_context

app = typer.Typer(help="Order management commands.")


class OutputFormat(str, Enum):
    text = "text"
    json = "json"


@app.command()
def reprocess(
    limit: Annotated[int, typer.Option(help="Max failed orders to reprocess")] = 50,
    format: Annotated[OutputFormat, typer.Option(help="Output format")] = OutputFormat.text,
) -> None:
    """Reprocess orders that failed due to transient errors."""
    try:
        asyncio.run(_reprocess(limit=limit, format=format))
    except KeyboardInterrupt:
        typer.echo("\nInterrupted.", err=True)
        raise typer.Exit(code=130)
    except Exception as exc:
        typer.echo(f"Error: {exc}", err=True)
        raise typer.Exit(code=1)


async def _reprocess(limit: int, format: OutputFormat) -> None:
    async with container_context() as container:
        orders = await container.order_service.list_failed(limit=limit)

        if not orders:
            typer.echo("No failed orders found.")
            return

        typer.echo(f"Found {len(orders)} failed orders", err=True)
        reprocessed = []
        failed = []

        with typer.progressbar(orders, label="Reprocessing", file=None) as progress:
            for order in progress:
                try:
                    await container.order_service.reprocess(order.id)
                    reprocessed.append(order.id)
                except Exception as exc:
                    typer.echo(f"\n  ✗ {order.id}: {exc}", err=True)
                    failed.append(order.id)

        if format == OutputFormat.json:
            typer.echo(json.dumps({"reprocessed": reprocessed, "failed": failed}))
        else:
            typer.echo(f"Done. Reprocessed: {len(reprocessed)}, Failed: {len(failed)}")

        if failed:
            raise typer.Exit(code=1)


@app.command()
def expire(
    older_than_days: Annotated[int, typer.Option(help="Expire orders older than N days")] = 30,
    yes: Annotated[bool, typer.Option("--yes", "-y", help="Skip confirmation")] = False,
) -> None:
    """Expire stale pending orders."""
    if not yes:
        typer.confirm(
            f"Expire all pending orders older than {older_than_days} days?",
            abort=True,
        )
    try:
        asyncio.run(_expire(older_than_days=older_than_days))
    except KeyboardInterrupt:
        typer.echo("\nInterrupted.", err=True)
        raise typer.Exit(code=130)
    except Exception as exc:
        typer.echo(f"Error: {exc}", err=True)
        raise typer.Exit(code=1)


async def _expire(older_than_days: int) -> None:
    async with container_context() as container:
        count = await container.order_service.expire_stale(older_than_days=older_than_days)
        typer.echo(f"Expired {count} orders.")
```

### `cli/main.py`

```python
import typer
from cli import orders, customers

app = typer.Typer(name="myservice-cli", help="myservice management commands.")
app.add_typer(orders.app, name="orders")
app.add_typer(customers.app, name="customers")

if __name__ == "__main__":
    app()
```

### `pyproject.toml`

```toml
[project.scripts]
myservice-cli = "cli.main:app"
```

### Usage

```bash
myservice-cli orders reprocess --limit 100
myservice-cli orders reprocess --format json | jq .
myservice-cli orders expire --older-than-days 7 --yes
myservice-cli customers sync
```

---

## Example 2 — Standalone Import Tool

An independent tool with its own repo and venv. Imports customer records
from a CSV file into a target service via HTTP.

### File structure

```
import-tool/
├── pyproject.toml
├── importtool/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   └── client.py
└── tests/
    └── test_main.py
```

### `importtool/config.py`

```python
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class ToolSettings(BaseSettings):
    # validate_by_name lets callers pass api_url=...; without it ty reports unknown-argument
    model_config = SettingsConfigDict(env_file=".env", frozen=True, validate_by_name=True)

    api_url: str = Field(alias="API_URL")
    api_key: str = Field(alias="API_KEY")
    timeout_seconds: int = Field(default=30, alias="TIMEOUT_SECONDS")
```

### `importtool/main.py`

```python
import asyncio
import csv
from pathlib import Path
from typing import Annotated

import typer

from importtool.client import CustomerApiClient
from importtool.config import ToolSettings

app = typer.Typer(name="import-tool", help="Import customer records from CSV.")


@app.command()
def run(
    input_file: Annotated[
        Path,
        typer.Argument(exists=True, readable=True, help="Path to customer CSV file"),
    ],
    api_url: Annotated[
        str,
        typer.Option(envvar="API_URL", help="Target API base URL"),
    ] = "http://localhost:8000",
    batch_size: Annotated[int, typer.Option(help="Records per batch")] = 100,
    yes: Annotated[bool, typer.Option("--yes", "-y")] = False,
) -> None:
    """Import customer records from a CSV file into the target system."""
    row_count = sum(1 for _ in open(input_file)) - 1  # exclude header
    if not yes:
        typer.confirm(f"Import {row_count} records from {input_file}?", abort=True)

    try:
        asyncio.run(_run(input_file=input_file, api_url=api_url, batch_size=batch_size))
    except KeyboardInterrupt:
        typer.echo("\nInterrupted.", err=True)
        raise typer.Exit(code=130)
    except Exception as exc:
        typer.echo(f"Error: {exc}", err=True)
        raise typer.Exit(code=1)


async def _run(input_file: Path, api_url: str, batch_size: int) -> None:
    settings = ToolSettings(api_url=api_url)
    imported = failed = 0

    async with CustomerApiClient(base_url=settings.api_url, api_key=settings.api_key) as client:
        with open(input_file, newline="") as f:
            reader = csv.DictReader(f)
            batch: list[dict] = []

            for row in reader:
                batch.append(row)
                if len(batch) >= batch_size:
                    ok, err = await client.import_batch(batch)
                    imported += ok
                    failed += err
                    typer.echo(f"  Imported {imported}, failed {failed}...", err=True)
                    batch = []

            if batch:
                ok, err = await client.import_batch(batch)
                imported += ok
                failed += err

    typer.echo(f"Done. Imported: {imported}, Failed: {failed}")
    if failed:
        raise typer.Exit(code=1)


if __name__ == "__main__":
    app()
```

### `pyproject.toml`

```toml
[project]
name = "import-tool"
version = "0.1.0"
dependencies = [
    "typer>=0.12",
    "httpx>=0.27",
    "pydantic>=2.0",
    "pydantic-settings>=2.0",
]

[project.scripts]
import-tool = "importtool.main:app"
```

### `tests/test_main.py`

```python
import pytest
from pathlib import Path
from unittest.mock import AsyncMock, patch


@pytest.mark.asyncio
async def test_run_imports_all_rows(tmp_path: Path) -> None:
    csv_file = tmp_path / "customers.csv"
    csv_file.write_text("name,email\nAlice,alice@example.com\nBob,bob@example.com\n")

    mock_client = AsyncMock()
    mock_client.import_batch.return_value = (2, 0)
    mock_client.__aenter__ = AsyncMock(return_value=mock_client)
    mock_client.__aexit__ = AsyncMock(return_value=None)

    with patch("importtool.main.CustomerApiClient", return_value=mock_client):
        from importtool.main import _run
        await _run(input_file=csv_file, api_url="http://test", batch_size=100)

    mock_client.import_batch.assert_called_once()
    rows = mock_client.import_batch.call_args[0][0]
    assert len(rows) == 2
    assert rows[0]["name"] == "Alice"


@pytest.mark.asyncio
async def test_run_exits_1_when_some_rows_fail(tmp_path: Path) -> None:
    csv_file = tmp_path / "customers.csv"
    csv_file.write_text("name,email\nAlice,alice@example.com\n")

    mock_client = AsyncMock()
    mock_client.import_batch.return_value = (0, 1)  # all failed
    mock_client.__aenter__ = AsyncMock(return_value=mock_client)
    mock_client.__aexit__ = AsyncMock(return_value=None)

    import typer
    with patch("importtool.main.CustomerApiClient", return_value=mock_client):
        from importtool.main import _run
        with pytest.raises(typer.Exit) as exc_info:
            await _run(input_file=csv_file, api_url="http://test", batch_size=100)

    assert exc_info.value.exit_code == 1
```
