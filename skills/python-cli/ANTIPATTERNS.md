# CLI Anti-Patterns

---

## Structure

### ❌ Business logic in the Typer command

```python
# BAD — all the work is in the Typer callback
@app.command()
def reprocess(limit: int = 50) -> None:
    container = asyncio.run(build_container())
    orders = asyncio.run(container.order_service.list_failed(limit=limit))
    for order in orders:
        asyncio.run(container.order_service.reprocess(order.id))
        typer.echo(f"Reprocessed {order.id}")
```

Problems: multiple `asyncio.run()` calls (creates/destroys event loops per call),
no `finally` for cleanup, untestable without invoking Typer.

```python
# GOOD — thin Typer command, real work in async function
@app.command()
def reprocess(limit: Annotated[int, typer.Option()] = 50) -> None:
    asyncio.run(_reprocess(limit))

async def _reprocess(limit: int) -> None:
    async with container_context() as container:
        orders = await container.order_service.list_failed(limit=limit)
        for order in orders:
            await container.order_service.reprocess(order.id)
            typer.echo(f"Reprocessed {order.id}")
```

---

### ❌ Multiple `asyncio.run()` calls

```python
# BAD — creates a new event loop for every service call
@app.command()
def sync() -> None:
    customers = asyncio.run(fetch_customers())   # new loop
    for c in customers:
        asyncio.run(sync_customer(c.id))         # new loop per customer
```

`asyncio.run()` is called **once per command invocation**. Everything async
runs inside that single event loop.

---

### ❌ Container not closed on error

```python
# BAD — DB pool leaks if service raises
async def _reprocess(limit: int) -> None:
    container = await build_container()
    orders = await container.order_service.list_failed(limit=limit)  # might raise
    await container.close()   # never reached on exception
```

```python
# GOOD
async def _reprocess(limit: int) -> None:
    container = await build_container()
    try:
        orders = await container.order_service.list_failed(limit=limit)
    finally:
        await container.close()   # always runs
```

Or use `container_context()` which handles this automatically.

---

### ❌ Using `print()` instead of `typer.echo()`

```python
# BAD
print(f"Processed {count} orders")
print(f"Error: {exc}", file=sys.stderr)
```

```python
# GOOD
typer.echo(f"Processed {count} orders")
typer.echo(f"Error: {exc}", err=True)
```

`typer.echo()` respects Typer's output handling and test capture.
`print()` bypasses it — output won't be captured in tests.

---

### ❌ Swallowing exceptions silently

```python
# BAD — command exits 0 even when things go wrong
@app.command()
def reprocess() -> None:
    try:
        asyncio.run(_reprocess())
    except Exception:
        pass   # operator has no idea it failed
```

```python
# GOOD — surface the error, exit non-zero
@app.command()
def reprocess() -> None:
    try:
        asyncio.run(_reprocess())
    except KeyboardInterrupt:
        typer.echo("\nInterrupted.", err=True)
        raise typer.Exit(code=130)
    except Exception as exc:
        typer.echo(f"Error: {exc}", err=True)
        raise typer.Exit(code=1)
```

CI and monitoring depend on exit codes. A command that fails silently
is worse than one that fails loudly.

---

### ❌ Hardcoded config inside the command

```python
# BAD — no way to run against a different environment
async def _sync() -> None:
    client = httpx.AsyncClient(base_url="https://api.production.example.com")
```

```python
# GOOD — config from environment or CLI option
@app.command()
def sync(
    api_url: Annotated[str, typer.Option(envvar="API_URL")] = "http://localhost:8000",
) -> None:
    asyncio.run(_sync(api_url))
```

---

## Arguments and Options

### ❌ Raw types without `Annotated`

```python
# BAD — no help text, harder to type-check
@app.command()
def reprocess(limit: int = 50, output: Path = Path("out.json")) -> None: ...
```

```python
# GOOD
@app.command()
def reprocess(
    limit: Annotated[int, typer.Option(help="Max items to process")] = 50,
    output: Annotated[Path, typer.Option(help="Output file")] = Path("out.json"),
) -> None: ...
```

---

### ❌ No input validation

```python
# BAD — crashes with unhelpful error if file doesn't exist
@app.command()
def import_csv(path: Annotated[Path, typer.Argument()]) -> None:
    data = path.read_text()   # FileNotFoundError with no context
```

```python
# GOOD — Typer validates for you
@app.command()
def import_csv(
    path: Annotated[Path, typer.Argument(exists=True, readable=True, help="CSV to import")],
) -> None:
    data = path.read_text()
```

Typer's `Path` options support: `exists`, `file_okay`, `dir_okay`, `readable`,
`writable`, `resolve_path`.

---

### ❌ Destructive commands without confirmation

```python
# BAD — no guard on a dangerous operation
@app.command()
def purge_data(older_than_days: int = 365) -> None:
    asyncio.run(_purge(older_than_days))
```

Always add `--yes` / confirmation prompt for operations that delete or
mutate data irreversibly. Let automation pass `--yes` to skip.

---

## Testing

### ❌ Testing business logic through the CLI runner

```python
# BAD — tests Typer argument parsing AND business logic together
def test_reprocess_handles_empty_result() -> None:
    result = runner.invoke(app, ["orders", "reprocess", "--limit", "10"])
    assert "0 orders" in result.output   # fragile, couples to output wording
```

Test the `_async` function directly. Use `CliRunner` only for argument
parsing and exit code assertions.
