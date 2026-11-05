# Testing

ARC Forge has **46 deterministic tests** across four test files, plus **2 live provider tests** gated behind `#[ignore]`. No API key is required for the deterministic suite.

---

## Test Inventory

| Test file | Tests | Network | Focus |
|-----------|-------|---------|-------|
| `tests/validator_tests.rs` | 11 | None | Sniper-bot prevention checks |
| `tests/liquidity_tests.rs` | 13 | None | AMM model + anti-rug ratings |
| `tests/forge_tests.rs` | 13 | None | PEV loop integration |
| `tests/integration.rs` | 9 | None | End-to-end simulation + JSON round-trip |
| `tests/providers.rs` | 2 (`#[ignore]`) | Anthropic API | Live agent calls |
| **Total deterministic** | **46** | - | - |
| **Total including live** | **48** | - | - |

---

## Running Tests

### All deterministic tests (recommended - no API key needed)

```bash
cargo test
```

### Individual test suites

```bash
cargo test --test validator_tests    # 11 sniper-bot prevention tests
cargo test --test liquidity_tests    # 13 AMM + anti-rug rating tests
cargo test --test forge_tests        # 13 PEV loop integration tests
cargo test --test integration        # 9 end-to-end simulation tests
```

### With log output (tracing visible)

```bash
cargo test --workspace -- --nocapture
RUST_LOG=debug cargo test --workspace -- --nocapture
```

### Live provider tests (requires `ANTHROPIC_API_KEY`)

```bash
ANTHROPIC_API_KEY=sk-ant-... \
    cargo test --test providers --features ai-agent -- --ignored --test-threads=1
```

Use `--test-threads=1` to avoid concurrent API calls hitting rate limits.

---

## Test Suite Details

### `tests/validator_tests.rs` - 11 tests

Tests for `TokenValidator` and the 6 sniper-bot prevention checks. Uses `TokenValidator::validate_mint_info(&MintInfo)` for deterministic, network-free testing.

**Coverage:**
- Freeze authority `None` → `Safe` status; `risk_score = 0`
- Freeze authority set → `Dangerous` status; contributes +30 to `risk_score`
- Mint authority `None` → `Safe`
- Mint authority set → `Warning`; contributes +10
- Uninitialized mint → `Dangerous`
- Decimals 6–9 → `Safe`
- Decimals 0 → `Dangerous`
- Decimals in 10–18 range → `Warning`
- Zero supply + active mint authority → `Dangerous` (stealth-mint honey-pot)
- Zero supply + no mint authority → `Warning`
- Supply above 1 quadrillion → `Warning`
- `risk_score` caps at 100 even when theoretical total exceeds it

---

### `tests/liquidity_tests.rs` - 13 tests

Tests for `DeepLiquidityProtocol::compute` and the constant-product AMM model. All inputs are `LaunchConfig` values; no network access.

**Coverage:**
- `estimated_initial_price_usd > 0` and `estimated_market_cap_usd > 0`
- Deeper pool produces lower price impact than shallower pool
- `price_impact_10k_usd_buy_pct > price_impact_1k_usd_buy_pct`
- Anti-rug rating DIAMOND: `burn_lp = true` + depth score ≥ 60 (≥ 5 SOL)
- Anti-rug rating GOLD: `burn_lp = true` + depth score < 60 (< 5 SOL)
- Anti-rug rating RISKY: no burn, no lock
- Depth score step function - all five SOL bands verified
- Price impact approaches 100% with near-zero pool
- Price impact = 100% when `pool_value_usd = 0`
- `tokens_in_pool` equals `total_supply × allocation_pct / 100`
- JSON round-trip serialisation of `LiquidityMetrics`

---

### `tests/forge_tests.rs` - 13 tests

Integration tests for the full PEV loop in `ArcForgeLauncher::simulate_planned_launch`. No network access - mint is synthesised from `LaunchConfig`.

