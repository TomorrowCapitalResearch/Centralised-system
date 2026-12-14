# TMRW CAP · Strategy register

**14 December 2026 · Historical simulations · Paper testing**

The **2/3/4σ wick ladder** led the 22-coin study on risk-adjusted return. Its pooled, state-sized version earned **+66.38%** with a **3.60 Sharpe** from 2025 onward. The same bids at a fixed 20% base size earned **+74.78%** with a **3.32 Sharpe**. The case for the sizing model rests on lower measured risk. That advantage needs an intraday check.

For the first execution test, start with **B0**. Its bid depends only on the trailing low. Recalculating every minute and leaving the order alone when the price stayed the same preserved all 16 original BTC fills. Five-minute expiry more than doubled the number of trades and increased drawdown in the BTC replay.

## Five configurations to retest

The five highest 2025+ Sharpe ratios among strategies profitable in both periods all belong to wick ladders. The shortlist keeps two of those and adds B1 and B0 to test simpler order management and drawdown controls. All five shortlisted configurations were profitable in both periods and appear in descending order of 2025+ Sharpe. Run overlapping variants as paper comparisons to avoid doubling exposure.

**Pre** covers 22 April 2021 through 31 December 2024. **2025+** starts 1 January 2025. Price data run through 24 October 2026. Pools stop at the last candidate exit, including 22 October for the 22-coin ladder. **SR** is annualised daily Sharpe. **DD** is maximum drawdown. Returns are cumulative after modelled costs. The original passive runs assumed 7.5 bp maker and 10 bp taker fees. The separate BTC replay below applies Revolut X fee assumptions.

| Rank and configuration | Pre SR | Pre return | 2025+ SR | 2025+ return | 2025+ DD |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1. Ladder 2/3/4σ · Kelly pool | 4.09 | +249.20% | **3.60** | +66.38% | -3.28% |
| 2. Ladder 2/3σ · fixed sleeves | 1.55 | +19.33% | **3.01** | +13.97% | -2.98% |
| 3. B1 · volatility pause | 1.46 | +25.10% | **2.64** | +13.09% | -1.98% |
| 4. B1 · all filters pass, pool | 2.68 | +65.31% | **2.08** | +8.49% | -1.60% |
| 5. B0 · volatility pause | 2.39 | +115.14% | **1.84** | +18.04% | -3.87% |

### Full backtest

| Configuration | SR | Total return | CAGR | DD | Trades | Win rate | Mean net bp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1. Ladder 2/3/4σ · Kelly pool | 3.94 | +482.82% | 37.78% | -5.34% | 1,877 | 88.07% | 45.57 |
| 2. Ladder 2/3σ · fixed sleeves | 1.94 | +35.99% | 5.74% | -8.94% | 3,925 | 84.46% | 33.19 |
| 3. B1 · volatility pause | 1.69 | +41.47% | 6.50% | -8.79% | 5,045 | 80.42% | 12.39 |
| 4. B1 · all filters pass, pool | 2.44 | +79.34% | 11.19% | -3.23% | 1,170 | 75.30% | 57.25 |
| 5. B0 · volatility pause | 2.21 | +153.95% | 18.43% | -14.78% | 9,706 | 80.13% | 16.17 |

**Drawdown caveat.** A sleeve gives each coin its own allocation and marks the 22-coin portfolio at market every 15 minutes. A pool allocates capital when a simulated trade fills and carries open positions at cost in daily equity. Both can miss sharp losses between observations. The pool also omits cash locked by unfilled bids. Its reported DD understates the risk that needs testing before deployment. Pool CAGR uses the elapsed days between the first and last daily marks. Win rates and average basis points (bp) refer to completed trades, independent of trade size.

<details>
<summary>Top five by 2025+ Sharpe alone</summary>

All five use the same wick-reversal idea. This ranking covers the main 22-coin portfolio runs at the original fees, with positive returns in both periods. It excludes alternative fee and fill stress scenarios, legacy outputs and repeated controls.

