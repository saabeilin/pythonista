---
name: python-testing
description: >
  pytest mechanics, fixture design, test architecture, and test organisation
  for Python codebases. Use this skill whenever writing, reviewing, or fixing
  Python tests of any kind — unit tests, workflow/scenario tests, property-based
  tests, or integration tests. Use it when someone mentions pytest, conftest,
  fixtures, test factories, parametrize, pandera, hypothesis, mutation testing,
  cyclomatic complexity, or any test file (test_*.py / *_test.py). Use it when
  a task says "add tests", "make this testable", "write a test for X", "improve
  testability", or "why is this hard to test". Always active alongside
  senior-pythonista — never in isolation.
---

# python-testing

pytest mechanics, test architecture, and test organisation for everyone.
The *why* of testing lives in `senior-pythonista → TESTING.md`.
This skill covers *how*.

Assumes: `senior-pythonista` is active. Does not repeat philosophy or toolchain.

---

## Mental Model: Tests Are a Design Pressure Gauge

If code is hard to test, the design is telling you something:

- **Hard to isolate** → too many dependencies; missing a port (see `python-hexagonal`)
- **Hard to name** → unclear responsibility; split the unit
- **Hard to arrange** → too many required collaborators; inject less, abstract more
- **Hard to assert** → side effects tangled with logic; separate them

Diagnose the structural problem before papering it over with complex test setup.

---

## Project Structure

```
project-root/
├── src/
│   └── my_module/
│       ├── domain/
│       ├── application/
│       ├── adapters/
│       └── infrastructure/
└── tests/
    ├── conftest.py             # project-wide fixtures ONLY
    ├── fakes/                  # InMemory* adapters — shared across all tiers
    │   ├── __init__.py
    │   ├── repositories.py
    │   └── clients.py
    ├── builders.py             # Domain object builders
    ├── unit/                   # ← default pytest target
    │   ├── conftest.py
    │   └── my_module/          # mirrors src/ exactly
    │       ├── domain/
    │       ├── application/
    │       └── adapters/
    ├── workflow/               # also called: scenario, subcutaneous
    │   ├── conftest.py
    │   └── test_order_lifecycle.py
    └── e2e/                    # excluded from default pytest run
        └── conftest.py
```

`tests/unit/` **mirrors the source tree exactly** — finding the test for any
module is mechanical. Never mix unit and workflow tests in the same directory.

---

## Test Tiers

```
       [E2E]              ← sanity check only; never the primary safety net
    [Workflow/Scenario]   ← real domain logic, fake infrastructure
  [Property / Contract]   ← invariants, solver feasibility, ML output shape
[Unit]                    ← business logic, pure functions, all fakes
```

| Tier | What runs | Infrastructure | When |
|---|---|---|---|
| `unit/` | One function or class | All fakes | Every `pytest` invocation |
| `workflow/` | Use case end-to-end | Fakes + fake HTTP | Every `pytest` invocation |
| `e2e/` | Full stack | Real infra | CI on merge/release only |

---

## pyproject.toml — Default Run Configuration

Plain `pytest` runs `unit/` and `workflow/` only. `e2e/` is never
included unless explicitly targeted.

```toml
[tool.pytest.ini_options]
addopts = "-ra -q --strict-markers"
testpaths = ["tests/unit", "tests/workflow"]
markers = [
    "integration: marks tests that require running external infrastructure",
]

[tool.ruff.lint]
extend-select = ["C901"]   # extend-select keeps ruff's default rules; select would replace them

[tool.ruff.lint.mccabe]
max-complexity = 10
```

The `integration` marker is **optional** — for individual tests inside `workflow/`
that happen to need real infra. The directory separation does the heavy lifting.

---

## Test Doubles — Use the Right One

Never reach for `unittest.mock.Mock` by default. Overusing mocks produces
tests that verify wiring, not behaviour, and break on every refactor.

| Double | Behaviour | Best for |
|---|---|---|
| **Stub** | Returns fixed data, no logic | Repository reads, config values |
| **Fake** | Simplified working implementation | In-memory DB, fake solver, fake ML model |
| **Mock** | Asserts it was called with args | Verifying a side-effect (event published) |
| **Spy** | Records calls without asserting | Observing without controlling |

**Prefer Fakes.** Keep a canonical `tests/fakes/` directory that all tiers
import from. Never duplicate fake implementations across test files.

---

## Unit Tests

One function or method at a time. All external dependencies replaced with
test doubles. Pure `pytest` functions — no classes.