**Coverage:**
- `dry_run = true` is always enforced
- Safe config (burn LP, 20 SOL, all authorities renounced) → readiness ≥ 80 (`VALIDATED`)
- Dangerous config (freeze/mint authority retained) → `sniper_bot_prevention_active = false`
- Dangerous config → readiness < 80 (`BLOCKED`)
- `sniper_bot_prevention_active = true` when all checks pass
- All three `pev_loop_summary` fields are non-empty
- `agent_analysis` is `None` before agent invocation
- JSON round-trip serialisation of `LaunchSimulation`
- `timestamp` is recent UTC
- Token name and symbol propagated correctly from config
- Liquidity metrics reflect config inputs
- Low-SOL config (no burn, no lock) produces `RISKY` rating
- Multiple launches with different configs produce independent results

---

### `tests/integration.rs` - 9 tests

End-to-end integration tests that exercise the complete pipeline from `LaunchConfig` through `LaunchSimulation`. No network access.

**Coverage:**
- Full launch simulation with safe config - all PEV phases complete
- Full launch simulation with dangerous config - block path exercised
- `TokenValidator::validate_mint_info` directly on a safe `MintInfo`
- `TokenValidator::validate_mint_info` on a mint with freeze authority
- Liquidity price consistency: `price × total_supply_adjusted ≈ market_cap`
- Tokens in pool match `total_supply × allocation_pct`
- Price impact ordering: `$10K > $1K` impact
- JSON round-trip serialisation of the full `LaunchSimulation`
- JSON round-trip serialisation of `ValidationReport`

---

### `tests/providers.rs` - 2 tests (`#[ignore]`)

Live integration tests against the real Anthropic API. Compiled only when `--features ai-agent` is specified.

**Coverage:**
- `ArcForgeAgent::new()` constructs successfully with a valid API key
- `ArcForgeAgent::analyse_simulation()` returns a non-empty string
- Response contains `"LAUNCH"`, `"REVIEW"`, or `"BLOCK"` (the three valid recommendations)

These tests are excluded from CI (gated behind `#[ignore]`) to prevent failures when `ANTHROPIC_API_KEY` is not set.

---

## CI Test Pipeline

The GitHub Actions workflow runs the following steps on every push and pull request:

```
1. cargo fmt --check                                    format check
2. cargo clippy --all-targets -- -D warnings            lint (default features)
3. cargo clippy --all-targets --features ai-agent -- -D warnings
4. cargo build --release                                release binary compilation
5. cargo test --workspace                               all 46 deterministic tests
6. cargo doc                                            documentation build check
7. MSRV check against Rust 1.93.1
```

All 7 steps must pass. The live provider tests in `tests/providers.rs` are always excluded from CI via `#[ignore]`.

---

## Writing New Tests

Follow the patterns from the existing test files. Use `TokenValidator::validate_mint_info` (not `validate`) for network-free unit tests:

```rust
use arc_forge_defi::{
    types::{MintInfo, ValidationStatus},
    validator::TokenValidator,
};

#[test]
fn my_new_check_passes_on_safe_mint() {
    let mint = MintInfo {
        address: "SafeMint111111111111111111111111111111111".to_string(),
        supply: 1_000_000_000_000_000,
        decimals: 9,
        is_initialized: true,
        mint_authority: None,
        freeze_authority: None,
    };
    let validator = TokenValidator::new("https://api.devnet.solana.com");
    let report = validator.validate_mint_info(&mint);
    assert_eq!(report.overall_status, ValidationStatus::Safe);
    assert_eq!(report.risk_score, 0);
    assert!(report.checks.iter().all(|c| c.passed));
}
```

For live-network tests, add `#[tokio::test]` + `#[ignore]` and document the required environment variables:

```rust
/// Requires ANTHROPIC_API_KEY and --features ai-agent.
#[tokio::test]
#[ignore = "requires ANTHROPIC_API_KEY and --features ai-agent"]
async fn live_test_name() {
    // ...
}
```