| Configuration | Pre SR | Full SR | Full return | 2025+ SR | 2025+ return | 2025+ DD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2/3/4σ · Kelly pool, 20% base | 4.09 | 3.94 | +482.82% | 3.60 | +66.38% | -3.28% |
| 2/3/4σ · fixed pool, 20% base | 3.35 | 3.35 | +530.11% | 3.32 | +74.78% | -5.84% |
| 2/3σ · equal sleeves | 1.55 | 1.94 | +35.99% | 3.01 | +13.97% | -2.98% |
| 2/3/4σ · pool capped at 1/22 per coin | 2.54 | 2.64 | +75.29% | 2.91 | +19.56% | -1.99% |
| 2/3/4σ · equal sleeves | 1.68 | 2.03 | +28.69% | 2.83 | +11.33% | -1.72% |

The equal-sleeve run splits each coin’s capital between layers. The 1/22 pool control can commit a coin’s entire allowance to the first filled layer. The two versions have different exposure and valuation rules.

</details>

## Trading rules and first corrections

Let `L` be the lowest low of the **previous 120 completed one-minute bars**, `F` the fill price and `σ` the square root of the exponentially weighted mean squared one-minute log return, scaled by √60. The half-life is 240 minutes. Volatility-based sell targets use the volatility fixed for that bid. The engine starts checking sells on the next bar and exits any remaining lot after 240 minutes. The time allowed to fill a bid is a separate setting.

| ID | Entry and exit | First change to test |
| --- | --- | --- |
| 1 | Bid at `L × exp(−kσ)` for k = 2, 3, 4. Each fill targets `F × exp(σ)`. Joint Kelly score, 20% base lot. | Reserve cash for working orders. Reprice take-profits at their limits, delay acknowledgement and compare with the fixed-size pool. |
| 2 | Same rule at k = 2 and 3. Half of each coin’s sleeve per layer. | Test the two bids first. Compare incremental profit from the 4σ bid against its extra orders and reserved cash. |
| 3 | B1 bids at `L × exp(−1.5σ)` and targets `F × exp(σ)`. Fixed sleeves with a volatility pause. | Review each minute. Test a 5 bp price-change threshold and withdraw the bid immediately when the pause activates. |
| 4 | Same B1 bid with a wider target of `F × exp(1.5σ)`. The pool uses a 5% base lot and multiplies the state scores. | Apply each filter before posting. Record declined signals in a shadow book. Compare with ID 3 at matched exposure. |
| 5 | B0 bids at `0.99 × L` and targets `1.01 × F`. Fixed sleeves with a volatility pause. | Keep an unchanged bid. Test the pause against plain B0 and count losses, withdrawals and missed fills separately. |

The **volatility pause** blocks new bids when the last hour’s deseasonalised realised volatility exceeds twice its seven-day level. It leaves filled positions under their existing exit rules. Compared with plain B0, the pause cut 2025+ DD from **−18.72% to −3.87%** and return from **+23.38% to +18.04%**. B1 DD fell from **−10.69% to −1.98%**, with return falling from **+17.89% to +13.09%**. The full-period B0 win rate edged down from 80.59% to 80.13%. The evidence favours this filter for reducing drawdown. Its effect on losing-trade frequency is weaker.

The **learned pool** uses prior closed candidate trades to update size daily. Inputs include volatility level and trend, direction, stress, volume, activity, time segment and coin. ID 1 estimates joint effects with ridge regression. ID 4 allows a zero score on any input to block a trade. The Kelly score uses estimated mean divided by variance. The model caps the multiplier at 2, each coin at 25% of portfolio value and total gross exposure at 100%. These are historical test assumptions. A 20% base lot is particularly sensitive to simultaneous fills.


**Summary**\
essentially we will be doing *buy low, sell high* or different similar ideas\
This means we will look for relative value and breaches of that.\

Our process should be.
1. Favourable regimes
2. Take into account chances of adverse scenarios
3. Inventory, positioning, quote sizes
4. Triggers and corrections.

