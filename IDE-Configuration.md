# IDE Configuration

Pre-configured [Zed](https://zed.dev) IDE setup for `arc-forge-defi`. The `.zed/` directory ships two fully optimised JSON files - no manual setup required after opening the project folder.

> **Binary name note**: `Cargo.toml` declares `[[bin]] name = "polar-bear-arc-forge"`, so the compiled binary is `target/debug/polar-bear-arc-forge` - **not** `…-defi`. Both Zed configs use the correct path throughout.

---

## Files

| File | Purpose |
|------|---------|
| `.zed/tasks.json` | Task palette - 29 cargo tasks across 7 sections |
| `.zed/debug.json` | CodeLLDB debugger - 12 launch configurations |

---

## `.zed/tasks.json` - Task Palette

**Open with:** `Ctrl/Cmd + Shift + P` → `"task: spawn"` or `"task: rerun last task"`

Tasks are grouped into seven labelled sections. All labels are shown in the task picker.

### BUILD (5 tasks)

| Label | Description |
|-------|-------------|
| `build · dev` | Incremental debug build (`CARGO_INCREMENTAL=1`) |
| `build · release` | Optimised release build with `target-cpu=native` |
| `build · ai-agent feature (dev)` | Debug build including `rig-core` agent |
| `build · all features (dev)` | Debug build with `--all-features` |
| `build · all features (release)` | Release build with `--all-features` |

### CHECK & LINT (5 tasks)

| Label | Description |
|-------|-------------|
| `check · all targets` | Fast type-check without linking |
| `check · all targets + all features` | Type-check with all features |
| `clippy · strict (all targets)` | `-D warnings` - same gate as CI |
| `clippy · strict (all features)` | `-D warnings` with `--all-features` |
| `fmt · check (dry-run)` | Non-destructive check (`-- --check`) |
| `fmt · apply` | Apply formatting in-place |

### DOCS (2 tasks)

| Label | Description |
|-------|-------------|
| `doc · open (dev)` | Build and open local rustdoc |
| `doc · all features (docs.rs simulation)` | Sets `RUSTDOCFLAGS="--cfg docsrs"` - mirrors `[package.metadata.docs.rs]` |

### TEST (7 tasks)

| Label | Description |
|-------|-------------|
| `test · all (workspace)` | All 46 deterministic tests with `RUST_BACKTRACE=1` |
| `test · all + nocapture (show tracing output)` | Same with `RUST_LOG=debug --nocapture` |
| `test · validator_tests` | 11 sniper-bot prevention tests |
| `test · liquidity_tests` | 13 AMM model + anti-rug rating tests |
| `test · forge_tests` | 13 PEV loop integration tests |
| `test · integration` | 9 end-to-end simulation tests |
| `test · providers (LIVE - requires ANTHROPIC_API_KEY)` | 2 live tests with `--ignored --test-threads=1` |

### RUN (5 tasks)

| Label | Description |
|-------|-------------|
| `run · check` | Connectivity check - Solana RPC + Raydium API |
| `run · validate (USDC mainnet)` | Validates USDC mint; all 6 checks should pass |
| `run · raydium (SOL pools, top 5)` | Queries Raydium v3 for native SOL pools |
| `run · launch (PBT demo: 20 SOL, burn-lp, 1Q supply)` | Full PEV loop dry-run |
| `run · launch --json \| jq` | JSON output piped to jq (3 key fields) |
| `run · agent (ai-agent feature)` | AI agent analysis - reads `ANTHROPIC_API_KEY` from `.env` |

### EXAMPLES (3 tasks)

| Label | Description |
|-------|-------------|
| `example · validator_demo` | Live USDC mainnet validation |
| `example · raydium_demo` | Raydium v3 SOL + USDC pool query |
| `example · agent_demo (ai-agent feature)` | Rig AI agent demo |

### MAINTENANCE (3 tasks)

| Label | Description |
|-------|-------------|
| `cargo clean` | Remove `target/` directory |
| `cargo update (refresh Cargo.lock)` | Update `Cargo.lock` to latest compatible versions |
| `cargo audit (supply-chain security)` | Requires `cargo install cargo-audit` |

---

## `.zed/debug.json` - Debugger Launch Configurations

**Open with:** Run → Start Debugging or `Ctrl/Cmd + Shift + D`  
**Prerequisite:** Install the **CodeLLDB** extension in Zed.

Each configuration runs a `cargo build` step before launching the binary under the debugger with appropriate CLI arguments and environment variables pre-set.

### CORE

| Label | Subcommand | Binary |
|-------|-----------|--------|
| `debug · dev build → run check` | `check` | `target/debug/polar-bear-arc-forge` |
| `debug · release build → run check` | `check` | `target/release/polar-bear-arc-forge` |

### SUBCOMMANDS

Each config builds the dev binary and exercises a specific CLI subcommand with representative production-like arguments.

| Label | What it tests |
|-------|--------------|
| `debug · validate (USDC mainnet)` | `validate` - all 6 checks against USDC mainnet mint |
| `debug · validate --json` | Same, with `--json` flag for structured output |
| `debug · raydium (SOL pools, top 5)` | `raydium` subcommand - live API call |
| `debug · launch (PBT dry-run: 20 SOL, burn-lp)` | Full PEV loop - success path (`VALIDATED`) |
| `debug · launch --json` | Same, JSON output |
| `debug · launch (shallow liquidity - BLOCKED)` | 1 SOL, no burn, no lock - exercises BLOCK path |

### AI-AGENT FEATURE

| Label | What it tests |
|-------|--------------|
| `debug · agent (ai-agent feature)` | Builds with `--features ai-agent`; `ANTHROPIC_API_KEY` loaded from `.env` via dotenvy at runtime |

### EXAMPLES

| Label | Binary path |
|-------|------------|
| `debug · example: validator_demo` | `target/debug/examples/validator_demo` |
| `debug · example: raydium_demo` | `target/debug/examples/raydium_demo` |
| `debug · example: agent_demo (ai-agent feature)` | `target/debug/examples/agent_demo` |

---

## Environment Variables in Debug Sessions

All debug configs set `RUST_LOG` to either `debug` (for verbose tracing) or `warn` (for clean JSON output). `DRY_RUN=true` is set on every launch and agent config. `ANTHROPIC_API_KEY` is **not** hardcoded - it is loaded from `.env` by `dotenvy::dotenv()` at runtime.

To use the agent debug config:
1. Ensure `.env` contains `ANTHROPIC_API_KEY=sk-ant-...`
2. Launch the `debug · agent (ai-agent feature)` config
3. The key is loaded automatically - no shell environment setup needed

---

## Format Note

Both `.zed/tasks.json` and `.zed/debug.json` use **JSON5/JSONC** syntax (trailing commas and `//` line comments are permitted). This is the format Zed expects for all project-local configuration files.
