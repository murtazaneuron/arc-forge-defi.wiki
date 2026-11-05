# Getting Started

This page walks you through installing prerequisites, building the project, and running your first commands.

---

## Prerequisites

| Tool | Minimum Version | Install |
|------|----------------|---------|
| Rust stable toolchain | **1.93.1** (MSRV) | `rustup update stable` |
| `rustfmt` | bundled with toolchain | `rustup component add rustfmt` |
| `clippy` | bundled with toolchain | `rustup component add clippy` |

Rust edition 2024 features are used throughout; Rust < 1.93.1 will not compile the project.

### Optional - AI Agent

The `ai-agent` feature requires an Anthropic API key:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

---

## Installation

```bash
git clone https://github.com/murtazaneuron/arc-forge-defi
cd arc-forge-defi
cp .env.example .env
```

Edit `.env` and set:

```dotenv
ANTHROPIC_API_KEY=sk-ant-...        # required only for ai-agent feature
SOLANA_RPC_URL=https://api.devnet.solana.com  # optional; devnet by default
DRY_RUN=true                         # always true; cannot be disabled
```

---

## Build

```bash
# Debug build (default)
cargo build

# Optimised release binary
cargo build --release

# Include the Rig AI agent module
cargo build --features ai-agent
```

The release binary is written to `target/release/polar-bear-arc-forge`.

---

## Verify the Installation

Run the connectivity check to confirm both external APIs are reachable:

```bash
cargo run -- check
```

Expected output:

```
  Solana RPC (https://api.devnet.solana.com)  … ✅  slot = 312840567
  Raydium v3 API                              … ✅  5 pool(s) returned for SOL
```

If either check fails, verify your network connection and ensure the RPC endpoint is accessible. For mainnet:

```bash
cargo run -- --rpc-url https://api.mainnet-beta.solana.com check
```

---

## Your First Token Validation

Validate the USDC mint on mainnet - all six sniper-bot prevention checks should pass:

```bash
cargo run -- \
    --rpc-url https://api.mainnet-beta.solana.com \
    validate --mint EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v
```

Expected output:

```
  ✅  [SAFE     ]  Freeze Authority
  ✅  [SAFE     ]  Mint Authority
  ✅  [SAFE     ]  Mint Initialized
  ✅  [SAFE     ]  Decimals Sanity
  ✅  [SAFE     ]  Zero Supply Guard
  ✅  [SAFE     ]  Supply Upper Bound
  RECOMMENDATION: All checks passed. Safe to launch via ARC Forge.
```

---

## Your First Launch Simulation

Run a full dry-run launch simulation with a Diamond-rated LP setup:

```bash
cargo run -- launch \
    --name "mAI Token" \
    --symbol PBT \
    --supply 1000000000000000 \
    --sol 20 \
    --lp-pct 10 \
    --burn-lp
```

To get the result as JSON (pipe to `jq` for pretty-printing):

```bash
cargo run -- launch \
    --symbol PBT \
    --supply 1000000000000000 \
    --sol 20 \
    --burn-lp \
    --json | jq '{readiness: .launch_readiness_score, sniper: .sniper_bot_prevention_active}'
```

---

## Run Tests

```bash
# All deterministic tests (no API key required)
cargo test

# Run a specific test suite
cargo test --test validator_tests    # 13 sniper-bot prevention tests
cargo test --test liquidity_tests    # 11 AMM + anti-rug rating tests
cargo test --test forge_tests        # 13 PEV loop integration tests
```

See [[Testing]] for the full test inventory.

---

## Run the Examples

Three standalone demos are included:

```bash
# Live USDC mainnet validation
cargo run --example validator_demo

# Raydium v3 SOL + USDC pool query
cargo run --example raydium_demo

# Rig AI agent analysis (requires ANTHROPIC_API_KEY + ai-agent feature)
cargo run --example agent_demo --features ai-agent
```

---

## Next Steps

- Read [[CLI-Reference]] for all commands and flags
- Read [[Validation-Checks]] to understand what each safety check detects
- Read [[DeFi-Mathematics]] for the AMM math behind liquidity ratings
- Read [[AI-Agent]] to set up the Rig (ARC) agent
