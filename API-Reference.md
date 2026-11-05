# API Reference

Public types, modules, and functions exposed by the `arc_forge_defi` library crate, cross-referenced directly from the source.

All types implement `Serialize + Deserialize` (serde) unless otherwise noted, enabling the full `LaunchSimulation` to be emitted as a JSON audit record.

---

## Module Structure

```
arc_forge_defi
├── rpc
│   └── SolanaRpcClient
├── validator
│   └── TokenValidator
├── defi
│   ├── RaydiumClient
│   ├── DeepLiquidityProtocol
│   └── raydium::PoolHealthSummary
├── forge
│   └── ArcForgeLauncher
├── agent  (feature = ai-agent)
│   └── ArcForgeAgent
└── types
    ├── MintInfo
    ├── ValidationStatus
    ├── ValidationCheck
    ├── ValidationReport
    ├── RaydiumPool
    ├── LiquidityConfig
    ├── LiquidityMetrics
    ├── SolanaNetwork
    ├── LaunchConfig
    ├── PevLoopSummary
    └── LaunchSimulation
```

---

## Core Types (`types.rs`)

### `MintInfo`

SPL Token mint account decoded from raw Solana on-chain data. The 82-byte mint layout is decoded manually by `SolanaRpcClient` without a `solana-sdk` dependency.

| Field | Type | Description |
|-------|------|-------------|
| `address` | `String` | Base58-encoded mint address |
| `supply` | `u64` | Total supply in the smallest unit (pre-decimal adjustment) |
| `decimals` | `u8` | Decimal places (standard Solana tokens: 6–9) |
| `is_initialized` | `bool` | Whether the mint account has been initialised on-chain |
| `mint_authority` | `Option<String>` | If `Some`, this pubkey can mint additional tokens - inflation risk |
| `freeze_authority` | `Option<String>` | If `Some`, this pubkey can freeze any holder account - sniper-bot vector |

---

### `ValidationStatus`

Risk level assigned to each `ValidationCheck`. Implements `PartialOrd`/`Ord`: `Safe < Warning < Dangerous`.

| Variant | Display | Meaning |
|---------|---------|---------|
| `Safe` | ✅ SAFE | No risk detected |
| `Warning` | ⚠️ WARNING | Potential risk; review before launch |
| `Dangerous` | 🚨 DANGEROUS | Critical risk; ARC Forge blocks launch |

---

### `ValidationCheck`

Result of a single sniper-bot / rug-pull prevention check.

| Field | Type | Description |
|-------|------|-------------|
| `name` | `String` | Human-readable check name (e.g. `"Freeze Authority"`) |
| `passed` | `bool` | `true` if the check passed (no risk detected) |
| `status` | `ValidationStatus` | Severity level for this check result |
| `message` | `String` | Explanation of what was found and why it matters |

---

### `ValidationReport`

Full token validation report produced by `TokenValidator`. JSON-serialisable and publishable as a transparent, on-chain-verifiable record.

| Field | Type | Description |
|-------|------|-------------|
| `mint_address` | `String` | The mint address that was validated |
| `timestamp` | `DateTime<Utc>` | UTC timestamp of the validation query |
| `overall_status` | `ValidationStatus` | Aggregate risk level across all checks |
| `checks` | `Vec<ValidationCheck>` | Individual check results (6 items) |
| `risk_score` | `u8` | Composite risk score: 0 = safest, 100 = maximum danger |
| `recommendation` | `String` | Plain-English recommendation for the launch team |

**Risk score contributions**: Dangerous = +30 pts, Warning = +10 pts, Safe = +0 pts (capped at 100).

---

### `RaydiumPool`

Raydium liquidity pool data from the public v3 REST API.

| Field | Type | Description |
|-------|------|-------------|
| `pool_id` | `String` | On-chain pool ID (base58 address) |
| `base_mint` | `String` | Base token mint address |
| `quote_mint` | `String` | Quote token mint address |
| `base_symbol` | `String` | Base token ticker (e.g. `"SOL"`) |
| `quote_symbol` | `String` | Quote token ticker (e.g. `"USDC"`) |
| `liquidity_usd` | `f64` | Total value locked in USD |
| `volume_24h_usd` | `f64` | 24-hour trading volume in USD |
| `apy` | `f64` | Annualised percentage yield for LP providers |
| `price` | `f64` | Current token price in quote-token units |

---

### `LiquidityConfig`

Configuration for ARC Forge's deep initial liquidity provisioning.

