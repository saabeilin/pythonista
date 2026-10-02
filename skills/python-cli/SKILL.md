---
name: python-cli
description: >
  Typer-based CLI tooling patterns for both service management commands and
  standalone internal tools. Use this skill whenever writing a CLI command,
  management script, or internal tool in Python. Use it when someone mentions
  Typer, Click, argparse, management commands (outside Django), CLI entry points,
  asyncio.run in a CLI context, or scripting that interacts with domain services.
  Use it when adding a new command to an existing Typer app, or bootstrapping
  a new standalone CLI tool. Always active alongside senior-pythonista. Load
  python-hexagonal too when the command drives domain services; skip it for a
  standalone one-off script.
  For Django management commands specifically, defer to Django built-ins —
  this skill covers everything else.
---

# python-cli

Two kinds of CLI in this stack. They share Typer as the standard but differ
in how they access application state.

| Kind | Boots | Config | Async |
|---|---|---|---|
| **Service command** | `ApplicationContainer` | Same env as service | `asyncio.run()` |
| **Standalone tool** | Nothing / its own setup | Own `.env` / flags | `asyncio.run()` when needed |

Django management commands use Django's built-in `BaseCommand` — this skill
does not cover them.

---

## Typer Basics — The Standard

Typer is the CLI framework. Always use it. Never `argparse`, never raw `sys.argv`.

```python
import typer
from typing import Annotated

app = typer.Typer(name="my-tool", help="Description of what this tool does.")


@app.command()
def main(
    entity_id: Annotated[str, typer.Argument(help="ID of the entity to process")],
    limit: Annotated[int, typer.Option(help="Max items to process")] = 100,
    output: Annotated[Path, typer.Option(help="Output file path")] = Path("out.json"),
) -> None:
    """Process an entity and write results."""
    ...


if __name__ == "__main__":
    app()
```

**Arguments** — positional, required, unnamed: `typer.Argument`
**Options** — named flags with `--`, optional or with defaults: `typer.Option`
**`Annotated`** — always use it; keeps type hint and Typer metadata together

---

## Service Commands — Booting the Application Container

A service command runs in the same environment as the service. It gets access
to domain services through the `ApplicationContainer`, which reads the same
config the service does.

The `ApplicationContainer` is a project-specific dataclass — this skill does
not prescribe its internals. What this skill prescribes is *how to use it*
from a CLI command.

### Sync entry point → async work

Typer callbacks are sync. Domain services are async. Bridge with `asyncio.run()`:

```python
import asyncio
import typer
from typing import Annotated
from myservice.container import ApplicationContainer, build_container

app = typer.Typer(name="orders-cli", help="Order management commands.")


@app.command()
def reprocess_failed_orders(
    limit: Annotated[int, typer.Option(help="Max orders to reprocess")] = 50,
) -> None:
    """Reprocess orders that failed due to transient errors."""
    asyncio.run(_reprocess_failed_orders(limit=limit))


async def _reprocess_failed_orders(limit: int) -> None:
    container = await build_container()
    try:
        orders = await container.order_service.list_failed(limit=limit)
        typer.echo(f"Found {len(orders)} failed orders")

        for order in orders:
            await container.order_service.reprocess(order.id)
            typer.echo(f"  ✓ Reprocessed order {order.id}")

        typer.echo(f"Done. Reprocessed {len(orders)} orders.")
    finally:
        await container.close()
```

### Pattern: one public Typer command, one private async function

```python
@app.command()
def do_thing(arg: Annotated[str, typer.Argument()]) -> None:
    """Public entry point — sync, minimal, just calls asyncio.run."""
    asyncio.run(_do_thing(arg))


async def _do_thing(arg: str) -> None:
    """All the real work lives here — async, testable."""
    container = await build_container()
    try:
        result = await container.some_service.do(arg)
        typer.echo(f"Result: {result}")
    finally:
        await container.close()
```

This keeps the Typer layer thin and makes the async function independently
testable without invoking Typer at all.

### Multiple commands in one app

Group related commands under a single Typer app with sub-commands:

```python
# cli/orders.py
import asyncio
import typer
from typing import Annotated
from myservice.container import build_container

app = typer.Typer(help="Order management commands.")


@app.command()
def reprocess(
    limit: Annotated[int, typer.Option()] = 50,
) -> None:
    """Reprocess failed orders."""
    asyncio.run(_reprocess(limit))


@app.command()
def expire(
    older_than_days: Annotated[int, typer.Option()] = 30,
) -> None:
    """Expire stale pending orders."""
    asyncio.run(_expire(older_than_days))


async def _reprocess(limit: int) -> None:
    container = await build_container()
    try:
        ...
    finally:
        await container.close()


async def _expire(older_than_days: int) -> None:
    container = await build_container()
    try:
        ...
    finally:
        await container.close()
```

```python
# cli/main.py — root app, registers sub-apps
import typer
from cli import orders, customers

app = typer.Typer(name="myservice-cli")
app.add_typer(orders.app, name="orders")
app.add_typer(customers.app, name="customers")

if __name__ == "__main__":
    app()
```

```bash
python -m cli.main orders reprocess --limit 100
python -m cli.main orders expire --older-than-days 7
python -m cli.main customers sync
```

---

## Standalone Tools

Standalone tools have their own repository, virtualenv, and dependencies.
They do not import from a service's `ApplicationContainer`.

