
| Strategy | Sharpe | Max-Drawdown | Winrate |
| --- | --- | --- | --- |
| B0* | 2+ | ... | ... |
| B1* | 2+ | ... | ... |
| L0 | 0 | ... | ... |
| L1* | 2+ | ... | ... |
| L2: 2/3* | 2+ | ... | ... |
| L2: 2/3/4* | 2+ | ... | ... |
| MM | 0- | ... | ... |
| MM2 | 0- | ... | ... |
| MM3 | 0.5? | ... | ... |
| TR0 / TR1 | 0- | ... | ... |
| TR2 | 0- | ... | ... |
| SC1 | 2+ | ... | ... |
| SC2 | 2+ | ... | ... |
| JR | 2+ | ... | ... |
| gap trades | 0 | ... | ... |
| AIML12 | 0 | ... | ... |
| AIML34 | 0 | ... | ... |



# Strategy sheet: what the code does today

Written on 15 Dec 2026 from the code itself: `turbulence.py`, `trend.py`, `trendlab.py`, `crossasset.py`, `directional.py` and `continuation.py`, plus the notebooks and the run outputs in `strategies.zip`. Each rule below names the function it lives in. Where your sheet says something the code does not do, the entry says so. I have not invented anything to fill a gap.

`lab.sheet("B0")` (or `lab.sheet_table()`) writes the Entry / Exit / Inventory / Position size / Quote size / Emergency exit block for any strategy directly from its parameter values. If you change a parameter, that text changes with it.

---

## 0. Units and rules shared by every strategy

| Symbol | Meaning in the code |
| --- | --- |
| `H` | Highest high of the previous `lookback` = 120 completed 1-minute bars (`QuoteParams.lookback`). |
| `L` | lowest low of the previous `lookback` = 120 completed 1-minute bars (`QuoteParams.lookback`).  |
| `F` | fill price |
| `σ` (sigma60) | √(EWMA of squared 1-min log returns, 240-min half-life) × √60, from data up to the previous bar (`turbulence.quote_inputs`, `trend.sigma60`). A sigma-based take-profit uses the σ fixed at the fill. |
| Clock | Bars are labelled by their UTC open time. Orders for bar *t* use data up to *t−1*. Daily states become available at the end of the UTC day. |
| Limit fill | The price must trade **through** the limit by 1 bp (`through_bps`). A buy fills at min(limit, open) and a sell at max(limit, open), both at the maker fee. |
| Market / time-stop exit | At the bar's close, at the taker fee plus slippage. |
| Costs (`Config`) | Taker 10 bp, maker 7.5 bp, slippage 2 bp per side. These are **Binance** numbers. The older hypothesis package (`hyptests`) used maker 0 / taker 9 bp. Check both against Revolut X's current fee page before trusting a net result. |
| Selection / holdout | Choices were made on data before 2025-01-01. 2025 onward is the holdout, and it has now been looked at for the finalists. |

---

## 1. Your process, and where each step lives

| Step | In the code today | Status |
| --- | --- | --- |
| 1. Data intake | `turbulence.BarStore`, `load_asset`, `gap_summary`, `data_inventory`. `crossasset` adds perps, venues, funding and open interest. `lab.load()` / `lab.demo_market()` | done |
| 2. Regime detection | Daily: `turbulence.daily_states`. Per minute: pieces spread over four modules, now collected in `lab.minute_regimes()` | states exist. Transition probabilities, spread states and acceleration are **new in lab.py and untested** |
| 3. Adverse scenarios | `turbulence.state_forward_outcomes` (30 days, daily states). Each trade table has MAE, post-fill drift and underwater minutes. `lab.adverse()` gives forward return, worst low and P(drop ≥ x %) per minute regime | partial: no stress scenarios (gap down, exchange outage) are simulated |
| 4. Triggers and corrections | Hard stops: `RegimeStop`, `IntradayVolStop` (the "volatility pause"), `DropCooldown`, `FallCooldown`, `LeaderStop`, `PeerShockOverlay` | done. "Correct for cancellations" (order acknowledgement, cancel latency, missed fills) is **not modelled**: a re-posted bid is assumed live on the next bar |
| 5. Inventory, positions, quote sizes | Size policies, overlays, `StateGate`, `StateSizer`, `WinRateSizer`, `pool_backtest` | done |
| 6. Order management | Simulated only: one-bar latency, fill-through rule, one lot per layer. No order book, queue position, partial fills or reserved cash for working orders | the simulation exists; live order management does not |

