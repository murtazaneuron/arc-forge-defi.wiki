# DeFi Mathematics

Mathematical foundations for the `DeepLiquidityProtocol` and `TokenValidator` implementations in ARC Forge.

---

## 1. Constant-Product AMM (x · y = k)

Raydium and all Uniswap-style AMMs hold two token reserves `x` (token) and `y` (quote, e.g. SOL) such that their product is a constant `k`:

```
x · y = k
```

### 1.1 Initial Pool State

Given:

| Symbol | Meaning |
|--------|---------|
| `S_sol` | SOL deposited into the LP pool |
| `P_sol` | SOL price in USD (constant: `165.0`) |
| `T_pool` | tokens deposited (= `total_supply × allocation_pct / 100`) |
| `T_total` | total token supply (adjusted for decimals) |

Initial state:

```
y₀ = S_sol × P_sol          (USD value of the SOL side)
x₀ = T_pool / 10^decimals   (token side, decimal-adjusted)
k  = x₀ · y₀
```

Initial price per token:

```
P₀ = y₀ / x₀  =  (S_sol × P_sol) / T_pool_adjusted
```

Estimated fully-diluted market cap at launch:

```
MCap = P₀ × T_total
```

### 1.2 Price Impact

For a buy of `Δy` USD into the pool, the constant-product formula gives the fraction of the pool's value displaced:

```
price_impact (%) = Δy / (pool_value + Δy) × 100
```

where `pool_value = y₀ × 2` (both sides of the symmetric pool at initialisation).

This is an **upper bound** on real-world impact; concentrated liquidity pools (CLMM) achieve better capital efficiency within a price range.

### 1.3 Worked Examples

**10 SOL pool** (`P_sol = $165`):

```
pool_value_usd = 10 × 165 × 2 = $3,300

$1,000 buy impact  = 1,000 / (3,300 + 1,000)    × 100 = 23.3%
$10,000 buy impact = 10,000 / (3,300 + 10,000)   × 100 = 75.2%
```

At 10 SOL the pool is easily manipulated by a modest buy order.

**50 SOL pool**:

```
pool_value_usd = 50 × 165 × 2 = $16,500

$1,000 buy impact  = 1,000 / 17,500 × 100 = 5.7%
$10,000 buy impact = 10,000 / 26,500 × 100 = 37.7%
```

This quantitative difference is the basis for the depth-score thresholds below.

---

## 2. Liquidity Depth Score

The depth score `D ∈ [0, 100]` is a monotonically increasing step function of `S_sol`:

| SOL range | Score | Rationale |
|-----------|-------|-----------|
| `< 1 SOL` | 15 | Trivially manipulable; $1K buy causes >30% impact |
| `1–5 SOL` | 40 | Small project; susceptible to moderate buys |
| `5–20 SOL` | 60 | Acceptable floor; $1K buy ≈ 6–15% impact |
| `20–100 SOL` | 80 | Solid depth; aligns with successful Raydium launches |
| `≥ 100 SOL` | 95 | Institutional depth; $10K buy < 6% impact |

Score 60+ combined with LP burn produces the **DIAMOND** anti-rug rating.

---

## 3. Anti-Rug Rating

The rating encodes both the depth score and LP token disposition:

```
if burn_lp AND depth ≥ 60   →  ⭐⭐⭐⭐⭐  DIAMOND
if burn_lp AND depth  < 60   →  ⭐⭐⭐⭐   GOLD
if lock ≥ 180d AND depth ≥ 60  →  ⭐⭐⭐  SILVER
if lock ≥ 30d                →  ⭐⭐    BRONZE
else                          →  ⭐     RISKY
```

### Rating Descriptions

| Rating | Condition | Security Guarantee |
|--------|-----------|-------------------|
| ⭐⭐⭐⭐⭐ DIAMOND | LP burned + ≥ 20 SOL | Permanent, deep - mathematically rug-proof |
| ⭐⭐⭐⭐ GOLD | LP burned, shallow | Permanent but price is easy to manipulate |
| ⭐⭐⭐ SILVER | 180+ day lock + deep | Good, but lock expires |
| ⭐⭐ BRONZE | 30+ day lock | Moderate risk after lock expiry |
| ⭐ RISKY | No burn, no lock | ARC Forge will not proceed |

**Burning LP tokens is strictly stronger than locking them.** A burned LP position is provably irremovable from the AMM pool forever. A locked position can be unlocked when the timelock expires.

---

## 4. Launch Readiness Score

The readiness score `R ∈ [0, 100]` aggregates validation risk and liquidity quality:

```
R = 100
  − (risk_score × 0.7)       # validation: max deduction 70
  − depth_deduction           # liquidity depth: 0 | 5 | 15 | 25
  − lp_deduction              # 20 if no burn and lock < 30 days
  clamped to [0, 100]
```

### Depth Deduction

| Depth score | Deduction |
|-------------|-----------|
| ≥ 80 | 0 |
| 60–79 | 5 |
| 40–59 | 15 |
| < 40 | 25 |

### Readiness Interpretation

| `R` | Status | Interpretation |
|-----|--------|----------------|
| ≥ 80 | `VALIDATED` | Clear for launch |
| 60–79 | Marginal | Address liquidity or validation issues |
| < 60 | `BLOCKED` | Critical issues must be resolved |

---

## 5. Constant-Product vs. CLMM

| Pool type | Formula | Capital efficiency |
|-----------|---------|-------------------|
| Full-range AMM | `x · y = k` over `[0, ∞)` | Low - liquidity spread across all prices |
| CLMM (Raydium v3) | `x · y = k` over `[P_lower, P_upper]` | High - all liquidity within the configured range |

ARC Forge models the **full-range AMM** as a conservative lower bound. Real Raydium v3 concentrated positions will produce lower price impact within their configured range, meaning ARC Forge impact estimates are **worst-case conservative** - a safer default for launch planning.

---

## References

- [Uniswap v2 whitepaper](https://uniswap.org/whitepaper.pdf) - original constant-product AMM derivation
- [Raydium CLMM documentation](https://docs.raydium.io/raydium/liquidity-providers/providing-concentrated-liquidity-clmm) - CLMM mechanics
- [SPL Token program source](https://github.com/solana-labs/solana-program-library/blob/master/token/program/src/state.rs) - mint account byte layout
- [Solana JSON-RPC API](https://docs.solana.com/api/http) - on-chain data access