| Field | Type | Description |
|-------|------|-------------|
| `initial_liquidity_sol` | `f64` | SOL allocated to the initial LP position |
| `token_allocation_pct` | `f64` | Percentage of total supply placed into LP pool (0–100) |
| `burn_lp_tokens` | `bool` | Burn LP tokens on receipt - permanent liquidity, strongest anti-rug |
| `lock_duration_days` | `u32` | Days to lock LP if not burning (0 when `burn_lp_tokens = true`) |
| `price_range_lower` | `f64` | CLMM lower price bound (USD); 0 for full-range AMM |
| `price_range_upper` | `f64` | CLMM upper price bound (USD); 0 for full-range AMM |

**Constructor**: `LiquidityConfig::conservative_defaults(initial_sol: f64) -> Self` - burn LP, full-range AMM, 10% supply in pool.

---

### `LiquidityMetrics`

Calculated metrics produced by `DeepLiquidityProtocol::compute`.

| Field | Type | Description |
|-------|------|-------------|
| `config` | `LiquidityConfig` | The configuration used for these calculations |
| `tokens_in_pool` | `u64` | Number of tokens placed into the LP pool (raw units) |
| `estimated_initial_price_usd` | `f64` | Estimated launch price in USD per token |
| `estimated_market_cap_usd` | `f64` | Estimated fully-diluted market cap in USD |
| `liquidity_depth_score` | `u8` | Depth score 0–100; higher = harder to manipulate |
| `price_impact_1k_usd_buy_pct` | `f64` | Price impact of a $1,000 buy (%) |
| `price_impact_10k_usd_buy_pct` | `f64` | Price impact of a $10,000 buy (%) |
| `anti_rug_rating` | `String` | Anti-rug rating (⭐ RISKY → ⭐⭐⭐⭐⭐ DIAMOND) |

**Method**: `LiquidityMetrics::format_summary() -> String` - formats a human-readable CLI summary.

---

### `SolanaNetwork`

Target Solana network for a launch simulation.

| Variant | RPC URL | Description |
|---------|---------|-------------|
| `Mainnet` | `https://api.mainnet-beta.solana.com` | Real SOL, real tokens |
| `Devnet` | `https://api.devnet.solana.com` | Free test SOL, no real value |
| `Testnet` | `https://api.testnet.solana.com` | Pre-release validator network |

**Methods**: `.rpc_url() -> &str`, `.label() -> &str`

---

### `LaunchConfig`

Full configuration for an ARC Forge token launch. Implements `Default` (safe devnet demo: burn LP, 10 SOL, 10% allocation).

| Field | Type | Description |
|-------|------|-------------|
| `token_name` | `String` | Human-readable token name |
| `token_symbol` | `String` | Ticker symbol |
| `total_supply` | `u64` | Total supply in the smallest unit |
| `decimals` | `u8` | Decimal places (standard: 9) |
| `mint_authority_renounced` | `bool` | No future inflation possible |
| `freeze_authority_renounced` | `bool` | No account freezing possible |
| `liquidity` | `LiquidityConfig` | Liquidity provisioning configuration |
| `network` | `SolanaNetwork` | Target network for this simulation |

---

### `PevLoopSummary`

Perceive → Evaluate → Validate loop narrative summary stored in every `LaunchSimulation`.

| Field | Type | Description |
|-------|------|-------------|
| `perceive` | `String` | What the agent observed (on-chain mint data, pool state) |
| `evaluate` | `String` | What the agent analysed (risk score, liquidity metrics) |
| `validate` | `String` | What the agent confirmed (safety gates, readiness decision) |

---

### `LaunchSimulation`

The primary output artefact of `arc-forge-defi`. Captures every decision made together with the on-chain data it was based on. Always dry-run.

| Field | Type | Description |
|-------|------|-------------|
| `config` | `LaunchConfig` | The launch configuration used |
| `validation_report` | `ValidationReport` | On-chain sniper-bot prevention check results |
| `liquidity_metrics` | `LiquidityMetrics` | Constant-product AMM computed metrics |
| `sniper_bot_prevention_active` | `bool` | `true` when all safety gates passed |
| `launch_readiness_score` | `u8` | Readiness score 0–100; ≥ 80 clears for launch |
| `dry_run` | `bool` | Always `true` - no real SOL is spent |
| `timestamp` | `DateTime<Utc>` | UTC timestamp of this simulation run |
| `pev_loop_summary` | `PevLoopSummary` | PEV loop narrative |
| `agent_analysis` | `Option<String>` | Optional natural-language analysis from the AI agent |