---

## 2. Strategies

Every strategy is **long-only spot** unless it says short. Each passive strategy (B0, B1, L, MM) runs on the lot engine `turbulence.lot_backtest`. The signal strategies (MM2, TR, JR) run on `trend.signal_backtest`. Convergence trades run on `crossasset.gap_backtest`.

### BH: baseline benchmark
**Entry:** buy at the first scheduled rebalance once every coin's daily state is ready (`common_start`). \
**Exit:** none. It rebalances to target weights on the 1st of each month at 09:00 UTC and executes at the next close (`rebalance_backtest`).

**Inventory:** base weight per coin (core: BTC 50 %, ETH / XRP / SOL / TRX / DOGE 10 % each; universe: equal). Policy `fixed` = 1×. `ewma`, `volatility` and `complete` scale it down (section 4). Unused weight stays in cash. \
**Position sizes:** weight × NAV. Costs come out of the same NAV (self-financing). \
**Quote sizes:** market orders only. \
**Emergency exit:** none. A learned version exists (`ScoreAllocator`, `GatedAllocator`).

# Liquidity provisions

### B0: fixed thresholds
**Idea:** *buy when the price drops significantly down from the relative value, the price will bounce back up*\
*this version looks into fixed thresholds*

**Entry:** a resting buy limit at `L × (1 − 1 %)`, re-posted every minute. \
**Exit:** a sell limit at `F × (1 + 1 %)` from the bar after the fill, plus a time stop: sell at the close 240 minutes after the fill. The chosen variant uses `F × 1.0125` (`lab.strategy("B0 tp 1.25")`).

**Inventory:** one coin's sleeve = base weight × capital. `q_max` = sleeve equity × the size policy's multiplier × overlays. At most one open lot. \
**Position sizes:** the lot = `q_max` (100 % of the sleeve), limited by cash. In the pool: `lot_frac × NAV × m`. \
**Quote sizes:** one bid for the full lot and one take-profit for the whole lot. \
**Emergency exit:** **no price stop-loss.** Only the 240-minute time stop and the hard stops that flatten (section 3). Under `complete` sizing it also stops when stress = storm and vol_trend = expanding: no new bids, and open lots are sold at the close. \
`preset("B0")`: `mode="pct"`, `pct=0.01`, `layers=(1.0,)`, `tp_k=1.0`, `time_stop=240`.

**Potential improvements:** 
- individual buy/sell heads
- better thresholds or adaptive thresholds setup for buying and selling, the thresholds may adapt to periods of turbulence, up-trends, down-trends. etc.
- additional conditionals for "good enough" or "great" opportunities.
- genuine relative value estimator
- exit conditions improved

### B1: sigma thresholds
**Idea:** *buy when the price drops significantly down from the relative value, the price will bounce back up*\
*this version looks into an adaptive band*

**Entry:** a resting buy limit at `L × exp(−1.5 σ)`. \
**Exit:** `F × exp(+1 σ)`, with the σ fixed at the fill. The chosen variant is `exp(+1.5 σ)` (`"B1 tp 1.5"`). Time stop 240 minutes.
> Correction to your sheet: the bid is anchored on **L, the 120-bar low**, not on the current price.

**Inventory / sizes / emergency exit:** the same as B0.

**Potential improvements:** 
- individual buy/sell heads
- better band indicator setup for buying and selling, the indicator is a sqrt of ewma of rolling log returns, the indicator may adapt to periods of turbulence, up-trends, down-trends. etc.
- additional conditionals for "good enough" or "great" opportunities.
- genuine relative value estimator
- exit conditions improved

