---
name: modern-python-setup
description: Bootstrap or modernize Python projects with the user's standard quality baseline. Use when Codex creates a new Python project, Python web/API service, CLI package, or upgrades an existing Python repo to use mise, uv, Ruff, mypy, pytest, pre-commit, src layout, locked tool versions, and mise tasks instead of Makefile shortcuts.
---

# Modern Python Setup

Use this skill to create or retrofit a reproducible Python project quality
baseline. Prefer it whenever the user asks for a new Python project, Python web
coding setup, or "modern Python code quality" configuration.

## Workflow

1. Inspect first.
   - For a new project, confirm whether the target directory is empty.
   - For an existing project, read current `pyproject.toml`, `mise.toml`,
     `.python-version`, lockfiles, test layout, and CI before changing anything.

2. Use the baseline unless the user explicitly overrides it.
   - Python 3.13.
   - `mise` for Python and `uv` tool versions plus developer commands.
   - `uv` for dependencies, virtual environment, and `uv.lock`.
   - `ruff` for format and lint.
   - `mypy` for type checks.
   - `pytest` for tests.
   - `pre-commit` for commit-time checks.
   - No Makefile for the default workflow.

3. Load detailed rules only when needed.
   - Read `references/baseline.md` before bootstrapping or migrating a project.
   - Use `assets/*.tmpl` as copy/adapt templates for generated config and test
     files.

4. Validate with one entrypoint.
   - After substantive Python changes, run `mise run check`.
   - If it cannot run, explain the blocker and give the exact next command.

## Required Outputs

For new projects, produce these files unless the project type clearly makes one
irrelevant:

- `.python-version`
- `pyproject.toml`
- `uv.lock`
- `mise.toml`
- `mise.lock`
- `.pre-commit-config.yaml`
- `tests/test_smoke.py`

Use `uv init --package` for a `src/` layout.

## Template Assets

- `assets/mise.toml.tmpl`: mise tools and task layout.
- `assets/pyproject.toml.tmpl`: project metadata, dev dependency group, Ruff,
  mypy, pytest, and coverage defaults.
- `assets/pre-commit-config.yaml.tmpl`: local hooks calling the project tools
  through `uv run`.
- `assets/github-check.yml.tmpl`: optional GitHub Actions quality gate.
- `assets/test_smoke.py.tmpl`: minimal pytest smoke test for new projects.

Treat templates as starting points. Replace placeholders, preserve existing
project metadata, and avoid overwriting user changes.
