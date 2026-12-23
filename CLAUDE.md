# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Use rake targets, not bare cargo

Build, lint, test, document and measure coverage through `cargo rake <target>` (targets are in `Rakefile.toml`; `cargo rake list` shows them), not bare `cargo` commands:

| Instead of | Run |
|---|---|
| `cargo build` | `cargo rake build` |
| `cargo clippy` | `cargo rake clippy` |
| `cargo test` / `cargo nextest run` | `cargo rake test` |
| `cargo doc` | `cargo rake docs` |
| `cargo llvm-cov` | `cargo rake coverage` |
| all of the above | `cargo rake` (the `most` target) |

Rake runs each step over the project's cargo-matrix feature combinations, installs the tools it needs, and reports every run's timing to rakemond. A bare `cargo` command does none of that, so the build time is lost. Use bare `cargo` only for what no target covers, such as running one test by name, `cargo run`, `cargo add` or `cargo update`, and still finish with `cargo rake` before calling a change done.

## House rules: Rust

These rules are the same in every rust-lang project; change them everywhere or not at all. They apply to all new and changed code, even where this project's lints don't enforce them yet. Older code may still break them: fix what you touch, but don't start a wider cleanup unless asked.

- **No panics; handle every error, in tests too.** No `unwrap`, `expect`, `panic!`, `unreachable!`, `todo!`, `unimplemented!`, panicking indexing (`x[i]`) or overflow-prone arithmetic. Return `Result` and use `?`, `ok_or_else`, `.get()` and `checked_*`/`saturating_*`. Fuzz targets are exempt, since a panic is their bug signal.
- **Tests return `Result`** and use `?`, with `anyhow::bail!` or `Err(...)` for a wrong variant. `assert!` and `assert_eq!` are fine.
- **Errors:** `thiserror` for typed error enums, `anyhow` with `Context` at application boundaries.
- **Keep every `#[allow]` narrow:** on the smallest item that needs it, with a `reason = "..."`.
- **No glob imports**, including in tests and `pub use`. Name each import.
- **Imports use absolute paths:** `crate::...`, `std::...` or an external crate, never `super::`, `self::` or a bare local module. This includes test modules and re-exports.
- **Prefer leaf names:** import an item and use its short name. Write a fully qualified path only when names collide.
- **Gate imports with their code:** an import used only by `cfg`-gated code gets the same `cfg`.
- **Pin dependencies to an exact `major.minor.patch`**, with no `^`, `~`, `*` or ranges. Add new ones at their latest published version. In a workspace, declare shared dependencies in the root `[workspace.dependencies]` and use `{ workspace = true }` in members.
- **License header:** every source file starts with the MIT/Apache-2.0 dual-license comment (`// Copyright (c) <year> <project> developers`, then the license text).
- **Doc comments on every public item**, explaining why and not just what, with an `# Errors` section on functions that return `Result`.
- **Accessors use `getset`; new builders use `bon`.**
- **Lint headers:** the nightly-gated `#![cfg_attr(nightly, deny(...))]` block goes in every crate root and stays in sync across crates. It does nothing on stable, so check with nightly clippy.
- **Custom cfgs** (such as `nightly` and `coverage_nightly`) are registered with `cargo:rustc-check-cfg` in `build.rs`.
- **Every crate has an `unstable` feature**, even if nothing uses it yet; binaries forward it to their libraries. Don't remove it as unused.

**`unsafe` in this project (as of 2026-12-22):** none.

## House rules: git (GitHub-hosted)

This project is still hosted on GitHub (the `gh` remote), so it doesn't follow the other projects' rule of pushing `master` straight to every remote.

- **`gh/master` is the source of truth.** It is protected and only takes squash-merged PRs, so never push to it directly. Work on a branch pushed to `gh` and open a PR.
- **After a PR merges,** fast-forward local `master` to `gh/master` and push it to `origin`, `gh2` and `gh3`. Delete the merged branch rather than rebasing it: a squash merge makes it look diverged.
- **Verify first:** run `cargo rake` before opening or updating a PR.
- **Sign commits:** never turn off `commit.gpgsign`.

## Overview

