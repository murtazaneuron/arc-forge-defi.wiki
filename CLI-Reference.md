# CLI Reference

The `polar-bear-arc-forge` binary exposes five subcommands via a [clap 4](https://crates.io/crates/clap) CLI. All operations are **dry-run only** - no SOL is spent and no transactions are submitted.

---

## Global Flags

These flags apply to every subcommand:

| Flag | Default | Description |
|------|---------|-------------|
| `--rpc-url <URL>` | `https://api.devnet.solana.com` | Solana JSON-RPC endpoint |
| `--json` | `false` | Output the full `LaunchSimulation` as JSON to stdout |
| `-h`, `--help` | - | Print help text |
| `-V`, `--version` | - | Print version |

---

## `check` - Connectivity Check

Verifies that both external APIs are reachable before proceeding with any operation.

```bash
cargo run -- check
```

**What it checks:**
- Solana JSON-RPC (`getSlot`) - confirms the RPC endpoint is live and returns the current slot
- Raydium v3 REST API - confirms the pool query endpoint returns data for SOL

**Example output:**
```
  Solana RPC (https://api.devnet.solana.com)  … ✅  slot = 312840567
  Raydium v3 API                              … ✅  5 pool(s) returned for SOL
```

---

## `validate` - Token Mint Validation

Fetches a live SPL Token mint account from the Solana network and runs all six sniper-bot prevention checks against it.

```bash
cargo run -- [--rpc-url <URL>] validate --mint <MINT_ADDRESS>
```

| Flag | Required | Description |
|------|----------|-------------|
| `--mint <ADDRESS>` | ✅ | Base58-encoded SPL Token mint address |

### Examples

**Validate USDC on mainnet (all checks pass):**
```bash
cargo run -- \
    --rpc-url https://api.mainnet-beta.solana.com \
    validate --mint EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v
```

**Validate on devnet:**
```bash
cargo run -- validate --mint <YOUR_DEVNET_MINT>
```

**Example output:**
```
  ✅  [SAFE     ]  Freeze Authority
  ✅  [SAFE     ]  Mint Authority
  ✅  [SAFE     ]  Mint Initialized
  ✅  [SAFE     ]  Decimals Sanity
  ✅  [SAFE     ]  Zero Supply Guard
  ✅  [SAFE     ]  Supply Upper Bound
  RECOMMENDATION: All checks passed. Safe to launch via ARC Forge.
```

A dangerous token shows:
```
  🚨  [DANGEROUS]  Freeze Authority  - freeze_authority is set; sniper-bot vector active
```

See [[Validation-Checks]] for a full description of every check.

---

## `raydium` - Query Raydium Pools

Queries the Raydium v3 REST API for liquidity pools matching a given token mint.

```bash
cargo run -- raydium --mint <MINT_ADDRESS> [--limit <N>]
```

| Flag | Required | Default | Description |
|------|----------|---------|-------------|
| `--mint <ADDRESS>` | ✅ | - | Token mint to query pools for |
| `--limit <N>` | ❌ | `5` | Maximum number of pools to display |

### Examples

**Query pools for native SOL:**
```bash
cargo run -- raydium \
    --mint So11111111111111111111111111111111111111112 \
    --limit 3
```

**Query pools for USDC on mainnet:**
```bash
cargo run -- \
    --rpc-url https://api.mainnet-beta.solana.com \
    raydium --mint EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v
```

**Output includes:** pool ID, base/quote symbols, TVL (USD), 24h volume (USD), APY (%), and current price.

---

## `launch` - Full Launch Simulation

Runs the complete Perceive → Evaluate → Validate loop and emits a `LaunchSimulation` audit record. This is the primary ARC Forge command.

```bash
cargo run -- launch [OPTIONS]
```

| Flag | Required | Default | Description |
|------|----------|---------|-------------|
| `--name <NAME>` | ❌ | `"ARC Forge Demo Token"` | Token name |
| `--symbol <SYMBOL>` | ❌ | `"ARCD"` | Ticker symbol (e.g. `PBT`) |
| `--supply <N>` | ❌ | `1000000000000000` | Total supply in smallest unit |
| `--decimals <N>` | ❌ | `9` | Decimal places (standard: 6–9) |
| `--sol <F>` | ❌ | `10.0` | SOL to allocate to the initial LP pool |
| `--lp-pct <F>` | ❌ | `10.0` | Percentage of supply placed in LP (0–100) |
| `--burn-lp` | ❌ | `false` | Burn LP tokens on receipt (recommended) |
| `--lock-days <N>` | ❌ | `0` | Days to lock LP (ignored when `--burn-lp` is set) |
| `--json` | ❌ | `false` | Emit full `LaunchSimulation` JSON to stdout |

### Examples

**Diamond-rated launch (burn LP + ≥ 20 SOL):**
```bash
cargo run -- launch \
    --name "mAI Token" \
    --symbol PBT \
    --supply 1000000000000000 \
    --sol 20 \
    --lp-pct 10 \
    --burn-lp
```

**Minimal launch (RISKY rating - no burn, no lock):**
```bash
cargo run -- launch --symbol TEST --sol 5
```

**JSON output with jq extraction:**
```bash
cargo run -- launch --symbol PBT --supply 1000000000000000 --sol 20 --burn-lp \
    --json | jq '{
        readiness: .launch_readiness_score,
        sniper:    .sniper_bot_prevention_active,
        rating:    .liquidity_metrics.anti_rug_rating,
        price_usd: .liquidity_metrics.estimated_initial_price_usd
    }'
```

### Launch Readiness Score

| Score | Status | Meaning |
|-------|--------|---------|
| ≥ 80 | `VALIDATED` | Clear for launch |
| 60–79 | Marginal | Address liquidity or validation issues |
| < 60 | `BLOCKED` | Critical issues must be resolved |

---

## `agent` - Rig (ARC) AI Agent Analysis

Runs a full launch simulation and then passes the `LaunchSimulation` JSON to a `claude-sonnet-4-6` AI agent for natural-language risk assessment.

**Requires:** `ANTHROPIC_API_KEY` environment variable and `--features ai-agent`.

```bash
cargo run --features ai-agent -- agent [OPTIONS]
```

Accepts the same flags as `launch`.

### Example

```bash
cargo run --features ai-agent -- agent \
    --name "mAI Token" \
    --symbol PBT \
    --sol 20 \
    --burn-lp
```

The agent returns a ≤ 300-word risk assessment with a `LAUNCH | REVIEW | BLOCK` recommendation.

See [[AI-Agent]] for full setup and output format.

---

## Help

```bash
# Top-level help
cargo run -- --help

# Subcommand help
cargo run -- launch --help
cargo run -- validate --help
```
