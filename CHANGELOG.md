# Changelog

All notable changes to `binnacle` (`binnacle-eval`) are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-01

### Added
- **RFC 6901 Envelope Field Extraction (`--pointer`)**: Extract individual fields from execution envelopes (`binnacle run --pointer /passed <tool> ...`) without external `jq` pipelines while preserving exit-code semantics ([#7](https://github.com/TechTideOhio/binnacle/pull/7) by [@Yasas-Sri](https://github.com/Yasas-Sri)).
- **Human & CI Output Formats (`--format`)**: Added `--format json|table|markdown` to `binnacle table` and `binnacle doctor` for terminal scorecards and `$GITHUB_STEP_SUMMARY` reports while preserving `json` as the default ([#14](https://github.com/TechTideOhio/binnacle/pull/14)).
- **Automatic Sibling Compilation (`binnacle doctor --build`)**: Fail-closed helper that compiles missing local sibling evaluation crates in `--release` mode prior to healthchecking ([#14](https://github.com/TechTideOhio/binnacle/pull/14)).
- **Multi-Architecture Releases & Checksum Verification**: Added `aarch64` Linux and macOS release builds (`5` target archives), `.sha256` digests, `cargo-binstall` metadata, and fail-closed SHA-256 verification in `install.sh` and `install.ps1` ([#8](https://github.com/TechTideOhio/binnacle/pull/8)).
- **Expanded Integration Test Suite**: Fake-binary discovery layout tests, envelope exit-code propagation checks, `doctor` healthcheck tests, and precedence verification ([#12](https://github.com/TechTideOhio/binnacle/pull/12) by [@Mayank908](https://github.com/Mayank908), [#14](https://github.com/TechTideOhio/binnacle/pull/14)).
- **Documentation & Governance**: Added [GitHub Actions Pull Request Gate Guide](docs/GITHUB_ACTIONS_GUIDE.md), `SECURITY.md`, `AGENTS.md`, `artifacts/README.md`, `--version` CLI flag, and a dedicated Rust `1.82` MSRV CI job ([#13](https://github.com/TechTideOhio/binnacle/pull/13), [#14](https://github.com/TechTideOhio/binnacle/pull/14)).

### Changed
- Deduplicated binary and directory discovery across workspace prefixes and build profiles while preserving exact search precedence ([#14](https://github.com/TechTideOhio/binnacle/pull/14)).
- Sanitized committed reference envelopes under `artifacts/` to portable workspace-relative paths ([#13](https://github.com/TechTideOhio/binnacle/pull/13)).

### Fixed
- Propagated JSON serialization errors from `emit` instead of discarding `ExitCode` ([#8](https://github.com/TechTideOhio/binnacle/pull/8)).

## [0.0.1] - 2026-11-05

### Added
- Initial public release of `binnacle` orchestrating the 15-tool TideOS evaluation stack (`table`, `doctor`, and `run`) with pure-Rust zero-FFI execution envelopes ([#1](https://github.com/TechTideOhio/binnacle/pull/1)).
