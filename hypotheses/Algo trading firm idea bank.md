# Algo trading firm idea bank

Nov 28, 2026 · @Mark

Your notes agree on one conclusion: the size and timing of moves can be forecast, their direction barely can, and almost nothing directional survives a 9 bp taker fee out of sample. That points to a maker-first firm on a thin venue, which uses forecasts to decide when to quote, how wide, how big and which side to skip, and treats direction as a small tilt.

## At a glance

### Build first

This is the notes' own order of work.

1. **A funded, marked ledger and the exact ladder replay.** Reserve cash when a bid is posted, fill at the limit, mark inventory through time. The open question is whether the ladder's Sharpe of 1.71 survives. \[RevX, Fund\]
2. **A quote recorder** for Revolut X and a leader venue. Start now, because recorded quotes take weeks to accumulate. \[Strat\]
3. **The maker test harness.** Taker twin, random-time maker twin, sign-flip null, missed-signal ledger. \[Maker\]
4. **A state engine that sets permission, width and size.** Venue health, a volatility forecast, a shock counter, cross-coin breadth and a seasonality clock. Profit-seeking regime switching stays off until it beats an exposure-matched control. \[State, RevX\]
5. **Three sleeves through the harness.** Slow trend with pullback bids, BTC-residual reversion on alts, squeeze release with a retest bid. \[Maker\]
6. **One netted target and one quoter,** with inventory skew toward the target. \[Maker, Fund\]
7. **Limits, kill switches and stress tests** written down before any capital stage. \[Fund\]
8. **Fund feasibility in parallel.** Mandate, break-even AUM, legal route. \[Fund\]

### Stop doing

- Shallow fades of a coin's own price: σ-bands, fixed dip brackets, level magnets. The tested versions lost in hold-out. The deep wick ladder is a liquidity trade, not one of these. \[Log, Maker\]
- Trading the direction of the US open, session gaps, breakouts or calendar cells. \[Log\]
- Taking on lead–lag. It is real, decaying and below cost; use it as a filter or a quote skew. \[Log\]
- Expecting stops, gates or volatility targeting to create an edge. \[Log\]
- The decoy-order tactics in the business plan's execution chapter (section 8).

### How to read this doc

- Tags in square brackets name the source; the table at the end lists them and says how much of each file was read.
- IDs such as T-03 or SE-01 are the row IDs in your own hypothesis registers.
- "Holds" and "Fails" refer to your tests. "Use" and "Open" are proposals; unless a number is attached, they are untested.

### What the second pass added (29 November)

A second reading covered most of the text the first one skipped: the fourteen research papers, the compendium sheets, the rest of the Fund Research Master, the completed research runs, the competition casebooks, the experiment registers, and the practice and synthesis parts of the collected framework. Nothing in it overturns the plan above. It sharpens it in ten places. New bullets through the document carry the tags \[Papers\], \[Sheets\], \[Idea\], \[Plat\], \[Comp\], \[Runs\], \[Notes\], \[Desk\], \[Parts\], \[Reg\], \[Legacy\] and \[UChi\]; the Sources table explains each.

1. **A statement of why the firm earns anything.** Fair value depends on who else is in the market. Edge comes from the information, behavioural and constraint errors of counterparties, and shrinks as competition arrives. Sections 2.9 and 4.
2. **Value an order, not a forecast.** A maker order is worth P(fill) × E\[net P&L given a fill\] plus the value of not filling. Score forecasts as distributions and check them where the firm trades. Section 3.
3. **Latency decides which signals are yours.** Measure how fast a signal's value decays against your own observe-to-order delay. A real effect that expires first is not an edge. Sections 2.1, 2.5 and 8.
4. **State detection is a risk tool until proven otherwise.** The second pass adds a clear split: recognising a regime, forecasting one and choosing a strategy are three separate tests. Sections 4 and 5.
5. **Inventory capacity is a priced resource.** One reservation system across sleeves and resting orders, with buy and sell limits checked separately. Section 7.
6. **Two-speed risk.** Fast bounds on every order; slow full risk that feeds the limits. Section 5.
7. **Tests that make a backtest trustworthy.** Future-perturbation test, independent ledger, zero-friction controls, fill conservation, restart test. Section 9.9.
8. **A research register that can say no.** Statuses, evidence tags, pass rules written before the data is read, and experiments ranked by the uncertainty they remove. Section 9.8.
9. **Allocation corrections.** The exact Schur block solution, a no-trade region from a linear cost term, and parameters chosen by stable neighbourhood. Section 6.
10. **Things to drop.** The sandwich bot idea, manual trading on a venue that can freeze, options arbitrage inside the spread, and any use of the causal-PDE paper as a formula. Sections 8, 5, 4 and 6.

## 1. Data & features

Hold data you can timestamp twice, once for when it happened and once for when you could have used it, and express every feature in volatility units. The one forecasting result in the notes that transfers across assets depends on both.

### What to hold

| Data | Source named in the notes | Rule that matters |
| --- | --- | --- |
| 1-minute OHLCV with taker-buy volume, 20+ coins | Binance public archive, monthly ZIP with checksum | Keep 1-minute bars. Never infer book depth from OHLCV. An outage is not zero volume. \[Data\] |
| Revolut X trades and books, plus a leader venue | Recorder still to build | Log send, receive and acknowledgement times. Revolut X candles can be midpoints with no trade, so a candle touch is not a fill. \[RevX\] |
| Funding, open interest, basis | Binance derivatives endpoints | Available-at is retrieval time unless proven earlier. Keep open-interest quantity and notional apart. \[Data\] |
| Rates, USD, FX, gold | FRED with vintage, ECB daily FX, a gold proxy | Context only. None is an executable quote. \[Data\] |
| Universe, listings, delistings | CoinGecko gives today's snapshot only | Membership must be point-in-time. The archive has no dead coins (LUNA, FTT), so tails look too kind. \[Log\] |
| FX, indices, commodities, bonds, 1-minute, 2005–20 | Oanda mid bars, 25 markets | Mid quotes and tick volume make every limit-order result an upper bound. \[Log\] |
| Your own orders and fills | Account ledger | The only evidence of real fills, queue position and markout. \[Fund\] |

### Rules for building features

- **Two timestamps.** Store feature, value, observation\_time, available\_at and vintage. Set a maximum age per feature (funding 12 h, open interest 20 min, basis 5 min). Expired values become missing, never refreshed. \[Data\]
- **Physical durations.** Write lookbacks in minutes and hours, so moving from 1-minute to 1-second bars does not silently change the model. \[State\]
- **Fit on the past only.** Quantiles, scalers and hour-of-week profiles fitted on the full sample were fine for discovery and are a leak as model inputs. \[Log\]
- **Standard units.** z = return / (EWMA volatility × hour-of-week factor) cuts the cross-coin spread of the 1% and 99% quantiles from about 50% to 9–10% (ST-01). In volatility units a volatility model transfers to unseen coins: out-of-sample R² 0.616, against 0.303 raw (N-19). \[Log\]
- **Daylight saving.** Open-hour volume runs 19–24% above baseline for three weeks after each clock switch (V-17). Build US-session baselines on the New York clock. \[Log\]
- **Stale assets.** AURORA and CRO closes are unchanged in 51% and 34% of minutes. Flag such coins before any lead–lag test. \[Log\]
- **Bars.** Dollar bars cut excess kurtosis from 37.9 to 20.9 but improve variance forecasts by about 0.5% (T-10, CLK-01). Keep time bars and carry dollar volume as a feature. \[Log\]

### Feature families

| Family | Features | Why it earns a place |
| --- | --- | --- |
| Volatility | Realised variance at several horizons, EWMA, HAR terms, Parkinson range, short/long ratio, bipower jump share | Next-hour log variance is forecast with out-of-sample R² 0.73 (CLK-01). \[Log, State\] |
| Participation | Volume against its hour-of-week baseline, 5–15 minute ramp, spell age, taker-buy share, Amihud ratio | A volume surge multiplies the odds of a big move in the next 24 h by 2.49 (T-08b). \[Log\] |
| Path shape | Efficiency ratio, range relative to close-to-close move, wick share, acceleration, close-to-open gaps | Widening ranges are the strongest single shock precursor (PR-01). \[Log\] |
| Shocks | Count of large moves in the last 5, 15 and 60 minutes, time since the last one, shocks in other coins | After two shocks in 5 minutes a main shock follows within the hour 27.9% of the time, against 8.5% (SE-03). \[Log\] |
| Cross-asset | BTC shock flag, beta, breadth, dispersion, top-eigenvalue share, residual to beta × BTC | Crashes spread: +3.7 pp within 1 h for coins that had not yet crashed (X4-b). \[Log\] |
| Book | Queue imbalance, microprice, OFI and log-OFI, depth change by side, trade arrival rate, spread | Imbalance moved the mid 0.64σ over the next second, on one day of BTC (MB-07). \[Log, OFI\] |
| Own state | Inventory, cash, own resting-order imbalance | These are the top predictors of an algorithm's next order. \[Cartea\] |
| Calendar | Hour of week, US open, NYSE holiday, weekend, asset age | They forecast the size of moves, not the direction (T-02, T-06). \[Log\] |
| Positioning | Funding, open-interest change, basis, macro surprise | Untested. Each needs timestamped history first (EXT-01 to EXT-05). \[Log\] |

### More contracts and checks for data

- **Four times, not two.** Keep transaction time, exchange event time, local receipt time and first-usable time apart. An event stamped earlier can arrive after the decision, and a candle's high and low are unknown until it closes. \[Sheets, Papers\]
- **Name the bar.** Record interval start and end, whether the bar is final, and when it became available. "12:00" can mean the minute that starts then or the one that ends then. \[Papers\]
- **Transform, then align.** For slow series, difference successive source observations, then carry the latest value forward until it is stale. Differencing a forward-filled minute series gives one pulse and then zeros. \[Fund\]
- **Completed bars only.** Never read a forming hourly candle inside a minute feature, and never fill an outage with zero returns. Keep the gap and disable the signals that depend on it. \[Fund\]
- **Effective dates.** Fee schedules, tick sizes, lot sizes and listings need effective dates, the same as prices. \[Sheets\]
- **Store layout.** Parquet partitioned by venue, asset, frequency, year and month, kept outside Git, with a manifest of provider, licence, checksum, as-of time and schema version. \[Sheets\]
- **Fitted transforms are models.** Scalers, PCA, clustering, winsorising limits, imputation means and feature selection are fitted inside the training window. \[Papers\]
- **Future-perturbation test.** Change every row after t at random. No feature at or before t may move. Run it first on SSA, extrema, detrending and any smoother. \[Sheets\]
- **One reference price per question.** Touch mid, deeper-book mid, micro-price, last trade and executable liquidation value answer different questions. A reference that moves with the event definition can manufacture a signal, so repeat event studies under alternative marks. \[Plat\]
- **Target invariance.** A volume-based target or metric must not change when one trade is split into identical smaller prints. \[Papers\]
- **Features worth one test each.** Close location within the bar's range, volume surprise against a causal hour-of-week forecast, path roughness with directional efficiency, occupation and transition counts of discretised return states, and disagreement between models. \[Sheets, Notes\]
- **Universe.** Start with 5 to 11 verified symbols and widen to 20 or 30 only as capital, API capacity and data quality allow. USD, USDT and GBP books are different exposures, and Binance candles do not certify Revolut X fills. \[Sheets, Fund\]

## 2. Market dynamics

The size of the next move is forecastable and its direction almost is not. Of the 161 hypotheses in the mid-November log, 38 hold, and most of those concern volatility, volume, shocks or co-movement. The directional ones are worth a few basis points at most, against 9 bp per taker leg. \[Log\]

Three ideas tie the ten subsections together.

- **One process, several clocks.** Aggregation lowers speed and turbulence. An event reaches the units with a spread of lags, and coarse bars squeeze that ramp into one step. A jump on 1-minute bars is a ramp on 1-second bars. \[Agg\]
- **Force and inertia.** Price moves by unbalanced initiative: change ≈ order-flow imbalance ÷ resting depth. Mean reversion is a well, a trend is a tilted well, noise is diffusion. \[Agg\]
- **States, not entries.** The log's own reading of its results: treat them as states for a maker (when to quote, how wide, which side), not as taker entries. \[Log\]

Each subsection lists what holds, what failed, how to use it and what is still open. IDs such as T-03 point to rows in your registers.

### 2.1 Time and clocks

Clock time sets how big moves are, never which way they go. Run three clocks and keep them apart.

- **Holds: hour of week.** Absolute returns differ by hour-of-week cell in 7 of 7 coins. Weekends run 0.71× weekdays. The peak cells are Tuesday 14h (1.67×), Thursday 15h and Friday 14h UTC (T-02). \[Log\]
- **Holds: US open.** 09:30–10:30 ET carries 1.57× the dollar volume of other hours, ranks first of 24, and follows the New York clock through daylight saving (T-03). \[Log\]
- **Holds: asset age.** Doubling a coin's age goes with about 14.7% lower volatility. The effect is between coins; a single coin does not measurably calm as it ages (T-01, T-01b). \[Log\]
- **Fails.** The direction of the US open does not continue (hit rate 47.7–48.7%, P-10). Session gaps do not fill beyond chance (P-09). Bull and bear cycles are less regular than a random walk's (T-07). \[Log\]
- **Event clocks.** Dollar bars thin the tails, worsen volatility clustering, and add nothing to forecasts of variance or direction (T-10, CLK-01, N-16). Variance scales as size^0.96 with no preferred bar size (T-11). \[Log\]
- **Speed of information.** A market-wide move takes about 5 s to reach all coins, BTC first. Futures lead spot at 250 ms on three days of data, worth 0.2–0.3 bp per step. The basis has a half-life near 3.8 s. The book's predictive gain halves within about 42 s. \[Agg, Log\]
- **Use.** Refresh execution state on every market event, risk state on 1-minute bars, and slow trend or jump state hourly on completed hours. A multi-day model cannot protect a resting quote from a sub-second move. \[State\]
- **Open.** Directional-change intrinsic time: confirm a turn only after a counter-move of size δ, then test whether event-space features beat equally costly clock features. It may be a state detector without being alpha. \[Tax\]

* **Three clocks per strategy.** The data clock (resolution of the observations), the decision-and-execution clock (observe, decide, arrive, acknowledge, fill) and the risk clock (how long exposure lasts). A signal measured on book data can still have a one-hour horizon. \[Desk\]
* **Signal lifetime against your delay.** Estimate how forecast value decays as observation and order are delayed, and choose horizons that survive your measured delay. Entering 1, 2 and 5 bars late is the bar-data version of the test. \[Papers, Sheets\]
* **Lead–lag needs receipt times.** Exchange time, local receipt time and order-arrival time are three clocks. Polling and forward-filling can manufacture a lead. \[Papers, Fund\]
* **Epps effect as aggregation.** Your ten-coin run fits the collective share as κ(Δ) = κ∞ × Δ/(Δ + τ), with κ∞ near 0.81 and τ near 5 s: a market-wide move takes about five seconds to reach every coin. The run on real level-1 data is still pending. \[Parts\]
* **Event bars change the strategy.** Activity-based bars form faster in trends, so trend signals over-trade on them mechanically. One six-year gold study made +$96k on range bars and lost $57k on five-minute bars with the same idea. \[Comp\]
* **Aggregation over time is not monotone.** Crypto correlation rises from one-minute to fifteen-minute bars, yet BTC/ETH correlation falls from 0.82 to 0.75 between hourly and weekly bars. Measure each horizon; do not extrapolate. \[Fund\]
* **One layer per correction regime.** At the order-book scale there is noise and spread capture; at short horizons, small reversion; at long horizons, drift. Using one scale's logic at another is why market making and directional holding keep colliding. \[Parts\]

### 2.2 Volume

Volume says how big and for how long, not which way, and it persists instead of snapping back.

- **Size.** Same-bar rank correlation of volume and absolute return is 0.37–0.42. A top-decile-volume minute is 4.0–4.3× as likely to be a top-decile move, and the next minute still 2.9–3.3× (V-11). \[Log\]
- **Memory.** Volume has long memory: d ≈ 0.52, with autocorrelation 0.71, 0.42 and 0.25 at 1 hour, 1 day and 1 week. It reverts to a moving local centre, half the deviation gone in about 6 h, and it does not overshoot to the other side (V-02, V-03, V-04). \[Log\]
- **Spells.** The onset of a high-volume spell is forecastable from current participation (Brier skill 4.8%) and its end more so (14.1%). Older spells last longer (V-05, V-06). \[Log\]
- **Quiet predicts quiet.** Ten of 15 below-normal-volume minutes mean a next window 8.6% quieter at equal current volatility (RV-09). Otherwise rolling volume mostly repeats what current volatility already says (RV-03). \[Log\]
- **Drift.** Dollar volume has fallen about 14% a year and coin volume about 23% (VT-06). Weekly volatility moves with dollar volume at an elasticity of 0.68 (V-15). Baselines must roll. \[Log\]
- **Shape.** Lognormal fits the centre of hourly volume and misses the tails; the 99th percentile is within ±15% on 3 of 9 assets (V-01). \[Log\]
- **Holds, small.** High-volume price nodes are revisited more (odds ratio 1.30 at 1 day, FU-VP01). Low-volume jumps give back more (odds ratio 1.42, FU-VP04). A dead-quiet market in which volume picks up makes a 3σ move within 15 minutes 3.4% of the time, against 2.5% (SE-08). \[Log\]
- **Fails.** High-volume breakouts do not continue more, and at 30 days reverse slightly more (FU-VA01). Yesterday's point of control is no magnet once only information known at 06:00 is used (FU-VP12). Following flow when flow and price disagree earns 0.05–0.27 bp (FU-VP22). The volume × return "action" indicator points the wrong way at short lookbacks (P-24). \[Log\]
- **Use.** Volume state sets quote width and size. A volume ramp is a shock warning (+2.2 to +2.6 pp, PR-05), not a direction call. \[Log\]
- **Open.** The sign of the volume effect on continuation flips with the event definition (V-09 against P-07). Fix one definition, with volume measured before, during and after the move, before volume becomes a state feature (N-09, JMP-04). \[Log\]

* **Three book mechanisms behind one volume bar.** Exhaustion (depth is consumed and price steps), liquidity void (a thin book amplifies small orders) and absorption (heavy aggressive flow with no price move, so liquidity is being replenished). Only book data separates them. \[Sheets\]
* **What adds up.** Order flow, volume and inventory add exactly across venues, coins and horizons. Variance and impact do not. Sum the first kind and split the second. \[Parts\]

### 2.3 Intrabar range

The bar's range, and where the close sits inside it, are the best minute-bar stand-ins for spread and pressure. They warn of shocks and say nothing reliable about direction.

- **Precursor.** Ranges widening over the last 5–15 minutes are the strongest single shock precursor. A main shock within 15 bars follows 7.7% of top-decile bars, against 2.3% of middle bars (PR-01). \[Log\]
- **Travel beyond the close.** Ranges large relative to close-to-close moves (+1.0 to +1.2 pp), long wicks at a fixed burst size (+0.7 to +0.9 pp) and gaps between one close and the next open (+0.6 pp) all raise shock odds (PR-03, PR-02, PR-09). So does heavy volume with little range (PR-12). \[Log\]
- **Level persists, change reverts.** After shrinking ranges the next window is 1–21% quieter at equal volatility; after expanding ranges it is 5–15% more volatile. "Squeeze, then expansion" failed in 23 of 24 cells (P-15, P-16, P-03). \[Log\]
- **No direction.** Wick asymmetry gives none (PR-10). Closes pressed against the highs are followed by slightly lower prices over 5 bars (0.021σ, PR-04). High, low and close moving together leans to reversal (PS-07). \[Log\]
- **Gap bars are the bounce.** A bar that opens beyond the prior close and low reaches the prior edge 31 pp more often than its mirror level. On coarse-tick coins that is the bid–ask bounce: a resting order earns it, a taker does not (P-14). \[Log\]
- **Bands on lows and highs.** A regression line through the last 20–60 lows forecasts the next low worse than the last low does. A break of its 2-sd band tilts the next large move the same way by 0.2–3.3 pp (P-22, P-23). \[Log\]
- **Estimators.** Parkinson, Rogers–Satchell and Yang–Zhang turn high and low into variance. Prefer them, and log variance, when tails are heavy. \[State\]
- **Use.** The wick ladder is a bet on close − low: it rests a bid 12 standard deviations of 1-minute returns under the last close. Range features should decide whether that bid rests at all, and how deep. A band break is a candidate one-sided skew for 10–30 minutes (N-14). \[RevX, Log\]
- **Open.** Are highs or lows the more volatile series in a given period, and does that predict asymmetric excursions (VO-01, VOL-02)? \[Log\]

* **Tick-level reversal is partly mechanical.** In the uncertainty-zones model the traded price sits on a grid around a continuous efficient price. For one-tick moves, η = continuations ÷ (2 × alternations); η below ½ means traded prices bounce without any reversal in value. This needs trades, not candles. \[Papers\]
* **Both barriers in one bar.** When a bar touches the target and the stop, the order is unknown. Declare the rule (stop first is the conservative one) and report conservative and optimistic fills side by side. \[Papers, Comp\]
* **Zero-return turning points.** A small return can be a pause, a continuation or a reversal. Test small slope, change in slope and the prior excursion as separate features. \[Legacy\]
* **High, low and close converging.** Split the idea into range width, movement of the centre and confirmation of the endpoint, and compare with ordinary realised volatility. \[Plat\]

### 2.4 Drift

Drift exists as a small tilt at hourly to daily horizons and as almost nothing at minutes. Use it to skew quotes and to run one slow sleeve, never as a fast taker trade.

- **Holds, small.** The return of the last 4 h to 7 days continues over the next 1–24 h: 0.027σ per σ for 12 h on 12 h, positive in 18 of 29 rows and negative in none (TD-01). A 2σ move is followed by about 0.05σ more: a tilt, not a trade. \[Log\]
- **Holds, small.** Straight paths (high efficiency ratio) precede trends by +0.7 to +1.4 pp (PR-08). After a range-spike hour the next hour continues by 0.057σ (TD-05). \[Log\]
- **Fails.** Runs of closes reverse instead of continuing (TR-01). Sign chains are worth under 1 bp per bar (P-01). "Three of open, high, low, close rising" is not a trend signal (P-02, P-13). Breakouts of 1–7 day ranges do not continue (TD-02). Path features call the sign 48.6% of the time (PS-12). \[Log\]
- **It depends on the era.** Bitstamp BTC in 2012–16 rewarded strength near highs (+36 to +150 bp over 24 h). Recent hourly 16/64 trend had Sharpe 1.01, −0.40 and +0.17 in train, validation and test. Daily trend on 25 other markets earned Sharpe 0.05–0.53 in 2005–12 and lost at every lookback in 2013–20. \[Log, RevX\]
- **Benchmark.** Daily MA56 with inverse-volatility sizing and an efficiency filter had Sharpe 0.60 in 2024–26. Keep it as a comparison, not as established alpha. \[RevX\]
- **Form to test.** Volatility-scaled momentum squashed with tanh, over several horizons with equal weights. Average neighbouring parameters (12/48, 16/64, 24/96) instead of picking one. \[Maker, Log\]
- **Use.** A drift estimate enters the reservation price as a small term and decides which side a maker skips. The sleeve is T1, slow trend with pullback bids; its deciding test is whether the signals that never fill carry the profit. \[Maker\]
- **Open.** Do range expansion, volume ramp and efficiency together mark the start of a 60-minute trend better than any one alone (N-13)? \[Log\]

* **Levels against returns.** In your legacy table, σ-bands on price show Sharpe 0.47 to 0.85 and the same bands on returns −2.0 to −2.4. The numbers are unvalidated, but they frame the first event study: moves beyond 2, 2.5 and 3σ measured on levels and on returns, at several horizons. \[Legacy, Comp\]
* **New yearly high or low.** Test reversal and continuation side by side at 7 days and one month, and count repeated highs inside one trend once. \[Notes\]
* **The 6/20/60 whiteboard rule.** Buy when the 6-period measure is below both the 20 and the 60; sell when it is above both. The variable is not recoverable from the photo, so test it on moving average, residual, slope and volatility, with a flat zone and reversed twins. \[Sheets\]

### 2.5 Jumps

Shocks cluster like earthquakes. You can forecast that another is near, how long the danger lasts and roughly how big it may be, but not its sign.

- **Aftershocks.** After a 5σ shock the shock rate is 36 pp above normal in the next minute, 17 pp after 4–7 minutes, 4 pp after 32–63 minutes and normal after about two hours. The excess decays as lag^−0.67 on every coin (SE-01). \[Log\]
- **Faster than volatility.** Two or more shocks in 5 minutes raise the chance of a main shock within the hour by 15.7 pp at the same volatility and hour (SE-03). On BTC the hourly hazard is 25.9% within an hour of a shock and 7.5–8.6% after six hours (SE-07). \[Log\]
- **Size.** A shock twice as large has about 31% more aftershocks. The first shock of a sequence is not its largest in 22% of cases (SE-05). \[Log\]
- **Major events.** Moves beyond 5σ arrive about every 17.3 days and the gaps are memoryless (Weibull k = 1.02). A logistic model reaches AUC 0.60, with volume surge at odds ×2.49 and weekend at ×0.66 (T-08, T-08b). Only 18.1% of event days fall on weekends, against 28.6% expected (T-09). \[Log\]
- **Before a jump.** Volume ramps about 10% and the high–low range widens 5.5% per 10 minutes. Price does not drift toward the jump (−3.6 bp). The jump bar carries 4.3× normal volume (J10, J12–J14). \[Log\]
- **After a jump.** One- to two-minute jumps pull back slightly; 10-minute jumps keep going (V-09). Down-jumps retrace more often than they extend by 2.5 pp at 60 minutes (J15). A 1-hour fall of 10% is followed by a further 5% down 28–31 pp less often than by 5% up, on surviving coins only (P-25). \[Log\]
- **Contagion.** After a BTC 3σ minute other coins catch up 0.6–1.7 bp in the next minute (X2-c). With two other coins shocked, a shock here within 15 minutes is 4.8 pp more likely (SE-09). \[Log\]
- **Measure.** Flag jumps against bipower variation or an empirical quantile. A k·σ cut finds 4–7× more "3σ" drops than the true tail holds. \[State, Log\]
- **Use, untested.** After two shocks in 5 minutes, pull or widen quotes. Return on a schedule: half the excess shock rate is gone after about 3 minutes and three quarters after about 8 (N-11, N-12). Add the count of shocked peers to the risk axis (N-16). \[Log\]

* **Hawkes with a response delay.** Put a delay τ in the excitation kernel: a reaction cannot precede the time for information to travel, be processed and return. Fits without the delay are biased. On Bund futures 60 to 75% of events were endogenous. A fitted delay is not automatically network latency, and excitation is not causation. \[Papers, Comp\]
* **Size and intensity, not direction.** Forecast jump size and arrival rate separately from sign. The main way a jump-reversal trade fails is the next jump. \[Notes, Sheets\]
* **Shock anticipation.** Do jump clustering, volatility acceleration and liquidity deterioration together forecast large moves better than a volatility ratio alone? \[Notes\]
* **Crash proxies.** Negative skew (NCSKEW) and down-to-up volatility (DUVOL) as warning features, scored by false alarms, lead time and error in predicted size against a volatility-only trigger (CR-01). \[Desk, Reg\]
* **News-jump markets punish makers.** Where fair value moves on discrete news there is no gradual adverse selection. The wrong-side quote fills at once, so a passive quote sells event risk for a thin spread. \[UChi\]

### 2.6 Memory and mean reversion

Memory lives in volume, volatility and order flow. Price itself has almost none, and much apparent reversion is produced by the measuring stick.

