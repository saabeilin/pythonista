# pythonista

Agent skills and rules for production-quality Python: hexagonal architecture, Pydantic-first modelling, full type hints, ruff + ty, and framework-specific patterns.

## Contents

**Rule**

- `detect-python-framework`: always on. Tells the agent to detect the project's framework and load the matching skill.

**Skills**

| Skill | Use for |
|---|---|
| `senior-pythonista` | Base skill for any Python task. All other skills extend it. |
| `python-hexagonal` | Ports, adapters, composition root |
| `python-testing` | pytest, fixtures, test architecture |
| `python-django` | Django views, ORM, settings, pytest-django |
| `python-fastapi` | Contract-first FastAPI, `Depends`, lifespan |
| `python-sanic` | Contract-first Sanic, blueprints, middleware |
| `python-cli` | Typer CLIs and management commands |
| `pip-to-uv` | Migrating a project from pip to uv |

`evals/` contains evaluation tasks and criteria for the skills.

## Installation

### With Tessl

```bash
tessl install saabeilin/pythonista
```

The tile is defined in `tile.json`.

### With ACR

Install [ACR (Agentic Context Registry)](https://github.com/jbaruch/agentic-context-registry):

```bash
brew install jbaruch/agentic-context-registry/acr
```

Then install this package and write the agent files:

```bash
acr install github:saabeilin/pythonista-agent-plugin
acr realize
```

The first `acr install` asks which agents you use (Claude Code, Codex, Cursor). Pin a version with `github:saabeilin/pythonista-agent-plugin@v0.9.0`. Remove the package with `acr uninstall github:saabeilin/pythonista-agent-plugin`.

The package is defined in `agent-plugin.yaml`.