**Method**: `LaunchSimulation::print_report()` - pretty-prints the full report to stdout.

---

## Module APIs

### `rpc::SolanaRpcClient`

Lightweight Solana JSON-RPC client. No `solana-sdk` dependency; the SPL Token mint account (82 bytes) is decoded manually from base64.

| Method | Signature | Description |
|--------|-----------|-------------|
| `new` | `(rpc_url: impl Into<String>) -> Self` | Construct with RPC endpoint URL |
| `get_slot` | `async (&self) -> Result<u64>` | Current confirmed slot - connectivity check |
| `get_mint_info` | `async (&self, mint_address: &str) -> Result<MintInfo>` | Fetch and decode SPL Token mint account |
| `get_balance` | `async (&self, address: &str) -> Result<u64>` | SOL balance in lamports |

---

### `validator::TokenValidator`

Runs six sequential sniper-bot prevention checks against a token mint.

| Method | Signature | Description |
|--------|-----------|-------------|
| `new` | `(rpc_url: impl Into<String>) -> Self` | Construct backed by a Solana RPC endpoint |
| `validate` | `async (&self, mint_address: &str) -> Result<ValidationReport>` | Fetch live mint from Solana and run all 6 checks (network required) |
| `validate_mint_info` | `(&self, mint: &MintInfo) -> ValidationReport` | Run all 6 checks against a pre-fetched `MintInfo` (no network) |

---

### `defi::RaydiumClient`

Queries the public Raydium v3 REST API. No authentication required.

| Method | Signature | Description |
|--------|-----------|-------------|
| `new` | `() -> Self` | Construct with a 20-second request timeout |
| `get_pools_for_mint` | `async (&self, mint: &str, pool_type: &str, page_size: u32) -> Result<Vec<RaydiumPool>>` | Query pools by token mint; `pool_type` is `"all"`, `"standard"`, or `"concentrated"` |
| `pool_health_summary` | `async (&self, token_mint: &str) -> PoolHealthSummary` | Aggregated TVL, volume, APY, and pool list for a token |

`pool_type` values: `"all"` (default), `"standard"` (CPMM), `"concentrated"` (CLMM).

---

### `defi::DeepLiquidityProtocol`

Unit struct - no instance state. All calculation is in the single associated function.

| Method | Signature | Description |
|--------|-----------|-------------|
| `compute` | `(config: &LaunchConfig) -> LiquidityMetrics` | Run the constant-product AMM model and return fully-populated metrics |

Uses `SOL_PRICE_USD = 165.0` (a fixed constant for fully deterministic, reproducible simulations).

---

### `forge::ArcForgeLauncher`

Orchestrates the full Perceive → Evaluate → Validate (PEV) loop.

| Method | Signature | Description |
|--------|-----------|-------------|
| `new` | `(rpc_url: impl Into<String>) -> Self` | Construct backed by a Solana RPC endpoint |
| `simulate_planned_launch` | `(&self, config: LaunchConfig) -> LaunchSimulation` | PEV loop for a planned token (no network - synthesises mint from config) |
| `simulate_existing_mint` | `async (&self, mint_address: &str, config: LaunchConfig) -> Result<LaunchSimulation>` | PEV loop for an existing on-chain mint (fetches live mint data) |

---

### `agent::ArcForgeAgent` _(feature = `ai-agent`)_

`rig-core 0.37` agent wrapping `claude-sonnet-4-6`. Requires `ANTHROPIC_API_KEY` in the environment.

| Method | Signature | Description |
|--------|-----------|-------------|
| `new` | `() -> Result<Self>` | Construct; reads `ANTHROPIC_API_KEY` from env (calls `dotenvy::dotenv()` automatically) |
| `analyse_simulation` | `async (&self, simulation: &LaunchSimulation) -> Result<String>` | Serialise simulation to JSON, pass to Claude, return ≤ 300-word risk assessment |

**Stub** (when `ai-agent` feature is disabled): Both methods exist but `analyse_simulation` always returns an informational placeholder string without making any network call.

---

## Constants

| Constant | Value | Location | Description |
|----------|-------|----------|-------------|
| `defi::liquidity::SOL_PRICE_USD` | `165.0` | `src/defi/liquidity.rs` | Fixed SOL price used for deterministic simulations |
| `defi::raydium::SOL_MINT` | `"So1111…"` | `src/defi/raydium.rs` | Native SOL wrapped mint address |
| `defi::raydium::USDC_MINT` | `"EPjFWd…"` | `src/defi/raydium.rs` | USDC mint address on Solana mainnet |
