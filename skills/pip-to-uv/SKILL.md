---
name: pip-to-uv
description: >
  Step-by-step migration of a Python project from pip/requirements.txt to uv,
  covering pyproject.toml, Dockerfile, GitHub Actions CI, Makefile, Dependabot,
  and local venv. Use this skill whenever someone asks to migrate to uv, switch
  from pip to uv, adopt uv as a package manager, or modernise Python dependency
  management. Also trigger when someone is already mid-migration and asks about
  uv sync flags, CI setup with astral-sh/setup-uv, uv.lock, or Dependabot uv
  ecosystem configuration.
---

# pip → uv Migration

Migrating to uv touches six surfaces. Work through them in order; each section
lists the change, the reason, and the common mistake to avoid.

---

## 0. Pre-flight

1. Ensure `pyproject.toml` exists and has a `[project]` table with
   `requires-python`. If the project still uses only `requirements*.txt`, port
   dependencies to `pyproject.toml` first.
2. Run `uv lock` to generate `uv.lock`. **Commit it immediately.** Every
   downstream step (Dockerfile, CI, Dependabot) depends on it being in the
   repo.

---

## 1. Dockerfile

**Before:**
```dockerfile
COPY requirements.txt ./
RUN pip install -r requirements.txt
```

**After:**
```dockerfile
COPY pyproject.toml uv.lock ./
RUN pip3 install uv \
    && uv sync --frozen --no-install-project --group <group>
```

Key flags:
- `--frozen` — fails the build if `uv.lock` is out of date; never silently
  re-resolves.
- `--no-install-project` — skips installing the project itself (only deps),
  which is correct when source is copied separately in a later `ADD`/`COPY`.

---

## 2. GitHub Actions CI

Replace `actions/setup-python` + `pip install` with `astral-sh/setup-uv`.

**Before:**
```yaml
- uses: actions/setup-python@v5
  with:
    python-version-file: ".python-version"
- run: pip install -r requirements.dev.txt
```

**After:**
```yaml
- uses: astral-sh/setup-uv@v4
  with:
    python-version-file: ".python-version"
- run: uv sync --frozen --group <group>
```

### Rules

**Always set `python-version-file`** on any job that runs `uv sync`.  
Without it, uv uses whatever Python the GitHub runner provides, which can be
older than `requires-python` in `pyproject.toml`. The build appears to succeed
but runs against the wrong interpreter.

**Always use `--frozen` in CI.**  
Plain `uv sync` will silently re-resolve and update deps if `uv.lock` drifts.
With `--frozen`, the job fails loudly instead — which is what you want in CI.

**Exception — tooling-only jobs (e.g. ruff via `uvx`):**  
Jobs that run `uvx ruff check` or similar one-off tools never call `uv sync`,
so they don't need `python-version-file`. Omitting it there is intentional.

### Avoid nested `uv run`

If a Makefile target already calls `uv run pytest`, call it as `make unittest`
from CI — not `uv run make unittest`. Nesting `uv run` invocations causes
confusing venv selection and wastes overhead.

```yaml
# Wrong
- run: uv run make unittest

# Correct
- run: make unittest
```

---

## 3. Makefile

Replace `pip`, `python -m venv`, and bare `python` calls:

| Before | After |
|--------|-------|
| `pip install -r requirements.txt` | `uv sync --group <group>` |
| `python -m pytest ...` | `uv run pytest ...` |
| `python -m mypy src/` | `uv run mypy src/` |

**Naming targets correctly:**  
`uv lock --upgrade` upgrades within the constraints in `pyproject.toml`,
which can include minor-version bumps (e.g. `sanic~=25.12.0` allows `25.13+`).
Do not name such a target `autopatch` — use `autoupgrade` or `upgrade-deps`
to accurately reflect scope.

---

## 4. Dependabot

Change the ecosystem from `pip` to `uv`. Dependabot's `uv` ecosystem reads
`uv.lock` directly — without a committed lockfile, updates will be ineffective.

```yaml
# Before
- package-ecosystem: "pip"

# After
- package-ecosystem: "uv"
```

This is a one-line change, but easy to forget. If `uv.lock` is not committed
when you make this change, Dependabot will silently do nothing.

---

## 5. Local venv

Delete the old venv (created by `python -m venv`) and let uv rebuild it:

```bash
rm -rf .venv
uv sync --frozen --group dev --group test
```

uv creates a uv-managed `.venv` in the same location. You can verify by
checking `.venv/pyvenv.cfg` — it will contain a `uv =` line after recreation.

---

## 6. Checklist

Before opening the PR, verify:

- [ ] `uv.lock` is committed
- [ ] Dockerfile: `COPY pyproject.toml uv.lock` + `--frozen` in `uv sync`
- [ ] CI: `python-version-file` set on every `astral-sh/setup-uv` step that calls `uv sync`
- [ ] CI: all `uv sync` calls use `--frozen`
- [ ] CI: no `uv run make <target>` wrapping a target that already calls `uv run`
- [ ] Makefile: no targets named `*patch` if they actually do minor-version upgrades
- [ ] `dependabot.yml`: ecosystem changed from `pip` to `uv`
- [ ] Old `.venv` recreated with uv locally

---

## Common mistakes (from real code review)

1. **`uv.lock` not committed** — breaks Dockerfile build, CI with `--frozen`,
   and Dependabot in one shot.
2. **`python-version-file` missing** — CI silently uses runner Python, which
   may be older than `requires-python`.
3. **Nested `uv run`** — `uv run make target` when the target already calls
   `uv run pytest`.
4. **`uv sync` without `--frozen` in CI** — allows silent dep drift; defeats
   the purpose of a lockfile.
5. **`package-ecosystem: "pip"` left in Dependabot** — the most-forgotten
   one-liner in the migration.