### L0: ladder 1/2/3σ - dropped
**Idea:** *buy when the price drops significantly down from the relative value, the price will bounce back up* \
*this version looks into using a range of resting adaptive bands* \
*Dropped, the resting bands were too close to the middle, and would fire on false positives*

**Entry:** three resting bids at `L × exp(−kσ)` for k = 1, 2, 3, each ⅓ of `q_max` (`layer_frac=None` = equal shares). \
**Exit:** each lot has its own take-profit at `F × exp(+σ)`. The time stop is 240 minutes.

**Inventory:** one open lot per layer. A layer re-arms on the bar after its lot closes. The cost of all open lots stays ≤ `q_max`. \
**Position sizes:** layer i = `layer_frac_i × q_max`. \
**Quote sizes:** three bids of ⅓ each, and one take-profit per filled lot. \
**Emergency exit:** no stop-loss. Under `complete` sizing it has the state stop plus **storm decay**: in a storm, a lot held ≥ 240 minutes sells half, then half again every 240 minutes, and sells the rest below ¼ of the original lot. \
Result: Sharpe −0.43 to −0.60 fixed. The 1σ layer lost −0.09 % per lot, while 2σ and 3σ won (+0.13 %, +0.32 %) and the price rose after the fills (no adverse selection).
> Your sheet's "L0: buy current price −1 % / sell +1 %" is **not in the code**. The closest is B0 (anchored on L).

### L1: fixed-percentage ladder
**Not in the code before today.** `lab.strategy("L1")` builds it: bids at `L × (1 − 1 / 2 / 3 %)` and take-profit `F × 1.01`, with otherwise the same rules as L0. It has **never been run on real data**, so the "unprofitable" label on your sheet has no result behind it here.

### L2: ladder 2/3/4σ (and 2/3σ) 
**Idea:** *buy when the price drops significantly down from the relative value, the price will bounce back up* \
*this version looks into using a range of resting adaptive bands* \
*this version uses a sufficiently far off range of bands, such that profit can be earned on the snapback*

**Entry:** resting bids at `L × exp(−kσ)` for k = 2, 3, 4 (`"L2"`) or k = 2, 3 (`"L2 2/3"`), with equal shares of `q_max`. \
**Exit:** each lot at `F × exp(+σ)`, plus a 240-minute time stop.

**Inventory:** as L0. In the results table, row 1 runs it in the **pool**: every coin's candidate lots compete for one NAV. \
**Position sizes:** sleeves give layer = ⅓ (or ½ for 2/3) × `q_max`. The Kelly pool gives `0.20 × NAV × m`, where m ∈ [0, 2] comes from the joint ridge Kelly score (section 4). Caps: gross ≤ 100 % of NAV, each coin ≤ 25 %. \
**Quote sizes:** one bid per layer. The pool sizes each lot when it fills; the engine does not reserve cash for working bids. \
**Emergency exit:** as L0. The pool has no extra stop.

# Market making

### MM: passive market maker - dropped
**Idea:** *Post liquidity provision around the relative value, the price will bounce around in the area* \
*this version was in no way profitable and even after adjusting for regimes, inventory and risk, was still lossing significantly.* \

Bid at the previous bar's low × exp(−σ_eff). Ask at the previous close × exp(+0.5 σ_eff), re-quoted every bar and never below the fill. σ_eff is a 30-minute seasonal σ × activity^0.5. Time stop 120 minutes. Sharpe −0.70 even at a 0 bp maker fee, so it was dropped.

### MM2: second market maker - dropped, improvement
**Idea:** *Post liquidity provision around the relative value, the price will bounce around in the area* \
*this version was better than the initial version, but still didn't hit the entry-exit correctly* \

**Entry:** a buy limit at previous low − (mean low − lowest low of the last 120 minutes), re-posted every minute, maker fee **0 %** (an assumption). \
**Exit:** an ask at previous close × exp(2 σ₁₂₀) (σ₁₂₀ = std of the last 120 one-minute returns), re-quoted every bar. **Stop-loss −0.5 %** from the fill (taker + slippage). No time stop. \
**Sizes:** one position per coin, notional = state multiplier × sleeve cash. \
Result: −4.2 bp net per trade. The stop fired on 27 % of trades at −61 bp. Without the stop: −0.09 bp. Not profitable.