- **Where the memory is.** Scaling exponents are 0.81–0.87 for volume and 0.87–0.92 for trade counts, against 0.46–0.50 for returns. Order signs are autocorrelated as lag^−0.5, while decaying impact keeps price close to diffusive. \[Agg\]
- **Real, below cost.** A short-horizon reversal shows in 10 of 10 coins (rank IC −0.035 to −0.087). It breaks even at 0.3–3.3 bp round trip, against about 10 bp of cost. \[Agg\]
- **Manufactured reversion.** Regressing "restoration" on the distance from an EMA returns random-walk slopes, within 0.022 of them on 132,480 BTC minutes. A moving average is a fixed lag filter and creates the pattern by itself. \[Agg\]
- **Relative value.** The gap to beta × BTC mostly does not close: 9 robust closings, 6 widenings, 759 inconclusive. Hedged fades lose at one day on 18 of 21 coins (X3-a, X3-b). \[Log\]
- **Asymmetry.** Rises fade and drops do not. Fading a σ-sized rise beat its null in 115 cells and lost in none; fading a drop won in 3 and lost in 17 (P-05). \[Log\]
- **Hit rate against mean.** After a close 2 sd under its average, up comes more often than down by about 10 pp while the mean return stays near zero (PS-13). A fixed target and stop scores the first number; a hold-for-h rule scores the second. Decide which the strategy is. \[Log\]
- **Levels.** High-volume nodes are revisited somewhat more (odds ratio 1.30, FU-VP01), but point of control, VWAP and absorption bars failed as magnets. Band rules made money on price levels and lost on returns. \[Log, Strat\]
- **Pairs.** In one competition data set 20.2% of 1,225 pairs passed ADF in sample and 2.8% out of sample, while pure random walks passed at 13.8%. Require a mechanism before a screen. \[Strat\]
- **Measure with care.** A negative AR coefficient is alternation, not OU reversion. Near φ = 1 a half-life needs a bootstrap interval. On ticks, η = continuations / (2 × alternations) below ½ means traded prices revert. \[State\]
- **Use.** Fade a residual, a parity or forced flow, not own price (M1, M2, M4). Judge M1 on the coin's price after the fill, since a residual also closes when BTC falls. \[Maker\]

* **Three numbers per reversion event.** The change in the residual, the change in the centre, and the executable return after entry. Only the price part pays an unhedged long. A centre frozen at entry is a diagnostic, not a better rule by default. \[Plat, Fund\]
* **Stationarity is not a trade.** ADF rejects a unit root under one regression. A Hurst value below ½, a variance ratio and a half-life are descriptions. An OU half-life belongs to a stationary residual, never to a trending price. \[Sheets, Papers\]
* **What reverts.** Mean-reverting order flow, volume or volatility does not make prices mean-revert. \[Papers\]
* **Recent plus remote memory.** Keep the recent path in order and summarise old history coarsely. Compare expanding, rolling and weighted windows on one volatility target (E23). \[Papers\]
* **Direction-history states.** Up and down patterns of length one to three, with probabilities shrunk toward the shorter history when a state is sparse. Your notes report about 55% across more than 25 datasets against a 65% target; neither figure was reproduced. \[Notes, Legacy\]
* **Memory from hidden parts.** An aggregate evolves on its own only if CA = BC for the lumping map C. Otherwise the eliminated components leave a memory kernel. Test aggregate history plus internal features against aggregate history alone. \[Fund\]
* **Still open.** Whether a 2 to 3σ move tends to produce an equal opposite move. Extremeness alone supplies neither a restoring force nor a horizon. \[Legacy\]

### 2.7 Volatility

Volatility is the one thing the notes forecast well, so it should set distances, sizes and limits everywhere.

- **Persistence.** After a quiet contraction, the next-6 h volatility ratio is 0.48, against 0.90 for control windows. After an expansion it is 1.50 against 0.88, and 1.54 against 0.95 over 24 h (PS-01, PS-03). \[Log\]
- **Forecast quality.** A HAR model with dollar volume reaches out-of-sample R² 0.728 for next-hour log variance (CLK-01). Volume shapes and path signatures lift a 6 h BTC forecast from R² 0.164 to 0.254 (PS-11). \[Log\]
- **Transfer.** The same mapping works on coins left out of fitting: R² 0.616, against 0.620 for a per-asset model (N-19). \[Log\]
- **Slow drivers.** Volatility has fallen about 13% a year, moves week by week with dollar volume, and is lower for older coins (V-28, T-01). \[Log\]
- **kσ is not k-sigma rare.** Seasonal, time-of-day σ spreads events evenly over the clock: the share in the busiest 4 hours falls from 0.40–0.59 to 0.18–0.29. It measures better and adds no edge. \[Log\]
- **Regimes by what stays fixed.** Derman sorts S&P implied volatility by index behaviour: range-bound (each strike keeps its volatility), trending (at-the-money volatility stays), jumpy (volatility rises as the index falls). Name the regime, then choose the rule. \[Derman\]
- **Overlays.** Volatility targeting moved mean Sharpe from 0.057 to 0.058 across 310 strategy-period pairs. It evens out risk, and it needs caps because it raises exposure after a quiet spell. \[Log, Strat\]
- **Build.** Run a bake-off of EWMA, HAR, GARCH(1,1)-t and a rough-volatility forecaster, scored by QLIKE against EWMA and HAR. \[State\]
- **Use.** With no options on the venue, long volatility means breakout-style exposure and short volatility means ladders and grids. The forecast decides where and how wide to rest. \[Maker\]
- **Open.** At equal realised variance, does oscillating volatility inside the window raise next-hour tail risk (VOL-03)? \[Log\]

* **Rough-volatility weights.** A two-parameter rough forecaster puts about ½ + H on the latest log-variance and slowly decaying weights after it. It beat HAR at one to four weeks in the reviewed work. On crypto it is a later challenger to EWMA and HAR, not a default. \[Comp, Fund\]
* **Q-variance.** In Orrell's challenge, variance conditional on the period's own return follows σ²(z) = σ₀² + (z − z₀)²/2 with z = x/√T. Reproduce it across coins and horizons with bootstrap bands. A parabola is not an edge. \[Sheets\]
* **Regimes as changes in predictability.** Track the rolling out-of-sample gain of a small model over a null, and test whether it marks usable periods beyond volatility and trend (E22). \[Papers\]
* **Tails break mixtures.** A Gaussian mixture has light tails, so good regime labels can sit beside wrong loss probabilities. A maximum-entropy fit gave the S&P 500 a Student-t with ν near 1.5 to 2. Test tail forecasts apart from label accuracy. \[Papers, Comp\]
* **Volatility exhaustion.** Does a volatility peak with falling sell pressure predict reversal? \[Notes\]
* **Coherence across scales.** Does agreement or disagreement between 1-, 5-, 15-, 30- and 60-minute signals predict later conditions? \[Notes\]
* **Spikes against shifts.** Compare rolling volatility, a change-point model and event rules by detection delay, false alarms and the risk that followed. \[Desk\]

### 2.8 Seasonality

Volume and volatility are seasonal by hour and weekday. Price direction is not seasonal at all. Sessions and clock choice are in 2.1; this subsection covers the recurring cycles.

- **Volume.** Hour of day swings 1.98× from peak to trough in 7 of 7 coins, and weekday 1.60×. Night (00–06 UTC) runs at 0.80× the rest of the day (T-04, VT-05). \[Log\]
- **US session.** The 09:30 ET hour is 1.31× the hour before it on NYSE trading days, 1.09× on NYSE holidays and 1.05× at weekends (CAL-02). The spike belongs to the equity market. \[Log\]
- **No calendar-day effect.** Turn of month, month end and expiry Friday each fail in 0 of 7 coins (T-04b). \[Log\]
- **No direction.** Return seasonality by hour, weekday and day of month is significant in 1, 0 and 0 of 7 coins. Cells picked in the first half earn −45.1 to +3.2 bp in the second, against an 18 bp cost bar (T-06, T-06b). Price levels show none either (T-05). \[Log\]
- **Residual.** After dividing by the hour-of-week factor, an hour effect in squared z remains in 5 of 7 coins out of sample (ST-01). Refit the seasonal factor on a rolling window. \[Log\]
- **Use.** A seasonality clock supplies expected volume and volatility multipliers for cost and risk, with no directional view. Widen distances and resize around the US open (V3), and test whether a session-aware ladder improves markouts at an equal fill rate. \[State, Maker, Strat\]

* **A spectral peak is not a cycle.** Test against surrogate series that keep volatility clustering, use rolling or multi-taper estimates, and keep centred or zero-phase filters out of anything live. Picking the strongest frequency after seeing the test period is strategy selection. \[Sheets, Papers\]
* **Compare sessions.** Set the US open beside other regional sessions and control for macro releases before calling an effect a US-open effect (P1-06). \[Sheets\]

### 2.9 Crowding and psychology

The notes hold little tested evidence on crowding. What they show is that chasing flow is punished and that the crowd appears as co-movement in the tails.

- **Chasing reverses.** Taker buying is followed by higher returns for a minute and lower returns over 15–60 minutes, within a coin and from BTC to the others. The 60-minute effect is robust on 19 of 19 coins (V-25, X5). \[Log\]
- **One market in a crash.** 47–58% of BTC's worst 5% of hours are also a coin's worst 5%, against 35–47% in the upper tail (X1-b). A broad crash makes another one 5.9 pp more likely within the hour (X4-d). \[Log\]
- **Herding as a one-sided push.** When every push inside a group is matched by a push back, the group's motion ignores its insides. Imitation breaks that symmetry, and the aggregate gains memory. \[Agg\]
- **Mean-field view.** Each agent needs only the distribution of the others, not who they are. Equilibrium couples a backward value equation to a forward density equation, and it changes when agents enter and leave. \[MFG\]
- **Who is on the other side.** Algorithms on Euronext Amsterdam fall into directional traders, opportunistic traders and market makers. About a third of registered liquidity providers behave as market makers. \[Cartea\]
- **Dumb and smart flow.** Market making pays against uninformed flow and loses to informed flow through adverse selection. \[151\]
- **Predators.** When a large trader's need to liquidate is recognised, others trade the same way first, then reverse into the overshoot. \[Oblój\]
- **Positioning rules to test.** Follow the flow with price confirmation. Fade a crowded trade only when positioning is extreme and there is evidence of exhaustion. In a 23-commodity study, trend regressions explain over 40% of speculative position changes. \[Tax\]
- **Decay.** Lead–lag from the S&P 500 to other indices fell from +6.4 bp to +2.0 bp at 15 minutes between 2005–12 and 2013–20. \[Log\]
- **Your own psychology.** The notes answer with procedure: freeze specifications, refit monthly and never mid-drawdown, never re-optimise in a crisis, and log every variant tried. \[Maker, Strat\]
- **Open.** Funding extremes, open-interest drops and token unlocks are specified and untested (EXT-01, EXT-04, EXT-05). \[Log\]

* **Why anyone pays you.** Fair value depends on who else is in the market. Interest sets how much flow exists; competition sets who captures it. High interest with little competition makes you a price setter. High interest with heavy competition makes you an error harvester. Low interest is either illiquid or crowded and dead. \[Idea\]
* **Three errors to harvest.** Information (the other side does not know yet), behavioural (it reacts badly) and constraint (it is forced: margin calls, rebalancing, mandates, need for immediacy). Constraint and behavioural errors dominate short horizons; information errors play out over longer ones. \[Idea\]
* **Errors are relative, and you are in the market.** You need to be less wrong than the other side by more than costs and your own impact. Judge a price against the exit you can get as the one who is exiting. \[Idea\]
* **Edges decay as others adapt.** In the UChicago case, round P&L fell from about $400k to $320k or less as bots sped up and spreads tightened. Smart-beta fund fees fell sharply through the 2010s as public factors became commodities. \[UChi, Sheets\]
* **Position inference is an inverse problem.** A network fitted to CTA positions can match them without identifying the rule. Align positions to publication time and test whether predicted position changes add return information after costs (ECO-01). \[Sheets\]
* **Hostile books.** Late in the same competition some teams emptied one side of a thin book and posted extreme prices on the other. In a real market that is abusive conduct. The defence is to send no market orders and rest no quotes in thin products you cannot value. \[UChi\]

### 2.10 Microstructure

Order flow explains most short-horizon price change, but explaining is not predicting. From a desktop the book tells you where to quote, not what to take.

- **The law.** Mid-price change ≈ β × order-flow imbalance, with β inversely proportional to depth at the best quotes. It explains about two thirds of variance at 10 s in US stocks. \[Agg, OFI\]
- **Stationarised OFI.** Taking logs of the queue sizes before differencing lifts same-interval R² from about 0.50 to 0.75 on Dalian coke futures. The paper then fades extremes of log-OFI, opening at ±24 and closing at ±12. \[OFI\]
- **Same interval is not a forecast.** Lag every feature and beat persistence first. \[Strat\]
- **What does predict.** On one day of BTC at 1 s, book imbalance moved the mid 0.64σ toward the heavier side over the next second, depth pulled from one side 0.41–0.46σ, and taker flow 0.17–0.20σ. One σ was about 0.35 bp (MB-07 to MB-09). \[Log\]
- **Microprice.** It is a quote centre, not alpha: about 1 bp better than the weighted mid at 10 s sampling. \[Strat\]
- **Impact.** Square-root in size: I(Q) ≈ Y × daily σ × √(Q / daily volume), decaying to about two thirds of its peak afterwards. The concavity comes from liquidity that grows with distance from the touch. \[Agg, Bench\]
- **What other algorithms watch.** 53 features predict the direction, price and size of an algorithm's next order. Own book imbalance, best-quote sizes, spread and intraday inventory lead. Wider spreads draw eager orders; higher volatility draws liquidity inside the spread. \[Cartea\]
- **Liquidity has three parts.** Tightness, depth and resilience, the speed at which price recovers after a flow shock. \[Oblój\]
- **Venue.** BTC spot sits at a one-tick spread, so the spread carries no signal there. Thin books are where spread capture lives: the old Bitstamp ladder earned +151 bp per fill, and copies with bar direction randomised still earned +111 bp. \[Log\]
- **A negative result.** Six years of COMEX gold, about 500 million trades and 110 features, showed no edge in tick-rule OFI, Kyle's λ or jumps. \[Strat\]
- **Use.** Record Revolut X and leader books now. Test imbalance and one-sided depth pulling on every book day and on futures with rank regressions, which do not blow up as the raw slopes did (N-17). \[Log\]

* **Queue race.** In a diffusion model of the two best queues, the chance the ask empties first tends to x/(x + y), the bid's share of displayed size. It is a toy: it ignores cancels, hidden size and deeper levels. \[Sheets\]
* **Hidden liquidity is not identified.** One observed up-move probability leaves a continuum of hidden bid and ask sizes. Trades, replenishment or cancels are needed to pin them down. \[Sheets\]
* **What the micro-price adds.** On a cointegrated ETF pair it beat a random choice of leg by about $14 a day and the weighted mid by about $1, roughly 1 bp. Compare mid, weighted mid, an imbalance regression and a fitted micro-price on the same future target. \[Comp, Papers\]
* **Why impact is concave.** Square-root impact appears when liquidity grows with distance from the mid. A constant-depth book gives linear impact (bench exponents 0.50 and 1.01). \[Bench\]
* **Tick size is a state variable.** When CME halved the EUR future's tick, η rose from 0.273 to 0.364. A tick change moves alternation rates, spread cost, queue behaviour and durations together. \[Comp, Papers\]
* **Fair value from the largest quotes.** In the competitions the midpoint of the largest resting bid and ask was the game's fair value. Treat it as a hypothesis about one participant and test the periods when that participant is absent. \[Desk, Plat\]
* **Simulator invariants first.** One reviewed order-book simulator matched sell orders against the ask queue. Check conservation of quantity and cash, queue priority and single-counted volume before trusting any policy trained on a simulator (E17). \[Papers\]

## 3. Signals & targets

Choose the target before the signal. Predict size, timing and fill outcomes, where the notes show skill, and ask direction only for a small tilt.

### Targets

| Target | Skill shown in the notes | What it should drive |
| --- | --- | --- |
| Next-hour realised variance | Out-of-sample R² 0.73; 0.62 on coins left out of fitting | Quote distance, size, stops in σ |
| Shock within 15–60 minutes | +15.7 pp after two recent shocks; +5.1 pp after widening ranges | Pull, widen, re-entry timer |
| Big move within 24 h | AUC 0.60 | Daily risk budget |
| High-volume spell: onset and end | Brier skill 4.8% and 14.1% | Session sizing |
| Direction over 1–24 h | 0.027σ per σ | Reservation-price tilt, slow sleeve |
| Direction from path or calendar | R² 0.0001; 48.6% sign accuracy | Nothing |
| Mid move over the next 1–30 s | 0.64σ from book imbalance, one day of data | Quote side and skew, once books are recorded |
| Markout after your own fill | Not yet measured | Everything a maker does |

### Rules for defining a target

- State one claim that could fail, with a trigger observable at its timestamp. A pivot counts only once it is confirmed. \[Log\]
- Score direction, magnitude and duration separately. \[Log\]
- Score "that way minus the other way". After a shock, calm makes moves rarer in both directions, and a one-sided count reads that as a signal. Where unchanged bars are common, use ups minus downs. \[Log\]
- Decide between hit rate (target and stop) and mean return (hold for h bars) before reading results. They disagree (PS-13). \[Log\]
- For a maker bid, the distribution that matters is the move after the occasions when the bid really fills. An unconditional forecast can be positive while those fills lose. \[RevX\]
- Name the price being predicted: the next executable mid, a future trade price, or a latent fair value. \[Conj\]
- Entry and exit are separate prediction problems. A high win rate can sit beside negative expectancy when exits create rare large losses. \[Tax\]

### Building signals

- **Central price.** Blend an immediate estimate from book, flow and impact with a structural one from history and cross-asset relations: P = α·g(X) + (1 − α)·h(Z), with α varying by asset and time (conjecture C2). Report a joint prediction region for the path, not only point accuracy. \[Conj\]
- **Standardise, then pool.** Volatility units and hour-of-week factors let one model serve many coins (N-19). \[Log\]
- **Squash.** tanh of volatility-scaled momentum stops sign flips on small moves. A reaction function such as R(x) = x·exp(½(1 − x²)) cuts exposure when a signal turns extreme. Compare both with plain clipping. \[State, Tax\]
- **Combine faint signals.** Many weak alphas are untradable alone. Weight each by its expected return after regressing out what the others explain, divided by its volatility, so redundancy is penalised (Kakushadze–Yu). \[151\]
- **Two signals.** The minimum-variance blend is w1 = (σ2² − ρσ1σ2) / (σ1² + σ2² − 2ρσ1σ2). \[151\]
- **Models.** Trees on wide causal features with gapped cross-validation win tabular tasks. A model tuned on one holdout scored 0.755 locally and 0.598 on the leaderboard. Daily online updates added 0.008 where most tricks added 0.001; use them for forecast models, not rule thresholds. \[Strat, Maker\]
- **Neighbours, not winners.** Average adjacent parameter settings instead of selecting the best one. \[Maker\]
- **Other people's orders.** The direction, price and size of the next order from each type of participant are predictable from public book state. \[Cartea\]

### Controls every signal must pass

- **Mirrored-bar null.** Reflect each bar around the previous close with probability ½. Of 3,032 direction rows on such copies, 4.4% passed 1.96 standard errors where 5% is expected. Early versions of three tests failed this check. \[Log\]
- **Twins and delay.** A sign-flipped copy, a random-time twin matched on hour and volatility, and a delay of 1, 2 and 5 bars. \[Maker, Strat\]
- **Explanation is not forecast.** A CNN-LSTM reached R² 0.935 on shuffled data. \[Strat\]
- **Count independent evidence.** ETH, DOGE and SOL correlate 0.55–0.84 with BTC, so four agreeing coins are closer to one result. \[Log\]

### Candidates the log calls small but consistent

Hourly momentum (TD-01), the change-point alarm (TD-03), regression-band breaks (P-22, P-23), a close 2 sd under its average with a small target and no tight stop (PS-13, N-15), a quiet market in which volume picks up (SE-08), and book imbalance, taker flow and depth pulling at 1–30 s (MB-07 to MB-09). \[Log\]

### Forecasts as distributions, and the value of an order

The second pass adds one object that the first version lacked: the value of an action, as opposed to the accuracy of a forecast. For a maker order a:

```latex
V(a) = P(\text{fill}\mid a)\,\mathbb{E}[\text{net P\&L}\mid \text{fill}, a] + P(\text{no fill}\mid a)\,V_{\text{no fill}}(a)
```

- **Reading it.** A positive unconditional forecast can lose on its actual fills. A cheaper order can be worse after missed trades. A slightly less accurate forecast can make a better decision if its errors fall in cheaper states. \[Fund\]
- **Define the forecast service.** Target, horizon, availability time, output distribution, eligible universe and scoring rule, fixed before outcomes exist. For execution the targets are fill probability, time to fill and markout given a fill. \[Papers\]
- **Proper scores.** Log-likelihood for densities, Brier for binary events, pinball loss for quantiles, CRPS for a whole distribution. Check calibration conditionally: in high volatility, in thin books and after jumps. \[Papers\]
- **Three accuracies.** Error on all opportunities, error given entry or fill, and net account P&L. A model can improve the first and damage the third when its largest errors sit where it trades biggest. \[Papers\]
- **Which target?** Next print, future mid, future executable price and a latent value rank models differently, and a last-trade copier wins against the next print. Audit the ranking across targets (E24). \[Papers\]
- **Keep distributions.** An average spread, holding time or fill delay hides the variance term. Carry the distribution until the decision needs an expectation. \[Papers\]
- **Combining.** Train an ensemble only on its members' out-of-sample predictions, and keep forecast vintage and outcome vintage apart. \[Papers\]

### Signal hygiene from the second pass

- **Five objects per candidate.** Information at decision time, target and horizon, action, accounting convention, baseline. A stationarity test is not an entry rule, a price reconstruction is not a forecast, and a model reward is not cash profit. \[Papers\]
- **What a strategy returns.** A forecast with uncertainty, mechanism, version and data-as-of time. Never an order, and never a claim that something was executed. The portfolio layer turns forecasts into targets. \[Sheets, Fund\]
- **Graded confidence.** Give each signal type a weight and set a minimum to open a trade, so weak signals move fair value and wait for a strong one. The UChicago winners used 0.90 for earnings, 0.60 for CPI, 0.40 for market prices and 0.20 for headlines, with a floor of 0.25. \[UChi\]
- **Anchor to the market.** In the same case, calibrating the valuation multiple to the first live price beat the handbook value, and blending model probabilities with market-implied ones stopped the model drifting. \[UChi\]
- **Metrics.** R² is not an accuracy percentage and can be negative. √MAE is not RMSE. AUC ranks; it does not calibrate. A 55% hit rate can lose and a 45% one can win. \[Plat, Sheets\]
- **Cost crossover.** Report the largest spread plus fee plus slippage at which the edge stays positive. \[Sheets\]
- **Model ladder.** Persistence or a zero forecast, then regularised linear, then modest trees, then sequence models, on identical forecast origins and data. More inputs can win on information and be credited to architecture. \[Papers, Sheets\]
- **Overlapping labels.** A 30-minute target sampled each minute shares most of its move with its neighbours. Purge by the label interval; shuffling is invalid. \[Papers\]
- **Order-book contests.** Train on the rows the scorer weights (the one supported change in the Connectome register, +0.0008). Do not smooth predictions afterwards (−0.003 to −0.012). Never read the mean of single runs as the ensemble score, and never report an oracle result as a deployable one. \[Reg\]
- **Output heads.** Identity for returns, softplus for volatility, softmax for states, tanh followed by a risk gate for position. \[Sheets\]
- **Rewards.** For any learned policy, report cumulative reward and realised account profit separately; a reward that pays for buying below a hypothetical equilibrium looks good before any price moves. \[Papers\]

## 4. Trading strategies

On a spot venue with 0 bp maker and 9 bp taker fees, two families fit: passive liquidity provision and low-turnover trend. Most textbook fades of a coin's own price have already failed in your tests. \[Strat, Maker\]

Separate four questions for any strategy: why it should pay (the economic mechanism), what it trades on, when (the horizon) and how it executes. An asset-class label is not an edge, and a predictive feature is not an executable trade. The mechanisms are persistence, reversion, carry, liquidity provision, information and structural relative value; overlays and machine learning are methods, not mechanisms. \[Tax\]

### The register

| Family | Evidence in the notes | Form that fits Revolut X | Status |
| --- | --- | --- | --- |
| Wick ladder (liquidity provision) | 2024–26 Sharpe 1.71 before accounting corrections, 1.17 at 5 bp trade-through, 0.63 at 20 bp. 2026 to 24 Oct: +2.2%, −5.4%, −11.0%. Loses 5.5–9.9 bp per fill on FX, indices, commodities and bonds. | One resting bid per coin at 12 × the 1-minute σ (floor 0.4%) under the last close; pulled after a BTC −3σ minute; maker take-profit; 4 h limit; no stop | Candidate 1. Needs the funded, marked replay first |
| Leader-anchored quoting | The minute-level BTC-to-alt taker trade had Sharpe −1.88 at 9 bp. Lead–lag is real and below cost. | Passive quotes centred on a leader venue's fair value; withdraw the exposed side when the leader reprices | Track 2. Needs recorded quotes |
| Slow trend with pullback bids (T1) | Daily MA56 with filters: 0.60. Hourly 16/64 failed validation. Trend on 25 other markets lost in 2013–20. | Long or cash; post-only bid at close × e^(−kσ), k from 0.5 to 1.5; exit when the signal turns | Lead sleeve, untested |
| BTC-residual reversion on alts (M1) | Own-price band fades: all 48 hold-out variants negative. The gap to beta × BTC rarely closes. | Bid when the residual z ≤ −2.5 on a MAD scale; take profit where the residual is zero; stop at −4.5; 24 h | Lead sleeve, untested |
| Squeeze release with a retest bid (V1) | "Squeeze, then expansion" failed as a forecast. The retest entry is untested. | After a confirmed close above a flat ceiling, bid at the ceiling for 12 h | Lead sleeve, untested |
| Cross-quote parity and peg quotes (M2, M3) | None yet | Bid the leg trading under parity; quote around 1.00 with a depeg kill switch | Structural. Needs venue books |
| Forced-flow reversion (M4) | Heavy-participation bounce: +8.6 to +13.9 bp at 6 h, not significant. Off crypto the maker version lost as much on the null. | Bids after a 3σ five-minute drop with perpetual open interest falling | Needs open-interest history |
| Two-sided market making | A simulated RL maker fell from Sharpe 31.5 to 3.0 at 2 bp of cost and below zero at 4 bp. | Avellaneda–Stoikov or GLFT with fills calibrated on the venue | After fills are measured |
| Order-flow signals (OFI, log-OFI, microprice) | Strong same-interval fit; forecasting value unproven | Quote placement first | Must survive a realistic delay |
| Cross-sectional momentum, pairs rotation | CAGR −14.6% and −14.2% | None without a short leg | Rejected as tested |

### Rules the notes draw from this

- **Where maker edge can come from.** Liquidity provision in a thin book; a stale or fragmented local price; a view strong enough to beat the selection of fills; patience on trades you would take anyway. Measure all four on fills that happen. \[Maker\]
- **The usual failure.** A 50–69% win rate with losers far larger than winners. A high-win-rate reversion strategy resembles selling insurance against a large persistent move; size it that way. \[Log, Strat\]
- **Combinations must earn their place.** Ladder plus liquidity-gap had Sharpe 0.81 and a −26.9% drawdown, worse than the ladder alone. \[RevX\]
- **No generic state map.** Range to mean reversion, bull to trend, bear to short is not supported. A state-routed portfolio scored Sharpe 2.20, −0.26 and −0.16 in train, validation and test. \[RevX\]
- **Quote the illiquid market off the liquid one, and do not make markets into news.** Both come from competition post-mortems. \[Strat\]
- **Two horizons.** A market maker with a longer-horizon signal can profit on fills that lose in the short term. \[151\]
- **An anchor that pulls.** The business plan's Intrinsic Value Engine needs a reference that price returns to. Beta × BTC did not provide one. Leader-venue fair value and quote parity are the anchors left to test. \[BP, Log\]

### For later, when the instruments exist

- **FX.** Carry, dollar carry, momentum and carry combined by minimum variance, moving averages with an HP filter, and triangular arbitrage only on executable bid and ask with every fee. Forward points follow the interest differential: F = S(1 + r\_quote × τ) / (1 + r\_base × τ). \[151, FX, Strat\]
- **Equities.** Twelve-month momentum with a one-month skip, residual momentum, low volatility, and cluster-neutral reversion. All need point-in-time data and a borrowable short leg. \[151, Strat\]
- **Options and volatility.** 57 option structures, volatility risk premium with or without gamma hedging, dispersion, variance swaps. None is available on a spot crypto venue. \[151\]
- **AMM liquidity provision.** Fees from noise traders minus impermanent loss to arbitrageurs, with an optimal exit rule. The economics match a resting ladder. \[AMM-LP\]

### Mechanisms and what would disprove each

The Fund Research Master sorts every candidate by the mechanism that would pay it. Use the last column as the first thing to test.

| Mechanism | Candidates | Main disproof |
| --- | --- | --- |
| Temporary liquidity displacement | Wick ladder, post-shock range, forced-flow reversal | Filled orders mostly precede persistent losses |
| Persistent flow or information | Slow trend, breakout retest, near-high continuation | Returns sit in the unfilled signals or in one bull period |
| Relative mispricing | BTC/ETH residual, pairs, cross-quote parity | The equilibrium moves instead of the price |
| Venue fragmentation | Leader-anchored quotes, cross-venue basis | The gap closes before your order can arrive, or is a standing basis |
| Volatility and liquidity prediction | Sizing, quote distance, permission, timing | No gain over simple controls at matched risk |
| Carry and risk premia | Funding, basis, FX and commodity carry, option premium | Financing, crash or hedge costs absorb it |
| Event information | Liquidations, macro news, migrations, rebalances | The information arrives after repricing |
| Structural and path features | Pivots, signatures, networks | Simple features on the same inputs explain the gain |

