# CLI Quick Reference

---

## Command Skeleton

```python
import asyncio
import typer
from typing import Annotated
from pathlib import Path

app = typer.Typer(name="my-tool", help="What this tool does.")


@app.command()
def do_thing(
    entity_id: Annotated[str, typer.Argument(help="Entity to process")],
    limit: Annotated[int, typer.Option(help="Max items")] = 100,
    output: Annotated[Path, typer.Option(help="Output path")] = Path("out.json"),
) -> None:
    """Command docstring shown in --help."""
    try:
        asyncio.run(_do_thing(entity_id, limit, output))
    except KeyboardInterrupt:
        typer.echo("\nInterrupted.", err=True)
        raise typer.Exit(code=130)
    except Exception as exc:
        typer.echo(f"Error: {exc}", err=True)
        raise typer.Exit(code=1)


async def _do_thing(entity_id: str, limit: int, output: Path) -> None:
    async with container_context() as container:
        result = await container.some_service.process(entity_id, limit=limit)
        typer.echo(f"Done: {result}")


if __name__ == "__main__":
    app()
```

---

## Typer Argument Types

```python
# Positional — required
entity_id: Annotated[str, typer.Argument(help="...")]

# Option with default
limit: Annotated[int, typer.Option(help="...")] = 100

# Flag (bool option)
verbose: Annotated[bool, typer.Option("--verbose", "-v")] = False
yes: Annotated[bool, typer.Option("--yes", "-y", help="Skip confirmation")] = False

# Option from env var OR CLI flag
api_url: Annotated[str, typer.Option(envvar="API_URL", help="...")]

# Path with validation
input_file: Annotated[Path, typer.Argument(exists=True, readable=True)]
output_dir: Annotated[Path, typer.Option(file_okay=False, dir_okay=True)]

# Enum choice
class Format(str, Enum):
    text = "text"
    json = "json"

format: Annotated[Format, typer.Option()] = Format.text
```

---

## Exit Codes

```python
raise typer.Exit(code=0)        # success (default)
raise typer.Exit(code=1)        # general error
raise typer.Exit(code=130)      # interrupted (Ctrl+C convention)
raise typer.Abort()             # user cancelled, exit 1, no message
raise typer.BadParameter("msg") # invalid argument, exit 2
```

---

## Output

```python
typer.echo("message")              # stdout
typer.echo("error", err=True)      # stderr
typer.echo(json.dumps(data))       # machine-readable stdout

with typer.progressbar(items, label="Processing") as progress:
    for item in progress:
        process(item)

typer.confirm("Are you sure?", abort=True)   # aborts if user says no
```

---

## Container Lifecycle

```python
# Option A: explicit try/finally
async def _work(...) -> None:
    container = await build_container()
    try:
        ...
    finally:
        await container.close()

# Option B: context manager (preferred when available)
async def _work(...) -> None:
    async with container_context() as container:
        ...
```

---

## Multiple Commands

```python
# Sub-app
orders_app = typer.Typer(help="Order commands.")

@orders_app.command()
def reprocess(...): ...

@orders_app.command()
def expire(...): ...

# Root app
root = typer.Typer()
root.add_typer(orders_app, name="orders")

# Usage: tool orders reprocess / tool orders expire
```

---

## pyproject.toml Entry Points

```toml
[project.scripts]
myservice-cli = "cli.main:app"
my-tool = "mytool.main:app"
```

---

## Testing

```python
# Business logic — test async function directly
@pytest.mark.asyncio
async def test_reprocess_logic(monkeypatch, fake_container):
    monkeypatch.setattr("cli.orders.build_container", lambda: fake_container)
    await _reprocess(limit=10)
    assert fake_container.order_service.reprocessed_count == 2

# Argument parsing — use CliRunner
from typer.testing import CliRunner
runner = CliRunner()

def test_invalid_limit_exits_with_error():
    result = runner.invoke(app, ["reprocess", "--limit", "abc"])
    assert result.exit_code != 0
```

---

## Django Management Command Reference

```python
from django.core.management.base import BaseCommand

class Command(BaseCommand):
    help = "Description"

    def add_arguments(self, parser):
        parser.add_argument("--limit", type=int, default=50)

    def handle(self, *args, **options):
        # call domain services directly — Django ORM is the composition root
        self.stdout.write("Done")
        self.stderr.write("Warning")
```

---

## Checklist

```
- [ ] Typer used — not argparse, click, or sys.argv
- [ ] All args/options use Annotated[type, typer.Argument/Option(...)]
- [ ] Typer command is sync; async work in private _function
- [ ] asyncio.run() called exactly once per command
- [ ] container.close() in finally (or use container_context())
- [ ] Errors → stderr (err=True); exit code non-zero on failure
- [ ] KeyboardInterrupt caught → exit 130
- [ ] Entry points in pyproject.toml
- [ ] ruff check + ty check pass
```