### MM3: Third Market maker
**Idea:** *Post liquidity provision around the relative value, the price will bounce around in the area* \
*this version we will genuinely look to do the research on liquidity provision and conditions for profitability* \
**Entry:** In calm, flat or short horizon swinging periods(max range of 4%) we post buy orders at the 15 minute average low with limit orders \
**Exit:** after getting a fill we post a limit order to the 15 minute average high with limit orders \
**Sizes:** sizes should start out with 1% of capital\
Result: kept, genuinely profitable, but needs adjustments on drawdown.

reference v[i,t] = a[i] + b[i]·F[t] b from a trailing window
deviation d[i,t] = p[i,t] − v[i,t] scaled by its own trailing volatility
state s[t] two or three states at most
forecast E[r(i, t→t+h)] = b[i]·E[r(F) | s] − (1 − exp(−κ(s)·h))·d[i,t]

# Trend following

### TR0 / TR1: jump entries (long / short) - dropped
**Entry:** a "jump", meaning the 5-, 10- and 20-minute slope z **and** momentum z are all ≥ 2 (≤ −2 for TR1). It buys (or sells short) at the next bar with a market order, on the first bar of the jump only. \
**Exit:** take-profit 4 σ₄₀ from the fill; "trend confirmed" in the trade's direction closes it once the trade is 10 minutes old; 60-minute time stop. \
**Sizes:** one position per coin, the whole sleeve (`compound=True`). Shorts need a perpetual or CFD (no funding is charged). \
Result: lost the sleeve (−19 to −24 bp net per trade). Not profitable.

### TR2: regression turns and breakouts (both sides) - dropped
Turn (10-minute slope up while 30 and 60 are flat or down) or breakout (a 3-SE outlier from the 20-minute line after a flat hour), confirmed by 5-minute momentum and rising volume. Market orders. Exits: take-profit 1 σ₆₀; an opposite signal closes the trade and reverses; an outlier against the position; 60-minute time stop. Result: no edge (±1 bp gross), dropped.

### SC1: Staircasing
**Idea:** *doing stairclimbing on trends*
*We can't determine trends, we can only step on them and climb them, we have no idea about longevity, size or whatsoever* \
*We therefore need to post limit orders just below the expected price, than post sell orders just above* \
*We essentially just need to follow the trend as if it was a staircase to climb, one foot at a time.* \
*lift the foot to sell, put the foot down to buy*

**Entry:** if the linear slope is positive and above its mean + 1 Standard deviation, we post a limit buy order for the last close with a positive return at (close_with_last_positive_return - 0.5%) \
**Exit:** After a buy fill we post a sell limit order at fill price + 1% \
**Sizes:** TO start we we simply will do 1% of capital. \
Result: ...
We already know that the exit may need to be a limit order at fill price + 0.5% and than simply a repeat of the buy for fast reactions, but for now we want to test the first one and keep the second one as a confirmation of direction of improvements for the strategy

### SC2: Long staircasing - dropped
**Idea:** *Long term stairclimbing*
*We can't determine trends, we can only step on them and climb them, we have no idea about longevity, size or whatsoever* \
*We therefore need to post limit orders just below the expected price, than post sell orders just above* \
*We essentially just need to follow the trend as if it was a staircase to climb, one foot at a time.* \
*lift the foot to sell, put the foot down to buy*\
here we are simply running a longer horizon version of the same.

**Entry:** Here we look at the linear slope of prices for 1 minute by minute and 1hour by hour. If both are positive we post a buy limit order at current close - 0.5% \
**Exit:** WE post a limit sell order at fill price + 1% \
**Sizes:** ... \
Result: ...
We already know that the exit may need to be a limit order at fill price + 0.5% and than simply a repeat of the buy for fast reactions, but for now we want to test the first one and keep the second one as a confirmation of direction of improvements for the strategy

