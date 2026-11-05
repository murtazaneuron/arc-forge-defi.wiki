# Validation Checks

`TokenValidator` runs six sequential checks against every SPL Token mint before ARC Forge proceeds. Each check maps to a specific DeFi attack vector. The checks are **deterministic** - given the same `MintInfo`, the output is always identical and independently verifiable.

---

## Check Summary

| # | Check | Attack Vector | ARC Forge Policy |
|---|-------|---------------|-----------------|
| 1 | **Freeze Authority** | Deployer freezes all holders; only sniper can sell | Must be `None` |
| 2 | **Mint Authority** | Post-launch supply inflation dilutes all holders | Must be `None` |
| 3 | **Mint Initialized** | Uninitialised account is not a real token | Must be `true` |
| 4 | **Decimals Sanity** | Non-standard decimals used for price-display tricks | Must be 6–9 |
| 5 | **Zero Supply Guard** | `supply=0` + active mint authority = stealth-mint honey-pot | Supply must be > 0 |
| 6 | **Supply Upper Bound** | Astronomical supply creates decimal manipulation | ≤ 1 quadrillion |

---

## Check 1 - Freeze Authority

**Status if set:** 🚨 `DANGEROUS`

### Attack Mechanics

```
1. Deployer deploys token with freeze_authority = <deployer_key>
2. Sniper bot detects new liquidity add (mempool monitoring)
3. Sniper executes a large buy at open
4. Deployer calls freeze_account on all other buyer accounts
5. Only the sniper (colluding with deployer) can sell
6. Deployer and sniper share the exit liquidity
7. All other holders are permanently frozen - unable to sell
```

This is the **primary sniper-bot vector**. It combines a privileged on-chain key with mempool intelligence to trap retail buyers at launch.

**Mitigation**: ARC Forge verifies `freeze_authority = None` from the live on-chain mint account. This is an irreversible on-chain decision; once renounced, no account can ever be frozen.

---

## Check 2 - Mint Authority

**Status if set:** ⚠️ `WARNING`

### Attack Mechanics

```
1. Deployer retains mint_authority after launch
2. After retail buyers accumulate tokens, deployer mints 10× the original supply to self
3. Each existing holder's share is diluted by 10×
4. Deployer dumps the freshly minted tokens into the AMM pool
5. Price collapses; original holders cannot exit at a profit
```

This is the **post-launch inflation vector**. It can be executed silently - there is no on-chain event that alerts existing holders until the price has already collapsed.

**Mitigation**: ARC Forge requires `mint_authority = None` (renounced at launch). Combined with check 5 (zero supply guard), this prevents all inflation attacks.

---

## Check 3 - Mint Initialized

**Status if not initialized:** 🚨 `DANGEROUS`

An SPL Token mint account that has not been properly initialised (`is_initialized = false`) is not a real token. Attempting to add liquidity to an uninitialised mint can result in loss of SOL.

ARC Forge blocks launch if the mint account's initialisation byte is `false`.

---

## Check 4 - Decimals Sanity

**Status if `decimals == 0` or `decimals > 18`:** 🚨 `DANGEROUS`  
**Status if `decimals` is 10–18:** ⚠️ `WARNING`  
**Safe range:** 6–9

### Attack Mechanics

```
1. Token deployed with decimals = 0 (or an unusually high value)
2. On DEX UI: 1 token appears to cost $0.000001 (looks like a "cheap" gem)
3. Users see the low price and buy in bulk
4. After accumulation, deployer exploits decimal representation to show $1/unit
5. Deployer sells at the inflated apparent price; buyers receive far less value
```

Standard Solana tokens use 6–9 decimals. ARC Forge flags `decimals == 0` or `decimals > 18` as dangerous, and 10–18 as a warning.

---

## Check 5 - Zero Supply Guard

**Status if `supply == 0` and `mint_authority` is set:** 🚨 `DANGEROUS`  
**Status if `supply == 0` and `mint_authority` is `None`:** ⚠️ `WARNING`

### Attack Mechanics

```
1. Token deployed with supply = 0 and mint_authority = <deployer>
2. Mint address is listed on aggregators (looks legitimate)
3. Deployer sets up an LP pool at an attractive price with minimal tokens
4. Public launch begins; buyers accumulate
5. Deployer mints a massive private allocation after the LP is established
6. Private allocation is immediately dumped into the AMM pool
7. Price collapses to near zero
```

The combination of `supply == 0` and an active `mint_authority` is a textbook stealth-mint honey-pot. ARC Forge treats this combination as a critical block.

---

## Check 6 - Supply Upper Bound

**Status if adjusted supply > 1,000,000,000,000,000 (1 quadrillion tokens):** ⚠️ `WARNING`

Astronomical token supplies create opportunities for decimal-display manipulation across different wallets and aggregators. A supply of 1 × 10²⁴ displayed in a wallet that rounds the decimal display can make a $0.000001 token appear far more valuable.

ARC Forge issues a **warning** (not a block) for supplies exceeding 1 quadrillion adjusted units. The launch team should verify intended tokenomics before proceeding.

---

## Risk Score Calculation

Each check result contributes to the overall `risk_score` (0 = safest, 100 = maximum danger):

| Check result | Points |
|---|---|
| `Dangerous` | +30 |
| `Warning` | +10 |
| `Safe` | 0 |

The score is capped at 100. With six checks, the theoretical maximum before capping is `6 × 30 = 180`.

The risk score feeds directly into the **Launch Readiness Score** (see [[DeFi-Mathematics]]):

```
readiness = 100 − (risk_score × 0.7) − depth_deduction − lp_deduction
```

A `risk_score` of 30 (one dangerous check) contributes a 21-point deduction to readiness. Two dangerous checks (60 pts) → 42-point deduction, which alone drops readiness below the 80-point VALIDATED threshold.

---

## Overall Status Mapping

The `overall_status` field in `ValidationReport` is derived from the risk score:

| `risk_score` | `overall_status` |
|---|---|
| 0 | `Safe` ✅ |
| 1–20 | `Warning` ⚠️ |
| > 20 | `Dangerous` 🚨 |

---

## Output Statuses

| Status | Symbol | Meaning |
|--------|--------|---------|
| `Safe` | ✅ | No risk detected |
| `Warning` | ⚠️ | Potential risk; review before launch |
| `Dangerous` | 🚨 | Critical risk; ARC Forge blocks launch |

---

## Adding a New Check

See [[Contributing]] for the step-by-step guide to adding a new validation check to `src/validator/token_validator.rs`.
