# Testing Philosophy

This file covers **what good tests look like and why**. It is intentionally
free of pytest mechanics — those live in `python-testing`. Domain-specific
testing for non-deterministic systems (solvers, ML models) lives in the
respective role skill.

---

## The Contract

Everyone writes tests. Data scientists, OR experts, MLEs, SWEs — there is no
role exemption. Code without tests is a liability, not a contribution.

---

## What Makes a Test Good

A good test:

1. **Tests behaviour, not implementation.** It describes *what* the system does,
   not *how* it does it internally. Renaming a private method should never
   break a test.

2. **Has one reason to fail.** One logical assertion per test. When a test
   fails, the name and assertion together tell you exactly what broke.

3. **Is isolated.** Tests do not share mutable state. Each test sets up its
   own world from scratch.

4. **Is fast by default.** The full unit test suite must complete in seconds.
   Tests that touch a network, database, or filesystem are integration tests —
   mark them `@pytest.mark.slow` and run them separately in CI.

5. **Reads like a specification.** `test_approve_order_sets_status_to_approved`
   is a spec. `test_order_1` is noise.

---

## The Testing Pyramid

```
         ▲  E2E / contract
        ▲▲▲  Integration (DB, HTTP, cloud)
      ▲▲▲▲▲▲▲  Unit (pure logic, in-memory adapters)
```

Write most tests at the unit level. Unit tests here means:
- Pure functions — called directly, no fixtures
- Domain services — wired with in-memory adapters (not mocks)

Integration tests verify that adapters work against real infrastructure.
Keep them small in number and fast in scope.

---

## In-Memory Adapters Over Mocks

Writing the adapters themselves, and the ports they satisfy: see `python-hexagonal`.

The most important testing pattern in this codebase:

```
Mock                          In-memory adapter
─────────────────────────     ──────────────────────────
Couples test to internals     Tests through the port
Breaks on refactor            Survives refactor
Hard to read                  Reads like production code
"Did save() get called?"      "Is the order saved?"
```

Write an `InMemory*` implementation for every port. Put them in
`tests/fakes/`. Reuse them across test modules via pytest fixtures.

---

## When Mocking Is Acceptable

- **External HTTP** — you don't control the server; use `respx` or `responses`
- **System clock** — use `freezegun` or `pytest-mock`'s `mocker.patch`
- **File paths that must be specific** — but prefer `tmp_path` fixture first
- **Third-party SDKs with no test double** — mock the SDK boundary,
  not your own code

Never mock something you own. If your own code is hard to test without mocking,
that is a design signal: extract the hard-to-test part behind a port.

---

## Coverage

Coverage is a tool, not a target. 100% coverage with trivial tests is worse
than 70% coverage with meaningful tests.

What coverage *is* useful for:
- Finding code paths that no test exercises at all
- Spotting dead code

What it *cannot* tell you:
- Whether the tested behaviour is correct
- Whether edge cases are handled

Do not add a `# pragma: no cover` to avoid a metric. Either write the test
or delete the code.

---

## Non-Deterministic Systems

Optimization solvers and ML models produce outputs that are not exactly
reproducible across runs. Standard `assert output == expected` breaks down.

The principle is the same — test *behaviour* not *exact values*:
- Solver: assert feasibility and constraint satisfaction, not exact objective value
- ML model: assert distribution properties and threshold crossings, not exact scores

For details:
→ `python-or-expert` — solver testing patterns
→ `python-data-scientist` — model evaluation and statistical assertion patterns