### JR: jump reversal - kept
**Entry:** the close is ≥ 1 % below the highest close of the last 10 minutes (first bar). A buy limit at that close × (1 − 0.5 %) rests for 10 minutes. Maker 0 %. \
**Exit:** `F × 1.005`, or a market sell after 30 minutes. \
Presets for 2 % and 5 % drops. The results were not in the files you sent.



### Convergence trades (`crossasset.gap_preset`)
`leadlag` (BTC moved, the coin has not), `dip` (vs a basket of peers), `rv` / `rv_maker` (vs BTC + basket), `venue`, `basis`, `pair`. They enter when the gap z ≤ −z_in and exit when the gap closes (`z_out`) or at the time stop. `z_stop` exits if the gap widens, `stop_pct` is a price stop. Treat them as research: the cross-asset findings log is still empty.


### AIML12 - needs a lot more work, but showing promise
**Idea:** *Teach one AI to detect conditions that lead to significant positive returns, another to detect significant negative returns*
TO test this we essentially need to check if there are any specific features, conditionals or hypothesis that can lead to a higher than 50% chance of a positive or negative return for the period t to t+10 or t to t+20

**Entry:** ... \
**Exit:** ... \
**Sizes:** ... \
Result: ...

### AIML34 - not yet tested
**Idea:** *Teach one AI to detect "Buy", than one to detect "Sell"*
**Entry:** ... \
**Exit:** ... \
**Sizes:** ... \
Result: ...


---

## 3. Risk triggers, stop-loss and take-profit

### Hard stops (`lab.TRIGGERS`)
Each one is decided from data known before the bar opens. *Block* means no new orders. *Flatten* means all open lots are sold at the bar's close (taker + slippage).

| Name | Rule | Block / flatten | Code | What the runs said |
| --- | --- | --- | --- | --- |
| **volatility pause** | last 60 minutes' deseasonalised realised variance > 2² × its 7-day level | block only: open lots keep their exits | `IntradayVolStop(ratio=2.0)` | your table: B0 drawdown −18.72 % → −3.87 % (2025+), return +23.4 % → +18.0 % |
| no high vol (daily) | vol_level = high | block | `RegimeStop({"vol_level": ("high",)})` | |
| **no storm, sell** | stress = storm | block + flatten | `RegimeStop({"stress": ("storm",)}, flatten=True)` | best stop before 2025: B0 drawdown −20.9 → −17.6 % at the same Sharpe |
| drop 3 %/60 min, wait 4 h | close ≥ 3 % below the 60-minute high, then pause 240 minutes (the clock restarts while the drop continues) | block (+ flatten variant) | `DropCooldown` | hurt everywhere |
| fall, wait 1 h | Lee-Mykland z < −5 on a 1-minute return, then pause 60 minutes | block | `FallCooldown` | |
| state stop | stress = storm **and** vol_trend = expanding | block + flatten | built into `complete` sizing | |
| storm decay | in a storm, lots ≥ 240 minutes old sell half every 240 minutes | partial exit | `QuoteParams.storm_decay_min` (ladder, complete only) | |
| leader stop | BTC's 1-minute return < −3σ, then pause 15 minutes | block (+ flatten) | `crossasset.LeaderStop` | needs a Panel |
| peer-shock pause | ≥ 2 other coins had a 3σ move in the last 5 minutes, then pause 15 minutes | size → 0 | `crossasset.PeerShockOverlay` | B0 "falls in peers only: pause" Sharpe 2.85 before 2025 |

### Stop-loss and take-profit by strategy