Source: \[Fund\].

### More candidates and verdicts from the second pass

- **Deciding when a rule is on.** Your notes' best guess at where a state model pays is in choosing when an existing rule is active, not in predicting each move. It is unproven. Recognising a variance break says nothing about direction, so test four uses apart: cut exposure, change holding time, change order aggression, pick a strategy. Each needs an exposure-matched control. \[Notes, Plat\]
- **Portfolio of strategies.** Estimate each rule's conditional return and the covariance between rules, then allocate across rules with costs inside the objective. First test whether the dependence between rules changes across states (H8, H9). \[Notes\]
- **Name the failure mode.** Reversion fails on a persistent trend or a jump, momentum on whipsaw, breakout on a false break, lead–lag on latency or a common factor, jump reversal on jump clustering, risk-off rules on false alarms. \[Notes\]
- **Basket against components.** In the competition casebooks the steadiest earner was the ETF against its basket, with the ETF as the mispriced leg. Put–call parity and box spreads died inside the option spread. On a spot venue the analogue is cross-quote parity (M2), and the legs are not atomic. \[UChi, Plat\]
- **SSA spread signal.** Enter when the reconstructed spread is stretched and the residual noise is small. Recompute the decomposition at every step on past data only: whole-sample SSA uses the future to rebuild the past. \[Sheets\]
- **Cascading extrema.** Constant step-downs between lows, bounces at projected levels and σ-bands inside segments were not supported on BTC and ETH in 2024–26. A random walk with the same volatility draws the same pictures. Rerun on bars with real highs and lows before retiring the idea. \[Runs\]
- **State-to-strategy map.** The frozen map of round 1.1 (band re-entry in quiet ranges, band limits in volatile ranges, boundary fades and breakouts, trend following in uptrends, OFF otherwise) has only run on generated data. When it runs on your candles, stress the frozen choices and do not refit. \[Runs\]
- **Legacy notebook rules.** The 26 rules (5/15/30 and 5/20/40 reversals, mean-return and sign-counter rules, min/max, zero-tangent, σ and quantile bands) are specifications to re-run. A Sharpe that jumps from 0.29 to 3.3 after "optimisation" and returns below −100% are accounting questions before they are results. \[Legacy\]
- **Three kinds of thing on one chart.** The "15 strategies" list mixes alphas (pairs, momentum, seasonality), execution algorithms (TWAP, VWAP, order routing) and search tools (ML, RL, genetic algorithms). Only the first kind is a hypothesis about returns. \[Sheets\]
- **Options, if added later.** A risk-neutral density from ∂²C/∂K² gives market-implied stress thresholds, not real-world probabilities. The Heston thesis can be rebuilt as one test: do surface residuals predict the next session's quote at executable prices? \[Sheets, Notes\]

## 5. Risk dynamics

Risk in these notes arrives in clusters and all at once: shocks follow shocks, coins fall together, and resting bids fill at the same moment. Overlays have cut drawdown in tests and none has added Sharpe.

### How risk moves

- **In time.** The hourly shock hazard on BTC is 25.9% within an hour of a shock and 7.5–8.6% six hours later. After an expansion the 24 h volatility ratio is 1.54, against 0.95 for controls (SE-07, PS-03). \[Log\]
- **Across coins.** When BTC has a 3σ down hour, other coins crash in the same hour 31–50% of the time (ETH 63%), against 0.7–1% normally (X4-a). Two dozen coins with similar BTC beta behave like one position in a selloff. \[Log, Strat\]
- **Joint fills.** Twenty resting bids of 10% of equity need twice the account's equity if they all fill, and shocks are when they do. The test of fills against an independent-fill model is still open (PORT-01). \[RevX, Log\]
- **Tails.** A kσ threshold understates how often extremes occur, and the archive holds survivors only. Size deep bids and per-coin limits on the tail beyond the worst loss seen, up to a near-total loss of a coin. \[State, RevX\]
- **Payoff shape.** Reversion and ladder books win often and lose big, like written insurance. \[Strat\]
- **Passive liquidity.** A liquidity provider earns from noise flow and loses to arbitrage flow. The loss is realised when the local price is misaligned with the reference price, which is the moment to withdraw. \[AMM-LP\]
- **Visibility.** Once a need to liquidate is visible, others trade ahead of it and then reverse. This matters as size grows. \[Oblój\]
- **Outside the price.** Stablecoin depeg, delisting, venue outage, a stale leader feed, a failed cancel. \[Fund\]

### What overlays did in tests

| Overlay | Result |
| --- | --- |
| Stops: fixed 1–3σ, trailing, break-even | They help only where moves persist. Better in 31 of 32 intraday-drop cells, still negative. No effect on hourly reversion or trend (t within ±0.6). On the crypto thin-volume-drop strategy a stop cut book Sharpe from −2.3 to −5.9. |
| 0.45% stop on the dip bracket | 37.6% wins and −2.06 bp per trade with it; 87.9% wins and +40.7 bp without, at 75% exposure and a 41% drawdown |
| Regime gates | None passed. Best paired t 1.6, mostly by trading less. 5 of 32 gates beat the ungated account in both later periods. |
| Inverse-volatility sizing | Donchian maximum drawdown −9% to −4%, Sharpe unchanged |
| Volatility targeting | Mean Sharpe 0.057 to 0.058 over 310 pairs |
| Book rules: −2% daily stop, drawdown brake, 3-loss kill switch | Never triggered, or no change |
| Machine-learning risk filter | Sharpe 3.30 in discovery, 0.13 out of sample |

An overlay cannot create an edge the entry lacks. It does change the payoff distribution, so evaluate the whole policy, and accept that a safeguard can be justified without improving Sharpe. \[Log, Fund\]

### Risk hierarchy

| Layer | What to measure | Control |
| --- | --- | --- |
| Trade | Planned loss, gap and slippage stress, MAE and MFE | Maximum size, exit policy |
| Inventory | Age, deviation from target, executable value, reserved units | Reduce adds, raise urgency, cap occupancy |
| Asset and cluster | Notional, beta, common-factor exposure | Concentration caps independent of forecasts |
| Portfolio | Volatility, drawdown and its duration, expected shortfall, joint stress | Gross and net exposure, loss budgets |
| Liquidity | Depth, participation, time and cost to liquidate | Capacity limits |
| Venue and counterparty | Assets held, withdrawal access, outage risk | Venue exposure caps, contingency plan |
| Model | Calibration, parameter and feature drift, P&L drift | Freeze, reduce, retire or retest by a recorded rule |
| Operations | Data gaps, clock errors, duplicate orders, mismatches | Fail closed for new risk, reconcile |
| Business | Fixed costs, runway, operating cash | Keep operating capital apart from strategy capital |

Source: \[Fund\]. VaR and expected shortfall are quantile measures, not worst-case bounds.

### Stress scenarios to run

All resting bids filling together in a BTC-led selloff, then a further fall; a coin collapse or delisting; a stablecoin depeg; spread widening with depth withdrawn; a venue outage while leaders keep trading; a failed cancel or replace; delayed or missing messages; a stale basis or FX rate; a restart with unresolved positions. \[Fund\]

### Limits to set before any capital

- Asset, cluster and venue caps; total reserved plus filled exposure; drawdown and loss triggers; maximum order age; liquidation horizon; stale-data and slippage tolerances; a named escalation owner. Use three levels: soft warning, hard no-add, emergency. \[Fund\]
- Kill switches for stale price or book, daily loss, limit breach, excess slippage, lost connectivity, unexpected position, high error rate and failed data checks. \[Strat\]
- Pausing new risk does not make existing positions disappear. Write the re-entry and reconciliation steps down. \[Fund\]

### Second-pass additions to risk

- **Two-speed risk.** A fast pre-trade gate on every order (notional, gross and net inventory, open orders, the worst case if every pending order fills, spread and depth, a stale-data cutoff) and a slow full-risk run (scenario repricing, factor split, expected shortfall, model uncertainty) that feeds limits and alerts. \[Sheets\]
- **Risk on what could fill.** Resting buys placed together can exceed capital while positions are still small. Run limits on possible fills, not only on confirmed positions. \[Sheets\]
- **Engine self-checks.** Zero positions give zero directional risk. Portfolio value equals cash plus marked positions. A long and an identical short net to zero. The attribution residual is logged and investigated, never dropped. \[Sheets\]
- **Several definitions of risk.** Mark-to-market variance, liquidation risk, capital shortfall, drawdown in purchasing power, funding, liquidity and model uncertainty. Lower volatility bought by hiding price discovery only moves the risk elsewhere. \[Sheets\]
- **Size on uncertainty.** Forecast confidence, data quality and parameter instability can justify a smaller position or none. A tiny variance estimate in a denominator must never license a large one, so hard caps stay independent of forecasts. \[Papers, Sheets\]
- **Sizing template.** Weight = clip(target volatility ÷ forecast volatility × state multiplier × signal, ±cap). Test each factor alone before combining. \[Notes\]
- **Volatility targeting buys before the jump.** A quiet spell raises exposure just ahead of a shock. Cap the multiplier and stress the lag. \[Papers\]
- **Reliability monitor.** Cut exposure when forecast calibration, input distributions or VaR exceptions drift. Disagreement between models is a candidate state of its own (H12). \[Notes, Fund\]
- **Joint stress in one unit of account.** Exchange default, a stablecoin depeg, collateral currency and coin returns can move together. A book that looks hedged in one unit can carry joint risk in another. \[Papers\]
- **Venue freeze.** In the UChicago case one manual session lost about $200k when the exchange froze with maximum positions on. Discretionary risk on a venue that can freeze is a tail you cannot flatten. \[UChi\]
- **Fitted tails are estimates.** A tail fit is not a maximum loss, and a Student-t ν near 2 undermines variance-based limits. \[Fund\]
- **In a crisis, stop.** Halt on a data gap, ledger mismatch, broken quote or venue outage, and do not re-optimise while it lasts. \[Sheets\]

## 6. Portfolio management

Start with frozen, transparent budgets and cash as an explicit position. Let an optimiser or a regime allocator in only after it beats those budgets out of sample at matched exposure. \[Strat, Fund\]

### Structure

- **Net once.** Each sleeve outputs a target exposure per coin. Net the targets into one account target q\*, and let one quoter work toward it. Sub-accounts do not remove concentration. \[Maker, Fund\]
- **Four layers.** Microstructure (seconds, inventory near flat), short-term (minutes to days), medium-term (days to weeks) and strategic (weeks to years). Each has its own target; reconcile them, their risk budgets and their execution at the portfolio level. \[Log\]
- **Tags and KPIs.** The business plan tags every strategy with its ideal market state, venue and capacity, and tracks four KPI groups: return, risk, probabilities and utilities such as liquidation speed and cost. \[BP\]
- **Hierarchy.** Locally optimal sleeve decisions do not add up to a firm-wide optimum when sleeves share capital and liquidity. That coordination problem is conjecture C5. \[Conj, Fund\]

### Allocation

- **Budgets first.** Equal risk per sleeve, then a slow shift toward sleeves with positive out-of-sample net markouts, shrunk toward equal. A sleeve whose live results drift from its replay beyond a declared tolerance pauses itself. \[Maker\]
- **Sizing.** Fixed risk or capped notional while researching. Kelly (μ/σ²) is a comparator only, because estimation error makes it far too aggressive. Per-asset caps stay independent of forecasts. Staking progressions change the timing of losses, not the expectation. \[Strat\]
- **Combinations must earn it.** Ladder plus gap, and 25% trend with 75% gated ladder, both did worse than the ladder alone. \[RevX\]
- **The later objective** puts costs inside the optimiser, under cash, concentration, beta, turnover and liquidation limits: \[Strat, Fund\]

```latex
\max_{w}\; w^{\top}\hat{\alpha} \;-\; \frac{\gamma}{2}\, w^{\top}\hat{\Sigma}\, w \;-\; C(w - w_{\mathrm{old}})
```

### Covariance and diversification

- **Risk arithmetic.** Portfolio volatility is √(wᵀΣw), never a weighted sum of volatilities. Estimate Σ from genuine out-of-sample sleeve returns on shared timestamps. \[Strat\]
- **How much coins diversify.** Basket turbulence relative to its parts is Ψ² = H + (1 − H)ρ̄, with H the weight concentration and ρ̄ the mean correlation. With coin-to-coin correlation of 0.56–0.59, an equal-weight basket of 20 coins keeps about 77% of a single coin's volatility by my arithmetic. \[Agg, Log\]
- **Hidden dispersion.** A calm basket can mask high dispersion among its members; whether that predicts later basket variance is untested (XAS-02). \[Log\]
- **Regime mixture.** Total covariance has a within-state and a between-state term (below). The identity does not show that state-conditioned allocation beats a static one. \[Fund\]

```latex
\Sigma \;=\; \sum_k p_k\,\Sigma_k \;+\; \sum_k p_k\,(\mu_k-\bar{\mu})(\mu_k-\bar{\mu})^{\top}
```

- **Optimise or not.** In one study none of 14 models beat 1/N consistently out of sample. Hierarchical risk parity avoids matrix inversion but ignores correlation between groups, so it over-allocates to an asset positively correlated with the other group. Schur-complement allocation spans the two: γ = 0 gives hierarchical risk parity and γ = 1 gives exact minimum variance. Code is in the `precise` package. \[Schur\]
- **Let the market inform Σ.** Cotton built covariance from implied volatility in the M6 contest and stood 7th of about 200 teams near the end. He ranks slow simulated experiments above that result. \[Schur\]
- **Common causes.** One paper argues that the best diversification drivers are the common causes of the constituents' correlations, and derives implied conditional portfolio volatility as a monitor. Its experiments cover equal weights only, and your own review lists four mathematical flaws in it (see the checks at the end of this section). \[Causal\]
- **Signed weights.** When weights or cash flows go negative, weighted averages lose their usual monotone properties. Duration with withdrawals is the paper's example. \[NegP\]

### Changing the portfolio

- **Transitions.** When a model update changes the target, blend old and new position paths: θ = (1 − w)θ¹ + wθ². Compare an immediate switch, a linear ramp, wait-and-switch and rolling cost-aware optimisation. Stress the case where the regime signal reverses before the transition completes (C1). \[Conj\]
- **Adaptation.** Change sizes and which frozen sleeves run. Do not rewrite rules after a loss. \[Maker\]

### Checks and corrections from the second pass

The exact minimum-variance weights for two blocks with covariances A and D and cross block B, before normalising:

```latex
x_A = \left(A - B D^{-1} B^{\top}\right)^{-1}\left(\mathbf{1}_A - B D^{-1}\mathbf{1}_D\right), \qquad x_D = D^{-1}\left(\mathbf{1}_D - B^{\top} x_A\right)
```

- **The companion vector matters.** Replacing A by its Schur complement while keeping an all-ones right-hand side solves a different problem, which is why codes with the Schur label disagree. The slides print one companion term the wrong way round. Use linear solves, not inverses. \[Papers\]
- **Why a hierarchy biases.** Three assets with equal volatility and pairwise correlation ρ should get a third each. Group two of them first and the weights become (1, 1, 1 + ρ)/(3 + ρ): 0.286, 0.286 and 0.429 at ρ = 0.5. \[Papers\]
- **A clean damping benchmark.** Scale both cross blocks by φ between 0 and 1. The complement then uses φ² and the companion vector φ. Choose φ on past windows and freeze it. \[Papers\]
- **Benchmark set.** Equal capital, capped inverse volatility, a shrinkage optimiser, a hierarchy and one defined Schur variant, on identical forecasts and rebalance times. Equal weight is a strong control because it estimates less. \[Papers\]
- **No-trade region.** Add a linear cost c·|w − w\_old| to the objective and small forecast changes stop triggering trades. Keep units consistent: a 30-minute forecast, an annual covariance and a one-off fee cannot be mixed. \[Papers\]
- **Choose parameters by neighbourhood.** Backtest objectives jump when a threshold adds one trade. Use a fixed, recorded search budget and the same random draws across candidates, then pick a broad stable region, not the peak. One reading of your "flood fill" note, the connected region of parameter space above a threshold, measures that; the note itself leaves the definition open. \[Papers, Sheets\]
- **Return adds, risk splits.** Across sleeves, return and inventory add exactly, while variance splits into a collective part and an internal part. That is the allocator's accounting and the reason a standalone Sharpe misleads. \[Parts\]
- **Reliability as an input.** Shrink dependence-sensitive allocation when cross-covariances are unstable, instead of trusting one fixed parameter (E18). \[Papers\]
- **Factor check on P&L.** Regress account returns on BTC beta and simple factors. Hedged performance can be far smaller than the equity curve suggests. \[Sheets\]
- **Control ladder.** Fixed rule, constrained static optimiser, short-horizon model-predictive control, scenario tree, and RL last. The Bellman target is the immediate consequence plus the continuation value, with an expectation over the next state. \[Sheets\]
- **The causal-PDE paper.** Your review finds four flaws: a weighted sum of variables is given a mixture CDF, a copula density stands where a derivative of the copula is needed, correlation follows a process that leaves \[−1, 1\], and conditioning is called causal without identification. Keep it as a speculative method, not a formula. \[Papers\]

## 7. Inventory dynamics & mechanics

Inventory is both risk and scarce capacity: an old position or a cash reservation can block a better trade before any fill happens. \[Fund\]

### The ledger

- **One account, one ledger.** Track free and reserved cash per currency, filled and reserved units per asset, orders in flight, position age and cost, target, liquidation cost and reconciliation status. Sleeve attribution is a view of that one account. \[Fund\]
- **Invariants.** After a signed fill Δq at price p, cash falls by pΔq plus the fee, units rise by Δq, and NAV = cash + units × mark. Reserved cash stays in NAV and leaves free cash. Keep a conservative liquidation value beside the valuation NAV, and report terminal positions. \[Fund\]
- **Reserve at submission.** Revolut X commits funds when an order is posted, so a backtest that assigns capital at the fill selects bids with knowledge of the future low. \[RevX\]

### Quoting around a target

The quote centre leans toward the netted target q\*, not toward zero. F is fair value, α an optional short-horizon price adjustment and Λ the inventory penalty in price units. \[Fund, MM\]

```latex
p^{\mathrm{res}}_t \;=\; F_t \;+\; \alpha^{\mathrm{exec}}_t \;-\; \Lambda_t\,(q_t - q^{*}_t), \qquad \mathrm{bid}=p^{\mathrm{res}}_t-h_t,\quad \mathrm{ask}=p^{\mathrm{res}}_t+h_t
```

- **Three levers.** Quote centre, width and size are separate; test each change alone. Avellaneda–Stoikov shifts the centre by qγσ²(T − t). A simple width rule is h = max(h\_min, c\_s × spread + c\_σ × σ). \[MM\]
- **Do not count alpha twice.** If the signal already set q\*, it should not also shift the centre without a specific model. \[Fund\]
- **Worked skew.** With a 20-point width and a cap of ±80 units, r = f − 10q/80. At +80 quote the ask only; at −80 the bid only. Quote normally below 40 units, lean between 40 and 70, and quote only toward flat from 70. \[MM\]
- **What it costs.** In simulation a linear skew kept inventory inside ±79 units for 99% of the session. In the note's own run, adding a taking rule cut P&L from about 2,300 to 1,600. \[MM, Bench\]
- **Pricing an incremental trade.** With break-even markup K and win probability P(m), the best markup solves m = K + 1/h(m), where h = −P′/P. The opportunity value of inventory sits inside K. \[Fund\]

### Account state to action

| Account condition | Response | Safeguard |
| --- | --- | --- |
| Reconciled, flat, cash free | Fund eligible entries by a frozen priority rule | Reserve before submitting |
| Below target | Add within cash, concentration and joint-fill limits | Count pending buys |
| Near target | Avoid needless turnover | No assumed need for two-sided quotes |
| Above target, or position aged | Cancel conflicting adds, reduce with declared urgency | Do not sell units reserved elsewhere |
| Stress, poor depth, near a hard limit | Cut permitted exposure and quotes under a written policy | Allow for stop gaps and executable liquidity |
| Unknown order, stale feed, ledger mismatch | Block new risk, recover the true state | An unacknowledged cancel has not removed the order |

Source: \[Fund\].

### Measuring it

- **P&L identity.** P&L = spread capture − adverse selection − inventory cost − overtrading. Do not subtract adverse selection again from P&L that already contains the price move. \[Bench, Fund\]
- **Markouts.** For each fill, s × (mid at t + h − fill price), with s = +1 for a buy, at 1 minute, 5 minutes, 1 hour and 4 hours. \[MM, Maker\]
- **Scorecard.** Eligible signals, quote time, acceptance, fill probability and size, cancel races, partial fills, missed signals, forced exits, inventory age. \[Fund\]
- **Exits decide the picture.** The dip bracket without a stop shows 87.9% wins with 75% exposure, a 41% drawdown and positions left open. Report inventory age and stranded positions beside the win rate. \[Log\]

### Ideas to test

- **Turbulence sizing.** The business plan's aeroplane rule: slow down in rough air. The test is widening quotes or cutting inventory limits after turbulence against a matched static size cut (EXE-02). \[BP, Log\]
- **Withdraw on misalignment.** A liquidity provider should leave a pool when its price and the reference price drift too far apart. The maker's version: pull resting bids when the local quote is stale against the leader. \[AMM-LP, RevX\]
- **How market makers behave.** Market-making algorithms on Euronext keep resting liquidity balanced and revert inventory to zero; directional ones trade with their inventory. \[Cartea\]
- **Order mechanics.** Acknowledgement is not execution, a replace can change the venue order ID, and a fill can arrive during a cancel. Count orders in flight against limits and never reuse funds from a cancel that is only requested. \[Fund\]

### Capacity and shared limits

- **Capacity is a resource.** Inventory blocks future trades as well as carrying risk. Value a sleeve after the slots, cash and hedge it occupies and the liquidation it forces elsewhere. Compare an inventory penalty based on risk alone with one that also prices lost opportunity. \[Plat, Fund\]
- **One reservation system.** Reserve capacity centrally across sleeves and resting orders. With limit L, inventory q, resting buys B and resting sells S, check q + B ≤ L and q − S ≥ −L separately. Never net resting buys against resting sells. \[Plat\]
- **Fixed slices.** The UChicago winners split a 200-unit limit into 150 for directional trades, 40 for arbitrage and 10 spare, and defined arbitrage inventory as exchange position minus directional position. Limit breaches and silent rejections stopped. \[UChi\]
- **Dealer view of the skew.** In the illiquid-goods model the quote midpoint moves by the slope S of the inventory value function, and the half-spread is competition w plus adverse selection ε plus its curvature C: bid markup w + ε + C + S, ask markup w + ε + C − S. The value function prices future chances to unload, not holding cost times average duration. \[Papers\]
- **Width in Avellaneda–Stoikov.** Inventory shifts the centre. The total spread, γσ²(T − t) + (2/γ)·ln(1 + γ/k), does not depend on inventory in that approximation. \[Plat\]
- **Four maker experiments.** MM-01: skew form under one cap. MM-02: maker only, then wide takes, then inventory-reducing takes. MM-03: fair value from a fixed anchor, mid, EMA, dominant-depth mid or queue-weighted price. MM-04: what explains the gap between quote variants (rounding, width mapping, inventory penalty). \[Reg\]
- **Small mechanics move P&L.** In the Prosperity log, two quoting variants earned about 3,500 and 2,800, but they differed in rounding order and in the anchor at once, so the gap cannot be attributed (MM-04). Keep size reduction and centre skew as separate switches and change one thing at a time. \[Desk, Parts\]
- **Hedge capacity.** A hedge instrument's limit can be smaller than the gross exposure it must cover, and a nominally hedged book then becomes infeasible. \[Plat\]
- **Spot rule.** The book starts in cash and sells only what it bought. An unfunded sale is never credited. \[Runs\]

## 8. Execution & order management

On this venue the exit role decides most of the explicit cost, and the fill model decides whether a backtest means anything.

### Cost by role

| Entry | Exit | Explicit fee |
| --- | --- | --- |
| Maker | Maker | 0 bp |
| Maker | Taker | 9 bp |
| Taker | Taker | 18 bp |
| Three taker legs |  | 27 bp |

These are base-tier rates; your notes record on 8 November 2026 that taker rates fall at higher 30-day volume. Trade only when the expected executable edge exceeds fees, spread, slippage and impact plus a margin for uncertainty. A zero maker fee is not zero cost: queue delay, missed fills, selection of fills, cancel latency and taker exits remain. \[Strat, Fund\]

### Orders on Revolut X

- **Entry.** A post-only limit, re-pegged by replace. Replaces are exempt from the 1,000 new orders a day and capped at 10 per second, with 300 active orders per account. Refreshing 280 orders takes at least 28 s, so quote a small liquid subset. \[Maker, Fund\]
- **Exits.** Take-profit as a resting post-only limit. Stop as a trigger order: assume 9 bp plus slippage, and remember a trigger is not a price. Time exit as post-only for a declared window, then market. \[Maker\]
- **State machine.** NEW, ACK, PARTIAL, FILLED, CANCEL\_PENDING, CANCELED, REJECTED, EXPIRED, and UNKNOWN leading to reconcile. Use idempotent client order IDs and reconcile at start-up and on every loop. \[Strat\]
- **Styles to compare at a fixed target.** Passive maker, immediate taker, time-limited passive with fallback, and urgency that escalates as inventory ages. Passive placement does not guarantee a better outcome. \[Fund\]

### Making fills honest

- **Conservative fills.** A resting bid fills only on strict trade-through. When a bar touches stop and target, the stop counts first. No take-profit credit on the entry bar. \[Maker\]
- **How much it matters.** One maker result went from +3.79 bp per trade with fills at the touch to +2.06 at 1 bp through and −8.72 when the bar had to close at the level (BT-12). \[Log\]
- **Accounting.** Reserve cash when the bid is posted, mark inventory through time, and fill at the limit price, never at the lower of limit and open. \[RevX\]
- **Four comparisons.** A taker twin, a random-time maker twin, a sign-flip null, and a ledger of what unfilled signals would have earned. \[Maker\]
- **Report.** Fill rate, net bp per fill, markouts at 1 minute, 5 minutes, 1 hour and 4 hours, the share of stop exits and their slippage, Sharpe with cash reserved. Give conservative and optimistic fills as a range. \[Maker, Strat\]
- **Calibrate live.** Paper fills cannot establish queue access. Small real orders can. \[RevX\]

### Scheduling larger orders

- **Almgren–Chriss.** With linear permanent impact, a risk-neutral trader does best at constant speed: TWAP in clock time, VWAP in volume time. Risk aversion front-loads the schedule. The solutions are deterministic and ignore feedback from the market. \[Oblój\]
- **Transient impact.** When impact decays, the optimal schedule depends on the decay kernel and is not robust to it. Optimal schedules can contain round trips, and an optimum that exploits its own impact model is a broken simulator. \[Oblój, Strat\]
- **Splitting.** A square-root cost alone favours not splitting. Adding a penalty for being detected gives an interior optimum of equal slices, N\* = (2λQ^1.5 / c)^(2/3) in the toy model of conjecture C3. \[Bench, Fund\]
- **Pace.** Let execution speed follow signal strength; accelerate when price moves against an implementation-shortfall order; cut participation when volatility spikes or the book thins. \[BP\]
- **A warning.** In the 2010 Flash Crash a volume-participation algorithm sold faster as high-frequency traders passed contracts between themselves. \[Oblój\]
- **Hide or announce.** Whether to conceal a large order or announce it depends on whether temporary or permanent impact dominates. \[Oblój\]

### Across venues

- **Lead–lag.** Normalise quote currencies first, because BTC-USDT, BTC-USD and BTC-GBP are different series. Record send, receive and acknowledgement times. Polling followed by forward-filling can fake a lead. \[RevX\]
- **AMMs.** Price impact on an AMM is a mechanical, state-dependent function of the bonding curve. Optimise in impact space, where the problem is pointwise, and route across exchange and AMM with depths that add. On ETH/USDC the optimal impact matched a linear book model while the order flow needed differed in large moves. \[AMM-T\]
- **FX conventions.** Left bid, right offer; a cross-rate bid and offer are built from the correct sides of the two legs; forward points are the interest differential. Needed before any parity trade or FX account. \[FX\]

### System shape, from the second pass

