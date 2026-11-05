# Contributing

> This repository is published under a restricted proprietary licence for portfolio and reference purposes. See [LICENSE-PBS](./LICENSE-PBS) for permitted use.
>
> **Technology Lead**: Murtaza Ali Imtiaz · mAI (🧠)

---

## Development Environment

### Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Rust stable toolchain | **≥ 1.93.1** (MSRV) | `rustup update stable` |
| `rustfmt` | bundled | `rustup component add rustfmt` |
| `clippy` | bundled | `rustup component add clippy` |

### Setup

```bash
git clone https://github.com/murtazaneuron/arc-forge-defi
cd arc-forge-defi
cp .env.example .env
# Edit .env:
#   ANTHROPIC_API_KEY=sk-ant-...  (only needed for --features ai-agent)
#   SOLANA_RPC_URL=...            (optional; defaults to devnet)
```

---

## Workflow

### Build

```bash
cargo build                          # debug
cargo build --release                # optimised (use for benchmarks)
cargo build --features ai-agent      # include Rig AI agent module
cargo build --all-features           # all features
```

### Run

```bash
# Connectivity check
cargo run -- check

# Validate USDC on mainnet
cargo run -- --rpc-url https://api.mainnet-beta.solana.com \
    validate --mint EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v

# Full launch simulation (dry-run, devnet)
cargo run -- launch --symbol PBT --supply 1000000000000000 --sol 20 --burn-lp

# Help
cargo run -- --help
```

### Examples

```bash
cargo run --example validator_demo
cargo run --example raydium_demo
cargo run --example agent_demo --features ai-agent
```

### Tests

```bash
cargo test                            # all 46 deterministic tests (no API key)
cargo test --test validator_tests     # 11 sniper-bot prevention tests
cargo test --test liquidity_tests     # 13 AMM + anti-rug rating tests
cargo test --test forge_tests         # 13 PEV loop integration tests
cargo test --test integration         # 9 end-to-end simulation tests

# Live provider tests (requires ANTHROPIC_API_KEY)
ANTHROPIC_API_KEY=sk-ant-... \
    cargo test --test providers --features ai-agent -- --ignored --test-threads=1
```

### Format, Lint, Docs

```bash
cargo fmt --all                                         # format (apply)
cargo fmt --all -- --check                              # format check (CI)
cargo clippy --all-targets -- -D warnings               # lint (default features)
cargo clippy --all-targets --all-features -- -D warnings  # lint (all features)
cargo doc --no-deps --open                              # browse API docs locally
RUSTDOCFLAGS="--cfg docsrs" cargo doc --all-features    # docs.rs simulation
```

---

## Code Style

All rules are enforced by `rustfmt.toml` and `.clippy.toml`.

| Rule | Setting |
|------|---------|
| Edition | Rust 2024 |
| Max line width | 100 characters |
| Import grouping | Crate-level; stdlib → external → crate |
| Doc comments | `//!` for module-level; `///` for public items |
| Error handling | Always `anyhow::Result`; propagate with `?`; no `unwrap` in library code |
| Version pins | `^` (semver-compatible) for all dependencies; never bare `=` pins |
| Agent storage | Store `anthropic::Client` directly - never wrap in `Arc` |
| Trait imports | Always `use rig_core::client::{CompletionClient, ProviderClient}` when calling `.agent()` |

---

## Adding a New Validation Check

Validation checks live in `src/validator/token_validator.rs`. Each check is a standalone function that takes `&MintInfo` and returns a `ValidationCheck`.

### Step 1 - Implement the check function

```rust
/// Check N - My New Check
///
/// **Attack vector**: Description of the attack this check prevents.
/// **Policy**: What ARC Forge requires for the token to pass.
fn check_my_new_check(mint: &MintInfo) -> ValidationCheck {
    if /* dangerous condition */ {
        ValidationCheck {
            name: "My New Check".to_string(),
            passed: false,
            status: ValidationStatus::Dangerous,
            message: "Explanation of the risk and why it matters.".to_string(),
        }
    } else {
        ValidationCheck {
            name: "My New Check".to_string(),
            passed: true,
            status: ValidationStatus::Safe,
            message: "Check passed - no risk detected.".to_string(),
        }
    }
}
```

### Step 2 - Add to `run_all_checks()`

The private `run_all_checks` function in `token_validator.rs` builds the `Vec<ValidationCheck>` passed to `validate_mint_info`:

```rust
fn run_all_checks(mint: &MintInfo) -> Vec<ValidationCheck> {
    vec![
        check_freeze_authority(mint),
        check_mint_authority(mint),
        check_is_initialized(mint),
        check_decimals(mint),
        check_zero_supply(mint),
        check_supply_upper_bound(mint),
        check_my_new_check(mint),  // ← add here
    ]
}
```

### Step 3 - Add tests in `tests/validator_tests.rs`

Write at least two tests: one where the check passes and one where it fails. Use `TokenValidator::validate_mint_info` for network-free testing:

```rust
#[test]
fn my_new_check_passes_on_safe_mint() {
    let mint = MintInfo { /* safe values */ };
    let report = TokenValidator::new("https://api.devnet.solana.com")
        .validate_mint_info(&mint);
    let check = report.checks.iter().find(|c| c.name == "My New Check").unwrap();
    assert!(check.passed);
    assert_eq!(check.status, ValidationStatus::Safe);
}

#[test]
fn my_new_check_fails_on_dangerous_mint() {
    let mint = MintInfo { /* dangerous values */ };
    let report = TokenValidator::new("https://api.devnet.solana.com")
        .validate_mint_info(&mint);
    let check = report.checks.iter().find(|c| c.name == "My New Check").unwrap();
    assert!(!check.passed);
    assert_eq!(check.status, ValidationStatus::Dangerous);
}
```

### Step 4 - Update documentation

- Add the new check to the `run_all_checks` summary table in `src/validator/mod.rs` (if present)
- Add the new check to `docs/architecture.md`
- Add the new check to [[Validation-Checks]] in the wiki
- Update the test count in [[Testing]]

---

## CI Pipeline

GitHub Actions (`.github/workflows/ci.yml`) runs on every push and pull request:

| Step | Command | Purpose |
|------|---------|---------|
| 1 | `cargo fmt --check` | Enforce code style |
| 2 | `cargo clippy --all-targets -- -D warnings` | Lint (default features) |
| 3 | `cargo clippy --all-targets --features ai-agent -- -D warnings` | Lint (ai-agent feature) |
| 4 | `cargo build --release` | Ensure release binary compiles |
| 5 | `cargo test --workspace` | All 46 deterministic tests |
| 6 | `cargo doc` | Documentation compiles without warnings |
| 7 | MSRV check | Rust 1.93.1 compatibility |

All 7 steps must pass. The live provider tests in `tests/providers.rs` are excluded via `#[ignore]`.

---

## Dependency Policy

- Use `^` semver prefix for all dependencies (e.g. `"^0.37"`, not `"0.37"`)
- Prefer `rustls-tls` over `native-tls` for cross-platform compatibility (reqwest)
- Keep `rig-core` optional behind the `ai-agent` feature flag
- Use `dotenvy` (not the unmaintained `dotenv`) for `.env` loading
- `thiserror ^2` is required for compatibility with rig upstream

---

## Commit Style

Commits follow a simple imperative style:

```
Add check_my_new_check to TokenValidator
Fix Arc<Client> compilation error in ArcForgeAgent
Bump thiserror to ^2
```

Reference the relevant `BUG-FIXES.md` entry number when fixing a documented bug (e.g. `Fix 1 - Arc<Client> wrapper`).
