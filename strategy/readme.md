**Summary**\
essentially we will be doing *buy low, sell high* or different similar ideas\
This means we will look for relative value and breaches of that.\

Our process should be.
1. Data intake
2. Regime detection (which regime states are we using now in the files?)
  A. Volatility state [high/medium/low/..., likelihood of next state 5,10,15,30,60,120,...]
  B. Volume state [high/medium/low, ...]
  C. Spread state [high/medium/low, ..., leading to exceptional outcome]
  D. Trend state [slope coeff, acc coeff, ...]
4. Take into account chances of adverse scenarios
5. Triggers and corrections.
  A. Bx triggers, correct for cancellations
  B. Lx triggers, correct for cancellations
6. Inventory, positioning, quote sizes
7. Order management





| Configuration | SR | Total return | CAGR | DD | Trades | Win rate | Mean net bp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1. Ladder 2/3/4σ · Kelly pool | 3.94 | +482.82% | 37.78% | -5.34% | 1,877 | 88.07% | 45.57 |
| 2. Ladder 2/3σ · fixed sleeves | 1.94 | +35.99% | 5.74% | -8.94% | 3,925 | 84.46% | 33.19 |
| 3. B1 · volatility pause | 1.69 | +41.47% | 6.50% | -8.79% | 5,045 | 80.42% | 12.39 |
| 4. B1 · all filters pass, pool | 2.44 | +79.34% | 11.19% | -3.23% | 1,170 | 75.30% | 57.25 |
| 5. B0 · volatility pause | 2.21 | +153.95% | 18.43% | -14.78% | 9,706 | 80.13% | 16.17 |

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

**Entry:** running buy at current price - k * Sigma \
**Exit:** running sell at current fill price + k * Sigma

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

## AI

### AIML1 - positive return indicator
AI system trained only on features and detection of likelihood of next 5, 10, 20, 30 returns being positive

### AIML2 - buy indicator
AI system trained only on reward for right buy

### AIML3 - negative return indicator
AI system trained only on features and detection of likelihood of next 5, 10, 20, 30 returns being negative

### AIML4 - sell indicator
AI system trained only on reward for right sell


