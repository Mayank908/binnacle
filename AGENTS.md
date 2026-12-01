# Binnacle Agent Guidelines

Instructions for autonomous coding agents contributing to `TechTideOhio/binnacle`.

## Architectural Invariants
- **Pure Rust & Zero-FFI**: Compile under `#![forbid(unsafe_code)]` with Rust 2021 (MSRV `1.82`). Do not add C/C++ bindings or heavy external runtime dependencies.
- **Orchestrator Scope**: `binnacle` discovers, healthchecks (`doctor`), lists (`table`), and executes (`run`, `suite`) the 15 standalone TideOS evaluation CLI binaries, normalizing results into deterministic JSON envelopes. Domain-specific scoring belongs in each engine's repository.
- **Fail-Closed Execution**: Missing binaries, invalid pointers, and non-zero subprocess exit codes must never be reported as passing runs.
- **Verification Gate**: Before opening or merging any change, verify:
  - `cargo fmt --all -- --check`
  - `cargo clippy --all-targets -- -D warnings`
  - `cargo test --locked`
