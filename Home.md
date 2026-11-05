# arc-forge-defi Wiki

> **mAI (🧠)** · Technology Lead · [Murtaza Ali Imtiaz](https://github.com/murtazaneuron) · July 2019 – present  
> Proprietary software - see [LICENSE-PBS](https://github.com/murtazaneuron/arc-forge-defi/blob/main/LICENSE-PBS)

[![Rust](https://img.shields.io/badge/Rust-1.93.1+-orange)](https://www.rust-lang.org)
[![Edition](https://img.shields.io/badge/Edition-2024-blue)](https://doc.rust-lang.org/edition-guide/)
[![rig-core](https://img.shields.io/badge/rig--core-0.37-purple)](https://rig.rs)
[![Solana](https://img.shields.io/badge/Solana-Devnet%2FMainnet-9945FF)](https://solana.com)
[![License](https://img.shields.io/badge/License-MIT%20OR%20Apache--2.0-blue)](LICENSE-MIT)

> **ARC Forge DeFi Platform** - Solana token launch with sniper-bot prevention and deep initial liquidity, powered by [Rig (ARC)](https://rig.rs) AI agents.

---

## What is ARC Forge?

ARC Forge is a transparent, auditable DeFi pipeline written entirely in Rust that protects token buyers from the three most common Solana launch exploits: **sniper bots**, **rug pulls**, and **unfair initial liquidity**. All operations are **DRY-RUN only** - no SOL is ever spent and no transactions are submitted to any network. The token validator reads live on-chain data; the Raydium client calls the real public Raydium v3 REST API; and the Rig (ARC) agent invokes the real Anthropic API when `ANTHROPIC_API_KEY` is set.

---

## Quick Navigation

| Topic | Wiki Page | Description |
|-------|-----------|-------------|
| Architecture | [[Architecture]] | System layers, PEV loop, ASCII diagram |
| Getting Started | [[Getting-Started]] | Install, build, first run |
| CLI Reference | [[CLI-Reference]] | All commands and flags |
| Sniper-Bot Prevention | [[Validation-Checks]] | 6 on-chain safety checks |
| DeFi Mathematics | [[DeFi-Mathematics]] | AMM model, depth score, anti-rug ratings |
| AI Agent | [[AI-Agent]] | Rig (ARC) agent setup and usage |
| API Reference | [[API-Reference]] | Public types and module structure |
| Testing | [[Testing]] | Test inventory, running tests |
| IDE Configuration | [[IDE-Configuration]] | Zed tasks and debugger setup |
| Contributing | [[Contributing]] | Dev workflow, code style, CI |
| Changelog | [[Changelog]] | Version history |
| Bug Fixes | [[Bug-Fixes]] | Root-cause analysis of resolved issues |

---

## Repository at a Glance

```
arc-forge-defi/
├── src/
│   ├── rpc/          Solana JSON-RPC client (no solana-sdk)
│   ├── validator/    6 sniper-bot prevention checks
│   ├── defi/         Raydium v3 API + constant-product AMM
│   ├── forge/        PEV loop orchestrator
│   ├── agent/        Rig (ARC) AI layer (feature-gated)
│   ├── types.rs      All shared serialisable types
│   ├── lib.rs        Crate root + re-exports
│   └── main.rs       CLI entry point (clap 4)
├── tests/            46 deterministic tests + 2 live-API tests
├── examples/         3 standalone runnable demos
├── docs/             Architecture deep-dive + DeFi math
└── .zed/             Zed IDE task palette + CodeLLDB debug configs
```

---

## Current Version

**v0.2.0** (2026-05-17) - see [[Changelog]] for full history.

Key highlights of v0.2.0:
- Rust 2024 edition, MSRV 1.93.1
- Submodule structure (`rpc/`, `validator/`, `defi/`, `forge/`, `agent/`)
- 46 deterministic tests across 4 test files (`validator_tests`, `liquidity_tests`, `forge_tests`, `integration`)
- 3 runnable examples
- Full CI pipeline (fmt → clippy → build → test → docs → MSRV)
- 7 bug fixes documented in [[Bug-Fixes]]
- Pre-configured Zed IDE tasks and CodeLLDB debug launch configs (`.zed/`)

---

## Related Repositories

| Repo | Purpose |
|------|---------|
| [hft-optimus](https://github.com/murtazaneuron/hft-optimus) | rig-core HFT + PEV loop |
| [hft-onchain](https://github.com/murtazaneuron/hft-onchain) | rig-onchain-kit + SignerContext |
| [hft-crypto](https://github.com/murtazaneuron/hft-crypto) | ECDSA/Ed25519 + 7-exchange auth |
| **arc-forge-defi** | **ARC Forge + sniper-bot prevention ← this repo** |