| Strategy | Take-profit | Stop-loss | Time stop |
| --- | --- | --- | --- |
| B0 | F × 1.01 (chosen 1.0125) | **none** | 240 min |
| B1 | F × exp(σ) (chosen 1.5σ) | **none** | 240 min |
| L0 / L1 / L2 | F × exp(σ) per lot (L1: F × 1.01) | **none** | 240 min |
| MM | prev close × exp(0.5 σ_eff), re-quoted, ≥ F | none | 120 min |
| MM2 | prev close × exp(2 σ₁₂₀), re-quoted | −0.5 % | none |
| TR0 / TR1 | 4 σ₄₀ from F | optional (`stop_pct`, `stop_k`) | 60 min |
| TR2 | 1 σ₆₀ from F | optional | 60 min |
| JR | F × 1.005 | optional | 30 min |
| gap trades | gap closed to −z_out σ | `z_stop`, `stop_pct` | 30 to 4,320 min |

Volume rules after a fill (`QuoteParams`): a fill on more than 2× the usual volume is "loud". `loud_exit` sells it at the next close (this wrecked B0: Sharpe −1.31). `quiet_time_stop` holds quiet fills longer (neutral).

---

## 4. Inventory, position sizes and quote sizes

**Sleeves (default).** Each coin owns base weight × capital. `q_max` = sleeve equity × multiplier × overlays. A lot can only shrink in a weak state; it never grows.

**Size policies** (`turbulence.state_multiplier`, values from `Config`):

| Policy | Multiplier |
| --- | --- |
| fixed | 1 |
| ewma | min(1, 3.5 % / EWMA daily σ) |
| volatility | vol_mult: low 1.0, mid 0.75, high 0.4 |
| Trend Strength | trend_mult (contracting 1, stable 1, expanding 0.6) |
| Direction | dir_mult (up 1, flat 0.75, down 0.25) |
| Stress | stress_mult (calm 1, storm 0.5) |
| complete | vol_mult × trend_mult × dir_mult × stress_mult, **plus the state stop** |
| Volume | volume_mult: (low 1, normal 1, high 0.75) |
| Spread | vol_mult: low 1.0, mid 0.75, high 0.4 |
| complete + volume | complete × volume_mult |

Finding: these multipliers cut capital-days underwater (B0: 35 → 6.6) by holding less, not by avoiding bad trades (MAE unchanged). B0 with complete sizing had a Sharpe of −0.29 in 2025+. **High vol was the best bucket for the ladder, yet vol_mult sizes it down to 0.4.**

**Overlays** (`lab.OVERLAYS`) scale `q_max` minute by minute, from 0 to 1: `ClockOverlay` (US open, weekdays), `ClockVolOverlay`, `VolumeOverlay` (15 minutes or 4 hours), `FlowOverlay`, and cross-asset `VolTarget` and `GapOverlay`. Finding: every overlay lowered B0's Sharpe before 2025.

**Gates and sizers** (learned walk-forward from shadow trades; a trade counts only once its exit bar has closed):
- `StateGate`: ON or OFF per state label. Shrunk mean trade return per label with `prior` = 30 and `min_trades` = 30. `default="on"` drops losing labels; `"off"` trades only winners.
- `StateSizer`: a graded multiplier m ∈ [0, cap = 2] per label. Score: `kelly` (mean / variance), `sharpe`, `mean` or `winrate`. `combine="product"` means **every key must pass**: any losing label stops the trade. `"joint"` is one ridge regression on all keys, so a weak label lowers the size instead of stopping it.
- `WinRateSizer` (trend.py): m = (label win rate / overall)^power, between floor and cap.

**The pool** (`turbulence.pool_backtest`, `lab.POOLS`): the strategy runs once per coin at constant size (the candidates). In time order, each candidate lot asks for `lot_frac × NAV × m` and gets what the caps leave: open exposure ≤ `max_gross` (1.0) × NAV, per coin ≤ `max_asset` (0.25) × NAV, and the cash. Lots below 0.25 % of NAV are skipped. The capital comes back when the exit bar closes. Equity is marked at cost each day end. **No cash is reserved for working bids**, and fills are assumed independent of size.

| Pool | lot_frac | Sizer keys | Combine / score |
| --- | --- | --- | --- |
| Kelly pool 20 % (row 1) | 0.20 | vol_level, vol_trend, direction, stress, volume_state, activity, segment, asset | joint / kelly |
| all filters pass 5 % (row 4) | 0.05 | same | product / kelly |
| sleeves | 1/N | none | none |

