# Architecture

This page describes the system design of `arc-forge-defi`, its layers, and the data flow through the Perceive → Evaluate → Validate (PEV) loop.

---

## System Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     arc-forge-defi                           │
│              ARC Forge DeFi Platform · Rig (ARC) · Solana               │
└─────────────────────────────────────────────────────────────────────────┘
                                   │
          ┌────────────────────────▼────────────────────────┐
          │          CLI Entry Point  (main.rs)              │
          │  [validate | raydium | launch | agent | check]  │
          └──────┬──────────┬──────────┬──────────┬─────────┘
                 │          │          │          │
    ┌────────────▼──┐  ┌────▼────┐  ┌─▼────────┐ │
    │   rpc/        │  │ defi/   │  │ forge/   │ │
    │               │  │         │  │           │ │
    │ SolanaRpcClient│  │ Raydium │  │ ArcForge │ │
    │               │  │ Client  │  │ Launcher │ │
    │ getAccountInfo│  │         │  │           │ │
    │ getSlot       │  │ Deep    │  │ PERCEIVE  │ │
    │ getBalance    │  │ Liquidity│  │ EVALUATE │ │
    │               │  │ Protocol│  │ VALIDATE  │ │
    └────────────┬──┘  └────┬────┘  └─┬────────┘ │
                 │          │          │          │
    ┌────────────▼──────────▼──────────▼──────────▼──────┐
    │   validator/ - 6 sniper-bot prevention checks        │
    │   freeze authority · mint authority · decimals · …   │
    └──────────────────────────────────────────────────────┘
                               │
              ┌────────────────▼────────────────────────────┐
              │   LaunchSimulation (JSON audit record)        │
              │   ValidationReport · LiquidityMetrics         │
              │   PevLoopSummary · agent_analysis             │
              │   dry_run = true (always)                     │
              └─────────────────────┬───────────────────────┘
                                    │
              ┌─────────────────────▼───────────────────────┐
              │   agent/  (feature = ai-agent)               │
              │   ArcForgeAgent · rig-core 0.37              │
              │   CompletionClient + ProviderClient           │
              │   claude-sonnet-4-6                           │
              │   preamble: DeFi security analyst             │
              │   output: LAUNCH | REVIEW | BLOCK             │
              └──────────────────────────────────────────────┘

External integrations (live, real APIs - read-only):
  ┌──────────────────────────┐   ┌──────────────────────────────┐
  │  Solana JSON-RPC         │   │  Raydium v3 REST API         │
  │  api.devnet/mainnet      │   │  api-v3.raydium.io           │
  │  getAccountInfo →        │   │  /pools/info/mint →          │
  │  82-byte mint decode     │   │  TVL, volume, APY, price     │
  └──────────────────────────┘   └──────────────────────────────┘
```

---

## Layer Descriptions

### `rpc/` - Solana JSON-RPC Client

Implements the three RPC methods needed by the pipeline without a `solana-sdk` dependency. The SPL Token mint account (82 bytes) is decoded manually using published byte-offset constants, making the decoding logic transparent and independently verifiable.

| Method | Purpose |
|--------|---------|
| `get_slot()` | Connectivity check |
| `get_mint_info(address)` | Fetch and decode SPL Token mint |
| `get_balance(address)` | SOL balance in lamports |

**Key design decision**: No `solana-sdk` avoids version conflicts with `rig-core`. The manual 82-byte decoder is more transparent than a library abstraction.

---

### `validator/` - Sniper-Bot Prevention

Six sequential checks are run against every token mint before ARC Forge proceeds. Each check maps to a documented DeFi attack vector. The checks are **deterministic**: given the same `MintInfo`, the output is always identical.

See [[Validation-Checks]] for the full attack vector analysis.

---

### `defi/` - DeFi Integrations

`RaydiumClient` queries the public Raydium v3 REST API for pool TVL, 24-hour volume, and APY. `DeepLiquidityProtocol` models the initial pool state using the constant-product AMM formula and computes price impact curves and anti-rug ratings.

See [[DeFi-Mathematics]] for the underlying formulas.

---

### `forge/` - PEV Loop Orchestrator

`ArcForgeLauncher` wires together the three stages of the Perceive → Evaluate → Validate loop and emits a fully serialisable `LaunchSimulation` audit record. The `dry_run` field is always `true` - no SOL is ever spent.

#### PEV Loop Stages

| Stage | What happens |
|-------|-------------|
| **Perceive** | Read on-chain mint data via Solana JSON-RPC; fetch Raydium pool TVL |
| **Evaluate** | Run 6 validator checks; compute liquidity metrics and readiness score |
| **Validate** | Confirm all safety gates; emit `LaunchSimulation` JSON |

---

### `agent/` - Rig (ARC) AI Layer (optional)

`ArcForgeAgent` wraps a `rig-core 0.37` Anthropic client configured with a DeFi security analyst preamble. The full `LaunchSimulation` JSON is passed as context and Claude returns a ≤ 300-word risk assessment with a `LAUNCH | REVIEW | BLOCK` recommendation.

Enabled via the `ai-agent` feature flag: `cargo build --features ai-agent`.

See [[AI-Agent]] for setup and usage.

---

### `types.rs` - Shared Types

All data structures shared across modules. Every type implements `Serialize + Deserialize` so the full `LaunchSimulation` report can be emitted as a JSON audit record.

See [[API-Reference]] for the complete type inventory.

---

## Key Design Decisions

| Decision | Rationale |
|---|---|
| Lib + bin targets | Integration tests are external crates; lib exposes `arc_forge_defi::` |
| Rust 2024 edition | Matches the rig upstream repository and MSRV 1.93.1 |
| Submodule structure | Each domain has its own directory with `mod.rs` re-exports |
| No `solana-sdk` | Avoids version conflicts with `rig-core`; manual 82-byte mint decoder is transparent |
| `ai-agent` feature flag | Keeps `rig-core` out of the default build |
| `anthropic::Client` direct | No `Arc<Client>` wrapper; `CompletionClient` trait not implemented on `Arc<Client>` |
| `^` semver pins | Avoids resolver conflicts from over-constraining transitive deps |
| `dry_run = true` always | No real SOL is ever spent; enforced in `ArcForgeLauncher::build()` |
| `#[ignore]` on live tests | Prevents CI failures when `ANTHROPIC_API_KEY` is absent |
| `strip = "debuginfo"` | Reduces binary size; mirrors rig release profile |

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| AI Agent | [rig-core 0.37](https://rig.rs) | LLM orchestration, PEV loop AI layer |
| LLM | [claude-sonnet-4-6](https://anthropic.com) | Launch analysis and risk assessment |
| Async | [tokio 1.x](https://tokio.rs) | Async runtime |
| Blockchain | Solana (devnet / mainnet) | Token mint data via JSON-RPC |
| DeFi Data | [Raydium v3 API](https://api-v3.raydium.io) | Pool TVL, volume, APY |
| HTTP | reqwest 0.12 | Solana RPC + Raydium REST calls |
| CLI | clap 4.x | Command-line interface |
| Serialisation | serde + serde_json | JSON output for all reports |
| Error handling | anyhow + thiserror | `anyhow::Result` throughout |
| Timestamps | chrono 0.4 | UTC timestamps in `LaunchSimulation` |
| Env config | dotenvy 0.15 | `.env` file loading |
