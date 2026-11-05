# Changelog

All notable changes to `arc-forge-defi` are documented here.

This project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

---

## [0.2.0] - 2026-05-17

### Added

**Documentation & Meta**
- `rustfmt.toml` - code-style rules (100 cols, Rust 2024 edition, crate-level imports)
- `.clippy.toml` - Clippy config with MSRV 1.93.1 and complexity thresholds
- `LICENSE-PBS` - mAI (🧠) proprietary licence
- `CHANGELOG.md` - version history (this file)
- `CONTRIBUTING.md` - contribution guide with full workflow
- `FILE_STRUCTURE.md` - annotated repository map
- `BUG-FIXES.md` - root-cause analysis of all resolved issues (7 fixes)
- `docs/architecture.md` - system architecture deep-dive with ASCII diagram
- `docs/defi_math.md` - liquidity mathematics and sniper-bot prevention theory

**Examples**
- `examples/validator_demo.rs` - standalone token validation demo (mainnet USDC)
- `examples/raydium_demo.rs` - Raydium v3 pool query demo
- `examples/agent_demo.rs` - Rig AI agent demo (requires `ai-agent` feature)

**Tests**
- `tests/validator_tests.rs` - 13 deterministic validator tests
- `tests/liquidity_tests.rs` - 11 deterministic liquidity tests
- `tests/forge_tests.rs` - 13 deterministic PEV loop integration tests
- `tests/providers.rs` - live Anthropic tests (all `#[ignore]`)

**CI**
- `.github/workflows/ci.yml` - fmt → clippy → build → test → docs → MSRV pipeline

**IDE**
- `.zed/tasks.json` - Zed IDE cargo task configuration
- `.zed/debug.json` - Zed IDE CodeLLDB debug launch config

**Source structure**
- Submodule structure: `src/rpc/`, `src/validator/`, `src/defi/`, `src/forge/`, `src/agent/`
- Each submodule has a `mod.rs` re-exporting its public surface

### Changed

**`Cargo.toml`**
- Upgraded to **Rust 2024 edition**
- Added `rust-version = "1.93.1"` (MSRV)
- Added `[package.metadata.docs.rs]` for docs.rs all-features build
- Added `[lints]` table (workspace-wide lint config)
- Feature renamed `agent` → `ai-agent` (matches `polar-bear-hft-crypto` convention)
- All version pins made explicit with `^` prefix
- Bumped `thiserror` to `^2`
- Replaced unmaintained `dotenv` with `dotenvy ^0.15`
- Added `[profile.release]` with LTO + single-codegen-unit + `strip = "debuginfo"`
- Added `[[example]]` entry with `required-features = ["ai-agent"]` for `agent_demo`

**`src/agent/`** - fixed three critical compilation issues (see [[Bug-Fixes]])
- Fix 1: Removed `Arc<Client>` wrapper; store `anthropic::Client` directly
- Fix 2: Added `CompletionClient + ProviderClient` trait imports
- Fix 3: Corrected crate path from `rig::` to `rig_core::`

**`.gitignore`**
- Consolidated with focused Rust-only ignore rules

**`.env.example`**
- Simplified to project-relevant variables only

---

## [0.1.0] - 2026-05-16

Initial release.

### Added

- Solana JSON-RPC client (no `solana-sdk` dependency; manual 82-byte mint decoder)
- `TokenValidator` with 6 sniper-bot / rug-pull prevention checks
- `RaydiumClient` (Raydium v3 REST API)
- `DeepLiquidityProtocol` (constant-product AMM model, depth score, anti-rug ratings)
- `ArcForgeLauncher` (PEV loop orchestrator)
- `ArcForgeAgent` (rig-core integration, behind `agent` feature flag)
- `polar-bear-arc-forge` CLI: `validate`, `raydium`, `launch`, `agent`, `check`
- JSON-serialisable `LaunchSimulation` audit record
- GitHub Actions CI: fmt → clippy → build → test