### BH - baseline benchmark
**Entry:** Buy at any time \
**Exit:** Don't sell, just hold 

### B0 - fixed thresholds

**Entry:** running buy at `0.99 × L`, where L is lowest low in a window \
**Exit:** running sell at current fill price + 1%

**Inventory**\

**Position sizes**\

**quote sizes**\

**Emergency-Exit-mechanisms**

### B1 - sigma thresholds

**Entry:** running buy at current price - 1% \
**Exit:** running sell at current fill price + 1%

**Inventory**\

**Position sizes**\

**quote sizes**\

**Emergency-Exit-mechanisms**

### L0 - Unprofitable
**Entry:** running buy at current price - 1% \
**Exit:** running sell at current fill price + 1%

**Inventory**\

**Position sizes**\

**quote sizes**\

**Emergency-Exit-mechanisms**

### L1 - fixed thresholds - unprofitable

**Entry:** running buy at current price - 1% \
**Exit:** running sell at current fill price + 1%

**Inventory**\

**Position sizes**\

**quote sizes**\

**Emergency-Exit-mechanisms**

### L2 - sigma thresholds

**Entry:** running buy at `L × exp(−kσ)` for k = 2, 3, 4, where L is lowest low in a window \
**Exit:** running sell at current fill Each fill targets `F × exp(σ)`


**Inventory**\
Joint Kelly score, 20% base lot.


**Position sizes**\

**quote sizes**\

**Emergency-Exit-mechanisms**






## Revolut X order management

Treat **800 cancellations per rolling 24 hours** as one internal limit shared by every symbol and strategy. Charge one cancellation action for every explicit cancellation or native replacement. A replacement counts once internally because it retires an order. Track new placements separately.

