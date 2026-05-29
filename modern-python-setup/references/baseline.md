# Modern Python Setup Baseline

## New Project Procedure

1. Create or enter the target directory.
2. Run `mise use --pin python@3.13 uv@latest`.
3. Run `uv init --package` for a `src/` layout.
4. Add dev tooling with `uv add --dev ruff mypy pytest pytest-cov pre-commit`.
5. Add project-specific runtime dependencies with `uv add`.
6. Add async/web test helpers only when needed, for example
   `uv add --dev pytest-asyncio`.
7. Render the config templates from `assets/` into project files.
8. Create `tests/test_smoke.py` from `assets/test_smoke.py.tmpl`, replacing
   `{{IMPORT_PACKAGE}}` with the package import name.
9. Run `uv sync`, then `mise lock`.
10. Run `mise run check`.

For an existing project, do not blindly overwrite config. Merge the baseline
into existing files, preserve package names and dependency metadata, and keep
unrelated project conventions intact.

## Version and Locking Rules

- Commit `.python-version`, `mise.toml`, `mise.lock`, `pyproject.toml`, and
  `uv.lock`.
- `mise.toml` must pin exact tool versions, not floating values such as
  `python = "3.13"` or `uv = "latest"`.
- Use the versions resolved by `mise use --pin`.
- Use `uv sync --locked` in repeatable installs and CI after the lock exists.

## mise Rules

All developer shortcut commands belong in `mise.toml` under `[tasks.*]`.
Do not create `.mise/tasks/`, `scripts/dev/`, or Make targets for the default
quality workflow unless the user asks for that structure.

Minimum tasks:

- `sync`: install locked dependencies.
- `format`: run Ruff formatter.
- `format-check`: check formatting.
- `lint`: run Ruff lint.
- `lint-fix`: run Ruff lint with safe fixes.
- `typecheck`: run mypy.
- `test`: run pytest.
- `check`: depend on format-check, lint, typecheck, and test.

New projects must include at least the smoke test before the first
`mise run check`, because pytest exits with a failure code when no tests are
collected.

Codex should use `mise run check` as the final local verification entrypoint.

## uv Rules

- Use `uv add` for runtime dependencies.
- Use `uv add --dev` for development dependencies.
- Use modern `[dependency-groups]`; do not use legacy
  `tool.uv.dev-dependencies`.
- Keep runtime and development dependencies separate.

Default dev dependency group:

```toml
[dependency-groups]
dev = [
    "mypy",
    "pre-commit",
    "pytest",
    "pytest-cov",
    "ruff",
]
```

## Ruff Rules

Use `ruff format`. Do not add Black, isort, or Flake8 unless compatibility with
an existing project requires it.

Default rule families:

- `E`, `W`, `F`: pycodestyle and Pyflakes basics.
- `I`: import sorting.
- `UP`: pyupgrade.
- `B`: bugbear.
- `C4`: comprehensions.
- `SIM`: simplification.
- `TCH`: type-checking import hygiene.
- `PT`: pytest style when tests are present.
- `RUF`: Ruff-specific rules.

For web/API projects, consider:

- `ASYNC` for async code.
- `FAST` for FastAPI projects.
- `S` for security-sensitive projects, with narrow test ignores such as `S101`
  in tests when appropriate.

## mypy Rules

For new projects:

```toml
[tool.mypy]
python_version = "3.13"
strict = true
```

Prefer typed libraries. If a dependency lacks type information, first look for
a matching `types-*` package. Do not add global `ignore_missing_imports = true`;
use narrow per-module overrides only when necessary.

For existing projects, use scoped overrides if strictness blocks migration and
document why.

## pre-commit and CI Rules

Keep `pre-commit` in the baseline. It complements `mise`; it does not replace
`mise run check`.

Use local hooks that call the same project tools through `uv run`. Add pytest to
pre-commit only when the test suite is fast enough for commit-time execution.

For CI, install `mise` without auto-installing tools in unlocked mode, then run:

```sh
mise install --locked
mise run sync
mise run check
```

CI must fail if `uv.lock` or `mise.lock` is stale.