```python
# tool.py
import asyncio
import csv
import typer
from pathlib import Path
from typing import Annotated
from mypackage.config import ToolSettings

app = typer.Typer(name="import-tool", help="Import customer records from CSV.")


@app.command()
def run(
    input_file: Annotated[Path, typer.Argument(help="Path to CSV file")],
    api_url: Annotated[str, typer.Option(envvar="API_URL", help="Target API base URL")],
    batch_size: Annotated[int, typer.Option(help="Records per batch")] = 100,
) -> None:
    """Import records from a CSV into the target system."""
    if not input_file.exists():
        typer.echo(f"File not found: {input_file}", err=True)
        raise typer.Exit(code=1)

    asyncio.run(_run(input_file, api_url, batch_size))


async def _run(input_file: Path, api_url: str, batch_size: int) -> None:
    settings = ToolSettings(api_url=api_url)
    # ... tool logic


if __name__ == "__main__":
    app()
```

### Config for standalone tools

Use `pydantic-settings` — same pattern as services, different settings class:

```python
from pydantic import Field
from pydantic_settings import BaseSettings
from pydantic import ConfigDict


class ToolSettings(BaseSettings):
    model_config = ConfigDict(env_file=".env", frozen=True)

    api_url: str = Field(alias="API_URL")
    api_key: str = Field(alias="API_KEY")
    timeout_seconds: int = Field(default=30, alias="TIMEOUT_SECONDS")
```

Prefer `envvar=` on Typer options for values that can come from either
the environment or the command line — this lets the tool work in both
interactive and automated (CI, cron) contexts.

---

## Exit Codes and Error Handling

```python
# Clean exit with non-zero code
raise typer.Exit(code=1)

# Exit with a message (stderr) and non-zero code
typer.echo("Something went wrong", err=True)
raise typer.Exit(code=1)

# Fatal error shorthand — prints message and exits 1
raise typer.BadParameter("Invalid value for --limit: must be positive")

# Abort (exit 1, no message)
raise typer.Abort()
```

Wrap the async function in a try/except at the Typer command level:

```python
@app.command()
def reprocess(limit: Annotated[int, typer.Option()] = 50) -> None:
    try:
        asyncio.run(_reprocess(limit))
    except KeyboardInterrupt:
        typer.echo("\nInterrupted.", err=True)
        raise typer.Exit(code=130)
    except Exception as exc:
        typer.echo(f"Error: {exc}", err=True)
        raise typer.Exit(code=1)
```

---

## Output Conventions

```python
# Normal output — stdout
typer.echo("Processing 42 items...")

# Error / warning — stderr (does not pollute piped output)
typer.echo("Warning: no items found", err=True)

# Progress through a collection
with typer.progressbar(items, label="Processing") as progress:
    for item in progress:
        process(item)

# Structured output for machine consumption
import json
typer.echo(json.dumps(result, default=str))
```

Rules:
- Informational messages → `typer.echo()`
- Errors and warnings → `typer.echo(..., err=True)`
- Never use `print()` — it bypasses Typer's output handling
- If output may be piped or parsed, write clean JSON to stdout and all
  human-readable messages to stderr

---

## Django Management Commands

Django commands use `BaseCommand` — defer to Django's built-in patterns.
This skill does not add conventions on top of Django's own.

Where domain services are needed inside a management command, call them
directly. Django's ORM initialisation serves as the composition root
for Django commands — no separate `ApplicationContainer` needed.

```python
# myapp/management/commands/reprocess_orders.py
from django.core.management.base import BaseCommand
from myapp.domain.services import OrderService
from myapp.infrastructure.db.repositories import DjangoOrderRepository


class Command(BaseCommand):
    help = "Reprocess failed orders"

    def add_arguments(self, parser):
        parser.add_argument("--limit", type=int, default=50)

    def handle(self, *args, **options):
        service = OrderService(repository=DjangoOrderRepository())
        orders = service.list_failed(limit=options["limit"])
        for order in orders:
            service.reprocess(order.id)
            self.stdout.write(f"Reprocessed {order.id}")
```

---

## Packaging Entry Points

Register CLI commands in `pyproject.toml` so they are available as shell
commands after `pip install`:

```toml
[project.scripts]
myservice-cli = "cli.main:app"
import-tool = "importtool.tool:app"
```

```bash
# After install
myservice-cli orders reprocess --limit 100
import-tool data/customers.csv --api-url https://api.example.com
```

---

## Checklist

- [ ] Typer used — not argparse, not Click directly, not raw sys.argv
- [ ] All arguments use `Annotated[type, typer.Argument(...)]`
- [ ] All options use `Annotated[type, typer.Option(...)]`
- [ ] Typer command is sync; async work in a private `_` function
- [ ] `asyncio.run()` called exactly once per command invocation
- [ ] `container.close()` in a `finally` block
- [ ] Errors go to stderr (`err=True`); non-zero exit code on failure
- [ ] `KeyboardInterrupt` caught and exits with code 130
- [ ] Entry points registered in `pyproject.toml`
- [ ] `ruff check` and `ty check` pass

---

## References

| File | Load when… |
|---|---|
| [PATTERNS.md](./PATTERNS.md) | Progress bars, confirmation prompts, structured output, testing |
| [ANTIPATTERNS.md](./ANTIPATTERNS.md) | Reviewing CLI code or diagnosing testability issues |
| [EXAMPLE.md](./EXAMPLE.md) | Complete worked service command and standalone tool |
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | Typer syntax, exit codes, output helpers |
