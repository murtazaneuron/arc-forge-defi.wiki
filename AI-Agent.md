# AI Agent

ARC Forge integrates a [Rig (ARC)](https://rig.rs) AI agent powered by `claude-sonnet-4-6` to provide natural-language risk assessment for every launch simulation. The agent is **optional** and gated behind the `ai-agent` Cargo feature flag.

---

## Overview

The `ArcForgeAgent` in `src/agent/arc_forge_agent.rs` wraps a `rig-core 0.37` Anthropic client. After the PEV loop produces a `LaunchSimulation`, the full JSON is passed to the agent as context. The agent returns a ≤ 300-word risk assessment with a structured `LAUNCH | REVIEW | BLOCK` recommendation.

### Agent Preamble

The agent is configured with a DeFi security analyst preamble that instructs it to:
- Evaluate token safety based on the 6 sniper-bot prevention checks
- Assess liquidity depth and anti-rug rating
- Identify the highest-risk factors in the simulation
- Return a clear `LAUNCH`, `REVIEW`, or `BLOCK` recommendation

---

## Setup

### 1. Install with the `ai-agent` feature

```bash
cargo build --features ai-agent
```

### 2. Set your Anthropic API key

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

Or add it to your `.env` file:

```dotenv
ANTHROPIC_API_KEY=sk-ant-...
```

---

## Usage

### CLI

```bash
cargo run --features ai-agent -- agent \
    --name "mAI Token" \
    --symbol PBT \
    --sol 20 \
    --burn-lp
```

Accepts the same flags as the `launch` command. See [[CLI-Reference]] for the full flag list.

### Agent Demo Example

```bash
cargo run --example agent_demo --features ai-agent
```

The `examples/agent_demo.rs` file shows a minimal standalone usage of `ArcForgeAgent`.

---

## Output Format

The agent returns a risk assessment structured as:

```
RECOMMENDATION: LAUNCH | REVIEW | BLOCK

Risk Summary:
[2–3 sentence summary of the highest-risk factors]

Validation Analysis:
[Coverage of the 6 sniper-bot prevention checks]

Liquidity Assessment:
[Anti-rug rating analysis and price impact commentary]

Conclusion:
[Final recommendation with any required remediation steps]
```

The raw agent response is stored in `LaunchSimulation.agent_analysis` (an `Option<String>`).

---

## Implementation Notes

### Why `anthropic::Client` directly (not `Arc<Client>`)

The `CompletionClient` trait from `rig-core` is implemented on `anthropic::Client` directly, **not** on `Arc<anthropic::Client>`. Wrapping the client in `Arc` was the root cause of the `E0599` compilation error in v0.1.0 (see [[Bug-Fixes]] Fix 1).

The client is stored as a plain field and consumed in the single `.agent().preamble().build()` call chain. No shared ownership is needed.

```rust
// Correct - store directly
pub struct ArcForgeAgent {
    client: anthropic::Client,
}
```

### Required trait imports

In rig-core ≥ 0.36, `.agent()` is a method on the `CompletionClient` trait (not an inherent method). Both `CompletionClient` and `ProviderClient` must be in scope:

```rust
use rig_core::{
    client::{CompletionClient, ProviderClient},
    completion::Prompt,
    providers::anthropic,
};
```

Omitting either trait causes an `E0599` method-not-found error at compile time.

### Crate path: `rig_core::` not `rig::`

The Cargo dependency is named `rig-core` (hyphen), which Rust resolves to `rig_core::` (underscore) at the use-declaration level. There is no re-export crate named `rig` in this project.

---

## Live Provider Tests

Two live Anthropic API tests are included in `tests/providers.rs`. They are gated behind `#[ignore]` to prevent CI failures when `ANTHROPIC_API_KEY` is absent.

```bash
ANTHROPIC_API_KEY=sk-ant-... \
    cargo test --test providers --features ai-agent -- --ignored --test-threads=1
```

Use `--test-threads=1` to avoid concurrent API calls hitting rate limits.

---

## Model

The agent uses `claude-sonnet-4-6`, Anthropic's fast, capable model suited for structured analysis tasks. Model selection is hardcoded in `arc_forge_agent.rs` and mirrors the model string used in related mAI (🧠) repositories.