```python
# tests/unit/my_module/domain/test_order_rules.py

def test_total_cents_multiplies_quantity_by_unit_price() -> None:
    lines = [OrderLine(sku="A", quantity=2, unit_price_cents=500)]
    assert total_cents(lines) == 1000


@pytest.mark.parametrize(
    "status",
    ["pending", "shipped", "cancelled"],
    ids=["pending", "shipped", "cancelled"],
)
def test_cannot_ship_from_non_picking_status(status: str) -> None:
    order = OrderBuilder().build().model_copy(update={"status": status})
    assert can_ship(order) is False
```

---

## Workflow / Scenario Tests (Subcutaneous)

Exercise a full use case — real domain service + real domain logic —
with all *infrastructure* replaced by fakes.

**Use class-based tests here.** Classes group multi-step scenarios naturally
and share fixture setup without sharing mutable state between methods:

```python
# tests/workflow/test_order_lifecycle.py

class TestOrderApprovalWorkflow:
    """An order moves from pending → picking → shipped."""

    def test_pending_order_can_start_picking(
        self,
        service: FulfilmentService,
        orders: InMemoryOrderRepository,
        make_order: Callable[..., Order],
        stock: InMemoryStockChecker,
    ) -> None:
        order = make_order(status="pending", sku="WIDGET-A", quantity=2)
        stock.set("WIDGET-A", qty=10)

        service.start_picking(order.id)

        assert orders.get(order.id).status == "picking"  # ty: ignore[missing-union-attribute]

    def test_picking_order_can_ship(
        self,
        service: FulfilmentService,
        make_order: Callable[..., Order],
        notifier: InMemoryNotifier,
    ) -> None:
        order = make_order(status="picking")

        service.ship(order.id)

        assert notifier.was_notified_shipped(order.id)

    def test_shipped_order_cannot_be_cancelled(
        self,
        service: FulfilmentService,
        make_order: Callable[..., Order],
    ) -> None:
        order = make_order(status="shipped")

        with pytest.raises(InvalidTransitionError):
            service.cancel(order.id)
```

Each method is an independent test — no shared mutable state between methods.

---

## Test Naming

Pattern: `test_<unit>_<condition>_<expected_outcome>`

```python
def test_order_processor_when_quantity_is_zero_raises_validation_error(): ...
def test_solver_adapter_when_infeasible_problem_raises_infeasible_error(): ...
def test_demand_forecast_given_missing_sku_returns_empty_result(): ...
```

A failing test name in CI must tell the story without reading the body.

---

## Cyclomatic Complexity

CC is the number of independent paths through a function — and the minimum number
of test cases needed for full branch coverage. Gate via ruff `C901`:

| CC | Signal |
|---|---|
| 1–5 | Simple, trivially testable |
| 6–10 | Moderate, manageable |
| 11–20 | Hard to test fully — refactor candidate |
| 21+ | Rewrite candidate |

High CC almost always signals missing abstractions — the same decision in multiple
places, or defensive null checks that Pydantic/Pandera should absorb.

---

## Workflow

### 1. Orient First

```bash
find . -name "conftest.py" | sort
cat pyproject.toml | grep -A 20 "\[tool.pytest"
ls tests/unit/ tests/workflow/
```

Never create a fixture or fake that already exists.

### 2. Choose the Right Tier

- Pure logic, one unit → `tests/unit/`
- Full use case, fake infrastructure → `tests/workflow/`
- Real infrastructure required → `tests/e2e/`

### 3. Write — Arrange → Act → Assert

```python
def test_approve_order_sets_status(
    service: FulfilmentService,
    make_order: Callable[..., Order],
    orders: InMemoryOrderRepository,
) -> None:
    order = make_order(status="pending")        # Arrange

    service.approve(order.id)                   # Act

    assert orders.get(order.id).status == "approved"   # Assert
```

### 4. Before Committing

- [ ] `find . -name "conftest.py"` checked — no duplicate fixtures or fakes
- [ ] Each test has one logical assertion
- [ ] `e2e/` tests marked `@pytest.mark.integration`
- [ ] No `unittest.mock.patch` on code you own
- [ ] Parametrised tests have `ids=`
- [ ] `pytest -x` passes locally
- [ ] `ruff check` passes — CC ≤ 10

---

## Reference Files

| File | Load when… |
|---|---|
| [PATTERNS.md](./PATTERNS.md) | Fixtures, factories, Pandera, Hypothesis, contract testing |
| [ANTIPATTERNS.md](./ANTIPATTERNS.md) | Reviewing tests or diagnosing brittle test suites |
| [EXAMPLE.md](./EXAMPLE.md) | Need a full reference suite with all tiers |
| [QUICK_REFERENCE.md](./QUICK_REFERENCE.md) | Fast syntax lookup during test writing |