| REST operation | Published limit checked 14 December 2026 | Implementation |
| --- | --- | --- |
| [Place](https://developer.revolut.com/docs/api/revolut-x-crypto-exchange/operations/place-order.md) | 10/s and 1,000/day on the main account. The daily limit exempts sub-accounts. | Count entry, take-profit and market exit requests. Leave room for exits. |
| [Cancel by ID](https://developer.revolut.com/docs/api/revolut-x-crypto-exchange/operations/cancel-order.md) | 100/s and 1,000/min | Count each cancellation against the internal 800. The reference lists no daily cancellation allowance. |
| [Replace](https://developer.revolut.com/docs/api/revolut-x-crypto-exchange/operations/replace-order.md) | 10/s. Exempt from the daily placement limit. | Use an atomic replacement for a changed quote. Persist the new venue order ID and reuse the same client ID for retries of that replacement. |

Use a good-till-cancelled limit with `post_only` for resting bids. The REST options are `gtc` and `ioc`. Implement five-minute expiry in the client. A post-only order can be rejected if it would take liquidity. Reconcile any rejection, partial fill or late fill before sending another order. See [Revolut X order instructions](https://developer.revolut.com/docs/api/revolut-x-crypto-exchange#place-order) and [failed orders](https://help.revolut.com/help/wealth/cryptocurrencies/crypto-exchange/why-am-i-not-able-to-create-an-order/).

### Why a five-minute expiry changes B0

One continuously unfilled bid cancelled and reposted every five minutes uses **288 cancellations/day**. Two use 576, three use **864**, and 22 use 6,336. These counts exclude early withdrawals, exit cancellations and retries. For three simultaneous layers on just one symbol, a five-minute timer already exceeds 800.

A falling market can set a new two-hour low while the old bid rests. For example, a low of 100 produces a bid at 99. If the low moves to 99.40, the recalculated bid falls to 98.406. A subsequent trade at 98.90 can fill the old bid while the updated bid remains untouched.

### BTC replay with Revolut X fee assumptions

A separate replay used **638 complete UTC days** of BTC/USDT minute bars from 1 January 2025 to 30 September 2026. It used [UK baseline fees](https://www.revolut.com/en-GB/legal/exchangingcryptocurrenciespersonalfees/) of 0 bp maker and 9 bp taker, plus an assumed 2 bp of slippage on time exits. A fill needs 1 bp of trade-through. Entries and take-profits execute at their limits without favourable opening gaps. Each strategy runs separately. This tests the order rules on a BTC proxy. Actual Revolut X depth, queue position, latency, price increments and partial fills remain unobserved.

**Plain B0** isolates order lifetime from the volatility filter. Actions count cancellations plus replacements, including cancelled targets. A stale fill means the old bid filled on a bar that would not have crossed the freshly calculated bid. A stale fill can still make money.

| Policy | Actions/day | Peak/day | Fills | Stale | Win | Return | SR | DD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Cancel and repost every minute | 1,437.3 | 1,441 | 16 | 0 | 75.0% | +6.80% | 1.20 | -7.42% |
| Review every minute, replace on change | 133.9 | 210 | 16 | 0 | 75.0% | +6.80% | 1.20 | -7.42% |
| Cancel and repost every 5 min | 286.0 | 289 | 50 | 37 | 62.0% | +3.05% | 0.27 | -18.88% |
| Review every 5 min, replace on change | 64.2 | 95 | 50 | 37 | 62.0% | +3.05% | 0.27 | -18.88% |
| Review every minute, replace at 5 bp | 54.9 | 125 | 17 | 1 | 76.5% | +7.89% | 1.34 | -7.44% |

**For B0, keep the per-minute calculation and skip unchanged orders.** This cut actions by 90.7% versus unconditional one-minute reposting, with identical simulated trade outcomes. Five-minute expiry produced 37 stale fills out of 50. The number of losing trades rose from 4 to 19. The 5 bp variation produced just one more trade than change-only. Sixteen reference trades give little evidence about future returns.

With the original 7.5/10 bp maker/taker costs and bar-open price improvement, B0 returned +5.11% on change-only and −2.55% on five-minute expiry. The fee and fill conventions matter. The rule comparison kept the same direction in both runs.

<details>
<summary>Volatility and ladder order policies on the same BTC sample</summary>

| Policy | Actions/day | Peak/day | Fills | Stale | Win | Return | SR | DD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| B0 with pause · 5 min expiry | 280.3 | 289 | 37 | 28 | 64.9% | +1.58% | 0.18 | -10.16% |
| B0 with pause · 5 bp change | 53.8 | 127 | 10 | 1 | 60.0% | +0.63% | 0.16 | -5.72% |
| B1 with pause · 5 min expiry | 278.3 | 289 | 125 | 80 | 70.4% | -18.18% | -1.32 | -21.66% |
| B1 with pause · 5 bp change | 60.8 | 154 | 46 | 2 | 80.4% | -0.55% | -0.05 | -6.02% |
| Ladder 2/3σ · 5 min expiry | 574.1 | 578 | 84 | 57 | 78.6% | +3.20% | 0.47 | -3.74% |
| Ladder 2/3σ · 5 bp change | 140.4 | 371 | 32 | 3 | 84.4% | +2.08% | 0.51 | -2.87% |
| Ladder 2/3/4σ · 5 min expiry | 861.9 | 867 | 92 | 65 | 79.3% | +1.87% | 0.36 | -3.45% |
| Ladder 2/3/4σ · 5 bp change | 222.3 | 604 | 32 | 3 | 84.4% | +1.39% | 0.51 | -1.93% |

The three-layer five-minute policy exceeded 800 actions on **633 of 638 days**. For volatility-based orders a 5 bp threshold reduced repricing substantially. It also changed the fills. These ladder replays split BTC capital into independent layers. They exclude the 22-coin pool allocator.

</details>

### Pace the whole account

1. Give every working bid a stable symbol, rule and layer key. Skip identical price and size after rounding to venue increments. Send a replacement only if the signal remains valid. Remove stale or disallowed bids promptly.
2. For the paper test, allow 640 new bids or replacements per rolling 24 hours. Refill at one decision per 135 seconds and cap the available balance at 24. Even with a full balance, this admits at most 29 routine actions in 800 seconds. Keep a separate hard ceiling of 800 cancellation actions. Reserve capacity for outstanding bids, exits and partial fills before admitting another quote. A 24-decision allowance still requires endpoint-specific rate limiting.
3. If capacity runs out, suspend new entries. Use reserved capacity to withdraw invalid orders and manage existing positions. Persist counts, pending requests and venue IDs across restarts. Reconcile against the exchange after reconnecting.
4. Track cancellations per fill, fresh and stale fills, losing trades, net bp per fill, 1/5/30-minute markouts, missed fills and peak intraday exposure. Separate unfilled order churn from losses after a fill.

**Four simultaneous BTC bids.** The test combined plain B0 on price change, B1 with the pause, and the 2σ and 3σ ladder. The B1 and both ladder bids used a 5 bp change threshold. The same four bids on a five-minute cancel/repost schedule averaged 1,138 cancellation actions per day and exceeded 800 on all 638 UTC days. The table compares different burst allowances with the same change-based rules. A match requires the same minute and layer as the unpaced simulation.

| Burst allowance | Peak actions / 24 h | Peak new orders / 24 h | Matched out of 94 | Missed | Additional |
| --- | ---: | ---: | ---: | ---: | ---: |
| 4 | 447 | 215 | 58 | 36 | 1 |
| 12 | 519 | 156 | 85 | 9 | 1 |
| 24 | 610 | 108 | 92 | 2 | 0 |

The 24-decision version matched **92 of 94** fills, with a maximum of **610 cancellation actions** and **108 placements** in rolling 24-hour windows. Across 638 days it sent 9,961 simulated cancellations and 191,826 native replacements, averaging 15.6 and 300.7 per day respectively. This is a message-capacity test with immediate acknowledgements. It does not measure combined portfolio profit or establish multi-coin capacity. Freeze the settings before the next forward test.

## What could change the ranking

- **Next-bar exits.** In the selected 22-coin ladder before 2025, 813 of 1,288 lots exited one bar after entry. They earned 273,508 in simulated account units. The remaining 475 lost 24,312. In the separate 20-coin 2025+ pool, 237 of 436 next-bar exits earned 147,335 and the remainder lost 17,892. A five-minute order lifetime should never delay take-profit submission after a fill.
- **Price improvement.** In the 20-coin ladder, repricing successful exits exactly at the target and refitting the walk-forward allocator reduced 2025+ return from +39.28% to +26.85% and SR from 2.57 to 2.19. This sensitivity keeps the original candidate entries and exit times. It cannot establish whether those orders would actually fill.
- **Intraday risk.** One accepted AVAX trade on 10 October 2025 in the 20-coin pool recorded a low 63.60% below entry and closed up 1.87%. This is an individual lot’s bar-based adverse excursion. The pool’s maximum drawdown on daily marks was 2.63%. Verify the underlying prints and mark all open exposure at executable prices before relying on the published DD.
- **Selection.** The notebook compared 40 pool variants per family using pre-2025 data. The shortlist also considers 2025+, so that period is now a validation sample. Keep an untouched forward period for the revised execution rules. The saved deflated Sharpe statistics cover their own trial sets only.

## Other backtests

The following tables preserve distinct capital models, cost schedules and universes. Expand each section for results.

<details>
<summary>22 coins · Passive entries and alternative sizing</summary>

| Configuration | Pre SR | Full SR | Full return | 2025+ SR | 2025+ return | 2025+ DD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| B0 -1% · fixed | 2.08 | 1.92 | +194.44% | 1.53 | +23.38% | -18.72% |
| B0 -1% · volatility | 1.37 | 1.19 | +71.16% | 0.73 | +8.47% | -19.16% |
| B0 -1% · complete | 1.49 | 1.11 | +28.79% | 0.06 | +0.24% | -11.84% |
| B1 k-sigma · fixed | 1.33 | 1.54 | +61.07% | 2.46 | +17.89% | -10.69% |
| B1 k-sigma · volatility | 0.95 | 1.04 | +30.91% | 1.48 | +8.60% | -10.67% |
| B1 k-sigma · complete | 1.72 | 1.49 | +19.20% | 0.87 | +2.48% | -6.12% |
| wick ladder · fixed | 0.62 | 0.61 | +15.43% | 0.61 | +3.36% | -8.80% |
| wick ladder · volatility | 0.20 | 0.16 | +2.93% | 0.01 | +0.02% | -8.45% |
| wick ladder · complete | 1.09 | 0.69 | +6.27% | -0.40 | -0.96% | -4.38% |
| passive MM · fixed | -5.03 | -5.54 | -98.53% | -6.63 | -80.21% | -80.33% |
| passive MM · volatility | -4.79 | -5.59 | -96.72% | -7.33 | -75.93% | -76.06% |
| passive MM · complete | -4.48 | -5.12 | -80.96% | -6.65 | -47.89% | -47.99% |

The original 1/2/3σ ladder’s fixed-size layers averaged −4.29, +27.27 and +50.77 net bp per lot respectively. The 1σ layer accounted for 13,124 of 17,049 fills. Removing it addresses both poor trade quality and unnecessary quoting. Volatility sizing scales exposure by daily volatility. Complete sizing adds trend, direction and stress, with a forced exit during expanding volatility in a storm. The passive market maker bids below the previous low with a volume-adjusted offset and updates its ask from the previous close.

</details>

<details>
<summary>22 coins · Selected pools, per-coin filters and fee tests</summary>

| Configuration | Pre SR | Full SR | Full return | 2025+ SR | 2025+ return | 2025+ DD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| B0 +1.25% · win-rate pool, 5% | 3.66 | 3.03 | +365.57% | 1.41 | +20.48% | -7.05% |
| B0 +1.25% · plain pool, 5% | 1.24 | 1.06 | +94.16% | 0.60 | +10.16% | -9.46% |
| B1 +1.5σ · all filters, pool 5% | 2.68 | 2.44 | +79.34% | 2.08 | +8.49% | -1.60% |
| B1 +1.5σ · plain pool, 5% | 1.34 | 1.05 | +53.22% | 0.34 | +3.75% | -6.08% |
| Ladder 2/3/4σ · Kelly pool, 20% | 4.09 | 3.94 | +482.82% | 3.60 | +66.38% | -3.28% |
| Ladder 2/3/4σ · plain pool, 20% | 3.35 | 3.35 | +530.11% | 3.32 | +74.78% | -5.84% |
| B0 +1.25% · graded sleeves | 3.22 | 2.75 | +70.77% | 1.42 | +5.11% | -1.89% |
| B1 +1.5σ · graded sleeves | 2.67 | 2.38 | +36.90% | 1.80 | +3.98% | -1.61% |
| Ladder 2/3/4σ · graded sleeves | 2.99 | 2.70 | +13.20% | 2.15 | +3.45% | -0.64% |
| Plain B0 · zero maker fee | 3.45 | 3.19 | +597.77% | 2.59 | +46.66% | -17.83% |
| Original ladder · zero maker fee | 1.87 | 1.95 | +61.90% | 2.43 | +14.21% | -8.34% |
| Passive MM · zero maker fee | -0.31 | -0.53 | -38.16% | -1.06 | -23.60% | -31.46% |

B0’s learned pool had a 3.03 full-period SR and +365.57% total return, but SR fell from 3.66 to 1.41. The zero-maker scenarios retain the original taker cost. The original ladder here uses 1/2/3σ. The B0 combined fill-volume exit rule earned +197.6% in 2025+ after losing about 58% before 2025, so it failed the two-period screen.

**2025+ Sharpe under execution stress** for the graded per-coin finalists only. The pooled versions still need their own equivalent test.

| Graded sleeve | Base | Through 3 bp | Through 5 bp | Maker 10 bp | Maker 10 bp and through 3 bp |
| --- | ---: | ---: | ---: | ---: | ---: |
| B0 +1.25% | 1.42 | 1.61 | 0.87 | 1.29 | 0.64 |
| B1 +1.5σ | 1.80 | 1.61 | 1.28 | 1.42 | 1.13 |
| Ladder 2/3/4σ | 2.15 | 2.04 | 1.99 | 1.88 | 1.78 |

</details>

<details>
<summary>20 coins · Relative value and cross-asset filters</summary>

| Configuration | Pre SR | Full SR | Full return | 2025+ SR | 2025+ return | 2025+ DD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| BTC lag · sleeves | 0.59 | 0.37 | +5.25% | -0.44 | -1.22% | -3.59% |
| BTC lag · pool | 0.77 | 0.51 | +20.91% | -0.30 | -2.84% | -10.74% |
| Peer dip · sleeves | 0.27 | 0.21 | +4.56% | -0.01 | ≈0.00% | -4.71% |
| Peer dip · pool | 0.69 | 0.25 | +10.28% | -0.33 | -7.20% | -13.60% |
| BTC + peers · sleeves | 1.64 | 0.92 | +37.53% | 0.77 | +14.62% | -2.71% |
| BTC + peers · pool | 2.03 | 1.29 | +159.44% | 1.07 | +47.33% | -3.84% |
| B0 · pause on peer falls | 2.85 | 2.06 | +45.07% | -0.44 | -1.71% | -3.00% |
| B0 · cross-asset pool | 2.96 | 2.20 | +737.32% | -0.09 | -3.54% | -16.65% |
| Ladder 2/3/4σ · gap sizing | 1.71 | 1.76 | +16.26% | 1.86 | +4.96% | -0.96% |
| Ladder 2/3/4σ · state, time and coin pool | 3.55 | 3.26 | +355.43% | 2.57 | +39.28% | -2.63% |

BTC lag buys a coin lagging a BTC move. Peer dip buys a coin that fell relative to its peers. BTC + peers uses a four-hour combined reference with a 4σ entry and a 1σ convergence exit. The BTC + peers pool’s 10 October 2025 entries contributed 87.9% of 2025+ net P&L. Recheck results excluding that event and limiting depth. The 20-coin ladder uses a different sizing model and excludes AURORA and CRO.

</details>

<details>
<summary>Six coins · Trend, market making and passive controls</summary>

| Configuration | Pre SR | Full SR | Full return | 2025+ SR | 2025+ return | 2025+ DD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| B0 · win-rate sleeves | 3.28 | 2.86 | +92.32% | 1.76 | +7.47% | -2.57% |
| B1 · win-rate sleeves | 0.67 | 0.64 | +12.35% | 0.60 | +2.49% | -10.67% |
| Ladder 1/2/3σ · win-rate sleeves | 0.76 | 0.37 | +2.91% | -0.73 | -1.47% | -2.44% |
| Ladder 2/3/4σ · complete sleeves | 1.84 | 1.55 | +7.15% | 1.02 | +1.60% | -1.94% |
| Original MM · win-rate sleeves | 0.19 | 0.16 | +2.65% | — | 0.00% | 0.00% |
| Original MM · fixed | -4.40 | -4.81 | -99.02% | -5.77 | -81.59% | -81.68% |
| MM2 · win-rate sleeves | -1.49 | -1.25 | -6.60% | -0.56 | -0.29% | -0.65% |
| TR0 · jump long, avoid storms | -9.49 | -9.83 | -98.57% | -10.51 | -76.98% | -76.98% |
| TR1 · jump short, avoid storms | -9.14 | -9.95 | -99.61% | -12.63 | -83.66% | -83.67% |
| TR2 · reversal and breakout | -0.41 | -0.34 | -1.20% | — | 0.00% | 0.00% |

TR0 and TR1 follow aligned 5-, 10- and 20-minute slope and momentum shocks. TR2 trades turns and breakouts with volume confirmation. MM2 uses a two-hour low-based offset and a 0.5% stop. The selected original MM and TR2 rows recorded zero trades in 2025+, so their Sharpe is undefined. The separate directional model returned a 51.85% hit rate and 0.105 bp per call at one-bar delay in the holdout. Directional and continuation files report signal tests and cannot establish tradable portfolio returns.

</details>

<details>
<summary>Portfolio benchmarks and older strategy definitions</summary>

| Configuration | Pre SR | Full SR | Full return | 2025+ SR | 2025+ return | 2025+ DD |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Monthly · fixed | 0.48 | 0.29 | -27.11% | -0.21 | -43.46% | -69.87% |
| Monthly · ewma | 0.67 | 0.44 | +67.08% | -0.09 | -23.91% | -56.88% |
| Monthly · volatility | 0.58 | 0.41 | +45.76% | -0.04 | -20.25% | -57.46% |
| Monthly · complete | 0.53 | 0.46 | +68.91% | 0.26 | +6.95% | -31.40% |
| Monthly · volatility+volume | 0.58 | 0.41 | +52.24% | -0.04 | -17.76% | -55.10% |
| Monthly · complete+volume | 0.54 | 0.46 | +67.46% | 0.26 | +7.43% | -29.75% |
| Legacy fixed offset | 2.45 | 2.28 | +636.43% | 1.92 | +41.79% | -34.05% |
| Legacy volatility offset | 0.21 | 0.14 | +4.02% | -0.11 | -0.90% | -18.90% |
| Legacy ladder | 0.64 | 0.07 | +1.05% | -1.85 | -7.34% | -12.22% |
| Legacy activity quote | 0.04 | -0.60 | -36.40% | -2.34 | -35.70% | -38.24% |

The legacy files start earlier and use other exit rules. In particular, the old fixed-offset strategy switched to a volatility-based take-profit once volatility was available. Its result is separate from the current B0 fixed 1% target.

</details>

## Reproduction notes

The 22-coin inventory study starts with 100,000 simulated units and includes later histories for AURORA and CRO from other venues. The 20-coin cross-asset study omits those two. The six-coin trend study uses BTC, ETH, XRP, SOL, TRX and DOGE. Sharpe uses UTC daily percentage returns, a zero risk-free rate and √365 annualisation. Each archived period starts at its first equity mark. The separate BTC test includes its opening cash value in first-day returns. Annual growth uses 365.25 days.

The original passive model uses completed bars, one-minute quote updates, a 1 bp trade-through threshold, 7.5 bp maker fees on each passive side and 10 bp taker fees plus 2 bp slippage on timed exits. It grants the better of limit and bar open on passive fills. It models neither a queue nor cancellation traffic. In the new BTC replay, volatility and the target multiplier stay fixed until a bid is replaced. Risk pauses override timers.

| Evidence | Source files |
| --- | --- |
| Entry rules, costs and selection | `turbulence.py`, `run_config.json`, `turbulence_inventory.ipynb` |
| Baselines, risk filters and layers | `passive_*`, `stops_*`, `ladder_layers.csv`, `ladder_redesign_*`, `fill_rules_*`, `fee_sensitivity_*` |
| Pools, sizing and stress | `pool_one_look.csv`, `pool_lots_*.csv`, `pool_variants.csv`, `final_one_look.csv`, `finalist_stress.csv` |
| Other universes | `xa_final_one_look.csv`, `xa_*candidates_*.csv`, `trend_one_look.csv` and the cross-asset and trend notebooks |
| New order replay | `BTCUSDT_1m_20201001_20260930.parquet`, `replay_quotes.py` and `paper_budget.py` |
| Audit | `audit_pools.py` reproduced pre-2025 Sharpe, return and DD for the three 22-coin pools and 2025+ results for three 20-coin pools. The exported 22-coin lot files end in 2024, so 2025+ figures for those pools come from the summary tables. |

**Next validation.** Replay the target Revolut X pairs together with actual tick sizes, minimum order sizes, depth, fees and delayed acknowledgements. Reserve funds for pending orders and mark holdings intraday. Compare the same signals under unchanged-price, five-minute and price-threshold rules. Require a fresh forward sample with recorded order events before using the results to size live trades.