**Quote sizes:** the bid size = the lot size above. Ladders split `q_max` by `layer_frac` (equal by default; 10/30/60 tested). Each lot has one take-profit for the whole lot. The code has no partial quotes and no iceberg orders.

---

## 5. Regime states in the code today

`lab.REGIMES` lists every state with its definition, settings, code location and users. `lab.minute_regimes(bars, cfg, states)` computes all the minute-level ones for a coin in one table, each known before the bar opens.

### A. Daily states (`turbulence.daily_states`): the only states that size or gate positions today
One row per coin per UTC day, available at the day's end. Thresholds are **trailing** quantiles of the coin's own previous 365 days.

| State | Values | Definition | Settings |
| --- | --- | --- | --- |
| **vol_level** | low / mid / high | σ₃₀ (30-day realised vol from 1-minute returns) vs the terciles of its previous 365 days | `vol_window=30` |
| **vol_trend** | contracting / stable / expanding | σ₇ / σ₃₀: > 1.25 expanding, < 0.8 contracting | `fast_window=7`, `expand_ratio=1.25` |
| **direction** | down / flat / up | 30-day log return / (σ₃₀√30): > +0.5 up, < −0.5 down | `trend_z=0.5` |
| **stress** | calm / storm | storm if (7-day count of 5σ Lee-Mykland falls) or (7-day jump share of variance) or (cross-asset turbulence: Mahalanobis distance of today's returns vs 90-day covariance) is above its trailing 90th percentile | `jump_k=5`, `storm_quantile=0.9`, `turb_window=90` |
| volume_state | low / normal / high | log(7-day / 90-day mean volume) vs its trailing terciles | |
| full_state | up to 54 labels | vol_level \| vol_trend \| direction \| stress | |

Research features that are reported but do not size anything: `ewma_sigma`, `trend_z`, `efficiency_30`, `falls_7`, `jump_share_7`, `turbulence`, `dd_90`, `days_since_high_90`, `days_since_1pct_move`.

What the runs found: **vol_level forecasts** (high → forward 30-day σ 1.16×, 1.13× in 2025+, and the lowest forward return). **stress does not forecast volatility** (storm → 0.93× vs 0.98×), but it works as a stop. **direction sets the sign of the ladder's trades** (+0.16 % up, −0.09 % flat, −0.18 % down per trade).

### B. Minute states (each known before the bar opens)

| Your heading | Measure | Definition | Code | Used by today |
| --- | --- | --- | --- | --- |
| **A. Volatility** | sigma60 | EWMA σ, 240-minute half-life, × √60 | `trend.sigma60` | every σ bid and target |
| | vol_ratio_1h7d → **volatility pause** | √(60-minute deseasonalised variance / 7-day) > 2 | `IntradayVolStop` | the pause trigger |
| | vol_state low / normal / high | σ / its 30-day geometric mean: < 0.8, > 1.25 | `continuation.vol_ratio` | continuation study C5 only |
| | jump z, minutes since fall | Lee-Mykland z of the 1-minute return | `turbulence.minute_jump_z` | FallCooldown; daily stress |
| **B. Volume** | relvol, **activity** quiet / normal / busy | EWMA(60 min) of volume / usual level for that hour of week, at training terciles | `turbulence.activity_code` | sizer key `activity`, trade labels |
| | volume ratio low / high | window volume vs the 4 hours before: ≤ 0.8 / ≥ 1.5 | `continuation.volume_ratio` | study only |
| | fill_relvol, loud / quiet | the fill bar's volume vs usual | `turbulence.bar_relvol` | loud / quiet exits |
| **C. Spread** | spread_bp | Abdi-Ranaldo estimate from close / high / low over 120 minutes | `trend.spread_estimate` | MM2's optional spread term only |
| | spread_state tight / normal / wide | spread / its 7-day mean: < 0.75, > 1.5 | **new in `lab.minute_regimes`, untested** | nothing yet |
| **D. Trend** | slope z (5 to 60 min), momentum z | OLS slope (or return) / EWMA RMS of past values; up / flat / down at ±1 | `trend.slope_z`, `trendlab.slope_zscore` | TR0 / TR1 jumps, TR2 |
| | trend_state_60 | slope z over 60 minutes at ±1 | `lab.minute_regimes` (TR2's band) | nothing yet |
| | acceleration | slope_z_10 − slope_z_60 | **new proxy, untested** | nothing yet |
| | efficiency | \|net move\| / path length | `continuation.efficiency`; daily `efficiency_30` | study only |
| Clock | segment: day / weekend / us_open / night | US open follows the NY clock and skips NYSE holidays | `turbulence.clock_segment` | ClockOverlay, sizer key |
| Cross-asset | leader fell, peers shocked, gap z | | `crossasset` | stops, overlays, sizer keys `xa_*` |

### C. "Likelihood of next state 5, 10, 15, 30, 60, 120 min"
**Nothing in the research code computed this.** (`turbulence.transition_matrix` only ever ran on 15-minute volume terciles in the EDA.) `lab.transitions(labels, horizons)` now gives P(state at t+h | state at t) for any label column, skipping data gaps. `lab.spells()` gives how long each state lasts, and `lab.adverse()` gives the forward return, worst low and P(drop ≥ 1 / 2 %) per state. These are the starting tables for the regime model, together with what the hypothesis registers found (`FINDINGS.md`):
- Volatility persists: after a contraction the next 6 hours run at 0.48×; after an expansion, at 1.50×.
- Volume regimes persist: P(high → high) ≈ 0.76, and the onset of a high-volume spell can be forecast.
- Big moves come about every 17 days with memoryless timing. A volume surge doubles the odds in the next 24 hours.
- Size can be forecast; direction mostly cannot.

---

## 6. The results table: which run each row is

| Row | Recipe in `lab.RECIPES` | Source |
| --- | --- | --- |
| 1. Ladder 2/3/4σ · Kelly pool | `L2`, pool "Kelly pool 20 %" (joint, kelly, 8 keys incl. coin) | **matches** `pool_one_look.csv`: "ladder, pool: state + volume + time + coin / kelly / lot 20%": SR 3.94, +482.8 %, DD −5.34 % |
| 2. Ladder 2/3σ · fixed sleeves | `L2 2/3`, fixed sizing, sleeves | not in the files sent; my reading of "half of each coin's sleeve per layer" |
| 3. B1 · volatility pause | `B1` (1.5σ / 1σ), fixed, `IntradayVolStop(2)` | not in the files sent; reading of your description |
| 4. B1 · all filters pass, pool | `B1 tp 1.5`, pool "all filters pass 5 %" (product, kelly) | **matches** `pool_one_look.csv`: SR 2.44, +79.3 %, DD −3.23 % |
| 5. B0 · volatility pause | `B0`, fixed, `IntradayVolStop(2)` | not in the files sent; reading of your description |

I have **not rerun any of these** because the market data is on your laptops. `lab.run(lab.load(lab.config()), lab.RECIPES)` reproduces all five on your machine, and `lab.results_table()` prints them in these columns.

---

## 7. Things to know before you rely on them

1. **B0, B1 and the ladders have no price stop-loss.** The only exits are the take-profit, the 240-minute time stop and hard stops with flatten. The volatility pause does not exit anything.
2. **The 20 % Kelly lot is sensitive to simultaneous fills.** A market-wide wick fills many coins at once, and the pool assumes fills do not depend on size and reserves no cash for working bids.
3. **Fills are optimistic.** The 1 bp through-rule is modelled, but queue position, partial fills, cancellation delay and Revolut X's own book are not.
4. **The holdout is spent** for the finalists, because 2025+ results were looked at. The deflated Sharpe in `pool_deflated_sharpe.csv` (40 trials) is the multiple-testing check.
5. **The fees are Binance's.** Set `Config(fee_bps=..., maker_fee_bps=...)` to Revolut X's actual tier.
