# Modern Rust Setup Baseline

## New Project Procedure

1. Create or enter the target directory.
2. Resolve the current latest stable Rust release as an exact `x.y.z` version:
   - Prefer the official stable channel manifest at
     `https://static.rust-lang.org/dist/channel-rust-stable.toml`; parse the
     Rust package version and keep only the leading semver value.
   - The official release list at `https://blog.rust-lang.org/releases/` is an
     acceptable cross-check.
   - If official pages are unavailable, run `mise ls-remote rust` or an
     equivalent remote version listing, keep only stable semver entries like
     `1.95.0`, and select the newest version.
   - If no current remote source is available, stop and report the blocker.
     Do not guess from memory.
3. Set `{{RUST_VERSION}}` to the resolved version.
4. Run `mise use --pin rust@{{RUST_VERSION}}`.
5. Run `cargo init --lib`, `cargo init --bin`, `cargo new --lib`, or
   `cargo new --bin` according to the requested project shape.
6. Render config templates from `assets/` into project files.
7. Replace `{{RUST_VERSION}}` everywhere with the resolved exact version.
8. For library crates, create `tests/smoke.rs` from
   `assets/test_smoke.rs.tmpl`, replacing `{{CRATE_IMPORT}}` with the crate
   import name.
9. Run `cargo generate-lockfile`.
10. Run `mise run install-tools`, then `mise lock`.
11. Run `mise run check`.

For an existing project, do not blindly overwrite config. Merge the baseline
into existing files, preserve package names, workspace structure, dependency
metadata, CI expectations, and unrelated project conventions.

## Version and Locking Rules

- Do not persist floating Rust versions in project config.
- Invalid persisted values include `rust@latest`, `latest`, `stable`, `beta`,
  `nightly`, `1`, and `1.95`.
- Commit `rust-toolchain.toml`, `mise.toml`, `mise.lock`, and `Cargo.toml`.
- Commit `Cargo.lock` for applications, services, CLIs, and workspaces.
- For a standalone library crate, preserve the existing project convention for
  `Cargo.lock`; new private library crates should commit it by default.
- `mise.toml` must pin the exact Rust version resolved at setup time.
- `rust-toolchain.toml` must use the same exact Rust version.
- `Cargo.toml` should set `rust-version` to the same exact version for new
  projects unless the user explicitly asks for a lower MSRV.

## mise Rules

All developer shortcut commands belong in `mise.toml` under `[tasks.*]`.
Do not create `.mise/tasks/`, `scripts/dev/`, or Make targets for the default
quality workflow unless the user asks for that structure.

Minimum tasks:

- `sync`: fetch locked dependencies.
- `install-tools`: install Cargo-based quality tools.
- `format`: run rustfmt.
- `format-check`: check rustfmt output.
- `cargo-check`: type-check all targets with locked dependencies.
- `lint`: run clippy with warnings denied.
- `test`: run nextest.
- `test-cargo`: run Cargo's built-in test runner as a fallback.
- `doc`: build rustdoc with warnings denied.
- `deny`: run cargo-deny.
- `audit`: run cargo-audit.
- `check`: depend on sync, format-check, cargo-check, lint, test, doc, deny,
  and audit.

Codex should use `mise run check` as the final local verification entrypoint.

## Cargo and Tooling Rules

- Use `edition = "2024"` for new projects unless the user asks otherwise.
- Prefer workspace-level quality tasks when a repo has multiple crates.
- Use `cargo add` for dependency changes when available.
- Keep runtime dependencies, dev-dependencies, and build-dependencies in their
  proper Cargo sections.
- Do not add custom shell wrappers for Cargo commands when a mise task is
  sufficient.
- Install `cargo-nextest`, `cargo-deny`, and `cargo-audit` with exact
  `--version` pins plus `--locked`.
- Run Cargo compilation and test gates with `--locked` so stale or missing
  `Cargo.lock` fails before dependency resolution can rewrite it.

## Format and Lint Rules

Use `cargo fmt --all`. Do not add a custom `rustfmt.toml` unless the project
already has one or the user asks for style changes.

New package templates should include Cargo lint tables. Use package-level
`[lints.rust]` and `[lints.clippy]` for a single crate. For workspaces, move the
same rules under `[workspace.lints.rust]` and `[workspace.lints.clippy]`, then
set `[lints] workspace = true` in member packages.

Default Rust lint posture:

- forbid `unsafe_code`.
- warn on missing public docs, missing debug impls, unreachable public items,
  future-incompatible lints, and Rust idioms.

Default Clippy posture:

- enable `all`, `pedantic`, `nursery`, and `cargo`.
- explicitly warn on `dbg_macro`, `todo`, `unimplemented`, `unwrap_used`,
  `expect_used`, and direct `panic`.
- allow `multiple_crate_versions` and `cargo_common_metadata`; dependency
  version policy is enforced by `cargo-deny`, and metadata requirements vary
  between private services, CLIs, and publishable crates.

Use clippy as the default lint gate:

```sh
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
```

For existing projects, use scoped allowances only when migration would
otherwise be noisy, and keep a short comment explaining why the allowance is
needed.

## Test Rules

Use `cargo nextest run --workspace --all-features --locked` for the default test
task. Keep `cargo test --workspace --all-features --locked` available as
`test-cargo` because some doctest or harness behavior is easier to compare with
Cargo's built-in runner.

New library crates should include a minimal integration smoke test before the
first `mise run check`.

Build docs in CI with warnings denied:

```sh
RUSTDOCFLAGS="-D warnings" cargo doc --workspace --all-features --no-deps --locked
```

## Dependency Policy Rules

Keep `cargo-deny` in the baseline for dependency policy:

- deny unknown registries and unknown git sources by default.
- deny wildcard dependencies.
- deny multiple versions by default; add explicit skips only with a reason.
- allow common permissive open-source licenses in the template.
- add license exceptions only when a specific dependency requires it.

Keep `cargo-audit` in the baseline for RustSec vulnerability checks.

## pre-commit and CI Rules

Keep `pre-commit` in the baseline. It complements `mise`; it does not replace
`mise run check`.

Use local hooks that call the same project tasks through `mise run`. Keep hooks
fast by default: format-check and lint are enabled; nextest, deny, and audit can
stay in CI or be enabled locally only when the project wants slower commit-time
checks.

For CI, install `mise` without auto-installing tools in unlocked mode, then run:

```sh
mise install --locked
mise run sync
mise run install-tools
mise run check
```

CI must fail if `mise.lock`, `Cargo.lock`, or dependency policy files are stale.
