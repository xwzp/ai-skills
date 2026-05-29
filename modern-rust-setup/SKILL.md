---
name: modern-rust-setup
description: Bootstrap or modernize Rust projects with the user's standard quality baseline. Use when Codex creates a new Rust crate, CLI, service, or workspace, or upgrades an existing Rust repo to use mise, an exact latest-stable Rust toolchain, rustfmt, cargo check, strict Cargo/Clippy lints, nextest, rustdoc warnings, cargo-deny, cargo-audit, pre-commit, Cargo.lock, and mise tasks instead of Makefile shortcuts.
---

# Modern Rust Setup

Use this skill to create or retrofit a reproducible Rust project quality
baseline. Prefer it whenever the user asks for a new Rust project, Rust CLI,
Rust service, Cargo workspace, or "modern Rust code quality" configuration.

## Workflow

1. Inspect first.
   - For a new project, confirm whether the target directory is empty.
   - For an existing project, read current `Cargo.toml`, `Cargo.lock`,
     `rust-toolchain.toml`, `mise.toml`, `.pre-commit-config.yaml`,
     `deny.toml`, test layout, and CI before changing anything.

2. Resolve Rust stable at use time.
   - Before writing project config, determine the current latest stable Rust
     release as an exact `x.y.z` version.
   - Prefer the official Rust stable channel manifest or official Rust release
     page. If they are unavailable, use `mise ls-remote rust` or an equivalent
     remote version listing and select the newest stable semver release.
   - Never persist `latest`, `stable`, `beta`, `nightly`, or a broad series in
     project files. Write only the exact resolved version.

3. Use the baseline unless the user explicitly overrides it.
   - `mise` for Rust tool version and developer commands.
   - `rust-toolchain.toml` for the exact Rust toolchain and required
     components.
   - `cargo fmt` for formatting.
   - `cargo check --locked` for all-target type checking.
   - `cargo clippy --locked` with warnings denied for linting.
   - `cargo nextest` for the default test task.
   - `cargo doc --locked` with rustdoc warnings denied.
   - `cargo deny` for dependency policy checks.
   - `cargo audit` for RustSec vulnerability checks.
   - `pre-commit` for fast commit-time checks.
   - No Makefile for the default workflow.

4. Load detailed rules only when needed.
   - Read `references/baseline.md` before bootstrapping or migrating a
     project.
   - Use `assets/*.tmpl` as copy/adapt templates for generated config and
     test files.

5. Validate with one entrypoint.
   - After substantive Rust setup changes, run `mise run check`.
   - If it cannot run, explain the blocker and give the exact next command.

## Required Outputs

For new projects, produce these files unless the project type clearly makes one
irrelevant:

- `Cargo.toml`
- `Cargo.lock`
- `rust-toolchain.toml`
- `mise.toml`
- `mise.lock`
- `.pre-commit-config.yaml`
- `deny.toml`
- `tests/smoke.rs` for library crates

Use `cargo new` or `cargo init` with the correct `--lib` or `--bin` shape for
the requested project type.

## Template Assets

- `assets/mise.toml.tmpl`: mise tool and task layout.
- `assets/rust-toolchain.toml.tmpl`: exact Rust channel plus rustfmt and
  clippy components.
- `assets/Cargo.toml.tmpl`: package metadata, edition, and MSRV defaults.
- `assets/deny.toml.tmpl`: cargo-deny dependency policy baseline.
- `assets/pre-commit-config.yaml.tmpl`: local hooks calling mise tasks.
- `assets/github-check.yml.tmpl`: optional GitHub Actions quality gate.
- `assets/test_smoke.rs.tmpl`: minimal integration smoke test for new library
  crates.

Treat templates as starting points. Replace placeholders, preserve existing
project metadata, and avoid overwriting user changes.