This is a Cargo workspace containing three demo binaries that each showcase a different git backend for the [`vergen`](https://github.com/rustyhorde/vergen) build-info injection library:

- `vergen-git2-demo` — uses `vergen-git2` (libgit2 bindings)
- `vergen-gitcl-demo` — uses `vergen-gitcl` (shell `git` CLI)
- `vergen-gix-demo` — uses `vergen-gix` (pure-Rust `gix`)

All three demos do the same thing at runtime: print build metadata (build timestamp, cargo info, git info, rustc version, sysinfo) via `vergen-pretty`.

## Commands

```sh
# Build all workspace members
cargo rake build

# Build a single demo
cargo build -p vergen-gix-demo

# Run a demo (triggers build.rs, which fetches git metadata)
cargo run -p vergen-gix-demo
cargo run -p vergen-gitcl-demo
cargo run -p vergen-git2-demo

# Check without building binaries
cargo check

# Clippy (full lint set only fires on a nightly toolchain)
cargo rake clippy

# Run the on-demand macOS CI pipeline against a branch
gh workflow run macos.yml --ref <branch>
```

Each demo's `main.rs` carries a small `#[cfg(test)]` module that exercises `render()` and `main()`, so `cargo rake coverage` clears its 80% region-coverage gate (`cargo covsum --fail-under-regions 80`). Keep the three `main.rs` files identical.

## Architecture

### Build pipeline

Each crate's `build.rs` uses the respective vergen library to emit Cargo build instructions at compile time. The emitter chain is identical across all three:

```
Build::all_build() + Cargo (normal deps only) + Git backend + Rustc::all_rustc() + Sysinfo::all_sysinfo() + Custom entry
```

The custom entry (`AddCustomEntries` impl) inserts a `vergen-cl = "custom_instruction"` env var as an example of the extension point.

All build scripts fetch from the remote `https://github.com/rustyhorde/vergen-cl.git` at tag `0.3.9` to demonstrate remote git operations. `git2` and `gitcl` variants pass a `fetch_depth` (200 and 300 respectively); `gix` omits it.

### Runtime

`main.rs` is identical across all three crates: it calls `vergen_pretty_env!("vergen-cl")` to collect all env vars emitted by the build script, then renders them with color via `vergen-pretty`.

### Lint configuration

All `main.rs` files carry a large `#![cfg_attr(nightly, deny(...))]` block. Lints are gated behind the `nightly` cfg flag (set by `rustversion` in `build.rs`). The `unstable` feature flag enables additional experimental nightly lints. A second nightly-gated block denies the clippy restriction lints behind the no-panic rule (`unwrap_used`, `expect_used`, `panic`, `indexing_slicing`, `arithmetic_side_effects` and so on) and `allow_attributes_without_reason`.

### CI

`.github/workflows/` mirrors audit-check's setup and calls the shared `rustyhorde/workflows` reusable workflows, pinned by SHA:

- `vergen-cl.yml` runs rustfmt, then nightly clippy on Linux and Windows.
- It then runs `cargo matrix test` on 1.96.0 (the vergen 10 MSRV), stable, beta and nightly, on Linux and Windows (gnu + msvc).
- `macos.yml` runs the same clippy + test + coverage chain on `macos-latest`, but only on demand (`workflow_dispatch`, e.g. `gh workflow run macos.yml --ref <branch>`). GitHub-hosted macOS runners are capacity constrained, so macOS is not part of PR CI or the required checks; macOS builds are verified locally.
- Coverage jobs (nightly, Linux gnu and Windows gnu + msvc, after the test jobs) call the shared `coverage.yml` with `run_cmd: cargo llvm-cov nextest -F unstable --fail-under-regions 80`, the CI twin of the `cargo rake coverage` gate. `lcov` is off, so nothing is uploaded to Codecov (the repo isn't set up there yet). `macos.yml` carries the same job.
- `audit.yml` runs `rustyhorde/audit-check` daily, on pushes to master and on PRs. Scheduled and push runs open an issue on findings.
- The GitHub `master` ruleset requires squash-merged PRs into master. Dependency updates go on the `feature/depsup` branch.

### Local development against vergen source

`Cargo.toml` contains a commented-out `[patch.crates-io]` section for pointing at local checkouts of `vergen-gix`, `vergen-gitcl`, and `vergen-git2`. Uncomment and adjust paths when testing against unreleased vergen changes.