- **The loop.** Recover account state, process each completed observation once, form a target, reserve capacity, send an idempotent order, update from execution reports, and reconcile on a timer and on every reconnect. \[Plat\]
- **Journal first.** Append-only raw event capture, then sequence and clock validation, book reconstruction, features, policies, a pre-trade gate, the order manager and the ledger. Signal, risk and accounting definitions are identical in backtest, paper and live; only the adapter changes. \[Sheets\]
- **Measure the delay you trade with.** Decision to arrival to acknowledgement to fill, by venue and hour. Evaluate every signal after that full delay, not at observation time. \[Papers\]
- **Maker or taker by state.** Test whether a volatility or liquidity state picks the order type at the same target exposure. That is a different question from predicting returns. \[Papers\]
- **Several orders are not one.** Multi-leg trades are not atomic. Value every leg at executable prices and reserve all legs before sending the first. \[Plat\]
- **Markouts need as-of joins.** Join your own fills to the quotes that were live at each horizon, as an as-of merge does. \[Comp\]
- **Optimise what is measured.** Python for research and orchestration; compiled code only for a profiled bottleneck. A faster serialiser is worth little if the strategy is waiting on data, a rate limiter or a fill. \[Desk, Sheets\]

### Take out of the business plan

The plan's execution chapter lists decoy orders on the opposite side that are not meant to trade, fragmentation across accounts to disguise size, and nudging prices. The FCA pursues that pattern, large orders placed to mislead while smaller orders trade on the other side, as spoofing and layering ([Market Watch 67](https://www.fca.org.uk/publications/newsletters/market-watch-67)). Your later notes already say to use truthful executable orders and treat disruptive quoting as an integrity risk. Icebergs and randomised slicing are ordinary. I am not a lawyer; confirm the rules for each venue and instrument with counsel. \[BP, Fund\]

**Also drop, from the older trading notes.** The sandwich or MEV bot profits by front-running other users' swaps; your own compendium says to drop it because it harms them and can be treated as market abuse. Sniping tokens as they migrate between venues is a latency race against funded bots with a high risk of worthless tokens. Neither belongs in the firm. \[Comp\]

## 9. What the list leaves out

Your eight categories cover the trading loop. The notes spend as many words on what sits outside it, and that decides whether the loop makes money.

### 9.1 Research process and validation

- **One ledger for every variant.** Log failures as well as survivors and adjust for the search: deflated Sharpe, White's Reality Check or Hansen's SPA. The cross-asset board alone holds 2,457 tests. \[Strat, Log\]
- **Splits.** Chronological rolling windows with overlapping outcomes purged. The 2024–26 data has been inspected repeatedly and is now development data. Older unseen data tests transport; an untouched period plus a forward shadow run gives the verdict. \[State\]
- **Controls.** Sign-flip, matched random entry, delay, higher costs, dropping the best coin and the best week. Choose parameters from flat, broad regions, never a sharp peak. \[Strat\]
- **Scorecard.** Net return against an exposure-matched benchmark; drawdown and its duration; Sharpe with its t-statistic shrunk for autocorrelation; cost crossover; stability by asset, year and regime; calibration; stale-data and order-error rates. \[Strat\]
- **Promotion gates.** Defined, correct, reproduced, validated, shadowed, calibrated live, investable (G0 to G6). No single Sharpe or trade-count cutoff replaces them. \[Fund\]
- **Hindsight is not forecast.** The aggregation tests match behaviour in hindsight and many ran on synthetic data with planted answers. They validate their own setup, not a market edge. \[Agg, Fund\]

### 9.2 Costs, capacity and decay

- **Cost crossover.** For each strategy report the total cost at which its edge reaches zero. \[Strat\]
- **Capacity is a curve.** Measure net return as size rises, letting queue share, fill rate, impact and joint fills change. A thin-book ladder can work small and fail larger. \[Fund\]
- **Edges shrink.** The index lead–lag lost two thirds of its size between samples. Plan a weekly review of fill rate, alpha decay and calibration. \[Log, Strat\]

### 9.3 Systems and operations

- **One interface for replay, shadow and live.** Data, features, model, policy, portfolio, execution, ledger. The ledger never sees the model, so a forecast cannot quietly create profit. \[Strat\]
- **Same code, logged decisions.** The paper-trading runner once mapped the ladder to an older fixed-distance version. Share one signal implementation between replay and live, with timestamped decision logs. \[RevX\]
- **Rhythm.** Dry run, then a minimal-size canary with hard caps, daily reconciliation, weekly review, monthly stress and attribution. \[Strat\]
- **Keys.** Revoke the Binance key stored in plain text in your notes. Load keys from environment variables, with withdrawal disabled and an IP whitelist. \[Strat\]
- **Models as releases.** Versioned models and configs, a fixed refit cadence, rollback rules, isolation so that one strategy failing does not stop the others. \[BP, Maker\]

### 9.4 The business

- **Mandate decisions still open.** Whose capital (own, managed accounts, a pooled fund, or a partnership with an existing manager), investor category, domicile, permitted instruments, liquidity terms, custody, and numerical risk limits. \[Fund\]
- **Break-even.** AUM needed ≈ annual fixed operating cost ÷ (management-fee rate net of variable costs). If that exceeds tested capacity, redesign the strategy or the business before launch. Keep operating cash apart from trading capital. \[Fund\]
- **Track record.** Keep research, shadow and live series separate. Never splice the best historical variants into one record. Hold an evidence room of statements, reconciled accounts, frozen configs and exception logs. \[Fund\]
- **Sequence the ambition.** The business plan's exchange, banking, insurance and acquisition ventures stay as separate future options. The near milestone is a reproducible research process, a credible execution and ledger core, and independent review of one narrow mandate. \[BP, Fund\]

### 9.5 Legal, compliance and governance

- **Permissions.** Your notes record, as checked on 8 November 2026, that crypto AML registration is separate from fund-management permission, that being under an asset threshold gives no general registration-only route, that financial promotions have their own rules, and that the FCA expects the new cryptoasset regime on 25 October 2027. These are questions for UK fund counsel, not conclusions. \[Fund\]
- **Independence.** A solo researcher can design risk, valuation and audit functions. Claiming they are independent requires an actual independent arrangement. \[Fund\]
- **Market integrity.** See the last part of section 8.
- **Venue and counterparty.** Assets held on a venue, withdrawal access and outage recovery are risks with their own caps. \[Fund\]

### 9.6 What the theory is for

- **A source of hypotheses and features.** The lag-mixture view gives lead–lag and squeezing tests; force and inertia gives OFI and depth features; the conjectures frame transitions (C1), central pricing (C2), stealth schedules (C3) and hierarchy (C5). \[Agg, Conj\]
- **Its own rule.** Use the Fokker–Planck and Langevin framing, and claim a quantum effect only with a prediction that classical stochastic dynamics cannot make. \[Agg\]
- **Mean-field games.** They give a language for many small agents reacting to a distribution, including populations that change size. Nothing in the notes ties them to a tested trading rule yet. \[MFG\]

### 9.7 Corrections to carry into every summary

| Tempting statement | What the notes settled on |
| --- | --- |
| Every maker entry is adversely selected | Maker fills are selected events; the sign and size of the selection must be measured |
| Both sign directions profitable means a broken ledger | Liquidity and bounce mechanisms can survive a sign flip; audit the economics |
| A 2σ move is Gaussian-rare | Fat tails and seasonality change exceedance rates |
| Residual reversion is price reversion | A residual to a moving average reverts mechanically |
| State confidence is a probability | A model margin is not a calibrated outcome probability |
| Volatility targeting always cuts drawdown | It depends on leverage, caps and the metric |
| Thirty trades and t above 2 establish an edge | Independence, search size and the margin over cost decide |
| Touch means fill; a triggered stop means a fixed price | Queue, traded volume, gaps and order semantics decide |
| Forced liquidation is uninformed; a peg is hard | Liquidation can coincide with information, and pegs can fail |
| A high reconstruction R² proves forecasting skill | Strictly future targets and naive baselines are required |
| Stationarity proves a reversion trade | It describes a feature; price reversal after costs is a separate test |
| Fine slicing always lowers square-root impact | n·√(Q/n) = √(nQ) rises with the number of slices; a benefit needs impact decay, replenishment or completion risk |
| Any Schur substitution gives minimum variance | The companion vector, normalisation and split rule matter; one slide prints a term the wrong way round |
| The barbell maximises the printed objective | A two-asset check gives −0.25 at the barbell and 0 for a single asset; the proof fits a different objective |
| Aggregation lowers the mean | With fixed weights the mean is preserved; what falls is speed and turbulence |
| R² is an accuracy percentage; √MAE is RMSE | R² can be negative and is not a hit rate; RMSE is the root of the mean squared error |
| V(s) is the best of reward plus γV(s′) | With a random next state the continuation value is an expectation |
| SSA components are v·vᵀ | They are u·vᵀ, and the decomposition is recomputed on past data only |
| A profitable RL reward is a profitable account | Reconcile the reward with a self-financing ledger and terminal inventory |
| Open interest means liquidity; implied volatility means the move | Measure executable depth and spread; implied volatility is a model reading of option prices |
| Inverse-volatility products hedge rising volatility | They are short-volatility exposures with a daily objective |
| The MVRV Z-score divides by the spread's standard deviation | The standard version divides by the standard deviation of market cap; label a custom one as custom |
| XRP, MATIC and SOL are stablecoins | They are volatile large caps |
| A −35% jump leaves a 55% multiplier | It leaves 65% |

Sources: \[Fund\] for the first ten rows; \[Papers\], \[Sheets\], \[Plat\], \[Comp\], \[Legacy\] and \[Parts\] for the rest.

### 9.8 A research register that can say no

- **Statuses.** Backlog, specified, implemented, discovery, confirmation (a sealed holdout used once), paper, live candidate, live; plus negative and open-maths. No screenshot or abstract goes straight to confirmation. \[Sheets\]
- **Evidence tags on every claim.** Identity, conditional, reported, synthetic, hypothesis, rejected version, proposed control, verified run. No historical trading result of yours is a verified run yet. \[Fund\]
- **Five kinds of claim.** Theorem, statistical pattern, economic mechanism, trading rule, validated strategy. Most confusion in the notes comes from letting one stand in for another. \[Sheets\]
- **Contract before the data.** Question, assets, three periods, signal time, execution rule, verified fees, horizons, benchmarks, primary metric, bootstrap, pass rule and reject rule, all written before the confirmation data is read. \[Sheets\]
- **Anticipated disproof.** Each idea note states the pattern of results that would kill it and ends with four separate answers: maths verified, empirically supported, profitable net, operable live. \[Sheets\]
- **Six-part test of an edge.** An explicit hypothesis, a causal observable at trade time, a fair null, stable net economics, valid risk constraints, an independent replication. \[Sheets\]
- **Rejected means that version.** A new mechanism earns a new test. A renamed indicator or a new threshold after a loss does not. Repeated holdouts become development data, so treat 2024–26 as development and confirm on a protected or forward period. \[Fund\]
- **Failure records.** Say what failed, under which definition and cost model, and whether the failure was conceptual, statistical or operational. "Did not work" cannot be reused. \[Plat\]
- **Spend research where it resolves most.** Rank the next experiment by the uncertainty it removes per unit of cost. A cheap negative on a central assumption beats another tuned variant. \[Papers\]
- **Two queues.** Reproducing the ladder and discovering T1, M1 and V1 are different queues. Run both inside a fixed budget and do not promote a new idea on the strength of an old result. \[Fund\]
- **Open cards.** E13–E26 (distributional forecasts, fill-conditioned alpha, delayed excitation, tick mechanics, book conservation, Schur reliability, predictability state, memory, target audit, optimiser robustness), MM-01–04, RV-01–03, TR-01, SC-01, CR-01, C1–C5, SYS-01–08 and ECO-01–05. \[Papers, Reg, Sheets\]
- **Review roles.** Data, maths, alpha, sceptic, execution, risk, audit and decision owner, even when one person or a model plays several. A debate between models is not evidence, and no model gets authority over capital. \[Sheets\]
- **First month.** Week one: loaders, a ledger that matches hand calculations, three to five simple signals, one scorecard. Weeks two to four: reversion against momentum across assets, whether states are knowable at decision time, and one frozen confirmation period. \[Sheets\]

### 9.9 Engineering checks

- **Required tests.** A future-perturbation test on every feature. An independent cash ledger that equals engine equity. Zero-friction controls (constant price, random signals, sign flip, zero fees, a known synthetic stream). Limit fills that never exceed traded-through volume. Restart and resume. A sealed holdout that model selection cannot call. \[Sheets\]
- **Economic failure tests.** Turn the stress list in section 5 into replayable cases and add four: a timeout followed by a late fill, a duplicate event replay, a missing quote currency, and terminal liquidation into poor depth. \[Fund\]
- **Defects seen in borrowed code.** Validation drawn from the training sampler, midpoint fills with the bid and ask lines commented out, P&L rebuilt from proposed actions, a Sharpe of +∞ for an inactive run, and a shuffled train/test split in a ranked competition notebook. Borrow interfaces, not results. \[Plat, Papers\]
- **Bench discipline.** Every result records whether its data was real, synthetic, simulated or analytic. Synthetic loaders plant the expected answer, so a match there tests the code path only. The order-book and basket tests still wait for real data. \[Parts\]
- **Package layout.** Data, features, states, alphas, models, portfolio, execution, backtest, evaluation and research registry as separate modules; numbered notebooks that inspect and never own definitions; tests for causality and accounting beside unit tests. \[Sheets, Fund\]
- **Tools named in the notes.** hftbacktest for queue and latency research, Freqtrade for candle bots, nautilus\_trader or LEAN for event-driven work, vectorbt for sweeps. Their status is as your notes recorded it in November 2026 and was not re-checked. Pick the smallest engine that represents the experiment, with a ledger independent of the exchange adapter. \[Comp, Papers\]
- **Monitoring is not searching.** Collect data and watch risk continuously. Refitting thresholds or reallocating after new validation is a new version with a governance decision behind it. \[Fund\]
- **Four horizon layers, if the firm grows.** Micro (milliseconds to seconds, flat by design), short (minutes to three days), medium (days to weeks) and long (weeks and beyond), sharing one risk view, one allocator, one data platform and a liquidity buffer. A design in your notes, not a system. \[Parts\]

### 9.10 Business, products and learning tracks

- **Three ways to earn, in your own words.** Inevitabilities (events bound to happen), inefficiencies (currency, lead–lag, venue, relative-value and information gaps, liquidity gaps) and matching (providing liquidity), all in markets you can enter and leave. \[Idea\]
- **Tomorrow Markets.** Publish the environment contract (information, order types, limits, fills, impact, fees, latency, scoring, final liquidation), run one scoring rule on every code path, and isolate submitted code. \[Plat\]
- **Research workbench.** Select a run, see its data and assumptions, replay its orders and fills, inspect inventory and attribution, compare a baseline, and keep the rejected hypothesis. \[Plat\]
- **Analytics product.** The narrowest test is one customer, one data source, one decision and a report that improves it. The holding company, the fund, the education arm and the library are separate businesses. \[Plat\]
- **New lines as options.** The operating plan treats each venture as an option exercised only when its forecast, risk and control modules agree. Keep that discipline for anything beyond the first sleeve. \[Parts\]
- **Funding leads.** The grant and fellowship list in your notes is promotional and unverified, and several entries are credits or salaries, not cash. Check terms and eligibility at source. \[Sheets\]
- **Macro notes.** The seminar slides argue for higher equilibrium inflation, lower real growth, lower real Sharpe ratios and a weaker bond hedge. Use them as stress scenarios, not as minute-level signals. \[Sheets\]
- **Learning and career tracks.** Energy quant work (shape and volume risk, flexible assets), the Heston rebuild as a public project, and the practice curriculum by role. Your notes record that the ERP certificate in the old plan ended after 2021. \[Plat, Notes, Sheets\]
- **Reading order for the desk.** The competition write-ups first (Linear Utility, Frankfurt Hedgehogs, Rat Hunters, Une Baguette Fromage, Team Mythos), then Carver, Isichenko and Cartea–Jaimungal–Penalva. \[Plat, Comp\]
- **Keep physics separate.** The cosmology and zeta work stays in its own repository. Analogies generate hypotheses; they add no evidence to the trading programme. \[Sheets, Fund\]

## Sources

All 19 files were opened. The largest could not be read end to end, so the last column says what each tag rests on.

| Tag | File | What it is | What I read |
| --- | --- | --- | --- |
| \[Log\] | EVERYTHING.txt | Research hypothesis log, the 24 Nov 2026 results sheet and 14 topical registers (volume, volatility, trend, calendar, regimes, clocks, participation, relative value, portfolio, cross-asset, execution, derivatives, jumps) | Nearly all; the longest table rows were cut |
| \[RevX\] | EVERYTHING.txt | Revolut X strategy selection and state engine review | Main memo; not the 1 November supplement |
| \[Maker\] | EVERYTHING.txt | Revolut X maker strategy candidates, 8 Nov 2026 | In full |
| \[State\] | EVERYTHING.txt | Market State & Regime Detection, definitive version | Design rules, modules, features, breaks and tails, evaluation |
| \[Strat\] | EVERYTHING.txt | Strategies, Alphas & Trading Implementations, definitive version | Atlas, costs, sizing, implementation, validation, queue, lessons |
| \[Fund\] | EVERYTHING.txt | Tomorrow Capital Research: Fund Research Master | All sections, over two passes |
| \[MM\], \[Data\], \[Tax\], \[Bench\], \[Conj\] | EVERYTHING.txt | Market-making notes; data inputs and information clocks; strategy taxonomy (sheet 08); test bench report; the five conjectures | MM, Data and Tax in full; the finance sections of Bench; Conj in part |
| \[Papers\] | EVERYTHING.txt | Research Papers 1–14: forecasting, state, strategies, order flow, ML and signatures, portfolio and risk, derivatives, software, blueprint, microprediction and illiquid quoting, allocation checks, core signatures, latency and regimes, consolidated strategy map | Second pass. Papers 1–6 and 9–14 in full; 7 and 8 skimmed |
| \[Sheets\] | EVERYTHING.txt | Compendium sheets 01–05 and 09–11: foundations, states and microstructure, portfolio and execution, models and macro, research register, implementation roadmap, econophysics, options and live architecture; the knowledge-archive index | Second pass. In full |
| \[Desk\] | EVERYTHING.txt | Desk notes: RL and control, the Prosperity casebook, voucher strategies, rates and volatility questions, statistical arbitrage, research workflow | Second pass. In full; the long workflow file at headings only |
| \[Runs\] | EVERYTHING.txt | Completed runs: current-state engine, off-crypto verdicts, conditional strategy rounds 1.1 and 1.2, cascading extrema, review of the earlier siglab run | Second pass. In full |
| \[Reg\], \[Legacy\], \[Idea\] | EVERYTHING.txt | Experiment register and Connectome hypothesis register; legacy strategies and historical result labels; the "Fundamental idea" and "Our idea" notes | Second pass. In full, except the Connectome register: summary, status counts and decided families |
| \[Plat\], \[Comp\] | EVERYTHING.txt | Quantitative Trading Research and Platform Master; Quant Research Compendium (notes, strategies and sources) | Second pass. Platform master sections 7 and 9–15; compendium sections 4 and 11–13 |
| \[Parts\] | EVERYTHING.txt | The Collected Framework: Part I (at a glance), Part VI (working notes), Part VII (operating plan), Part VIII (synthesis), the corrections appendix and the test-bench conventions | Second pass. Parts I and VIII, Part VI chapters 20–23 and its status table, the appendix; Part VII in part |
| \[Notes\] | EVERYTHING.txt | Four collections of screenshot notes on regime, volatility and sizing models, with the Heston thesis rebuild | Second pass. Syntheses, hypotheses, priorities and trading experiments; the model-by-model sections at headings only |
| \[UChi\] | EVERYTHING.txt | UChicago Trading Competition 2026 write-up by the winning team (third-party text kept in your notes) | Second pass. In full |
| \[BP\] | TMRW\_Business\_plan.docx | Business plan: four layers, infrastructure, people, brand | Company summary, layers 1, 2 and 4; layers 3, infrastructure and governance by topic lines |
| \[151\] | Alphas.pdf | Kakushadze and Serur, 151 Trading Strategies (2018), 361 pages | Contents, plus the market-making, alpha-combo, FX-combo and crypto sections |
| \[FX\] | fx\_trading.pdf | Lehman Brothers Foreign Exchange Training Manual, 130 pages | Contents only |
| \[Agg\] | Aggregation\_theory.pdf, Aggregation\_theory\_4.pdf, aggregation\_theory\_2.pdf, aggregation\_part2.pdf | Your Aggregation Theory papers, July and October 2026 | Abstracts, the summary table, the markets section, Part II section 5 |
| \[Derman\] | risk-regimes\_of\_volatility.pdf | Derman, Regimes of Volatility, Goldman Sachs, January 1999 | The three rules and when to use each |
| \[Schur\] | Schur\_Complementary\_Portfolios\_2025\_\_slides.pdf | Cotton, Hierarchical Minimum Variance Portfolios | In full |
| \[Cartea\] | SSRN-id4442770.pdf | Cartea and co-authors, Statistical Predictions of Trading Strategies in Electronic Markets (2024) | Abstract, insights, feature list |
| \[OFI\] | 1-s2.0-S1877050921008917-main.pdf | Wang, Teng, Hao and Shi, statistical arbitrage on stationarised order-flow imbalance (2021) | In full |
| \[Oblój\] | 1712257123632.pdf | Oblój, Optimal Execution & Algorithmic Trading, 74 slides (2019) | Almgren–Chriss, transient impact and predatory trading slides |
| \[AMM-T\] | 6145286.pdf | Capponi, Coache and Muhle-Karbe, Optimal Trading in Automated Market Makers | Abstract, empirical set-up, conclusion |
| \[AMM-LP\] | ssrn-5456614.pdf | Bergault, Bieber and Sánchez-Betancourt, Optimal Exit Time for Liquidity Providers in AMMs (2025) | Abstract, contributions, numerical findings |
| \[MFG\] | notes-mean-field.pdf, 1912.11893v1.pdf | Ryzhik's mean-field game lecture notes; Claisse, Ren and Tan, Mean Field Games with Branching | Abstracts and openings only |
| \[Causal\] | SSRN-id4682446.pdf | Rodriguez Dominguez, A Portfolio's Common Causal Conditional Risk-neutral PDE | Abstract and closing remarks |
| \[NegP\] | DE101.pdf | Székely, Half of a Coin: Negative Probabilities | Opening and the finance section |

**Still not read beyond headings.** EVERYTHING.txt holds about 887,000 words, roughly 409,000 once repeated copies are removed. After the second pass on 29 November, what remains is: Parts II to V of the collected framework (the geometric framework, the market model, the five conjectures and aggregation theory in full, about 56,000 words, whose core the aggregation papers above already cover); sections 1–3 and 5–10 of the Quant Research Compendium; sections 1–6, 8 and 16 of the platform master; the model-by-model parts of the screenshot notes; the long version of the research-workflow file; most of the Connectome register's 120 families; and the reference registers. Papers 7 and 8 were skimmed. The business plan and the PDFs were not re-read.

**One outside source.** FCA, [Market Watch 67](https://www.fca.org.uk/publications/newsletters/market-watch-67), opened 28 November 2026, for the spoofing note in section 8.





Systematic trading research

Mark Brezina  ·  Tomorrow Capital Research  ·  Condensed edition  ·  29 November 2026

When a price falls below its recent range, temporary selling pressure and new information suggest different trades. The price may recover as buyers return, or sellers may keep pushing it lower. The research question is which explanation predicts the next executable price, at what horizon, and whether the move pays for the trade.

The notes give their clearest answer on market regimes. The November BTC and ETH study found enough variation across states to justify measuring risk and execution conditions. Its tests gave little support for using those states to choose a profitable strategy. The immediate research priority is to replay a small set of rules against credible alternatives, using the same capital, information and fill assumptions.

Findings that shape the next tests

Research record

Finding and implication

Legacy strategy notebook

Several price-band fades had positive reported Sharpe ratios, while the 1.5σ, 2σ and 3σ return-band fades had negative ratios. Test both continuation and reversal on the same events.

Regime and inventory studies

A jump-state portfolio went from a training Sharpe of 2.20 to −0.16 on test. Reducing exposure can reduce drawdown by itself. Give the unconditional strategy the same average exposure when evaluating a gate.

Connectome prediction challenge

Fine-tuning the stronger model on officially scored rows produced a small gain on a previously used evaluation set. A separate order-book decoder found stable numerical relationships, but their physical interpretation remains open.

Competition simulators

Conversion fees, component limits and the timing of fills explained which apparent price gaps could be traded. These cases supply worked tests for a replay engine.

Guide to the research

 Price and volume hypotheses

 Derivatives and physical markets

 Market states and volatility

 Trading competition cases

 Order books and execution

 Connectome results

 Forecasting and control

 Five research conjectures

 Portfolio risk and infrastructure

 Research sequence and sources

Evidence comes from the supplied text. Historical strategy figures, participant reports, literature results and proposed experiments retain their original status. The five conjectures remain open in their full formulations.

Trading hypotheses from prices and volume

The strategy catalogue groups ideas by the source of a possible return. Trend and momentum rely on persistence. A range fade or hedged spread relies on convergence. Carry pays for holding an exposure through time. Liquidity provision earns a spread while carrying inventory. News, positioning and forced flows can reprice an asset. “Swing” describes a holding period, and an indicator such as RSI specifies an observation. Each still needs a mechanism and an exit rule.

What the original notebook found

Rule family

Reported historical Sharpe

What to reconstruct

Mean return and sign counts

Original 0.29. Tuned variants 3.32 and 3.21. Sign counter 2.90.

Rebuild the trailing average, identify whether the 0.96 autocorrelation exit used prices or returns, and apply costs to the notional traded on each fill.

Moving average reversals

5/15/30 variant 1.64. 5/20/40 variant 0.88.

The first buys a bounce above the 5-bar average while the 5-, 15- and 30-bar averages are stacked downward. The two variants favoured different sample lengths.

Sigma bands and turning points

At 2.5σ, price fade 0.85. At 2σ, return fade −2.03. Min/max V2 1.80. Zero-tangent V1 2.21.

Score levels and returns on their own definitions. A flattening slope or local extremum becomes actionable only when past data confirm it.

The notebook describes 26 rule variants. Dates, cost treatment, leverage and annualisation are incompletely specified across the older tables. The filtered Markov row reports a three-year return below −100%. Reconstruct its cash and holdings before interpreting the number. Other candidates in the notebooks use session VWAP, on-balance volume, Bitcoin’s market-to-realised-value ratio and higher-timeframe trend filters.

Three experiments with a credible alternative

Low-volume drops. Identify declines of 0.3%, 0.5% and 1% over 1, 5, 10, 15 or 30 minutes. Rank volume against its trailing distribution. Match low- and higher-volume events on drop size, volatility, liquidity and hour. Measure forward returns over 1–60 minutes, then replay the tradable entries and exits with fees and missed fills.

Spread reversion. Fit a hedge ratio on past log prices or estimate factor residuals. Test residual stability and the time it takes a deviation to halve. Compare a rolling z-score with a past-only singular spectrum reconstruction. Price both legs, including hedge delay, borrow and timeouts.

Breakouts and event time. Compare continuation and reversal at the same confirmed range break. A directional-change clock records a turn only after price retreats a set distance from its running extreme. Compare overshoots, waiting times and forward returns with clock-time rules. Use session-matched controls for US-open, news and volume effects.

Market states and volatility

A state record describes conditions when an order could be placed. A transition forecast estimates what follows. The 8 November regime study asked whether acting on the state improved the account.

State modules in the design

Inputs and intended use

Data health and liquidity · M0–M1

On each event, check quote age, spread, depth, leader-venue basis, recent flow and order reconciliation. A stale quote or unknown position can block new risk.

Volatility, tails, breadth and breaks · M2–M5

At minute frequency, measure realised variance, jump intensity, BTC shocks, breadth, changes in correlation and variance breaks. Test effects on size, quote distance, simultaneous fills and portfolio tail loss.

Direction, reversion and latent regimes · M6–M8

At completed hourly updates, estimate trend, residual half-life and a small filtered regime model. Record confirmation lag and time since a break. Keep strategy switching experimental.

Calendar and path structure · M9–M10

Hour of week and the US open provide a baseline for volume and volatility. Shallow path signatures are candidate features. Record both observation time and time available.

What happened when states selected trades

Test in the notes

Evidence

Jump-state routing on BTC and ETH

Sharpe was 2.20 in training, −0.26 in validation and −0.16 on test. A bull/neutral filter on the 16/64 trend rule helped in validation but took test Sharpe from +0.17 to −0.08.

Historical Bitstamp wick ladder

Ungated versus bull-only Sharpe was 4.18 versus 2.11 in 2012–16 and 3.43 versus 2.48 in 2017–18. The reported gate reduced full-book Sharpe in both periods.

Wider gate search

Five of 32 gates beat the unfiltered account in both later periods before adjustment for multiple testing. A separate frozen BTC/ETH/SOL plan required 30 training trades per state and variant. All four states stayed off.

Tests for the state engine

Compare exponentially weighted variance, GARCH with Student-t innovations, HAR and rough volatility against the same future realised variance at one hour and one day. Score with QLIKE and log-variance error. Compare break detectors by delay and false alarms, and probabilistic states by Brier score and reliability. A fitted jump-model margin remains a score until calibrated.

Use the unconditional ladder, delayed state labels and block-permuted labels as controls. Count a pivot at confirmation, which the notes put roughly 21–23 hours after the turn for macro pivots. For allocation, test a declared change such as half-size bear-state bids against an equally exposed book on fresh data.

Order books and execution

A maker needs the price conditional on getting filled. A passive bid often fills precisely because sellers have arrived. A model that predicts the next midpoint can therefore forecast well and still leave the maker with a losing position.

From displayed depth to a quote

With best bid b, best ask a, and displayed sizes B and A, the queue-weighted midpoint rises towards the ask when the bid queue is larger. It is a reference price for comparison with the ordinary midpoint or a model fitted to future midpoint transitions.

m
w
=
aB + bA
B + A

r = f + ℓ − kq

(
p
bid
,
p
ask
) = (r − h, r + h)

Here f is estimated fair value, ℓ is a directional adjustment, q is signed inventory, k is a positive inventory penalty and h is the half-spread. A long position lowers both quotes, favouring sales and discouraging further purchases. Compare a fixed width with volatility-sensitive widths and calibrated Avellaneda–Stoikov or GLFT quotes. Reserve capacity for orders awaiting cancellation as well as resting orders.

What the data can identify. Displayed imbalance is a snapshot. Order-flow imbalance (OFI) also reflects changes to queues and quotes. Signed trades, cancellations and replenishment contain different information. Test whether OFI adds to a strictly future midpoint or fill markout after data and order latency. A queue-depletion model can predict which side empties first while leaving hidden volume on either side unidentified.

How to evaluate a maker. Reconstruct a sequenced book and track queue priority, partial fills, missed fills and forced liquidation. Compare fill rates, markouts at several horizons, realised spread and inventory P&L. For a buy, the markout is the later midpoint less the fill price. Reverse the sign for a sale. A candle touching a bid leaves its queue position and fill quantity unknown. Model the effect of that uncertainty on the result.

Executing a parent order

For a prescribed quantity and deadline, compare immediate execution, a time-weighted schedule, a volume-weighted schedule and a risk-aware scheduler at equal completion. Measure implementation shortfall against the decision price, including the opportunity cost of any unfilled balance. Stress participation, latency, impact decay and completion risk. On a cross-venue trade, the relevant lead is the time still available after the signal arrives locally.

A cost illustration in the notes assumes 9 basis points per taker fill. A 30 bp gross round trip then leaves about 12 bp after two fees, before slippage, spread and impact. When the replay already buys at the ask and sells at the bid, the execution prices already include the spread.

Forecasting and stochastic control

The choice of target can reverse a model ranking. In the illiquid-bond example, copying the last print looked accurate against the next trade. A multivariate filter did better against the simulated latent price. A trading forecast therefore needs a named target, a horizon, an information cutoff and a scoring rule.

Question

First comparison

Evidence to retain

Can returns or spreads be predicted?

Fit autoregression, ARMA or a seasonal model against zero return or price persistence. Test the stability of any equilibrium residual.

Future-return error and residual diagnostics. ADF tests a unit-root null. An MA model filters past innovations, while a chart moving average filters prices.

Is the distribution useful?

Compare an empirical distribution with quantile, density and ensemble forecasts. Train the combiner on out-of-sample member predictions.

Pinball loss for quantiles, CRPS or log score for distributions, and coverage in volatile or illiquid periods. Check the decisions near the trade threshold.

Does the path add information?

Encode time, log price, signed flow and volatility with depth-2 or depth-3 signatures. Compare the same channels as lags and interactions in ridge or tree models.

Held-out accuracy, runtime and economic value. Finite signatures can represent different paths identically. Preserve the level anchor when encoding a yield curve across maturities.

Does a larger model earn its complexity?

Compare linear and tree models with a temporal convolution, GRU or LSTM under the same data, search budget and latency.

Delay tests, ablations and errors on new dates. High R² on price levels needs a persistence benchmark. Fit scaling and feature selection inside each training window.

Learning a trading policy

Start with a finite inventory limit and a small set of quote actions. Backward induction on a simple model and a hand-written inventory skew give a benchmark for a learned policy. The state includes holdings, pending orders, prices and information actually received. Reward is the change in marked equity after fees, with any extra risk penalty recorded separately.

Model-based control needs a simulator that reproduces fills conditional on the chosen action. Off-policy evaluation from historical logs needs examples of the alternative actions. Compare Q-learning or actor–critic policies against the same feasible baseline, including terminal inventory. In a hierarchy, the slower allocator sets budgets and the faster agent places orders. Remove one layer at a time to attribute the result.

Bayesian sampling estimates uncertainty in parameters or latent states. Hawkes models estimate event clustering and response delays. Entropy, graph structure, Wasserstein distance and spectral features are candidates for detecting change. Compare each with a simpler volatility, correlation or persistence measure. The Q-variance study asks whether variance conditional on a period’s return follows a parabola across markets. Its first test is replication across assets and horizons.

Portfolio risk and trading infrastructure

A forecast becomes a position only after the portfolio manager accounts for capital, covariance, liquidity and existing orders. Two profitable signals can draw on the same BTC exposure or hit their bids in the same sell-off. Adding their individual backtest returns misses that shared risk.

Allocation and risk

Portfolio volatility is √(wᵀΣw), where w is the vector of weights and Σ the return covariance matrix. Compare equal capital, capped inverse volatility, shrinkage minimum variance, hierarchical risk parity and Schur allocation on identical signal returns. Assess turnover, concentration, weight stability and out-of-sample expected shortfall. Tail-sensitive or fractional Kelly sizing depends on the quality of the return and loss estimates.

Schur block elimination recovers the unconstrained minimum-variance direction under the requisite matrix and normalisation conditions. Hierarchical approximations, bounds and covariance estimation change the problem. A separate barbell example in the notes gives −0.25 for the proposed barbell and 0 for a single asset under the printed objective. Check the objective before adopting its suggested allocation.

One account across research and execution

System component

Accounting or operational requirement

Data and forecasts

Keep raw events immutable. Store venue, instrument, units, tick and lot sizes, exchange and receipt times, gaps and sequence numbers. Emit a dated forecast with its horizon and uncertainty.

Targets and pretrade risk

Net strategy targets. Check cash, gross and net exposure, correlated positions and possible fills on outstanding orders. A fast check enforces bounds while a slower risk process reprices portfolio scenarios.

Orders and fills

Give each order a stable client ID. Track submission, acknowledgement, partial fills, cancel requests and final state. Reconcile exchange orders, balances and fills on reconnect before increasing exposure.

Ledger and attribution

Reconcile equity to cash plus marked positions in a common currency. Attribute changes to market moves, fills, fees, funding, carry and hedging. Reprice nonlinear stresses and investigate the unexplained residual.

The ADA and TRX bot review found signals on unfinished candles, fixed trade sizes, local position flags that failed on restart and credentials in plain text. Its remedies were closed-bar decisions, venue-rounded quantities, exchange reconciliation and rotation of any exposed keys still in use. Deterministic replay of duplicate, delayed and out-of-order messages tests whether those fixes hold.

The WTECH concept extends this ledger into investor dashboards and institutional valuation, hedging, credit, insurance and management reporting. It remains a proposed product.

Derivatives and physical markets

A price difference becomes a relative-value trade only after identifying the contracts, financing and hedges that connect the two legs. Options, bonds and power contracts show three different ways that connection can fail.

Options and volatility

A European call pays the positive part of spot less strike at expiry. Profit also depends on the premium, financing and trading costs. Vertical spreads shape directional exposure, straddles and strangles carry volatility exposure, and calendars add sensitivity to the term structure. Track delta, gamma, vega and theta through discrete hedging, jumps and margin stress.

For European calls at one expiry, with a deterministic discount factor D, curvature across strikes gives a risk-neutral terminal density wherever the derivatives exist.

q
T
(K) =
1
D
∂²C(K,T)
∂K²

Fit decreasing, convex call prices to synchronised bid and ask quotes before taking the derivative. A risk-neutral 5% quantile prices tail states. Its frequency under actual outcomes needs a separate coverage test. Compare option-implied skew and term structure with historical or GARCH densities at matching expiries. For a variance-premium trade, attribute the hedged return to implied versus realised variance, hedge costs and losses on jumps.

Market

Research question and practical test

Rates and credit

Derive forward rates from discount factors with consistent compounding and accrual. Size curve trades by DV01, the value change for a one-basis-point rate move. Separate carry, rolldown, spread, FX and funding. Quanto CDS adds FX devaluation at default. XVA adds counterparty and funding exposures.

Commodities and positioning

Spot–futures basis reflects financing, storage and convenience yield. Track inventory, delivery location, roll and contract seasonality. Compare carry with momentum. Test whether published positioning predicts continuation or a crowded reversal, accounting for its release lag.

Power and flexible assets

Price shape and volume risk jointly from hourly load, generation and prices. A flat hedge leaves hourly exposure. Battery dispatch is bounded by charge, efficiency and cycle limits. Gas-plant value also depends on fuel, carbon, starts and ramps. Allow for negative power prices.

Macro and cross-asset value

Fit a price or spread to observable factors such as rates, inflation or commodity curves. Use release-time vintages and compare the residual with a simple carry or trend baseline. Aggregate holdings alone cannot identify the policy of an individual fund.

For pricing or calibration, compare Black–Scholes, Black–76, Bachelier or a fitted smile as appropriate to the contract. A rough-volatility or neural pricing surrogate must reproduce prices and sensitivities on unseen parameter regions. Monte Carlo, trees and finite differences offer different accuracy and runtime trade-offs.

Trading competition case studies

IMC Prosperity products make it possible to isolate a mechanism because their conversion rules, order limits or settlement terms are explicit. Preserve the season, product and simulator assumptions with each result. A reused path, a hidden bot or a change to matching can dominate a score.

Case

What the replay needs to capture

Stable and moving anchors

PEARLS and AMETHYSTS used a reference near 10,000 in their respective rounds. For BANANAS, STARFRUIT and KELP, compare a rolling mid, the midpoint of dominant depth and regression. The Kelp/Resin prototypes also changed ATR-based quote widths, inventory penalties and tick rounding.

ORCHIDS conversion

Compare the executable local sale with import cost at the foreign ask, including shipping and tariffs. Reverse the sides for export. Apply conversion timing, local fills and position limits to determine whether the trade can be completed.

GIFT_BASKET replication

One basket contains 4 CHOCOLATE, 6 STRAWBERRIES and 1 ROSES. Price all four legs on executable sides. From flat, a 350-strawberry limit allows 58 fully hedged baskets although the basket limit is 60. A persistent premium can survive when conversion is unavailable.

Coupons and vouchers

COCONUT_COUPON is a call with strike 10,000 in the cited round. Hedge filled units and report option and spot P&L separately. The Velvetfruit study proposed a smooth cross-strike time-value curve. A later competition account put typical IV deviations inside the spread, making the hedge-adjusted executable residual the test that matters.

Standalone making and flow

The Hydrogel sample centred near 10,000 and showed little linkage to Velvetfruit. Test inventory-aware making before a pairs trade. Where rounds revealed counterparties, use identities only from the moment of disclosure and value subsequent fills against a common reference.

Why a holdout matters. In one Prosperity 4 retrospective, 20.2% of 1,225 candidate pairs passed an in-sample ADF screen, versus 2.8% out of sample. A simulation with independent random walks also produced apparent discoveries. This is a reason to archive every pair tried and check repeated price paths before reserving a round for evaluation.

Other competition lessons. A UChicago case combined ETF conversion and fundamental repricing after news. Executable option gaps disappeared inside the spread, and separate position budgets prevented silent order rejections. ADIA’s structural-break challenge rewarded variance-change features at supplied boundaries. An online detector also has to discover the boundary and pay its detection delay. Kaggle, FinRL and Optiver examples add sequence splits, scoring rules, runtime limits and inventory constraints to the simulator specification.

Connectome results on encoded order books

The Connectome register contains 120 hypothesis families covering two encoded instruments, two targets, the scoring mask and model deployment. A family may contain many feature variants, horizons and seeds. Only one comparison was labelled supported. Thirty-nine families were proposed, 20 unresolved, 18 had evidence against the tested version, and 14 were inconclusive. The remainder were descriptive, implemented without a returned result, confounded, oracle-only or awaiting reproduction.

Results that change the next experiment

Comparison

Recorded outcome and interpretation

Is there one physical book ordering?

The same median order appeared across 22 price columns, but only 67.26% of held-out rows for i0 and 67.11% for i1 followed it strictly. A numerical rank leaves the physical side, tick distance and queue position uncertain.

Does lagged volume add information?

Column v17 predicted v14 beyond v14’s own persistence. Held-out incremental R² was about 0.187 for i0 and 0.117 for i1. The 10,000- and 30,000-transition repeats reused the same 30-train/20-held-out sequence split. Actual queue transfer remains unverified.

What predicts the sum of the two targets?

A single numerical gap gave R² of about 0.024–0.030. All prices gave 0.210–0.217, and adding wider state and changes gave 0.241–0.248. These are regressions on the sum. Competition scoring uses the two target predictions separately.

Did calibration improve the submitted model family?

Fine-tuning the base GRU output head on officially scored rows raised the ensemble’s pooled weighted Pearson score from 0.645729 to 0.646531 on 300 previously used sequences. The reported interval for the +0.000802 change was +0.000455 to +0.001130, conditional on fitted seeds.

Did more complex rules help?

Changing regime context scored 0.623985 against 0.627127 for constant context. Hard event-based holds, fixed smoothing and small i1 residual additions failed to improve their comparisons. The 5,000-sequence run changed the training recipe, so it did not isolate the effect of more data.

What would resolve the open questions

Recover the stronger base model’s configuration. Match inputs, optimiser, sequence exposure, masks, seeds and inference budget. Average member predictions first and recompute the official score on the same eligible rows. Then change one feature or architecture at a time. The latest 16-sequence research check had previous target exposure, so a fresh sequence set is needed to estimate generalisation.

The decoder, the forecasting competition and an executable trading strategy have different outcomes. A reproducible column dependency can guide feature design while leaving the trading interpretation and net P&L open.

Five conjectures for systematic trading

The five conjectures link a change in one portfolio to the allocation of capital across a firm. Each has a restricted version that can be tested or solved, and an additional condition that makes the full question difficult.

C1  Reallocate after a model change

When a new model replaces an old one, start at the realised price, inventory and pending orders. The proposed transition blends the old and new target paths with a weight between zero and one. Compare immediate switching, a linear ramp, waiting and a rolling cost-aware transition under the same shocks. Measure turnover, interim risk and unfinished quantity at the deadline, including a second regime change before completion.

C2  Estimate a central price and joint future paths

For four or more interacting instruments, blend a book-and-flow estimate with a historical or structural estimate. Allow its weight to vary by asset and time. Specify a future midpoint, an executable quote or a latent value with an observation model. Compare both components and the blend against persistence. For multiple linked assets, assess simultaneous path coverage over at least five steps, interval width and the effect of the trader’s own orders.

C3  Minimise execution cost and information leakage

Split a required parent order over time, size and eligible routes. Model impact, fees, risk while waiting and the cost of missed completion. Give information leakage a measurable meaning, such as an observer’s improvement in predicting the order’s sign or size against background flow. Compare with fixed schedules at matched completion and report the trade-off between shortfall and detectability. The notes credit Lorenzo M. Zorzi Chiarioni with an earlier response whose assumptions still need identifying.

C4  Optimal policies in an interacting market

Also called Conjecture X, this question starts with a finite-horizon, fully observed decision process. Backward induction gives a benchmark policy. Add continuous state, regime jumps, partial observations and interactions between agents in steps. State the information available, admissible controls and reward assumptions at each step. Existence of a single-agent feedback policy, convergence of a numerical method and existence of a multi-agent equilibrium are distinct results to establish. The mean-field version couples a value equation to the changing distribution of agents.

C5  The Final Problem

Strategy, hedge, risk and execution desks share capital, liquidity and exposures. In a first model, each desk has a concave objective and consumes some of the common budget. Under convex feasibility and suitable duality conditions, shared shadow prices can coordinate local choices. Compare their combined allocation with a central solution. Then introduce shared covariance, netted trading, private information and price feedback to find where the alignment breaks.

Research sequence and source guide

Start with tests the available data can settle. Minute bars can show whether a drop tends to reverse. Estimating the chance a resting bid fills requires time-ordered quotes, trades and a queue model.

Stage

Deliverable and decision

1  Establish a trustworthy replay

Define instruments, event and availability times, fees, order limits and fill rules. Reconcile a hand-calculated round trip and a partial fill. Alter future data and verify that earlier features and decisions stay identical.

2  Test the underlying signal

Predeclare the horizon and rejection criterion. Use common chronological splits across assets, purge overlapping outcome windows and fit all transformations on training data. Compare against cash or persistence, sign-flipped and exposure-matched random entries, and delayed execution.

3  Add risk and execution

Hold the signal fixed when testing state gates, position sizing or execution schedules. Report net bp per trade, turnover, fill rate, markouts, portfolio Sharpe, drawdown, expected shortfall and the capital actually exposed. Bootstrap time blocks with all assets together.

4  Confirm and operate

Freeze code, data versions, parameters and costs. Record every trial and account for multiple comparisons. Use an untouched period, then forward shadow or paper operation to check timing, order handling and reconciliation.

Where to find the original experiments

E01–E12 cover return and volatility baselines, trend, residual reversion, low-volume drops, regime gates, OFI, microprice, signatures, allocation, execution and reinforcement learning.

E13–E26 add distributional forecasts, fill-conditioned returns, delayed Hawkes models, tick mechanics, order-book conservation, Schur allocation, core signatures, curve prediction, pricing surrogates, predictability as a state, recent versus remote memory, target choice, changing opportunity sets and optimisation robustness.

Other registers. P0–P3 organise platform integrity, intraday ideas, risk and longer-horizon mathematics. SYS-01–08 cover options densities, surface states, moving averages, neural activations, P&L reconciliation, order recovery, two-speed risk and framework comparisons. Connectome H001–H120 records outcomes for each encoded-data question. The index to Kakushadze and Serur’s 151 Trading Strategies groups 174 entries across 18 categories.

Further leads. The notes use Qlib, vectorbt, LEAN, NautilusTrader and hftbacktest for different research and replay tasks. Mathematical extensions include rough differential equations, stochastic PDEs, optimal transport and action principles. Cosmology analogies, grant and firm lists, and historical regulatory links are background leads in the original source.

Sources named in the notes

Original research notes   ·   Order book events   ·   Optimal execution
Rough volatility   ·   Option-implied state prices   ·   Schur allocation

Mark Brezina  / 


# Tomorrow Capital — Research Notes, Compressed

Nov 29, 2026 · @Mark

## Summary

Across about 250 tested hypotheses, the notes show crypto **risk** is forecastable (volatility, volume, shocks, contagion) but **direction** mostly is not after 9 bp taker fees. The firm's edge should come from liquidity provision and risk-aware execution, not price prediction.

The notes compress to one thesis, already written in your "fundamental idea" page: *edge = expected exit price given future counterparties − entry price − own impact − costs*. You profit from three kinds of counterparty error (information, behaviour, constraint), and from three activities: holding through market inevitabilities, correcting inefficiencies, and matching (making markets).

| Status | What it covers |
| --- | --- |
| Holds (robust, multi-asset) | Volume–volatility link, volume long memory (d ≈ 0.5), volatility persistence, shock clustering (Omori law, p ≈ 0.67), crash contagion, US-open volume spike, older coins calmer, low-volume jumps give back more, high-volume price areas revisited |
| Real but below costs | BTC→alt catch-up (≈1–2.6 bp), index lead–lag (+6.4 → +2.0 bp), flow-vs-price disagreement (<0.3 bp), futures→spot lead (0.2–0.3 bp per step) |
| Rejected as tested | 2–3σ own-price fades, thin-volume drop reversal, cascading extrema phases, daily trend off-crypto 2013–20, cross-sectional momentum, regime gates, US-open direction (≈52%), return seasonality, POC magnet, breakout volume |
| Only live candidate | Passive 12σ wick ladder (Sharpe 1.71 reported, 2026 YTD +2.2% base / −11.0% at 20 bp trade-through), pending a funded, marked replay |

**What to build next:** a single ledger-driven engine where sleeves emit target exposures, a portfolio layer nets them once, and one maker quoter executes. Then promote sleeves one at a time through gates (defined → correct → reproduced → validated → shadowed → live).

## 1. Data & features

The biggest data gap is that you run on OHLCV, but your only surviving edges need trades and order books. Start recording Revolut X and leader-venue (Binance) books and trades now, because they take weeks to build up.

**What you have or planned**

- Binance 1-minute OHLCV (26 assets, 2021–26) plus taker-buy volume; Bitstamp BTC 2012–18; FX, index, commodity and bond CFDs 2005–20 (Oanda mid prices, tick volume).
- Derivatives: funding, open interest (5-minute history), basis snapshots. Macro: FRED with vintages, ECB FX, a gold proxy.
- Planned but not collected: news and social feeds (CoinDesk, Whale Alert, key accounts), Discord ingestion, on-chain data (MVRV), long/short ratios.
- Your 37-feature OHLC table: O/H/L/C/V diffs, ranges (H−L, H−C, C−L, C−O), their changes and volatilities, and 3/5/7/10-step sign indicators.

**Rules the notes settled**

- Every value carries `observation_time` and `available_at`. Only use it when `available_at <= t`.
- Difference daily or slow releases on their own updates, then carry them forward. Never difference a forward-filled minute series.
- Gaps stay gaps. Never replace NaN with zero.
- Use completed higher-timeframe bars only. Express lookbacks as durations, not bar counts.
- Keep quote notional, base volume and trade count separate. USD, USDT and GBP books are different exposures.
- Universe must be point-in-time: listings, delistings, dead coins (LUNA, FTT). Today's survivors flatter every tail estimate.
- Thin coins (AURORA 36% zero-volume minutes, CRO 30%) create stale-price "lead–lag". Filter them out or flag them.

**Features worth keeping, by evidence**

| Feature family | Use |
| --- | --- |
| Seasonal-adjusted relative volume, volume spell age, recent shock count | Risk and shock forecasting (strong) |
| Range expansion, volume ramp, acceleration, path efficiency, bar-to-bar gaps (last 5–15 min) | Shock and trend precursors (strong) |
| Seasonal (hour-of-week) σ, bipower variation, EWMA/HAR realised variance | Correct volatility units |
| BTC/ETH beta residual, cross-coin shock counts, breadth | Cross-asset risk and relative value |
| Book imbalance, depth pulling, taker imbalance (seconds) | Quote skew for a maker (one day tested) |
| Volume-at-price nodes (1-day and 30-day profiles) | Level magnets, small effect |

**Add**

- A quote and trade recorder with exchange time, receive time and sequence numbers, for Revolut X plus Binance and Coinbase.
- Point-in-time instrument metadata: tick size, lot size, fee tier, eligibility.
- Gold or index data, to settle the open "is gold the exception" question and run the US-open tests on indices.
- Liquidation feeds and ETF flow data as forced-flow features, which fit your constraint-error thesis.

## 2. Market dynamics

The pattern across all ten sub-topics: crypto has strong structure in *how big* and *when* moves happen, and almost none in *which way* they go. Sizes below are before costs unless stated. 0.05σ on an hourly BTC bar is about 2–3 bp, far under a 9 bp taker fee.

### 2.1 Time: sessions, days, event clock vs time clock

- **Holds:** volume peaks at the US open (1.57–1.85× other hours, follows the NY clock through DST, 1.31× on trading days vs 1.09× on NYSE holidays). Hour-of-day volume swing 2×, weekday 1.6× (peak Monday, trough Saturday). Weekend volume is 0.52× and absolute returns 0.71×. Big moves are rarer on weekends even after adjusting for volatility.
- **Fails:** US-open direction (47.7–48.7% hit rate), gap-down sessions, day-of-month and expiry-day volume, signed return seasonality (none clears 18 bp out of sample).
- **Clocks:** dollar bars cut excess kurtosis from 37.9 to 20.9 but add only 0.5% to volatility forecasts. Scaling is clean (H ≈ 0.48) with no multifractality. Price variance scales with dollar-bar size^0.96.
- **Asset age:** doubling a coin's age goes with about 15% lower volatility across coins. That survives a liquidity control, but within a single coin over time it isn't established.

### 2.2 Volume

- Volume is roughly lognormal in the centre but its tails are off, and the fit worsens for daily and weekly sums.
- It reverts to a *moving* local centre (half the deviation is gone in about 6 h) with long memory around it (d ≈ 0.52). Spikes persist and don't overshoot below normal: undershoots happen in 1% of cases vs 33% under a short-memory null.
- High-volume spells can be forecast: onset Brier skill is 4.8% and end skill 14.1%. The longer a spell has lasted, the longer it lasts.
- Dollar volume falls about 14% a year and coin volume about 23% a year. Volatility falls with it (elasticity 0.68).
- Volume adds nothing over HAR for forecasting realised volatility. Low-volume periods are, if anything, slightly up days.

### 2.3 Intrabar range (H−L, H−C, C−L)

- Volatility persists. After a quiet contraction the next 6 h volatility ratio is 0.48 (vs 0.90 for controls). After an expansion it is 1.50 (vs 0.88). "Squeeze then expansion" failed in 23 of 24 cells.
- Ranges large relative to close-to-close moves, long wicks (at a fixed burst size) and bar-to-bar gaps each precede shocks by about +1 pp.
- Closes pressed to the high lead to a slight *reversal* over 5 bars. H, L and C moving together leans to reversal, not trend.
- Untested: whether highs or lows are the more volatile series (VO-01), and the asymmetric-excursion test (VOL-02).

### 2.4 Drift

- Hourly momentum is small but consistent: 0.027σ per σ of the past 12 h, positive at every lookback. A CUSUM alarm adds +0.05–0.10σ. Breakouts of 1–7 day ranges show no continuation.
- Runs of closes *reverse* (TR-01). After a long trend the next quarter-window goes against it 7–8 pp more often.
- BTC 2012–16 rewarded staying with strength near highs (+36 to +150 bp over 24 h). Daily trend lost on FX, indices, commodities and bonds in 2013–20.

### 2.5 Jumps

- Shocks behave like earthquakes. Aftershocks decay as lag^−0.67 on every coin and are back to normal in about 2 h. Bigger shocks have more aftershocks. Foreshocks appear in the last 5 minutes.
- After 2+ shocks in 5 minutes, a main shock follows within the hour 27.9% of the time vs 8.5% otherwise (+15.7 pp at equal volatility).
- Low-volume jumps give back more at the same jump size (odds ratio 1.42). The 93% low-volume drop recovery mostly matches a random-walk null, so it isn't tradable as is.
- Big moves arrive about every 17 days, memoryless in elapsed time. A volume surge raises the odds 2.5×, but out-of-sample AUC is only 0.60.

### 2.6 Memory and mean reversion

- **The moving-equilibrium trap:** a residual to an EMA reverts even for a martingale, because the reference catches up. Always split Δx = Δz + Δm and judge on executable price change.
- Own-price 2–3σ fades lost everywhere, but the same rules made money on price levels and lost on returns: *level reversion with return continuation*.
- A close 2 sd under its average is followed by up bars 9–12 pp more often than down bars, with an unchanged mean return. Small target, no tight stop.
- Your relative-value gap to β×BTC mostly doesn't close (9 closing, 6 widening, 759 inconclusive). It closes over 1 h only on LTC, NEAR, XRP and DOGE.

### 2.7 Volatility

- The one robust forecasting capability so far. Path and volume features lift 6 h BTC variance R² from 0.164 to 0.254 with signatures. Volatility models transfer to unseen coins (R² 0.616 leave-one-asset-out).
- Corrected σ matters for measurement: k·σ cuts find 4–7× more "3σ" drops than the true tail, and seasonal σ spreads events evenly across hours. It adds no directional edge.

### 2.8 Seasonality

Volume and absolute-return seasonality are real (2.1). Signed-return seasonality is not. Use seasonality to scale quote distance and size, never to pick direction.

### 2.9 Crowding, psychology, contagion

- Coins tie to BTC more in crashes than in rallies (47–58% vs 35–47% tail overlap). A BTC crash brings others down in the same hour 31–50% of the time vs about 1% normally. Broad crashes repeat (+9.5 pp within 6 h).
- Heavy BTC taker buying over 15–60 min is followed by *lower* alt returns (19 of 19 coins at 60 min). Short-horizon flow mean-reverts past one minute.
- Funding extremes, long/short ratios, MVRV and news sentiment are proposed but untested. The sign is ambiguous, so test both directions.

### 2.10 Microstructure

- One day of BTC book data: the mid moves toward the heavier side of the book (0.64σ over 1 s), toward the side being pulled (0.41σ), and with taker imbalance (0.17σ). Fast trade arrival precedes jumps.
- Futures lead spot (slope 0.31 at 250 ms, worth 0.2–0.3 bp per step). The basis half-life is about 3.8 s.
- Microprice is a better quote centre, not alpha (about 1 bp of notional a day). Same-interval OFI explains price changes (R² 0.50) but doesn't forecast them.
- Ideas to formalise: queue first-passage u(x,y) = x/(x+y), hidden liquidity (not identifiable from one probability), absorption vs liquidity void.

**Add:** test liquidation-cascade dynamics with the Omori kernel (do forced-flow shocks have faster decay?), the VOL-03 oscillating-volatility tail test, and the book findings on futures and thinner coins where the spread actually moves.

## 3. Signals & targets

Pick targets for what the evidence says is predictable: variance, shock probability, fill probability and post-fill markout. Next-bar sign is the wrong target. Your BTC direction models reached 50.6–51.4% accuracy with negative R².

**Your core forecast model** (from the "fundamental idea" notes):

```latex
v_{i,t}=a_i+b_i F_t,\quad d_{i,t}=p_{i,t}-v_{i,t},\quad \mathbb E[r_{i,t\to t+h}]=b_i\,\mathbb E[r_F\mid s_t]-\big(1-e^{-\kappa(s_t)h}\big)\,d_{i,t}
```

It is a sound structure. The data so far say κ is near zero for most coins, so the useful part today is the factor term plus state-dependent risk.

| Target | Why | Score it with |
| --- | --- | --- |
| Forward realised variance (1 h, 6 h) | Robust, transfers across coins | QLIKE, log-RV loss vs EWMA/HAR |
| P(main shock within 15–60 min) | Omori clustering, precursors | Brier, log loss, reliability, lead time |
| P(fill \| quote distance, state) and post-fill markout at 1 m / 5 m / 1 h / 4 h | Decides maker P&L | Signed markout s(mₜ₊ₕ − p\_f)/p\_f |
| Volume spell onset and end | Forecastable (4.8% and 14.1% skill) | Brier skill vs hour-of-week baseline |
| Residual return after BTC/ETH beta | Only reversion idea not yet killed | Alt *price* P&L after the fill, not residual closure |
| Seconds-ahead mid move from book imbalance | Quote skew | Rank-based slopes, both halves |

**Signal contract.** Each sleeve emits: ID and version, symbol and venue, decision and available-at times, horizon and expiry, target exposure, expected gross return or distribution, uncertainty, expected cost, urgency, reason and data-quality flag. It never claims a fill.

**Correct these habits from the notes**

- R² is not an accuracy percentage, and √MAE is not RMSE.
- Score direction as ups minus downs, not share of ups. Quiet markets have many unchanged bars.
- Hit rate and mean return can disagree (PS-13/14/16). Always report both.
- Use filtered, not smoothed, HMM states. Confirmed pivots arrive late: about 1 h for micro, 3 h for local, 21–23 h for macro.
- Never centre-smooth (SSA, Fourier, whole-sample detrending) when building a live feature.

**Add:** a shrinkage ensemble of neighbouring parameters (12/48, 16/64, 24/96) instead of picking one, and tanh-squashed, volatility-scaled signals (s = tanh(m/c)) to stop sign flips driving turnover.

## 4. Trading strategies

On a spot venue charging 0 bp maker and 9 bp taker, two families fit: passive liquidity provision and low-turnover trend. Everything else needs a short leg, derivatives, or cheaper taking.

**Every maker entry needs one of four edge sources:** (1) being paid for immediacy in a thin book; (2) a stale or fragmented local price; (3) a forecast strong enough to beat fill selection; (4) patience on a trade you would take anyway, which saves 9 bp plus half the spread.

| ID | Strategy | Mechanism | Status | Next test |
| --- | --- | --- | --- | --- |
| LADDER | One bid per coin at close·e^(−max(12σ₁ₘ, 0.004)), maker take-profit at the anchor, 4 h max hold, pull on a 3σ BTC minute | Liquidity into transient wicks | Candidate 1: Sharpe 1.71 / CAGR 22.9% reported. Bitstamp showed about 3/4 of the profit survives a sign-flip, so it is mostly spread capture | Funded, marked replay with cash reserved at submission and fills at the limit |
| LEADER | Quote Revolut X off converted Binance/Coinbase mid plus causal basis, with inventory skew | Venue fragmentation | Separate experiment | Record quotes first; compare markouts with and without leader info |
| T1 | Hourly SMA16 > SMA64 and close > SMA64, long or cash; post-only pullback bid at k·σ₁ₕ (k = 0.5 / 1 / 1.5) | Persistence | Lead trend idea. Daily MA56 + efficiency > 0.2 benchmark: Sharpe 0.60 | Taker twin vs maker fills vs missed signals |
| M1 | Alt residual vs BTC/ETH over 1–4 h, bid at z ≤ −2.5, exit residual zero or 24 h | Idiosyncratic liquidity demand | Untested; the 10-coin version had break-even of only 0.3–3.3 bp | Judge on alt price P&L, frozen-factor control |
| V1 | Squeeze (ATR24/ATR240 bottom 10%), release close > ceiling with TR > 1.5 ATR, retest bid at ceiling | Volatility clustering | Untested | Share of releases that retest; do retests select failed breakouts? |
| V2 | After a shock, once σ is 30% off peak, bid the lower quarter of the post-shock range | Volatility decay, Omori | Untested | Event study first |
| M4 | ≥ 3σ 5-minute drop plus perp OI down plus heavy volume, laddered bids | Forced-flow (constraint error) | Untested | Needs OI history |
| M2 / M3 | Cross-quote parity (BTC-USD vs BTC-GBP vs FX); stablecoin peg quoting | Structural anchors | Venue-specific | Recorded books |
| Hierarchy step | Fixed 2% re-entry, 24 h hold | Structure | Sharpe 0.79 / −2.15 / 0.89; low priority | Predeclared retest |

**Rejected as tested (keep in the negative-result register):** 2–3σ and Bollinger fades; RSI/SMA; thin-volume reversal; cascading extrema and ATH phases; ICT sweeps and FVG entries; US-open continuation; BTC→alt taker lag at 9 bp (Sharpe −1.88); maker-entry lead–lag; cross-sectional momentum (CAGR −14.6%); pairs rotation; 20/3 SMA pullback; the "stupid pattern" maker (dies at 0.5 bp offset). Your 26 notebook rules with Sharpes of −2.35 to 3.32 are unvalidated, not proven.

**Combine through one engine.** Each sleeve outputs a target exposure per coin. Net the targets once. Let one maker quoter work toward the net target, with the reservation price leaning toward q\* rather than zero. Sleeves differ only in urgency. Test the combination: ladder + gap scored Sharpe 0.81 / −26.9% DD, worse than the ladder alone.

**Add**

- **Shock-aware quoting.** Widen or withdraw bids for about 2 h after a main shock on the Omori schedule. Tighten when shock counts are low. This turns your strongest finding into a maker rule (N-11, N-12).
- **Session-scaled ladder.** Scale distance by seasonal σ so 12σ means the same rarity at 03:00 and 14:30 UTC.
- **Contagion fade.** The highest break-even in the cross-asset board was the 60-minute contagion fade held 24 h (median 13.6 bp). Try it as a resting-order entry.
- **When derivatives access exists:** funding/basis carry, delta-hedged option VRP, and FX carry plus momentum.

## 5. Risk dynamics

Your dominant risk is one event: every resting bid filling together in a BTC-led selloff, then the market falling further. Twenty coins with similar BTC beta behave like one position in a crash. Shocks also cluster, so the next one is likelier right after the first.

**What the tests say about overlays**

| Overlay | Effect out of sample | Rule |
| --- | --- | --- |
| Fixed and trailing stops | Help only where moves persist (31 of 32 intraday-drop cells), neutral on hourly reversion and trend, hurt crypto S1 (Sharpe −2.3 → −5.9) | Use a stop only when the entry has positive autocorrelation (Kaminski & Lo) |
| Regime gates | None passed (best t = 1.6, mostly from trading less); bull-only gate halved the old ladder's Sharpe | State sets size and permission, not strategy, until a frozen map beats an exposure-matched control |
| Volatility targeting | Sharpe 0.057 → 0.058 over 310 pairs; raw drawdowns got bigger for levered low-vol books | A risk-evening tool, with caps |
| Inverse-vol sizing | Halved Donchian drawdown (−9% → −4%), same Sharpe | Keep as default sizing |
| Book rules (−2% daily stop, 3-loss kill switch) | Never triggered, or no change | Keep as operational safeguards, not alpha |
| ML risk filter | Sharpe 3.30 in discovery, 0.13 out of sample | Overfit warning |

**Risk hierarchy:** trade (planned loss, gap stress) → inventory (age, deviation from target) → asset and cluster (beta, sector) → portfolio (volatility, drawdown, expected shortfall) → liquidity (time and cost to liquidate) → venue and counterparty → model (calibration, drift) → operational → business runway.

**Required stress scenarios:** joint fill of all bids plus a further tail drop; coin collapse or delisting; stablecoin depeg; spread and depth withdrawal; venue outage while leaders trade; failed cancel or replace; stale basis or FX; restart with unknown orders; withdrawal impairment.

**Tail sizing proposal:** set per-coin caps from a beyond-record loss (truncated-Pareto shadow mean, capped at 100%), not from the worst surviving-coin loss. Cap total resting notional so the joint-fill stress stays inside the loss budget.

**Add**

- **Shock-state risk throttle.** Use the shock count, cross-coin shocks (SE-09) and range acceleration (PR-01, PR-11) as a fast risk state. They predict main shocks far better than last-hour volatility, so they belong in sizing and quote withdrawal.
- **Crash-correlation covariance.** Estimate a stressed covariance from BTC's worst 5% hours, where tail dependence is 47–58%, and size against that rather than average correlation.
- **A high-win-rate reversion book is short insurance.** Size it like sold protection, with an explicit tail budget.

## 6. Portfolio management

Start with frozen, transparent budgets and cash as an explicit allocation. A learned allocator comes in only after it beats those budgets out of sample. Every combined book you've tested so far was worse than its best sleeve alone.

**Layers by horizon**, each with its own target inventory, reconciled at portfolio level: microstructure (seconds), short-term (minutes to days), medium-term (days to weeks), strategic (weeks to years).

**Later objective**, once forecasts and costs are calibrated:

```latex
w_t^*=\arg\max_w\Big[w^\top\hat\alpha_t-\tfrac{\gamma}{2}w^\top\hat\Sigma_t w-C(w,w_{t-1})\Big],\quad \hat\Sigma_t=\sum_k p_k\Sigma_k+\sum_k p_k(\mu_k-\bar\mu)(\mu_k-\bar\mu)^\top
```

The objective is subject to per-currency cash and reservations, long-only spot, asset, cluster, beta and venue caps, turnover, and a liquidation horizon.

**Rules from the notes**

- Portfolio volatility is √(wᵀΣw), never a weighted sum of volatilities. Estimate Σ from genuine out-of-sample sleeve returns on shared timestamps.
- Constrain aggregate BTC beta. Several crypto sleeves can share one directional exposure.
- Sizing baseline: fixed risk or capped notional, then capped inverse-vol. Kelly (∝ μ/σ²) is a comparator only.
- Shift sleeve budgets slowly toward positive out-of-sample net markouts, shrunk toward equal. A sleeve that drifts from its replay beyond tolerance pauses itself.
- Refit on a fixed monthly cadence over a 6–12 month window. Never refit mid-drawdown.
- Multi-horizon trend: tanh-squashed, vol-scaled scores at 5–250 day horizons, equal weights first, with a drawdown governor clip(1 − aD, λ\_min, 1) compared against a fixed budget.

**Comparators to keep:** equal weight, capped inverse-vol, shrinkage covariance, risk parity, hierarchical clustering, and your Schur-complement idea. That last one is conditional covariance after projecting on a block, a diagnostic and not an investable portfolio on its own.

**Add**

- **Capacity curve per sleeve.** Measure net return as size rises (queue share, fill rate, impact). A thin-book ladder may work at £10k and fail at £1m. This sets fund size.
- **Staggered entries** (PORT-03). Spreading correlated signals in time may cut tail loss at the same average exposure.
- **Factor attribution of P&L.** Regress sleeve P&L on BTC, ETH and sector factors. The residual is your real alpha.

## 7. Inventory dynamics & mechanics

Inventory is both risk and scarce capacity. An old position can block a better trade, and a resting bid consumes cash before it fills. Judge each sleeve by its incremental value after the capacity it occupies.

**Mechanics to implement**

- Track free and reserved cash per currency, filled and reserved units per asset, all in-flight orders, position age and cost, target exposure and liquidation cost. Keep one account ledger. Sleeve attribution is just a view of it.
- Worst-case limit check with outstanding buys B and sells S: q + B ≤ L and q − S ≥ −L, checked separately. Never assume both sides fill together.
- Reserve centrally across strategies (the Frankfurt Hedgehogs and Rat Hunters lesson). UChicago's winner split a 200 limit as 150 directional, 40 arbitrage, 10 buffer.
- Funding rule: total reserved notional ≤ free cash per quote currency. Bid size = min(per-coin cap, free cash / N), with N chosen by a frozen liquidity rank known before the minute. Twenty 10% bids need 2× equity, so choose which to fund *before* seeing fills.

**Quote centre**

```latex
p^{res}_t=F_t+\alpha^{exec}_t-\Lambda_t\,(q_t-q^*_t),\qquad \delta^a+\delta^b=\gamma\sigma^2\tau+\tfrac{2}{\gamma}\ln\!\big(1+\tfrac{\gamma}{k}\big)
```

In Avellaneda–Stoikov, inventory shifts the reservation price, not the total spread. Fit the fill curve A·e^(−kδ) from your own fills rather than assuming it. For OTC-style quoting, the illiquid-goods result m = K + 1/h(m) links markup to fill hazard and inventory value.

**Inventory states and responses:** flat with free cash → fund entries by frozen priority. Below target → add within cash and joint-fill limits. Near target → avoid needless turnover. Above target or aged → cancel adds and reduce with set urgency. Stress or thin depth → shrink quotes. Unknown state → block new risk and reconcile.

**P&L decomposition:** ΔW = q·ΔM (inventory mark) + execution edge vs mid (spread captured) − fees, funding, slippage and impact. Define realised spread and adverse selection once, so they aren't counted twice.

**Add**

- **Inventory opportunity cost** in the quoting objective: a penalty for the future trades a held position blocks, not only its variance.
- **Inventory age decay.** Escalate exit urgency on a schedule, since time exits are the 9 bp taker leg.
- **Spot-only reality:** no shorting, so a bear state means *less inventory*, not a short. Write that into the state-to-action map.

## 8. Execution & order management

Fills decide maker profitability. In your pattern-maker test, +144% at zero offset became −93% once price had to trade 1 bp through. A simulated RL maker's Sharpe fell from 31.5 to 3.0 at 2 bp of cost.

**Revolut X cost and API facts** (from your notes, checked 8 Nov 2026; reconfirm for your account)

| Path | Explicit fee | Where it arises |
| --- | --- | --- |
| Maker → maker | 0 bp | Ladder take-profit, two-sided quoting |
| Maker → taker | 9 bp | Time exits, stops |
| Taker → taker | 18 bp | Momentum and lag trades |
| 3 taker legs | 27 bp | Triangular loop |

Taker tiers fall with 30-day volume. Limits: 1,000 new orders a day on the main account (sub-accounts exempt), 300 active orders per account, replacements at 10/s and exempt from the daily count. Refreshing 280 orders takes at least 28 s. Re-peg instead of cancel-and-new, and use one sub-account per sleeve. Candles can be midpoint prints when nothing traded, so a touch is not a fill.

**Order lifecycle:** NEW → ACK → PARTIAL / FILLED, plus CANCEL\_PENDING, CANCELED, REJECTED, EXPIRED, UNKNOWN → reconcile. Use idempotent client IDs. Reconcile at startup and every loop. Count in-flight orders against limits. Never reuse cash from a cancel that is only requested.

**Kill switches:** stale price or book, daily loss, limit breach, excess slippage, lost connectivity, unexpected position, high error rate, failed data checks.

**Maker test harness** (one for every candidate):

1. Taker twin: the same signal entered next bar as a taker.
2. Random-time maker twin, matched on hour, volatility and distance.
3. Sign-flip null (the test that exposed the Bitstamp ladder as spread capture).
4. Missed-signal ledger: what the unfilled signals would have earned.

Report fill rate, net bp per fill, markouts at 1 m / 5 m / 1 h / 4 h, stop share and stop slippage, cost crossover, and Sharpe with cash reserved for resting bids. Fill rules: strict trade-through; stop first when a bar hits both; no take-profit on the entry bar.

**Bugs found in your existing code** (fix before trusting results): edgelab assigns cash at fill, not at submission. It books P&L on exit day. It fills resting buys at min(limit, open). paper\_trade.py runs the old 1% / 24 h ladder. The live scripts flip position flags before fill confirmation, replace NaN with 0, poll off the candle close, and hard-code API keys (revoke them).

**Add**

- **Latency budget.** Measure send, ack and fill times. From a desktop about 100–150 ms away, only moves that last longer than that are tradable.
- **Hybrid execution.** Passive for a fixed window, then cross if the signal still holds. Test it against pure maker and pure taker on the same target.
- **Leader-aware cancels.** Pull the exposed side when Binance reprices before Revolut X. That uses the real but sub-cost BTC lead as a free defensive filter.
- **Execution-cost research:** TWAP/VWAP and implementation shortfall for larger sizes later. Square-root impact alone does not favour fine slicing, since n√(Q/n) = √(nQ) grows with n.

## 9. What the categories leave out

Four things your list misses decide whether the firm survives: validation discipline, the build itself, governance and regulation, and business economics.

### 9.1 Validation and research discipline

- One experiment card per change: mechanism, competing explanation, data hashes, split dates, search budget, pass/reject rule set *before* running.
- Controls on every result: sign-flip null, matched random entry, delay +1/+2/+5 bars, cost crossover, drop the best coin and best week, parameter neighbourhood ("flood fill" for broad stable regions, not peaks).
- Multiple testing: log every variant. Use Benjamini–Hochberg, deflated Sharpe, White's Reality Check or Hansen SPA (the `arch` package). The cross-asset board alone ran 2,457 tests.
- 2024–26 is now development data. Fresh evidence needs June 2020+ off-crypto data (untouched), Bitstamp 2012–18 for transportability, and a forward shadow period.
- Pass bar: q ≤ 0.05 and the same sign in both halves, on most assets, above costs. At least 30 trades per state cell as an eligibility floor, not proof.
- Keep a negative-result register. Your rejected list is already a real asset.

### 9.2 Build order

One small auditable core, with the same interfaces for replay, shadow and live: data → features → state → sleeves → portfolio → execution → ledger → evaluation → research registry. Your `quantlab/` package layout in the notes is a good skeleton. Required tests: causality (changing future rows leaves the past unchanged), ledger reconciles to equity, restart with open orders, joint 20-coin fills, late fill after timeout.

Promotion gates: G0 defined → G1 accounting correct → G2 reproduced → G3 validated → G4 shadowed → G5 calibrated live at minimum size → G6 investable.

Review cadence: daily reconciliation, weekly fill and drift review, monthly stress and capacity. Never re-optimise during a crisis.

### 9.3 Governance and regulation (UK)

Managing outside money needs FCA fund-manager permissions. Crypto AML registration is separate, and financial promotions rules apply to any investor material. The FCA's page dates the new cryptoasset regime to 25 October 2027. Get UK fund counsel before soliciting capital. Until then, trade own capital, or partner with a hosted manager. Independent risk, valuation and audit need real independent people.

### 9.4 Business economics

- Break-even AUM ≈ annual fixed cost ÷ net management-fee rate. If that exceeds a strategy's measured capacity, redesign before launch.
- Keep research, shadow and live track records separate. Never splice the best variants together.
- Side revenue that uses the same stack: Tomorrow Markets (competition platform with an explicit environment contract), Tomorrow Quant Archive (education), and data or analytics modules.

### 9.5 New ideas to add

1. **Shock-aware market maker** as the house strategy. Combine the Omori decay, precursor states (range acceleration, volume ramp, path efficiency, gaps) and cross-coin shocks into a fast state that sets quote width, size and withdrawal. Each input is robust on its own, and makers get paid for exactly this kind of forecastability.
2. **Volatility-as-a-product.** Your best capability is forecasting variance and shocks. When options or perps access exists, express it directly (straddles, gamma scalping, VRP). Until then, sell it as a risk signal on the analytics side.
3. **Forced-flow detector.** Liquidations, OI drops, funding extremes and index rebalances are your "constraint errors", the counterparty mistakes most likely to revert. Build the event study before the strategy.
4. **Venue-fragmentation map.** Record many venues and quote currencies, measure basis persistence and latency-adjusted lead per pair, and quote where you're the slow-but-informed maker.
5. **Counterparty-competition index.** Your "interest × competition" grid needs proxies: spread, depth, quote update rate, trade count, and how many price levels refresh after a fill. Trade where interest is high and competition is low.
6. **Funded-replay benchmark library.** Ship the corrected ladder, MA56 trend and cash as frozen baselines that every new idea must beat under the same ledger.


# Tomorrow Capital Research — Research Digest and Firm Ideas

Nov 29, 2026 · @Mark

## Overview and key takeaways

Your edge is most likely to come from three things: providing liquidity, timing risk and executing well. Your own tests show that volatility, shocks and contagion can be forecast, while price direction mostly can't. One strategy has earned a corrected backtest so far: the passive 12σ wick ladder. Everything else is still a lead, a benchmark or a logged negative result.

This digest compresses four note files (about 4.2 MB, much of it repeated) into your nine categories. Each section gives the compressed findings first, then **Ideas to add**, which are new suggestions from me that your notes don't contain. IDs such as SE-03, BT-14 or M1 point back to the rows in your research logs.

Evidence labels: **Supported** (passed your own controls), **Mixed** (weak, small or inconsistent), **Rejected** (failed as tested), **Untested** (specified but not run), **New** (my addition).

### The ten takeaways that matter most

1. **Shocks cluster and can be forecast.** After 2 or more shocks in 5 minutes, a main shock followed within the hour 27.9% of the time, against 8.5% otherwise. At matched volatility that is +15.7 pp (SE-03). Aftershocks decay as lag^−0.67 (Omori, SE-01).
2. **Direction barely can.** US-open direction calls hit about 52%. The sign-pattern model's 55% was never reproduced. Own-price fades (σ bands, thin-volume drops, extrema phases) failed both on crypto and off it.
3. **The wick ladder is the one candidate, and fill realism decides it.** Sharpe falls from 1.71 to 1.17 at 5 bp trade-through and to 0.63 at 20 bp. 2026 to date: +2.2%, −5.4% and −11.0% respectively.
4. **Much ladder profit is spread capture.** On Bitstamp BTC 2012–16 it made +151 bp per fill, but sign-flipped copies made +111 bp. The edge depends on how thin the book is, so Revolut X fills have to be measured.
5. **Crashes spread across coins.** Coins that escaped a BTC crash are +3.7 pp more likely to crash within the hour (19 of 21 coins). Broad crashes repeat (+5.9 pp within 1 h). Lower-tail co-movement runs 10–15 pp above upper-tail co-movement.
6. **Overlays don't create edge.** Vol targeting moved mean Sharpe from 0.057 to 0.058 over 310 strategy-period pairs. Stops help only where moves persist. No regime gate passed.
7. **Regime switching hasn't worked yet.** A jump-state routed book went from Sharpe 2.20 in training to −0.26 and −0.16 later. For now, use market states to decide whether to trade, how far away to quote, how big to trade and what limits apply.
8. **Lead–lag is real but below cost.** Alts catch up +0.6 to +1.7 bp in the minute after a BTC jump. One bar late, the edge is about zero. Use it as a filter or quote skew, not as a taker trade.
9. **Fees decide the design.** Revolut X charges 0 bp for maker orders and 9 bp for taker orders. So the exit's role (maker or taker) sets most of the explicit cost. That favours maker entries, maker take-profits and low-turnover trend trades.
10. **Build the ledger first.** Twenty resting bids at 10% of equity each need 2× equity in reserved cash. Mark inventory, fill at the limit, and run one code path for replay, shadow and live.

## The firm on one page

&#91;embedded content: firm architecture · 7 layers, 2 feedback loops\]

Each sleeve proposes a target, the gate nets and limits it, and one maker quoter works the venue. The ledger sends inventory and cash back to the gate, and fill markouts back to the state engine.

## 1. Data & features

You have deep bar data but no order-book or own-fill data. That gap blocks every maker-strategy verdict. Start recording venue data now, because it takes weeks to build up.

### What you hold and what is missing

| Data set | Coverage | Main limitation |
| --- | --- | --- |
| Crypto 1-min OHLCV + taker-buy volume (Binance USDT pairs) | 17–26 coins, about 6 years | Survivors only (no LUNA, FTT); no book; AURORA and CRO have stale closes (unchanged in 51% and 34% of minutes) |
| Bitstamp BTC/USD | 2012–18 | Thin, wide-spread book; profits there are mostly spread |
| FX, indices, commodities, bonds (Oanda CFD mids) | 25 markets, 2005–20; June 2020 onward untouched | Mid quotes and tick volume, so limit-fill results are upper bounds |
| EURUSD, XAUUSD bid/ask | Minute bars | EURUSD loader timestamp bug still open |
| Revolut X | API only | Candles can be midpoint observations when nothing traded; no recorded books or trades yet |
| Funding, open interest, basis, FRED, ECB FX, gold proxy | Collectors written, not run | Historical first-availability times are unknown |
| News, social, on-chain, L2/L3 books | Planned only | Nothing collected |

### Rules your notes already settled

- Store two timestamps on every value: when it was observed and when it became available. Trade at availability, never at the labelled turning point.
- Use completed bars only. Write lookbacks in physical durations (minutes, hours), not bar counts, so moving to 1-second bars doesn't change the strategy.
- Never fill outages with zero returns. It hides volatility until the jump.
- Fit scalers, thresholds, detrending, SSA and PCA inside each training window only. Full-sample quantiles are leakage.
- Universe membership must be point-in-time. Exclude stale-price coins from liquid-universe tests.
- A candle touch is not a fill. Validate fills on trades and book data.

### Feature library, by family

| Family | Features | Strongest result so far |
| --- | --- | --- |
| Range and candle shape | High–low, high–close, close–low, body and wick share, close location, open-to-previous-close gap, range variance over close-to-close variance | Range expansion over 5–15 min is the best single shock predictor (PR-01, +5.1 pp) |
| Trend | Rolling slope t-stat, tanh volatility-scaled momentum, efficiency ratio, MA distance and slope | Efficiency ratio > 0.2 filter in the MA56 benchmark |
| Reversion | AR(1), variance ratio VR(q), OU half-life of a residual, uncertainty-zone η (tick data) | Half-life near 5 steps at high frequency, likely bounce (see 2.6) |
| Volatility | RV, EWMA, GARCH(1,1)-t, HAR, rough-vol (RFSV), Parkinson / Rogers–Satchell / Yang–Zhang, short/long ratio, seasonal σ | Seasonal σ spreads events evenly across hours |
| Jumps and tails | Bipower jump share, jump flags, shock counts, Student-t ν, record counts, shadow mean | Shock count beats last-hour volatility (SE-03, +15.7 pp) |
| Volume and flow | Relative volume against the hour-of-week profile, volume ramp, taker-buy share, Amihud | Pre-jump volume ramp +10% net, 20 of 20 coins (J12) |
| Cross-asset | BTC beta and residual, breadth, dispersion, peers shocked in the last 5 min, short-minus-long correlation, top-eigenvalue share | Peers shocked: +4.8 pp next-15-min shock risk (SE-09) |
| Microstructure (needs books) | Queue imbalance, weighted mid, microprice, Cont OFI, depth, spread | Untested on your venues |
| Calendar | Hour of week, US open window, weekend, scheduled releases | Volatility only, no direction |
| External | Funding, OI, basis, rates, FX, gold, token unlocks | Untested |
| Path | Signatures depth 2–3, directional-change events | Research only |

### Ideas to add

- **New: make venue recording your first data asset.** Record Revolut X books and trades, plus Binance and Coinbase leader books, continuously. Log local send, receive and acknowledgement times. Leader-anchored quoting, parity trades and fill calibration all depend on it.
- **New: build a point-in-time universe that includes dead coins.** Use Binance archive delisting dates to add collapsed coins back. Without them, every crash and dip result is biased upward.
- **New: give each feature a measured lifetime.** Score its information coefficient at delays of 0, 1, 2 and 5 bars. Drop features whose value is gone before your \~100–150 ms round trip completes.
- **New: add a liquidation feed.** Binance and Bybit publish forced-order streams. Combined with OI changes, they separate forced selling from informed selling (strategy M4).
- **New: normalise quote currencies before any cross-venue test.** BTC-USDT, BTC-USD and BTC-GBP are different series. A USDT repricing can masquerade as a BTC jump (EXT-02).
- **New: automate data-quality checks.** Flag stale minutes, zero-volume bars, outliers and gaps daily, and block trading on any coin that fails them.

## 2. Market dynamics

Your market dynamics research says the market is easiest to read in its activity: shocks, ranges and volume bursts. It is hardest to read in its direction. That points the firm towards deciding when to provide liquidity and how much risk to carry, rather than towards directional bets.

### 2.1 Time and clocks

- **Three clocks run at once.** The data clock is how often you observe. The decision clock is the time from observation to fill. The risk clock is how long exposure lasts. Your state design splits them into a fast lane (every event), a risk lane (1-min bars) and a slow lane (completed hours).
- **Time since the last shock is a strong clock.** On BTC the hourly shock hazard is 25.9% within 1 h of a shock, 11.0% at 1–6 h and 7.5–8.6% beyond (SE-07). The aftershock excess halves after about 3 min and is three-quarters gone after about 8 (N-12, from SE-01).
- **Structure labels arrive late.** Confirmed pivots lag the true turn by a median 1 h (micro), 3 h (local) and 21–23 h (macro). A trend entry can pay before any detector names the trend.
- **Event clocks.** A volume clock (wait until volume halves from its peak) gave calmer markets, not a directional landing (V-29: new lows −3.3 pp, but equal rises also rarer). Directional-change intrinsic time (threshold δ, overshoot) is specified but untested (S02).
- **Weekends are quieter.** Only 14.1% of major-jump days fall on weekends, against 28.6% expected (T-09, p = 0.00088).

* **Moves spread in seconds.** Earlier runs found a market-wide move takes about 5 s to reach all coins, with BTC first. Coin-to-coin correlation rises from 0.745 at 1 min to 0.82 at 15 min, the Epps effect (AT-III).

**Ideas to add**

- **New: test every candidate on two clocks.** Run it in minute time and in event time (directional-change or volume bars). Then compare post-fill markouts, not just returns. If one clock wins consistently, the strategy's natural speed is event-driven.
- **New: treat elapsed time as a state variable.** Track minutes since the last own-coin shock, last BTC shock and last broad crash. Feed them to the risk lane as first-class inputs.
- **New: set a latency budget.** Only trade signals whose half-life is at least twice your measured round trip. Measure it per venue and per hour, since it rises in busy periods.

* **New: fit the Epps curve per coin.** Your framework's form κ(Δ) = κ∞·Δ/(Δ + τ) gives each coin a catch-up time τ. Coins with long τ are where local quotes stay stale longest, so start leader-anchored quoting (Track 2) there. So far it is supported on synthetic data only (H3).

### 2.2 Volume

- **Volume forecasts activity, not direction.** The jump bar carries 4.3× normal volume (J10). Volume ramps +10% net in the 5 min before a jump, on 20 of 20 coins (J12). A dead-quiet market whose volume picks up gives a small +0.87 pp lift in 15-min 3σ moves (SE-08).
- **Heavy volume with little range is a precursor.** It comes before shocks (+0.7 to +0.8 pp) and trends (+0.4 to +0.5 pp). A large range per unit of volume does nothing (PR-12, the opposite of the original guess).
- **BTC taker buying predicts lower alt returns.** The slope is about −0.009 over 15 min (14 of 19 coins) and −0.016 over 60 min (19 of 19). There is nothing at 5 min (X5).
- **Thin-volume reversal is dead.** Recovery was 79.7% against 78.6% for the null. All 48 hold-out variants were negative. Low-volume 1% drops barely exist in BTC and ETH (BT-05).
- **The volume-continuation sign flips with the event definition.** V-09 and P-07 disagree. JMP-04 resolves this by measuring volume before, during and after one fixed shock definition.
- **Heavy-participation bounce is weak.** It made +8.6 to +13.9 bp at 6 h, not significant. It lost 3.9% in 2025 and 16.1% in 2026 to date. Off crypto it vanished in the hold-out.

**Ideas to add**

- **New: use X5 as a bid filter.** Shrink or pull alt bids after heavy BTC taker buying over 15–60 min, then score markouts (N-05).
- **New: build an absorption detector.** High relative volume, small range and a flat close mark a level being defended. Test whether it improves where ladder bids fill, rather than whether it predicts direction.
- **New: measure volume in seasonal units only.** Divide by the hour-of-week profile. Otherwise the US open and Asia close dominate every volume signal.

### 2.3 Intrabar range (high−low, high−close, close−low)

- **Range expansion is your strongest single feature.** In the top tenth of 5–15 min range expansion, a main shock follows within 15 bars 7.7% of the time against 2.3%. That is +5.1 pp matched, z 47, 6 of 6 coins. A 2σ trend is +2.8 pp more likely (PR-01).
- **Bars travelling further than their closes signal stress.** A high range-variance to close-variance ratio adds +1.0 to +1.2 pp shock risk (PR-03). Speeding moves add +3.6 pp (PR-11).
- **Gaps between close and next open mark a thin market.** Large gaps add +0.6 pp shock risk and +1.1 to +1.3 pp trend risk (PR-09). This is the nearest thing 1-min bars have to a spread.
- **Wick asymmetry carries no direction.** Upper-minus-lower wick did nothing (PR-10). Wicks matter only relative to how far closes moved (PR-02).
- **Before a jump, ranges widen.** The high−low spread grows +5.5% per 10 min, net of controls (J14).

**Ideas to add**

- **New: calibrate ladder depth on the empirical wick distribution.** Fit (low − previous close) / σ per coin and per hour of week. Set the bid at a chosen fill-probability quantile instead of a fixed 12σ.
- **New: a pressure ratio.** Use (close − low) / (high − low) together with taker-buy share. Test it only as a conditioning variable on fills, since raw wick direction failed.
- **New: one stress index.** Combine range expansion, speed-up, range-to-close ratio and gap size into one score for the risk lane. Score it out of sample against each component alone.

### 2.4 Drift

- **Direction is mostly noise at short horizons.** US-open direction is about 52%. The 55% sign-pattern accuracy is unreproduced.
- **Slow trend is a benchmark, not an alpha.** Daily MA56 with inverse-vol sizing and efficiency > 0.2 made Sharpe 0.60 and CAGR 10.7% in 2024–26, with a −23.6% drawdown. Hourly 16/64 went 1.01 / −0.40 / +0.17 across train, validation and test. Daily trend lost at every lookback off crypto in 2013–20.
- **Strength near highs paid on old BTC.** On Bitstamp 2012–16, bars near the anchor high were followed by +36 to +150 bp over 24 h (z 2.2–2.3). Higher-low bounces lost.
- **Big hourly falls didn't extend.** After a 10% hourly fall, a further 5% drop came first 28–31 pp less often than a 5% rise (P-25). Survivorship flatters this: LUNA and FTT are absent.
- **Level reversion, return continuation.** The same band rules made money on price levels and lost on returns.
- **Trend-start detection failed so far.** TR0–TR2 didn't work as intended twice. The current baseline test asks whether a short-horizon slope outlier plus a volume “shake” marks a trend start.

**Ideas to add**

- **New: express drift through inventory, not entries.** Let a slow trend score tilt the target inventory a little. The maker quoter then leans its bids (see section 7). A missed fill costs little when the drift is slow.
- **New: one trend-start composite.** Require range expansion, a volume ramp and rising efficiency together (N-13). Each alone is weak, and together they may be informative.
- **New: post-crash maker bids, sized for collapse.** P-25 suggests deep crashes overshoot. Rest small bids after 10% hourly falls, with tail sizing from the shadow mean (section 5).

### 2.5 Jumps

- **Jump rule:** |R over h| > mean + 2 sd of |R| over the trailing 1,440 min.
- **Shapes.** 1-min returns are not normal (0 of 20 coins). Jump sizes approach lognormal at 30 min (16 of 20). The pooled tail exponent is about 3.26.
- **Spacing.** The median gap between jumps is about 54 min. Jump durations don't decay exponentially (J8). Major events come about 22 days apart (interval 14–32 days), with Weibull shape 0.91 (T-08).
- **Aftershocks follow Omori's law.** After a 5+ shock the shock rate is +36 pp in the next minute, +17 pp at 4–7 min, +4 pp at 32–63 min and normal after about 2 h. Exponent p = 0.67 pooled (SE-01). Foreshocks add +9.8 pp in the last 5 min (SE-02).
- **Bigger shocks bring more aftershocks.** A shock twice as large has about 31% more aftershocks. In 22% of sequences the first shock isn't the largest (SE-05).
- **Direction after shocks is weak.** Up-shocks continue 0.17σ over 5 min, and nothing else holds (SE-06). Down-jumps retrace slightly more than they extend at 60 min, by +2.5 pp (J15).
- **Precursors give risk, not direction.** Outlier counts gave only an 8% chance of a jump in the next 10 min, against the 55% hoped for (J17). High or low outliers didn't predict the jump's sign (J18).

**Ideas to add**

- **New: fit a multivariate Hawkes (or ETAS) model.** It formalises Omori decay, foreshocks and cross-coin excitation (SE-09) in one intensity per coin. Its output becomes the quote throttle: pull bids when intensity is high, and re-enter on its decay schedule (N-11, N-12).
- **New: forecast jump size and sign separately.** Score size with a proper loss and sign with Brier. Never merge them into one “jump signal”.
- **New: classify each move as jump or grind.** Use bipower jump share. Arm reversion bids after jump-like moves with replenishing depth, and stand them down in diffusive grinds (V4).

### 2.6 Memory and mean reversion

- **Own-price fades have failed everywhere.** All 48 hold-out variants of 2–3σ band fades were negative (best −0.47). Off crypto, 8 of 72 cells were positive and none had t > 2. Extrema phases had q-values near 0.98.
- **Price structure behaves like a random walk.** BTC's new lows in 2024–26 stepped down as a same-volatility random walk would. Bounces at projected levels were 50/50 within noise (E1, E2).
- **High-frequency “reversion” is probably bounce.** A Hurst of 0.159 and a half-life of about 5 steps on minute data are what bid–ask bounce and stale prints produce. Test with the uncertainty-zone η on tick data before trading it.
- **A converging residual is not a profitable reversal.** A residual also closes when BTC falls, which pays a long nothing. Judge residual trades on the asset's own return after the fill.
- **Some relative-value gaps do close.** The 1-hour gap to β × BTC closes for LTC, NEAR, XRP and DOGE (X3-a). A resting-order fade of the 1-day relative-value gap made +91 to +95 bp per fill, but only 2.2% of signals filled (BT-21).

* **A small reversal is real, but below taker cost.** A run fixed in advance (January–June 2026, 10 coins) found rank IC −0.035 to −0.087 at 5–60 min, in 10 of 10 coins (BTC z −10.8). It breaks even at only 0.3–3.3 bp round trip, against a 10 bp cost.
* **EMA “restoration” is mechanical.** Regressing the move back toward a moving average on the distance from it gives the random-walk value for any price path. On 132,480 BTC minutes the slope sat within 0.022 of that value. This moving-reference trap makes many reversion backtests look better than they are.

**Ideas to add**

- **New: fade a different anchor, never the coin's own price.** Your leads already do this: BTC residual (M1), cross-quote parity (M2), stablecoin peg (M3) and forced flow (M4). Give each its own harness run.
- **New: price-level memory as a first-passage problem.** Build a volume-at-price map from past sessions. Then test the hazard of revisiting a high-volume node against a same-volatility random-walk null.
- **New: separate bounce from reversion explicitly.** Run every reversion signal on mid prices, on last-trade prices and one bar late. Real reversion survives all three; bounce doesn't.

* **New: spend the small reversal as a quote skew.** An edge of 0.3–3.3 bp can't pay a taker, but it can decide which way a maker quote leans. Shade bids up after down-moves and asks down after up-moves inside the 5–60 min window, then score the markouts.

### 2.7 Volatility

- **Volatility is the most forecastable quantity you have.** In your reading, a two-parameter rough-vol model beat HAR at 1–4 weeks. Your own bake-off (EWMA vs GARCH(1,1)-t vs HAR vs RFSV, scored by QLIKE) is queued as research item 1.
- **Breaks are mostly volatility breaks.** All three ADIA structural-break solutions led with variance tests on |x| over before/after windows, with AUC around 0.85–0.88.
- **Fat tails break kσ thresholds.** A k·σ cut finds 4–7× more “3σ” drops than the true tail quantile. Seasonal σ spreads events evenly: the share in the busiest 4 hours falls from 0.40–0.59 to 0.18–0.29.
- **The dip setup prefers wild markets.** The best BTC setup made +1.35 bp in wild volatility against −0.24 in calm (BT-16, a lead only).
- **Vol targeting evens risk but doesn't raise Sharpe.** Across 310 strategy-period pairs, Sharpe went from 0.057 to 0.058.

**Ideas to add**

- **New: put every distance in forecast-volatility units.** Use the QLIKE winner for ladder depth, targets, stops and grid spacing (N-07). Then one forecaster upgrade improves every sleeve at once.
- **New: use the volatility term structure as a state.** The ratio of 5-min to 1-day forecast vol separates a burst from a new regime. A burst calls for pulling quotes briefly, a new regime for resizing.
- **New: watch Deribit implied vol as a risk input.** You can't trade options on Revolut X. But BTC and ETH implied vol, skew and implied-minus-realised spread tell you what the options market fears. Use them for sizing only.

### 2.8 Seasonality

- **Seasonality moves volatility, not direction.** The US equity open (about 13:30–15:00 UTC) lifts crypto volume and volatility. Direction stays around 52%.
- **Setup-level leads.** For the best BTC dip setup: Europe 8–13 UTC +1.11 bp, weekends +0.69 against +0.16 on weekdays (BT-16). These came from in-sample selection, so they are leads.
- **Seasonal σ is better measurement, not edge.** It made events rarer in a consistent way but added nothing to the fade or ladder hold-outs.
- **Your 12 h / 24 h / 3 d / 7 d pattern idea is untested.** It needs surrogate controls that keep the seasonality but shuffle direction.

**Ideas to add**

- **New: a session-aware ladder.** Scale bid distance and size by the hour-of-week profile of σ, spread and fill rate. Then compare markouts at an equal fill rate (research item 8).
- **New: an event calendar.** Mark CPI, FOMC, payrolls, Deribit expiry (Fridays 08:00 UTC), CME BTC futures open and close, and perpetual funding settlements. Widen or pause quotes in a declared window around each, and test against matched non-event times (EXT-03).
- **New: month-end and quarter-end flows.** Fund rebalancing and options expiry cluster there. Test them as volatility windows, not direction.

### 2.9 Crowding and psychology

- **Crowding ideas in your notes, all untested:** funding-extreme contrarian (M5), OI-conditioned drop bounce (M4, EXT-01), long/short ratio, MVRV z-score, token unlocks (EXT-05), news and social accounts (Saylor, CZ, Musk, whale trackers).
- **Panic is measurable in your data.** Crashes spread and repeat (X4-b, X4-d). The shock clustering in 2.5 is the statistical trace of panic.
- **Positioning can be reverse-engineered.** Regularised trend regressions explain over 40% of speculative position changes in a 23-commodity study. Follow-the-flow and fade-the-crowd need different evidence: an extreme alone doesn't force reversion.
- **Extreme signals may deserve less size.** Your reaction function R(z) = z·exp((1−z²)/2) peaks at |z| = 1 and shrinks beyond. Compare it with tanh and clipped-linear sizing (ECO-02).
- **Strategies can be crowded with each other.** Momentum and reversion sleeves can show low correlation and still load on the same crash risk.

**Ideas to add**

- **New: a liquidation-cascade detector.** Flag a ≥ 3σ 5-min drop with a sharp OI fall, liquidation prints and top-third volume. That is forced flow, which carries no information, and it is the condition the plain heavy-volume bounce lacked.
- **New: a fear clock.** Track time since the last broad crash, breadth of coins below their 1-day low and funding turning negative. Use it as a risk-lane input, not a trigger.
- **New: attention, not sentiment.** Mention counts and search spikes for a coin are easier to measure than sentiment. Test them as forecasts of activity and volatility first.
- **New: watch for your own crowding.** If many dip-buyers rest bids at round numbers or at the 2-hour low, fills there are more toxic. Compare markouts at popular levels with markouts a little away from them.

### 2.10 Microstructure

- **Revolut X mechanics.** 0% maker, 0.09% taker, no tiers. Order types include `post_only` limits, `tpsl` and conditional orders. Limits: 1,000 new orders a day on the main account (sub-accounts exempt), 300 active orders, 10 replaces a second. REST only until FIX is arranged. Your desktop sits about 100–150 ms from the exchange.
- **Explaining is not predicting.** Same-interval OFI reached R² 0.50 (0.75 with log queues), which is a contemporaneous fit, not a forecast. The microprice beat the weighted mid by only about 1 bp at 10-s sampling.
- **Book imbalance on your data is unresolved.** B1–B3 slopes were unstable. The rank-based re-run (N-17) is queued.
- **Thin books turn wicks into spread.** On Bitstamp, three-quarters of ladder profit survived a sign-flip. On mid-quote FX and index data the same ladder lost 5.5–9.9 bp per fill.
- **Mechanism beats model.** Competition winners reverse-engineered how prices were generated. In Prosperity 4, 20.2% of 1,225 pairs passed ADF in sample but only 2.8% out of sample.

* **Book information is short-lived.** Earlier runs found order-book information lasts about 40 s. Order-flow imbalance explained 21% of 1-min BTC variance. One-minute OHLC bars keep 35% of the order-flow information, one-hour bars 18%.
* **Your test bench hasn't touched real books yet.** The OFI law, the microprice ratio and square-root impact were checked only on synthetic stand-ins. Your framework names the real level-1 run as the first job once data access exists.

**Ideas to add**

- **New: profile Revolut X per pair and per hour.** Measure spread, top-of-book depth, update rate, trade rate and how long the best quote lives. This tells you where a resting bid is paid for liquidity and where it is just adverse-selected.
- **New: a stale-quote detector.** Compare the Revolut X mid with the converted leader mid every update. Gaps that outlast your latency are the raw material for Track 2.
- **New: measure queue position from your own orders.** Post tiny orders and log the time to fill against the traded volume at that price. That calibrates the fill curve A·e^(−kδ) that every maker model needs.

* **New: run the level-1 tests after one week of recording.** They show whether your own quotes can use book imbalance before it decays, which is about 40 s on the earlier evidence.

## 3. Signals & targets

The target you choose decides what a signal can prove. For a maker firm, the only target that pays is the return **after a fill actually happens**. Most of your strongest signals are risk and activity signals, so use them to size and throttle rather than to pick direction.

### Keep three problems apart

1. **Current state:** P(state now | data up to now). Use filtered estimates only, never smoothed or Viterbi labels.
2. **Future state:** P(state at t+h | data up to now), scored against what later happened.
3. **Decision:** the expected executable value of an action, after costs and conditional on the fill.

A model can name today's volatility regime without forecasting tomorrow's. It can forecast volatility without forecasting direction.

### Target types in your notes

| Target | Used for | Scoring |
| --- | --- | --- |
| Fixed-horizon forward return | Direction tests, trend benchmarks | Ups minus downs, or signed mean return; never a one-sided share |
| Barrier race: retrace vs extend vs neither | Post-jump behaviour (J15, JMP-04) | Shares of each outcome with day-clustered errors |
| Event hazard: shock within h | Shock and contagion forecasts (SE-03, SE-09) | Matched difference, precision–recall, lead time |
| Realised variance over h | Volatility forecasts | QLIKE and MSE of log RV |
| Fill probability and markout given fill | Every maker strategy | Markouts at 1 min, 5 min, 1 h, 4 h |
| Level revisit or first passage | Gap fill, price memory (VP-02) | Hazard against a random-walk null |
| Full distribution (quantiles, density) | Sizing and risk (E13) | Proper scores and calibration |

### Signals with the best evidence so far

| Signal | What it predicts | Evidence |
| --- | --- | --- |
| Shock count in last 5–60 min | Main shock within 15–60 min | Supported: +15.7 pp matched (SE-03) |
| Range expansion, speed-up | Shock and trend onset | Supported: +5.1 pp and +3.6 pp (PR-01, PR-11) |
| Peer coins shocked in last 5 min | Own shock risk | Supported: +4.8 pp, z 33.5 (SE-09) |
| Prior BTC minute ≤ −3σ | Pull next minute's alt bids | Part of the tested ladder baseline |
| BTC crash or broad crash | Further crashes in 1–24 h | Supported: +3.7 to +11.0 pp (X4-b, X4-d) |
| BTC net taker buying, 15–60 min | Lower alt returns | Supported in sign, small (X5) |
| BTC 3σ minute | Alt catch-up | Real but below 9 bp cost (X2-c, BT-17) |
| Alt residual z vs BTC | Residual reversion | Untested (M1) |
| Compression then release | Breakout retest | Untested (V1) |

### Pass rules you already use

A row earns Supported only when it holds: the same sign in both halves, q ≤ 0.05 within its family, on assets beyond BTC/ETH/DOGE/SOL, one bar late, without AURORA and CRO, at 0 and 9 bp per side, with touch and with through fills, against the mirrored-path null. Every input must be known at t.

### Combining signals

- Smooth with tanh so small moves don't flip the sign, and scale by volatility.
- Penalise redundancy and neutralise unwanted exposure, in the style of the Kakushadze–Yu weighting in *151 Trading Strategies*.
- Trees on wide causal features with gapped time-series cross-validation won tabular competitions. Tuning on one holdout fell from 0.755 locally to 0.598 on the leaderboard.
- Daily online updates helped a forecasting GRU (+0.008, when most tricks gave +0.001). Use them for volatility and fill models, not rule thresholds.

### Ideas to add

- **New: meta-labelling for the ladder.** Keep the ladder as the primary signal. Train a second classifier that predicts, at submission, whether this bid's fill will have a positive 1-hour markout. Use its probability to size or skip bids. This turns your risk features into maker edge without asking them to call direction.
- **New: fill-conditioned forecasts as the default target (E14).** For every maker sleeve, model E\[return | filled, state\]. An unconditionally positive forecast can still lose on the fills it gets.
- **New: predictability as a state (E22).** Track the rolling out-of-sample gain of a small model over its null. Trade more when it is high, without claiming to know why.
- **New: conformal intervals for sizing.** Wrap volatility and markout forecasts in conformal prediction intervals. Size down when the interval is wide, which caps the damage a tiny variance estimate in a denominator can do.
- **New: a signal decay chart for every row.** Plot edge against entry delay (0, 1, 2, 5 bars, then milliseconds once books exist). Publish it beside each result so nobody mistakes a fleeting signal for a tradable one.

* **New: test flow at the basket level.** Your framework predicts that net order flow explains more of a basket's move than a single coin's (Hypothesis 14.12, pending a real run). If it holds, basket taker flow is a better quote-skew input than each coin's own flow.

## 4. Trading strategies

Build one strategy properly, record quotes for a second, and run three leads through one maker harness. On a 0 bp maker, 9 bp taker spot venue, the families that fit are passive liquidity provision and low-turnover trend. Most others need a short leg, derivatives or cheaper taking.

### Candidates and leads

| Strategy | Mechanism | Evidence | Next step |
| --- | --- | --- | --- |
| Wick ladder: bid at prev close × e^(−max(12σ₁d, 0.004)), maker TP at the anchor, 4 h max hold, BTC −3σ filter | Paid for immediacy in transient dislocations | Sharpe 1.71, CAGR 22.9%, DD −8.4% (20 coins, 2024–26); 1.17 at 5 bp trade-through, 0.63 at 20 bp. Before accounting fixes | Funded, marked replay; then canary live orders |
| Leader-anchored quoting (Track 2) | Revolut X lags Binance or Coinbase | Untested | Record both venues' books now |
| T1: slow trend (SMA16 > SMA64), pullback maker bids | Percent-sized moves make a missed 9 bp cheap | Lead; daily MA56 analogue Sharpe 0.60 | Harness, with missed-fill ledger |
| M1: BTC-residual reversion bids on alts (z ≤ −2.5 over 1–4 h) | Removes the market move that sank own-price fades | Untested; Avellaneda–Lee mechanism | Harness on 20 coins |
| V1: squeeze release, retest bid at the ceiling | Compression precedes expansion | Untested | Four executions side by side |
| V2: post-shock decay range bids | Volatility decays after shocks | Untested; heavy-volume events mildly positive | Event study |
| M2 / M3: cross-quote parity, stablecoin peg | Structural anchors on one venue | Untested; needs recorded books | Recorder first |
| M4: forced-flow reversion (drop + OI fall + heavy volume) | Forced selling carries no information | Untested; needs OI history | Pull Binance OI |

### Your recent strategy work

| Strategy | Rule | Status |
| --- | --- | --- |
| B0 | Buy 1% under the 2-hour low, sell at fill +1% | You judge it works well; re-test through the harness against BT-06, where buying every 1% drop lost (46–47% wins vs about 55% needed) |
| B1 | Bid 1.5σ under, sell 1σ above the fill | Same; also run the vol-unit version (N-07) |
| Jump reversal | Bid 0.5% under the previous close after 1/2/5% drops in 1–10 min, sell +0.5%, exit at the next close after 30 min | New; overlaps V2 and the ladder, so test whether it adds to them |
| TR0–TR2 | Slope and momentum outliers at jump starts, trend confirmations as exits | Didn't work as intended twice; baseline trend-start test first |
| MM2 | Bid at previous low − (mean low − lowest low of 2 h), −0.5% stop | Stops hurt reversion books in your tests (BT-11, S1 crypto); compare with no stop |

### Benchmarks every idea must beat

- **Daily MA56**, inverse-vol sizing, efficiency > 0.2: Sharpe 0.60, CAGR 10.7%, DD −23.6%.
- **Hourly trend 16/64**: Sharpe 1.01 / −0.40 / +0.17 across train, validation and test.
- **Buy and hold** of the same universe, and **cash**.

### Rejected as tested (keep in the register)

| Idea | Deciding number |
| --- | --- |
| BTC-to-alt taker lag at 9 bp | Sharpe −1.88, DD −51.0% (0.89 at a hypothetical 0 bp) |
| Lead–lag, maker entry, taker exit | Sharpe −0.60 |
| Cross-sectional momentum | CAGR −14.6%, DD −78.4% |
| Pairs rotation | CAGR −14.2%, DD −72.4% |
| Daily 14-day trend pick | Sharpe 0.19, DD −63.9% |
| σ, range and Bollinger fades | All 48 hold-out variants negative; pick 1.04 → −0.98 |
| Thin-volume drop reversal | Pick 1.28 → −1.01; recovery 79.7% vs 78.6% null |
| Cascading-extrema bounces and phase routing | E1, E2, E5 unsupported; routing lost to plain trend |
| ICT sweeps and FVG entries, US-open direction | About 52% hit rate |
| Ladder + liquidity-gap book | Sharpe 0.81, DD −26.9%, worse than ladder alone |
| Wick ladder off crypto | All 6 cells lose, −5.5 to −9.9 bp per fill |

Twenty-six older notebook rules and their optimised Sharpes (−2.35 to 3.32) stay **unvalidated** until they pass the corrected ledger.

### Later, with other venues

- **FX** (when a broker exists): carry, dollar carry, momentum plus carry by minimum variance, moving averages with an HP filter. Triangular arbitrage only on executable bid and ask.
- **Equities:** 12-1 momentum, residual momentum, low volatility, industry-neutral cluster reversion. All need point-in-time data and a borrowable short.
- **Options:** the volatility risk premium needs delta-hedged short options and tail sizing. A high-win-rate reversion strategy often resembles selling insurance, so size it that way.

### Ideas to add

- **New: inventory-backed two-sided quoting.** On spot you can only sell what you hold. Keep a core BTC and ETH inventory, sized by the trend sleeve. Then quote both sides around it and earn spread on the ask side too. The cost is directional exposure, which the trend sleeve already wants.
- **New: rebalancing premium (volatility harvesting).** Hold a fixed-weight basket of liquid coins and rebalance with maker orders only. Volatile assets whose relative prices partly mean-revert pay a rebalancing premium. Test against buy-and-hold BTC, because alts that bleed against BTC destroy it.
- **New: the Omori ladder.** Combine V2 and N-12: after a shock, keep bids off, then return in steps as the Hawkes intensity decays (1, 3, 8, 20 min). This trades the aftermath instead of the wick.
- **New: contagion-aware bidding.** After a BTC crash, coins that haven't crashed yet are the dangerous ones (+3.7 pp within 1 h). Pull or deepen their bids for a declared window (N-03). On a venue with perpetuals, short the laggards as a separate sleeve.
- **New: cash-and-carry when a derivatives venue exists.** Long spot plus short perpetual earns funding when it is positive. Budget for basis risk, two-venue capital and exchange risk. This is the most capacity-rich crypto carry trade.
- **New: a weekend ladder variant.** Weekends have fewer major jumps and showed better dip-setup returns (T-09, BT-16). Test separate weekend distance and size as one predeclared variant.
- **New: prop-firm sleeve on FTMO MT5.** Run only bounded-tail, low-turnover rules that respect the firm's daily and total loss limits (check the current rules). The ladder lost off crypto, so don't port it there.

* **From your Prosperity notes: look for the structural trade first.** Conversions, basket spreads and disclosed counterparties paid more than modelling price drivers. On Revolut X the structural candidates are cross-quote parity (M2), the stablecoin peg (M3) and leader lag (Track 2).
* **From your trend blueprint: build T1 as an ensemble.** Combine horizons from 5–10 to 250 days, each risk-scaled and squashed by tanh(m/c) with c of 2–4. Weight horizons by recent after-cost performance, w ∝ exp(η·P), shrunk toward equal. Cut an expert's weight when it fails across many assets at once.
* **Caution on inventory-backed quoting, from your multiscale note.** Market making and directional holding keep conflicting, because they apply micro-scale correction logic to macro-scale drift. Let the trend sleeve own the core inventory, and let the quoter only lean on it, never trade it down to flat.

## 5. Risk dynamics

Your main risk is that every resting bid fills in the same selloff and the coins keep falling. Correlation rises in crashes, crashes spread, and the worst loss in surviving-coin data understates what a collapse can do.

### What your data shows about risk

- **Coins move together more in crashes.** In BTC's worst 5% of hourly bars, 47–58% of coins were also in their worst 5% (ETH 67%). In the best 5%, the share was 35–47%. The gap is +10 to +15 pp hourly and +16 to +36 pp daily, robust on 19 of 21 coins (X1-b).
- **Crashes spread and repeat.** When BTC crashes (3σ hourly), other coins crash in the same hour 31–50% of the time, against a usual 0.7–1%. Coins that escaped catch up: +3.7 pp in 1 h, +6.2 pp in 6 h. A broad crash makes another one +5.9 pp likelier within 1 h and +11.0 pp within 24 h (X4).
- **Crypto crashes now reach FX and metals.** Their same-hour jump rate rises +5.6 to +6.7 pp, almost all in the second half of the sample (X4-e, mixed).
- **Others' shocks warn earlier than your own volatility.** With half the coins shocked, own-shock risk rises +6.4 pp (SE-09, N-16).
- **The ladder's failure mode is a wick that doesn't come back.** A local collapse, news, a delisting, a stale leader or many coins filling together in a market-wide selloff.

### Stops, gates and overlays

- **Stops help only when moves persist.** That matches Kaminski & Lo. On intraday drops that kept going, a stop cut losses in 31 of 32 cells. On crypto drop-buying, where drops reverted at random-walk rates, a stop took Sharpe from −2.3 to −5.9. A 0.45% stop improved only 12% of 1,656 matched pairs (BT-11).
- **No regime gate passed.** The best hold-out difference had t 1.6, mostly by trading less. Every jump gate cut the Bitstamp ladder's Sharpe (4.18 ungated vs 2.11 bull-only).
- **Book rules rarely bind.** Daily stops, drawdown brakes and kill switches never triggered in the off-crypto tests. They are disaster insurance, not alpha.
- **An ML risk filter overfit.** Sharpe 3.30 in discovery became 0.13 out of sample.

### Risk measures in your notes

- VaR and CVaR, conditional drawdown-at-risk (CDaR), and an enhanced CDaR that scales exposure by drawdown depth, recovery speed and vol-of-vol.
- Student-t tail index ν from a rolling log-moment identity, valid even where variance doesn't exist.
- Record counts: n independent draws give about ln n + 0.577 running maxima. Too many records means trend or a changing tail.
- The shadow mean E\[X · 1{X > K}\] beyond the current record K. In a Pareto tail it decays only polynomially, so size deep bids on it, capped at a 100% loss.
- Break detectors: Levene and Fligner on |r| before and after, CUSUM, BOCPD, and Wasserstein distance on standardised returns.
- A six-part risk map: statistical dispersion, factor concentration, liquidity and funding, model and estimation, governance, decision infrastructure.

### Ideas to add

- **New: a hazard-driven risk throttle.** Cap total resting notional as a function of the Hawkes shock intensity, the count of peers shocked and breadth. This turns your strongest findings (SE-03, SE-09, X4) into one live control, scored by downside avoided against upside forgone.
- **New: a crash scenario library.** Replay the ladder through May 2021, the LUNA collapse (May 2022), FTX (November 2022), the USDC depeg (March 2023) and August 2024. Report the joint-fill loss in each.
- **New: a standing joint-fill stress.** Assume every coin with a resting bid fills in one BTC selloff, then falls a further tail amount. Cap total resting notional so that loss stays inside a declared budget.
- **New: venue and custody risk as a line item.** Keep most capital off-exchange, split across venues once you have more than one, and monitor withdrawal health. Treat a stablecoin depeg as a portfolio scenario.
- **New: a model-risk register.** For each live model, list its assumptions, the data it needs, its refit date and the condition that switches it off.
- **New: a correlation-concentration alarm.** When the top eigenvalue's share of the correlation matrix jumps, your 20 coins are behaving like one. Cut per-cluster caps rather than per-coin caps.
- **New: test the drawdown governor directly.** Compare clip(1 − aD, λ\_min, 1) against a fixed budget at matched average exposure. Keep it only if it lowers tail loss without simply trading less.

* **From your layer notes: time-decaying stops.** Start wide and tighten as the holding limit nears. That fits your finding that early tight stops hurt reversion entries (BT-11), while still capping trades that go wrong for a persistent reason.
* **From your layer notes: a liquidity buffer.** Keep reserve capital that only the fast layer may draw on in a shock, so a joint fill never forces a sale elsewhere.
* **From your operating plan: scenario overrides.** Pause or shrink trading through central-bank announcements, and ignore model signals for a few minutes after a large gap. These are rules, not models, so they can run from day one.
* **From your operating plan: P&L anomaly alerts.** Flag any hour whose P&L falls outside the band the risk model predicted. It catches broken fills and stale data faster than drawdown limits do.

## 6. Portfolio management

Start with frozen, transparent risk budgets and cash as an explicit allocation. Every blend you tested so far did worse than the ladder alone. A learned allocator has to beat simple budgets out of sample before it gets control.

### What the tests showed

- **Nominal diversification failed.** Ladder + liquidity-gap: Sharpe 0.81, DD −26.9%. A 25% trend / 75% gated-ladder blend also underperformed the plain ladder.
- **Twenty coins with similar BTC beta are one position in a selloff.** Portfolio volatility is √(wᵀΣw), never a weighted sum of volatilities. Estimate Σ from genuine out-of-sample strategy returns on shared timestamps.
- **Vol targeting evens risk but leaves Sharpe unchanged** (0.057 → 0.058). It also levers up after quiet spells, just before jumps, so it needs caps.
- **Kelly (∝ μ/σ²) is a comparator only.** Estimation error makes full Kelly far too aggressive. Staking progressions such as Labouchere change when losses come, not how big they are on average.

### The framework your notes converge on

- **Sleeves emit target exposure per coin.** Targets are netted once, and one maker quoter works toward the net target.
- **Sleeves differ only in urgency.** Trend can wait hours, residual reversion minutes, the ladder seconds.
- **Adapt sizes, not rules.** Refit σ, β and thresholds monthly on a trailing 6–12 months, and never in a drawdown. Average neighbouring parameters (T1 at 12/48, 16/64 and 24/96) instead of picking the best.
- **Shrink sleeve budgets toward equal.** Shift risk slowly toward sleeves with positive out-of-sample net markouts. A sleeve whose live results drift from its replay beyond a declared tolerance pauses itself.
- **State sets size before strategy.** Strategy switching waits until a frozen map beats an exposure-matched control.
- **Four holding layers can coexist:** microstructure (seconds to minutes, near-flat inventory), short-term (minutes to days), medium-term (days to weeks) and strategic (weeks to years), each with its own target and budget.

The later objective, once forecasts and states are calibrated:

```latex
w_t^*=\arg\max_w\Big[w^{\top}\hat\alpha_t-\frac{\gamma}{2}\,w^{\top}\hat\Sigma_t w-C(w,w_{t-1})\Big],\qquad \hat\Sigma_t=\sum_k p_k\Sigma_k+\sum_k p_k(\mu_k-\bar\mu)(\mu_k-\bar\mu)^{\top}
```

The regime-mixture covariance adds a between-state term, so uncertainty about the state itself raises estimated risk.

### Ideas to add

- **New: budget by independent bets, not by coins.** Cluster coins by residual correlation (layer-1s, memecoins, exchange tokens). Cap risk per cluster and per BTC-beta unit, then split within each cluster.
- **New: measure return on reserved capital.** The ladder reserves cash for many bids but fills few. Report return on reserved capital beside return on filled capital, and charge each sleeve for the cash it ties up. Ranking sleeves on that number is fairer than Sharpe alone.
- **New: put idle cash to work, explicitly.** Treat reserved-but-unfilled cash as a sleeve with its own yield and risk (a money-market or treasury position off-exchange, not exchange “earn” products). Count its counterparty risk.
- **New: internal crossing.** When one sleeve wants to sell what another wants to buy, net them before any order. That saves fees, rate-limit budget and signalling.
- **New: allocate on deflated or probabilistic Sharpe.** Shrink each sleeve's Sharpe for the number of variants tried and for return autocorrelation before it influences budgets.
- **New: track replay drift as a portfolio metric.** Compare each sleeve's live P&L with a replay of the same period on the frozen code every week. A widening gap is the earliest warning that fills, latency or the market changed.

* **From your operating plan: one KPI table for every sleeve.** Score return (Sharpe, Sortino), risk (volatility, drawdown, VaR, concentration), probabilities (loss beyond a threshold, regime shift) and utilities (liquidation speed, costs, leverage). The allocator then works from one shared table.
* **From your layer notes: hierarchical risk.** Add up risk from sleeve to layer to firm in one VaR or expected-shortfall view. Move budget between layers on after-cost performance.
* **From your trend blueprint: a crisis overlay.** When correlations jump, shift risk toward diversifiers instead of only to cash. On spot crypto alone there is little to shift to, which is another reason to add gold, FX or rates once a broker exists.
* **From your aggregation results: the basket outgrows the typical coin.** With fixed weights the basket's mean equals the weighted mean of its parts, but its compound growth is higher (the Jensen gap), so most members trail it. That supports the rebalancing-premium idea in section 4 and argues against concentrating in a few coins.
* **New: estimate capacity with the square-root law.** Impact ≈ Y·σ·√(Q/V), with V the coin's daily volume. Solve for the order size at which expected impact eats half a sleeve's edge. That is the sleeve's capacity, and it tells you when more capital stops helping.

## 7. Inventory dynamics & mechanics

On a spot venue, inventory is the strategy's position, its risk and its only way to sell. So the reservation price should lean toward the firm's netted target inventory, not toward zero. Your turbulence analogy fits: trade off speed against stability so you are never left holding inventory you don't want.

### Mechanics your notes fix

- **Spot constraints.** No shorting. A sell needs inventory bought earlier. Funds are committed when an order is posted, so cash is reserved at submission, not at fill.
- **Worst-case limits.** With inventory q, outstanding buys B and sells S, check q + B ≤ L and q − S ≥ −L separately. Never assume both sides fill together. Count in-flight orders against limits.
- **Inventory is shared.** Strategies proposing the same coin share its exposure, cash and order budget.
- **Reservation price.** Avellaneda–Stoikov centres quotes on r = s − qγσ²(T − t), with total spread γσ²(T − t) + (2/γ)ln(1 + γ/k). Long inventory lowers both quotes. GLFT removes the horizon and adds limits. Cartea–Jaimungal adds a running inventory penalty and short-term alpha.
- **Three separate levers.** Quote width, centre shift and size respond differently to volatility. A rise in σ can justify wider quotes, a stronger inventory penalty or smaller size, each tested separately.

* **The market maker's P&L identity (NB-01).** P&L ≈ spread capture − adverse selection − inventory risk − overtrading cost. Every quoting rule manages that balance; direction is secondary.
* **At the limit, remove the order, don't just skew it.** At the cap, cancel the side that adds risk and quote only the side that flattens.
* **Tune to the weakest skew that keeps inventory inside the limit 99% of the session.** Too weak a skew keeps hitting the cap; too strong a skew stops fills.
* **Take rarely, make constantly.** In the recorded test, a taking layer cut P&L from about 2,300 to about 1,600 by taking too often on weak signals. Take only when price is 6–10 ticks through fair value and the trade reduces inventory: “never fight your own book”.

### A worked skew schedule (from your notes)

Fixed 20-point width, ±80 cap, centre r = f − 10q/80:

| Inventory | Bid | Ask | Treatment |
| --- | --- | --- | --- |
| −80 | f | f + 20 | Bid only |
| −40 | f − 5 | f + 15 | Size to capacity |
| 0 | f − 10 | f + 10 | Symmetric |
| +40 | f − 15 | f + 5 | Size to capacity |
| +80 | f − 20 | f | Ask only |

Soft bands: quote normally below 40 units, reduce the risky side from 40 to 70, quote only toward flat from 70 to 80.

### How to measure inventory economics

- Mark P&L as cash plus inventory value, and also report a terminal liquidation.
- Signed markouts s·(m at t+h − fill price) at 1 min, 5 min, 1 h and 4 h split entry quality from later drift.
- Track time-weighted inventory, occupancy of each inventory band, worst projected inventory, forced-unwind losses and leftover inventory at the time stop.

### Ideas to add

- **New: a target inventory for each state.** In calm markets, allow longer holds and fuller inventory. Inside a shock cluster, shorten the maximum hold, lean asks lower and stop adding. This is your turbulence sizing written as an inventory rule.
- **New: tranche the take-profit.** Split each ladder fill into maker exits: part at the anchor, part at the anchor + 0.5σ. Wicks often overshoot their anchor, and a single exit gives that away.
- **New: beta-net across coins.** If the ladder fills ETH, cut BTC and other high-beta bids by the beta-weighted amount. Inventory in correlated coins is one inventory.
- **New: price inventory time.** Charge each sleeve an internal cost per unit of inventory-hour, rising with the state's risk. Sleeves that tie up risk for little return lose budget automatically.
- **New: decompose inventory P&L every day.** Split it into spread captured at entry, drift while held, exit cost and fees. If the drift term carries the result, you are running a directional strategy that looks like market making.
- **New: an inventory unwind playbook.** Decide in advance how inventory leaves when a kill switch fires: maker asks re-pegged for a declared window, then taker. Test that rule in replay, because it is what you will run on your worst day.

## 8. Execution & order management

Fill modelling decides every maker result in your archive, so execution is where the firm's edge is won or lost. A simulated RL maker's Sharpe of 31.5 fell to 3.0 at 2 bp of costs and went negative at 4 bp.

### Revolut X order mapping

| Leg | Order | Explicit fee | Note |
| --- | --- | --- | --- |
| Entry | `post_only` limit, GTC, re-pegged by replace | 0 bp | Replaces don't count against the 1,000 new orders a day; the order ID changes on replace |
| Take-profit | Resting `post_only` limit, or the `tpsl` take-profit leg | 0 bp if it rests | Check whether a triggered `tpsl` leg rests or takes |
| Stop-loss | `tpsl` stop or `conditional` with `trigger_price` | Assume 9 bp + slippage | A trigger is not a guaranteed price; gaps go through it |
| Time exit | `post_only` ask re-pegged for a declared window, then market | 0 or 9 bp | Fix the window before testing |

### Cost arithmetic

| Entry | Exit | Fees | Where it arises |
| --- | --- | --- | --- |
| Maker | Maker | 0 bp | Ladder take-profit, two-sided quoting |
| Maker | Taker | 9 bp | Ladder time exit, stops |
| Taker | Taker | 18 bp | Momentum or lag trades crossing both ways |
| 3 × taker | — | 27 bp | Triangular loop |

At 18 bp, a 30 bp gross move leaves 12 bp before spread and slippage. Zero maker fee is not zero cost: queue delay, missed fills, adverse selection, cancel latency and leftover inventory remain. Report each strategy's cost crossover, the total cost at which its edge reaches zero.

### Fill rules and the maker harness

- **Conservative fills:** a resting bid fills only on strict trade-through. When a bar touches both stop and target, the stop counts first. No take-profit credit on the entry bar. Fill at the limit, never at min(limit, open).
- **Four comparisons per candidate:** a taker twin, a random-time maker twin matched on hour and volatility, a sign-flip null, and a ledger of what the unfilled signals would have earned.
- **Report:** fill rate, net bp per fill, markouts, share of exits by stop and their slippage, Sharpe with cash reserved, drawdown and trade count. Costs: maker 0 bp, stop and time exits 9 bp + 2 bp spread, stress run +5 bp trade-through.
- **Pass:** net > 0 with t > 2 and z > 2 against the null, the same sign in the hold-out, positive across most of a small grid, and at least 30 trades per split.

### Order management

- **State machine:** NEW, ACK, PARTIAL, FILLED, CANCEL\_PENDING, CANCELED, REJECTED, EXPIRED, UNKNOWN, then reconcile. A cancel request is not proof of cancellation.
- **Idempotent client order IDs.** Reconcile balances and open orders at startup and on every loop.
- **Kill switches:** stale price or book, daily loss, risk-limit breach, excess slippage, lost connectivity, unexpected position, high error rate, failed data checks.
- **Venue budgets:** 300 active orders per account, so refreshing 280 orders at 10 replaces a second takes at least 28 s. Use one sub-account per sleeve.
- **Same code for replay and live.** Your current paper runner runs the old fixed-1%, 24-hour ladder, not the 12σ strategy behind the headline numbers.
- **Security first.** Your notes held a Binance API key and secret in plain text, twice. Revoke them if they were ever live. Load keys from environment variables, with withdrawals disabled and an IP whitelist.

### Execution lessons from your reading

- Anchor on the liquid market and quote in the illiquid one (Ready Trader Go winners).
- Don't make markets into news: adverse selection arrives all at once (UChicago 2026 winner).
- Don't rest orders in products you are unsure about. Late in UChicago, teams trapped resting orders with extreme prices.
- Almgren–Chriss schedules are fragile. Near-identical impact kernels give wildly different schedules, and an optimum that exploits its own impact model is a broken simulator.

* **Trade only two-sided books (Rule 17.2).** When any leg loses its best bid or best ask, a parity gap can be fake because it is no longer executable. This applies directly to cross-quote parity (M2) and leader-anchored quoting.
* **Reprice on every new mid tick and after every fill (NB-01).** Then measure on Revolut X whether joining the touch or improving it by one tick pays better.
* **Pace execution by signal strength (operating plan).** Speed up when the signal is strong, slow down or pause as it weakens. Implementation shortfall is the average fill minus the decision price.

### Ideas to add

- **New: canary live orders early.** Place minimum-size ladder bids on a few liquid pairs as soon as the replay is fixed. Real fills calibrate the fill curve and adverse selection faster than any backtest.
- **New: value-ranked re-pegging.** Re-peg an order only when price has moved enough to change its fill probability materially. Spend the replace budget on the orders with the most expected value first.
- **New: implementation shortfall per sleeve.** For each signal, compare the decision-time mid with the average fill, and add the cost of missed fills. Publish it weekly next to P&L.
- **New: move off the desktop.** Run the engine on a cloud server close to the exchange, with clock sync (chrony) and a watchdog. Measure the latency gain first, but the uptime gain alone is worth it.
- **New: separate maker and taker exits by state.** In calm states, try maker time exits. In shock states, take immediately. Test whether that rule beats a fixed exit at equal holding time.
- **New: a pre-trade simulator check.** Before each order, compute its worst-case effect on inventory, reserved cash and loss limits. Reject in software before the venue ever sees it.

* **Compliance: strike “decoy orders” from the operating plan.** The plan lists showing orders on the opposite side to nudge price before buying, and calls it legal. It is spoofing, which is market abuse under UK and EU rules and a crime in the US. Your own plan elsewhere rules out manipulation and quote stuffing, so remove the tactic outright. The same goes for splitting orders across accounts specifically so they can't be aggregated: use sub-accounts to organise sleeves, never to hide size from a venue or a regulator.

## 9. What the categories leave out

Your list covers the trading stack. A firm also needs a research process that resists self-deception, infrastructure that can't invent profit, operating discipline, a credible track record and a route to capital.

### Research process and validation

- **Write the hypothesis before the test.** Your template covers the hypothesis, mechanism, data, event at t, outcome, null and a pass rule set in advance. Keep using it for every new idea.
- **Log every variant, not just survivors,** in one research ledger. Adjust with deflated Sharpe, White's Reality Check or Hansen's SPA. Shrink t-stats by about √((1 − φ)/(1 + φ)) for return autocorrelation φ.
- **Your 2024–26 data is now development data.** It has been inspected too often to be a hold-out. Fresh evidence comes from Bitstamp 2012–18 (transportability), the untouched off-crypto data from June 2020, and a forward shadow run.
- **Sample floors:** at least 30 training trades per state cell. For standalone strategies, aim for 850+ trades over two or more independent years.
- **Standard controls:** sign-flip, matched random entry, delays of 1, 2 and 5 bars, raised costs, and dropping the best coin and the best week. Choose parameters from flat, broad regions.
- **Promotion path:** research → funded replay → shadow run on frozen code → minimum-size canary → small live → scaled live, with a declared gate at each step.

### Infrastructure

- **Layers:** data → features (available information only) → model (forecast + uncertainty) → policy (desired exposure) → portfolio (shared capital and limits) → execution → ledger. The ledger never sees the model, so a forecast can't quietly create profit.
- **Storage:** append-only raw event journal, Parquet and DuckDB for analytics, state snapshots keyed by symbol and available-at time so any live decision can be replayed exactly.
- **Language:** Python for research and orchestration. Move a path to C++, Rust or Numba only after a measured bottleneck.

### Operations and governance

- Dry run on live data → canary with hard caps → daily reconciliation → weekly fill-rate, alpha-decay and calibration review → monthly stress and attribution.
- Stop on a data gap, ledger mismatch, broken quote, venue outage or invalid fill. Never re-optimise during a crisis.

### The theory programme, put to work

Your aggregation results give the firm a practical rule. Additive quantities (order flow, inventory, money) carry across horizons and sleeves exactly. Squared quantities (variance, impact) split into a collective part and an internal part. Netting sleeve inventories is therefore exact, while netting their risks is not. The collective share κ = |X|² / Σw|x|² of a basket is a ready-made dispersion feature (XAS-02). How κ changes with bar length tells you how fast a market-wide move spreads, which bears on execution horizon. Your synthetic bench showed κ rising from 0.15 at 1 s to 0.78 at 5 min, which needs real data.

### Your operating plan, right-sized

Your business plan describes the firm as four functional layers: business strategy (which ventures), portfolio and internal management (capital per strategy, judged on a KPI table), trading strategies (the alphas) and execution (fills and impact). Objectives flow down and telemetry flows up. These layers cut across the horizon layers (HFT, short, medium, long) at right angles.

- **Your plan's own phase 1 is the right size for now.** It calls for scenario models, classical allocation on daily data, a handful of rule-based strategies, TWAP/VWAP-style execution, no FPGA, and a human approving every allocation. FPGAs, co-location and deep-RL allocators belong to phases 2–3, and they buy nothing on a REST venue 100–150 ms away.
- **The idea-to-impact loop is your promotion path for ideas.** Intake → triage (green, yellow, red) → sandbox → live shadow → controlled rollout → blameless post-mortem → reward. Run every new hypothesis through it, including the ones in this doc.
- **Engineering rules worth adopting now:** a watchdog that restarts a failed process and tells the allocator; gateway checks on every order for fat fingers and price collars; versioned models with shadow A/B runs before any switch; least-privilege keys.
- **Competitive intelligence, from public data only:** a monthly one-page brief on venues and rivals, covering fee changes, new pairs, outages and hiring.
- **Growth rule (Definition 27.1):** expand when clearly ahead; stabilise and fortify when level or behind. For the firm today, that means no new venues or asset classes until one sleeve is profitable live.
- **People and brand stay plans until you hire or raise capital.** The five employment tracks and three committees come later. The one piece to adopt now is the Risk committee's job: a written risk policy reviewed on a fixed date. The Tomorrow Group brand (“For a better Tomorrow”, deep blue and gold) is ready for the websites when you start raising capital.

### Ideas to add

- **New: a written risk policy, even as a one-person firm.** State the limits, who may change them and a cooling-off rule: no limit change takes effect until the next day. This protects the firm from you on a bad day.
- **New: automated ledger tests.** Run conservation checks (quantity and cash balance on every fill, E17), crash-and-reconnect replays (SYS-06) and a nightly replay regression in CI. An accounting bug is the most expensive kind of fake alpha.
- **New: make the live track record verifiable.** You plan to run live for a year to show the alpha, returns and drawdown. Keep exchange statements, connect a read-only API key to an independent tracker, and report monthly net returns and drawdowns in a fixed format. Keep research P&L separate from live P&L.
- **New: an incident log and post-mortems.** Record every outage, bad fill and manual intervention with its cause and fix. Prop firms and allocators ask for exactly this.
- **New: map your routes to capital.** Own capital first, then prop-firm capital (FTMO) for strategies that suit its loss rules. External money in the UK generally needs FCA authorisation or an authorised host. I'm not a lawyer, so take legal advice before taking anyone's money.
- **New: use your side businesses as a research moat.** The Quant Archive, Tomorrow Library and Tomorrow Markets can publish your negative results and methods without revealing live edges. That builds credibility for raising capital later, and the income funds trading capital.
- **New: a quarterly kill review.** Each quarter, retire the weakest sleeve or idea unless its evidence has improved. Research time is the firm's scarcest input.

## Suggested order of work for the next 90 days

Fix the accounting first, start recording data second, and only then test new alphas. Most of the steps below reuse work you have already specified.

1. **Day 1: security.** Revoke any exposed API keys and move secrets to environment variables, with withdrawals off and an IP whitelist.
2. **Week 1: start the quote recorder.** Record Revolut X and leader-venue books, trades and your latencies, and keep it running continuously. After a week, run the level-1 tests (OFI law, microprice, square-root impact) that the test bench could only run on synthetic data.
3. **Weeks 1–3: funded, marked ladder replay.** Reserve cash at submission, fill at the limit, mark inventory every bar, and include SOL. Gate: the ladder keeps a positive net Sharpe after the fixes, or it is retired honestly.
4. **Weeks 2–6: state engine v1.** Build the modules allowed to touch orders: data health, execution and liquidity, volatility, jumps and tails, cross-asset breadth, breaks, and the seasonality clock. Run the volatility bake-off (EWMA, GARCH-t, HAR, RFSV) and wire the QLIKE winner into every distance.
5. **Weeks 3–4: canary.** Place minimum-size ladder bids on 3–5 liquid pairs, using one sub-account. Calibrate the fill curve and markouts from real fills.
6. **Weeks 4–6: shock-throttle test.** Join shock counts, peers shocked and time since shock to ladder fills (N-11, N-12, N-16). Gate: lower tail loss at matched exposure.
7. **Weeks 4–8: three leads through the harness.** Run T1, M1 and V1 with the taker twin, random-time twin, sign-flip null and missed-signal ledger.
8. **Weeks 6–8: joint-fill stress and tail sizing.** Run the crash scenario library and set per-coin and total resting caps from the shadow mean.
9. **Weeks 8–12: shadow-run the combined book.** Net the surviving sleeves into one target per coin, run the maker quoter toward it on frozen code, and compare it with the best single sleeve.
10. **Week 12: promotion review.** Promote only what passes every gate. Write down what was retired and why.

### Open decisions

- Which FX or equity broker, if any, joins Revolut X? Without one, the FX and equity families stay on paper.
- Will you add a derivatives venue? Perpetuals unlock shorts, funding carry and contagion hedges.
- What daily and total loss limits will the firm's own risk policy set before any capital scales up?

