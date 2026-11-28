

# Portfolio exposure and joint risk

[Category index](../START_HERE.md) · [Source guide](../source_index/Sources.md)

**What happens when signals and positions share capital?** Joint tail loss, simultaneous fills, diversification and exposure-matched routing.

The earlier jump-state routing test failed on later splits. Only 5 of 32 other gates beat their unfiltered account in both later periods, before correcting for model selection. Joint fill or routing comparisons need the same funded capital and exposure. (Market State, “What the evidence already says”, Alpha tested #11/36.)

**Test design.** Use simultaneous market paths, a common capital budget and comparable gross exposure. A multi-asset fill episode is one common risk event. Measure joint losses, concentration and time spent in drawdown.

### Proposed tests

Each row is open. The data column identifies the inputs needed for the comparison.

| ID and origin | Hypothesis | Decisive comparison | Data | Source and related IDs |
| --- | --- | --- | --- | --- |
| <a id="r-port-01"></a>**PORT-01** · From research notes | Cross-coin passive bids fill together during shocks more often than a marginal fill model predicts. | Estimate marginal per-asset fill probabilities, then compare observed numbers of simultaneous fills and funded 1 h tail losses with an independent-fill baseline and a shared BTC-state model. Preserve episode-level dependence in uncertainty estimates. | Synchronized multi-coin submissions and funded fill replay | Framework FND-007, State M4 and [LOG/X4-d](10_cross_asset_dependence_and_contagion.md#r-log-x4-d). [LOG/X4-d](10_cross_asset_dependence_and_contagion.md#r-log-x4-d), [EXE-02](14_execution_fills_and_inventory.md#r-exe-02) |
| <a id="r-port-02"></a>**PORT-02** · Follow-up | A regime-routed strategy portfolio improves net outcomes beyond the effect of simply cutting exposure. | Freeze routing before evaluation. Compare against constant weights and an equally exposed schedule with matched turnover and capital limits. Score marked net returns, drawdown and time invested on later dates. | Causal state history and contemporaneous strategy return/fill streams | QRD H8/H9 and State evidence table. [REG-01](12_regime_transitions_and_structural_breaks.md#r-reg-01), [EXE-02](14_execution_fills_and_inventory.md#r-exe-02) |
| <a id="r-port-03"></a>**PORT-03** · New question | Staggering entries from highly correlated signals changes tail loss even at the same daily notional and average exposure. | With the same signals, compare immediate execution to a fixed staggered schedule and equally delayed control. Match realised exposure where feasible, include foregone signals and compare 1 h expected shortfall and net performance by common market episode. | Timestamped signals, funded order replay and synchronized returns | New timing-of-exposure comparison. [PORT-01](#r-port-01), [PORT-02](#r-port-02) |

## Earlier research in this category

### Historical study rows

Source wording is retained below. A bare ID inside quoted study text refers to the older log. NB, HYP, NOTE and PREV are defined in the source guide.

| Historical ID | Source question or run | Source test | Reported result | Source assessment | Evidence code |
| --- | --- | --- | --- | --- | --- |
| <a id="r-log-bt-20"></a>**LOG/BT-20** | Portfolio of the relative-value fade (equal weight, one bar late) |  | Both sides: 5.6% a year at zero cost, -3.6% at 9 bps. Long only: 13.6% falling to 8.7% (Sharpe 0.73 to 0.51), which includes market drift. | Weak or mixed | NB |

### Strategy and model references

The following source IDs are indexed under this category in [Alpha_and_model_cards.csv](../source_index/Alpha_and_model_cards.csv).

ALPHA/TEST-11, ALPHA/TEST-22, ALPHA/TEST-23, ALPHA/TEST-36, ALPHA/V6, ALPHA/IND-09, ALPHA/H8, ALPHA/H9, ALPHA/E10, ALPHA/E18, ALPHA/TR-01, ALPHA/C1, ALPHA/C5



# What the attached siglab run supports

This review uses the ten attached CSVs preserved under `research/prior_siglab`. They are earlier,
aggregate research outputs, not a new run of the strategy/regime extension.
`python tools/review_prior_results.py` reproduces the row counts and the summary JSON.

## Training picks did not survive this hold-out

| Training-selected strategy | Discovery Sharpe | Discovery CAGR | Hold-out Sharpe | Hold-out CAGR | Hold-out max DD | Hold-out trades |
|---|---:|---:|---:|---:|---:|---:|
| Thin drops, 15-minute, k=2, bottom 10%, maker, no extra stop | 1.28 | 0.27% | -1.01 | -1.22% | -3.75% | 232 |
| Sigma fade, hourly, w=50, k=3, opposite-band exit | 1.04 | 3.16% | -0.98 | -6.01% | -20.65% | 297 |

Source: `scoreboard.csv`. CAGR fractions have been converted to percentages; small positive discovery
returns are not large annual returns. The selected rows have 30 and 86 discovery trades respectively.

In `s1_books.csv`, all **48 hold-out variants have negative Sharpe** (best -0.11).
In `s3_books.csv`, all **48 hold-out variants have negative Sharpe** (best -0.47).
These tables do not establish that a profitable out-of-sample cell can be selected by another threshold tweak.
They motivate a new conditional hypothesis with a competing explanation, not activating the old unconditional fades.

## Price structure remains an unconfirmed conditioning variable

`s4_phases.csv` contains 120 rows across anchor windows, phases, horizons and splits.
Its adjusted q-values range from approximately 0.983 to 0.991: none provides conventional adjusted
significance for the tested phase-return effects. The hold-out z-statistics range from -2.01 to +1.43;
an isolated unadjusted statistic near two is not strong support after this search.

This does not establish that every higher-low or range-location strategy must fail. It means this run
does not justify declaring the phase itself predictive. The new lab exposes the features and tests both
boundary fades and breakouts, and publishes pivots only at their actual confirmation time.

The example bottom-10%, n=15, k=1 drop row recovered 79.7% of the time in hold-out,
versus 78.6% in its null. Its touched-rate z is 1.20 and its 6-hour excess-return z is -1.15
(`s1_events_ref_all.csv`). A high recovery probability alone is not a profitable-trade criterion.

## Coverage and accounting limits

The supplied event/phase tables show **two discovery coins and three hold-out coins**. The book tables
contain 365 discovery days and 1,030 hold-out days. This is narrower and less uniform than the older
20-coin edgelab summary. The aggregate exports do not identify the exact available calendar boundaries
or permit reconstructing a point-in-time asset universe. Keep symbol coverage fixed when comparing a new run.

The previous tables use siglab's book accounting. The current engine marks open inventory each execution
bar and reconciles signed P&L, fees and funding to cash. Aggregate trade summaries alone cannot audit
intrabar fills, equity marks or signal causality. No numerical result above certifies those mechanics.

There are no newly computed historical returns for the new conditional strategies in this delivery.
Generated demonstrations validate the software path; Mark's local candle archive is still required
to assess the actual matches.



# Data inputs and information clocks

Primary references checked 1 November 2026. Live acquisition is provided as runnable code but was not performed in this environment. Real replay uses only the supplied BTC minute archive. The thirty-asset run is synthetic.

| Family | Free route implemented | Useful current measurements | Actual clock / limitation |
|---|---|---|---|
| Crypto prices/volume | Binance public monthly ZIP + checksum; local per-asset archives | drift, volatility, shocks, ranges, participation | preserve 1 minute; no L2/L3 inferred from OHLCV |
| Universe | CoinGecko Demo/current ranking with explicit ID→pair mapping | declared membership and coverage | current snapshot is not a historical top-30 archive |
| Funding | `derivatives.fetch_funding` | settled funding/crowding context | settlement events; historical first-availability cannot be assumed from retrieval |
| Open interest | `fetch_open_interest` | quantity and notional changes, participation/leverage context | native minimum 5-minute history endpoint; provider recent-history limits apply |
| Futures basis | `fetch_basis_snapshot` | current mark/index deviation | receipt timestamp; per-symbol snapshot, not an invented basis backfill |
| Rates / yields / broad USD | `sources.fetch_fred` with free key and explicit vintage | level, changes, yield spreads | publication/vintage time; not reference-period midnight |
| FX | `sources.fetch_ecb_fx` | daily EURUSD / EURGBP / other reference context | ECB daily references, not executable minute FX quotes |
| Gold | optional yfinance GC=F or GLD | slower gold-related returns/risk context | futures continuation or ETF respectively, not spot; daily helper, not minute gold history |
| News/sentiment | no news collector implemented | optional future family | requires timestamped observations and incremental evidence |
| Order book | no L2/L3 collector implemented | actual spread/depth/imbalance later | record venue observations; volume/range remain proxies |

More information is useful only if available at decision time and incrementally informative. Start with thirty explicitly declared liquid non-pegged crypto assets. Add macro, derivatives and cross-asset groups separately. Preserve absent inputs rather than inventing observations to complete a feature matrix.

## External record format

`feature,value,observation_time,available_at,vintage(optional)`

`available_at` is the time the exact value could be consumed. Source event timestamps and client receipt timestamps differ. Derivatives collectors retain receipt provenance. Their default historical records become available at retrieval, not silently at an old funding/OI event time. The funding helper optionally permits an explicit event-latency assumption, labels it, and never calls that verified historical first availability.

FRED snapshots require an explicit vintage. Default availability is next UTC midnight after that vintage, since the date alone does not establish a precise intraday release. Fetch multiple vintages to reconstruct a release stream. ECB/gold current-history helpers default to retrieval-time availability, so they remain absent in earlier replay unless independent historical availability evidence is supplied.

## Source transformations

Example `feature_specs.json`:

```json
{
  "fred:DGS2": {"transform": "difference", "max_age": "5D"},
  "fred:DGS10": {"transform": "difference", "max_age": "5D"},
  "ecb:EURUSD": {"transform": "log_return", "max_age": "4D"},
  "gold_proxy:GC=F": {"transform": "log_return", "max_age": "4D"},
  "funding:BTCUSDT": {"transform": "level", "max_age": "12h"},
  "open_interest:BTCUSDT": {"transform": "log_return", "max_age": "20min"},
  "basis:BTCUSDT": {"transform": "level", "max_age": "5min"}
}
```

Review exact helper-returned feature names and units. A change of a yield expressed in percent is in percentage points; converting to basis points is an explicit transformation. A broad trade-weighted USD measure is not ICE DXY. Notional OI can change because prices change, so quantity and notional are separate features.

Transform `log_return` and `difference` over distinct source observation updates before carrying the result to minute decisions. A daily move must remain the most recently known daily move, not become zero at the next minute. Earlier-observation revisions do not replace a newer current observation. Known revised history can influence subsequent transformations only after the revision became available.

Maximum ages are feature-specific settings, not universal trading calendars. Weekend/holiday behavior must be reviewed. Expired data become missing/stale; an old observation should not receive a fresh timestamp simply because an endpoint is polled again.

## Primary references

- Binance archive fields, paths, microsecond change and checksums: https://github.com/binance/binance-public-data
- Binance derivatives market-data catalog (funding/OI/mark-index fields): https://developers.binance.com/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data
- CoinGecko current markets endpoint: https://docs.coingecko.com/demo/reference/coins-markets
- FRED observation/vintage API: https://fred.stlouisfed.org/docs/api/fred/series_observations.html
- ECB reference rates: https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html
- Gold proxy client: https://github.com/ranaroussi/yfinance
- Barndorff-Nielsen and Shephard, power/bipower variation: https://shephard.scholars.harvard.edu/publications/power-and-bipower-variation-stochastic-volatility-and-jumps

Minute resolution is the common decision clock, not a promise that every free source supplies historical minute observations.




# fundamental idea

The fundamental idea in trading:
 **fair value depends on who else is in the market.** The asset is worth whatever the next counterparty will pay, and that depends on whether anyone shows up, how many show up, and how well informed they are.

## The core statement

> **Trading is the act of standing between counterparties whose valuations disagree, and capturing part of the gap. How big a gap exists, and how much of it you keep, depends on how much interest there is and how much competition you face.**

Or more compactly: *buy from those who value it less than the next buyer will; sell to those who value it more than the last seller did.*

## The two axes

Your three scenarios fit on two dimensions:

| | **Low competition** | **High competition** |
|---|---|---|
| **High interest** | *Price setter.* You're the only one supplying liquidity, so you set the spread and earn a rent. Your own impact is the dominant force. | *Error harvester.* The price is roughly efficient, and you profit only from mismatches between buyers and sellers. Your edge shrinks as more skilled players join. |
| **Low interest** | *Illiquid.* There's nobody to trade with. Price is undefined or meaningless, and any trade happens at a large discount or premium. | *Crowded and dead.* Many traders chase a few counterparties. Spreads collapse and nobody makes money. |

**Interest** sets how much flow exists. **Competition** sets who captures it.

## The errors you harvest in the competitive quadrant

These are the drifts and reversions you described. They come from three sources:

1. **Information errors.** A counterparty doesn't know something yet: news, an event, a structural fact.
2. **Behavioural errors.** A counterparty knows but reacts badly: overreaction, anchoring, herding, panic.
3. **Constraint errors.** A counterparty knows and reacts rationally, but is *forced* to trade at a bad price: margin calls, rebalancing, mandates, inventory limits, needing immediacy.

Each source shows up at different horizons. Constraint and behavioural errors dominate at short horizons (microstructure, flow). Information errors tend to play out at medium and long horizons (repricing on fundamentals, regime shifts).

## Two refinements

- **Errors are relative.** You don't need to be right. You only need to be *less wrong than the person on the other side*, by more than your costs and your own price impact. That means edge isn't absolute. It's a function of your counterparties, which closes the loop back to "it depends on your audience."
- **You are part of the market.** In the monopoly and thin-market cases, your own trading moves the exit price. Strictly, the question isn't "is this price good versus fair value?" It's "is this price good versus the price I can *exit* at, given that I'm the one exiting?"

## As a single expression

$$
\text{Edge} \approx \underbrace{\mathbb{E}[\text{exit price} \mid \text{future counterparties}] - \text{entry price}}_{\text{gap you capture}}  - \underbrace{\text{impact}(q, \text{depth})}_{\text{your own footprint}} - \text{costs}
$$

Here the expected exit price depends on interest (is anyone there?) and competition (how much of the gap survives others getting to it first?).

If you want formal anchors for this, two classic models from market microstructure each formalise part of it. Kyle (1985) covers informed traders versus noise traders and how price impact depends on depth. Glosten–Milgrom (1985) explains why spreads exist when some counterparties know more than others. Your framing essentially generalises both by letting participation and competition vary.


*Note: We are therefore looking to hit these ideas best*\

reference   v[i,t] = a[i] + b[i]·F[t]              b from a trailing window\
deviation   d[i,t] = p[i,t] − v[i,t]               scaled by its own trailing volatility\
state       s[t]                                   two or three states at most\
forecast    E[r(i, t→t+h)] = b[i]·E[r(F) | s] − (1 − exp(−κ(s)·h))·d[i,t]

# Our idea

with the above as our premise, we have the following conditions.
1. We must be able to get in and out of a trade, meaning we do not want to be in illiquid markets.
2. 

We ought to earn money because of:
1. We utilise market "inevitabilities" to earn money on holding, buy, selling between events that are bound to happen.
2. We utilise market "inefficiencies" to earn money on minimising errors in the markets.
3. We utilise market "matching" to earn money on providing liquidity


## market inevitabilities
Here we are considering things that WILL happen in the markets at some point, regardless of how much we try to reduce errors in prices.

## market inefficiencies
- price discrepancies in currency pairs
- price discrepancies in lead-lag between currencies
- price discrepancies in venue-lag
- relative value discrepancy within an asset
- price discrepancy based on information
- liquidity gaps

## market matching
market making, 




# Market dynamics
# Research hypothesis log

Every hypothesis in `research_upgraded.ipynb`: how it was tested, what came out, and what is still open.

- **Data in the notebook:** 1-minute bars through 2026-10-24
- **Compiled:** 2026-11-14
- **Updated:** 2026-11-15. Rows V-27 to V-32, P-13 to P-25, TR-01 to TR-06 and PS-13 to PS-17 filled in; TD, SE, PR, MB and ST added. All from `hypothesis_tests.ipynb` (source code `HYP`).
- **Convention:** add rows, don't delete them. When a result changes, update the status and keep the old number in the result cell.

## Contents

1. [How to read this](#1-how-to-read-this)
2. [Where things stand](#2-where-things-stand)
3. [Volume](#3-volume)
4. [Price](#4-price)
5. [Trend/direction study](#5-trenddirection-study)
6. [Path study](#6-path-study)
7. [Volatility](#7-volatility)
8. [Cross-asset](#8-cross-asset)
9. [Backtests](#9-backtests)
10. [Shocks, precursors and the order book](#10-shocks-precursors-and-the-order-book)
11. [Contradictions and checks](#11-contradictions-and-checks)
12. [Backlog](#12-backlog)
13. [Template for a new hypothesis](#13-template-for-a-new-hypothesis)

---

## 1. How to read this

### Status

| Mark | Meaning |
|---|---|
| ✅ | Holds: robust in the test as it was run |
| 🟡 | Weak or mixed: small, only on some assets, or only before costs |
| ❌ | Does not hold |
| 🔁 | The opposite holds |
| 🔧 | Inconclusive: the test ran but needs fixing or more data |
| ⏳ | Not run, or no result on file |

### Where each result comes from

| Code | Meaning |
|---|---|
| `NB` | Output stored in this notebook copy, run on up to 26 assets: 22 coins, GBPUSD, USDJPY, XAGUSD, XAUUSD. |
| `NOTE` | Your own conclusion written in the notebook. No table is stored with it. |
| `HYP` | `hypothesis_tests.ipynb` (the `hyp_*` files). Six coins: BTC, ETH, SOL, XRP, ADA, TRX, 1-minute bars 2021-01-01 to 2026-10-24, run on 2026-11-15 outside your machine. Numbers are pooled over the six coins unless a coin is named; "6 of 6" counts coins with the same sign, or robust alone where it says so. Not yet run on the 26 assets. |
| `PREV` | Earlier run on BTC, ETH, DOGE, SOL, EURUSD and XAUUSD, read off your scoreboards on 12 and 13 Nov (chats "Volume and price revisit analysis" and "Crypto volume-price dynamics research"). Not stored in this copy and not repeated on the 26 assets yet. |

### What this copy of the notebook contains

| Section | Stored results |
|---|---|
| Data and the data-kit test | Yes |
| Volume (9 suites) | No. Only the taker-flow test on the flow files |
| Price (3 suites) | No |
| Path study | Yes |
| Volatility | No |
| Cross-asset (X1 to X5, F1, B1 to B3) | Yes |
| Everything on one board | Cross-asset rows only: 2,457 tests |
| Backtests (pattern, liquidity gap, market maker, cross-asset) | Yes |

The "what is already computed" table shows only `xa_pair` and `xa_relval` as done. Thirteen suites show "-", so the older rows of sections 3, 4 and 7 rest on your notes and on the earlier run. EURUSD could not be read in this run (`No timestamp column/index found`).

### Verdict rule

The notebook counts an effect when its Benjamini-Hochberg q is at most 0.05 inside its family **and** the sign is the same in both halves of the history. The older volume and price boards use an absolute z of 3 or more with both halves agreeing. Rows that only describe same-bar co-movement never count.

The `HYP` rows use the same rule on a pooled board: the effect is the equal-weight mean over the coins, its standard error adds the coins' contributions day by day (a day on which all six moved together counts once), and the p-value comes from a t distribution with as many degrees of freedom as there are independent blocks behind the row. Every input is known at the close of bar t; thresholds are ranks against the previous 30 days.

### Data

- 20 coins: 2021-01-01 to 2026-10-24, about 3.06 million 1-minute rows each.
- AURORAUSDT (from 2024-06, 36% of minutes with zero volume) and CROUSDT (from 2024-01, 30%) are thin.
- GBPUSD, USDJPY, XAGUSD, XAUUSD: 2023-01 to 2026-10-01, mid prices, tick volume.
- Taker-flow files for BTC, ETH, SOL: 2023-01 to 2026-08.
- Order books: BTC spot 4 days, BTC futures 3 days.

---

## 2. Where things stand

161 rows are logged below: 38 hold, 48 are weak or mixed, 35 do not hold, 14 show the opposite, 15 are inconclusive and 11 have not been run. Of these, 95 are from the 2026-11-14 compilation (20 hold, 26 weak or mixed, 24 do not hold, 4 opposite, 10 inconclusive, 11 not run) and 66 were added on 2026-11-15 (18 hold, 22 weak or mixed, 11 do not hold, 10 opposite, 5 inconclusive).

The model in the first two cells: a reference value `v = a + b·F`, the deviation `d = p - v`, a state `s`, and a forecast in which the deviation closes at speed `κ(s)`.

**Holds so far**

- Volume and absolute return move together in the same bar (V-05). Volatility persists: quiet stays quiet and expansion stays wide (PS-01, PS-03).
- Coins are tied together more in crashes than in rallies (X1-b). Crashes cluster in time and spread across coins (X4-b, X4-d).
- A BTC jump carries into the other coins for up to an hour, by about 1 bp (X2-c).
- Taker flow is positive for the next minute and negative over 15 to 60 minutes, within a coin and from BTC to the others (V-25, X5).
- Futures lead spot at sub-second scale, on three days of data (F1-a).

**Does not hold so far**

- The relative-value idea itself. The gap to β × BTC or β × market mostly does not close, and at one day it widens (X3-a). κ is near zero or negative for most coins.
- Price levels as magnets: high-volume zones, absorption bars, yesterday's point of control, VWAP (V-08 to V-12, V-20).
- "Squeeze, then expansion" (P-03), "H, L and C rising together is a trend" (P-02), and the session-gap and US-open rules (P-09, P-10).
- Buying a 1% drop with a fixed bracket (BT-06), and the 0.45% stop (BT-11).

**Nothing is shown to be tradable yet.** Sign patterns are worth about 0.4 bps per trade and die with a 0.5 bp offset (BT-02, BT-03). At 9 bps per side almost no cross-asset rule stays positive in both halves (BT-19). The maker results need a fill at the touch (BT-12) and do not carry out of sample (BT-14). The closest are the resting-order entries in BT-21, which are long only and include market drift.

**Added on 2026-11-15** (`HYP`: six coins, sizes in σ, no costs, nothing here is a backtest)

Holds:

- Dollar volume and volatility have both fallen since 2021, and they move together week by week (V-27, V-28).
- Below-normal volume for 10 to 30 minutes means a quieter next window, even at the same current volatility (V-32).
- Shocks behave like earthquakes. Aftershocks decay as a power of time with the same exponent on every coin (SE-01), recent shocks raise the chance of the next one far beyond what the last hour's volatility says (SE-03, SE-07), and shocks spread across coins within minutes, BTC and ETH first (SE-09).
- The minutes before a shock look different: ranges widening, volume ramping, moves speeding up, straighter paths, gaps between bars (PR-01, PR-05, PR-08, PR-09, PR-11).
- In standard units the six coins share one distribution (ST-01).

The opposite of the claim:

- Runs of closes reverse (TR-01), path extremes down bounce (PS-17), and a quiet stretch inside a trend comes before continuation, not the fade (TR-06).
- Big 1-hour falls rebound more often than they continue (P-25). Price moves away from the volume × return "action", not toward it (P-24). High-volume breaches extend less than low-volume ones (P-21).

Does not hold:

- The drop "landing" where volume comes back down, as a statement about direction (V-29); the regrowth-volume level (V-31); the O-H-L-C trend and its fade (P-13); record-high tops and "global bottoms" (P-17 to P-19); a short list of trend patterns (TR-02); trends ending on two smaller bars (TR-05); hourly range breakouts (TD-02, TD-04).

Small but consistent, the candidates to work on:

- Hourly momentum (TD-01) and the change-point alarm (TD-03).
- A break of the regression band tilts the next large move that way by 1 to 3 pp (P-22, P-23).
- A close 2 sd under its average: up more often than down by about 10 pp, mean return unchanged (PS-13; check 13).
- A quiet market in which volume picks up (SE-08).
- On one day of order book: imbalance, taker flow and one-sided pulling of depth all point the right way for the next 1 to 30 seconds (MB-07 to MB-09).

---

## 3. Volume

No tables are stored for this section in this copy, apart from the data-kit test and the flow files.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| V-01 | Volume is roughly lognormal; gold is the exception | Distribution tables per asset and per year (`volume_basics`) | Your note: holds for every asset except gold. Still open: is gold the exception for more of the market, and do the distributions change by year? | ✅ | NOTE |
| V-02 | Volume is mean reverting | Chunk means, mean crossings against a sine curve, proper tests (`volume_meanrev`) | Your notes disagree. Section summary: "roughly mean reverting". Test cell: "No, but it has lots of memory" and "yes and no, long and short memory". More mean crossings than a sine curve. | 🟡 | NOTE |
| V-03 | The volume mean drifts over time | Means of 10, 100 and 1,000 chunks | Yes. It swings both ways, with a long-term downtrend. | ✅ | NOTE |
| V-04 | Low and slowing volume goes with negative returns | `volume_meanrev`, question 3 | Your note says something different: "low volume and imbalance leads to drift in the imbalance direction". | 🟡 | NOTE |
| V-05 | High volume goes with high absolute return (Q1) | Relative volume against absolute return, seasonality removed; held-out fit | Held-out rank correlation 0.42, 0.42, 0.37 for BTC, ETH, SOL (Jan to Mar 2026, p below 1e-110). Earlier run: a top-10% volume minute is 4.0 to 4.3 times as likely to be a top-10% move (FX and gold 2.8 to 2.9), and the next minute still 2.9 to 3.3 times. | ✅ | NB, PREV |
| V-06 | Low volume goes with low absolute return (Q2) | Same | Yes, weaker. A bottom-10% volume minute is 2.2 to 3.7 times as likely to be a bottom-10% move. In the lowest volume fifth a top-fifth move is 7 to 10 times less likely. | ✅ | PREV |
| V-07 | Rolling volume predicts the next window's volatility (Q3) | Correlation, and partial correlation given current volatility | Mostly a repeat of current volatility. Correlation with the next window 0.31 to 0.40 in crypto. Beyond current volatility: about +0.05 at 5 minutes, near 0 at 15, -0.1 to -0.25 from 1 hour to 1 day. Next-hour volatility is 1.39 to 1.61 times its average in the top quartile of relative volume and 0.67 to 0.77 in the bottom. | 🟡 | PREV |
| V-08 | High-volume price levels are revisited 1 to 2 hours later (Q4) | Zone around the bar, conditional on price leaving, against a volatility-matched null | Barely. Raw lift 1.2 to 1.6 shrinks to about 1.05 (BTC 28.4% against 27.1%). Nothing in FX. | 🟡 | PREV |
| V-09 | A big move on low volume returns to the pre-jump price within 1 hour (Q5, Q6b) | Top-1% jumps over 1 to 10 minutes, split by volume | No. 1 to 2 minute jumps pull back slightly whatever the volume. 10-minute jumps keep going (retrace to extend 0.74 to 0.85, z -5 to -10), and the high-volume ones continue more (4 of 6 assets). "Fade halfway, then continue" shows nothing. | ❌ | PREV |
| V-10 | A high-volume tight range is revisited within 1 to 3 days after price leaves (Q6a) | Against low-volume ranges of the same shape | Revisited less in crypto (BTC 76% against 81% within a day, z -7). No difference in FX. | 🔁 | PREV |
| V-11 | Absorption bars (very high volume, small move) mark levels that get revisited (P1) | Against impulse bars with the same volume | Not special (BTC 81% against 83%, z -4.6). | ❌ | PREV |
| V-12 | Yesterday's point of control is a magnet (P2) | Touch within a day against the mirror level; against VWAP and the mid-range | No. Lifts 0.93 to 1.08. | ❌ | PREV |
| V-13 | Fair-value-gap midpoints get filled, low-volume gaps more often (P3) | 3-candle gaps on 5-minute bars against the mirror level | The midpoint is reached slightly more than chance on 5 of 6 assets (BTC 72% against 70%). Displacement volume makes no difference. | 🟡 | PREV |
| V-14 | Busy price areas (30-day volume at price) are revisited more than quiet ones at the same distance | `volume_vap` | No result on file. | ⏳ | |
| V-15 | Moves come with recognisable volume profiles before, during and after | `volume_shapes`: moves of 1 minute to 1 day, volume around them, continuation after 60 minutes and 1 day | Your note: "rough first results: yes there are volume profiles". The path study adds that U-shaped or ramping volume inside a trend says nothing about continuation (PS-09). | 🟡 | NOTE, NB |
| V-16 | Volume is seasonal within the day and the week | `volume_signals`, question 1 | Your note: yes, by hour and by weekday. | ✅ | NOTE |
| V-17 | The volume level was properly adjusted before the tests (weekday, daylight saving) | Old against new relative volume | Your note: "already accounted for". | ✅ | NOTE |
| V-18 | sign(Σ volume × return) predicts direction | Balanced accuracy over lookback L and horizon h | In reverse. It is right 47% to 49% of the time ("anti-memory"). Plain momentum does the same and is slightly better on 5 to 15 minute lookbacks. | 🔁 | NOTE |
| V-19 | 30-day breakouts continue more when volume is stronger than on the first leg, or ramping in | `volume_signals`, question 4 | Blank in your notes. | ⏳ | |
| V-20 | When volume-weighted flow is balanced, price converges to VWAP | Touch VWAP against the mirror level | No note. Earlier run: VWAP did not act as an anchor. | ❌ | PREV |
| V-21 | Downtrend, then a high-volume jump down, then flat volume: continuation comes first more than 52% of the time (jump H1) | `jump_volume` on 1-hour, 4-hour and daily bars | Not run on real data. Only the synthetic self-test was run. | ⏳ | |
| V-22 | The same followed by high volume: reversion is more likely (jump H2) | Same | Not run. | ⏳ | |
| V-23 | The two cases differ (jump H3) | Same | Not run. | ⏳ | |
| V-24 | After a jump down, another one is more likely than usual, more so in crypto (jump Q1) | Same | Single-asset version not run. Across coins it holds (X4-b, X4-d). Earlier run: after a 2σ move over 10 minutes, another full move the same way within the hour followed 42.4% of drops and 38.5% of rises. | 🟡 | NB, PREV |
| V-25 | Net taker buying predicts the next return (FL) | Imbalance over L minutes against the next L minutes, given the same-window return | Flow files, BTC, ETH, SOL: positive at 1 minute (BTC z 13.0, ETH 5.6, SOL 2.8), nothing at 5, negative at 15 minutes (BTC z -5.4, SOL -3.0) and at 60 (BTC z -3.6). | ✅ | NB |
| V-26 | When flow and price disagree, the next move follows the flow | Same | No. At 1 minute the next move goes against the flow for BTC (z -7.6) and ETH (z -6.5). | 🔁 | NB |
| V-27 | Corrected for dollar volume, is the volume going up or down over time? | Slope of log daily dollar volume, and of coin volume, on time (30-day blocks); table by year. `hyp_volume` | Down. Dollar volume falls about 10% a year pooled (-0.11 log a year, z -2.9): robust on 4 of 6 coins, up only on SOL (2024 and 2025 were about 3 times 2021). Coin volume falls about 23% a year (-0.26, z -12.6, 6 of 6). 2026 dollar volume is 0.07 to 0.41 of 2021 on five coins and 1.22 on SOL. | ✅ | HYP |
| V-28 | If the notional volume is decreasing over time, does the absolute return sizes decrease? | Both share a trend, so levels prove nothing. Tested in changes: weekly and 30-day change in volatility on the change in dollar volume. | Yes. Volatility falls about 13% a year (-0.14 log a year, 6 of 6). A week with 10% less dollar volume has about 6.8% less volatility (elasticity 0.68, z 23.6, 6 of 6); over 30 days the elasticity is 0.45 (z 8.9, 6 of 6); same day with the trend held fixed, 0.42. | ✅ | HYP |
| V-29 | a "normal distributed" volume distribution( as in increasing until the peak of the drop, decreasing after the drop returns normalise) with a drop in price "lands" where the volume drops down, the accumulation distribution indicator helps here | Drops and jumps of 3σ over 5 or 15 bars. Volume clock = first bar where smoothed relative volume is back to half its peak (median 4 bars after the move is detected). Compared with a plain clock the same number of bars later, chosen without looking at volume. | The shape is there: volume peaks with the move and decays over the next hour, and the price extreme prints a median 1 to 9 bars after the volume peak (within 2 bars in 27% to 42% of cases). The landing is not. A new low within 15 bars follows 48% to 51% of volume-clock bars against 51% to 54% of plain-clock bars (-3.3 pp, z -15.6, 6 of 6), but an equal move up becomes rarer too: the directional part is +0.8 pp (wrong sign, z 2.3) and the bounce is no larger (-0.003σ). After jumps there is a small give-back (+0.014 to +0.028σ, z 2.5 to 3.4). Volume coming back down says the market is calmer, not that the drop is over. | 🟡 | HYP |
| V-30 | The slope of the Accumulation distribution indicator correlates with the returns. Low ACC DIST correlates with a drop in the current price to relative value. Meaning price will reverse | A/D slope = volume-weighted close location over 15, 60, 240 bars. Next 5 to 60 bars on the slope with the past return held fixed; A/D against price after falls and after rises. | Same window: A/D and return move together, by construction. Forward: the sign you expected, small. High A/D is followed by lower returns in 7 of 8 pooled rows (-0.02 to -0.06σ per unit of A/D, z -3.5 to -6.9); TRX goes the other way from a 60-bar lookback up. The divergence reading fails: after a fall, accumulation is followed by lower returns than distribution (-0.04 to -0.07σ on a 60-bar lookback, z -3.4 and -3.5), not higher. | 🟡 | HYP |
| V-31 | a range of continuously growing volumes, than 1 or 2 decreasing volume, than 1 growing is the sign of a "settled level". Meaning the prices will either increase/decrease until that decreasing volume and than reverse a bit on that next growing volume. | 3, 4 or 5 rising-volume bars, then 1 or 2 falling, then a rising one, on 1- and 5-minute bars. Return against the move after that bar, compared with the falling-volume branch and with any bar after a similar move. | No. The regrowth bar itself goes with the move (-0.14 to -0.41σ against it, 6 of 6): volume picking up again means the move resumes, not that it has settled. After that bar: nothing in 53 of 54 pooled rows. The one exception is tiny: the first falling-volume bar after 3 rising ones is followed by a 0.017σ give-back on 1-minute bars (z -4.8). | ❌ | HYP |
| V-32 | A range say something like 10 out of 15( 20 out of 30, etc.) of "below average" volume indicates relates to a period of lower than usual absolute returns | Windows in which at least two thirds of the bars have below-normal volume (10 of 15, 20 of 30, 40 of 60). Next window's volatility, raw and at equal current volatility; rate of 3σ moves. | Yes for 10 of 15 and 20 of 30, also at equal current volatility: the next window is 8.6% and 4.3% quieter (z -48 and -21, 6 of 6) and 3σ moves are 1.4 and 0.8 pp rarer. Not for 40 of 60 (z 1.6 at equal volatility). The information lasts about half an hour. | ✅ | HYP |

---

## 4. Price

No tables are stored for this section in this copy. The "primary conclusions" line in the notebook is still blank.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| P-01 | Chains of close-return signs predict the next close; adding open, high and low signs helps (H1) | Pattern tables trained on one half and scored on the other, 1 to 60 minute bars | Real but tiny: under 1 bp per bar out to 15 minutes. In the pattern backtest's training table, after 10 down closes the next is up 53.3% of the time (n 882); after 10 up closes, 45.3% (n 969). | 🟡 | PREV, NB |
| P-02 | A trend is 3 or more of O, H, L, C rising together; it fades when 2 or more slow (H2) We would expect this to continue for | Forward return after "k of 4 agree" and after fades | No continuation, except a two-day drift of 36 to 85 bps in crypto that looks like the common market factor. Path study: H, L, C all up is followed by up 47.9% of the time against 50.2% otherwise (PS-07). | ❌ | PREV, NB |
| P-03 | Shrinking ranges are consolidation and lead to expansion; growing ranges are diffusion (H3) | Efficiency ratio against the mirror surrogate; next range against baseline | "Contraction leads to expansion" failed in 23 of 24 cells. Quiet stays quiet (PS-01). | ❌ | PREV, NB |
| P-04 | Trend spec: slopes agree, spreads diverge, MA distance grows; the end shows as all three shrinking (TS) | Ingredients, trend anatomy, exit triggers | No result on file. | ⏳ | |
| P-05 | "Glorified Fibonacci 1": a move that stays inside X% reverts more than 51% of the time (H4) | Fade bracket against the mirror | Asymmetric. For σ-sized moves over 5 to 15 minutes, fading a rise beat its null in 115 cells and lost in none; fading a drop won in 3 and lost in 17. | 🟡 | PREV |
| P-06 | "Glorified Fibonacci 2": a move that breaches X% continues more than 51% of the time (H5) | Continuation bracket against the mirror | Modest, and stronger for drops. After a move of 2σ or more over 10 minutes, another full move the same way within the hour followed 42.4% of drops and 38.5% of rises; a full return followed 41.1% and 39.1%. | 🟡 | PREV |
| P-07 | Pullback and continuation areas: back to the pre-move level against an equal extension, by volume (H6) | Revisit against the mirror, low against high volume | Low-volume moves continue more here (retrace to extend 0.80 to 0.87, against 0.91 to 0.98 for high volume, 3σ moves at 60 minutes). That is the opposite of V-09. | 🔧 | PREV |
| P-08 | Retests of a swing high or low hold (H7) | Second and third touch, band in units of 1-hour volatility | Level-memory tests came back empty. Your "max price ± X%" version is a different test and is not built yet. | ❌ | PREV |
| P-09 | Today opens below yesterday's close and low: the high ends above the open, or above yesterday's low (H8) | New York session gaps against the mirror | Null so far. | ❌ | PREV |
| P-10 | The direction of the US open, from 5 minutes before to 15 minutes after, continues (H9) | Continuation and pullback entries | Null so far. | ❌ | PREV |
| P-11 | Chain probabilities ("the stupid Markov version") | P(next bar up) after each run of 3 to 10 closes (`price_extra`) | Not run here. See P-01 for the length-10 table. | ⏳ | |
| P-12 | OHLC bar states have different next-bar returns | State tables and transitions (`price_extra`) | Not run here. | ⏳ | |
| P-13 | A trend is 3 or more of O, H, L, C rising together for a period of 3 or more timesteps; it fades when 2 or more slow (H2) for 2 or more timesteps | Trend on = at least 3 of O, H, L, C rising (falling) for 3 bars; fade = at least 2 of them slowing for 2 bars. Next 1 to 12 bars on 5-, 15- and 60-minute bars. `hyp_price` | No. After the trend switches on: nothing, or a slight reversal (5-minute bars, next 3 bars: -0.014σ, z -4.4, not the same in both halves). The fade signal does the opposite of its name: the trend carries on a little after it (+0.019σ on 5-minute bars, +0.022σ on 15-minute, z 4.9 and 3.4). Nothing on hourly bars. Same answer as P-02. | ❌ | HYP |
| P-14 | Discontinuations between close,low and open, say last close and low is above current open, this timestep's price will move up towards the prices it dropped from | Bars that open beyond the previous close and low (or high) by 0, 0.1, 0.25σ on 1-, 5- and 15-minute bars. The gap bar's own move, first touch of the previous edge against the mirror level, and the next bar. | It holds inside the gap bar, mostly on coins with a coarse tick. Gaps of 0.25σ or more: enough events on 4 of 6 coins (not BTC or ETH); the bar reaches the previous edge 31 pp more often than the mirror level (z 78) and closes 0.06σ back toward it. For any gap at all the edge is reached 7 pp more often (4 of 6 coins). The next bar adds about 0.01σ where it adds anything. A one-tick gap that fills within the minute is the bid-ask bounce: something a resting order earns, not a taker. | 🟡 | HYP |
| P-15 | Shrinking ranges have shrinking absolute returns | Range trend over 10 and 30 bars on 1-, 5- and 60-minute bars. Same window (a description), the next half-window, and next volatility at equal current volatility. | Same window: yes, by construction (-0.44 to -0.69 log). Next: the change undoes itself (absolute returns rise 0.08 to 0.30 log in the next half-window) while the level persists (at equal current volatility the next window is 1% to 21% quieter, 6 of 6). | ✅ | HYP |
| P-16 | expanding ranges have expanding absolute returns | As P-15, for expanding ranges. | Same window: yes (+0.51 to +0.76 log). Next: absolute returns fall back 0.06 to 0.31 log, and at equal current volatility the next window is 5% to 15% more volatile (6 of 6). | ✅ | HYP |
| P-17 | After a range of new All time highs(say the new all time high is being pushed upwards for a while until it turns around) and than drops by 2%, that downwards trend continues, with noise, but with clear downwards stability | Zigzag (directional-change) tops confirmed by a fall of 1%, 2% or 5%, by kind of high: any, 30-day, 365-day, record. Does the fall continue first, how far does it overshoot, and the return in its direction over 4 and 24 hours; all minus sign-shuffled copies of the same path. | No. On BTC, after a 2% fall from any high the fall continues first 50.4% of the time (2,048 tops) and overshoots as a random walk does. Pooled: 35 of 36 testable rows show nothing, and the one that does goes the other way (tops at a 30-day high, 2%: the next 4 hours are up 0.12σ, z -3.4). Tops at a record high: 28 on BTC at 2%, too few to judge. | ❌ | HYP |
| P-18 | After new all time highs and than downwards trend continuation, we may reach a "global bottom" for a bit, from which there is a rebounce, we detect that rebounce by running continued bottom price since last all time high, than confirming with a positive 2% return. | As P-17, for the first bottom confirmed after that top. | No. One pooled row of 36 testable, which is what chance gives: after the first 2% bottom (any high) the next 4 hours are up 0.046σ (z 3.3, positive on 6 of 6, robust alone on none). Continuation-first and overshoot match a random walk. | ❌ | HYP |
| P-19 | After a global bottom a "global maximum" is a repeat of the if the price continues increasing after the global bottom and is confirmed after a rebounce downwards. | As P-17, for the next top confirmed after that bottom. | No. Nothing in 20 testable rows; 16 have too few events. | ❌ | HYP |
| P-20 | a move that moves up but stays inside X% with low volume reverts more than 51% of the time (H4) | After a 5- or 15-bar move of 1σ (and under 2σ): which is touched first, a level 0.5 or 1 move back or the same distance on. Low against high volume of the move. | Yes, small, and mainly for rises. After small rises on low volume the retrace comes first in 51.9% to 53.4% of resolved cases (z 9 to 20, 6 of 6); after small falls 50.8% to 51.6% (3 to 4 of 6). Low volume adds 0.5 to 1.0 pp over high volume. Rises fade more than falls, as in P-05. | 🟡 | HYP |
| P-21 | a move that moves up but breaches X% with high volume continues more than 51% of the time (H5) | After a 5- or 15-bar move of 2σ or more: extension or retrace first; high against low volume. | No. Rises that breach on high volume reverse slightly more often than they extend (49.1% extension first, z -3.4 to -4.7). Falls extend slightly more often (50.7% to 50.9%, z 2.2 to 2.6). High volume does not help: high-volume breaches extend 1.5 to 2.3 pp less often than low-volume ones (z -2.5 to -3.9). Same asymmetry as P-06, and the same answer on volume as P-07. | 🔁 | HYP |
| P-22 | running a linear regression between lows has a predictive ability on the next few lows, if a low is outside(below) of the expected confidence area, that is indicative of a drop within 10 minutes to 1 hour | Rolling line through the previous 20 or 60 lows with a 2-sd prediction band, 1- and 5-minute bars. After a break below: chance of a 1.5σ move down minus the chance of the same move up within 10, 30, 60 minutes, and the return; against bars with the same own return and volatility. | Half. The line does not forecast lows: it misses the next low by 0.7σ to 1.5σ more than simply using the last low. A break below the band does tilt the next large move: down is 0.2 to 2.6 pp more likely than up in 10 of 12 pooled rows (z 2.4 to 10.7; 5-minute bars with a 60-bar line: +2.2 to +2.6 pp, 6 of 6). The mean return barely moves (+0.01σ at 10 minutes). | 🟡 | HYP |
| P-23 | running a linear regression between highs has a predictive ability on the next few high, if a high is outside(above) of the expected confidence area, that is indicative of a jump within 10 minutes to 1 hour | As P-22, for highs. | Half, and a little stronger than for lows. The line forecasts highs worse than the last high (by 0.7σ to 1.5σ). After a break above the band, a 1.5σ move up is 0.4 to 3.3 pp more likely than the same move down (z 4.9 to 18.5; 5-minute bars with a 60-bar line: +2.4 to +3.3 pp, 6 of 6). Mean return +0.008σ at 10 minutes. | 🟡 | HYP |
| P-24 | A rolling cumulative volume * return action principle over all of the prices, with taker buy volume added on multiple horizons, say 20, 60, 1440, 7 days, can help us understand if the price has been misplaced a bit and will go up or down to match the rolling action principle indicator | Action = Σ(dollar volume × return) / Σ(dollar volume × absolute return) over 20, 60, 1440, 10080 bars. Next 5 to 240 bars on the action with the past return held fixed; on net taker buying; on the gap between action and price. | The opposite at short lookbacks. With the past return held fixed, a high action over 20 or 60 bars is followed by lower returns (-0.012 to -0.039σ per unit, z -2.8 to -7.8), and when the action is ahead of price the price moves further away, not toward it (z -3.1 to -5.8). At long lookbacks there is a weak hint the right way: net taker buying over the last day (+0.15 to +0.33σ per unit over 1 to 4 hours, z 2.4 to 2.6, positive on 6 of 6, robust alone on none) and the 7-day action (z 2.6). | 🔁 | HYP |
| P-25 | A 1 hour drop in prices with accumulated returns below -10% is likely to be followed by another drop in prices to a further down level below -15% within 1 to 3 days | 1-hour moves beyond 3%, 5%, 10% or 4σ, 6σ, falls and rises. Within 1, 2, 3 days: is a further half-move the same way reached before the mirror level. | The opposite. After a 1-hour fall of 10% (116 cases on the 3 coins that have enough) a further 5% down comes first 28 to 31 pp less often than 5% up (z -4.3 to -4.6). After 5% falls: 10 pp less often within 3 days (z -3.1). Nothing for σ-sized moves or for rises. These coins survived; LUNA and FTT are not in the data (check 9). | 🔁 | HYP |

---

## 5. Trend/direction study

`hyp_trend`, 1- and 5-minute bars unless stated. Each claim is run as a description (among windows that turned out to be trends) and as a detector (given the pattern now, what follows). Only the second is a signal. "Pip" in your wording is read as one bar.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| TR-01 | A window of 3 to 10 pips with positive close returns is a trend, the cumulative return is in the upper 20% | How often a run of k closes is a top-20% window (a description). Then: after k = 3 to 10 closes one way on 1-, 5-, 15-, 60-minute bars, the share of next bars with the run minus against it, and the return over the next k bars. `hyp_trend` | As a description a run is a trend by construction (74% to 98% of runs are top-20% windows). As a signal it is the opposite: after 3 closes one way the next bar goes against the run more often than with it, by 2.6 pp on 1-minute bars, 4.5 pp on 5-minute, 8.5 pp on 15-minute and 9.6 pp on hourly bars (z -14 to -23, 5 to 6 of 6 coins; 21 of 22 testable rows), and more after longer runs (hourly, 6 in a row: 14.7 pp). The return over the next k bars is slightly negative too (-0.007 to -0.023σ). Same as P-01 and TR-02: runs end. | 🔁 | HYP |
| TR-02 | Trends(the cumulative return is in the upper 20%) with varying window lenghts, 3 to 20 pips, have a short range of "Stupid markov indicator windows", like "UUUDUUUDU" | Up/down patterns inside top-20% windows of 5, 8, 10 bars against the same bars in random order: first bar, last bar, where the against-trend bars sit, longest run. | No short list. Pattern shares match the random-order shares almost exactly (BTC, 5 bars: UUDUU 8.76% against 8.67%). What differs from chance is small: the first bar goes with the trend 0.8 to 2.4 pp more often, the last bar 0.2 to 0.9 pp less often on 5- and 60-minute bars, and runs are slightly shorter than chance. A trend is defined by where it ends up, not by its order of ups and downs. | ❌ | HYP |
| TR-03 | Trends(the cumulative return is in the upper 20%) has quite similar yet specific volume profiles. | Relative volume before and inside trend windows (10, 30, 60 bars) against chop windows: ramp into and inside the window, position of the peak, how alike the shapes are. | Yes for the level and the ramp, no for a shape of their own. On BTC, trend windows run at about 1.3 to 1.7 times normal volume and chop windows at 0.75 to 1.0; on all six coins volume rises through a trend window (ramp +0.27 to +0.31 log against chop). The peak sits later in the window (+0.08 to +0.11 of its length). Down-trends ramp slightly more than up-trends. Single trends are no closer to the average trend shape than chop windows are to theirs (correlation lower by 0.02 to 0.04). A description: it needs the window to be over. | 🟡 | HYP |
| TR-04 | Trends(the cumulative return is in the upper 10%) has lows getting higher, highs getting higher, they are outside of the confidence area of the rolling regressions for highs and lows. | Share of bars stepping both high and low with the trend, and outside the 2-sd band of a regression through the previous highs / lows, in trend windows against chop. Detector: after a band break, the chance the next window is a trend that way minus the other way, and the return. | As a description, yes: in trends 10 to 20 pp more bars step both high and low with the trend, and 6 to 7 pp more sit outside the band. As a detector, no: after a break the next window is a trend that way 0.4 pp more often than the other way on 1-minute bars with 10-bar lines (z 6.4, 4 of 6), and 0.3 to 0.7 pp less often in the other three settings (z -3.5 to -5.0). | 🟡 | HYP |
| TR-05 | Trends(the cumulative return is in the upper 10%) trends end with the last two pips having lower absolute returns than the previous 2 pips, same goes for volume | Share of trend windows that end on two bars smaller than the two before (a description). Detector: inside a trend, after two smaller bars, the next half-window. | No. About half of all trend windows end on two smaller bars, as chance says (49.4% to 50.5% for returns, 49.1% to 53.0% for volume). Inside a trend the next half-window goes against the trend 5 to 8 pp more often than with it whether or not the last two bars were smaller, and after two smaller bars slightly less so (-0.6 to -1.5 pp, z -2.3 to -4.7, 4 of 6 rows): the slowing is not the signal. | ❌ | HYP |
| TR-06 | The short window volatility(3, 5, or 10) of a long term Trends(the cumulative return is in the upper 10%)(60,240, 1440) lowers relative to a longer rolling window volatility(30,60,90) before the trend fades | In a 60-, 240- or 1440-bar trend with the short/long volatility ratio (5 or 10 against 30, 60, 90 bars) in its lowest fifth: return over the next quarter-window in the trend's direction, and the share of cases going against the trend minus with it. Control: the other in-trend bars. | The opposite, small. After a long trend the next quarter-window goes against it about 7 to 8 pp more often than with it in any case. With short-window volatility low that is 1.1 to 3.1 pp less, not more (z -2.4 to -7.4, 16 of 18 pooled rows; 5 of 6 coins for 60-bar trends). The return in the trend's direction does not differ. A quiet stretch inside a trend comes before a little more continuation, not before the fade. | 🔁 | HYP |

### Hourly trend rules (added 2026-11-15)

The plain rules any trend detector has to beat, on 1-hour bars (15-minute for the alarm). Outcomes are returns in units of the bar's volatility.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| TD-01 | Hourly momentum: the return of the last 4 hours to 7 days continues over the next 1 to 24 hours | Slope of the next return on the past return, both standardised, 1-hour and 4-hour bars. | Small and consistent. Positive at every lookback: 18 of 29 pooled rows support, none goes against (last 12 hours on the next 12: 0.027σ per σ, z 3.9, positive on 6 of 6, robust alone on 3). A 2σ move over 12 hours is followed by about 0.05σ more: a tilt, not a trade. | 🟡 | HYP |
| TD-02 | A close outside the range of the last 1 to 7 days continues | Breakout of the 24-, 72-, 168-hour range: return that way over the next 1 to 24 hours, against bars with the same own return. | No. Nothing in 12 pooled rows (best: 7-day range, next 12 hours, +0.059σ, z 2.0). | ❌ | HYP |
| TD-03 | A change-point alarm (CUSUM) on 15- or 60-minute returns marks the start of a trend | Alarm when the cumulative standardised return drifts 4 or 6 beyond its allowance: return in that direction over the next 4 to 24 bars. | Weak. After an alarm the next 12 bars continue: +0.046 to +0.065σ on 15-minute bars (z 3.1 to 3.2), +0.067 to +0.10σ on hourly bars (z 2.6 to 2.9). Positive on 5 to 6 of 6 coins, robust alone on at most one. 4 of 12 pooled rows. | 🟡 | HYP |
| TD-04 | Breakouts on high volume continue more than breakouts on low volume | TD-02 split by the breakout hour's relative volume. | No difference (8 rows nothing, 4 with too few events). | ❌ | HYP |
| TD-05 | After an hour with a range spike, the next hours go the same way | Hours with a range in the top 5% of the last 30 days: return in the hour's direction over the next 1, 6, 24 hours. | Weak. The next hour continues by 0.057σ (z 2.7, positive on 6 of 6, robust alone on 3), the next 6 hours by 0.046σ, nothing at 24. Volatility stays 6% higher over the next 6 hours. | 🟡 | HYP |

---

## 6. Path study

`ohlcv_path_research`. BTC, ETH, DOGE and SOL pooled, 1-hour bars unless stated, scored from 2025-01-01 in weekly blocks, q adjusted within the family. Each row compares event bars with control bars. Gold and daily bars mostly had too few samples. All rows are `NB`.

| ID | Hypothesis | Result (event against control) | Status |
|---|---|---|---|
| PS-01 | After a quiet contraction, volatility stays low | Next-6-hour volatility ratio 0.48 against 0.90 (q 0.014). The "plateau" outcome follows 81% of the time against 42%. Still lower after 24 hours (0.68 against 0.98). | ✅ |
| PS-02 | Narrowing ranges with falling volume: volatility stays low | 0.75 against 0.91 over 6 hours (q 0.014). Gone after 24 hours. | ✅ |
| PS-03 | After an expansion, volatility stays high | 1.50 against 0.88 over 6 hours, 1.54 against 0.95 over 24 hours, 1.63 against 0.89 on 4-hour bars (q 0.014 each). | ✅ |
| PS-04 | Both close gaps narrowing: lower volatility next | 0.87 against 0.90 (q 0.18). | ❌ |
| PS-05 | Below the moving average: the next 6 hours are up | 51.8% against 48.0% (+3.9 pp, interval 1.4 to 6.2, q 0.014). Not above 50% after correction (q 0.22). Nothing at longer horizons or on 4-hour and daily bars. | 🟡 |
| PS-06 | Above the moving average: the next 6 hours are down | 53.0% against 48.2% (+4.8 pp, interval 2.1 to 7.4, q 0.014). Against 50%: q 0.07. Nothing at longer horizons. | 🟡 |
| PS-07 | H, L and C moving together: continuation | All up: up 47.9% against 50.2%. All down: down 47.0% against 51.2% (-4.2 pp, interval -7.2 to -1.5). It leans to reversal. | ❌ |
| PS-08 | Below the moving average inside a downtrend, or inside an uptrend: up | Not significant (q 0.37 and 0.34). | ❌ |
| PS-09 | U-shaped or ramping volume inside a trend: continuation | No effect (q 0.12 or higher in every cell). | ❌ |
| PS-10 | Volume ramps, then drops: quieter next | Volatility ratio 0.81 against 0.97 (q 0.024). No effect on direction. | ✅ |
| PS-11 | Path features forecast the next window's volatility | BTC, next 6 hours: R² 0.164 with price only, 0.222 with volume shapes, 0.231 with action, 0.254 with signatures. | ✅ |
| PS-12 | Path features forecast the next window's direction | BTC, next 6 hours, price-only model: R² about -0.001, sign accuracy 48.6%. | ❌ |



### Added 2026-11-15: 1-minute and 5-minute bars, six coins (`hyp_trend`)

Direction is scored as the share of ups minus the share of downs, not as the share of ups: unchanged bars are common when the market is quiet, so a share of ups rises after any active state.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| PS-13 | close price is Below the moving average-2sigma of the average distance to the moving average, the accumulative return is going to be positive within the next 10 minutes | Distance of the close to its 20-, 60-, 240-bar average in units of that distance's own 1-day sd. Next 5, 10, 30 bars: return, return against bars with the same recent return, and share of ups minus share of downs. | Yes for how often, no for how much. Ups outnumber downs by 9.4 to 12.1 pp over the next 5 to 30 bars (ordinary bars: 0.5 to 1.0 pp), z 15 to 29, 6 of 6, for all three averages. The mean return is not different from other bars (one row of 18: 240-bar average, next 5 bars, +0.02σ). The down moves that do come are larger. | 🟡 | HYP |
| PS-14 | close price is above the moving average+2sigma of the average distance to the moving average, the accumulative return is going to be negative within the next 10 minutes | As PS-13, above the average. | Split. Downs outnumber ups by 7.3 to 9.1 pp (z -12 to -22, 6 of 6), as you expected. The mean return is positive, the opposite (+0.02 to +0.04σ in all 18 rows, z 2.7 to 5.9, positive on 6 of 6): fewer up moves, but bigger ones. See check 13. | 🟡 | HYP |
| PS-15 | most of H, L and C moving together: continuation for a period of 5 to 30 minutes | At least 2 of high, low, close stepping the same way for 3 or 5 bars on 1- and 5-minute bars. Return that way over the next 5 to 30 minutes, against bars with the same own return. | No, it leans the other way: -0.003 to -0.020σ over the next 5 to 15 minutes (z -2.2 to -4.7) in 6 of 16 pooled rows, nothing in the rest. Same as PS-07 and P-02. | 🔁 | HYP |
| PS-16 | "path extremes" have an above 51% chance of predicting the next direction. If a pip is at the same time "above the moving averages", say at the same time above moving average 10, 20, 60 with at least 1.5 standard deviation distance from moving average on both the high, low and close. The sign indicator is "up, up, up, up, up" and the cumulative return is in the top 10% quantile. Along with the volume having been ramping up. We are more than 51% likely to have a positive return on the next pip as well. | The conditions added one at a time: return in the top 10%; + 5 closes in a row; + 1.5 sd beyond the 10-, 20-, 60-bar averages on high, low and close; + volume rising. Next bar up minus down, and the return over 1 and 5 bars, against ordinary bars. | Split, like PS-14. The next bar is down more often than up after every stage: by 3.3 to 4.0 pp on 1-minute bars and 6.3 to 9.4 pp on 5-minute bars (z -5 to -24). With all conditions on, the mean return is positive on 1-minute bars (+0.04 to +0.07σ next bar, +0.08 to +0.10σ over 5, z 2.9 to 3.8, 30,000 to 37,000 cases) and slightly negative on 5-minute bars at stage 2 (-0.023σ). "More than 51% up" fails; "positive on average" holds on 1-minute bars. | 🟡 | HYP |
| PS-17 | "path extremes" have an above 51% chance of predicting the next direction. If a pip is at the same time "below the moving averages", say at the same time below moving average 10, 20, 60 with at least 1.5 standard deviation distance from moving average on both the high, low and close. The sign indicator is "down, down, down, down, down " and the cumulative return is in the bottom 10% quantile. Along with the volume having been ramping up. We are more than 51% likely to have a negative return on the next pip as well. | As PS-16, mirrored. | The opposite, on both counts: a bounce. After a down extreme the next bar is up more often than down by 4.4 to 10.2 pp on 1-minute bars and 6.5 to 11.3 pp on 5-minute bars (z 7 to 31, 5 to 6 of 6), growing with each added condition, and the mean return is positive (+0.016σ at stage 1 to +0.06σ with all conditions on 1-minute bars, +0.10σ on 5-minute, z 2.7 to 8.2). | 🔁 | HYP |

---

## 7. Volatility

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| VO-01 | In some periods the highs are the more volatile series (sellers coming down to meet price), in others the lows (buyers coming up) | Open slot. `vt.volatility_features` gives the rolling volatility of O, H, L, C | Not tested. | ⏳ | |
| VO-02 | Volatility is cyclical: low to high and back | Open slot | The persistence half holds (PS-01, PS-03). Cycle length, and whether the position in the cycle says anything about the next move, are not tested. | 🟡 | NB |
| VO-03 | A random forest can call the direction of rolling volatility | Forest against the majority class, a one-line window rule and shuffled bars; 80 / 20 split in time order | No result on file. The earlier cell was interrupted. | ⏳ | |

---

## 8. Cross-asset

Leader: BTCUSDT. All rows are `NB`. Returns are scaled by each asset's own trailing volatility.

| ID | Hypothesis | Test | Result | Status |
|---|---|---|---|---|
| X1-a | Returns are correlated across assets | Correlation at 5 minutes to 1 day | With BTC: 0.52 to 0.73 for most coins at every horizon, ETH 0.82 to 0.85. Thin coins rise with the horizon (AURORA 0.07 to 0.38, CRO 0.47 to 0.62). FX about 0 to 0.16, metals 0.13 to 0.26. Mean coin-to-coin 0.56 to 0.59. | ✅ |
| X1-b | Coins are tied to BTC more in crashes than in rallies | Share of BTC's worst 5% bars that are also the coin's worst 5%, against the same for the best 5% | 1-hour bars: 47% to 58% in the lower tail (ETH 67%) against 35% to 47% in the upper tail and 28% to 42% implied by correlation alone. Lower minus upper is +10 to +15 pp (z 7 to 10), and +16 to +36 pp on daily bars. Robust on 19 of 21 coins. Nothing in FX or metals. | ✅ |
| X2-a | BTC leads the other coins at 1 minute | Slope of the coin's next bar on BTC's last bar, own bar held fixed; then one bar late | At once: every coin (z 11 to 59). One bar late: about zero for liquid coins (z -2.0 to 5.8), large only for AURORA (19.2) and CRO (24.4), whose closes are unchanged in 51% and 34% of minutes. Following BTC's sign earned 0.1 to 0.5 bps on the next minute before costs. | 🟡 |
| X2-b | Other assets lead BTC | The same in reverse | ETH leads BTC more than it follows (z -5.3). Gold, silver and GBPUSD lead BTC at 1 and 5 minutes more than they follow (z -2.2 to -6.2). | ✅ |
| X2-c | After a BTC jump (a 1-minute bar of 3σ or more) the others continue and catch up | 34,780 jumps. Catch-up = the coin's continuation minus β × BTC's own | +0.6 to +1.7 bps of catch-up in the next minute (z 7 to 16), up to about 2.6 bps over 5 to 60 minutes. Robust on 19 of 21 coins for the next 1 and 5 minutes, 17 to 18 for 15 and 60. Mostly gone for 5-minute jump bars (10 of 21). | ✅ |
| X3-a | The gap to β × BTC, or to β × market, closes (κ above 0) | 5-minute bars, β from a trailing 3-day regression, slope of the next W bars' gap on today's gap D | Mostly no: 9 robust closing, 6 robust widening, 759 not robust. Over 1 hour it closes on a few coins (LTC z 3.3, NEAR 3.9, XRP 3.4, DOGE 2.6 to 3.2) and widens on TRX (z -5.6), AURORA and ETH. Over 1 day the sign is mostly negative. | ❌ |
| X3-b | Fading a gap of 2 or more pays | Return of holding -sign(D) × (coin - β × BTC) for W bars | 1 hour: positive on 16 of 21 coins, +0.2 to +10 bps per trade before costs (NEAR 10.0, CRO 9.4, DOGE 8.2, XRP 6.6), but robust on only 2; negative on TRX, AURORA, BNB, ETH, FIL. 1 day: -9 to -156 bps on 18 of 21 coins. | 🟡 |
| X3-c | The gap closes faster when the factor is calm | Slope when BTC's volatility is below against above its median | No consistent difference. | ❌ |
| X4-a | When BTC crashes (a 1-hour bar beyond 3σ down) the others crash in the same hour | Hourly panel | 31% to 50% of the time (ETH 63%) against a usual 0.7% to 1%. | ✅ |
| X4-b | After a BTC crash, coins that did not crash follow later | Excess over the usual rate | +3.7 pp within 1 hour (robust on 19 of 21), +6.2 pp within 6 hours (16 of 21), +6.6 pp within 24 hours (13 of 21). | ✅ |
| X4-c | It spreads as a crash: down more than up | Excess for down-jumps minus excess for up-jumps | Robust on only 8 of 21 within 1 hour and 2 of 21 within 6 hours. | 🟡 |
| X4-d | A broad crash (a quarter of the coins in one hour) is followed by another | 467 broad crashes | Another one is +5.9 pp more likely within 1 hour (z 5.3), +9.5 pp within 6 hours (z 6.0), +11.0 pp within 24 hours (z 5.3). Broad crashes repeat more than narrow ones: +4.6 pp within 1 hour (z 4.0). | ✅ |
| X4-e | FX and metals jump when crypto crashes | Same hour and the next | +5.6 to +6.7 pp in the same hour (z 3.3 to 3.7), almost all of it from the second half of the sample. | 🟡 |
| X5 | Net taker buying in BTC predicts the other coins beyond both prices | Slope on the coin's next L minutes, given both returns and the coin's own flow | It predicts lower returns: about -0.009 over 15 minutes (robust on 14 of 19 coins) and -0.016 over 60 minutes (19 of 19). Nothing at 5 minutes. | 🔁 |
| F1-a | Futures lead spot | BTC order-book mids on 250 ms steps, 3 common days | Slope 0.31 at 0.25 s (z 69) and 0.26 at 1 s and 5 s. One step late: 0.07 to 0.09 (z 9 to 31). Spot to futures: 0.01 to 0.02. Worth 0.2 to 0.3 bps per step before costs. | ✅ |
| F1-b | One side closes the basis | Basis against its 15-minute average | Basis mean -4.5 bps, sd 0.71 bps, half-life about 3.8 seconds. The closing tests returned unstable slopes (hundreds to thousands, the two halves far apart). | 🔧 |
| F1-c | A jump on one side is followed on the other | Bars of 4σ or more | After a spot jump, futures continue 0.4 to 0.7σ (z 4 to 19). Several futures-jump rows blew up. | 🔧 |
| F1-d | The same on 1-minute futures bars over years | Needs futures klines | No futures klines in the data folder. | ⏳ |
| B1 | Order-book imbalance and the microprice gap predict the next mid move | 250 ms grid, next 1 to 60 seconds, BTC spot (4 days) and futures (3 days) | No robust effect. Slopes explode in one half (for example 50,088 against 0.29). | 🔧 |
| B2 | A wide spread precedes a bigger move | Same | No robust effect, same problem. | 🔧 |
| B3 | Trade flow predicts the next move | Net aggressive buying over w seconds | No robust effect, same problem. | 🔧 |

**The board.** 2,457 tests. Robust rows: X1 38; X2 and X5 443 positive and 51 negative; X3 9 positive and 6 negative; X4 73; books 26, all from F1. 29 test-and-variant combinations are robust on at least 2 assets.

**Book facts.** Median spread 0.002 bps on spot and 0.016 bps on futures. Top-level imbalance has a 1-second autocorrelation of 0.83 and 0.73.


Proposed additions
N-11 — Microshocks arrive increasingly often before a larger move
- Hypothesis: A rising arrival rate of small price shocks predicts a new large move beyond current volatility, recent returns, volume, and recent large-event history.
- Data: Liquid assets, one-minute OHLCV.
- Features: Counts of microshocks in each of the last six 10-minute blocks; latest-10-minute count minus the earlier-50-minute count divided by five; elapsed time since the last microshock; shock magnitudes. The count slope tests acceleration rather than just elevated activity.
- Outcome: A new large-move event within the next 60 minutes. Test up and down events separately as secondary outcomes.
- Null: M0; also compare equally volatile periods with similar cumulative returns and volume but stable or falling shock arrival rates.
- Pass: Positive held-out incremental event-probability value, including in the first-event stratum. An effect confined to the aftershock stratum is useful but must be labelled accordingly.
- Next model only if justified: Signed marked Hawkes intensities, or a discrete-time analogue for minute-binned observations. Do not fabricate precise within-minute event times.
- Status: Untested.
N-12 — One-sided shocks become less reversible before directional persistence
- Hypothesis: Given the same total volatility and past return, increasingly one-sided shocks whose price impact remains after five minutes predict further movement in that direction.
- Features: RV+ = sum(r^2 for r > 0), RV- = sum(r^2 for r < 0), and A = (RV+ - RV-) / (RV+ + RV-) over the last hour. Separately measure five-minute retention after completed microshocks: sign(r_s) * log(C_(s+5)/C_(s-1)) / abs(r_s). A value near one means the initial displacement remains; zero means it has reversed at that checkpoint. Use only shocks with s+5 <= t, require a minimum count, and otherwise mark retention missing.
- Outcome: sign(A) times the next-hour return, plus directional trend probability. Test the opposite sign as a declared alternative, not a post-hoc relabelling of failure.
- Null: M0 including the past-hour return and total realised variance; assess imbalance, retention, and their interaction separately before combining them.
- Why new: It tests shock polarity and observed recovery, rather than the already weak volume-times-return signal or simple runs of candle signs.
- Literature boundary: Realised semivariance has evidence for volatility forecasting in equities [2]. That does not demonstrate this proposed directional effect in crypto.
- Status: Untested.
N-13 — Price becomes more responsive to a given amount of trading
- Hypothesis: An unusually large and increasing range for the prevailing participation level precedes larger future movements.
- Features: Fit a trailing model of log positive range on log positive quote notional, prior volatility and time of week. Use the out-of-sample range residual and its recent change. Compare against the absolute-return residual as a separately declared variant.
- Outcome: Next-hour large-move probability and range. Direction is a separate test using an explicitly signed feature; the range residual has no inherent buy/sell direction.
- Null: M0 plus raw range and volume, including their ordinary nonlinear relationship.
- Interpretation: A possible proxy for changing liquidity sensitivity. OHLCV alone cannot identify depth depletion, trader intent, or causal price impact. Exclude or flag zero-volume/zero-range observations rather than hiding them behind a tiny denominator.
- Why new: V-05 establishes co-movement of activity and price variation. This asks whether an unusual change in that relationship forecasts a later event.
- Status: Untested.
N-14 — Two-sided oscillation converts into directional displacement
- Hypothesis: After substantial back-and-forth activity, the start of more efficient directional movement predicts continuation beyond an equivalent momentum signal without the preceding oscillation.
- Features: In the earlier 45 minutes, measure high summed log high–low ranges with low net displacement. In the latest 15 minutes, measure increasing efficiency ER = abs(sum(r)) / sum(abs(r)), directional close location, and overlap between adjacent candle ranges. Set ER missing in an entirely flat window.
- Outcome: Next-hour signed return and sustained-trend probability, using the latest 15-minute direction known at t.
- Null: Match the same recent momentum, current volatility, volume, and latest efficiency but without the earlier high-oscillation condition. Test whether the sequence adds value beyond its individual ingredients.
- Why new: This is a transition from repeated excursions to retained displacement; it does not repeat the rejected claim that quiet ranges must expand.
- Timing: This is early trend confirmation. The first directional movement is already observed. OHLC bars reveal extrema and closes, not the exact within-bar sequence of excursions.
- Status: Untested.
N-15 — A sequential drift change identifies hourly trends earlier
- Hypothesis: A causally detected change in return drift, supported across short and longer windows, predicts remaining movement over the next 1–4 hours.
- Features: An online two-sided cumulative-sum detector on standardised returns; signed returns/efficiency over 15, 60 and 240 minutes; an explicit record of the first detection time. Set the detector threshold using training data and a chosen false-alert rate. Begin with one detector and a small fixed set of horizons.
- Outcome: Remaining signed return from the observable detection time, trend-label probability, and adverse excursion. Compare at completed hourly endpoints as the primary analysis, then study minute-level updates separately.
- Null: Ordinary 1-hour and 4-hour momentum, matched on signal size and volatility; assess drift detection and cross-horizon agreement separately.
- Why new: P-02/PS-07 used aligned highs/lows/closes. This asks whether a sequential change detector adds information after controlling for existing momentum.
- Timing: Never move the signal timestamp back to the low/high that was identified only afterwards. Detection delay is part of the result.
- Status: Untested.
N-16 — Patterns transfer better when time is measured by participation
- Hypothesis: A fixed pattern of price/volume behaviour predicts the next hourly outcome more consistently in equal-notional-volume bars than in equal-clock-time bars. Shortening bar completion times may add further information.
- Construction: Set each asset's notional threshold from prior complete days; for example, the prior 20-day median daily quote notional divided by 288. Freeze it for the next day. The numerical target is a starting choice, not an optimum.
- Minute-only approximation: Aggregate whole completed minute bars until the threshold is crossed. Keep overshoot and elapsed time. Do not split or reorder unknown intraminute trades. Exact volume bars require trade-level data.
- Features: Apply a prespecified price-pattern feature to the completed volume bars; include bar duration relative to normal duration for that time of week.
- Outcome: The same next 60/240 clock minutes used by the time-bar model. Comparing next five volume bars with next five minutes would confound the horizon.
- Null: Time-bar features with equivalent elapsed-history coverage and controls for recent volume/volatility; compare at the same real decision timestamps.
- Status: Untested.
N-17 — Broadening small-shock activity precedes a market event
- Hypothesis: A rising share of liquid assets experiencing small shocks predicts a target asset's next large move beyond its own state and BTC/ETH activity.
- Features: In each completed five-minute interval, calculate the fraction of eligible peers with upward and downward microshocks, change in these fractions over 30 minutes, and concentration in a few leaders versus broad participation. Exclude the target from its peer signal.
- Outcome: Target-asset jump probability and direction over the next hour; market-wide event probability as a distinct secondary outcome.
- Null: Own state, BTC and ETH returns/volatility/shock counts, and a trailing market factor. Run raw and market-residual versions; both can be useful, but they answer different questions.
- Why new: X4 tests propagation after crashes. This version explicitly tests broadening small disturbances before the next large event, separating first-event and aftershock periods.
- Data controls: Common UTC close times, source latency where known, stale-price filters, and universe membership decided from information then available. AURORA/CRO should be excluded from the initial liquid-universe test described in your log. Resample all assets jointly by time; correlated coins are not independent replications.
- Status: Untested.
N-18 — Spread widening with one-sided depth withdrawal precedes movement
- Hypothesis: Quote spread widening combined with depletion on one side of the book predicts future mid-price direction more effectively than spread widening alone.
- Features: Quoted spread in basis points and its trailing percentile, bid/ask depth changes, depth imbalance, and order-flow imbalance where event data allow. Spread alone is unsigned.
- Outcome: Mid-price movement over 1–5 minutes first; then whether it survives at 15–60 minutes and remains executable.
- Null: Spread-only and volatility/momentum baselines; compare depth effects conditional on current flow and book state.
- Evidence boundary: Order-flow imbalance and depth have a microstructure basis [3], but the cited contemporaneous relation is not evidence of this proposed forecasting edge.
- Prerequisite: Repair B1–B3's unstable estimates; verify price units, crossed books, timestamp alignment, stale quotes, and near-zero regressors. Collect substantially more independent days. The present 3–4-day book sample can support pipeline checks, not a durable alpha claim.
- Data distinction: A high–low candle range is not a quoted bid–ask spread. This test cannot be inferred from plain OHLCV.
- Status: Untested; deferred until book data are reliable.
N-19 — A normalised pattern generalises to unseen assets and later dates
- Hypothesis: The same prespecified mapping from normalised features to outcomes works on assets absent from model fitting, in a later test period.
- Test: Compare volatility units, robust seasonal z-scores, and trailing percentile ranks using the same model, feature set and temporal splits. Hold out complete assets AND later dates. The held-out asset's own past may update an unsupervised scaler; its outcomes cannot be used to tune the mapping.
- Outcomes: Incremental predictive value, calibration, and effect size across held-out assets and regimes. Report market-factor and asset-specific results separately.
- Null: Per-asset models, raw-feature pooled models, and M0. Similar-looking charts without held-out outcome improvement do not pass.
- Status: Untested.







### Additional hypothesis





---

## 9. Backtests

All rows are `NB`.

### Pattern maker ("the stupid pattern"), BTC

The first 60% of the history trains, the next 20% is scored, the last 20% has not been evaluated. Zero fees, zero slippage.

| ID | What was run | Result | Status |
|---|---|---|---|
| BT-01 | Baseline: length 5, up-then-down, quote 1 bp away, fill at touch | -81.6% against +78.1% for buy and hold. 7,360 trades, 56.2% wins, -2.2 bps per trade, buy markout -1.15 bps. | ❌ |
| BT-02 | Zero offset | Length 5 +60.0%, length 7 about +144% (22,553 trades, +0.42 bps per trade, daily Sharpe 2.79), length 10 +106.9%. A cost-free bound. | 🟡 |
| BT-03 | Any price improvement needed | Offsets of 0.5 to 5 bps lose 44% to 100%. Fill only when price trades 1 bp through: -93.0%. 3 bps through: -96.8%. Always quoting: -99.8% or worse. | ❌ |
| BT-04 | Fill-conditioned policy, length 10 | The one positive family with an offset: +10% to +57% at 0.5 to 2 bps (1,087 to 1,681 trades, +1.7 to +4.2 bps per trade), -2% at 5 bps. One family in a 105-row grid on the scored segment. Not checked with through fills or on the hold-out. | 🔧 |

### Liquidity gap (low-volume drop), BTC, ETH, DOGE, SOL, XAUUSD

Maker 0, taker 9 bps, 2 bps slippage on market exits. Gold: signal and exit on bid, entry on ask.

| ID | What was run | Result | Status |
|---|---|---|---|
| BT-05 | Event study: a 1% drop on low volume (lowest 10%) is a gap that refills | Such drops barely exist in the majors (BTC 0 to 1 raw cases, ETH 14). Where they do, recovery is more frequent (DOGE 77% to 85%, SOL 65% to 68%, against 58% to 63% for other drops), but the mean return over the horizon is often negative, and only a quarter to a third of 1% drops recover before a 50 bp stop. | 🟡 |
| BT-06 | Buy every 1% drop: bid 1% under the last close, target +0.5%, stop -0.5% | BTC: 779 trades, 46.3% wins, -9.5 bps per trade, -53%. ETH -86%, DOGE -100%, SOL -99.8%. With touch fills and no slippage BTC is still -7.6 bps per trade at 47.1% wins. Break-even at these exits is about 55%. | ❌ |
| BT-07 | The same, only on low-volume drops | 5 to 48 trades per asset (BTC +5.6 bps on 5, SOL +7.5 on 47, ETH -5.5 on 14, DOGE -3.2 on 48). Too few to judge. | 🔧 |
| BT-08 | Volatility-scaled distances (ATR), and a threshold search | Every ATR variant is negative (-1.6 to -11.2 bps per trade). The search over 39 candidates ended with "no candidate passed train/validation requirements". | ❌ |
| BT-09 | Smaller and larger drops (exploratory, BTC) | After 0.5% drops, low-volume recovery is 72% to 85% against 61% to 68% for other drops (15 minutes, lowest 10%: 77.8%, interval 69.4 to 84.4, n 117). Payoff mixed: -13 to +21 bps. Deeper drops recover less often: 47% to 56% after 1%, 40% to 52% after 1.5%. | 🟡 |

### Market-maker idea (your spec)

3,456 backtests per asset (36 bids × 12 sell rules × 2 stop settings × 4 fill rules) on BTC, ETH, DOGE, SOL, XAUUSD. Zero fees. The first 60% is in sample.

| ID | What was run | Result | Status |
|---|---|---|---|
| BT-10 | Bid distance under the rolling low | Median out-of-sample Sharpe is negative at every distance except 2% under the lowest (+0.12, 57.8% of setups positive). Window, and low against close, change little. | 🟡 |
| BT-11 | A 0.45% stop | With the stop: 37.6% wins, -2.06 bps per trade, out-of-sample Sharpe -0.90. Without: 87.9% wins, +40.7 bps per trade, out-of-sample Sharpe +0.09, but 75% exposure, 41% drawdown and positions left open. The stop is better in 12% of 1,656 matched pairs (median change -1.11). | ❌ |
| BT-12 | Fill rule | Touch +3.79 bps per trade, 1 bp through +2.06, close at the level -8.72, close through -10.13. | 🟡 |
| BT-13 | Target by volume state, or in units of σ | Wider targets earn more per trade (high-volume fills: +1.57 bps at 0.3%, +10.22 at 1%; σ targets: +0.31 at 1σ, +7.06 at 3σ), but the median out-of-sample Sharpe stays negative (-0.15 to -0.28). | 🟡 |
| BT-14 | The best in-sample setups carry forward | No. On BTC, in-sample Sharpe 1.3 to 1.8 becomes -0.75 to -7.2. 2021 carries the result; 2024 to 2026 are negative for the best three. A 9 bps fee on the stop turns +0.30 into -1.85 bps per trade. Top tenth, in sample to out of sample: BTC 0.88 to -0.57, ETH 0.65 to -0.21, DOGE 0.69 to -0.22, SOL 1.58 to +0.25. | ❌ |
| BT-15 | Gold | Holds out of sample (top tenth 1.80 to 1.12; best setup 2.40 to 1.80, +2.78 bps per trade). The gold bars are mid prices, so no spread is charged. | 🔧 |
| BT-16 | Regimes of the best BTC setup | Low-volume fills +1.90 bps (80.8% wins) against +0.15. Wild volatility +1.35 against calm -0.24. Europe 8 to 13 UTC +1.11. After a leader drop +0.73 against +0.12. Weekend +0.69 against +0.16. Whole sample, setup chosen in sample: leads, not results. | 🔧 |

### Cross-asset rules

178 rules per asset (follow 104, reverse 36, relative value 24, flow 8, contagion 6). Costs 0 to 9 bps per side. Entered at the close of the signal bar and one bar late.

| ID | What was run | Result | Status |
|---|---|---|---|
| BT-17 | Follow the leader after a BTC jump | The best rules bear 1 to 3.5 bps per side when entered at once. One bar late the family keeps about 10% (median 0.51 to 0.04 bps). | ❌ |
| BT-18 | Fade after contagion; fade a 1-day relative-value gap | Highest break-even costs: contagion fade on 60-minute bars, hold 24 (13.6 bps median, -22 to +35 across coins, 0.2 trades a day), and relative value W=288 fade (11.2 bps, -55 to +53, positive in both halves on 6 to 7 of 20 coins). | 🟡 |
| BT-19 | What survives 9 bps per side | Pairs positive in both halves: follow 10 of 1,300 at once and 0 one bar late; relative value 13 of 288 at once and 10 one bar late; contagion 5 of 150; flow 0 of 208; reverse 0 of 450. About half of the best rows are AURORA (stale prices). | ❌ |
| BT-20 | Portfolio of the relative-value fade (equal weight, one bar late) | Both sides: 5.6% a year at zero cost, -3.6% at 9 bps. Long only: 13.6% falling to 8.7% (Sharpe 0.73 to 0.51), which includes market drift. | 🟡 |
| BT-21 | Resting-order entries, long side | Relative-value fade W=288: +91 to +95 bps per fill, but only 2.2% of signals fill (16 of 16 coins positive, Sharpe about 0.65). Contagion fade: +25 to +28 bps at 71% fills. Follow 5-minute jumps, hold 60: +10 to +12 bps at about 64% fills, with drawdowns of about 80% to 85%. Long only, so drift is included. | 🟡 |

---

## 10. Shocks, precursors and the order book

Added 2026-11-15. All rows are `HYP`.

**Units.** The magnitude of a 1-minute bar is m = |return| / (1-day volatility known before the bar). A *shock* is a bar with m of 2 or more; a *main shock* has m of 5 or more (or 8) with none that large in the hour before. In these units a main shock is the same thing on every coin and in every year.

### Standard units

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| ST-01 | In standard units the coins have the same distribution, and the hour of day drops out | Quantiles of raw and standardised returns, volume and ranges per coin; spread of each quantile across the six coins relative to its size; hour-of-day profile. | Yes for returns, mostly for volume. The 1% and 99% points of z differ across coins by 2% to 3% of their size (raw returns: 33% to 35%), the 0.1% points by 7% to 10% (raw: 34% to 36%). Relative volume agrees within 2% to 9% above the median; below it the thin coins still differ by 23% to 31% (more near-empty minutes). BTC by hour: the raw absolute return swings from 0.80 to 1.38 of its daily mean and raw volume from 0.75 to 1.56; z2 stays within 0.97 to 1.02 and relative volume within 0.96 to 1.05. | ✅ | HYP |

### Shocks as earthquakes

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| SE-01 | Omori: after a main shock, aftershocks become rarer as a power of the time elapsed | Share of bars with a move of 2+ (in 1-day sigmas) at each lag after a main shock (5+ or 8+, none in the hour before), minus the same event's rate 2 to 1 hours earlier; exponent p fitted over lags 1 to 240 with a jackknife error. | Yes, the same law on all six coins. After a shock of 5+ the shock rate is 36 pp above its pre-shock level in the next minute, 17 pp after 4 to 7 minutes, 4 pp after 32 to 63, and back to normal after about two hours. Excess rate ∝ lag^-p with p = 0.67 pooled (0.64 to 0.74 by coin); 0.72 for shocks of 8+. | ✅ | HYP |
| SE-02 | Foreshocks: shocks become more frequent in the hour before a main shock | Shock rate 60-31, 30-16, 15-6, 5-1 bars before a main shock, minus the baseline. A description: the main shock is in the future. | Yes. 9.8 pp above normal in the last 5 minutes and 2.8 pp in the 10 before that (17.3 and 5.7 pp before shocks of 8+). Half an hour or more before: nothing. | ✅ | HYP |
| SE-03 | A count of recent shocks raises the chance of a main shock beyond what the last hour's volatility already says | 1+ or 2+ shocks in the last 5 bars, 2+ or 4+ in 15, 4+ or 8+ in 60: a main shock within 15 or 60 bars, against other bars in the same cell of last-hour volatility (22 steps) and hour of day. | Yes: all 48 pooled rows, 6 of 6. After 2 or more shocks in the last 5 minutes a main shock follows within the hour 27.9% of the time against 8.5% otherwise; at the same volatility and hour the difference is +15.7 pp (z 55). After one or more: 18.2% against 7.4%, +8.5 pp matched. Holding the last hour's volatility fixed removes only about a tenth of the raw difference (+18.0 pp same hour, +15.7 pp same volatility): the clustering is faster than an hourly volatility measure can see. | ✅ | HYP |
| SE-04 | b-value: when large shocks are frequent relative to small ones, a main shock is near | Tail exponent (Hill) of the shock sizes of the last day or week in its lowest fifth: a main shock within 1 hour to 1 day, at the same volatility and hour. | No. At the 1-day window the sign is reversed for a mechanical reason: after a day with outsized shocks the 1-day yardstick is larger, so fewer bars count as main shocks (-1.5 to -4.7 pp, 5 to 6 of 6). One row of 12 supports (1-week window, shocks of 8+, next day: +5.3 pp). The tail exponent itself is 3.26 pooled and 3.1 to 3.5 by coin: one size law. | ❌ | HYP |
| SE-05 | Bigger main shocks have more and bigger aftershocks | Log-log slopes of the aftershock count, and of the largest aftershock, in the next hour on main-shock size; how often a bigger shock follows. | Yes. A main shock twice as large has about 31% more aftershocks (slope 0.39) and a largest aftershock about 35% bigger (slope 0.43), 6 of 6. The first shock of a sequence is not its largest in 22% of cases (16% for shocks of 8+); the largest aftershock is typically 0.69 of the main shock (median, BTC). | ✅ | HYP |
| SE-06 | After a main shock, price carries on or comes back; falls differ from rises | Standardised return over lags 1-5, 6-15, 16-60, 61-240 in the shock's direction, for falls, rises and the difference. | Mostly no. One row of 24: after an up-shock the next 5 minutes continue by 0.17σ (z 5.1, positive on 6 of 6, robust alone on 4). Nothing after falls, nothing beyond 5 minutes, and falls do not differ reliably from rises. | 🟡 | HYP |
| SE-07 | The chance of a main shock falls with the time since the last one | A main shock within the hour when the last one was under 1 hour ago against over 3 days ago, at the same hour, and at the same volatility and hour. | Yes. +15.7 pp (+14.1 pp at the same volatility); +8.3 and +7.4 pp for shocks of 8+. On BTC the hourly hazard is 25.9% under an hour after a shock, 11.0% at 1 to 6 hours and 7.5% to 8.6% beyond. | ✅ | HYP |
| SE-08 | A dead-quiet market in which volume starts to pick up is about to move | Lowest volatility fifth, no shock for an hour, last 15 bars' relative volume 1.3 times the hour's: a main shock, or a 3σ move, within 15 and 60 bars, against quiet bars without the pickup. | Yes, small. A 3σ move in the next 15 minutes follows 3.4% of quiet bars with a volume pickup against 2.5% without (+0.87 pp matched, z 10.3, 6 of 6); a main shock 1.3% against 0.9% (+0.35 pp, z 6.3). About +0.5 pp at 60 minutes. | 🟡 | HYP |
| SE-09 | Shocks in other coins raise this coin's chance of a shock, and some coins move first | Number of other coins with a move of 3+ in the last 5 minutes: a main shock here within 5, 15, 60 minutes, at the same own volatility and own recent shock. Net direction of the others' shocks: return here. Market-wide shocks (half the coins within 3 minutes): who is first. `hyp_xseis` | Yes, 6 of 6. With 2 or more other coins shocked, a main shock here in the next 15 minutes is 4.8 pp more likely (z 33.5); with half of them, +6.4 pp; still +8 to +9 pp over the next hour. Direction carries over weakly: +0.011σ over 5 minutes (z 4.0). In market-wide shocks BTC and ETH are among the first movers 60% of the time, XRP, SOL and ADA 47% to 48%, TRX 31%. | ✅ | HYP |

### What the last minutes look like before a shock or a trend

Top tenth and bottom tenth of the last 30 days against the middle (30% to 70%). Outcomes: a main shock (5+) within 15 bars; a 2σ trend over the next 60. Numbers below are pooled and at the same volatility, hour and size of the latest burst unless stated; w = 5 and 15 bars.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| PR-01 | Ranges widening over the last 5 to 15 minutes come before a shock or a trend | Mean range of the last w bars against the last 60. Same volatility and hour only (it is the burst). | Yes, the strongest single feature. A main shock within 15 bars follows 7.7% of top-tenth bars against 2.3% of middle bars (+5.1 pp matched, z 47; +4.9 pp for w = 15). A 2σ trend: 8.7% against 5.4% (+2.8 and +2.9 pp). Bottom tenth: -0.6 pp and -0.8 to -0.9 pp. 6 of 6. | ✅ | HYP |
| PR-02 | Long wicks (small bodies) come before a shock | Mean of 1 - body share over w bars. | Yes once the size of the burst is held fixed: +0.9 and +0.7 pp for a shock, +0.7 and +0.8 pp for a trend; full bodies with no wicks: -0.6 and -0.3 pp. At the same volatility alone the effect is zero, so wicks matter only relative to how much the closes moved. | 🟡 | HYP |
| PR-03 | Ranges large relative to close-to-close moves come before a shock | Range-based variance of the last w bars over their close-to-close variance. | Yes: +1.2 and +1.0 pp for a shock, +1.3 and +1.2 pp for a trend; low values -0.2 to -0.9 pp. The bars are travelling further than their closes show. | 🟡 | HYP |
| PR-04 | Closes pressed against the highs (or lows) come before a move that way | Mean close location over w bars. Also the next return after high minus after low. | A shock is a little more likely after either extreme (+0.2 to +1.0 pp). Direction is the other way for 5 bars: after closes pressed to the highs the next 5 bars are 0.021σ lower than after closes pressed to the lows (z -6.6, w = 5); nothing at 60. | 🔁 | HYP |
| PR-05 | Volume ramping up over the last 5 to 15 minutes comes before a shock or a trend | Relative volume of the last w bars against the last 60. | Yes, and beyond the burst: +2.6 and +2.2 pp for a shock (6.8% of top-tenth bars against 2.4% of middle bars, raw), +1.4 and +1.3 pp for a trend; falling volume -0.4 and -0.2 pp. At the same volatility alone: +4.3 and +4.2 pp. 6 of 6. | ✅ | HYP |
| PR-06 | Larger trades than usual come before a shock | Volume per trade over w bars against the previous day's (needs the trade count). | Yes: +1.2 pp for a shock at both windows, +0.4 to +0.5 pp for a trend; small trades -0.3 to -0.5 pp. | ✅ | HYP |
| PR-07 | One-sided taker flow comes before a move that way | Net taker buying / volume over w bars (needs taker buy volume). Also the next return after high minus after low. | One-sided flow either way raises shock odds over 15 bars (+0.4 pp after heavy buying, +0.8 pp after heavy selling). Direction is the other way: the next 5 bars go against the flow by 0.013 to 0.016σ (z -5.0 and -5.3); nothing at 60. Same sign as V-25 beyond one minute. | 🔁 | HYP |
| PR-08 | Straight-line price paths (high efficiency) come before a trend | Absolute return over w bars / sum of the absolute 1-bar returns. | Yes: +1.1 pp (w = 5) and +2.4 pp (w = 15) for a shock, +0.7 and +1.4 pp for a trend. Choppy paths: -0.1 to -0.2 pp. | ✅ | HYP |
| PR-09 | Gaps between one bar's close and the next bar's open (a thin market) come before a shock | Mean absolute gap between a bar's open and the previous close, in σ, over w bars. | Yes, in both directions: large gaps +0.6 pp for a shock and +1.1 to +1.3 pp for a trend; no gaps at all -0.7 to -1.3 pp and -0.8 to -1.5 pp. The nearest thing 1-minute bars have to a spread. | ✅ | HYP |
| PR-10 | Upper wicks longer than lower wicks (or the reverse) come before a move | Mean (upper wick - lower wick) / range over w bars. Also the next return after high minus after low. | No. +0.1 to +0.2 pp for a shock at either extreme, and no direction (z -0.0 to 1.3). | ❌ | HYP |
| PR-11 | Moves speeding up over the last 5 to 15 minutes come before a shock | Mean absolute z of the last w bars against the last 60. Same volatility and hour only (it is the burst). | Yes: +3.6 pp for a shock at both windows (6.0% to 6.4% against 2.4% to 2.5%), +1.9 and +2.1 pp for a trend; slowing -0.5 and -0.6 to -0.8 pp. 6 of 6. | ✅ | HYP |
| PR-12 | A large range per unit of volume (price moving easily) comes before a shock | Range expansion minus volume ramp. | The opposite. A large range per unit of volume does nothing or slightly less (-0.3 to -0.1 pp). A small one, heavy volume with little range, comes before shocks (+0.7 to +0.8 pp) and trends (+0.4 to +0.5 pp). | 🔁 | HYP |

### Order book and trades in the seconds before a jump

BTC spot, one day (2026-10-01), 1-second grid, 86,398 seconds. A jump = a 1-second mid move of 8σ or more (σ from the last 5 minutes), first in a minute. Features ranked against their own last 30 minutes; top and bottom tenth against the middle, at the same volatility and last-5-second burst. Standard errors from 5-minute blocks; the two halves are the two halves of that day. One day: a first look.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| MB-01 | A wide spread comes before a 1-second jump | Spread relative to its last 10 minutes: a jump within 10 and 60 seconds. | Cannot be judged here. BTC spot sits at a one-tick spread (median 0.0012 bps), so there is almost nothing to rank; z under 1. Needs a book where the spread moves (futures, thinner coins). | 🔧 | HYP |
| MB-02 | A thin book (little size on 5 levels) comes before a jump | Depth on 5 levels, both sides, relative to its last 10 minutes. | Nothing on this day (z under 2 either way). | 🔧 | HYP |
| MB-03 | Book levels far apart come before a jump | Distance from the best price to the 5th level. | Nothing on this day (z under 1). | 🔧 | HYP |
| MB-04 | Trades arriving fast come before a jump | Trade count of the last 5 and 30 seconds relative to the last 10 minutes. | For the last 5 seconds, yes: a jump within 10 seconds is 2.1 pp more likely on a base of 2.5% (z 3.8, both halves of the day positive); within 60 seconds +4.3 pp on 14.3% (z 2.6, not robust). Nothing from the 30-second rate. | 🟡 | HYP |
| MB-05 | Large trades come before a jump | Volume per trade over the last 5 and 30 seconds. | Nothing robust (best: last 30 seconds, jump within 60, +4.6 pp, z 2.2). | 🔧 | HYP |
| MB-06 | Quotes changing fast come before a jump | Mid changes per second over the last 5 and 30 seconds. | Nothing robust (z 1.2 to 2.3 for the high state). | 🔧 | HYP |
| MB-07 | The book's imbalance says which way the next move goes | Top tenth = +1, bottom tenth = -1 against the middle: mid return over the next 1, 5, 30 seconds, at the same own return over the last 5 seconds. | Yes on this day. The mid moves toward the heavier side by 0.64σ over the next second and 0.70σ over 5 (z 36 and 32; 1σ is about 0.35 bps here), still 0.58σ at 30 seconds; the same at the best prices and over 5 levels, and the same in both halves of the day. Ranks instead of raw slopes: no exploding estimates (B1, N-10). | 🟡 | HYP |
| MB-08 | Taker flow imbalance says which way the next move goes | Net taker buying / volume over the last 5 and 30 seconds. | Yes on this day, weaker than the book: +0.17 to +0.20σ over 1 to 5 seconds (z 10 to 13), +0.15 to +0.17σ at 30 seconds (B3). | 🟡 | HYP |
| MB-09 | When one side of the book is pulled, price moves toward that side | Change in log bid depth minus change in log ask depth over the last 5 and 30 seconds. | Yes on this day: +0.41 to +0.46σ over 1 to 5 seconds toward the side that thinned (z 24 to 30), +0.30 to +0.35σ at 30 seconds. | 🟡 | HYP |

**Null check.** Every test about direction was run again on mirrored copies of BTC and SOL: each bar reflected around the previous close with probability ½, two paths per coin, full history. Sizes, ranges and volume are untouched; direction is a coin flip. Result: 3,032 direction rows, 4 with a verdict, 0 with a verdict on every path, and 4.4% of rows beyond |z| 1.96 where 5% is expected. The first version of P-22, P-23 and TR-04 failed this check: it counted moves in one direction only, and the bars after a band break are more volatile than their controls. Those rows now score a move that way minus the same move the other way, and pass. Tests about size (shocks, volatility, volume) are not covered by this check: mirroring leaves sizes as they are.

---

## 11. Contradictions and checks

Settle these before building on the results.

1. **Is volume mean reverting?** The section summary says "roughly mean reverting"; the test cell says "No, but it has lots of memory" (V-02). The long-memory estimate in your notes (fractional d, Hurst) is the test that settles the wording.
2. **Volume flips sign between two modules.** V-09: high-volume 10-minute jumps continue more (retrace to extend 0.63 to 0.81, against 0.83 to 0.95 for low volume). P-07: low-volume moves continue more (0.80 to 0.87 against 0.91 to 0.98). The event definitions differ. Resolve it before volume becomes a state feature.
3. **Relative value at one day.** X3-a says the hedged gap widens at one day, yet the W=288 fade rule shows a positive median break-even (BT-18). That rule trades the coin unhedged, its range across coins is -55 to +53 bps, and the hedged *follow* version is positive too (3 bps). Compare hedged and unhedged side by side before reading it as relative value.
4. **Unstable order-book estimates.** F1-b, F1-c and B1 to B3 have slopes thousands of times larger in one half than in the other. Those rows can't be read until that is fixed.
5. **AURORA and CRO.** Their closes are unchanged in 51% and 34% of minutes. Their lead-lag scores, and about half of the best 9 bps rows, are probably stale prices.
6. **Gold maker results** (BT-15) are on mid prices without a spread.
7. **EURUSD is missing** from this run. The earlier results used it as one of the two non-crypto checks.
8. **Four coins are one factor.** ETH, DOGE and SOL correlate 0.55 to 0.84 with BTC on 1-hour returns, so four agreeing results are closer to one. The path study and most `PREV` rows rest on these four.
9. **Survivors only.** The coin list has no dead coins (LUNA, FTT), so tail and floor estimates are too kind.
10. **Not causal yet.** The earlier event studies used full-sample volume terciles, quantiles and hour-of-week profiles. That is fine for discovery and a leak once they become model inputs.
11. **Hold-outs.** The pattern maker's last 20% is unevaluated. The market-maker and cross-asset grids have now seen the whole sample.
12. **Many tests.** 2,457 on the cross-asset board alone. Trust what repeats across assets and across both halves.
13. **Hit rate and mean return disagree** (PS-13, PS-14, PS-16). After a close 2 sd under its average the next move is up more often than down, yet the mean return is about zero; above the average the next move is down more often and the mean is positive. A fixed target and stop scores the first, a hold-for-h-bars rule scores the second. Decide which one the strategy is before reading these rows.
14. **Calmer is not the same as over** (V-29, P-22, P-23, TR-04). After a drop, volume falling back makes every further move rarer, up and down alike. A test that counts only moves in one direction reads that as a signal. The `HYP` rows therefore score "that way minus the other way"; older rows that count one side only (V-24, P-06) should be re-read with this in mind.
15. **Shares of up bars** are biased wherever unchanged bars are common. Use ups minus downs.
16. **P-14 on coarse-tick coins is the bid-ask bounce.** On TRX, ADA and XRP a 0.25σ gap is about one tick.
17. **Six coins, one factor.** The `HYP` rows are BTC, ETH, SOL, XRP, ADA, TRX. The pooled standard errors count common days once, but it is still one market and one period, with no dead coins.
18. **Sizes are in σ, before costs.** 0.05σ on an hourly BTC bar is roughly 2 to 3 bps; 9 bps per side is far above almost every directional effect in section 10. Read those rows as states for a maker (when to quote, how wide, which side), not as taker entries.
19. **One day of order book** behind MB-01 to MB-09.

---

## 12. Backlog

### A. Ideas written in the notebook, not tested yet

From the first cell:

- [ ] Take out the top 60% of volume. How much does price move in the windows that are left?
- [ ] Are the windows with the flattest volume also the windows with the flattest returns?
- [ ] Participation on sudden corrections: is it nominal or dollar value?
- [ ] Does a higher mean volume for a period mean higher absolute returns once the top 5% or 10% of outliers are removed?
- [ ] Large volume on a drop or jump as participation when price is off its relative value; low volume at the "correct" price.
- [ ] Large volume into a rebound.
- [ ] What happens between "significantly smaller volumes"?
- [ ] Do prices stay inside the area between big negative-volume and big positive-volume bars?
- [ ] "En ulykke kommer sjældent alene": after a drop, how long until the next one, with drops defined as volume above 2σ? (Across coins: X4. Per coin: V-21 to V-24.)

Volume:

- [ ] Big volume followed by continued big volume, against big volume fading into smaller (the peak profile): does the second mean a drop and a recovery of less than 100%?
- [ ] Is gold the exception for more of the market? Do the distributions differ by year?
- [ ] Long and short memory: fractional d (GPH or local Whittle), DFA Hurst exponent, autocorrelation at 1 hour, 1 day and 1 week.
- [ ] One model with total volume share at the level, time and volume combined.
- [ ] At a high-volume area, does price bounce or pass through? A touch says price got there; a reaction says the level mattered.
- [ ] Volume "before but leading up to" a move, against volume "during" it.
- [ ] "Proper mean reversion of low volume / high volume to price before."

Price:

- [ ] Retests inside "max price ± X%" with a fixed band (P-08 uses volatility bands).
- [ ] Session-gap and US-open tests on index data (the optional US500 and US100 download was not run).

Volatility:

- [ ] High-more-volatile against low-more-volatile periods, and what the highs and lows do next (VO-01).
- [ ] Length of the volatility cycle, and whether the position in it says anything about the next move (VO-02).

Backtests and data:

- [ ] Your own market-maker slot: more entry, exit and stop features.
- [ ] Your own cross-asset rule.

### B. Hypotheses the results point to

These are suggestions drawn from the tables above, not results. The first three can be tested by joining regime-engine states to the trades.

| ID | Hypothesis | Comes from | First test |
|---|---|---|---|
| N-01 | The 1% dip bracket wins more often when the fill bar is on low volume | BT-16 (+1.90 against +0.15 bps), BT-09 | Win rate and bps by `participation` state, scored out of sample. Baseline to beat: 46% to 47% wins against about 55% needed (BT-06). |
| N-02 | The dip bracket does better in high-volatility states than in calm ones | BT-16 (wild +1.35, calm -0.24) | The same split by `vol_level`. |
| N-03 | Dip-buying in the 1 to 6 hours after a BTC crash or a broad crash loses more than usual | X4-b, X4-d | Split by hours since the last 3σ hourly down-jump in BTC, and by `risk` state. |
| N-04 | Rises fade and drops do not: a sell-the-rise bracket beats its mirror, a buy-the-drop bracket does not | P-05, P-06 | Re-run the fade and continuation brackets on the 26 assets, both directions under one rule. |
| N-05 | Heavy BTC taker buying over the last 15 to 60 minutes is followed by lower returns in the other coins, by enough for a maker to use | X5, V-25 | Use it as a filter on bids; score with touch and through fills. |
| N-06 | After a BTC 3σ minute, a resting order in the other coins captures the catch-up | X2-c, BT-21 | Hedged instead of long only, one bar late, AURORA and CRO left out. |
| N-07 | Targets and stops in units of current volatility beat fixed percentages | PS-01, PS-03, BT-13 | The same bracket with distances scaled by the volatility state, compared out of sample. |
| N-08 | The 1-hour gap to β × BTC closes on a fixed set of coins (LTC, NEAR, XRP, DOGE) and not on the rest | X3-a | Freeze the list, then test on data after 2026-10-24 with a maker entry. |
| N-09 | High volume at the start of a move means continuation; high volume late in a move means exhaustion | Check 2 in section 11 | One event definition, with volume measured before, during and after the move. |
| N-10 | Order-book imbalance predicts the next 1 to 10 seconds once the regression is stable | B1 to B3 | Rank or winsorised regression, checked day by day. |
| N-11 | After 2 or more shocks in 5 minutes, a resting bid is filled into a further shock more often than it earns: pulling or widening quotes for the next 15 to 60 minutes improves markout | SE-03, SE-07 | Join the shock count to the fills of the maker backtest; compare markout and stop-outs with and without the filter, out of sample. |
| N-12 | Quotes can come back on a schedule: the extra shock rate decays as lag^-0.67, so half of it is gone after about 3 minutes and three quarters after about 8 | SE-01 | Re-entry delay of 1, 3, 8, 20 minutes after a shock, same backtest. |
| N-13 | Range expansion, volume ramp and efficiency together mark the start of a 60-minute trend better than any one of them | PR-01, PR-05, PR-08, TD-01 | One state = all three in their top fifth; 2σ-trend rate and direction (ups minus downs), on the 26 assets. |
| N-14 | A band break (P-22, P-23) is a usable skew for a maker: quote one side only for 10 to 30 minutes | P-22, P-23 | Markout of bids against asks after breaks, one bar late, touch and through fills. |
| N-15 | Buying 2 sd under the 20-bar average works with a small target and no tight stop, and fails as hold-for-h | PS-13, check 13 | Bracket grid on the same events; compare with the hold-for-h mean. |
| N-16 | Shocks in other coins are an earlier warning than the coin's own volatility | SE-09 | Add the count of other coins shocked in the last 5 minutes to the regime engine's `risk` axis; score the hazard out of sample. |
| N-17 | Book imbalance and one-sided pulling of depth predict the next 1 to 30 seconds on every day and on futures | MB-07, MB-09, N-10 | `hyp_micro.run_lab(L)` over all book days; the rank-based rows do not blow up the way B1 to B3 did. |

### C. Re-runs and fixes

- [ ] Run `hypothesis_tests.ipynb` on the 26 assets (about 5 minutes per asset per core) and replace the six-coin numbers in the `HYP` rows.
- [ ] Run the 13 suites on the 26 assets and save their scoreboards, so this log can cite stored numbers: `volume_basics`, `volume_meanrev`, `volume_memory`, `volume_vap`, `volume_shapes`, `volume_signals`, `jump_volume`, `return_volume`, `taker_flow`, `price_structure`, `price_events`, `price_extra`, `volatility`.
- [ ] Fix the EURUSD loader (timestamp column).
- [ ] Run the mirror-surrogate null check on the 26-asset run.
- [ ] Evaluate the pattern maker's last 20% once, with the config frozen first.
- [ ] Add 1-minute futures klines for F1-d, and ETH and SOL order books for B1 to B3.
- [ ] Fix the unstable slopes in F1-b, F1-c and B1 to B3.

---

## 13. Template for a new hypothesis

Copy this block, fill it in before running anything, and add a row to the right table when the result is in.

```markdown
### N-xx: <short name>

- **Hypothesis:** <one sentence that can turn out wrong>
- **Why:** <the result or idea it comes from>
- **Data:** <assets, period, bar size>
- **Event or state:** <what has to be true at time t, using only data up to t>
- **Outcome:** <what is measured, and over which horizon>
- **Null:** <control bars, mirror surrogate, or one bar late>
- **Pass rule, set before running:** <for example q at most 0.05 in its family, same sign in both halves, on at least N assets, above X bps after costs>
- **Result:**
- **Status:** ⏳
- **Date:**
```

Row format for the tables:

```markdown
| N-xx | hypothesis | test | result with the key numbers | status | source |
```

Before a row gets a ✅:

- [ ] Same sign in both halves, and q at most 0.05 inside its family
- [ ] Repeats on assets outside BTC, ETH, DOGE and SOL
- [ ] Still there one bar late, with AURORA and CRO left out
- [ ] Scored at 0 and at 9 bps per side, with touch and with through fills
- [ ] Every input is known at time t: no full-sample quantiles
- [ ] Direction is scored as "that way minus the other way" (returns, or ups minus downs), never as a one-sided share
- [ ] The mirrored-path null shows nothing for it on every path (`hs.null_report`)




Premises:
1. the trading strategy must survive trading fees (0.09% for taker, 0% for maker). This means we are more incline to do maker strategies.\
exchange is maker heavy.



Passive dislocation capture. This is LiqGapMR’s idea with a resting entry instead of a market buy. Keep post-only bids a set distance below a reference price (your Binance feed, or the index price the ticker returns) and re-centre them with replace. Fills happen only when Revolut X trades at a discount to the wider market, with no fee and no reaction race. The main risk is a market-wide drop filling every bid at once, so cap total exposure; this is also where a regime gate would pay for itself. 
revolut
Two-sided quoting on wide-spread pairs. Quote both sides and shift quotes down as inventory builds, with inventory running from zero to a cap. A taker paying 0.09% only profits from hitting a quote that is stale by more than that, which gives a slow maker some cover. It lives or dies on captured spread minus markout, per pair.
Slow long/flat allocation. Trend and regime positioning over hours to days across your top-30 universe, rebalanced with resting orders. Moves are measured in percent, so fees stop mattering; the hard parts are statistical power and that every position is the same BTC-beta bet.

Candidate	Initial rule	Why test it
Slow trend, long/cash	On completed hourly bars, hold a long target when SMA(16) exceeds SMA(64) and price exceeds SMA(64); otherwise target cash.	A simple benchmark with scope for less turnover.
Passive reference reversion	Rest a bid below a fresh, currency-matched external reference adjusted for normal venue differences; sell filled inventory toward the reference, with predefined risk/time exits.	Tests whether Revolut X’s maker pricing can support an actual execution edge.

| Family | description | Supplied evidence | Decision |
|---|---|---|---|
| BTC → altcoin minute lead–lag | x | x | x |
| lead–lag | leader (EUR/USD for FX, S&P 500 for indices, US 10Y for bonds) makes a ≥ 3σ minute the follower has not matched by 2σ of its beta-implied move; taker, 15 min | 15-minute follower return above null and net > 0 after costs |
| Thin-volume drop reversion | x | x | x |
| Generic sigma-band fades | x | x | x |
| ETH wick ladder | x | x | x |
| wick ladder | one resting bid m × 1-minute σ below the last close (m = 8, 12, 16), target the pre-wick close, 1 h or 4 h limit, no bid in a minute after the leader fell ≥ 3σ | discovery pick net > 0 with t > 2 and z > 2 vs null; same sign in hold-out; positive in most of the grid |
| Acceleration/participation continuation | x | x | x |
| Hourly trend | x | x | x |
| trend | daily MA / time-series momentum (28, 56, 112 days), optional efficiency ratio > 0.2, inverse-vol weights, long-only and long/short | Sharpe above buy & hold in both periods, a broad block of lookbacks |
| cross-sectional momentum | top 3 by 28/56-day return, raw and risk-adjusted, optional efficiency filter | beats equal-weight buy & hold in both periods |
| Structure-based routing | x | x | x |
| Old Bitstamp liquidity provision | x | x | x |
| Thin-volume drops revert | x | x | x |
| High-volume drops revert | x | x | x |
| heavy-participation bounce | ≥ 3 or 4 σ 5-minute drop, participation in the top third, maker bid at the event close, target the pre-move price, 4 h | 60-minute return and trade net above null (z > 2) in both periods |
| Pushes into a level with rising or persistent volume | x | x | x |
| σ-band fades ("2 sigma") | buying 2–3 σ below the rolling norm and selling above it pays.|  x | x |
| ATH → global min → local max → local min | map the all-time high, the minimum since it (global min), the maximum since that (local max) and the minimum since that (local min, merging into the global min if broken); inside these periods behaviour repeats, and σ-band / stability entries work better once the slope has stopped falling. |  x | x |



## O — overlays: "regime detection, stops and risk rules raise profits and Sharpe"

*Claim (Mark):* adding regime filters, stop-losses and systematic risk rules raises return and Sharpe.

*Test:* each overlay alone on four base strategies (1-hour σ-band fade long and short = mean reversion; 50-bar
Donchian breakout long and short = trend), all markets, one position per market, 10-slot book:
stops `sigma:1/2/3`, `trail:2/3`, `be:2`; gates `trend_up/down`, `er_low/high`, `vr_low/high`, `calm`, `not_wild`;
sizing `inv_vol:50`; book rules (kill switch 3 losses / 24 h, max 2 new trades an hour, −2 % daily stop, −10 %
drawdown brake). Positions: 10 % portfolio volatility targeting on every daily rule. Also: the ladder with a
kill switch, a 1–2 × depth stop and three gates; S1 trades with and without the 1–2σ stop.

*Statistic:* the paired daily P&L difference against the plain version on the same days (bp/day, t), plus
Sharpe and max drawdown. *Support:* t_diff > 2 in discovery and the same sign in hold-out, on both sides.

*Priors:* stops add value only when returns are positively autocorrelated (trend) and subtract it under a random
walk or mean reversion (Kaminski & Lo 2014). Volatility targeting raises Sharpe for assets whose volatility
clusters and is negatively related to returns (equities, credit) and mainly cuts tail risk elsewhere (Moreira &
Muir 2017; Harvey et al. 2018). Edgelab: an ML risk filter scored 3.30 Sharpe in discovery and 0.13 out of sample.

## C — corrected sigma

*Claim:* the S1/S3 "k sigma" thresholds mis-measure risk. Four corrections: time-of-week volatility profile
(`seasonal`), the σ of n-bar returns themselves (`direct`), bipower variation (`robust`), and quantile calibration
(threshold at the empirical quantile with the Gaussian tail probability of k). Bands: EMA distance in random-walk
units (`ema_rw`) and a rolling regression channel (`channel`), each crossed with regime gates.

*Statistics:* events per market-year, share of events in the busiest 4 hours (1/6 = evenly spread), the k = 3
rarity against the Gaussian 0.13 %, and the S1/S3 statistics re-run with each definition.

*Support:* a definition is "better" if it spreads events evenly over the clock and gives k its nominal rarity;
it only *helps a strategy* if the strategy's hold-out numbers improve, not just the event count.


## Verdicts

| | Claim | FX / indices / commodities / bonds, 2005–20 | Deciding number |
|---|---|---|---|
| S1 | Thin-volume drops revert within 6 h | **Rejected** (as on crypto) | touch rates equal the sign-flip null in every bucket; hold-out 0 of 48 trade cells > 0 |
| S2 | Pushes into a level on rising/persistent volume predict the 4 h move | **Rejected** | rising/persistent minus fading: −0.3 bp in both periods; 9 and 13 of 32 cells > 0 |
| S3 | Buy 2–3σ below the rolling norm, sell above | **Rejected** | 8 of 72 cells > 0 in each period, none t > 2; the pick's book Sharpe 0.03 → 0.03 |
| S4 | ATH → global min → local max → local min phases | **Rejected** | 7 of 120 cells \|z\| > 2 (chance ≈ 6), none repeats; phase trades lose in the hold-out |
| A1 | Wick ladder | **Rejected** off crypto | all 6 cells lose in both periods (−5.5 to −9.9 bp per fill); the pick equals its null (z 0.4, −0.3) |
| A2 | Heavy-participation bounce | **Rejected** off crypto | discovery +1.2 bp at 60 min (z 3.5) → hold-out −0.4 bp; every trade cell loses |
| A3 | Lead–lag (S&P → indices, EUR/USD → FX, US 10Y → bonds) | **Real, decaying, below costs** | indices +6.4 bp (z 5.2) → +2.0 bp (z 3.7) at 15 min; as a taker trade +1.3 → −1.7 bp |
| A4 | Daily trend + efficiency filter (+ vol targeting) | **Rejected for 2013–20** | long/short Sharpe −0.10 to +0.53 → −0.22 to −0.55 at every lookback |
| A5 | Cross-sectional momentum | **Not supported** | 28 / 56 days 0.57 / 0.69 → −0.23 / −0.17; one risk-adjusted cell held (0.60 → 0.49), its neighbours reversed |
| O | Stops | **Help only where moves persist** | S1 intraday: better in 31 of 32 hold-out cells, still negative; hourly σ-band and Donchian: \|t\| ≤ 0.6 |
| O | Regime gates | **None passes** | best hold-out paired difference t 1.6, mostly by trading less |
| O | Sizing, book rules, vol targeting | **Lower drawdown, same Sharpe** | inverse-vol halves the Donchian drawdown; vol targeting over 310 pairs: Sharpe 0.057 → 0.058 |
| C | Corrected σ | **Better measurement, no edge** | at 3σ a k·σ cut finds 4–7× more drops than the true tail; seasonal σ evens the hours; hold-out \|z\| ≤ 1.8 |
| BTC | Ladder on Bitstamp 2012–16 (never used by edgelab) | **Profitable, mostly spread capture** | +151 bp per fill, but sign-flipped copies earn +111 bp (z 2.2) |





## S2: pushes into a level on rising or persistent volume (4-hour return in the push direction)

| | discovery 2005–12 | hold-out 2013–20 |
|---|---|---|
| rising/persistent minus fading volume, 32 cells (level width, touches, break/pattern entry) | 9 of 32 > 0, mean −0.3 bp, none t > 2 | 13 of 32 > 0, mean −0.3 bp, 2 with t < −2 |
| rising/persistent pushes vs sign-flip null (8 cells per row) | z from −2.4 to +1.8, hit rate 0.46–0.52 | z from −2.6 to +1.0, hit rate 0.46–0.51 |

* Volume behaviour on the pushes makes no difference. Pushes with rising or persistent volume are followed by
  the same 4-hour return as pushes on fading volume, in both periods and in every asset class.
* The one stable pattern is unrelated to volume: an FX break above a level gives back about 1 bp over 4 hours in
  both periods (t −2.8 to −4.4, both volume groups). That is smaller than an FX round trip (1.5–2.5 bp).
  Commodity up-pushes looked good in discovery (+3.0 bp, t 2.6–2.8) and reversed in the hold-out (−0.9 to −1.2 bp).

## S3: σ-band fades ("2 sigma")

| | discovery | hold-out |
|---|---|---|
| trade cells net > 0 after costs (72: 15 min / 1 h × long / short × w × k × exit) | 8, none t > 2 | 8, none t > 2 |
| 15-minute cells (36) | 0 > 0 | 2 > 0 |
| discovery pick (1 h, Bollinger w 100, k 3, long, exit at the mean) | +0.8 bp on 182 trades, null −3.9 (z 0.3); book Sharpe 0.03 | +0.9 bp on 151 trades, null −2.4 (z 0.4); Sharpe 0.03 |
| corrected norms (Bollinger, channel, EMA random-walk band) × 6 regime gates × long/short, 1 h, k 2 (36 cells) | 35 of 36 < 0 | 35 of 36 < 0 (the survivor changed: +2.4 bp, t 0.7) |

Commodities lose most (up to −40 bp per trade in the hold-out). FX, indices and bonds mostly lose 1–4 bp.
Fading a 2–3σ stretch lost money on these markets in both periods, whichever way the norm and σ were measured.

## S4: ATH → global min → local max → local min phases

* **Phase returns:** 7 of 120 phase × anchor × horizon cells had |z| > 2 (chance ≈ 6). In discovery, falling
  phases were followed by +2.9 to +4.6 bp (z 2.1–2.7) and rebounds by −4.4 to −5.0 bp (z −3.5 to −3.9). In the
  hold-out the same cells gave −0.4 to +1.0 bp and −0.1 to −0.8 bp (|z| < 1).
* **Trades:** buying the dip while still falling, or buying the confirmed higher low, lost in every
  anchor × exit cell of the hold-out (−0.6 to −45 bp per trade). The one exception was the higher low under the
  ATH anchor with a 3-day hold (+2.6 bp, t 0.4).

## A1: wick ladder (edgelab's crypto pick) on FX, indices, commodities, bonds

| | discovery | hold-out |
|---|---|---|
| all 6 cells (m 8 / 12 / 16σ × hold 1 h / 4 h), net per fill | −5.5 to −7.7 bp | −6.6 to −9.9 bp |
| 10-slot book Sharpe | −0.8 to −3.3 | −1.8 to −4.7 |
| discovery pick (m 16, 4 h) vs sign-flip null | −6.3 vs −7.5 bp (z 0.4) | −9.9 vs −9.2 bp (z −0.3) |
| m 12, 4 h with one change at a time: seasonal σ, robust σ, kill switch, 1–2σ stop, calm / not-wild / up-trend gate | none positive (best −0.5 bp, seasonal σ) | none positive (best −4.9 bp, 1σ stop; base −8.2) |

Win rates are 50–69 %, but the losers are far larger than the winners. On mid-quote markets with constant
spreads, a resting bid below a wick earns nothing beyond the null. Bitstamp is different (below), where the
"wick" is mostly the spread.

## A2: heavy-participation bounce

| ≥ 3σ 5-minute drops, top third of participation | discovery | hold-out |
|---|---|---|
| 60-minute return vs null | +1.2 vs +0.1 bp (z 3.5) | −0.4 vs −0.1 bp (z −1.3) |
| by class, 60 min | commodities +2.7 (t 4.1), indices +1.0, bonds +0.6, FX +0.4 | indices −1.1 (t −2.5), others ≈ 0 |
| maker trade (bid at the event close, target the pre-move price, 4 h), net per fill | −3.4 bp (null −3.7) | −4.7 bp (null −4.2) |
| 10-slot book | Sharpe −2.5, max DD −82 % | −3.7, −85 % |

The crypto pattern showed up in 2005–12, small but beyond the null, and was gone in 2013–20, when index drops kept
falling instead. Even in discovery the bounce (about 1 bp) was smaller than what a resting bid loses to adverse
selection: the bid only fills when price keeps falling, and the maker version lost the same on the sign-flipped
copies as on the real data. Every trade cell loses in both periods.

## A3: lead–lag (leader makes a 3σ minute the follower hasn't matched)

| follower's signed return after 15 min | discovery | hold-out |
|---|---|---|
| indices (S&P 500 leads) | +6.4 bp (z 5.2 vs null) | +2.0 bp (z 3.7) |
| FX (EUR/USD leads) | +0.7 bp (z 3.4) | +0.3 bp (z 1.7) |
| bonds (US 10Y leads) | +1.3 bp (z 3.5) | +0.3 bp (z 0.7) |
| as a taker trade, net per trade | indices +1.3 bp (t 1.2); FX −1.5; bonds −1.7 | indices −1.7 bp (t −3.6); FX −1.8; bonds −2.5 |

The effect is real: the follower does catch up, beyond the null, in both periods for indices. But it shrank by
about two thirds and is now smaller than the cost of crossing the spread. It is usable only as a filter on
trades you were going to make anyway, or with execution well inside the placeholder spread.

## A4 / A5 and vol targeting: daily trend, cross-sectional momentum, buy and hold (all 25 markets)

| Sharpe, discovery → hold-out | raw | with 10 % vol targeting |
|---|---|---|
| buy and hold, equal weight | 0.54 → 0.13 | 0.67 → 0.13 |
| trend, long/short (MA 28 / 56 / 112 days) | 0.05 / 0.16 / 0.49 → −0.50 / −0.44 / −0.38 | 0.08 / 0.19 / 0.50 → −0.52 / −0.42 / −0.37 |
| trend, long/short, efficiency filter er > 0.2 (MA 112) | 0.28 → −0.33 | 0.29 → −0.30 |
| time-series momentum, long/short (28 / 56 / 112 days) | 0.27 / 0.27 / 0.53 → −0.37 / −0.26 / −0.28 | similar |
| cross-sectional momentum (28 / 56 days) | 0.57 / 0.69 → −0.23 / −0.17 | 0.60 / 0.59 → −0.25 / −0.02 |
| cross-sectional momentum, risk-adjusted (28 / 56 days) | 0.70 / 0.60 → −0.48 / **+0.49** | 0.63 / 0.64 → −0.41 / +0.52 |

* Daily trend made modest money in 2005–12 (long/short Sharpe 0.05–0.53) and lost in 2013–20 on these markets
  at every lookback. The efficiency filter didn't rescue it.
* One cross-sectional momentum cell held up (risk-adjusted, 56 days: 0.60 → 0.49). Its 28-day neighbour
  reversed (0.70 → −0.48), and so did its filtered version (0.75 → −0.13). One surviving cell out of a grid is
  not a result.
* **Vol targeting changed Sharpe by nothing on average:** over 310 strategy × period pairs, mean Sharpe went
  from 0.057 to 0.058. It made drawdowns slightly smaller in volatility units (−2.85 → −2.78 annual vols).
  Raw drawdowns got *bigger*, because low-volatility strategies were levered up to 10 %. This matches Harvey
  et al. (2018): vol targeting mainly evens out risk, and Sharpe gains show up only in some equity and credit
  portfolios.

## Overlays: stops, regime gates, sizing, book rules

Each overlay was added to one plain strategy at a time and compared on paired daily P&L (bp/day, t).
Strategies: hourly σ-band long and short (mean reversion), Donchian long and short (trend).

| overlay | effect in the hold-out |
|---|---|
| fixed stops 1 / 2 / 3σ, trailing 2 / 3σ, break-even at 2σ | paired difference within ±0.06 bp/day, \|t\| ≤ 0.6 on both families |
| S1's intraday drops (15–60 min), 1–2σ stop | better than no stop in 31 of 32 cells (−3.5 vs −4.4 bp per trade); still negative |
| gates: calm, not-wild, trend up / down, efficiency high / low, variance ratio high / low | best t 1.6 (variance-ratio-high on mean reversion), which mostly trades less |
| inverse-volatility sizing | Donchian max drawdown −9 % → −4 %, Sharpe unchanged |
| book rules: daily stop −2 %, drawdown brake, 3-loss kill switch, max 2 new trades per hour | never triggered, or no change (identical rows) |

**Stops add value only when moves persist.** That is the theory (Kaminski & Lo 2014: a stop helps when returns
are serially correlated, like momentum, and hurts when they are random or mean-reverting). It is also what the
data show. On S1's intraday drops, which kept going for a while, a stop cut losses in 31 of 32 cells. On hourly
mean reversion and trend it changed nothing. On crypto S1, where drops did revert at random-walk rates, the
stop made the book worse (Sharpe −2.3 → −5.9). A stop or gate cannot create an edge that the entry doesn't
have. It can shrink losses on the trades that were wrong for a persistent reason.

## C: corrected σ

| | finding |
|---|---|
| how many "3σ" 15-minute drops each definition finds | k·σ thresholds find 4–7× more than the matching tail quantile (fat tails: k·σ is not k-sigma rare); at 2σ, 0.9–1.3× |
| clustering by hour (share in the busiest 4 hours; 0.17 = even) | 0.40–0.59 with plain, robust or direct σ; **0.18–0.29 with seasonal (time-of-day) σ** |
| 6 h excess return vs null, hold-out | no definition beyond \|z\| 1.8 (q ≥ 0.5) |
| touch-back rate vs null, hold-out | seasonal-σ drops touch back 1–2.5 points more often than the null (z 8.4–8.6), with ~0 excess return: quiet-hour quote noise, not money |
| ladder with seasonal σ | best variant in discovery (−0.5 bp per fill), −6.6 bp in the hold-out |

The corrected σ does what it should: "2σ" now means the same rarity at every hour, and events stop piling up in
the open and close. It measures moves better. It adds no edge to S1, S3 or the ladder, because these didn't fail
on mismeasurement. They failed because the moves after them are random-walk moves.

## Bitstamp BTC/USD 2012–16: the crypto alphas on data edgelab never used

| wick ladder, m 12, 4 h (edgelab's pick), Revolut X costs | fresh 2012–16 | seen Jan 2017–Jan 2018 |
|---|---|---|
| fills / net per fill / t | 806 / **+151 bp** / 10.9 | 59 / +73 bp / 3.4 |
| sign-flipped copies, net per fill | +111 bp (z 2.2) | −2 bp (z 1.5) |
| win rate / worst fill | 77 % / −13.8 % | 85 % / −5.1 % |
| 10-slot book Sharpe / max DD | 4.18 / −2 % | 3.43 / −1 % |
| years positive | 5 of 5 (+94 to +297 bp per fill) | |

All six (m, hold) cells are positive in both periods. But three-quarters of the 2012–16 profit also appears on
the sign-flipped copies, which keep every bar's shape and randomise only direction: on a thin, wide-spread book
most "wicks" are the bounce between a distant bid and ask, and a resting bid inside that gap earns the spread
whichever way the market is heading. The part that is about direction (real minus null, ~40 bp per fill, z 2.2)
is real but much smaller than the headline. The ladder is a liquidity-provision trade; its profit depends on how
thin the venue's book is, which is the reason to measure Revolut X fills directly.

**S4 on BTC:** the phase map *does* separate returns here (13 of 60 cells |z| > 2 in 2012–16; chance ≈ 3), but in
the opposite direction to buying higher lows: bars near the anchor high were followed by +36 to +150 bp excess over
24 h (z 2.2–2.3), falling phases by −34 bp (7-day anchor, z −2.1), and the higher-low bounce by −22 to −31 bp
(z −2.3 for the 90-day and all-time-high anchors). BTC in 2012–17 rewarded staying with strength, as edgelab's
trend results also found. **S3 on BTC:** longs average −1.6 bp per trade in 2012–16 (20 of 36 cells > 0), shorts
lose in every cell; no edge beyond drift.

## Caveats

* **Mid quotes and tick volume.** Oanda bars are mid prices; a resting order is filled only after price trades half
  a (constant, placeholder) spread through it. Real spreads widen at the daily roll, at news and in thin hours,
  exactly when wicks happen, so any limit-order result on these data is an upper bound. Volume is a count of quote
  updates, not traded size.
* **CFDs, not futures or cash.** Index, commodity and bond CFDs carry financing (overnight funding) that is not
  charged here; it matters for the daily trend and buy-and-hold rows (roughly the short rate on the notional).
* **Costs are placeholders.** Replace them with your broker's quotes (`siglab.instruments.register`).
* **Survivorship and selection.** The 25 markets are the ones the FutureSharks repository happened to collect;
  no delisted contracts, no single stocks.
* **Multiple testing.** Hundreds of cells per study; read the q-values and neighbourhoods, not single cells.
  Hold-out was read once per frozen pick.
* **Fresh data.** June 2020 onward has not been touched. It needs `fetch_dukascopy.py` on your machine (the
  download sites are blocked from my sandbox).



# Cascading extrema: first results (31 Oct 2026)

What was tested: the ATH → global min → global max → local min → local max map from your charts, made causal
(`backtest/extrema.py`). It was used three ways: as a regime detector (up / flat / down segments between structure
breaks, falling legs, near ATH), as a bounce-level study (do new lows step down by a regular %, and does price
bounce at the projected next level?), and as strategies (`extrema_bounce`, `segment_band`), alone and routed by
structure state. Reproduce everything with `notebooks/05_cascading_extrema.ipynb`. The executed copy on your
BTC/ETH data is `notebooks/executed/05_cascading_extrema_your_btc_eth.ipynb`.


## 1. Do new global lows step down by a regular %? Mostly no

`step` = confirmed low ÷ previous confirmed low in the same cycle − 1. `dispersion` = IQR ÷ median of the step
sizes (lower = more regular). `bounce x%` = share of legs that, on first reaching x % below the broken low,
rebounded theta before falling another theta. A random walk gives 0.5. Null = 30 sign-flipped copies
(same volatility, no direction). `z` = (real − null) / null sd. Full samples:

| | lows | median step (null) z | dispersion (null) z | bounce 3 % (null) n | bounce 5 % (null) n | bounce 8 % (null) n |
|---|---:|---|---|---|---|---|
| Bitstamp BTC 2012–18 | 49 | −13.1 % (−7.2 %) −2.7 | 0.73 (1.78) −2.2 | 0.44 (0.52) 16 | 0.56 (0.54) 16 | 0.64 (0.52) 14 |
| your BTCUSDT 2024–26 | 44 | −2.8 % (−4.0 %) +0.9 | 1.30 (1.50) −0.3 | 0.64 (0.47) 14 | 0.56 (0.47) 9 | 0.33 (0.56) 3 |
| your ETHUSDT 2024–26 | 32 | −5.1 % (−4.8 %) −0.2 | 2.88 (1.50) +2.8 | 0.21 (0.48) 14 | 0.25 (0.53) 12 | 0.46 (0.51) 11 |

* **2024–26:** BTC's bottoms step down the way a random walk with the same volatility would (z within ±1).
  ETH's are *less* regular than random (dispersion z +2.8). There is no stable "x % per new low" to project.
  The training-only numbers in the notebook point the same way.
* **2012–18:** BTC's steps were larger and more regular than the null. But the null removes BTC's roughly
  3,000-fold rise and its long one-way runs (bubbles and crashes), so this mixes those with any level effect.
* **Bounces at the projected level are 50/50 within noise everywhere.** BTC is above 0.5 and ETH below, at the
  same steps, so neither direction can be a rule. The largest gap is ETH at 5 % (z −1.9, 12 legs), and that one
  is a failure to bounce. With ~40 statistics per market, one |z| near 2–3 is expected by chance.




# Conditional strategy research — rounds 1.1 and 1.2

The objective is a frozen state → strategy/OFF policy that improves a shared account after costs.
The proposed matches below are hypotheses. Flat price action need not mean-revert, and an extreme
price deviation does not imply an equal opposite move is coming.

Open `notebooks/04_structure_and_regime_strategies.ipynb`, run from the top, and begin with QUICK.
The package retains the UTC timestamp, monthly-Parquet and stale-kernel repairs from 1.0.2.
Main notebooks default to Mark's local archive; the separate executed demo notebooks use generated data.

## Separate the observations

| Observation | Definition available at the completed bar |
|---|---|
| Trend | `uptrend`, `downtrend`, `range`, `transition`; trailing movement / volatility and path efficiency |
| Volatility | `low`, `normal`, `high`; thresholds fitted on the training quarter/three-quarter volatility quantiles |
| Price location | `near_low` / `middle` / `near_high`; bottom/top 20% of the declared rolling close-price range |
| Observed ATH / ATL | Expanding maximum/minimum close of supplied history; not a claim to full listing history |
| Global high / low | Maximum/minimum close of the explicit lookback, e.g. 7, 30 or 90 days |
| Low since anchor | Lowest close since the active anchor high in the online phase map |
| Local high / low | Zigzag extreme published only when the reversal threshold has been met |
| Phase | Near high → falling → rebound → pullback → higher-low bounce; an online descriptive state |
| Flat upper/lower boundary | Small trailing variation in candle highs/lows relative to per-bar volatility × sqrt(window) |

The structure detector returns all these fields. Policy axes default to **trend × volatility**,
so that location/phase can be inspected without fragmenting the training sample into hundreds of cells.
`state_axes=["trend","volatility","location"]` or including `phase` is an explicit new experiment.
Labels computed on an hour ending 11:00 become usable at 11:00; they are not visible inside that hour.
Local pivot confirmation is delayed deliberately; the previous turning-point timestamp is never backfilled.

## Proposed matches to test

| Proposed state/context | Strategy | Entry | Exit / competing explanation |
|---|---|---|---|
| Range, low/normal volatility | `band_reentry` | Re-enter the lower σ band after a dip; mirror above upper band for research shorts | Fixed signal-time mean, stop beyond band, time limit |
| Range, high volatility | `band_limits` | Rest a bid at lower band; research ask at upper band | Mean or opposite band; stop beyond entry band; adverse-selection and fill stress |
| Stable support/resistance | `flat_boundary_limits` | Passive floor bid / ceiling ask | Opposite boundary, buffered stop, time limit |
| Same flat boundaries | `flat_boundary_breakout` | Completed close through previous ceiling/floor | Opposite boundary stop, time limit; tests breaks instead of assuming bounces |
| Near range low, confirmed higher low | `structure_reversal`, long | Confirmed low above preceding confirmed low, in bottom 40% of range | Known opposite pivot or midpoint, buffered low stop |
| Near range high, confirmed lower high | `structure_reversal`, short | Mirror at upper 40% | Known low/midpoint, buffered high stop |
| Uptrend | Existing `trend_follow` | Cross fast average while fast > slow | Fast < slow, stop or time limit |
| Downtrend | `downtrend_pullback_short` | Falling MA ordering, a recent rally, then a down close | Previous rolling low, stop or time limit |
| Downtrend | `downtrend_breakdown_short` | Close crosses previous rolling low | Stop or time limit |
| Weak / unsupported state | OFF | No new entry | Current inventory keeps its declared exits unless regime-change exits were selected |

The learned policy evaluates each candidate in every observed training state. A proposed match is
not enforced or endorsed. The manual `Lab.run_policy` interface permits a stricter predeclared map,
including downtrend → None for spot. Spot starts in cash: it sells only inventory it bought earlier.
An existing asset holding or a hold-and-rebuy benchmark would need an explicit initial-inventory policy;
the lab does not credit an unfunded sale. The linear proxy can sell short and buy back later.

## Clock-time horizons and search size

QUICK uses 15-minute signals, k=2, w=32 and a 16-bar hold (8-hour norm / 4-hour maximum hold).
Turning QUICK off declares 15-minute / 1-hour / 4-hour signal horizons, k=1.5/2/2.5,
and 4/16-bar holds for the band families. Other hypotheses retain one parameter choice per horizon.
These alternatives belong to one training selection. Do not choose the best horizon from final test results.
The notebook prints the full declared grid before running it.

Bands use log-price mean μ and sample standard deviation s:
lower=exp(μ−k·s), upper=exp(μ+k·s). This s is the dispersion of prices in the window,
not the same measure as the per-bar return σ used by the wick ladder or pivot detector.
Targets and stops in the new band strategies are fixed when submitted, rather than moved using future data.
Passive entries are refreshed at each signal bar, with one-bar TTL. `side="both"` chooses one offered side
using the current price relative to the mean; simultaneous two-sided quotes and hedged positions are not modeled.

Initial execution uses 15-minute bars for runtime. Recheck the frozen shortlist on minute execution,
then venue data, using the original training models and policy. The candle execution path assumes a stop
first if barriers conflict, permits no entry-bar take-profit credit, and requires strict limit trade-through.
Neither resolution establishes queue position, partial exit fills, latency or capacity.

## Freeze selection and test the actual account

1. Declare symbols, dates, source history, account mode, regime axes, strategy grids and costs.
2. Fit regime thresholds on training. Replay each candidate/state as its own funded training account.
3. Require enough accepted trades, positive average net basis points and profit; choose the training score
   winner per state or OFF. Training profits are selection-biased and are not confirmation.
4. Replay the combined frozen map on validation and later test; all accepted trades share the same slots/cash.
5. Compare with the train-selected unfiltered candidate, OFF/cash and a separately specified buy-and-hold
   benchmark if required. Inspect net return, drawdown, exposure, costs, direction and sample counts.
6. Stress the same frozen choices: wider spread, deeper trade-through, positive and negative funding,
   and alternative execution resolution. Preserve the original design if the stressed results fail.
7. Require a later untouched or forward-paper period after research changes. The previously inspected
   2024–26 dates cannot become fresh just by changing a notebook name.

`Lab.replay_frozen` reuses the existing fitted models and exact selected variants, without re-fitting:

```python
from dataclasses import replace
stress = account.replay_frozen(experiment,
    start=VALIDATION_END, end=TEST_END,
    costs=replace(account.costs, spread_bp=5, funding_bp_per_8h=-1))
display(stress["regime_policy"].summary())  # linear_proxy funding stress only
```

To test minute execution, construct another Lab from the same underlying minute history and original symbols,
then call its `replay_frozen(experiment, ...)`. Keep warmup/history identical; truncating the beginning changes
observed-history extrema. This method accepts an in-memory Experiment, not an arbitrary saved JSON plan.

## Research short accounting

`Execution(market="linear_proxy")` is a fully collateralised **1x linear-contract proxy**, not borrowed spot.
Entry reserves quantity × entry price plus fees. Open collateral is
quantity × [entry price + side × (mark − entry price)] − accrued funding.
Positive funding rates charge longs and credit shorts; negative rates reverse the transfer.
Realized net P&L equals signed reference-price P&L minus spread, fees and funding, and reconciles to cash.
Reports export direction attribution and funding separately.

Use `Lab(..., funding={symbol: Series}, mark_bars={symbol: OHLC DataFrame})` for recorded UTC funding events
and separate mark candles. Decimal funding rate 0.0001 is 1 bp. Supply every symbol; empty funding Series
explicitly means no events for that symbol. Do not supply a constant funding stress rate as well.
Funding applies to positions held before an event, before known-at-open exits; entries at that timestamp
are excluded. Events between execution-bar opens are rejected instead of silently rounded.

The notebook's constant 1 bp / 8h and 0.5% maintenance ratio are stress assumptions, not a current exchange
schedule. Spot OHLC substitutes for marks unless separate history is supplied. Liquidation uses that simple
maintenance proxy; crossing liquidation and a stop in one bar conservatively gives liquidation priority.
An insolvent account raises an error rather than clipping the loss. The proxy omits tiered maintenance,
leverage, borrow availability, basis forecasting, ADL and exchange-specific settlement. Funding/mark histories
do not turn it into an audited venue simulator.

Primary documentation checked 31 Oct 2026:

- [Binance funding history, funding event time and associated mark price](https://developers.binance.com/en/docs/catalog/core-trading-derivatives-trading-usd-s-m-futures/api/rest-api/market-data)
- [Binance liquidation: mark versus last price and maintenance margin](https://www.binance.com/en/support/faq/detail/360033525271)

The 1.1 strategy/regime tests were exercised on generated data only; no historical backtest of those
matches has been run against Mark's local candles. See `INPUT_RESULTS_REVIEW.md` for the limited conclusions
supported by the earlier siglab run.

# Round 1.2 — cascading extrema

Open `notebooks/05_cascading_extrema.ipynb`. Definitions are in the README section "Cascading extrema". The
structure parameters (pivot_k 2, min_pct 2 %, slope window 7 days, slope cut 1, min segment 12 hours) were fixed
before the first run. Changing them is a new round, not a tweak after reading validation.

## Hypotheses and what counts as support

| | Claim (Mark) | Statistic | Support |
|---|---|---|---|
| E1 | Each new global min between ATHs is a fairly constant % below the previous one | median `low_step` and its dispersion (IQR ÷ median), vs 30 sign-flipped copies | dispersion below the null (z < −2) in training for BTC and ETH, same sign in validation |
| E2 | Price bounces at the projected next level (broken low × (1 − step)) | share of legs that rebound theta before falling another theta from the first touch | above 0.5 and above the null (z > 2) in training, same sign in validation, ≥ 20 legs pooled |
| E3 | Local highs step down by a similar % | median step between confirmed swing highs, and its dispersion | as E1 |
| E4 | Between breaks, stable segments are up / flat / down, and strategies fit them (trend in up, σ-band in flat) | trained routing; and the declared map, which is not fitted | validation Sharpe above the train-selected unfiltered baseline, test not worse; the declared map beats the plain trend in at least two of three periods |
| E5 | The σ-band "standard deviation play" works inside segments | `segment_band` alone, all slopes and flat only | positive net bp after 0 / 9 + 2 bp costs in validation and test, ≥ 30 trades each |

A random walk with the same volatility produces bottoms that step down, ~50 % bounces and plenty of "flat
segments". The sign-flipped copies are the yardstick for E1–E3. For E4–E5 the yardstick is the plain
trend/unfiltered account replayed under the same costs, not cash.

## First results (details in EXTREMA_RESULTS.md)

E1, E2 and E5 are not supported on BTC/ETH 2024–26. For E3, swing highs show no systematic step-down (median
+0.6 % BTC, −0.4 % ETH, 60+ swings each); their dispersion has not yet been compared with the null. E4's
trained routing lost to the plain trend in
validation on BTC/ETH 2024–26 and on Bitstamp BTC 2012–18, and the declared map was worse than the plain trend
in every period on both. 2024–26 is a research period, not a fresh hold-out. The rebuilt close-only bars
understate limit fills, so rerun on hourly bars with real highs and lows from the archive before anything
is retired.


# Completed current-state research run

The primary model estimates current conditions with completed 1m/5m/15m/1h observations. It does not use future-return targets.

- 195 unit/fixture tests passed with warnings treated as errors. Four notebooks executed top-to-bottom.
- Real replay: 177,120 BTC minute candles, May–August 2026; no real thirty-coin, macro, gold/FX or derivatives data was fabricated.
- Full synthetic thirty-asset pipeline: 7,500 minutes each, 60 fitted asset-resolution filters, 30 snapshots and market-wide context.
- Five inspected synthetic phase designs with independent training realizations; no score is a real-market state-accuracy claim.
- Zero/one-tick volatility-scale collapse is guarded by a lagged dispersion-based floor and a quality flag.

Known structural-direction accuracy, counting abstentions as misses, ranged from 74.6% to 87.0%. Accepted accuracy must be read with coverage and delay in the JSON report. The setup can miss OU phases because the reversion gate is conservative.

Current latent truth on the real data is unobserved; no real accuracy percentage is claimed. Posterior probabilities are conditional on model assumptions. Reversion half-lives depend on anchors. Jump flags are large-return proxies. External-source usefulness still needs an ablation on a real dated panel.

Read `README.md`, then `notebooks/01_current_state_output.ipynb`. The self-contained visual report is `reports/real_minute/report.html`.




Market states
Time state
asset longevity(how many days has the asset been public for?)
Season (what is the month? is it in the winter, summer, spring, fall?)
Day of month
Day of week
Hour of day
US open hour?
quiet hours? weekend or etc?
Volume state
the current rolling average volume
is the current rolling average moving upwards over time or downwards over time?
is the current dollar volume moving up or down?
is the current tick volume above or below expectation?
does the current period of volume match one of the volume profiles?
volume in the top Q or bottom Q, is the abs return matching expectation?
is this volume tick an outlier?
Volume seismics
dunno yet
Market cap state
current market cap(all time high)
current time since last all time high
current lowest low since last all time high
current time since last lowest low since last all time high
did we reach a swing, at least 10% up, since last lowest low? or did we simply continue down?
How many % were the last market cap above its last market cap?
the zigzag pattern between ATH, ATL, GH, GL, LH, LL.
Intraday range state
are open, high, low, close all moving in the same direction?
is the distance between High, low, close and open getting smaller or larger?
are the distances above or below their rolling norm?
is the low to close getting smaller and the high to close getting bigger?
is any of the distances abnormal?
how do the above statements look for a window 10, 20, 30 minutes?
Sign patterns?
up, up, up, ... minute by minute 5 mins by 5 mins? ...

returns?
volatility?
volume state rolling mean volume for the regime current volume profile - window adjustable? higher or lower than usual volume?

intraday range profiles

returns profiles

volatility profiles

trend profiles

moving average profiles

cross-asset profiles

lead-lag

correlations

...

ohlc

traight line passive MM, active MM.

Passive market making
Lead Lag
State space match
relative value arbitrage
high mean reversion
high trend
high jump
reference v[i,t] = a[i] + b[i]·F[t] b from a trailing window
deviation d[i,t] = p[i,t] − v[i,t] scaled by its own trailing volatility
state s[t] two or three states at most
forecast E[r(i, t→t+h)] = b[i]·E[r(F) | s] − (1 − exp(−κ(s)·h))·d[i,t]




notes:
github.com/koala73/worldmonitor
github.com/shiyu-coder/Kronos - a foundation model for the language of financial markets
github.com/TauricResearch/TradingAgents


UHFT, Stat arb, relative value arb fair value, 

how are fees considered, is it market order related or 0% interpreted.

Stat arb is essentially the CERN model. 
tradeoff of exp ret and risk, div can help.

execution, TWAP, VWAP, trade-off on fees vs ...

f(i) = price(X) or E(ret(X))


alpha/edge = E[P given I] - p_t
we fit a model, for bias variance trade off, essentially the wunderfund connectome challenge.

alpha, E[P_inf given I] - p_t.

exp risk is weights with expected risk.
expected return is alpha over weights.

explicit factors, implicit, country, fundamental, industry, principcal component, vol clostering. estimate on covar. 
we are not at quantifying in times that matter.


executions adjusted algos, adjust the market impact costs, instead of impact costing and crossing the mid will impact buy/sell prices.

stochastic optimal control between speed and market impact

market fragmentation, there are actually different venues, where price discrepancy doesn't match prices.
lead-lag, price discrep isnt a thing.

orderflow is everything, impact model


V(s)=max_a(R(s,a)+ gamma * V(s'))
your expected value now = take the action that maximizes return(immediate return from action + your expected future value)


genetic algorithms, ml, nn

search for edge to exploit
objective mono and multi-parameter optimization(Wind Rose, Flood fill)

validation of the strategy using conventional and non-conventional analyses derived from periodic signal theory
From satelite to core: integrating quantitative strategies into total portfolio allocation - Aous labbane, head of business development, Investcorp




# Quantitative Research & Systematic Trading — Master Knowledge Archive

**Snapshot:** 2026-11-06  
**Status:** Research notes / design hypotheses / references — **not** a verified trading system or a claim of profitable alpha.  
**Source scope:** This conversation's screenshot batches, accompanying discussion and user-supplied working notes. This repository-ready archive deliberately preserves unfinished ideas as hypotheses instead of silently presenting them as results.

## Where to start

| File | Contents |
|---|---|
| `01_MATHEMATICAL_FOUNDATIONS_AND_RESEARCH_METHOD.md` | Scientific philosophy, assumptions, stochastic calculus/SPDEs, rough paths, stationary action, Fourier, graphs, information theory, Wasserstein flows, sampling and identification. |
| `02_MARKET_STATES_MICROSTRUCTURE_AND_STRATEGY_RESEARCH.md` | Data, feature engineering, volatility, regime inference, queue depletion, hidden liquidity, SSA spread signals, spot/futures, oil inventory analogy and concrete strategy hypotheses. |
| `03_PORTFOLIO_CONTROL_EXECUTION_OPTIMISATION_AND_VALIDATION.md` | Bellman control, allocations, inventory, P&L attribution, no-free-lunch optimisation, simplex, execution, backtesting, validation, reporting and screenshot performance evidence. |
| `04_MODELS_ARCHITECTURE_MACRO_RESOURCES_AND_CAREER.md` | ML methods, neural/representation models, Qlib/Kronos/TradingAgents/WorldMonitor, macro seminar notes, professional-role patterns, firms, grants and references. |
| `05_RESEARCH_REGISTER_ROADMAP_AND_MASTER_PROMPT.md` | Prioritized reproducible experiments, hypotheses, acceptance/rejection criteria, schedule, master research prompt and templates. |
| `research_register.csv` | Machine-sortable hypothesis register. Import into GitHub, Excel, Pandas or project-management software. |

These files are independent Markdown notes with substantial internal structure. The `.csv` is a compact index, not a substitute for the explanatory notes.

## Core objective

Build a modular, causally correct and reproducible quantitative research framework connecting:

```text
Raw market / macro / cross-asset / order-book data
  -> point-in-time quality checks, timestamps and normalization
  -> features (price, volatility, volume, microstructure, networks, factors)
  -> market-state posterior with calibrated uncertainty
  -> candidate alphas + conditional strategy selection
  -> portfolio/inventory/risk optimization
  -> order execution simulation and live controls
  -> P&L attribution, proper benchmarks and out-of-sample validation
  -> hypothesis registry, negative-result archive and iteration
```

**Goal:** discover *reproducibly positive expected net returns after realistic costs*, not merely attractive price plots, model metrics or in-sample backtests. No claimed return, Sharpe or win rate in an image should be treated as established without source code, dates, costs, independent testing and point-in-time data.

## Evidence legend — apply to every note

- **[MATH]** established identity/result *under explicitly stated assumptions*.
- **[PAPER]** research result attributed to a specific paper; scope may be narrow.
- **[SCREENSHOT]** claim or reported empirical finding seen in an image; not independently audited.
- **[HYPOTHESIS]** proposed interpretation or trading effect requiring falsification.
- **[IMPLEMENT]** useful engineering concept or architectural suggestion.
- **[UNVERIFIED]** unverified numbers, links, promotional outcomes, institutional claims, or incomplete transcriptions.
- **[REJECTED]** failed/ruled-out proposition to preserve in the negative-result archive (no such status is assigned merely because a screenshot seems weak).

A source citation in these notes is *provenance*, not proof that its claim is correct. The files add some external canonical links checked on 2026-11-06; all other screenshot-derived descriptions remain grounded only in the supplied images.

## Reading the research with the correct attitude

> Quants should be skeptical about their assumptions and optimistic enough about inquiry to test them. Pessimism is a methodological safeguard, not an identity.

- Start with a precise question. Enumerate assumptions, failure modes, observables and alternative explanations.
- Separate algebraic facts, statistical findings, causal interpretations and a profitable executable trade.
- Avoid dogma in **both** directions: do not accept a model because it is prestigious; do not reject useful models because the institution is prestigious.
- Be curious; remain willing to discover that a beautiful idea is economically irrelevant.
- Data volume is not information; complexity is not superiority; backtested profitability is not live profitability.
- Preserve **negative results**. They permanently narrow the search space and stop repeated effort.

## Reference types and limits

1. **Provided images**: LinkedIn posts, mathematical slides, conference photos, a textbook index, advertisements, Q-variance challenge and sample performance charts. No original datasets or full papers were supplied for most images.
2. **User-supplied handwritten/working text**: SSA recipe, Bellman objective, optimizers, institutional-role aspirations, repo links, firm list and research-prompt procedure.
3. **Verified external starting points** (checked, not audited for predictive merit):
   - [WorldMonitor](https://github.com/koala73/worldmonitor)
   - [Kronos](https://github.com/shiyu-coder/Kronos)
   - [TradingAgents](https://github.com/TauricResearch/TradingAgents)
   - [Microsoft Qlib](https://github.com/microsoft/qlib)
   - [BlackJAX Sampling Book](https://github.com/blackjax-devs/sampling-book)
   - [Q-variance challenge](https://github.com/q-variance/challenge)
   - [Chandra–Feltes–Weber parabolic Anderson work](https://arxiv.org/abs/2402.05544)
   - [Bach–Huiberts simplex smoothed analysis](https://arxiv.org/abs/2504.04197)

## Repository hygiene

- Store large raw datasets **outside Git**; keep manifests, checksums, acquisition scripts and schemas inside Git. Never commit exchange API keys, client data or proprietary data.
- Data partitions: `venue/asset/frequency/year/month`; store UTC timestamps, contract/pair identifiers and provenance.
- Freeze experiment configs and seeds, software versions and split dates.
- Include a plain-language summary next to every code result. Never merge research and production code on an unreviewed path.
- Record whether strategies are feasible on **spot only**, or require **margin, borrow, perpetuals or options**.

## Open problems to solve rather than assume away

1. Do we have real order-book messages and trade prints, or only OHLCV? Hidden liquidity, queue position and maker fills are not identifiable from candles alone.
2. Which assets, venues, fees, spreads and funding constraints actually apply during the intended live trading interval?
3. Are regimes descriptive **at time t** or genuinely predictive of **t+h**?
4. Are all signal calculations streaming/causal (no future-centered filters, revised data or forward-looking extrema)?
5. What incremental edge survives fees, spread, slippage, maker non-fills, adverse selection and market impact?
6. Can experiments beat naive references (buy-and-hold, random entry, sign flip, moving-average and volatility baselines)?
7. Will a single consistent portfolio-and-execution accounting system reproduce results across research notebooks and live operations?

## Navigation and terminology

- **Alpha**: expected return not explained by chosen benchmark/factors, which must exceed implementation costs.
- **Regime**: an operational description/distribution of market conditions, not a deterministic oracle.
- **Inventory**: portfolio holdings and associated market/financing risks; exchange queues are *order-book inventory*, a separate variable.
- **Volatility**: conditional dispersion, measured at a specified frequency and annualization convention.
- **Stress test**: sensitivity to unfavorable data, assumptions and mechanics, not just a longer backtest.
- **All results in this archive are proposed or externally reported until independently reproduced**.

## Screenshot intake crosswalk — complete conversation archive

This provenance table groups the screenshot topics by **upload batch in this conversation**, including duplicates. It is not an assertion that every cropped claim was independently verified.

| Batch | Image topics (in upload order) | Where documented |
|---|---|---|
| 1 | Generalised parabolic Anderson SPDE; quant research culture/institutional criticisms; framework boundary; negative results; cross-disciplinary analogy; existence theorems; optimizer No Free Lunch; order-book diffusion/hidden liquidity; branched rough differential equations; liquidity exhaustion | 01, 02, 03, 04 |
| 2 | ARCH/GARCH families; 6/20/60 whiteboard; Quantreo feature list; stochastic control books; periodic table of ML; ML cheatsheet; neural-network free-energy/spectral post; actuarial index; quant firm promotional tier list; LinkedIn risk-management profile | 01, 02, 03, 04 |
| 3 | Smoothed simplex method; LQG 2025 seminar calendar; “mega forces” macro regime; AI employment exposure; lower real Sharpe projection; changing stock–bond correlation; U.S. exceptionalism; purchasing-power versus volatility risk; public debt/CBO charts; smart-beta fees | 03, 04 |
| 4 | Qlib platform; financial versus physical oil derivatives; graph Laplacian; oil inventory squeeze; Financial Information Theory; Python/C/Rust benchmark; speculative alternative gravity narrative; q-variance challenge; BlackJAX Sampling Book; option market-making SDE | 01, 02, 03, 04 |
| 5 | Queue-depletion screenshot again; path-integral stationary action; Factor Uncertainty Index; Fourier diagram; near-closed-form implied volatility; “seven quant lessons”; graph-network strategy; alpha-potential games; Wasserstein heat gradient flow; five-model Sharpe performance table | 01, 02, 03, 04 |
| 6 | Q-variance duplicate; BlackJAX duplicate; second-order Langevin; market-making SDE duplicate; QF-Lib example backtest; Q-variance duplicate; deterministic/stochastic/dynamic programming; fifteen trading strategies; founder-grant list; satirical quant-firm specialties | 01, 02, 03, 04, 05 |

One screenshot of claims about public/private math and the speculative physics image are intentionally kept separate from validated mathematical results. Repetition within batch 6 does not constitute independent corroboration.




id,area,idea,source_level,priority,status,claim_or_hypothesis,minimal_decisive_test,source_reference
M01,Foundations,SPDE global bounds,PAPER,P3,OPEN_MATH,SPDE assumptions and prior bounds; no generic stability claim,Prove narrow well-posedness or numerical consistency,arxiv.org/abs/2402.05544
M02,Foundations,Rough path signatures,SCREENSHOT,P3,BACKLOG,Irregular multichannel path structure may aid predictions,Compare signature/CDE to lag baseline,ICML 2026 screenshot
M03,Foundations,Feynman stationary action analogy,SCREENSHOT,P3,BACKLOG,Defined path action might provide useful feature,Compare to curvature and smoothing; no quantum inference,social screenshot
M04,Foundations,Graph Laplacian,MATH,P2,SPECIFIED,Asset relationships can be represented as weighted graph,Network features versus correlation baseline,graph physical-analogy screenshot
M05,Foundations,Wasserstein entropy gradient flow,MATH,P2,BACKLOG,Distribution shift signal from Wasserstein distance,Compare to KS/MMD/volatility-change,optimal transport screenshot
M06,Foundations,Layer spectral free-energy idea,SCREENSHOT,P3,BACKLOG,NN layer spectral statistics may reflect generalization,Forward validation versus simple selection criteria,Charles H Martin screenshot
M07,Foundations,Fourier spectral decomposition,MATH,P2,BACKLOG,Seasonal/periodic components may have forward predictability,Causal filtering with surrogate null,Fourier screenshot
M08,Foundations,Negative results and impossibility,SCREENSHOT,P0,SPECIFIED,Archiving invalid models saves research time,Adopt NEGATIVE status; preserve counterexamples,methodology screenshots
M09,Foundations,Cross-field analogy transfer,SCREENSHOT,P3,BACKLOG,Validated mathematical analogies can transfer methods,Explicit mapping assumptions and synthetic tests,methodology screenshots
M10,Foundations,Nonconstructive existence versus computability,MATH,P3,SPECIFIED,Existence alone does not give usable algorithm,Track algorithmic complexity/conditioning,methodology screenshots
S01,States,Close-to-close volatility,MATH,P1,BACKLOG,Baseline conditional risk,Compare to realized variance loss,volatility features screenshot
S02,States,ARCH GARCH EGARCH GJR,MATH,P1,BACKLOG,Conditional variance and asymmetry,OOS likelihood and net risk utility,QFI screenshot
S03,States,Parkinson Rogers-Satchell Yang-Zhang,MATH,P1,BACKLOG,Range-based features may improve volatility forecasts,Compare against close-to-close with same horizon,Quantreo screenshot
S04,States,ADF KPSS ARCH-LM Hurst autocorrelation,MATH,P1,BACKLOG,Regime diagnostics and null assumptions,Rolling ADF/KPSS/vol clustering; future skill,Quantreo screenshot
S05,States,Multi-axis market-state engine,HYPOTHESIS,P1,BACKLOG,Direction vol turbulence liquidity as separate axes,Brier/calibration and future-state score,user research objective
S06,States,Factor uncertainty index,SCREENSHOT,P2,BACKLOG,Factor uncertainty may predict risk,Compare with raw volatility controls,Factor Uncertainty screenshot
S07,States,Entropy mutual information transfer entropy,PAPER/SCREENSHOT,P2,BACKLOG,Nonlinear dependence helps state inference,Forward transition prediction with bias corrections,Financial Information Theory screenshot
S08,States,Dynamic asset correlation network,SCREENSHOT,P2,BACKLOG,Network centrality modifies portfolio risk,Asset-year forward drawdown predictions,network selection screenshot
S09,States,Q-variance,PAPER,P2,BACKLOG,Conditional variance approximates parabola,Reproduce across assets and scales,github.com/q-variance/challenge
S10,States,KAMA market regime,SCREENSHOT,P1,BACKLOG,Adaptive trend regime improves strategy gating,Compare simple MAs/vol classes,Quantreo screenshot
S11,States,Macro inflation debt bonds,SCREENSHOT,P2,BACKLOG,Macro states alter correlation and expected returns,Point-in-time multi-asset regime test,LQG/AllianceBernstein 2025 slides
A01,Alpha,Low-volume drop reversal,HYPOTHESIS,P1,BACKLOG,Thin volume shock reverts more than normal,Net bps for 0.3 0.5 1% shocks,user hypothesis
A02,Alpha,Detrended 2-sigma fade,HYPOTHESIS,P1,BACKLOG,Demeaned residual reverts,Past-only z-score plus signed baseline,user hypothesis
A03,Alpha,Bollinger and EMA fade,HYPOTHESIS,P1,BACKLOG,Deviation from moving center fades,Compare EMA baseline and costs,user hypothesis
A04,Alpha,Moving-average momentum,HYPOTHESIS,P1,BACKLOG,Crossovers forecast continuation,5/15/30 versus 5/20/40 and buy-hold,user hypothesis
A05,Alpha,Jump clustering and postjump return,HYPOTHESIS,P1,BACKLOG,Events predict future sign/tail,Event-study sign/delay controls,user hypothesis
A06,Alpha,US opening windows,HYPOTHESIS,P1,BACKLOG,1-30m US-open effects,Conditional return and execution model,user hypothesis
A07,Alpha,Global local extrema and phases,HYPOTHESIS,P1,BACKLOG,Confirmed structural pivots predict conditional moves,Causal pivot timestamps and benchmark,user hypothesis
A08,Alpha,Breakout and absorption,HYPOTHESIS,P1,BACKLOG,Liquidity absorption and level pushes matter,Book-based event outcomes,liquidity screenshot
A09,Alpha,Pairs cointegration and OU,HYPOTHESIS,P1,BACKLOG,Residual spread reverts,Sealed tests and two-leg costs,user hypothesis
A10,Alpha,SSA spread denoising and noise gate,HYPOTHESIS,P1,BACKLOG,Denoised spread persists more than residual noise,Causal rolling SSA vs raw spread,user supplied derivation
A11,Alpha,Gap filling and spot futures,HYPOTHESIS,P1,BACKLOG,Dislocations converge after execution cost,Basis/funding/latency tests,user notes plus oil screenshot
A12,Alpha,Volatility extreme maker swing,HYPOTHESIS,P1,BACKLOG,Place maker orders around predicted price extremes,Fill and adverse selection cost simulation,user hypothesis
A13,Alpha,Stationary-action-inspired strategy,HYPOTHESIS,P1,BACKLOG,Action-like feature flattening predicts reversion,Feature definition and null signal twins,user hypothesis
A14,Alpha,Mean return and sign counters,HYPOTHESIS,P1,BACKLOG,Simple counters forecast return,Regress conditional returns net cost,user hypothesis
A15,Alpha,Two/three-horizon 6-20-60,SCREENSHOT,P1,BACKLOG,Short indicator relative to longer indicates entry,Confirm exact formula with causal test,whiteboard screenshot
A16,Alpha,Lead lag BTC-to-alts,HYPOTHESIS,P1,BACKLOG,BTC leads alt price moves,Time alignment and latency controls,user research objective
B01,Microstructure,Queue diffusion hitting probability,MATH/SCREENSHOT,P1,BACKLOG,Queue imbalance predicts next quote movement,First passage toy test plus data calibration,queue PDE screenshot
B02,Microstructure,Hidden liquidity identifiability,MATH,P2,OPEN_MATH,One equation cannot identify two hidden queues,Counterexample; add observable restrictions,queue PDE screenshot
B03,Microstructure,Liquidity absorption vs void,HYPOTHESIS,P2,BACKLOG,Aggressive flow versus depth predicts continuation,Order book event study,The Price is a Lie screenshot
B04,Microstructure,Physical inventory squeeze analogy,SCREENSHOT,P2,BACKLOG,Inventory boundaries give nonlinear spread behavior,Fit to oil; only cautiously apply crypto,LQG oil seminar
B05,Microstructure,Futures price discovery,SCREENSHOT,P1,BACKLOG,Futures sometimes lead spot,Cross-venue time-lag and basis analysis,Financial vs Physical Barrels
P01,Portfolio,Mean variance CVaR allocation,MATH,P1,BACKLOG,Constrained diversified portfolio improves risk net,Compare fixed weight inverse vol constrained,portfolio notes
P02,Portfolio,Bellman inventory control,MATH,P2,BACKLOG,Sequential control outperforms greedy trades,MDP with honest simulator,control screenshot and user formula
P03,Portfolio,Option MM PnL decomposition,SCREENSHOT,P2,BACKLOG,Jump carry vol shocks separate risk,Independent PnL reconciliation,option MM screenshot
P04,Portfolio,Maker/taker fill model,HYPOTHESIS,P0,BACKLOG,Execution quality determines net alpha,Realistic queue based fill simulator,venue economics
P05,Portfolio,Graph central-peripheral allocation,HYPOTHESIS,P2,BACKLOG,Network position can improve risk budget,Compare simple beta/risk weighting,network portfolio screenshot
P06,Portfolio,Alpha potential games,SCREENSHOT,P3,BACKLOG,Approx potential game may simplify strategic interaction,Simple simulator with equilibrium baseline,University of Toronto talk
O01,Optimization,No Free Lunch optimizer comparison,MATH,P1,BACKLOG,No universal best on all objective functions,Fair benchmark runs,Peter Cotton screenshot
O02,Optimization,Wind Rose directional sensitivity,USER HYPOTHESIS,P2,BACKLOG,Objective anisotropy identifies stable parameter directions,Define exact method before run,user notes
O03,Optimization,Flood fill stable parameter basins,USER HYPOTHESIS,P2,BACKLOG,Broad parameter regions generalize better,Connected basin stability test,user notes
O04,Optimization,Smoothed simplex,PAPER,P2,BACKLOG,LP simplex has better smoothed than worst-case behavior,Toy LP and analysis of solver choices,arxiv.org/abs/2504.04197
I01,Infrastructure,Qlib modular components,REPO,P0,BACKLOG,Separable data model portfolio execution APIs,Engineering comparison/design audit,github.com/microsoft/qlib
I02,Infrastructure,TradingAgents research roles,REPO,P2,BACKLOG,Multi-agent research review might improve process,Source and data leakage audit,github.com/TauricResearch/TradingAgents
I03,Infrastructure,Kronos sequence model,REPO,P2,BACKLOG,Pretrained market model yields feature uplift,Controlled head-to-head vs GBDT TCN,github.com/shiyu-coder/Kronos
I04,Infrastructure,WorldMonitor macro/news,REPO,P2,BACKLOG,Global event dashboard aids context,Date fidelity and feed/source audit,github.com/koala73/worldmonitor
I05,Infrastructure,BlackJAX Bayesian sampling,REPO,P2,BACKLOG,Posterior samples improve risk calibration,Compare simpler inference methods,github.com/blackjax-devs/sampling-book
I06,Infrastructure,Causal backtest and evaluation report,IMPLEMENT,P0,BACKLOG,One shared cash ledger and reports for every run,Synthetic conservation plus holdout,QF-lib and Qlib screenshots
I07,Infrastructure,LLM research master prompt,USER NOTES,P1,SPECIFIED,Structured six-phase research improves traceability,Use evidence register and independent audit,user supplied master prompt
N01,Nonalpha,Macro instability 2025 LQG seminar,SCREENSHOT,P2,BACKLOG,Macro forces change risk premia and correlations,Rebuild official series with timestamps,LQG 2025 photos
N02,Nonalpha,Actuarial reserving models,SCREENSHOT,P3,BACKLOG,Reservers offer useful uncertainty modeling,Review actuarial context for transfer,textbook index image
N03,Nonalpha,Quant firms watchlist,USER NOTES,P2,SPECIFIED,Target institutions should be compared per role,Verify vacancies roles tech domains,user supplied list
N04,Nonalpha,Grant and fellowship leads,SCREENSHOT,P2,BACKLOG,Some programs may fund research work,Check official terms deadlines and location,grant list screenshot
N05,Nonalpha,LinkedIn professional summary,SCREENSHOT,P2,BACKLOG,Specific positioning helps communicate verified competence,Build quant-tailored evidence and narrative,profile screenshot
N06,Nonalpha,Physics alternative cosmology analogy,SCREENSHOT,P3,BACKLOG,Alternative gravity hypotheses need stand-alone tests,GR/ΛCDM comparison outside trading repo,physics meme screenshot
N07,Nonalpha,External Sharpe 2.5-3.0 model screenshot,SCREENSHOT,P3,BACKLOG,Attractive reported backtest not independently verified,Find original model/data or keep anecdotal,performance table image



## DATA IN

### IN

### OUT

---


## DATA CLEAN

### IN

### OUT

asset data

features
| feature_id | feature_name | description | how | 
|---|---|---| ---|
| 1 | Chronological_timestamp | this will be the baseline chronological clock | a |
| 2 | Event_timestamp | this will count the number of events | a |
| 3 | Open | The opening price of that timestamp | a |
| 4 | High | The highest price of that timestamp | a |
| 5 | Low | The lowest price of that timestamp | a |
| 6 | Close | The close price of that timestamp | a |
| 7 | Volume | The volume traded at that timestamp | a |
| 8 | Open_diff | (O(t) - O(t-1))/O(t-1) | a |
| 9 | High_diff | (H(t) - H(t-1))/H(t-1) | a |
| 10 | Low_diff | (L(t) - L(t-1))/L(t-1) | a |
| 11 | Close_diff | (C(t) - C(t-1))/C(t-1) | a |
| 12 | Volume_diff | (V(t) - V(t-1))/V(t-1) | a |
| 13 | Open_close_diff | close(t) - open(t) | a |
| 14 | Close_close_diff | C(t) - C(t-1) | a |
| 15 | ocd_ind | sign(close(t) - open(t)) | a |
| 16 | ccd_ind | sign(C(t) - C(t-1)) | a |
| 17 | High_low | H(t) - L(T) | a |
| 18 | Open_close | C(t)-O(t) | a |
| 19 | High_close | H(t) - C(t) | a |
| 20 | Close_low | C(t) - L(t) | a |
| 21 | HL_diff | (HL(t) - HL(t-1))/HL(t-1) | a |
| 22 | OC_diff | (OC(t) - OC(t-1))/OC(t-1) | a |
| 23 | HC_diff | (HC(t) - HC(t-1))/HC(t-1) | a |
| 24 | CL_diff | (CL(t) - CL(t-1))/CL(t-1) | a |
| 25 | Open_vol | The opening price volatility | a |
| 26 | High_vol | The highest price volatility | a |
| 27 | Low_vol | The lowest price volatility | a |
| 28 | Close_vol | The close price volatility | a |
| 29 | Volume_vol | The volume traded volatility | a |
| 30 | High_low_vol | H(t) - L(T) volatility| a |
| 31 | Open_close_vol | C(t)-O(t) volatility | a |
| 32 | High_close_vol | H(t) - C(t) volatility| a |
| 33 | Close_low_vol | C(t) - L(t) volatility | a |
| 34 | 3step_ind | ccd_ind on 3 steps | a |
| 35 | 5step_ind | ccd_ind on 5 steps  | a |
| 36 | 7step_ind| ccd_ind on 7 steps | a |
| 37 | 10step_ind | ccd_ind on 10 steps | a |

market data


---


## MARKET STATES

### IN


### transformations





### OUT

---


## REGIME DETECTION

### IN

### OUT

---


## ALPHA MATCH

### IN

### OUT

---


## ORDER MANAGEMENT

### IN

### OUT

---


## EXECUTION ENGINE

### IN

### OUT

---






how to proceed: quants are first and foremost pessimistic and lean of the objective guide that is the maths. The maths is riddled with assumptions - identify them.
be curious always, and protect yourself against becomign dogmatic, stare into the abyss and the abyss stares back. pessimism is a guide not a personality trait. go too deep and youll become too distrusting.

too dstrusting is itself a strategy it drives one to close themselves off completely.

optimise portfolio allocation like citadel portfolio managers
engineer quantitative trading strategies like citadel senior analysts
stress test strategies against historical data like two sigma researchers
architect risk management systems like bridgewater associates managers
hunt for exploitable patterns like renaissance technologies quants
run technical analysis like goldman sachs vp level strategists
run fundamental analysis like
break down facktor investing like AQR Capital management researchers
macro indicators like bridgewater associates 
build concentrated position thesis like pershing square analysts
design option strategies like DE SHAW options strategists.

treat the spread as a time series made of structured components plus transient noise. SSA embeds the spread into a trajectory matrix, decompose it into singular...

Trajectory matrix, X = [s1, s2, ..., sK, // s2, s3, ... sK+1 // s3, s4, ... // // // sL, sL+1, ... sT], K=T-L+1
Singular decomposition X = SUM(1, r) sigma_j, u_j v_j^T
signal-like reconstruction X_sig = SUM(j in S) sigma_j, v_j v_j^T
denoised spread s~t = DiagonalAverage(X_sig)
noise component n_t = s_t - s~t
entry signal z_t = (s~t - Mean(s~_(t-W:t-1)))/std(s~_(t-W:t-1))
trade gate abs(z_t) > tau and abs(n_t) < eta implying spread move is persistent enough to trade
exit rule abs(z_t) <= epsilon or abs(n_t) up implying close/reduce to avoid noise-driven exposure


diffusion limit(large rates)


rentec, tgs, xtx markets are at the top

hrt, radix, citadel, headlands, quadrature, pdt partners, de shaw, jump, citadel, jane street,

two sigma, imc, voleon group, g research, xanthum, drw, tower, millennium, point72, optiver, five rings, SIG

qube rt, virtu, squarepoint, ansatz, aquatic, vatic labs, arrowstreet, marshall w. engr. gate, old mission, gsa capital, schonfeld,

aqr, akuna, maven securities, ctc, voloridge, quantlab, man group, cfm, exoduspoint, verition, balyasny, worldquant, flow traders

belvedere, transmarket, gelber group, valkyrie, wolverine, peak6, scientech, group one, xr trading, dv trading, teza, trexquant


there truly is no free lunch in optimization.
Optimiser
|Optimiser|Rosenbrock(smooth valley)| RASTRIGIN(multimodal)|ACKLEY(FLAT+BUMPY)|LENIS(RUGGED NEEDLE)| TETRIS(NOISY) PLINKO(NOISY) CREATURE(EMERGENT) GENETICART(HIGH DIM) ANTENNA(MULTIMODAL) EBOLA(CONTROL) ROBOTARM(CONSTRAINED) BRACHISTO(SMOOTH) ROCKET(CONTROL) BATTERY(ARBITRAGE)
|---|---|---|---|---|
|PRIMA_BOBYOA|   |   |   |   |
|Differential Evolution|   |   |   |   |
|Particle Swarm|   |   |   |   |
|CMA-ES|   |   |   |   |
|Harmony Search|   |   |   |   |
|Random Search|   |   |   |   |
|Genetic Algorithm|   |   |   |   |
|Nelder-Mead|   |   |   |   |
|Powell|   |   |   |   |
|Simulated Annealling|   |   |   |   |
|Evolution Strategy|   |   |   |   |

## mean reversion


## drift follow

## gap filling

## volatility/turbulence

## Breakout



## Master prompt
the output quality comes from the order of operations, not from one clever prompt. Six phases, each one feeding the next.

1. plan firs, search second. split the topic into four to eight strands that do not overlap and together cover the whole question. Good decomposition is the single largest leve on the final quality.
2. research in parallel, with citation discipline. One worker per strand, each recording the same structured fields for every source, and keeping anything it could not open in a separate unverified list.
3. force the shape of a field. Turn raw findings into consensus, disagreements, common ground, limitations, gaps and breakthroughs. This is the step that makes a review useful rather than a pile of summaries.
4. turn the synthesis into data.
5. verify independently.
6. deliver two forms.

'ROLE
you are a senior quant research lead. produce a rigorous, citation accurate review of the topic below,
and deliver two things: an interaction dashboard and a plain language article with a quantitative lens. Optimise for correctness and decision usefulness, not length.

BRIEF
TOPIC: {{the research question, as specific as you can make it}}
AUDIENCE: {{who reads this and what they decide, e.g. a quant PM with a maths background}}
TIME WINDOW: {{e.g. the last five years, plus the foundational work before it}}
QUANT LENS: {{the mathematical angle to foreground, e.g. stochastic models, option pricing, econometrics, optimisation}}
DEPTH: {{fast scan, standard, exhaustive}}

PHASE 1, PLAN
break the topic into four to eight strands that do not overlap and together cover the whole question.


Distinguish price, displayed size, spread, depth, and the venue timestamp.

Compare the reference price with the actual fills, including any consumption of multiple price levels.

Track whether it rests, becomes marketable, partially fills, or expires. Being at the best price and being first in queue are different conditions.

Measure when the original order stops being executable and whether queue position changes.

Match every fill with its position change, cash flow, fee, and subsequent mark.

Historical replay tests repeatable hypotheses. A demo or paper account tests order interfaces and state transitions. Each uses a different approximation to live fills.



# 01 — Mathematical Foundations, Model Assumptions & Research Method

> **Purpose:** capture the mathematics referenced across the screenshots, what each theory actually guarantees, what it does *not* guarantee, and how it might lead to falsifiable research in finance, market microstructure, learning or physics.

**Related files:** [Market states and microstructure](02_MARKET_STATES_MICROSTRUCTURE_AND_STRATEGY_RESEARCH.md) · [Portfolio/control/validation](03_PORTFOLIO_CONTROL_EXECUTION_OPTIMISATION_AND_VALIDATION.md) · [Experiment register](05_RESEARCH_REGISTER_ROADMAP_AND_MASTER_PROMPT.md)

## 1. Scientific working philosophy

### Skepticism without paralysis

User's original formulation, edited for clarity: quantitative researchers should be pessimistic about unsupported claims, guided by mathematical reasoning, and aware that mathematics itself is riddled with assumptions. Identify those assumptions. Stay curious. Avoid dogmatism. Too much distrust can cause a person to shut out learning, collaboration, and useful contradictory evidence. Pessimism is a *guide to method*, not a personality trait.

A practical workflow:

1. Express the claim unambiguously: what variables, horizon, units, state and trade action?
2. Write assumptions that make the derivation meaningful. Which assumptions are observable or testable?
3. Derive mathematical consequences, including limiting and pathological cases.
4. Separate a model that fits historical observations from a useful causal or probabilistic model.
5. Construct the cheapest decisive counterexample and null benchmark.
6. Test on discovery data; freeze design; confirm on unseen data.
7. Report negative findings with the same care as positive findings.
8. Revise beliefs instead of defending prior work.

### Research claims must be separated

- **Mathematical theorem:** an implication of hypotheses; not automatically a description of real markets.
- **Statistical pattern:** an observable regularity with uncertainty; not necessarily causal or stationary.
- **Economic mechanism:** a proposed causal explanation; not necessarily profitable.
- **Trading rule:** a policy that can be executed after constraints and costs; not necessarily profitable even if predictive.
- **Validated strategy:** positive, robust net economic performance on leakage-controlled independent data; still may decay live.

### Limits and negative results

Negative results worth archiving: proofs of non-identifiability; structural impossibility theorems; signals fully explained by spread/costs; models that only work after future data has leaked; performance limited to one date/asset or narrow parameter value; cases where higher model complexity does not improve a simple baseline.

The images argue research incentives may undervalue negative findings, cross-disciplinary analogy and non-constructive existence proofs. These are **methodological prompts, not evidence for claims that private institutions possess undisclosed decades-ahead mathematics**.

## 2. Basic stochastic process notation

For an Itô diffusion,

$$
 dX_t=b(t,X_t)\,dt+\sigma(t,X_t)\,dW_t,
$$

where drift describes conditional mean infinitesimal change and diffusion describes stochastic variation under an assumed probability model. With jumps, introduce a compensated or ordinary jump measure depending on the decomposition desired. For market prices, specify measurement noise, discreteness, stops, time changes, volatility and whether state is observed/latent.

Distinguish:
- discrete bar returns versus instantaneous continuous-time returns;
- realized historical variance versus conditional forecast variance;
- predictable drift versus observed finite-sample trend;
- risk-neutral probabilities used for pricing versus physical probabilities used for trading;
- existence, uniqueness and numerical stability versus statistical identification and calibration.

### Fundamental existence and identifiability questions

1. Does a solution exist and is it unique under the stated coefficients/noise?
2. Are moments finite and does the solution explode?
3. Is the discretization convergent at the desired sampling rate?
4. Can parameters be identified from available data?
5. Are estimated parameters stable across assets, years and regimes?
6. Does inference have sufficient effective observations after serial dependence?

## 3. Parabolic Anderson SPDE and regularity structures [PAPER]

**Reference:** Ajay Chandra, Guilherme de Lima Feltes and Hendrik Weber, *A priori bounds for 2-d generalised Parabolic Anderson Model* / published version *A priori bounds for the generalised parabolic Anderson model*, [arXiv:2402.05544](https://arxiv.org/abs/2402.05544), published in *Communications on Pure and Applied Mathematics* (2026).

Representative SPDE:

$$
(\partial_t-\Delta)u=\sigma(u)\xi.
$$

Here `u` is a stochastic field, `Δ` a spatial Laplacian, `σ` a state-dependent coefficient, and `ξ` an irregular driving distribution (not an ordinary smooth function). Classical multiplication may be ill-defined. Regularity structures lift such objects into a mathematically controlled setting.

The work establishes a priori estimates implying **non-explosion and polynomial-in-time growth** and global well-posedness for the specified 2-dimensional generalised parabolic Anderson model on a torus under its regularity/lifting assumptions, with other SPDE applications. **It does not prove that any proposed rough-volatility or infinite-factor financial model is stable.**

**Research questions:** If using an SPDE for option surfaces, stochastic volatility fields or latent factor curves, specify space/time domain, noise distribution, functional space, boundary conditions and relevant existence/uniqueness bounds *before* trusting large-scale simulation.

## 4. Rough path theory, path signatures, neural differential equations

### Why paths matter

Order flow, returns, volume, volatility and liquidity are observed as paths. A path's ordered geometry may encode information lost in averages, histograms, correlation coefficients and even sets of fixed lags.

A controlled differential equation is conceptually

$$
 dY_t=V(Y_t)\,dX_t.
$$

When `X` is too irregular for classical Riemann–Stieltjes integration, **rough path theory** adds iterated-integral information that can define a solution under suitable assumptions.

A path signature begins

$$
S(X)_{s,t}=\left(1,\int_s^t dX,\int_{s<u_1<u_2<t} dX_{u_1}\otimes dX_{u_2},\ldots\right).
$$

- Higher-order terms capture interactions and ordering among channels.
- Requires careful treatment of normalization, truncation order and computation cost.
- Not automatically predictive; sometimes ordinary lag features are equally good.

### Branched neural rough differential equations (B-NRDEs) [SCREENSHOT]

The ICML 2026 social post depicts a log-ODE solver for a branched rough differential equation: lift input control to a branched rough path, take log-signature in an appropriate Hopf algebra, combine vector fields, integrate a local ODE to update latent state.

A pictured expression (notation adapted) is

$$
L_{s,t}=\sum_{p\in\mathcal B^{\mathrm{prim}}_{\mathcal H}}\langle p,\lambda_{s,t}\rangle F_{\mathcal W}(p).
$$

**Candidate experiment:** identical input features and causal splits for (a) linear regularized model, (b) boosted trees, (c) TCN/LSTM, (d) neural CDE/RDE or signatures. Compare predictiveness *after* transaction costs, not just training loss.

**Correction:** neural ODEs and rough paths are related but not “the same object”; a neural ODE normally uses regular time dynamics and a rough differential equation handles a richer irregular driver.

## 5. Feynman path integrals and stationary action

The screenshot describes a quantum transition amplitude

$$
\mathcal A(B\leftarrow A)=\int_{q(A)=A}^{q(B)=B}\mathcal Dq\,e^{iS[q]/\hbar}.
$$

Paths contribute complex phases according to the action. Near stationary-action trajectories, nearby phases can interfere constructively; away from stationary action, highly oscillatory contributions may cancel in suitable approximations. Observable probability is related to the squared modulus of an appropriate amplitude.

**Important:** this is quantum-mechanical theory, not evidence that prices obey the Feynman path integral or follow a mechanically optimal trajectory. A financial “action” requires an explicit definition of state, units, constraints, physical/statistical interpretation and an independent empirical prediction.

**Candidate research (exploratory only):** define a functional for a financial path, e.g. penalizing acceleration, variance, deviation from some price/volume path, or execution cost; compare its minima and residual with simpler smoothing/optimal-control baselines. Avoid imposing future endpoints when using it to trade.

## 6. Fourier, spectral and periodic-signal analysis

For an integrable signal, the Fourier transform decomposes frequency content:

$$
\hat x(\omega)=\int x(t)e^{-i\omega t}\,dt.
$$

Possible market uses: intraday seasonality, volume cycles, oscillatory mean-reversion, spectral coherence, cross-spectral lead–lag, filtering, detection of changing dominant periods and non-periodic noise.

**Do not infer a stable tradable cycle from a large periodogram peak alone.** Financial series are nonstationary and heteroskedastic; spectral leakage, aliasing, multiple testing and sample-window choice are central risks.

Procedure: transform log returns or defensibly detrended level, compare with surrogate series preserving volatility clustering, use rolling or multi-taper estimates, avoid centered/zero-phase filters in live simulations, verify forward predictability.

Additional candidate methods: STFT, wavelets, Hilbert transforms, SSA, autocorrelation, seasonal regressions and spectral entropy. Each has trade-offs in localization and causality.

## 7. Stationarity, persistence and structural features

- **ADF test:** null of a unit root, conditional on regression lag/deterministic terms; rejection is not proof of all kinds of stationarity.
- **KPSS:** null of a selected form of stationarity; pair with ADF with care.
- **Hurst exponent:** a scaling statistic whose estimate is sensitive to method and nonstationarity. `H<0.5` is not sufficient proof of profitable mean reversion.
- **Autocorrelation:** linear temporal dependence; robust inference needed under heteroskedasticity and overlapping returns.
- **ARCH LM test:** tests for autoregressive conditional heteroskedasticity in residuals.
- **Skewness, excess kurtosis:** marginal distribution shape, sensitive to outliers and finite samples.

Price levels, log prices, returns, spread residuals and volume are different mathematical objects. Test each separately. Detrending with the full sample uses future information and cannot be used directly as a causal trading feature.

## 8. Graphs, diffusion and the graph Laplacian [MATH]

Given a symmetric nonnegative weighted adjacency matrix `A` and diagonal degree matrix `D` with `D_ii=Σ_j A_ij`, the graph Laplacian is

$$
L=D-A,\qquad (Lf)_i=\sum_j A_{ij}(f_i-f_j).
$$

Masses connected by springs give a mechanical picture: restoring force `-Lf` pulls adjacent displacements toward one another. Graph heat dynamics are

$$
\frac{df}{dt}=-Lf,\qquad f(t)=e^{-tL}f(0).
$$

For positive symmetric weights, `f^T L f = (1/2)Σ_ij A_ij(f_i-f_j)^2 ≥0`. A real financial graph may be directed, signed or time-varying, requiring alternate Laplacians and stability checks.

**Market applications:** asset graph from correlations, partial correlations, normalized mutual information, lead–lag causality candidates or actual liquidity connections; spectral gaps/community structure; diffusion of cross-asset shocks; central vs peripheral allocations; topological change-point features. Raw correlation is not causal transmission.

## 9. Information theory for market regimes

**Paper seen in screenshots:** Miquel Noguer i Alonso, *Financial Information Theory* (dated Nov 20, 2025). The screenshot claims applications to regime detection, efficiency diagnostics, entropy-adjusted VaR, diversification and S&P 500 data from 2000–2025. Treat comparative performance claims as [SCREENSHOT] until independently reproduced.

Entropy:

$$
H(X)=-\sum_x p(x)\log p(x).
$$

KL divergence (not symmetric):

$$
D_{KL}(P\Vert Q)=\sum_x p(x)\log\frac{p(x)}{q(x)}.
$$

Mutual information:

$$
I(X;Y)=\sum_{x,y}p(x,y)\log\frac{p(x,y)}{p(x)p(y)}.
$$

Transfer entropy (schematic directional conditional MI):

$$
TE_{X\to Y}=I(Y_{t+1};X_t^{(k)}\mid Y_t^{(l)}).
$$

- **MI** detects nonlinear dependence, not causal direction.
- **Normalized MI** is definition-dependent: state your normalization and estimator.
- **Transfer entropy** is directional predictive dependence conditional on chosen history, not evidence of causality unless assumptions exclude confounding.
- Discretization, kernel/binning, nearest-neighbour estimation, lookback and bias corrections matter especially for high-frequency data.

**Proposed experiments:** crypto return entropies across horizons; MI/conditional MI among BTC, ETH and alts; transfer entropy and price response; rolling KL/Jensen–Shannon divergence to a historic regime distribution; incremental forecasting gain after volume, trend and volatility controls.

## 10. Wasserstein optimal transport, entropy gradient flow

Wasserstein-2 distance for probability measures `μ,ν` with finite second moments:

$$
W_2^2(\mu,\nu)=\inf_{\pi\in\Pi(\mu,\nu)}\int\|x-y\|^2\,d\pi(x,y).
$$

Entropy functional (relative to an appropriate reference measure) is

$$
\mathcal F[\rho]=\int\rho\log\rho\,dx.
$$

Under suitable conditions, **gradient flow** of entropy in Wasserstein space produces the heat equation

$$
\partial_t\rho=\Delta\rho.
$$

This is a deep mathematical link between transport, diffusion, optimization and entropy, not evidence of stationary asset prices.

**Experiments:** distance between rolling return/volume factor distributions and a reference; optimal transport for regime transition diagnostics; compare with simpler KS, energy distance, Cramér–von Mises, covariance shifts and MMD. Use identical estimation windows, sample sizes and backtest splits.

## 11. Langevin dynamics, posterior sampling, stochastic gradients

The second-order/underdamped Langevin SDE shown is

$$
\begin{cases}
 dX_t=V_t\,dt,\\
 dV_t=-\gamma V_t\,dt-\nabla U(X_t)\,dt+\sqrt{2\gamma/\beta}\,dW_t.
\end{cases}
$$

Velocity can help explore correlated targets; friction, mass matrices, temperature, step size, discretization bias and multimodality determine behavior. A sketch can show trajectories, but does not establish mixing correctness.

The screenshot's **BlackJAX Sampling Book** lists: contour stochastic-gradient Langevin dynamics, cyclical SGLD, Pathfinder, periodic orbital MCMC, tempered sequential Monte Carlo, inner-kernel tuning for SMC, comparisons of SMC and persistent sampling, microcanonical Langevin Monte Carlo, analysis of MCLMC runs, change of variables in HMC, elliptical slice sampling for Gaussian regression and Bayesian regression with latent Gaussian sampling.

Canonical resource: [blackjax-devs/sampling-book](https://github.com/blackjax-devs/sampling-book).

**Applications:** Bayesian volatility/state model parameter posterior, posterior predictive uncertainty, robust portfolio weights integrating posterior uncertainty, change-point models. Distinguish calibrated posterior uncertainty from sampling algorithm numerical error. Run convergence diagnostics, multiple chains, effective sample size, R-hat, predictive checks.

## 12. Neural network weight spectra and statistical mechanics

The screenshot attributed to Charles H. Martin proposes layer-quality metrics through a derivative of a generating/free-energy-like quantity and a Harish-Chandra–Itzykson–Zuber integral. Exact paper metadata and interpretation are **not independently verified here**; avoid overinterpreting the cropped equation.

Useful general questions: whether Hessian/weight singular-value spectra, stable rank, heavy-tail exponents or spectral norms predict generalization beyond in-sample loss. Compare to sharpness-aware and simple validation-based methods, controlling for architecture and layer scale.

**Avoid:** asserting a direct analogy between statistical-mechanical phase transitions and observed market regime transitions without deriving observables and falsifiable predictions.

## 13. Existence proofs, construction, and cross-field analogy

- Brouwer fixed-point theorem, Nash embedding and similar results establish existence under mathematical hypotheses; they do **not** guarantee efficient computation or usable finite-data estimators.
- Non-constructive results can motivate approximate numerical algorithms, but complexity, conditioning and practical constraints decide usability.
- Analogy map: rough paths ↔ irregular financial signals; first-passage theory ↔ queue depletion; statistical mechanics ↔ interacting agents; control theory ↔ inventory/portfolio; filters ↔ hidden state; graph theory ↔ asset networks; optimal transport ↔ distribution shifts.
- Be careful with historical anecdotes (e.g. “Einstein used geometry already available for 180 years”). Geometry predating general relativity is true in broad outline, but the slide's precise time-span is not itself a validated historical claim.

### General framework boundaries

Black–Scholes assumes a particular market model. Smile/skew findings motivate stochastic volatility, local volatility and jump extensions. Rough volatility is a further modeling family; none is an all-purpose replacement. State **which** observed feature or pricing objective each model addresses and compare fit versus implementation burden.

## 14. Alternative gravity and cosmology materials [SEPARATE / SPECULATIVE]

A screenshot contrasted Pythagoras, Newton, Lagrange, Einstein, Noether and an alternative “WaveCode” description of structured space and conserved tension. Treat purported contradictions such as “GR breaks global symmetries,” “energy is not conserved,” or “string theory is necessary” as **simplified or contested claims**, not established physics.

Technical distinction: in general relativity local covariant conservation `∇_μ T^{μν}=0` holds, but a global scalar energy can fail to be canonically defined in generic spacetimes lacking time-translation symmetry. The issue does not refute GR. Noether's theorem connects continuous symmetries to conserved currents in systems with the relevant action symmetries.

Keep any alternative cosmic-expansion/dark-matter hypothesis in a *separate scientific repository* with explicit equations, conserved observables, predictions against ΛCDM/GR and datasets. Do not contaminate the financial backtest with metaphorical physics.

## 15. Research protocol in one page

**For every proposition**: `ID | Question | mechanism | assumption list | math | observable data | controls | test | predicted sign/effect size | null | confirmatory split | result | limitations | status | next test`.

**For every data transform**: provide code, timestamps, estimator definition, window length, boundary handling, scaling, NaN policy, look-ahead audit.

**For every numerical model**: theory checks, synthetic tests with known ground truth, calibration uncertainty, repeatability and failure modes.

**For every strategy**: explicit signal/entry/exit/position/fees/slippage/latency/fill rules; net P&L; multiple comparisons correction; out-of-sample holdout; stress; trade/no-trade baseline; negative result archive.


# 02 — Market States, Microstructure, Signal Processing & Alpha Hypotheses

> **Goal:** turn the images' quantitative insights and the user's ideas into separately testable modules: state inference, volatility, order-book behavior, spread/structure analysis and strategies. Nothing here is a verified profitable strategy.

## 1. Research universe and data specification

### Intended universe

- **Crypto spot**: core BTC/ETH plus liquid alts; start with 5–11 verified symbols, expand toward 20–30+ once liquidity and data correctness are established. One-minute OHLCV data are a useful research base; they cannot reconstruct full intrabar queue states.
- **Optional futures/perpetuals**: mark price, index, futures price, basis, funding, open interest, liquidation events and matched timestamps.
- **Cross-venue price discovery**: Binance spot/futures versus execution venue (e.g. Revolut X); check quote conventions, genuine latency, venue access and trading feasibility.
- **Market microstructure**: best bid/ask, depth ladder, trades with aggressor flags (if available), additions/cancellations, book messages, trade IDs, sequence counters and snapshots.
- **Macro/exogenous**: FX, gold, rate curves, treasury yields, equity indices, credit proxies, US opening sessions, news/surprise information with point-in-time release timestamps.
- **Physical-market analogy**: oil storage capacity utilization, inventory, futures term structure, convenience yield, contango/backwardation. Do not treat these as identical to exchange crypto order-book depth.

### Data contract

```yaml
asset: BTCUSDT
venue: example_venue
frequency: 1m
timezone: UTC
bar_timestamp_rule: end_exclusive
fields: [open, high, low, close, volume]
additional_fields: [quote_volume, n_trades, taker_volume]
record_quality: [is_missing, is_stale, is_duplicate, is_outlier]
corporate_actions_or_contract_changes: null
availability_time: explicit
raw_source_checksum: required
```

Research must distinguish transaction time, event time, data receipt time and first time usable by a real strategy. Backtesting on data published only later introduces look-ahead even if file rows are chronological.

## 2. State model: multiple axes, not one label

An actionable market description can be a **joint or factorized posterior** of distinct axes rather than one label:

| Axis | States / continuous metrics | Observables |
|---|---|---|
| Direction | up, down, flat, undecided | slopes, trend t-stat, directional persistence, returns |
| Volatility | low, medium, high; forecast distribution | EWMA, GARCH, realized/range variance, volatility of volatility |
| Mean reversion | fast/slow/absent; half-life | residual autocorrelation, AR coefficients, Ornstein–Uhlenbeck fit |
| Turbulence | calm, discontinuous, jump clustering | standardized jumps, cross-asset covariance breaks, tail risk |
| Liquidity | deep/shallow, balanced/imbalanced | spreads, depth, queue depletion, market impact, replenishment |
| Breadth | broad/narrow participation | fraction of assets rising, above MAs, volume diffusion |
| Cross-asset network | concentrated, fragmented, synchronized | graph centralization, clustering, spectral gaps, correlation shifts |
| Macro | growth/inflation/liquidity/policy conditions | publication-timestamped data and derivatives responses |
| Market structure phase | candidate phase 0–4 | ATH, global/local extrema, range, breakout/retracement logic |

### Proposed output schema

```json
{
  "as_of_utc": "YYYY-MM-DDTHH:MM:SSZ",
  "symbol": "BTCUSDT",
  "direction": {"label": "undecided", "probs": {"up": 0.35, "down": 0.31, "flat": 0.34}},
  "volatility": {"label": "medium", "probs": {"low": 0.20, "medium": 0.55, "high": 0.25}},
  "liquidity": {"label": "unknown", "confidence": null},
  "mean_reversion": {"strength": null, "half_life_bars": null},
  "jump_intensity": null,
  "breadth": null,
  "likely_next_state": null,
  "forecast_horizon_bars": 10,
  "model_version": "example",
  "diagnostics": {"data_coverage": null, "calibration_version": null}
}
```

The numerical probabilities above are **schema placeholders, not predictions**. A retrospective state label must never be reported as a calibrated forecast. Multi-axis probabilities need not multiply independently; estimate dependencies or report marginals honestly.

### Suggested inference ladder

1. Transparent deterministic baseline: rolling trend/volatility and market breadth.
2. Filtered probabilistic model: HMM/regime-switching models with likelihood and persistence.
3. Dynamic state-space or Bayesian filtering: separate latent market state, observation noise and transition uncertainty.
4. Sequence model: boosted trees, TCN/RNN, transformer, contrastive or rough-path representation if incremental skill is demonstrated.
5. Explicit calibration: state probabilities forecast *future* labeled outcomes, assessed with log loss, Brier score, reliability diagrams and transition timing.

## 3. Feature library (non-exhaustive but implementation-ready)

### Price / distribution

- Log returns `r_t=log(C_t/C_(t-1))`, cumulative log return and rolling aggregation.
- Close/open range, high/low range, body/wicks, candle fill, close location within range.
- Skewness, kurtosis, empirical tails, VaR/CVaR, tail exceedances and drawdown histories.
- Rolling linear slope, t-statistic, acceleration/second difference, cumulative slope from anchor, EMA/SMA/KAMA, moving-average spread.
- All-time high, latest confirmed global min/max and local extrema **detected causally**, not using future-centered peak detection.
- Mean-return features at 1–3 specified horizons; simple positive/negative bar counters.

### Trend and reversion

- AR(1) return autocorrelation, volatility-adjusted momentum, trend slope, directional consistency.
- Rolling/expanding Hurst exponent with known finite-sample issues.
- OU half-life for a **stationary residual or spread**, not arbitrary trending prices.
- ADF, KPSS, ARCH LM and change-point probabilities.
- Detrended log price using a **past-only** fit. A regression of all observations from 0 to final `T` cannot be used to generate a past trading signal without leakage.
- Bollinger bands/standard deviation distances, residual z-scores, 0-tangent/flattening of slope and action-like features (research hypotheses, not established finance laws).

### Volume and microstructure

- Volume mean-reversion, surprise = observed/forecast volume, volume imbalance, trade count, acceleration.
- Signed order flow, order-flow imbalance, depth imbalance, replenishment, cancellations, spread, microprice, realized spread, impact and resiliency.
- Cross-venue differences and futures lead/lag after synchronization.
- Time-of-day: session opens, US opening 1–30 minute windows and liquidity cycles (validate conditional probabilities, not just average returns).
- Jump amplitude and jump clustering using robust jump definitions; avoid creating jumps merely by rounding timestamps.

### Volatility and distributional uncertainty

- Close-to-close standard deviation, EWMA variance, range-based Parkinson, Rogers–Satchell, Yang–Zhang.
- ARCH(q), GARCH(1,1), EGARCH, GJR-GARCH; Student-t innovations if appropriate.
- Realized variance from high-frequency returns, volatility-of-volatility, vol term structure, forecast dispersion.
- Spectral entropy, return entropy, MI and conditional MI, transfer entropy, Wasserstein distance between rolling distributions, factor uncertainty.

### Cross-asset/network

- Rolling pairwise or partial correlation; rolling eigenvectors/eigenvalues; covariance shrinkage and common factor loading stability.
- Centrality: eigenvector, degree, closeness, betweenness, PageRank, Katz; k-core and eccentricity.
- Global: clustering, modularity, assortativity, centralization, path length, density, connected components, network similarity over time.
- Signed correlations cannot be naively treated as positive distances or spring stiffness; choose appropriate weight transformations and verify positive semidefiniteness where needed.

## 4. Volatility models and Q-variance

Conditional return model: `r_t=μ_t+σ_t z_t`, innovations with specified distribution.

| Model | Equation / mechanism | What it tests |
|---|---|---|
| ARCH(q) | `σ²_t=ω+Σ_i α_i ε²_(t-i)` | Lagged squared shocks |
| GARCH(1,1) | `σ²_t=ω+αε²_(t-1)+βσ²_(t-1)` | Persistence / clustering |
| EGARCH | Model `log σ²_t` plus signed standardized shock | Asymmetric conditional volatility |
| GJR-GARCH | Add `γ ε²_(t-1) 1{ε_(t-1)<0}` | Negative-shock asymmetry |
| EWMA | `σ²_t=λσ²_(t-1)+(1-λ)r²_(t-1)` | Simple adaptive baseline |
| Stochastic volatility | Latent stochastic variance process | Inference plus variance-of-variance |

**Factor uncertainty index** screenshot: EWMA `λ=0.85`, GARCH(1,1), RV12 and stochastic-volatility estimators show historical time series with common spikes around major turbulence. The chart alone does not establish predictive factor-return power. A proposed factor uncertainty metric should be compared with VIX-like proxies, realized vol and factor covariance instability under predictive cross-validation.

### Q-variance / David Orrell challenge [PAPER / HYPOTHESIS]

Canonical challenge: [github.com/q-variance/challenge](https://github.com/q-variance/challenge). The precise published **empirical fitting relation** described there is

$$
\sigma^2(z)=\sigma_0^2+\frac{(z-z_0)^2}{2},\quad z=\frac{x}{\sqrt T},
$$

where `x` is drift-adjusted log price change for interval `T`, and `z_0` allows asymmetry. Distinguish observed/expected variance **conditioned on period return** from instantaneous conditional volatility in a standard GARCH forecasting model. The competition asks for a continuous-time process reproducing the relation with at most three free parameters; reproducing the plot on one dataset is not enough.

**Research plan:** estimate dependence across coins, stocks/FX if licensed, weekly versus minute-to-daily scales; bootstrap bands; check sampling/selection bias; compare diffusion, jump, stochastic-vol, regime mixtures and known bridge-conditioning effects; use fresh out-of-sample data. A nice parabola is not itself a trading edge.

## 5. Multi-horizon crossing / structural state

A photographed whiteboard appears to use signals at approximate horizons **6, 20 and 60**:

$$
\text{Buy if }g_6<g_{20}\ \&\ g_6<g_{60},\quad
\text{Sell if }g_6>g_{20}\ \&\ g_6>g_{60}.
$$

Exact variable/units are not recoverable from the image. Test on different defined inputs: MA value, detrended residual, slope, momentum and volatility; do not silently label this trend-following. Add exit rules, stops and a flat zone. Include reversed signals and random-entry twins.

### Structural market phases (candidate)

- Phase 0: range formation or undecided after break.
- Phase 1: increasing highs/confirming trend.
- Phase 2: pullback or consolidation.
- Phase 3: lower low/failed breakout or trend exhaustion.
- Phase 4: recovery/new confirmed pivot.

This numbering is a proposed working taxonomy, not an established scientific standard. **Extrema only become actionable when confirmed by available past bars**. Separate discovery description from causal classification.

## 6. Market microstructure: queue diffusion and first-passage probability

Screenshot formulation begins with high arrival rates approximated via a functional CLT:

$$
 N_t\approx \lambda t+\sqrt{\lambda}W_t
$$

(up to scaling of time/point-process intensity) and queue dynamics

$$
\begin{aligned}
 dX_t&=m_Xdt+\sigma_X dW_t^X,\\
 dY_t&=m_Ydt+\sigma_Y dW_t^Y,\\
 dW_t^XdW_t^Y&=\rho\,dt.
\end{aligned}
$$

`X` = best bid queue and `Y` = best ask queue. Screenshot sketches drifts `m_X=h(λ_b-μ_b)`, `m_Y=h(λ_a-μ_a)`, conditional variances including liquidity shift intensity `η`, and (in a symmetric toy model) negative `ρ=-2η/(λ_b+μ_b+2η)`.

Define `u(x,y)=P(ask queue hits 0 before bid queue | x,y)`. For zero drift and equal unit volatility:

$$
 u_{xx}+2\rho u_{xy}+u_{yy}=0,
 \quad u(x,0)=1,\ u(0,y)=0.
$$

In the limiting degenerate case `ρ→-1`, with matched queue diffusion amplitudes and relevant absorption assumptions:

$$
 u(x,y)=\frac{x}{x+y}.
$$

This maps displayed bid depth dominance to an **upward next-price-change hitting probability in an idealized model**. It is not a calibrated probability in a real order book with variable quote size, correlated events, cancellations, hidden queues or multiple tick levels. The screenshot's full arctangent expression should be independently derived and boundary-tested before implementation; do not copy an unverified cropped formula into production.

### Hidden liquidity, asymmetry and non-identifiability

True queues: `B=x+H_b(x,y)`, `A=y+H_a(x,y)`; stylized probability

$$
 p(x,y)=\frac{x+H_b(x,y)}{x+y+H_b(x,y)+H_a(x,y)}.
$$

**Correct rearrangement**:

$$
(1-p)H_b-pH_a=p(x+y)-x
$$

so that, for `p>0`,

$$
H_a(x,y)=\frac{x-p(x+y)+(1-p)H_b(x,y)}{p}.
$$

Thus one observed hitting probability leaves a continuum of possible `(H_b,H_a)` pairs (subject to feasibility constraints). Without order-level information, executed trade data, assumptions, or additional observables, the two functions **are not separately identified**.

State-dependent `H_b,H_a` also changes effective absorption boundaries; a constant shift is not equivalent to a general nonlinear coordinate transformation of the diffusion without accounting for induced dynamics.

### Real-world features and strategy tests

- Queue imbalance `QI_t=(BID_t-ASK_t)/(BID_t+ASK_t)`; track actual depletion and order-book updates.
- Effective spread, microprice and weighted mid; separate realized spread from adverse selection.
- Market buy/sell intensity and cancellations; inferred replenishment; liquidity vacuum after depth withdrawal.
- Event target: next **bid/ask midprice move** versus future return after executable latency; report event time and calendar time.
- Evaluation: reliability bins, Brier, log loss, precision at large imbalance, signed net executed P&L, false signal rates by liquidity state.

### Mechanisms in “Price is a Lie” screenshot

- **Exhaustion:** consuming standing depth makes moving to the next price more likely.
- **Liquidity void:** a sparse book can amplify impact of small market orders.
- **Absorption:** heavy aggressive flow without expected quote movement may signal replenishment; reversal is conditional, not guaranteed.
- **Caveat:** visible quotes are cancellable and information/expectations drive both aggressive and passive liquidity; the post's “price only moves because all orders are consumed” is too absolute.

## 7. Spot–futures lead/lag, physical vs financial barrels

Conference slide states global oil consumption about **100m physical barrels/day** and futures/options **several billion barrel-equivalents/day** with OTC volumes possibly raising the ratio further. Those are presentation figures, not independently audited or net physical deliveries; trading volume counts turnovers of financial exposures, so direct equivalence is misleading.

**Claim to test rather than adopt:** futures can lead spot price discovery; in some settings spot acts like a derivative of liquid futures. Not universal across assets, time and venues.

Candidate crypto features:

$$
\text{basis}_{t,T}=F_{t,T}-S_t,
\quad \text{relbasis}_{t,T}=\frac{F_{t,T}-S_t}{S_t}.
$$

Study funding-adjusted basis, information share, lead/lag regressions, market depth and best execution feasibility. Control timestamp skews, exchange-specific outages, limits and actual tradability. Out-of-sample leads can disappear after data-latency delays.

## 8. Physical inventory squeeze as a constrained diffusion analogy

Slide titled **A Stylized Model of the Squeeze**:

- Physical supply/demand may be unobservable, inventory may be observed.
- Stock-out `x=0` and tank-top `x=1` boundaries encourage reversion.
- Inventory follows a stylized mean-reverting diffusion, `dx=κ(\bar x-x)dt+σdW` (boundary treatment required).
- Spread `f(x,t)=S(x,t)-F(x,t)` depends nonlinearly on inventory, especially near full/empty storage constraints.
- Extreme boundary penalties can induce squeeze-like behavior; the slide sketches a terminal distribution/first-passage representation.

**Distinctions:** continuous diffusion on `[0,1]` requires reflecting/absorbing/regulated boundary conditions; delta-function payoff descriptions are distributional idealizations and must be mathematically justified. Oil storage is not equivalent to crypto market-maker inventory.

**Research analog:** liquidity scarcity near inventory or financing limits can create convex price responses. Test specific measurable proxies before importing the analogy.

## 9. Signal processing: Singular Spectrum Analysis (SSA) of a spread

User's method: model spread as structured low-dimensional components plus transient noise. Useful for relative value, cointegration residuals and microprice/futures spreads if properly causal.

### Correct embedding and reconstruction

Given spread `s_1,...,s_T`, embedding length `L`, `K=T-L+1`:

$$
X=\begin{bmatrix}
s_1&s_2&\cdots&s_K\\
s_2&s_3&\cdots&s_{K+1}\\
\vdots&\vdots&\ddots&\vdots\\
s_L&s_{L+1}&\cdots&s_T
\end{bmatrix}\in\mathbb R^{L\times K}.
$$

Singular-value decomposition:

$$
X=\sum_{j=1}^r \sigma_j u_j v_j^\top.
$$

Choose a set `S` of signal indices and reconstruct

$$
X_{sig}=\sum_{j\in S}\sigma_j u_jv_j^\top,
\qquad \tilde s_t=\operatorname{DiagonalAverage}(X_{sig})_t,
\qquad n_t=s_t-\tilde s_t.
$$

**Correction to supplied rough note:** the singular components use **`u_j v_j^T`**, not `v_j v_j^T` (which would generally have wrong dimensions). Hankelization/diagonal averaging maps the trajectory matrix back to time series.

### Signal and execution logic

Suggested *lagged* Z-score, with baseline built from data strictly before decision time:

$$
z_t=\frac{\tilde s_t-\operatorname{Mean}(\tilde s_{t-W:t-1})}
{\operatorname{Std}(\tilde s_{t-W:t-1})}.
$$

Candidate entry gate:

$$
|z_t|>\tau,\quad |n_t|<\eta,
$$

interpreted as an unusually persistent rather than noise-only spread departure. Exit when `|z_t|≤ε`, when `|n_t|` spikes, or upon time/risk limit.

**Critical:** standard SSA applied to all `T` bars uses future observations to reconstruct **past** values. The operational feature must be recomputed at each `t` using only `[t-Lookback+1,t]`; also inspect whether reconstructed current endpoint is reliable. Use incremental/rolling SSA or past-only forecasts. Test whether residual stationarity/cointegration survives structural breaks. Account for both legs' fees, hedging and non-synchronous fills.

### SSA experiment matrix

`L={20,40,80,160}`, rank/energy grouping, `W={50,100,200}`, `τ={1,1.5,2,2.5}`, noise gate `η` relative to recent residual dispersion, exits `ε={0,0.25,0.5}`, stop/time limits. Every combination is a multiple hypothesis; keep a sealed confirmatory sample and adjust interpretation for selection.

## 10. Concrete alpha strategy families (all [HYPOTHESIS])

### A. Mean reversion

- Detrended rolling log price at `z≤-2`: long; exit around zero or target `+2` only if tested; short mirror where allowed.
- Bollinger `±2..3σ` fade, EMA or trend residual, `0-tangent` local flattening after divergence.
- Thin-volume drop reversal: conditional returns after `-0.3%`, `-0.5%`, `-1%` shocks over 1/5/10/15/30 minutes at low volume; compare momentum continuation.
- Range/flat regime volatility-extreme maker buys/sells; confirm queue fill and subsequent adverse selection.
- SSA residual mean reversion with noise gate.

### B. Drift following / momentum

- MA crossings `5/15/30`, `5/20/40`, RSI/SMA, trend strength and breadth, breakout with confirmation.
- Prefer evidence of persistence, volume and execution capacity; disable/size down in choppy flat periods.
- Use appropriate stop/exit rules and benchmark versus sign-flipped entries.

### C. Gap filling / dislocation

- Opening price gaps in instruments that actually have market closes; crypto is 24/7, so “gap” may mean discrete liquidity void, outages or cross-venue dislocation.
- Basis convergence for matched spot/futures adjusted for carry/funding and constraints.
- Delayed lead–lag cross-asset trade only if reaction occurs *after* executable observation latency.

### D. Volatility / turbulence / jumps

- Volatility-aware limit order placement around expected swings, maker orders, adaptive inventory; tested conditional on fill probability and drawdowns.
- Predict jump size/intensity versus direction separately; focus on `≤0.5%` jumps over 1–30 minute windows only as candidate range.
- Tail-sensitive sizing and preplanned halts in explosive volatility states.

### E. Breakout and structure

- ATH/global/local highs/lows, higher-low trend stages, resistance absorption and failed-breakout reversal.
- Price level push with rising/persistent volume; distinguish genuine aggressive consumption from transient bid/ask cancellation.
- Structural multi-phase transitions; record pivot confirmation lag to avoid repainting.

### F. Pairs / statistical arbitrage

- Two leg prices/spread, hedge ratio with *only historical* estimation, residual stationarity/cointegration and structural-break checks.
- Signal based on spread z-score/SSA/OU/volume response.
- Trades require synchronized fills; hedging risk, borrow/funding and both legs' costs.

### G. Simple stochastic/ML ideas

- Positive/negative return counters, mean returns 1–3, Markov switching/transition probabilities, HMM, event features, random-entry twins and null strategies.
- Strong feature/model tests compared with simple baselines; never promote a feature because an in-sample chart looks smooth.

## 11. Strategy-regime mapping (proposal)

| State | Candidate strategies | Extra safeguards |
|---|---|---|
| Flat, moderate vol | Detrended/SSA and Bollinger fades; passive bid/ask swing | No crossing against strong hidden drift; maker fills must be credible |
| Uptrend, low/mod vol | Trend continuation, breakout, higher low | Guard against trend exhaustion, false breaks |
| Downtrend | Momentum or sell/short where permitted; long exposure reduction | Spot-only constraints; do not assume shorting accessible |
| High vol, deep liquidity | Wider discretionary maker bands, smaller inventory, jump models | Larger stops, capped order size, halt conditions |
| High vol, shallow liquidity | Reduce gross exposure, no-trade or strictly smaller/tighter risk | Stress gap fills/slippage, reserve capital |
| Uncertain/conflicting state | Flat, small exploratory book, diversified strategy mixes | Explicit confidence calibration; avoid forced trades |

**Benchmark experiment:** evaluate each strategy in unconditional samples *and* each model-predicted regime at decision time. If a strategy improves only when conditioned on labels assigned afterward, it is not an implementable result.

## 12. How to prove (or falsify) signal value

Define entry/exit event, fixed horizon and offset to executable price. For each feature/strategy, report:

- Conditional future-return distribution, median/mean, tail quantiles and bootstrap CIs.
- Calibration of event probabilities, class imbalance, temporal clustering and cluster-robust uncertainty.
- Gross and net bps per trade, total net P&L, turnover, average hold time, max drawdown, tail losses and concurrent inventory usage.
- Breakdown by asset, date, regime, liquidity, hour/session, signal value and volatility.
- **Cost crossover**: the maximal spread+fee+slippage under which estimated edge remains positive.
- Delayed-entry tests: `+1`, `+2`, `+5` bars (or realistic milliseconds for book signals), preventing latency fantasy.
- Held-out periods, independent venues and newly available data after research freeze.
- Negative controls: shuffled event timestamps (respect seasonality), opposite side, random entries, naive trade on next bar and buy-and-hold.

**Correct decision rule:** do not place a trade based solely on statistically significant return forecast. Require expected risk-adjusted executable value to exceed costs *with uncertainty margin* and portfolio/risk constraints.




# 03 — Portfolio Allocation, Dynamic Control, Execution, Optimisation & Validation

> **Objective:** move from a collection of alpha candidates to a capital-constrained, risk-aware and reproducible strategy ensemble with faithful trading economics. All performance claims cited from screenshots are **unverified** unless source data are recreated.

## 1. Decision making: Bellman recursion vs a one-step signal

User's reference:

$$
V(s)=\max_a\{R(s,a)+\gamma V(s')\}.
$$

This is intuitive **when the next state `s'` is deterministic**. In a stochastic Markov decision process the expectation or transition probabilities are required:

$$
\boxed{V(s)=\max_{a\in\mathcal A(s)}\left[\mathbb E(R(s,a,S')\mid s,a)+\gamma\mathbb E(V(S')\mid s,a)\right]}
$$

or `V(s)=max_a[R(s,a)+γ Σ_{s'}P(s'|s,a)V(s')]` for deterministic conditional immediate reward `R`.

**Interpretation:** maximize the value of the action's immediate consequence **plus discounted continuation value**, under uncertainty and constraints, not “buy if the next predicted bar rises.” For finite horizon, add time index `V_t(s)` and terminal utility `V_T(s)`.

### Candidate trading state and action

$$
s_t=(q_t,\,cash_t,\,\widehat r_t,\,\widehat\Sigma_t,\,z_t,\,spread_t,\,depth_t,\,funding_t,\,\text{regime}_t).
$$

Actions: target inventory, aggressiveness/taker-vs-maker, cancel/replace, hedging, instrument selection, stop/flat and risk limits. Rewards = realized change in marked-to-market wealth *minus* execution/funding/capital costs and risk penalty.

**Crucial distinction:** planning in a simulated market requires transition and fill models. An inaccurate fill model can make a mathematically optimal policy lose money live.

## 2. Stochastic optimal control

From references to **Controlled Markov Processes and Viscosity Solutions** and René Carmona's **Lectures on BSDEs, Stochastic Control, and Stochastic Differential Games with Financial Applications**:

$$
dX_t=b(t,X_t,\alpha_t)dt+\sigma(t,X_t,\alpha_t)dW_t.
$$

Choose admissible controls `α` minimizing

$$
J(\alpha)=\mathbb E\left[\int_0^T f(t,X_t,\alpha_t)\,dt+g(X_T)\right],
\quad V(t,x)=\inf_\alpha J_{t,x}(\alpha).
$$

Under regularity assumptions a Hamilton–Jacobi–Bellman equation describes the value function; viscosity-solution theory permits some nonsmooth cases. Financial portfolios with discrete trades, state constraints, jumps and costs are often not directly solvable by a simple smooth PDE.

**Engineering ladder:** fixed heuristic -> constrained static optimizer -> limited-horizon model predictive control -> stochastic scenario tree / dynamic programming -> reinforcement learning only after model and evaluation controls mature.

## 3. The portfolio manager is the final decision layer

**Strategy-level forecasting** should generate candidate returns and uncertainty. **Portfolio-level allocation** decides the book after correlations, capital limits, turnover, inventory, exposure, cost and borrow constraints.

A risk-adjusted, turnover-penalized model:

$$
\max_{w_t}\quad
w_t^\top \hat\mu_t -\frac{\lambda_t}{2}w_t^\top\hat\Sigma_t w_t
- C(w_t,w_{t-1})
$$

subject to valid leverage, gross/net exposure, concentration, liquidity, availability and margin constraints. For a robust version optimize worst-case or posterior-averaged returns/covariance; for a downside-sensitive version use CVaR or drawdown surrogate. `\hat μ,\hat Σ` are forecasts with estimation error, not observed constants.

### Portfolio objectives

- Capital growth/net return; volatility and drawdown budgets.
- Diversification/correlation to existing holdings and external market exposures.
- Transaction count, market impact, capacity and execution delay.
- Directional exposure, BTC beta, market regime and downside crash exposure.
- Cash reserves and collateral; maximum simultaneous orders and live position limits.
- Weighted utility of action *plus continuation value*, including replacement opportunities.

**Multi-objective optimization:** do not collapse all objectives into a vague score without declaring units and weights. Use Pareto fronts, epsilon-constraint formulations, robust scenarios and clearly specified priorities.

### Position sizing

Candidates: fixed fraction, inverse-vol, volatility targeting, risk parity, forecast-weighted risk budgets, Kelly fraction with shrinkage, drawdown-aware caps and liquidity-capacity sizing. For estimation-uncertain probabilities and returns, full Kelly is often far too aggressive. Keep max exposure and per-asset limits independent of forecasts.

### Factor investing and asset allocation

The user's notes suggest emulating institutional roles: AQR-style factor decomposition, systematic allocation, Bridgewater-like scenario analysis, Renaissance-like signal discovery, Jane Street/Citadel market mechanics and rigorous optimization. These are **aspirational research standards, not knowledge of proprietary models or practices**.

Work from beta to residual alpha: market, size, value, momentum, quality, carry, low-volatility, sector/geography, currency and crypto-specific factors. Regress P&L on known exposures; factor-hedged performance may be much smaller than a naive equity curve.

Reference idea: *From Satellite to Core: Integrating Quantitative Strategies into Total Portfolio Allocation*, attributed in user notes to **Aous Labbane, Investcorp**. Bibliographic details and original content need checking; archive as [UNVERIFIED REFERENCE]. Question: when can one strategy become a core allocation rather than satellite without creating concentrated factor/tail exposure?

## 4. Stochastic programming versus dynamic programming

Screenshot contrasts deterministic optimization, stochastic programming/scenario trees and Bellman recursion.

- **Deterministic LP/QP:** optimizes a scenario or fixed expectation with explicit constraints.
- **Two-stage stochastic programming:** choose here-and-now decision, then recourse after uncertainty is revealed.
- **Multistage stochastic programming:** sequence of non-anticipating decisions on a scenario tree.
- **Dynamic programming:** represent future effects through a state-value function / transition kernel; computational burden is often the curse of dimensionality.

They are different formulations that overlap in mathematical substance, not unrelated universes. Non-anticipativity is fundamental: a scenario-tree policy cannot choose actions based on future branch information unavailable at the time.

A screenshot comment claims most portfolio optimization can be done by LP. Many important constrained formulations can indeed be linearized (e.g. linear costs, simple absolute deviation); covariance risk, nonlinear impact, options and nonconvex constraints can require quadratic, conic, mixed-integer or general stochastic optimization. Choose simplest valid representation.

## 5. Market-making, inventory and P&L attribution

The option-MM screenshot represents marked-to-market book wealth `V_t` as:

$$
dV_t\approx dV_t^{\rm trade\ jumps}
+dV_t^{\rm volatility\ carry}
+dV_t^{\rm volatility\ shocks},
$$

with execution jumps integrated against bid/ask point processes, an option vega times variance-risk-premium drift, and Brownian changes from volatility shocks. The original has a portfolio summation over contracts and quote sizes.

**Meaning:** every income source should be assigned to spread capture, carrying inventory/exposures or stochastic repricing. Options additionally require Greeks (delta, gamma, vega, theta), volatility skew and hedging P&L. This exact option SDE is not a ready-made spot crypto MM model.

### Spot trading P&L ledger (consistent book)

$$
\begin{aligned}
\Delta W_t &\equiv W_{t+1}-W_t\\
&=\underbrace{q_t\,(M_{t+1}-M_t)}_{\text{inventory mark-to-market}}\\
&\quad+\underbrace{\text{execution edge vs reference mid}}_{\text{spread / price improvement}}\\
&\quad-\underbrace{\text{fees + funding + slippage + impact}}_{\text{cash costs}}.
\end{aligned}
$$

Choose an explicit mark and time convention; **spread capture and adverse selection can overlap with inventory price movement if defined loosely**. Define realized spread after `h`, effective spread at execution, permanent/transient impact and adverse selection consistently to avoid double counting.

### Execution economics

The user's **working fee assumption for Revolut X**: maker `0%`, taker `0.09%` (9 basis points) per side. **Treat fees as a configuration to verify from the actual account/venue before a live decision**. Two taker sides imply ~18 bps in nominal trading fees alone, excluding spread, impact and funding. A maker fill may be adverse-selected and a missed maker order can forfeit alpha.

For a long trade, illustrative decision:

$$
\mathbb E[\text{gross price return}\mid\mathcal F_t]
>\mathbb E[\text{roundtrip fees+spread+impact+slippage+opportunity cost}]
+\text{required uncertainty margin}.
$$

### Order modeling

- Market order: cross spread, taker fee, slippage, depth and price impact.
- Limit order: fill only if valid historical trade/book flow crosses available queue volume; exposure to non-fills and adverse selection.
- Order state machine: NEW, ACK, PARTIAL, FILLED, CANCEL_PENDING, CANCELED, REJECTED, EXPIRED, UNKNOWN/RECONCILE.
- Reconcile actual open orders/trades from venue with internal state, including disconnections.
- Kill switches: stale price, stale book, exceeded daily loss, risk-limit breach, excessive slippage, connectivity failure, unexpected position, high error rate, data integrity failure.
- Execution constraints: rate limits, API permissions, minimum order size, notional limits, rounding, funding, venue operating/legal restrictions.

## 6. No Free Lunch in optimisation

Peter Cotton screenshot compares 11 optimizers across diverse smooth, multimodal, noisy, control, high-dimensional and constrained benchmarks. Rankings differ by problem; no algorithm dominates **all** problems. The classical No Free Lunch theorem only guarantees averaged equality under specified distributions over objective functions; real tasks have structure that good optimizers exploit.

### Named benchmark suite from the original figure / user notes

| Benchmark | Characterization in source | Relevance to trading research |
|---|---|---|
| Rosenbrock | smooth curved valley | ill-conditioning / tuning |
| Rastrigin | multimodal | local optima |
| Ackley | flat/bumpy | broad basins and deceptive flatness |
| Lens (`LENIS` in typed note) | rugged/needle-like | sparse good solutions; spelling verify |
| Tetris | noisy | stochastic function evaluations |
| Plinko | noisy | random outcome objective |
| Creature | emergent | complex feedback |
| Genetic art | high-dimensional | black-box parameter dimension |
| Antenna | multimodal | multimodal engineering design |
| Ebola | control | dynamic intervention optimization |
| Robot arm | constrained | constraints/costs |
| Brachistochrone | smooth | trajectory optimization |
| Rocket | control | nonlinear dynamic control |
| Battery | arbitrage | time-dependent storage decision |

**Optimizers to evaluate:** PRIMA/BOBYQA (`PRIMA_BOBYOA` in rough notes is a typo), Differential Evolution, Particle Swarm, CMA-ES, Harmony Search, Random Search, Genetic Algorithm, Nelder–Mead, Powell, Simulated Annealing, Evolution Strategies, plus Bayesian optimization and gradient-based optimizers where appropriate.

Do not claim the heatmap's colored ranks prove a universal best method. Save actual function evaluations, wall-clock, best score, robust median/worst quantile, variance over seeds, constraint violations and budget fairness. Different evaluation budgets are a common source of misleading rankings.

### Wind Rose and Flood Fill ideas [USER HYPOTHESIS]

User's shorthand mentions **mono- and multi-parameter objective optimization using “Wind Rose” and “Flood Fill.”** No formal definitions were provided. Possible operationalization:

- **Wind Rose:** visualize objective dependence on parameter *direction* and distance around candidate optimum (polar slices, directional sensitivity, anisotropy).
- **Flood Fill:** identify contiguous regions of parameter space whose performance clears a minimum threshold, and measure basin width, connectivity and stability instead of selecting just the sharp global peak.

These are working interpretations; keep their definitions provisional until the original intended algorithms are specified. Strong strategies should occupy **broad stable regions**, not one tiny parameter point produced by optimization noise.

### Smoothed simplex method [PAPER]

The Quanta screenshot discusses work by **Eleon Bach and Sophie Huiberts** on simplex analysis; source [Optimal Smoothed Analysis of the Simplex Method](https://arxiv.org/abs/2504.04197). Classical worst-case simplex can be exponential, while smoothed analysis studies randomized perturbations and explains improved practical behavior under specified assumptions. It does not say every LP is easy, nor that LP is automatically the ideal trading optimizer.

## 7. Backtesting infrastructure, architecture, testing

The Qlib diagram separates:

```text
Static research workflow:
 Data server -> feature/data enhancement -> predictive models -> ensemble
 -> portfolio generator -> order executor

Dynamic modeling:
 model creators + model manager; ensemble and portfolio/executor creators

Analysis & feedback:
 alpha analyzer + portfolio analyzer + execution analyzer
 -> research feedback, reports and changed configurations
```

The design has strong parallels to intended modular framework. Use one clean interface per layer to prevent ad-hoc notebooks from each defining their own P&L and risk semantics.

### Proposed repo package structure

```text
src/quantlab/
  data/{schemas,ingest,quality,point_in_time,cache}.py
  features/{returns,volume,volatility,microstructure,spectral,graph,information}.py
  states/{baseline,hmm,filter,calibration}.py
  alphas/{api,registry,mean_reversion,momentum,breakout,spread,jumps}.py
  models/{baselines,ml,training,uncertainty}.py
  portfolio/{constraints,allocator,inventory,risk_budget}.py
  execution/{orders,fills,fees,simulator,venue_adapter,reconcile}.py
  backtest/{event_clock,engine,results,walk_forward}.py
  evaluate/{metrics,attribution,stress,reports,stats}.py
  research/{experiment_registry,config,seed,provenance}.py
notebooks/{00_data,01_features,02_state,03_alpha,04_portfolio,05_execution,06_audit}/
tests/{unit,integration,causality,property,benchmark}/
configs/  docs/  reports/  references/
```

### Minimal strategy interface

One import + decorator idea:

```python
from quantlab.alphas import signal

@signal(name="rolling_z_fade", required_fields=["close"])
def rolling_z_fade(frame, cfg):
    # return timestamp-indexed desired exposure or target-order intent
    # features only from available data up to the decision timestamp
    ...
```

Need precise contracts for: signal time, fill reference, target position (vs action), confidence, allowed venue/side, data lookback, warmup, NaNs, position sizing and costs.

**Previously encountered implementation risk** in discussions: notebook evaluation calling undefined `lab` object or demo setup. Provide instantiated `ResearchLab` or explicit inputs; no implicit notebook state. Add `pytest` smoke tests on a tiny synthetic dataset.

### Suggested required tests

- **Causality test:** modifying future rows must not change historical signals or past decisions.
- **Identical trades test:** independent cash ledger reconciles to engine equity curve.
- **Zero-friction controls:** constant price, randomized signals, no trades, sign-flip, 0 fees, known synthetic return stream.
- **Limit fill conservation:** filled quantity ≤ available trade-through quantity respecting queue assumptions.
- **Regime lookahead control:** label computed at `t` must not use final state after `t`.
- **Data invariants:** monotonic timestamps, OHLC inequalities, positive prices, no impossible negative physical inventory.
- **Restart/resume:** consistent order state and cash/positions after restart.
- **Walk-forward engine:** sealed hold-out must not be called by model selection.

## 8. Validation: reported screenshot metrics versus proof

A performance screenshot included five models (exact visible report values transcribed):

| Model | Sharpe | Return | Final wealth | vs B&H | Max DD | Win/Loss | Profit factor |
|---|---:|---:|---:|---:|---:|---:|---:|
| Model 1 | 2.94 | 112.3% | $14.51 | 5.1x | 8.2% | 1.57 | 2.41 |
| Model 2 | 2.58 | 113.7% | $12.64 | 4.5x | 9.1% | 1.34 | 2.18 |
| Model 3 | 2.97 | 156.2% | $8.77 | 3.1x | 11.4% | 1.33 | 2.52 |
| Model 4 | 2.95 | 104.8% | $11.97 | 4.2x | 7.8% | 1.59 | 2.35 |
| Model 5 | 3.03 | 109.8% | $10.35 | 3.7x | 8.5% | 1.69 | 2.47 |
| Buy & Hold | 1.01 | 35.0% | $2.83 | 1.0x | 18.6% | 1.01 | 1.12 |

**Status [SCREENSHOT/UNVERIFIED].** Missing: dates, capital normalization, leverage, universes, out-of-sample selection, strategy descriptions, whether wealth and return are on comparable bases, gross/net costs, rebalance and execution mechanics. Do not infer that the Sharpe ratios are achievable.

Another image depicts a **QF-Lib example strategy** with equity curve, monthly/yearly returns, month-by-month heatmap, return histogram, QQ plot and rolling 6-month return/volatility. Use its **reporting format**, not its displayed success as validation.

### Mandatory strategy scorecard

| Component | Metrics / evidence |
|---|---|
| Return | annualized/total net return, CAGR where meaningful, alpha vs benchmark |
| Risk | maximum drawdown and duration, volatility, tail losses, CVaR, exposure |
| Risk-adjusted | Sharpe with correct frequency/serial correlation adjustments, Sortino, Calmar |
| Trade economics | gross/net bps, spread paid/earned, maker fills, slippage, funding, partial fills |
| Stability | asset/year/regime splits, rolling metrics, bootstrapped CI, parameter regions |
| Model fit | calibration and uncertainty, probabilistic score, feature ablation, drift |
| Scientific control | independent test, sign-flip, random entry, naive benchmark, multiple testing |
| Operational | throughput, stale data rate, order errors, latency, venue limits, uptime |

Crypto Sharpe annualization is often mishandled when trade P&L, per-minute returns, overlapping holdings or daily equity returns are mixed. Calculate from a consistently sampled **portfolio equity return** series. Account for autocorrelation and a realistic financing/risk-free convention; show exact frequency and formula.

### Split and multiple-testing discipline

- Chronological training/validation/test; purged/embargoed CV if labels overlap.
- Discovery -> freeze model/parameters -> one or more sealed confirmatory periods -> genuinely fresh paper/live.
- Nested validation for model selection, never retune after examining sealed confirmation.
- Reality check for researcher degrees of freedom; track number of tested ideas, not just survivors.
- Reject leakage from revisions, future event labels, global normalization, centered smoothing, look-ahead pivot detection, delayed publications and survivorship selection.
- Stress cost/latency shocks, market closures/outages, crash regimes, unfilled maker orders, moving correlations and partial fill uncertainty.

### Distinguish prediction from strategy

A `55%` positive next-move probability can still be unprofitable if average adverse move/fees dominate. A `45%` win-rate strategy can be profitable if reward/risk is favorable and execution real. Win rate, Sharpe and high gross returns are never sufficient alone.

## 8A. Full strategy taxonomy from the “15 Trading Strategies” screenshot

The promotional chart mixes **alpha strategies**, **execution algorithms** and **model-search tools**. Preserve all 15 while making their actual roles explicit:

| Screenshot category | What it is in a research architecture | Warning/test |
|---|---|---|
| 1. Pairs trading | relative-value/stat-arb alpha hypothesis | correlation alone is not cointegration; two-leg execution |
| 2. Scalping | short-horizon directional/spread trading style | capacity and latency/cost sensitive |
| 3. Smart order routing | execution optimization across venues | does not independently create a forecast edge |
| 4. Market making | liquidity provision/inventory strategy | adverse selection and queue risk |
| 5. Momentum | trend/continuation alpha | regime reversal and turnover |
| 6. TWAP | time-sliced execution | compare to arrival price and implementation shortfall |
| 7. VWAP | volume-profiled execution / performance benchmark | needs unbiased volume forecasts |
| 8. Seasonality | calendar/session alpha hypothesis | many tests and time-zone alignment |
| 9. Volatility trading | variance/volatility exposure strategy | requires specific option/futures/hedge mechanics |
| 10. ML-based strategy | model family for forecast or policy | data snooping and out-of-sample validation |
| 11. Pattern recognition | technical-rule alpha hypothesis | labels can repaint; protect against hindsight |
| 12. Sentiment analysis | event/text feature or signal | source availability timestamp and language bias |
| 13. Deep RL | sequential policy-learning method | simulator reward hacking and fill realism |
| 14. Adaptive strategies | parameter/regime-dependent policy family | adaptation must use only historical information |
| 15. Genetic algorithms | strategy/parameter search method | massive search multiplicity and backtest overfitting |

**Rule:** Every named strategy needs a specific tradable action/exit/risk specification and an edge beyond alternative implementation costs. A sophisticated strategy label is not itself evidence.

### Implied-volatility inversion: numerical robustness note

A LinkedIn post attributes a near-closed-form inverse-implied-volatility method to **Wolfgang Schadner**. It claims to replace Newton/Brent root loops with an expression using the inverse normal CDF; its example mentions a roughly **1.7×** speedup and fewer deep OTM / 0DTE missing values. **These are unverified single-user benchmark claims**, not a validated global accuracy or numerical-stability result.

Research test: assemble a grid of strikes, expiries, prices, forward/discount conventions, both calls/puts and extreme moneyness. Compare against accurate high-precision reference root solvers, record no-solution conditions (e.g. arbitrage-violating quote), maximum volatility error, runtime, monotonicity and stability near intrinsic value. Don't replace an inversion in production solely on a social post.

## 9. Operational risk and stress playbook

1. **Before deployment:** dry-run with real-time data and simulated orders; verify venue fee schedule, limits, API and symbol availability.
2. **Live canary:** minimal exposure, hard caps, deterministic rollback, independent portfolio reconciler.
3. **Daily:** reconcile orders, cash, positions, mark prices, realized/ex-ante risk; check unexpected fills.
4. **Weekly:** compare realized to expected fill rate, alpha decay, state-model calibration and net attribution.
5. **Monthly:** report stress scenarios, turnover, gross/net exposures, benchmark/factor attribution, live-versus-backtest drift.
6. **Failure response:** stop trading on data gap, ledger mismatch, broken quote, venue outage, invalid fills or risk exceedance; do not optimize on the fly during a crisis.

## 10. Working order of implementation

**First:** data correctness, canonical return/cash ledger, fees and baseline reporting. **Second:** simple causal signals and state features. **Third:** realistic portfolio/execution simulation. **Fourth:** conditional allocation by regime and inventory state. **Fifth:** advanced stochastic control, posterior sampling and RL only with proven baseline benefit. This ordering prevents sophistication from hiding incorrect fundamentals.


# 04 — ML Models, Software Architecture, Macro Investing, References, Firms & Funding

> **Purpose:** preserve the less directly executable but strategically valuable materials in the screenshots: machine-learning model families, public codebases, research methods, macroeconomics, economics of investing, quantitative finance career targets, seminars and independent-project funding.

## 1. Machine-learning algorithms — map of tools and failure modes

One screenshot gave a “machine-learning cheatsheet.” A more useful research classification for finance is below. Always compare against simple baselines; higher prediction accuracy need not mean higher net P&L.

| Family | Methods | Useful for | Common weaknesses |
|---|---|---|---|
| Linear regression | OLS, ridge, lasso, elastic net | Forecasts and interpretable factor exposure | nonstationarity, misspecification, multicollinearity |
| Logistic / probabilistic classification | Logit, probit, calibrated classifiers | directional event probabilities | calibration, temporal leakage, rare classes |
| Tree ensembles | Random forest, ExtraTrees, XGBoost/LightGBM/GBDT | nonlinear cross-feature effects | overfit on regime changes and noisy labels |
| Support-vector machine | linear/kernel SVM | medium-size event classification | scaling, cost, calibration and feature choice |
| KNN | nearest neighbours | analog historical states | curse of dimensionality and speed |
| Naive Bayes | conditional feature independence approximation | inexpensive classification baseline | miscalibration with strongly correlated features |
| Clustering | k-means, hierarchical, DBSCAN/HDBSCAN | unsupervised market regime exploration | unstable label meaning and metric dependence |
| PCA/SVD | variance compression | factor exposure/covariance/noise | may ignore low-variance predictive signals |
| MLP | general nonlinear mapping | tabular nonlinear conditional models | training data needs, poor causal handling |
| CNN/TCN | local temporal patterns | multichannel market sequences | receptive-field/horizon leakage, regime shift |
| RNN/LSTM/GRU | recurrent state models | streaming sequential dependencies | model selection, long-term optimization, slow training |
| Transformer | attention sequence mapping | long/multimodal data | expensive, data-intensive, can overfit |
| Autoencoder/VAE | representation learning | latent factors, anomalies | reconstruction is not alpha |
| HMM/Markov switching | latent discrete states | regime segmentation and posterior transitions | state labels may be unstable |
| GP/Bayesian regression | uncertainty-aware supervised modeling | uncertainty-sensitive forecasts | scaling, kernel misspecification |
| RL / control | Q-learning, actor-critic, MPC | sequential inventory/portfolio control | simulator bias and objective hacking |
| Evolutionary algorithms | GA, evolution strategy, genetic programming | black-box feature/rule search | severe search overfitting, heavy compute |

**Preferred experimental order:** regularized linear forecast + transparent volatility baseline -> gradient boosting -> temporal ML -> deep representation models -> RL/agents only when incremental net performance is evident.

## 2. Embedding and representation learning — “periodic table” of ML

Mark Hamilton's ICLR 2025 post depicts losses unifying dimensionality reduction, clustering, self-supervised learning, CLIP-style multimodal contrast and supervised learning:

$$
\mathcal L=\int D_{KL}\big(p(j\mid i)\Vert q(j\mid i)\big)\,di.
$$

The organizing axes are **learned-representation distribution** and **supervision signal**. Listed examples include PCA, SNE/t-SNE, Student-t/SNE variations, K-means, InfoNCE/SimCLR, CLIP, SupCon, cross-entropy and others. These are not literally the same optimization problem in all details; the figure maps a selected family of distribution-matching interpretations.

**Use for crypto:** encode windows of returns/volume/book features into a representation that preserves economically meaningful similarities, cluster to tentative regimes, then test whether clusters forecast actual future distribution differences or differing strategy payoffs. Avoid a clustering objective that bakes in hindsight labels.

### Other model ideas preserved from screenshots

- **Rough-path / branched neural RDEs:** higher-order information about irregular time series; see mathematical sheet.
- **Physics of NN weights:** eigenvalue spectra/random matrix theory and generating function/free energy; do not claim validation without full paper.
- **State-space inference:** Kalman variants, particle filtering, nonlinear hidden states and Bayesian posterior sampling.
- **Hybrid architectures:** TCN + LSTM/GRU + static tabular heads might be compared at equal information/compute budget; do not presume larger is better.
- **Graph neural networks:** optional later extension of weighted asset networks; compare to manually calculated centrality/Laplacian features first.

## 3. Public projects to study — verified repository identifiers

### 3.1 [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

**Role:** real-time global situational intelligence with news/geopolitics, finance/commodities, infrastructure and cross-stream monitoring. Public docs also describe specialized site variants, SDK/API/CLI and interactive dashboards.

**Useful parts:** source ingestion architecture, asynchronous event stream normalization, UI for global risk events, event provenance, news summarization. This is **not** a validated causal macro forecasting signal and may include delayed or derived information. Avoid using current news feeds to reconstruct historical knowledge without publication-timestamp archive.

### 3.2 [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)

**Role:** financial-market foundation model focused on market sequences. Its repo describes finetuning tokenizer and predictor stages; an A-share/Qlib example demonstrates preprocessing and a simple top-K backtest.

**Engineering warning from the project:** demonstration backtest is not a production trading system; risk factor neutralization, portfolio optimization, position sizing and high-fidelity transaction-cost models remain necessary.

**Experiment:** compare pretrained/finetuned Kronos feature/prediction against regression, GBDT and TCN with identical past-only timestamps, asset selection and forecast horizon. Evaluate inference latency and net economic returns, not only forecast loss.

### 3.3 [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)

**Role:** LLM multi-agent financial research framework. Agent teams specialize in technical/fundamental/sentiment/news analysis, bullish/bearish critique, trade proposal, risk and portfolio approval. Project has backtesting and portfolio-context features.

**Use:** research-orchestration pattern (analysts -> adversarial critique -> decision -> risk review -> logged outcome). **Do not treat agent debate as independent evidence or historical trading skill.** LLMs can share correlated errors, hallucinate citations, and read future information unless point-in-time access is controlled. Use deterministic market engine as source of trade truth.

### 3.4 [microsoft/qlib](https://github.com/microsoft/qlib)

**Role:** AI-oriented quantitative investment platform with separable data, feature, model, portfolio, execution and analysis modules. One PyQuant screenshot shows the data server / model / ensemble / portfolio / executor / analyzers and feedback workflow.

**Use:** conceptual architecture, experiment and result configuration conventions, feature/model swapability. Evaluate code compatibility with intended assets/frequencies before integrating.

### 3.5 [blackjax-devs/sampling-book](https://github.com/blackjax-devs/sampling-book)

**Role:** tutorial library for advanced samplers, especially MCMC/SMC, HMC, Langevin families and diagnostics. Read for posterior inference and stochastic volatility calibration, not as plug-and-play alpha.

### 3.6 [q-variance/challenge](https://github.com/q-variance/challenge)

**Role:** reproduce the empirical conditional realized-variance parabolic shape with a parsimonious continuous-time stochastic process. This is a **scientific modeling challenge**, not proof of a profitable strategy.

### 3.7 Other named tools and references

- QF-Lib: screenshot shows report with equity, rolling metrics, QQ plot and annual/monthly heatmaps. Confirm actual library version and availability before installation.
- Quantreo post: module examples `candle_information`, `compute_spread`, `price_distribution`, `kama_market_regime`, `derivatives`, `log_pct`, `auto_corr`, `hurst`, `skewness`, `kurtosis`, `adf_test`, `arch_test`, `sma`, `kama`, `linear_slope`, `close_to_close_volatility`, `parkinson_volatility`, `rogers_satchell_volatility`, `yang_zhang_volatility`.
- Oxford-Man/LQG/CQF and academic talks: education and source-discovery paths, not performance validation.
- David Orrell, *A Quantum of Variance, and the Challenge for Finance*, **Wilmott** 2025(138), DOI [10.54946/wilm.12155](https://doi.org/10.54946/wilm.12155).
- Bach & Huiberts, *Optimal Smoothed Analysis of the Simplex Method*, [arXiv:2504.04197](https://arxiv.org/abs/2504.04197).
- Chandra, de Lima Feltes & Weber, [arXiv:2402.05544](https://arxiv.org/abs/2402.05544), 2-d generalised parabolic Anderson model bounds; see math sheet.
- Carmona, **Lectures on BSDEs, Stochastic Control, and Stochastic Differential Games with Financial Applications**; Bäuerle/Rieder or Fleming/Soner texts for controlled Markov processes (book cover screenshot does not show authors; verify bibliographic metadata before formal citation).

## 4. Macro investing notes from LQG/Bloomberg/AllianceBernstein seminar photographs

Conference slide heading: **“Instability: Debt, Inflation & AI's Impact on Investing”**. Slides show **Inigo Fraser Jenkins**, AllianceBernstein, and future LQG seminar calendar for Nov/Dec 2025 (now past). The photos are an **archival snapshot of the presenters' arguments**, not current verified forecasts.

### 4.1 “Mega forces imply a new investment regime” [PRESENTATION CLAIM]

Four displayed drivers:

1. **Deglobalization** — fragmented labour, supply chains and constraints to growth.
2. **Public debt** — higher interest/fiscal burden potentially makes inflation a policy attraction.
3. **Demographics** — changing working-age populations and support ratios may reduce growth.
4. **Energy transition** — long capital spending/reallocation, commodity needs and supply constraints may raise inflation uncertainty.

The slide's stated bottom line: **higher equilibrium inflation and lower real growth**. Treat this as a macro scenario, not a deterministic conclusion or proof.

**Possible state features:** inflation breakevens, term premium/yields, debt servicing ratios, demographic dependency trends, energy commodity spreads, fiscal impulse, global trade shares, supply-chain disruption indicators.

### 4.2 AI automation, employment and distribution

One slide asks why employment survives 200 years of automation. Optimist case: technology creates new tasks/demand. Pessimist case: the median living standard and distribution of gains may deteriorate; poses UBI/corporate profit share questions.

Bar chart shows **potential automation exposure by sector** compared with **unionization** (source notes as of June 29, 2023). Illustrative exposure values visible on slide: Financial activities ~51, professional/business services ~45, information/media ~34.5, wholesale/retail ~34, healthcare and utilities ~27, manufacturing ~26, food/arts ~25, education/transport ~23, mining ~20, construction ~15, agriculture ~8 (units and measurement methodology require source paper). The statement “jobs most at risk are non-unionized” is an interpretation requiring labor-market nuance.

**Research implications:** wage shares, labor substitution/complementarity, productivity, job transitions, consumer demand, sector relative value, AI capex cycle; avoid naive mechanical “AI exposure -> stock return” forecasts.

### 4.3 “A painful epiphany: expect lower real Sharpe ratios”

Presentation shows asset classes plotted by historical real return and risk and challenges the persistence of historic U.S. equity/stock–bond favorable returns. Possible response options cited: factor risk, illiquid assets, active management and leverage. **Higher nominal Sharpe or leverage is not a free lunch**, and illiquidity can conceal rather than eliminate volatility.

In research, forecast forward real returns conservatively; stress lower factor premia and trading capacity. No guarantee next decade resembles a selected historical benchmark.

### 4.4 “The diversifying power of bonds likely to reduce”

Rolling ten-year stock–bond return correlation charts for U.S./U.K. show significant historical variation, with later parts of sample near/below zero. Slide challenges 60/40's permanent status as a passive default.

**Point:** correlation and bond duration depend on inflation regimes, monetary credibility and shocks. Re-estimate dynamically; assess rate/inflation tail scenarios and bond-equity drawdown co-movement. An observed negative correlation in the latest plotted interval is **not** proof bonds are always useful or useless.

### 4.5 U.S. exceptionalism: structural supports versus vulnerability

**Case for (visible bullets):** relatively favorable demographics, persistent corporate profitability, geographic/security advantages and home market scale, shareholder/corporate-friendly tax/policy environment.

**Case against (visible bullets):** international institutional backlash, dollar weaponization and alternatives, risk of brain drain at universities, weakening of U.S. soft power, possible energy transition leveling and working-age population shocks.

The presentation concludes exceptionalism is **strategic rather than tactical**, not necessarily ending. These are competing narratives, not trade triggers by themselves.

### 4.6 Government debt and fiscal constraints

Slides plot G7 government-debt-to-GDP (GDP-weighted), U.S. debt-to-GDP, projected U.S. interest expense as share of GDP and major CBO expenditure lines (Social Security, healthcare programs, net interest, discretionary and other mandatory). Presenter argues debt ratios resemble historical stress periods in some metrics.

Model channels: rates × debt stock -> interest expenses; growth and inflation affect denominator; fiscal policy and policy reaction determine paths. **Debt/GDP alone is not a sufficient timing model for bonds, FX or equities.** Use issuance, real rates, maturity profile and investor base.

### 4.7 “Smart beta fees: zero might not be a lower bound”

Historical slide charts selected smart-beta ETFs' fees declining sharply, from high early 2010s levels to significantly cheaper offerings by late 2010s/2020.

**Lesson:** systematic public factors can be commoditized; net performance and implementation capacity become more important than backtested gross premia. Negative fees/subsidized management are possible commercial scenarios but not guaranteed.

### 4.8 “What is risk?”

Slide contrasts **volatility as risk** against **real loss of purchasing power**. It lists active management/idiosyncratic alpha, illiquidity, factor risk, more equity exposure, longer equity holding periods and government bonds with lower risk/return, among options discussed.

**Use:** maintain multiple risk definitions—mark-to-market variance, liquidation risk, capital shortfall, inflation-adjusted drawdown, funding/rollover, liquidity and model uncertainty. Any strategy promising lower volatility by hiding price discovery may merely transfer risk.

### 4.9 LQG seminar calendar in slide [HISTORICAL]

- Nov 11, 2025: evening/hybrid talk **Ilia Bouchouev**, *Lock, Stock and Virtual Barrels: Quantitative Trading in the Oil Market*.
- Dec 9 or Dec 16, 2025: annual general meeting and annual debate (the slide gives alternatives, not finalized date).

These dates are past and are historical references, **not upcoming events**.

## 5. Commodity finance — oil futures versus physical barrels

The oil presentation states financial futures/option barrel-equivalents may trade many multiples of physical daily consumption, and argues futures can lead price discovery. Derivatives turnover cannot be read as unique barrels or available supply; gross contracts can offset and trade repeatedly.

**Research connections:** spot/futures basis, storage constraints, convenience yield, inventory squeeze, shocks to funding and hedging demand, lead-lag/price discovery. Crypo spot-perpetual basis is analogous in *some* mechanisms, but funding/collateral and physical storage differ.

## 6. Actuarial/risk references from textbook index

Screenshot's index is a **topic locator, not a statement of findings**:

- Statistical: Shapiro–Wilk normality test, skewed distribution, standard/stochastic error, seemingly unrelated regressions.
- Simulation/inference: Bayesian methods, bootstrap, stochastic methods and practical confidence intervals.
- Reserves: Chain Ladder link-ratio family, Bornhuetter–Ferguson, Schnieper's model, Clark LDF, separation method, smoothing-type models, Merz–Wüthrich method.
- Regulation: Solvency II capital, technical provisions, contract boundaries, Swiss Solvency Test.
- Long horizon: age-period-cohort, discounting and speed of settlement.
- Historical software mentioned: JAGS, WinBUGS and various reserving tools.

Finance transfers: uncertainty aggregation, extreme loss scenarios, longitudinal model risk and governance; reserving formulas do not become trading signals without reinterpretation.

## 7. Professional skill standard: emulate research disciplines, not proprietary knowledge

User's aspirational roles, preserved with practical tasks:

| Inspiration | Training exercise / deliverable |
|---|---|
| Citadel portfolio management | constrained multi-strategy allocation and gross/net risk budget |
| Citadel senior quantitative analyst | production-quality alpha research with leakage, regime and cost controls |
| Two Sigma research | rigorous historical stress, controls, walk-forward/OOS and experiment tracking |
| Bridgewater risk management | scenario/historical stress, economic exposures, portfolio resilience |
| Renaissance Technologies | exhaustive search for narrow statistical edges with multiple-testing defense |
| Goldman Sachs technical strategist | transparent structure, momentum, volatility, price-level and cross-asset technical work |
| Fundamental research (firm unspecified) | cash flows, valuation, balance-sheet, earnings and business risks |
| AQR factor researcher | multi-factor asset pricing, robustness, cross-sectional signals |
| Bridgewater macro analyst | rates, inflation, fiscal, demographics and global liquidity framework |
| Pershing Square analyst | concentrated position thesis, variant perception, downside and catalysts |
| D. E. Shaw options strategist | volatility surface, Greeks, options structures, execution and hedging |

This table is a **practice curriculum**, not a claim of what any firm's internal processes actually are.

## 8. Quant firm landscape — user-supplied watchlist

The conversation included a subjective employer tier image and the user's fuller target list. **Never present meme ranks or tier lists as objective quality/compensation rankings.** Categorization of the names and spellings below may need verification.

### Personal top-interest names as supplied

Renaissance Technologies (“RenTec”), TGS, XTX Markets; HRT (Hudson River Trading), Radix, Citadel/Citadel Securities, Headlands, Quadrature, PDT Partners, D. E. Shaw, Jump, Jane Street.

### Broader tracked names

Two Sigma, IMC, Voleon Group, G-Research, Xanthum [spelling to verify], DRW, Tower Research, Millennium, Point72, Optiver, Five Rings, SIG, Qube Research & Technologies (Qube RT), Virtu, Squarepoint, Ansatz, Aquatic, Vatic Labs, Arrowstreet, Marshall Wace (appearing in rough note as “Marshall W. engr. gate”, confirm intent), Old Mission, GSA Capital, Schonfeld, AQR, Akuna, Maven Securities, Chicago Trading Company (CTC), Voloridge, Quantlab, Man Group, Capital Fund Management (CFM), ExodusPoint, Verition, Balyasny, WorldQuant, Flow Traders, Belvedere, TransMarket, Gelber Group, Valkyrie, Wolverine, Peak6, Scientech, Group One, XR Trading, DV Trading, Teza and Trexquant.

### Satirical firm-specialty post [SCREENSHOT]

Examples in meme: Citadel Securities broad multiasset; Jane Street ETFs/market making; Jump and Tower low-latency; HRT ML/data; SIG options volatility; Five Rings secrecy; Optiver/IMC options HFT; XTX systematic FX/equities/crypto; Headlands niche futures; DRW options/volatility. **It explicitly labels itself “facetious.”** Use only to generate questions for interviews, not as verified firm descriptions.

### Separate promotional tier screenshot [UNVERIFIED]

S: Renaissance/Jane Street/HRT; A: D. E. Shaw/TGS/PDT; B: SIG/IMC and others; C: Two Sigma/Optiver/DRW; D: Belvedere/Flow/Akuna/Valkyrie; F: Fidelity/Bank of America/Royal Bank of Scotland. This is an arbitrary marketing ranking, mixing asset managers, market makers, prop firms and banks.

### Application planning

Compare by role rather than brand: QR vs QD vs PM vs market making vs risk, programming languages, mathematical focus, data ownership, HFT versus midfrequency, UK work authorization requirements, compensation structure, training, and interview process. Document independently verified facts per employer.

## 9. Academic and project funding leads [UNVERIFIED SCREENSHOT LIST]

The screenshot lists program names and **promotional dollar figures**, not confirmed active eligibility as of Nov 2026. Verify current official websites, country/citizenship rules, deadline, for-profit eligibility, equity conditions, application terms and award status before relying on them.

| Program | Amount described in image | Important qualification |
|---|---|---|
| Activate Fellowship | $100k stipend + $100k R&D, equity-free | deep-tech/program eligibility and location to verify |
| 776 Foundation Fellowship | $100k, young climate founders | climate focus, age and current applications to verify |
| Edge City Grants | $5k–$40k | program specific terms |
| Thiel Fellowship | $200k over 2 years, founders ≤22 | age/eligibility need verification |
| Vercel Open Source | $3.6k credits | **credits**, not cash |
| O'Shaughnessy Ventures Fellowship | $100k equity-free | verify exact program terms and cohort |
| Afore Capital Grants | $1k plus mentoring | verify active rounds |
| Google for Startups Cloud | up to $200k credits over 2 yrs | credits with usage restrictions, not grant |
| Astera Residency | $125k–$250k salary + research budget | **salary/residency**, not grant funding |
| 1517 Fund Medici | $1k | verify eligibility |
| Da Vinci Fellowship | claimed $150k equity-free | verify official program name and funding |

**Links supplied in post** (shorteners are not verified official pages): `https://www.776.org/`, `https://buff.ly/iYGayOr`, `https://buff.ly/GSb0yuM`, `https://buff.ly/A7WgDic`, `https://buff.ly/NZvtoIT`, `https://buff.ly/mF6Y4EJ`, `https://buff.ly/cqYr1DN`, `https://buff.ly/Xbddih7`, `https://buff.ly/MpcNSf6`, `https://buff.ly/JMdGzRz`. Use caution with tracking/redirect links.

Funding is separate from strategy validation. A research grant can support experiments but does not imply market alpha or commercial viability.

## 10. Professional profile/communication screenshot

One screenshot supplied a LinkedIn “About” example of a security-risk-management graduate who described education, internship, domain frameworks (NIS2, GDPR, ISO 27001), transferable analytical skills, desired roles and relevant keywords.

**Reusable structure**, not the person's identity or background:

1. One-sentence professional specialization.
2. Credible evidence: degree, relevant projects, measurable outputs, tools.
3. Most directly relevant domain competencies.
4. Value to a specific team, with limitations described truthfully.
5. Concrete roles sought and availability.
6. Relevant search keywords without excessive unrelated hashtags.

Apply to quant applications with mathematical statistics, stochastic processes, algorithmic research, Python/C++, scalable data engineering, risk/portfolio modeling, backtesting and demonstrable research artifacts. Good signaling is a transparent organization of real work, not exaggeration.

## 11. Cross-topic takeaways

1. **Data source and timestamp correctness dominate model sophistication.**
2. **Cross-disciplinary mathematics is a hypothesis generator**: graph Laplacians, optimal transport, random matrices, SPDEs and control theory are useful only with valid financial observables.
3. **Model choice follows the scientific question**: stochastic volatility for uncertainty, spectral features for periodicity, queue processes for order-book mechanics, control for sequential risk.
4. **Macroeconomic scenarios** belong as stress/factor-state inputs, not unconditional 1-minute trading signals.
5. **External repos** are engineering references to evaluate, not a license to copy unverified performance claims.
6. **Career and funding notes** should be indexed but kept conceptually separate from empirical alpha claims.


# 05 — Research Register, Prioritization, Roadmap & Reusable Master Prompt

> **Purpose:** turn notes into a functioning GitHub research program. A good idea is not a completed experiment. Each idea below should eventually have a GitHub issue, hypothesis, code artifact, data provenance, expected sign/effect, benchmark, costs, confirmatory test and explicit verdict.

## 1. Status taxonomy

| State | Meaning | Promote only when... |
|---|---|---|
| BACKLOG | idea/source captured | specific observable and objective defined |
| SPECIFIED | math, assumption, data and null fixed | data/code reproducible on small synthetic test |
| IMPLEMENTED | reproducible software and synthetic tests | streaming causality validated |
| DISCOVERY | experimental exploration allowed | model, parameters and tests frozen |
| CONFIRMATION | sealed holdout used once with frozen design | significant, practical net edge survives specified tests |
| PAPER | tiny/live-sim exposure or shadow execution | fill/cost assumptions confirmed against actual venues |
| LIVE_CANDIDATE | positive predeclared criteria and risk approval | minimal exposure, kill switches and reconciliation work |
| LIVE | deployed under controlled risk | audited live outcomes and monitoring |
| NEGATIVE | tested, not supported under studied conditions | retain failure notes and precise scope |
| OPEN_MATH | requires proof/identifiability checks before prediction | theorem or counterexample established |

Do **not** promote a screenshot, paper abstract or author's social-media results directly to CONFIRMATION.

## 2. Prioritized experiments — concrete issue candidates

### Foundation and integrity (P0)

**P0-01 — Canonical market-data loader.** Ingest spot one-minute bars for 5–11 assets; timestamps in UTC, missing intervals, overlaps and provenance. Validation: known synthetic gaps/duplicates detected and raw files checksummed.

**P0-02 — Causal feature interface.** `add_market_features(df)` returns only values observable by end of each bar. Test: randomly alter `df[t+1:]`; all features `≤t` unchanged. Special concern: SSA, global extrema and whole-sample detrending.

**P0-03 — Single accounting ledger.** Every run reconciles cash, inventory, fees, mark-to-market, realized P&L and exposure. Test using hand-calculable buy/hold/sell sequences, zero-price-change, partial fills and sign-flipped strategies.

**P0-04 — Cost/venue matrix.** Confirm actual execution venue fee tiers, available order types/symbols, minimum size, spreads, depth and connectivity; include maker non-fill and adverse selection assumptions in simulator.

**P0-05 — Evaluation report.** Equities, Sharpe, Sortino, PF, net bps/trade, max drawdown/duration, allocation, rolling metrics, QQ plot, yearly/monthly heatmaps, regime and asset attribution, full config and data checksum.

**P0-06 — Splits and contamination audit.** Time splits, embargo/purge for overlap, point-in-time features, frozen confirmation sample; count experiment trials and total tuned hyperparameters.

### Intraday alpha (P1)

**P1-01 — Low-volume drop reversal.** At thresholds `-0.3/-0.5/-1%` over `1/5/10/15/30` minutes, examine forward `1–60` minute returns conditional on volume quantiles; compete against unconditional and high-volume drop continuation. Reject if no net bps at realistic latency/cost.

**P1-02 — Detrended price / EMA / Bollinger fade.** Rolling past-only trend and Z-score. Compare `-2→0`, `-2→+2`, `±2–3σ` entries and 5/20/40 MA cross. Baselines sign flip, hold, random entry; split by trend/flat regimes.

**P1-03 — SSA denoised spread.** Test exact Hankel embedding/SVD/hankelization, past-only rank selection, current-point stability; compare standard raw-spread Z, OU and cointegration residual, with both legs and execution constraints.

**P1-04 — Action-like stationary trajectory signal.** Define any “stationary action” feature precisely and independently; trade on divergence/flattening/return to zero only if causal and predictive, benchmark against moving averages/curvature and randomized placements.

**P1-05 — Structure and breakout.** Confirmed local/global extrema, ATH, rising volume on level push, false-breakout absorption. Label pivots only after confirmation delay. Event and holding-time analysis by volatility/liquidity.

**P1-06 — Volume and US-open regimes.** Price moves by minute relative to US session openings versus controls and other regional sessions; adjust for risk-on macro releases and asset composition.

**P1-07 — Jump and turbulence.** 0.3–0.5% shock clustering, arrival intensities and conditional sign persistence; compare predictive survival to trivial jump-autocorrelation model.

**P1-08 — Spot/futures/basis lead–lag.** Synchronized price series and executable delay; test funding/basis predictability, BTC→alts propagation and cross-venue gaps; reject if reaction happens before orders could be placed.

### Market states and uncertainty (P1/P2)

**P1-09 — Baseline market-state engine.** Direction, volatility, breadth, liquidity and uncertain label; calibration tests, next-state transition probabilities. Compare to rolling vol and sign persistence.

**P1-10 — GARCH family comparison.** EWMA, historical, Parkinson, RS, Yang–Zhang vs ARCH/GARCH/EGARCH/GJR and stochastic-volatility option. Predict log realized variance and realized tail behavior across horizons and assets; proper scoring.

**P2-01 — Q-variance challenge.** Reproduce empirical conditional parabola independently; assess universality across asset classes/time horizons; simulate competing continuous-time models; document whether coefficient is robust.

**P2-02 — Factor uncertainty.** Rolling factor residual covariance, loading stability and forecast dispersion. Does it predict cross-asset drawdowns after controlling for realized volatility?

**P2-03 — Information-theoretic regimes.** Sample-corrected entropy, MI, NMI, transfer entropy, KL/JSD to reference distribution; test state transitions, not just visualization.

**P2-04 — Dynamic graph risk.** Asset network centrality and Laplacian spectral features; predict correlation convergence, breadth/crash risk; compare raw equal-weight correlations.

**P2-05 — Wasserstein distribution shift.** `W_1/W_2` return distribution drift versus KS/MMD/volatility change; target a *future* regime break; bootstrap intervals.

**P2-06 — Spectral / periodic structure.** Spectrogram, autocorrelation, wavelets, SSA, Hurst and spectral entropy; test true predictive horizons against surrogate and randomized seasonality controls.

**P2-07 — Representation models.** PCA -> GBDT/TCN/LSTM -> contrastive latent market representation -> Kronos baseline, equal data/splits. Only advance if signal net economic value improves.

### Microstructure and portfolio control (P1/P2)

**P1-11 — Queue imbalance and depletion.** Implement first-passage toy model and boundary tests; train/calibrate empirical order-book next-move classifier. Measure calibration, fillability, net returns.

**P2-08 — Hidden-liquidity identification.** Identify parameters only with extra observations/assumptions (trades, replenishment, cancellations), show non-identifiability when using one probability statistic.

**P2-09 — Absorption/void test.** Separate high market-order flow absorbed by resting liquidity versus thin-book level-skipping; event studies controlling spread, volatility, depth.

**P1-12 — Inventory and position allocation.** Fixed weight -> vol target -> constrained multi-alpha mean-variance -> CVaR/risk budgets; compare net portfolio return and exposure stability with no alpha selection leakage.

**P2-10 — Dynamic control.** Bellman/MDP or receding-horizon solution for target orders/inventory; simulate with conservative fill model and simple policy benchmarks; no RL until fill model validated.

**P2-11 — Stochastic posterior uncertainty.** BlackJAX/HMC/SMC or simpler Bayesian approximations for uncertainty in volatility/regime; compare calibration and business outcomes versus deterministic filter.

**P2-12 — Option-MM decomposition and implied vol inversion.** Where options data/permissions exist, verify quote-to-IV numerical inversion, Greeks, variance-risk carry and hedge P&L. “Fast near-closed IV” social post requires independent reproduction.

### Wider mathematics/long horizon (P3)

**P3-01 — SPDE existence and numerical stability.** Formalize a genuine financial SPDE; check applicability of regularity assumptions and discretization theorem before simulation claims.

**P3-02 — Rough paths and branched neural RDEs.** Equal-compute predictions vs TCN/LSTM. Test whether iterated-integral features add skill after strong baselines.

**P3-03 — Weight spectrum and model generalization.** Test layer eigenvalue metrics across seeds/model sizes and forward periods; compare normal validation score.

**P3-04 — Multiple-agent game/control.** Test whether alpha-potential game optimization or simple equilibrium approximations provide a real benefit for inventory competition; require a believable multi-agent market simulator.

**P3-05 — Path-integral/action analogy.** Develop a precise action and prediction, examine dimensional consistency and relation to known optimal control; no claim of quantum financial dynamics.

### Non-alpha backlog

**N-01 — Public-resource assessment:** audit code quality, licenses, dependencies, data contracts and timestamp fidelity for Qlib, Kronos, TradingAgents, WorldMonitor, BlackJAX Sampling Book and QF-Lib.

**N-02 — Employment/communication assets:** targeted resume and clean GitHub research proofs for quant research, development, market making and risk paths.

**N-03 — Funding programs:** independently verify official terms for grant/residency programs; separate cash awards, credits, salaries and cohort restrictions.

**N-04 — Macro regime observations:** reproduce seminar debt, inflation, demographics, bond-equity correlation and productivity data, distinguishing forecasts from historical facts.

**N-05 — External results audit:** reproduce sample five-model high-Sharpe screenshot only if original code/data and rules are obtainable; otherwise label illustrative/unverified.

## 3. Measurable pass/fail criteria (precommit before test)

Use a rule with economic and statistical thresholds rather than a vague “seems profitable.” An example candidate acceptance contract:

```yaml
experiment: P1-01
question: Does a low-volume down jump mean-revert after costs?
assets: [BTCUSDT, ETHUSDT, SOLUSDT]
discovery_period: must_be_specified
validation_period: must_be_specified
sealed_period: must_be_specified
signal_time: after_close_of_event_bar
execution: market_or_limit_with_explicit_queue_simulation
fees: per_venue_verified
holding_horizons_bars: [1, 5, 15, 30, 60]
benchmarks: [random_entry, sign_flip, unconditional, momentum_continuation]
primary_metric: net_bp_per_trade
secondary: [max_drawdown, sharpe, fill_rate, costs, turn_over]
confidence: blocked_or_clustered_bootstrap
multiple_tests: log_every_experiment
pass_rule: precommitted_positive_net_edge_plus_robustness
reject_rule: fails_holdout_or_execution_sensitivity
```

The specific positive threshold must be chosen **before** seeing confirmatory performance; do not invent a universal bps cutoff. Use confidence intervals and economically relevant effect size jointly.

## 4. One-week, one-month and long-horizon sequencing

### First week: make the research reliable

- Build common loaders/schemas on a handful of symbols; catch missing bars and look-ahead.
- Make zero-cost and realistic-fee accounting agree with hand calculations.
- Register 3–5 simple signals and implement a single benchmark scorecard.
- Log known-negative/insignificant results as seriously as winners.

### Weeks 2–4: decisive alpha comparisons

- Test basic price/volume features and reversion vs momentum on multiple assets.
- Measure rolling regime-dependent results and whether regimes can be known at decision time.
- Run SSA spread signal with causality and naive spread controls.
- If order-book data exist, test empirical depletion; if not, prioritize candles/volume and avoid claiming hidden-order detection.
- Freeze one confirmatory period and preserve timestamp provenance.

### Months 2–3: portfolio and execution

- Integrate risk budgets, position constraints, cross-strategy netting and inventory controls.
- Build simulated maker/taker order engine and compare with venue paper fills.
- Compare realized volatility forecasts, GARCH family, graph/network features, and information-theoretic state variables.
- Implement automatic nightly/weekly P&L attribution and research-status report.

### Long-term: expand mathematical depth

- Rough paths, continuous-time models, Bayesian posterior inference, nonlinear dynamics, stochastic optimal control, game-theoretic multiagent extensions and rigorous SPDE work—only when a clearly stated limitation of the simpler platform motivates them.

## 5. Hypothesis note template (copy to `research/ideas/ID.md`)

```markdown
# ID — Concise title

Status: BACKLOG
Priority: P1
Created: YYYY-MM-DD
Owner: ...
Source: screenshot / paper / user hypothesis / observation

## Question and economic mechanism
What specific result must be true for an executable edge?

## Mathematical specification
Variables, equations, units, assumptions, boundary cases.

## Data and availability
Symbols, venue, timestamps, update frequency, lookback and legal access.

## Competing explanations and negative controls
Random entry, opposite side, seasonality, price beta, volatility clustering, delays.

## Experimental protocol
Construction, horizon, costs, time splits, controls and test statistic.

## Anticipated disproof
Under what pattern of results should this idea be dropped?

## Results
Discovery / frozen validation / sealed confirmation, all attempts.

## Final assessment
VERIFIED MATH? EMPIRICALLY SUPPORTED? PROFITABLE NET? OPERABLE LIVE?

## Next action
Explicit test, owner, repo path and due date.
```

## 6. Rigorous master research prompt — expanded from user-supplied six phases

The user's notes identify six phases: **plan first**, **parallel cited research**, **force field-level synthesis**, **turn synthesis into data**, **independent verification**, **deliver two forms**. Below is a reusable expanded prompt. This is an authored research procedure, not a claim that every tool supports parallel workers or interactive dashboards.

```text
ROLE
You are a senior quantitative research lead and skeptical methodological reviewer.
Produce an accurate, falsifiable, citation-disciplined review and research plan.
Optimize for correctness, usefulness and reproducibility, not length or persuasion.

BRIEF
TOPIC: {{precise question}}
AUDIENCE: {{e.g. quantitative PM, ML researcher, risk committee}}
DECISION: {{what practical action the reader must choose}}
TIME WINDOW: {{e.g. last 5 years plus foundational results}}
QUANT LENS: {{e.g. stochastic processes, econometrics, microstructure, control}}
DEPTH: {{fast / standard / exhaustive}}
DATA ACCESS: {{specified sources, permissions, publication timestamps}}
OUTPUTS: {{Markdown article + evidence register/CSV; dashboard only if feasible}}

PHASE 1 — PLAN BEFORE SEARCH
Split the topic into 4–8 non-overlapping strands that cover the full question.
For each strand state questions, relevant data, theory, assumptions and deliverables.
Write an initial hypothesis map and explicitly define the exclusion boundaries.

PHASE 2 — GATHER PARALLEL EVIDENCE WITH TRACEABILITY
Research each strand independently when tools/resources permit.
For each source capture:
  [title, author, year, URL/DOI, publication date, study type,
   question, data, methods, assumptions, equations, actual findings,
   reported uncertainty, limitations, replication availability, confidence].
Keep not-opened or inaccessible sources in an UNVERIFIED list.
Never fabricate citations, numeric estimates or source access.
Do not rely solely on abstracts if full claims require methods/appendices.

PHASE 3 — SYNTHESIZE THE FIELD
Separate consensus, disagreements, partial agreement, research gaps,
contradictory evidence, known impossibility results and recent breakthroughs.
For every popular claim distinguish theorem, empirical estimate,
mechanism hypothesis, simulation and sales/marketing assertion.
Explicitly list assumptions that change the conclusion.

PHASE 4 — TURN SYNTHESIS INTO DATA
Create a machine-readable source register and a hypothesis/experiment matrix.
Provide normalized units, time scales, benchmark definitions and uncertainty.
Show a decision table: approach, supporting evidence, caveat, cost,
required data, known failure, minimum follow-up experiment.

PHASE 5 — VERIFY INDEPENDENTLY
Check primary sources and mathematical identities, re-derive central formulae,
reconcile contradictory numbers, inspect tables against text and verify links.
Run a toy implementation, unit check or synthetic simulation when feasible.
Check selection bias, overfitting, point-in-time integrity and cost assumptions.
List what remains unverified rather than concealing it.

PHASE 6 — DELIVER TWO FORMS
A. Plain-language but mathematically honest article, including executive
   conclusion, formulas, evidence, counterarguments and decision rules.
B. Compact, sortable dashboard/data register, if tools support it; otherwise
   CSV/Markdown tables with equivalent factual content.
Include references, assumptions, negative findings, confidence and next actions.

MANDATORY QUANT FINANCE GUARDRAILS
- No claim of trading profitability without net-of-cost OOS evidence.
- No inference of causality from correlation or predictive association alone.
- Keep physical- and risk-neutral probability measures distinct.
- Distinguish a market label computed with hindsight from a live forecast.
- Make every feature causal and every reported performance figure reproducible.
- Prefer the simplest model that answers the question.
- Treat unsupported personal/industry claims as unverified.
```

## 7. Institutional workflow as a research review board

A multi-agent research workflow can be adapted without granting an LLM authority over capital:

1. **Data and provenance analyst** verifies datasets/time stamps.
2. **Mathematical analyst** derives and boundary-checks models.
3. **Alpha analyst** proposes measurable experiments.
4. **Skeptical researcher** designs adversarial baselines and selection corrections.
5. **Execution analyst** estimates venue fees, spread, fills and operational feasibility.
6. **Portfolio/risk analyst** evaluates exposures, capital and tail risk.
7. **Independent audit** checks cash reconciliation, code reproducibility and holdout integrity.
8. **Decision owner** accepts/rejects research; live trading changes require separate risk controls.

This echoes the modularity of Qlib and TradingAgents without claiming that multi-agent discussions themselves provide empirical evidence.

## 8. The compact final principle

A candidate edge becomes defensible when it has: **(i) an explicit hypothesis; (ii) a causal observable at time of trade; (iii) a fair null model; (iv) positive stable net economics under realistic costs; (v) valid portfolio/risk constraints; and (vi) an independent replication.** Keep all six in one research file.


# Complete Research Compendium — Single-File Edition

This concatenates the five detailed note sheets for single-page GitHub reading. The five split documents are canonical; edit them first, then regenerate the single-file edition.

# 01 — Mathematical Foundations, Model Assumptions & Research Method

> **Purpose:** capture the mathematics referenced across the screenshots, what each theory actually guarantees, what it does *not* guarantee, and how it might lead to falsifiable research in finance, market microstructure, learning or physics.

**Related files:** [Market states and microstructure](02_MARKET_STATES_MICROSTRUCTURE_AND_STRATEGY_RESEARCH.md) · [Portfolio/control/validation](03_PORTFOLIO_CONTROL_EXECUTION_OPTIMISATION_AND_VALIDATION.md) · [Experiment register](05_RESEARCH_REGISTER_ROADMAP_AND_MASTER_PROMPT.md)

## 1. Scientific working philosophy

### Skepticism without paralysis

User's original formulation, edited for clarity: quantitative researchers should be pessimistic about unsupported claims, guided by mathematical reasoning, and aware that mathematics itself is riddled with assumptions. Identify those assumptions. Stay curious. Avoid dogmatism. Too much distrust can cause a person to shut out learning, collaboration, and useful contradictory evidence. Pessimism is a *guide to method*, not a personality trait.

A practical workflow:

1. Express the claim unambiguously: what variables, horizon, units, state and trade action?
2. Write assumptions that make the derivation meaningful. Which assumptions are observable or testable?
3. Derive mathematical consequences, including limiting and pathological cases.
4. Separate a model that fits historical observations from a useful causal or probabilistic model.
5. Construct the cheapest decisive counterexample and null benchmark.
6. Test on discovery data; freeze design; confirm on unseen data.
7. Report negative findings with the same care as positive findings.
8. Revise beliefs instead of defending prior work.

### Research claims must be separated

- **Mathematical theorem:** an implication of hypotheses; not automatically a description of real markets.
- **Statistical pattern:** an observable regularity with uncertainty; not necessarily causal or stationary.
- **Economic mechanism:** a proposed causal explanation; not necessarily profitable.
- **Trading rule:** a policy that can be executed after constraints and costs; not necessarily profitable even if predictive.
- **Validated strategy:** positive, robust net economic performance on leakage-controlled independent data; still may decay live.

### Limits and negative results

Negative results worth archiving: proofs of non-identifiability; structural impossibility theorems; signals fully explained by spread/costs; models that only work after future data has leaked; performance limited to one date/asset or narrow parameter value; cases where higher model complexity does not improve a simple baseline.

The images argue research incentives may undervalue negative findings, cross-disciplinary analogy and non-constructive existence proofs. These are **methodological prompts, not evidence for claims that private institutions possess undisclosed decades-ahead mathematics**.

## 2. Basic stochastic process notation

For an Itô diffusion,

$$
 dX_t=b(t,X_t)\,dt+\sigma(t,X_t)\,dW_t,
$$

where drift describes conditional mean infinitesimal change and diffusion describes stochastic variation under an assumed probability model. With jumps, introduce a compensated or ordinary jump measure depending on the decomposition desired. For market prices, specify measurement noise, discreteness, stops, time changes, volatility and whether state is observed/latent.

Distinguish:
- discrete bar returns versus instantaneous continuous-time returns;
- realized historical variance versus conditional forecast variance;
- predictable drift versus observed finite-sample trend;
- risk-neutral probabilities used for pricing versus physical probabilities used for trading;
- existence, uniqueness and numerical stability versus statistical identification and calibration.

### Fundamental existence and identifiability questions

1. Does a solution exist and is it unique under the stated coefficients/noise?
2. Are moments finite and does the solution explode?
3. Is the discretization convergent at the desired sampling rate?
4. Can parameters be identified from available data?
5. Are estimated parameters stable across assets, years and regimes?
6. Does inference have sufficient effective observations after serial dependence?

## 3. Parabolic Anderson SPDE and regularity structures [PAPER]

**Reference:** Ajay Chandra, Guilherme de Lima Feltes and Hendrik Weber, *A priori bounds for 2-d generalised Parabolic Anderson Model* / published version *A priori bounds for the generalised parabolic Anderson model*, [arXiv:2402.05544](https://arxiv.org/abs/2402.05544), published in *Communications on Pure and Applied Mathematics* (2026).

Representative SPDE:

$$
(\partial_t-\Delta)u=\sigma(u)\xi.
$$

Here `u` is a stochastic field, `Δ` a spatial Laplacian, `σ` a state-dependent coefficient, and `ξ` an irregular driving distribution (not an ordinary smooth function). Classical multiplication may be ill-defined. Regularity structures lift such objects into a mathematically controlled setting.

The work establishes a priori estimates implying **non-explosion and polynomial-in-time growth** and global well-posedness for the specified 2-dimensional generalised parabolic Anderson model on a torus under its regularity/lifting assumptions, with other SPDE applications. **It does not prove that any proposed rough-volatility or infinite-factor financial model is stable.**

**Research questions:** If using an SPDE for option surfaces, stochastic volatility fields or latent factor curves, specify space/time domain, noise distribution, functional space, boundary conditions and relevant existence/uniqueness bounds *before* trusting large-scale simulation.

## 4. Rough path theory, path signatures, neural differential equations

### Why paths matter

Order flow, returns, volume, volatility and liquidity are observed as paths. A path's ordered geometry may encode information lost in averages, histograms, correlation coefficients and even sets of fixed lags.

A controlled differential equation is conceptually

$$
 dY_t=V(Y_t)\,dX_t.
$$

When `X` is too irregular for classical Riemann–Stieltjes integration, **rough path theory** adds iterated-integral information that can define a solution under suitable assumptions.

A path signature begins

$$
S(X)_{s,t}=\left(1,\int_s^t dX,\int_{s<u_1<u_2<t} dX_{u_1}\otimes dX_{u_2},\ldots\right).
$$

- Higher-order terms capture interactions and ordering among channels.
- Requires careful treatment of normalization, truncation order and computation cost.
- Not automatically predictive; sometimes ordinary lag features are equally good.

### Branched neural rough differential equations (B-NRDEs) [SCREENSHOT]

The ICML 2026 social post depicts a log-ODE solver for a branched rough differential equation: lift input control to a branched rough path, take log-signature in an appropriate Hopf algebra, combine vector fields, integrate a local ODE to update latent state.

A pictured expression (notation adapted) is

$$
L_{s,t}=\sum_{p\in\mathcal B^{\mathrm{prim}}_{\mathcal H}}\langle p,\lambda_{s,t}\rangle F_{\mathcal W}(p).
$$

**Candidate experiment:** identical input features and causal splits for (a) linear regularized model, (b) boosted trees, (c) TCN/LSTM, (d) neural CDE/RDE or signatures. Compare predictiveness *after* transaction costs, not just training loss.

**Correction:** neural ODEs and rough paths are related but not “the same object”; a neural ODE normally uses regular time dynamics and a rough differential equation handles a richer irregular driver.

## 5. Feynman path integrals and stationary action

The screenshot describes a quantum transition amplitude

$$
\mathcal A(B\leftarrow A)=\int_{q(A)=A}^{q(B)=B}\mathcal Dq\,e^{iS[q]/\hbar}.
$$

Paths contribute complex phases according to the action. Near stationary-action trajectories, nearby phases can interfere constructively; away from stationary action, highly oscillatory contributions may cancel in suitable approximations. Observable probability is related to the squared modulus of an appropriate amplitude.

**Important:** this is quantum-mechanical theory, not evidence that prices obey the Feynman path integral or follow a mechanically optimal trajectory. A financial “action” requires an explicit definition of state, units, constraints, physical/statistical interpretation and an independent empirical prediction.

**Candidate research (exploratory only):** define a functional for a financial path, e.g. penalizing acceleration, variance, deviation from some price/volume path, or execution cost; compare its minima and residual with simpler smoothing/optimal-control baselines. Avoid imposing future endpoints when using it to trade.

## 6. Fourier, spectral and periodic-signal analysis

For an integrable signal, the Fourier transform decomposes frequency content:

$$
\hat x(\omega)=\int x(t)e^{-i\omega t}\,dt.
$$

Possible market uses: intraday seasonality, volume cycles, oscillatory mean-reversion, spectral coherence, cross-spectral lead–lag, filtering, detection of changing dominant periods and non-periodic noise.

**Do not infer a stable tradable cycle from a large periodogram peak alone.** Financial series are nonstationary and heteroskedastic; spectral leakage, aliasing, multiple testing and sample-window choice are central risks.

Procedure: transform log returns or defensibly detrended level, compare with surrogate series preserving volatility clustering, use rolling or multi-taper estimates, avoid centered/zero-phase filters in live simulations, verify forward predictability.

Additional candidate methods: STFT, wavelets, Hilbert transforms, SSA, autocorrelation, seasonal regressions and spectral entropy. Each has trade-offs in localization and causality.

## 7. Stationarity, persistence and structural features

- **ADF test:** null of a unit root, conditional on regression lag/deterministic terms; rejection is not proof of all kinds of stationarity.
- **KPSS:** null of a selected form of stationarity; pair with ADF with care.
- **Hurst exponent:** a scaling statistic whose estimate is sensitive to method and nonstationarity. `H<0.5` is not sufficient proof of profitable mean reversion.
- **Autocorrelation:** linear temporal dependence; robust inference needed under heteroskedasticity and overlapping returns.
- **ARCH LM test:** tests for autoregressive conditional heteroskedasticity in residuals.
- **Skewness, excess kurtosis:** marginal distribution shape, sensitive to outliers and finite samples.

Price levels, log prices, returns, spread residuals and volume are different mathematical objects. Test each separately. Detrending with the full sample uses future information and cannot be used directly as a causal trading feature.

## 8. Graphs, diffusion and the graph Laplacian [MATH]

Given a symmetric nonnegative weighted adjacency matrix `A` and diagonal degree matrix `D` with `D_ii=Σ_j A_ij`, the graph Laplacian is

$$
L=D-A,\qquad (Lf)_i=\sum_j A_{ij}(f_i-f_j).
$$

Masses connected by springs give a mechanical picture: restoring force `-Lf` pulls adjacent displacements toward one another. Graph heat dynamics are

$$
\frac{df}{dt}=-Lf,\qquad f(t)=e^{-tL}f(0).
$$

For positive symmetric weights, `f^T L f = (1/2)Σ_ij A_ij(f_i-f_j)^2 ≥0`. A real financial graph may be directed, signed or time-varying, requiring alternate Laplacians and stability checks.

**Market applications:** asset graph from correlations, partial correlations, normalized mutual information, lead–lag causality candidates or actual liquidity connections; spectral gaps/community structure; diffusion of cross-asset shocks; central vs peripheral allocations; topological change-point features. Raw correlation is not causal transmission.

## 9. Information theory for market regimes

**Paper seen in screenshots:** Miquel Noguer i Alonso, *Financial Information Theory* (dated Nov 20, 2025). The screenshot claims applications to regime detection, efficiency diagnostics, entropy-adjusted VaR, diversification and S&P 500 data from 2000–2025. Treat comparative performance claims as [SCREENSHOT] until independently reproduced.

Entropy:

$$
H(X)=-\sum_x p(x)\log p(x).
$$

KL divergence (not symmetric):

$$
D_{KL}(P\Vert Q)=\sum_x p(x)\log\frac{p(x)}{q(x)}.
$$

Mutual information:

$$
I(X;Y)=\sum_{x,y}p(x,y)\log\frac{p(x,y)}{p(x)p(y)}.
$$

Transfer entropy (schematic directional conditional MI):

$$
TE_{X\to Y}=I(Y_{t+1};X_t^{(k)}\mid Y_t^{(l)}).
$$

- **MI** detects nonlinear dependence, not causal direction.
- **Normalized MI** is definition-dependent: state your normalization and estimator.
- **Transfer entropy** is directional predictive dependence conditional on chosen history, not evidence of causality unless assumptions exclude confounding.
- Discretization, kernel/binning, nearest-neighbour estimation, lookback and bias corrections matter especially for high-frequency data.

**Proposed experiments:** crypto return entropies across horizons; MI/conditional MI among BTC, ETH and alts; transfer entropy and price response; rolling KL/Jensen–Shannon divergence to a historic regime distribution; incremental forecasting gain after volume, trend and volatility controls.

## 10. Wasserstein optimal transport, entropy gradient flow

Wasserstein-2 distance for probability measures `μ,ν` with finite second moments:

$$
W_2^2(\mu,\nu)=\inf_{\pi\in\Pi(\mu,\nu)}\int\|x-y\|^2\,d\pi(x,y).
$$

Entropy functional (relative to an appropriate reference measure) is

$$
\mathcal F[\rho]=\int\rho\log\rho\,dx.
$$

Under suitable conditions, **gradient flow** of entropy in Wasserstein space produces the heat equation

$$
\partial_t\rho=\Delta\rho.
$$

This is a deep mathematical link between transport, diffusion, optimization and entropy, not evidence of stationary asset prices.

**Experiments:** distance between rolling return/volume factor distributions and a reference; optimal transport for regime transition diagnostics; compare with simpler KS, energy distance, Cramér–von Mises, covariance shifts and MMD. Use identical estimation windows, sample sizes and backtest splits.

## 11. Langevin dynamics, posterior sampling, stochastic gradients

The second-order/underdamped Langevin SDE shown is

$$
\begin{cases}
 dX_t=V_t\,dt,\\
 dV_t=-\gamma V_t\,dt-\nabla U(X_t)\,dt+\sqrt{2\gamma/\beta}\,dW_t.
\end{cases}
$$

Velocity can help explore correlated targets; friction, mass matrices, temperature, step size, discretization bias and multimodality determine behavior. A sketch can show trajectories, but does not establish mixing correctness.

The screenshot's **BlackJAX Sampling Book** lists: contour stochastic-gradient Langevin dynamics, cyclical SGLD, Pathfinder, periodic orbital MCMC, tempered sequential Monte Carlo, inner-kernel tuning for SMC, comparisons of SMC and persistent sampling, microcanonical Langevin Monte Carlo, analysis of MCLMC runs, change of variables in HMC, elliptical slice sampling for Gaussian regression and Bayesian regression with latent Gaussian sampling.

Canonical resource: [blackjax-devs/sampling-book](https://github.com/blackjax-devs/sampling-book).

**Applications:** Bayesian volatility/state model parameter posterior, posterior predictive uncertainty, robust portfolio weights integrating posterior uncertainty, change-point models. Distinguish calibrated posterior uncertainty from sampling algorithm numerical error. Run convergence diagnostics, multiple chains, effective sample size, R-hat, predictive checks.

## 12. Neural network weight spectra and statistical mechanics

The screenshot attributed to Charles H. Martin proposes layer-quality metrics through a derivative of a generating/free-energy-like quantity and a Harish-Chandra–Itzykson–Zuber integral. Exact paper metadata and interpretation are **not independently verified here**; avoid overinterpreting the cropped equation.

Useful general questions: whether Hessian/weight singular-value spectra, stable rank, heavy-tail exponents or spectral norms predict generalization beyond in-sample loss. Compare to sharpness-aware and simple validation-based methods, controlling for architecture and layer scale.

**Avoid:** asserting a direct analogy between statistical-mechanical phase transitions and observed market regime transitions without deriving observables and falsifiable predictions.

## 13. Existence proofs, construction, and cross-field analogy

- Brouwer fixed-point theorem, Nash embedding and similar results establish existence under mathematical hypotheses; they do **not** guarantee efficient computation or usable finite-data estimators.
- Non-constructive results can motivate approximate numerical algorithms, but complexity, conditioning and practical constraints decide usability.
- Analogy map: rough paths ↔ irregular financial signals; first-passage theory ↔ queue depletion; statistical mechanics ↔ interacting agents; control theory ↔ inventory/portfolio; filters ↔ hidden state; graph theory ↔ asset networks; optimal transport ↔ distribution shifts.
- Be careful with historical anecdotes (e.g. “Einstein used geometry already available for 180 years”). Geometry predating general relativity is true in broad outline, but the slide's precise time-span is not itself a validated historical claim.

### General framework boundaries

Black–Scholes assumes a particular market model. Smile/skew findings motivate stochastic volatility, local volatility and jump extensions. Rough volatility is a further modeling family; none is an all-purpose replacement. State **which** observed feature or pricing objective each model addresses and compare fit versus implementation burden.

## 14. Alternative gravity and cosmology materials [SEPARATE / SPECULATIVE]

A screenshot contrasted Pythagoras, Newton, Lagrange, Einstein, Noether and an alternative “WaveCode” description of structured space and conserved tension. Treat purported contradictions such as “GR breaks global symmetries,” “energy is not conserved,” or “string theory is necessary” as **simplified or contested claims**, not established physics.

Technical distinction: in general relativity local covariant conservation `∇_μ T^{μν}=0` holds, but a global scalar energy can fail to be canonically defined in generic spacetimes lacking time-translation symmetry. The issue does not refute GR. Noether's theorem connects continuous symmetries to conserved currents in systems with the relevant action symmetries.

Keep any alternative cosmic-expansion/dark-matter hypothesis in a *separate scientific repository* with explicit equations, conserved observables, predictions against ΛCDM/GR and datasets. Do not contaminate the financial backtest with metaphorical physics.

## 15. Research protocol in one page

**For every proposition**: `ID | Question | mechanism | assumption list | math | observable data | controls | test | predicted sign/effect size | null | confirmatory split | result | limitations | status | next test`.

**For every data transform**: provide code, timestamps, estimator definition, window length, boundary handling, scaling, NaN policy, look-ahead audit.

**For every numerical model**: theory checks, synthetic tests with known ground truth, calibration uncertainty, repeatability and failure modes.

**For every strategy**: explicit signal/entry/exit/position/fees/slippage/latency/fill rules; net P&L; multiple comparisons correction; out-of-sample holdout; stress; trade/no-trade baseline; negative result archive.


---

# 02 — Market States, Microstructure, Signal Processing & Alpha Hypotheses

> **Goal:** turn the images' quantitative insights and the user's ideas into separately testable modules: state inference, volatility, order-book behavior, spread/structure analysis and strategies. Nothing here is a verified profitable strategy.

## 1. Research universe and data specification

### Intended universe

- **Crypto spot**: core BTC/ETH plus liquid alts; start with 5–11 verified symbols, expand toward 20–30+ once liquidity and data correctness are established. One-minute OHLCV data are a useful research base; they cannot reconstruct full intrabar queue states.
- **Optional futures/perpetuals**: mark price, index, futures price, basis, funding, open interest, liquidation events and matched timestamps.
- **Cross-venue price discovery**: Binance spot/futures versus execution venue (e.g. Revolut X); check quote conventions, genuine latency, venue access and trading feasibility.
- **Market microstructure**: best bid/ask, depth ladder, trades with aggressor flags (if available), additions/cancellations, book messages, trade IDs, sequence counters and snapshots.
- **Macro/exogenous**: FX, gold, rate curves, treasury yields, equity indices, credit proxies, US opening sessions, news/surprise information with point-in-time release timestamps.
- **Physical-market analogy**: oil storage capacity utilization, inventory, futures term structure, convenience yield, contango/backwardation. Do not treat these as identical to exchange crypto order-book depth.

### Data contract

```yaml
asset: BTCUSDT
venue: example_venue
frequency: 1m
timezone: UTC
bar_timestamp_rule: end_exclusive
fields: [open, high, low, close, volume]
additional_fields: [quote_volume, n_trades, taker_volume]
record_quality: [is_missing, is_stale, is_duplicate, is_outlier]
corporate_actions_or_contract_changes: null
availability_time: explicit
raw_source_checksum: required
```

Research must distinguish transaction time, event time, data receipt time and first time usable by a real strategy. Backtesting on data published only later introduces look-ahead even if file rows are chronological.

## 2. State model: multiple axes, not one label

An actionable market description can be a **joint or factorized posterior** of distinct axes rather than one label:

| Axis | States / continuous metrics | Observables |
|---|---|---|
| Direction | up, down, flat, undecided | slopes, trend t-stat, directional persistence, returns |
| Volatility | low, medium, high; forecast distribution | EWMA, GARCH, realized/range variance, volatility of volatility |
| Mean reversion | fast/slow/absent; half-life | residual autocorrelation, AR coefficients, Ornstein–Uhlenbeck fit |
| Turbulence | calm, discontinuous, jump clustering | standardized jumps, cross-asset covariance breaks, tail risk |
| Liquidity | deep/shallow, balanced/imbalanced | spreads, depth, queue depletion, market impact, replenishment |
| Breadth | broad/narrow participation | fraction of assets rising, above MAs, volume diffusion |
| Cross-asset network | concentrated, fragmented, synchronized | graph centralization, clustering, spectral gaps, correlation shifts |
| Macro | growth/inflation/liquidity/policy conditions | publication-timestamped data and derivatives responses |
| Market structure phase | candidate phase 0–4 | ATH, global/local extrema, range, breakout/retracement logic |

### Proposed output schema

```json
{
  "as_of_utc": "YYYY-MM-DDTHH:MM:SSZ",
  "symbol": "BTCUSDT",
  "direction": {"label": "undecided", "probs": {"up": 0.35, "down": 0.31, "flat": 0.34}},
  "volatility": {"label": "medium", "probs": {"low": 0.20, "medium": 0.55, "high": 0.25}},
  "liquidity": {"label": "unknown", "confidence": null},
  "mean_reversion": {"strength": null, "half_life_bars": null},
  "jump_intensity": null,
  "breadth": null,
  "likely_next_state": null,
  "forecast_horizon_bars": 10,
  "model_version": "example",
  "diagnostics": {"data_coverage": null, "calibration_version": null}
}
```

The numerical probabilities above are **schema placeholders, not predictions**. A retrospective state label must never be reported as a calibrated forecast. Multi-axis probabilities need not multiply independently; estimate dependencies or report marginals honestly.

### Suggested inference ladder

1. Transparent deterministic baseline: rolling trend/volatility and market breadth.
2. Filtered probabilistic model: HMM/regime-switching models with likelihood and persistence.
3. Dynamic state-space or Bayesian filtering: separate latent market state, observation noise and transition uncertainty.
4. Sequence model: boosted trees, TCN/RNN, transformer, contrastive or rough-path representation if incremental skill is demonstrated.
5. Explicit calibration: state probabilities forecast *future* labeled outcomes, assessed with log loss, Brier score, reliability diagrams and transition timing.

## 3. Feature library (non-exhaustive but implementation-ready)

### Price / distribution

- Log returns `r_t=log(C_t/C_(t-1))`, cumulative log return and rolling aggregation.
- Close/open range, high/low range, body/wicks, candle fill, close location within range.
- Skewness, kurtosis, empirical tails, VaR/CVaR, tail exceedances and drawdown histories.
- Rolling linear slope, t-statistic, acceleration/second difference, cumulative slope from anchor, EMA/SMA/KAMA, moving-average spread.
- All-time high, latest confirmed global min/max and local extrema **detected causally**, not using future-centered peak detection.
- Mean-return features at 1–3 specified horizons; simple positive/negative bar counters.

### Trend and reversion

- AR(1) return autocorrelation, volatility-adjusted momentum, trend slope, directional consistency.
- Rolling/expanding Hurst exponent with known finite-sample issues.
- OU half-life for a **stationary residual or spread**, not arbitrary trending prices.
- ADF, KPSS, ARCH LM and change-point probabilities.
- Detrended log price using a **past-only** fit. A regression of all observations from 0 to final `T` cannot be used to generate a past trading signal without leakage.
- Bollinger bands/standard deviation distances, residual z-scores, 0-tangent/flattening of slope and action-like features (research hypotheses, not established finance laws).

### Volume and microstructure

- Volume mean-reversion, surprise = observed/forecast volume, volume imbalance, trade count, acceleration.
- Signed order flow, order-flow imbalance, depth imbalance, replenishment, cancellations, spread, microprice, realized spread, impact and resiliency.
- Cross-venue differences and futures lead/lag after synchronization.
- Time-of-day: session opens, US opening 1–30 minute windows and liquidity cycles (validate conditional probabilities, not just average returns).
- Jump amplitude and jump clustering using robust jump definitions; avoid creating jumps merely by rounding timestamps.

### Volatility and distributional uncertainty

- Close-to-close standard deviation, EWMA variance, range-based Parkinson, Rogers–Satchell, Yang–Zhang.
- ARCH(q), GARCH(1,1), EGARCH, GJR-GARCH; Student-t innovations if appropriate.
- Realized variance from high-frequency returns, volatility-of-volatility, vol term structure, forecast dispersion.
- Spectral entropy, return entropy, MI and conditional MI, transfer entropy, Wasserstein distance between rolling distributions, factor uncertainty.

### Cross-asset/network

- Rolling pairwise or partial correlation; rolling eigenvectors/eigenvalues; covariance shrinkage and common factor loading stability.
- Centrality: eigenvector, degree, closeness, betweenness, PageRank, Katz; k-core and eccentricity.
- Global: clustering, modularity, assortativity, centralization, path length, density, connected components, network similarity over time.
- Signed correlations cannot be naively treated as positive distances or spring stiffness; choose appropriate weight transformations and verify positive semidefiniteness where needed.

## 4. Volatility models and Q-variance

Conditional return model: `r_t=μ_t+σ_t z_t`, innovations with specified distribution.

| Model | Equation / mechanism | What it tests |
|---|---|---|
| ARCH(q) | `σ²_t=ω+Σ_i α_i ε²_(t-i)` | Lagged squared shocks |
| GARCH(1,1) | `σ²_t=ω+αε²_(t-1)+βσ²_(t-1)` | Persistence / clustering |
| EGARCH | Model `log σ²_t` plus signed standardized shock | Asymmetric conditional volatility |
| GJR-GARCH | Add `γ ε²_(t-1) 1{ε_(t-1)<0}` | Negative-shock asymmetry |
| EWMA | `σ²_t=λσ²_(t-1)+(1-λ)r²_(t-1)` | Simple adaptive baseline |
| Stochastic volatility | Latent stochastic variance process | Inference plus variance-of-variance |

**Factor uncertainty index** screenshot: EWMA `λ=0.85`, GARCH(1,1), RV12 and stochastic-volatility estimators show historical time series with common spikes around major turbulence. The chart alone does not establish predictive factor-return power. A proposed factor uncertainty metric should be compared with VIX-like proxies, realized vol and factor covariance instability under predictive cross-validation.

### Q-variance / David Orrell challenge [PAPER / HYPOTHESIS]

Canonical challenge: [github.com/q-variance/challenge](https://github.com/q-variance/challenge). The precise published **empirical fitting relation** described there is

$$
\sigma^2(z)=\sigma_0^2+\frac{(z-z_0)^2}{2},\quad z=\frac{x}{\sqrt T},
$$

where `x` is drift-adjusted log price change for interval `T`, and `z_0` allows asymmetry. Distinguish observed/expected variance **conditioned on period return** from instantaneous conditional volatility in a standard GARCH forecasting model. The competition asks for a continuous-time process reproducing the relation with at most three free parameters; reproducing the plot on one dataset is not enough.

**Research plan:** estimate dependence across coins, stocks/FX if licensed, weekly versus minute-to-daily scales; bootstrap bands; check sampling/selection bias; compare diffusion, jump, stochastic-vol, regime mixtures and known bridge-conditioning effects; use fresh out-of-sample data. A nice parabola is not itself a trading edge.

## 5. Multi-horizon crossing / structural state

A photographed whiteboard appears to use signals at approximate horizons **6, 20 and 60**:

$$
\text{Buy if }g_6<g_{20}\ \&\ g_6<g_{60},\quad
\text{Sell if }g_6>g_{20}\ \&\ g_6>g_{60}.
$$

Exact variable/units are not recoverable from the image. Test on different defined inputs: MA value, detrended residual, slope, momentum and volatility; do not silently label this trend-following. Add exit rules, stops and a flat zone. Include reversed signals and random-entry twins.

### Structural market phases (candidate)

- Phase 0: range formation or undecided after break.
- Phase 1: increasing highs/confirming trend.
- Phase 2: pullback or consolidation.
- Phase 3: lower low/failed breakout or trend exhaustion.
- Phase 4: recovery/new confirmed pivot.

This numbering is a proposed working taxonomy, not an established scientific standard. **Extrema only become actionable when confirmed by available past bars**. Separate discovery description from causal classification.

## 6. Market microstructure: queue diffusion and first-passage probability

Screenshot formulation begins with high arrival rates approximated via a functional CLT:

$$
 N_t\approx \lambda t+\sqrt{\lambda}W_t
$$

(up to scaling of time/point-process intensity) and queue dynamics

$$
\begin{aligned}
 dX_t&=m_Xdt+\sigma_X dW_t^X,\\
 dY_t&=m_Ydt+\sigma_Y dW_t^Y,\\
 dW_t^XdW_t^Y&=\rho\,dt.
\end{aligned}
$$

`X` = best bid queue and `Y` = best ask queue. Screenshot sketches drifts `m_X=h(λ_b-μ_b)`, `m_Y=h(λ_a-μ_a)`, conditional variances including liquidity shift intensity `η`, and (in a symmetric toy model) negative `ρ=-2η/(λ_b+μ_b+2η)`.

Define `u(x,y)=P(ask queue hits 0 before bid queue | x,y)`. For zero drift and equal unit volatility:

$$
 u_{xx}+2\rho u_{xy}+u_{yy}=0,
 \quad u(x,0)=1,\ u(0,y)=0.
$$

In the limiting degenerate case `ρ→-1`, with matched queue diffusion amplitudes and relevant absorption assumptions:

$$
 u(x,y)=\frac{x}{x+y}.
$$

This maps displayed bid depth dominance to an **upward next-price-change hitting probability in an idealized model**. It is not a calibrated probability in a real order book with variable quote size, correlated events, cancellations, hidden queues or multiple tick levels. The screenshot's full arctangent expression should be independently derived and boundary-tested before implementation; do not copy an unverified cropped formula into production.

### Hidden liquidity, asymmetry and non-identifiability

True queues: `B=x+H_b(x,y)`, `A=y+H_a(x,y)`; stylized probability

$$
 p(x,y)=\frac{x+H_b(x,y)}{x+y+H_b(x,y)+H_a(x,y)}.
$$

**Correct rearrangement**:

$$
(1-p)H_b-pH_a=p(x+y)-x
$$

so that, for `p>0`,

$$
H_a(x,y)=\frac{x-p(x+y)+(1-p)H_b(x,y)}{p}.
$$

Thus one observed hitting probability leaves a continuum of possible `(H_b,H_a)` pairs (subject to feasibility constraints). Without order-level information, executed trade data, assumptions, or additional observables, the two functions **are not separately identified**.

State-dependent `H_b,H_a` also changes effective absorption boundaries; a constant shift is not equivalent to a general nonlinear coordinate transformation of the diffusion without accounting for induced dynamics.

### Real-world features and strategy tests

- Queue imbalance `QI_t=(BID_t-ASK_t)/(BID_t+ASK_t)`; track actual depletion and order-book updates.
- Effective spread, microprice and weighted mid; separate realized spread from adverse selection.
- Market buy/sell intensity and cancellations; inferred replenishment; liquidity vacuum after depth withdrawal.
- Event target: next **bid/ask midprice move** versus future return after executable latency; report event time and calendar time.
- Evaluation: reliability bins, Brier, log loss, precision at large imbalance, signed net executed P&L, false signal rates by liquidity state.

### Mechanisms in “Price is a Lie” screenshot

- **Exhaustion:** consuming standing depth makes moving to the next price more likely.
- **Liquidity void:** a sparse book can amplify impact of small market orders.
- **Absorption:** heavy aggressive flow without expected quote movement may signal replenishment; reversal is conditional, not guaranteed.
- **Caveat:** visible quotes are cancellable and information/expectations drive both aggressive and passive liquidity; the post's “price only moves because all orders are consumed” is too absolute.

## 7. Spot–futures lead/lag, physical vs financial barrels

Conference slide states global oil consumption about **100m physical barrels/day** and futures/options **several billion barrel-equivalents/day** with OTC volumes possibly raising the ratio further. Those are presentation figures, not independently audited or net physical deliveries; trading volume counts turnovers of financial exposures, so direct equivalence is misleading.

**Claim to test rather than adopt:** futures can lead spot price discovery; in some settings spot acts like a derivative of liquid futures. Not universal across assets, time and venues.

Candidate crypto features:

$$
\text{basis}_{t,T}=F_{t,T}-S_t,
\quad \text{relbasis}_{t,T}=\frac{F_{t,T}-S_t}{S_t}.
$$

Study funding-adjusted basis, information share, lead/lag regressions, market depth and best execution feasibility. Control timestamp skews, exchange-specific outages, limits and actual tradability. Out-of-sample leads can disappear after data-latency delays.

## 8. Physical inventory squeeze as a constrained diffusion analogy

Slide titled **A Stylized Model of the Squeeze**:

- Physical supply/demand may be unobservable, inventory may be observed.
- Stock-out `x=0` and tank-top `x=1` boundaries encourage reversion.
- Inventory follows a stylized mean-reverting diffusion, `dx=κ(\bar x-x)dt+σdW` (boundary treatment required).
- Spread `f(x,t)=S(x,t)-F(x,t)` depends nonlinearly on inventory, especially near full/empty storage constraints.
- Extreme boundary penalties can induce squeeze-like behavior; the slide sketches a terminal distribution/first-passage representation.

**Distinctions:** continuous diffusion on `[0,1]` requires reflecting/absorbing/regulated boundary conditions; delta-function payoff descriptions are distributional idealizations and must be mathematically justified. Oil storage is not equivalent to crypto market-maker inventory.

**Research analog:** liquidity scarcity near inventory or financing limits can create convex price responses. Test specific measurable proxies before importing the analogy.

## 9. Signal processing: Singular Spectrum Analysis (SSA) of a spread

User's method: model spread as structured low-dimensional components plus transient noise. Useful for relative value, cointegration residuals and microprice/futures spreads if properly causal.

### Correct embedding and reconstruction

Given spread `s_1,...,s_T`, embedding length `L`, `K=T-L+1`:

$$
X=\begin{bmatrix}
s_1&s_2&\cdots&s_K\\
s_2&s_3&\cdots&s_{K+1}\\
\vdots&\vdots&\ddots&\vdots\\
s_L&s_{L+1}&\cdots&s_T
\end{bmatrix}\in\mathbb R^{L\times K}.
$$

Singular-value decomposition:

$$
X=\sum_{j=1}^r \sigma_j u_j v_j^\top.
$$

Choose a set `S` of signal indices and reconstruct

$$
X_{sig}=\sum_{j\in S}\sigma_j u_jv_j^\top,
\qquad \tilde s_t=\operatorname{DiagonalAverage}(X_{sig})_t,
\qquad n_t=s_t-\tilde s_t.
$$

**Correction to supplied rough note:** the singular components use **`u_j v_j^T`**, not `v_j v_j^T` (which would generally have wrong dimensions). Hankelization/diagonal averaging maps the trajectory matrix back to time series.

### Signal and execution logic

Suggested *lagged* Z-score, with baseline built from data strictly before decision time:

$$
z_t=\frac{\tilde s_t-\operatorname{Mean}(\tilde s_{t-W:t-1})}
{\operatorname{Std}(\tilde s_{t-W:t-1})}.
$$

Candidate entry gate:

$$
|z_t|>\tau,\quad |n_t|<\eta,
$$

interpreted as an unusually persistent rather than noise-only spread departure. Exit when `|z_t|≤ε`, when `|n_t|` spikes, or upon time/risk limit.

**Critical:** standard SSA applied to all `T` bars uses future observations to reconstruct **past** values. The operational feature must be recomputed at each `t` using only `[t-Lookback+1,t]`; also inspect whether reconstructed current endpoint is reliable. Use incremental/rolling SSA or past-only forecasts. Test whether residual stationarity/cointegration survives structural breaks. Account for both legs' fees, hedging and non-synchronous fills.

### SSA experiment matrix

`L={20,40,80,160}`, rank/energy grouping, `W={50,100,200}`, `τ={1,1.5,2,2.5}`, noise gate `η` relative to recent residual dispersion, exits `ε={0,0.25,0.5}`, stop/time limits. Every combination is a multiple hypothesis; keep a sealed confirmatory sample and adjust interpretation for selection.

## 10. Concrete alpha strategy families (all [HYPOTHESIS])

### A. Mean reversion

- Detrended rolling log price at `z≤-2`: long; exit around zero or target `+2` only if tested; short mirror where allowed.
- Bollinger `±2..3σ` fade, EMA or trend residual, `0-tangent` local flattening after divergence.
- Thin-volume drop reversal: conditional returns after `-0.3%`, `-0.5%`, `-1%` shocks over 1/5/10/15/30 minutes at low volume; compare momentum continuation.
- Range/flat regime volatility-extreme maker buys/sells; confirm queue fill and subsequent adverse selection.
- SSA residual mean reversion with noise gate.

### B. Drift following / momentum

- MA crossings `5/15/30`, `5/20/40`, RSI/SMA, trend strength and breadth, breakout with confirmation.
- Prefer evidence of persistence, volume and execution capacity; disable/size down in choppy flat periods.
- Use appropriate stop/exit rules and benchmark versus sign-flipped entries.

### C. Gap filling / dislocation

- Opening price gaps in instruments that actually have market closes; crypto is 24/7, so “gap” may mean discrete liquidity void, outages or cross-venue dislocation.
- Basis convergence for matched spot/futures adjusted for carry/funding and constraints.
- Delayed lead–lag cross-asset trade only if reaction occurs *after* executable observation latency.

### D. Volatility / turbulence / jumps

- Volatility-aware limit order placement around expected swings, maker orders, adaptive inventory; tested conditional on fill probability and drawdowns.
- Predict jump size/intensity versus direction separately; focus on `≤0.5%` jumps over 1–30 minute windows only as candidate range.
- Tail-sensitive sizing and preplanned halts in explosive volatility states.

### E. Breakout and structure

- ATH/global/local highs/lows, higher-low trend stages, resistance absorption and failed-breakout reversal.
- Price level push with rising/persistent volume; distinguish genuine aggressive consumption from transient bid/ask cancellation.
- Structural multi-phase transitions; record pivot confirmation lag to avoid repainting.

### F. Pairs / statistical arbitrage

- Two leg prices/spread, hedge ratio with *only historical* estimation, residual stationarity/cointegration and structural-break checks.
- Signal based on spread z-score/SSA/OU/volume response.
- Trades require synchronized fills; hedging risk, borrow/funding and both legs' costs.

### G. Simple stochastic/ML ideas

- Positive/negative return counters, mean returns 1–3, Markov switching/transition probabilities, HMM, event features, random-entry twins and null strategies.
- Strong feature/model tests compared with simple baselines; never promote a feature because an in-sample chart looks smooth.

## 11. Strategy-regime mapping (proposal)

| State | Candidate strategies | Extra safeguards |
|---|---|---|
| Flat, moderate vol | Detrended/SSA and Bollinger fades; passive bid/ask swing | No crossing against strong hidden drift; maker fills must be credible |
| Uptrend, low/mod vol | Trend continuation, breakout, higher low | Guard against trend exhaustion, false breaks |
| Downtrend | Momentum or sell/short where permitted; long exposure reduction | Spot-only constraints; do not assume shorting accessible |
| High vol, deep liquidity | Wider discretionary maker bands, smaller inventory, jump models | Larger stops, capped order size, halt conditions |
| High vol, shallow liquidity | Reduce gross exposure, no-trade or strictly smaller/tighter risk | Stress gap fills/slippage, reserve capital |
| Uncertain/conflicting state | Flat, small exploratory book, diversified strategy mixes | Explicit confidence calibration; avoid forced trades |

**Benchmark experiment:** evaluate each strategy in unconditional samples *and* each model-predicted regime at decision time. If a strategy improves only when conditioned on labels assigned afterward, it is not an implementable result.

## 12. How to prove (or falsify) signal value

Define entry/exit event, fixed horizon and offset to executable price. For each feature/strategy, report:

- Conditional future-return distribution, median/mean, tail quantiles and bootstrap CIs.
- Calibration of event probabilities, class imbalance, temporal clustering and cluster-robust uncertainty.
- Gross and net bps per trade, total net P&L, turnover, average hold time, max drawdown, tail losses and concurrent inventory usage.
- Breakdown by asset, date, regime, liquidity, hour/session, signal value and volatility.
- **Cost crossover**: the maximal spread+fee+slippage under which estimated edge remains positive.
- Delayed-entry tests: `+1`, `+2`, `+5` bars (or realistic milliseconds for book signals), preventing latency fantasy.
- Held-out periods, independent venues and newly available data after research freeze.
- Negative controls: shuffled event timestamps (respect seasonality), opposite side, random entries, naive trade on next bar and buy-and-hold.

**Correct decision rule:** do not place a trade based solely on statistically significant return forecast. Require expected risk-adjusted executable value to exceed costs *with uncertainty margin* and portfolio/risk constraints.


---

# 03 — Portfolio Allocation, Dynamic Control, Execution, Optimisation & Validation

> **Objective:** move from a collection of alpha candidates to a capital-constrained, risk-aware and reproducible strategy ensemble with faithful trading economics. All performance claims cited from screenshots are **unverified** unless source data are recreated.

## 1. Decision making: Bellman recursion vs a one-step signal

User's reference:

$$
V(s)=\max_a\{R(s,a)+\gamma V(s')\}.
$$

This is intuitive **when the next state `s'` is deterministic**. In a stochastic Markov decision process the expectation or transition probabilities are required:

$$
\boxed{V(s)=\max_{a\in\mathcal A(s)}\left[\mathbb E(R(s,a,S')\mid s,a)+\gamma\mathbb E(V(S')\mid s,a)\right]}
$$

or `V(s)=max_a[R(s,a)+γ Σ_{s'}P(s'|s,a)V(s')]` for deterministic conditional immediate reward `R`.

**Interpretation:** maximize the value of the action's immediate consequence **plus discounted continuation value**, under uncertainty and constraints, not “buy if the next predicted bar rises.” For finite horizon, add time index `V_t(s)` and terminal utility `V_T(s)`.

### Candidate trading state and action

$$
s_t=(q_t,\,cash_t,\,\widehat r_t,\,\widehat\Sigma_t,\,z_t,\,spread_t,\,depth_t,\,funding_t,\,\text{regime}_t).
$$

Actions: target inventory, aggressiveness/taker-vs-maker, cancel/replace, hedging, instrument selection, stop/flat and risk limits. Rewards = realized change in marked-to-market wealth *minus* execution/funding/capital costs and risk penalty.

**Crucial distinction:** planning in a simulated market requires transition and fill models. An inaccurate fill model can make a mathematically optimal policy lose money live.

## 2. Stochastic optimal control

From references to **Controlled Markov Processes and Viscosity Solutions** and René Carmona's **Lectures on BSDEs, Stochastic Control, and Stochastic Differential Games with Financial Applications**:

$$
dX_t=b(t,X_t,\alpha_t)dt+\sigma(t,X_t,\alpha_t)dW_t.
$$

Choose admissible controls `α` minimizing

$$
J(\alpha)=\mathbb E\left[\int_0^T f(t,X_t,\alpha_t)\,dt+g(X_T)\right],
\quad V(t,x)=\inf_\alpha J_{t,x}(\alpha).
$$

Under regularity assumptions a Hamilton–Jacobi–Bellman equation describes the value function; viscosity-solution theory permits some nonsmooth cases. Financial portfolios with discrete trades, state constraints, jumps and costs are often not directly solvable by a simple smooth PDE.

**Engineering ladder:** fixed heuristic -> constrained static optimizer -> limited-horizon model predictive control -> stochastic scenario tree / dynamic programming -> reinforcement learning only after model and evaluation controls mature.

## 3. The portfolio manager is the final decision layer

**Strategy-level forecasting** should generate candidate returns and uncertainty. **Portfolio-level allocation** decides the book after correlations, capital limits, turnover, inventory, exposure, cost and borrow constraints.

A risk-adjusted, turnover-penalized model:

$$
\max_{w_t}\quad
w_t^\top \hat\mu_t -\frac{\lambda_t}{2}w_t^\top\hat\Sigma_t w_t
- C(w_t,w_{t-1})
$$

subject to valid leverage, gross/net exposure, concentration, liquidity, availability and margin constraints. For a robust version optimize worst-case or posterior-averaged returns/covariance; for a downside-sensitive version use CVaR or drawdown surrogate. `\hat μ,\hat Σ` are forecasts with estimation error, not observed constants.

### Portfolio objectives

- Capital growth/net return; volatility and drawdown budgets.
- Diversification/correlation to existing holdings and external market exposures.
- Transaction count, market impact, capacity and execution delay.
- Directional exposure, BTC beta, market regime and downside crash exposure.
- Cash reserves and collateral; maximum simultaneous orders and live position limits.
- Weighted utility of action *plus continuation value*, including replacement opportunities.

**Multi-objective optimization:** do not collapse all objectives into a vague score without declaring units and weights. Use Pareto fronts, epsilon-constraint formulations, robust scenarios and clearly specified priorities.

### Position sizing

Candidates: fixed fraction, inverse-vol, volatility targeting, risk parity, forecast-weighted risk budgets, Kelly fraction with shrinkage, drawdown-aware caps and liquidity-capacity sizing. For estimation-uncertain probabilities and returns, full Kelly is often far too aggressive. Keep max exposure and per-asset limits independent of forecasts.

### Factor investing and asset allocation

The user's notes suggest emulating institutional roles: AQR-style factor decomposition, systematic allocation, Bridgewater-like scenario analysis, Renaissance-like signal discovery, Jane Street/Citadel market mechanics and rigorous optimization. These are **aspirational research standards, not knowledge of proprietary models or practices**.

Work from beta to residual alpha: market, size, value, momentum, quality, carry, low-volatility, sector/geography, currency and crypto-specific factors. Regress P&L on known exposures; factor-hedged performance may be much smaller than a naive equity curve.

Reference idea: *From Satellite to Core: Integrating Quantitative Strategies into Total Portfolio Allocation*, attributed in user notes to **Aous Labbane, Investcorp**. Bibliographic details and original content need checking; archive as [UNVERIFIED REFERENCE]. Question: when can one strategy become a core allocation rather than satellite without creating concentrated factor/tail exposure?

## 4. Stochastic programming versus dynamic programming

Screenshot contrasts deterministic optimization, stochastic programming/scenario trees and Bellman recursion.

- **Deterministic LP/QP:** optimizes a scenario or fixed expectation with explicit constraints.
- **Two-stage stochastic programming:** choose here-and-now decision, then recourse after uncertainty is revealed.
- **Multistage stochastic programming:** sequence of non-anticipating decisions on a scenario tree.
- **Dynamic programming:** represent future effects through a state-value function / transition kernel; computational burden is often the curse of dimensionality.

They are different formulations that overlap in mathematical substance, not unrelated universes. Non-anticipativity is fundamental: a scenario-tree policy cannot choose actions based on future branch information unavailable at the time.

A screenshot comment claims most portfolio optimization can be done by LP. Many important constrained formulations can indeed be linearized (e.g. linear costs, simple absolute deviation); covariance risk, nonlinear impact, options and nonconvex constraints can require quadratic, conic, mixed-integer or general stochastic optimization. Choose simplest valid representation.

## 5. Market-making, inventory and P&L attribution

The option-MM screenshot represents marked-to-market book wealth `V_t` as:

$$
dV_t\approx dV_t^{\rm trade\ jumps}
+dV_t^{\rm volatility\ carry}
+dV_t^{\rm volatility\ shocks},
$$

with execution jumps integrated against bid/ask point processes, an option vega times variance-risk-premium drift, and Brownian changes from volatility shocks. The original has a portfolio summation over contracts and quote sizes.

**Meaning:** every income source should be assigned to spread capture, carrying inventory/exposures or stochastic repricing. Options additionally require Greeks (delta, gamma, vega, theta), volatility skew and hedging P&L. This exact option SDE is not a ready-made spot crypto MM model.

### Spot trading P&L ledger (consistent book)

$$
\begin{aligned}
\Delta W_t &\equiv W_{t+1}-W_t\\
&=\underbrace{q_t\,(M_{t+1}-M_t)}_{\text{inventory mark-to-market}}\\
&\quad+\underbrace{\text{execution edge vs reference mid}}_{\text{spread / price improvement}}\\
&\quad-\underbrace{\text{fees + funding + slippage + impact}}_{\text{cash costs}}.
\end{aligned}
$$

Choose an explicit mark and time convention; **spread capture and adverse selection can overlap with inventory price movement if defined loosely**. Define realized spread after `h`, effective spread at execution, permanent/transient impact and adverse selection consistently to avoid double counting.

### Execution economics

The user's **working fee assumption for Revolut X**: maker `0%`, taker `0.09%` (9 basis points) per side. **Treat fees as a configuration to verify from the actual account/venue before a live decision**. Two taker sides imply ~18 bps in nominal trading fees alone, excluding spread, impact and funding. A maker fill may be adverse-selected and a missed maker order can forfeit alpha.

For a long trade, illustrative decision:

$$
\mathbb E[\text{gross price return}\mid\mathcal F_t]
>\mathbb E[\text{roundtrip fees+spread+impact+slippage+opportunity cost}]
+\text{required uncertainty margin}.
$$

### Order modeling

- Market order: cross spread, taker fee, slippage, depth and price impact.
- Limit order: fill only if valid historical trade/book flow crosses available queue volume; exposure to non-fills and adverse selection.
- Order state machine: NEW, ACK, PARTIAL, FILLED, CANCEL_PENDING, CANCELED, REJECTED, EXPIRED, UNKNOWN/RECONCILE.
- Reconcile actual open orders/trades from venue with internal state, including disconnections.
- Kill switches: stale price, stale book, exceeded daily loss, risk-limit breach, excessive slippage, connectivity failure, unexpected position, high error rate, data integrity failure.
- Execution constraints: rate limits, API permissions, minimum order size, notional limits, rounding, funding, venue operating/legal restrictions.

## 6. No Free Lunch in optimisation

Peter Cotton screenshot compares 11 optimizers across diverse smooth, multimodal, noisy, control, high-dimensional and constrained benchmarks. Rankings differ by problem; no algorithm dominates **all** problems. The classical No Free Lunch theorem only guarantees averaged equality under specified distributions over objective functions; real tasks have structure that good optimizers exploit.

### Named benchmark suite from the original figure / user notes

| Benchmark | Characterization in source | Relevance to trading research |
|---|---|---|
| Rosenbrock | smooth curved valley | ill-conditioning / tuning |
| Rastrigin | multimodal | local optima |
| Ackley | flat/bumpy | broad basins and deceptive flatness |
| Lens (`LENIS` in typed note) | rugged/needle-like | sparse good solutions; spelling verify |
| Tetris | noisy | stochastic function evaluations |
| Plinko | noisy | random outcome objective |
| Creature | emergent | complex feedback |
| Genetic art | high-dimensional | black-box parameter dimension |
| Antenna | multimodal | multimodal engineering design |
| Ebola | control | dynamic intervention optimization |
| Robot arm | constrained | constraints/costs |
| Brachistochrone | smooth | trajectory optimization |
| Rocket | control | nonlinear dynamic control |
| Battery | arbitrage | time-dependent storage decision |

**Optimizers to evaluate:** PRIMA/BOBYQA (`PRIMA_BOBYOA` in rough notes is a typo), Differential Evolution, Particle Swarm, CMA-ES, Harmony Search, Random Search, Genetic Algorithm, Nelder–Mead, Powell, Simulated Annealing, Evolution Strategies, plus Bayesian optimization and gradient-based optimizers where appropriate.

Do not claim the heatmap's colored ranks prove a universal best method. Save actual function evaluations, wall-clock, best score, robust median/worst quantile, variance over seeds, constraint violations and budget fairness. Different evaluation budgets are a common source of misleading rankings.

### Wind Rose and Flood Fill ideas [USER HYPOTHESIS]

User's shorthand mentions **mono- and multi-parameter objective optimization using “Wind Rose” and “Flood Fill.”** No formal definitions were provided. Possible operationalization:

- **Wind Rose:** visualize objective dependence on parameter *direction* and distance around candidate optimum (polar slices, directional sensitivity, anisotropy).
- **Flood Fill:** identify contiguous regions of parameter space whose performance clears a minimum threshold, and measure basin width, connectivity and stability instead of selecting just the sharp global peak.

These are working interpretations; keep their definitions provisional until the original intended algorithms are specified. Strong strategies should occupy **broad stable regions**, not one tiny parameter point produced by optimization noise.

### Smoothed simplex method [PAPER]

The Quanta screenshot discusses work by **Eleon Bach and Sophie Huiberts** on simplex analysis; source [Optimal Smoothed Analysis of the Simplex Method](https://arxiv.org/abs/2504.04197). Classical worst-case simplex can be exponential, while smoothed analysis studies randomized perturbations and explains improved practical behavior under specified assumptions. It does not say every LP is easy, nor that LP is automatically the ideal trading optimizer.

## 7. Backtesting infrastructure, architecture, testing

The Qlib diagram separates:

```text
Static research workflow:
 Data server -> feature/data enhancement -> predictive models -> ensemble
 -> portfolio generator -> order executor

Dynamic modeling:
 model creators + model manager; ensemble and portfolio/executor creators

Analysis & feedback:
 alpha analyzer + portfolio analyzer + execution analyzer
 -> research feedback, reports and changed configurations
```

The design has strong parallels to intended modular framework. Use one clean interface per layer to prevent ad-hoc notebooks from each defining their own P&L and risk semantics.

### Proposed repo package structure

```text
src/quantlab/
  data/{schemas,ingest,quality,point_in_time,cache}.py
  features/{returns,volume,volatility,microstructure,spectral,graph,information}.py
  states/{baseline,hmm,filter,calibration}.py
  alphas/{api,registry,mean_reversion,momentum,breakout,spread,jumps}.py
  models/{baselines,ml,training,uncertainty}.py
  portfolio/{constraints,allocator,inventory,risk_budget}.py
  execution/{orders,fills,fees,simulator,venue_adapter,reconcile}.py
  backtest/{event_clock,engine,results,walk_forward}.py
  evaluate/{metrics,attribution,stress,reports,stats}.py
  research/{experiment_registry,config,seed,provenance}.py
notebooks/{00_data,01_features,02_state,03_alpha,04_portfolio,05_execution,06_audit}/
tests/{unit,integration,causality,property,benchmark}/
configs/  docs/  reports/  references/
```

### Minimal strategy interface

One import + decorator idea:

```python
from quantlab.alphas import signal

@signal(name="rolling_z_fade", required_fields=["close"])
def rolling_z_fade(frame, cfg):
    # return timestamp-indexed desired exposure or target-order intent
    # features only from available data up to the decision timestamp
    ...
```

Need precise contracts for: signal time, fill reference, target position (vs action), confidence, allowed venue/side, data lookback, warmup, NaNs, position sizing and costs.

**Previously encountered implementation risk** in discussions: notebook evaluation calling undefined `lab` object or demo setup. Provide instantiated `ResearchLab` or explicit inputs; no implicit notebook state. Add `pytest` smoke tests on a tiny synthetic dataset.

### Suggested required tests

- **Causality test:** modifying future rows must not change historical signals or past decisions.
- **Identical trades test:** independent cash ledger reconciles to engine equity curve.
- **Zero-friction controls:** constant price, randomized signals, no trades, sign-flip, 0 fees, known synthetic return stream.
- **Limit fill conservation:** filled quantity ≤ available trade-through quantity respecting queue assumptions.
- **Regime lookahead control:** label computed at `t` must not use final state after `t`.
- **Data invariants:** monotonic timestamps, OHLC inequalities, positive prices, no impossible negative physical inventory.
- **Restart/resume:** consistent order state and cash/positions after restart.
- **Walk-forward engine:** sealed hold-out must not be called by model selection.

## 8. Validation: reported screenshot metrics versus proof

A performance screenshot included five models (exact visible report values transcribed):

| Model | Sharpe | Return | Final wealth | vs B&H | Max DD | Win/Loss | Profit factor |
|---|---:|---:|---:|---:|---:|---:|---:|
| Model 1 | 2.94 | 112.3% | $14.51 | 5.1x | 8.2% | 1.57 | 2.41 |
| Model 2 | 2.58 | 113.7% | $12.64 | 4.5x | 9.1% | 1.34 | 2.18 |
| Model 3 | 2.97 | 156.2% | $8.77 | 3.1x | 11.4% | 1.33 | 2.52 |
| Model 4 | 2.95 | 104.8% | $11.97 | 4.2x | 7.8% | 1.59 | 2.35 |
| Model 5 | 3.03 | 109.8% | $10.35 | 3.7x | 8.5% | 1.69 | 2.47 |
| Buy & Hold | 1.01 | 35.0% | $2.83 | 1.0x | 18.6% | 1.01 | 1.12 |

**Status [SCREENSHOT/UNVERIFIED].** Missing: dates, capital normalization, leverage, universes, out-of-sample selection, strategy descriptions, whether wealth and return are on comparable bases, gross/net costs, rebalance and execution mechanics. Do not infer that the Sharpe ratios are achievable.

Another image depicts a **QF-Lib example strategy** with equity curve, monthly/yearly returns, month-by-month heatmap, return histogram, QQ plot and rolling 6-month return/volatility. Use its **reporting format**, not its displayed success as validation.

### Mandatory strategy scorecard

| Component | Metrics / evidence |
|---|---|
| Return | annualized/total net return, CAGR where meaningful, alpha vs benchmark |
| Risk | maximum drawdown and duration, volatility, tail losses, CVaR, exposure |
| Risk-adjusted | Sharpe with correct frequency/serial correlation adjustments, Sortino, Calmar |
| Trade economics | gross/net bps, spread paid/earned, maker fills, slippage, funding, partial fills |
| Stability | asset/year/regime splits, rolling metrics, bootstrapped CI, parameter regions |
| Model fit | calibration and uncertainty, probabilistic score, feature ablation, drift |
| Scientific control | independent test, sign-flip, random entry, naive benchmark, multiple testing |
| Operational | throughput, stale data rate, order errors, latency, venue limits, uptime |

Crypto Sharpe annualization is often mishandled when trade P&L, per-minute returns, overlapping holdings or daily equity returns are mixed. Calculate from a consistently sampled **portfolio equity return** series. Account for autocorrelation and a realistic financing/risk-free convention; show exact frequency and formula.

### Split and multiple-testing discipline

- Chronological training/validation/test; purged/embargoed CV if labels overlap.
- Discovery -> freeze model/parameters -> one or more sealed confirmatory periods -> genuinely fresh paper/live.
- Nested validation for model selection, never retune after examining sealed confirmation.
- Reality check for researcher degrees of freedom; track number of tested ideas, not just survivors.
- Reject leakage from revisions, future event labels, global normalization, centered smoothing, look-ahead pivot detection, delayed publications and survivorship selection.
- Stress cost/latency shocks, market closures/outages, crash regimes, unfilled maker orders, moving correlations and partial fill uncertainty.

### Distinguish prediction from strategy

A `55%` positive next-move probability can still be unprofitable if average adverse move/fees dominate. A `45%` win-rate strategy can be profitable if reward/risk is favorable and execution real. Win rate, Sharpe and high gross returns are never sufficient alone.

## 8A. Full strategy taxonomy from the “15 Trading Strategies” screenshot

The promotional chart mixes **alpha strategies**, **execution algorithms** and **model-search tools**. Preserve all 15 while making their actual roles explicit:

| Screenshot category | What it is in a research architecture | Warning/test |
|---|---|---|
| 1. Pairs trading | relative-value/stat-arb alpha hypothesis | correlation alone is not cointegration; two-leg execution |
| 2. Scalping | short-horizon directional/spread trading style | capacity and latency/cost sensitive |
| 3. Smart order routing | execution optimization across venues | does not independently create a forecast edge |
| 4. Market making | liquidity provision/inventory strategy | adverse selection and queue risk |
| 5. Momentum | trend/continuation alpha | regime reversal and turnover |
| 6. TWAP | time-sliced execution | compare to arrival price and implementation shortfall |
| 7. VWAP | volume-profiled execution / performance benchmark | needs unbiased volume forecasts |
| 8. Seasonality | calendar/session alpha hypothesis | many tests and time-zone alignment |
| 9. Volatility trading | variance/volatility exposure strategy | requires specific option/futures/hedge mechanics |
| 10. ML-based strategy | model family for forecast or policy | data snooping and out-of-sample validation |
| 11. Pattern recognition | technical-rule alpha hypothesis | labels can repaint; protect against hindsight |
| 12. Sentiment analysis | event/text feature or signal | source availability timestamp and language bias |
| 13. Deep RL | sequential policy-learning method | simulator reward hacking and fill realism |
| 14. Adaptive strategies | parameter/regime-dependent policy family | adaptation must use only historical information |
| 15. Genetic algorithms | strategy/parameter search method | massive search multiplicity and backtest overfitting |

**Rule:** Every named strategy needs a specific tradable action/exit/risk specification and an edge beyond alternative implementation costs. A sophisticated strategy label is not itself evidence.

### Implied-volatility inversion: numerical robustness note

A LinkedIn post attributes a near-closed-form inverse-implied-volatility method to **Wolfgang Schadner**. It claims to replace Newton/Brent root loops with an expression using the inverse normal CDF; its example mentions a roughly **1.7×** speedup and fewer deep OTM / 0DTE missing values. **These are unverified single-user benchmark claims**, not a validated global accuracy or numerical-stability result.

Research test: assemble a grid of strikes, expiries, prices, forward/discount conventions, both calls/puts and extreme moneyness. Compare against accurate high-precision reference root solvers, record no-solution conditions (e.g. arbitrage-violating quote), maximum volatility error, runtime, monotonicity and stability near intrinsic value. Don't replace an inversion in production solely on a social post.

## 9. Operational risk and stress playbook

1. **Before deployment:** dry-run with real-time data and simulated orders; verify venue fee schedule, limits, API and symbol availability.
2. **Live canary:** minimal exposure, hard caps, deterministic rollback, independent portfolio reconciler.
3. **Daily:** reconcile orders, cash, positions, mark prices, realized/ex-ante risk; check unexpected fills.
4. **Weekly:** compare realized to expected fill rate, alpha decay, state-model calibration and net attribution.
5. **Monthly:** report stress scenarios, turnover, gross/net exposures, benchmark/factor attribution, live-versus-backtest drift.
6. **Failure response:** stop trading on data gap, ledger mismatch, broken quote, venue outage, invalid fills or risk exceedance; do not optimize on the fly during a crisis.

## 10. Working order of implementation

**First:** data correctness, canonical return/cash ledger, fees and baseline reporting. **Second:** simple causal signals and state features. **Third:** realistic portfolio/execution simulation. **Fourth:** conditional allocation by regime and inventory state. **Fifth:** advanced stochastic control, posterior sampling and RL only with proven baseline benefit. This ordering prevents sophistication from hiding incorrect fundamentals.


---

# 04 — ML Models, Software Architecture, Macro Investing, References, Firms & Funding

> **Purpose:** preserve the less directly executable but strategically valuable materials in the screenshots: machine-learning model families, public codebases, research methods, macroeconomics, economics of investing, quantitative finance career targets, seminars and independent-project funding.

## 1. Machine-learning algorithms — map of tools and failure modes

One screenshot gave a “machine-learning cheatsheet.” A more useful research classification for finance is below. Always compare against simple baselines; higher prediction accuracy need not mean higher net P&L.

| Family | Methods | Useful for | Common weaknesses |
|---|---|---|---|
| Linear regression | OLS, ridge, lasso, elastic net | Forecasts and interpretable factor exposure | nonstationarity, misspecification, multicollinearity |
| Logistic / probabilistic classification | Logit, probit, calibrated classifiers | directional event probabilities | calibration, temporal leakage, rare classes |
| Tree ensembles | Random forest, ExtraTrees, XGBoost/LightGBM/GBDT | nonlinear cross-feature effects | overfit on regime changes and noisy labels |
| Support-vector machine | linear/kernel SVM | medium-size event classification | scaling, cost, calibration and feature choice |
| KNN | nearest neighbours | analog historical states | curse of dimensionality and speed |
| Naive Bayes | conditional feature independence approximation | inexpensive classification baseline | miscalibration with strongly correlated features |
| Clustering | k-means, hierarchical, DBSCAN/HDBSCAN | unsupervised market regime exploration | unstable label meaning and metric dependence |
| PCA/SVD | variance compression | factor exposure/covariance/noise | may ignore low-variance predictive signals |
| MLP | general nonlinear mapping | tabular nonlinear conditional models | training data needs, poor causal handling |
| CNN/TCN | local temporal patterns | multichannel market sequences | receptive-field/horizon leakage, regime shift |
| RNN/LSTM/GRU | recurrent state models | streaming sequential dependencies | model selection, long-term optimization, slow training |
| Transformer | attention sequence mapping | long/multimodal data | expensive, data-intensive, can overfit |
| Autoencoder/VAE | representation learning | latent factors, anomalies | reconstruction is not alpha |
| HMM/Markov switching | latent discrete states | regime segmentation and posterior transitions | state labels may be unstable |
| GP/Bayesian regression | uncertainty-aware supervised modeling | uncertainty-sensitive forecasts | scaling, kernel misspecification |
| RL / control | Q-learning, actor-critic, MPC | sequential inventory/portfolio control | simulator bias and objective hacking |
| Evolutionary algorithms | GA, evolution strategy, genetic programming | black-box feature/rule search | severe search overfitting, heavy compute |

**Preferred experimental order:** regularized linear forecast + transparent volatility baseline -> gradient boosting -> temporal ML -> deep representation models -> RL/agents only when incremental net performance is evident.

## 2. Embedding and representation learning — “periodic table” of ML

Mark Hamilton's ICLR 2025 post depicts losses unifying dimensionality reduction, clustering, self-supervised learning, CLIP-style multimodal contrast and supervised learning:

$$
\mathcal L=\int D_{KL}\big(p(j\mid i)\Vert q(j\mid i)\big)\,di.
$$

The organizing axes are **learned-representation distribution** and **supervision signal**. Listed examples include PCA, SNE/t-SNE, Student-t/SNE variations, K-means, InfoNCE/SimCLR, CLIP, SupCon, cross-entropy and others. These are not literally the same optimization problem in all details; the figure maps a selected family of distribution-matching interpretations.

**Use for crypto:** encode windows of returns/volume/book features into a representation that preserves economically meaningful similarities, cluster to tentative regimes, then test whether clusters forecast actual future distribution differences or differing strategy payoffs. Avoid a clustering objective that bakes in hindsight labels.

### Other model ideas preserved from screenshots

- **Rough-path / branched neural RDEs:** higher-order information about irregular time series; see mathematical sheet.
- **Physics of NN weights:** eigenvalue spectra/random matrix theory and generating function/free energy; do not claim validation without full paper.
- **State-space inference:** Kalman variants, particle filtering, nonlinear hidden states and Bayesian posterior sampling.
- **Hybrid architectures:** TCN + LSTM/GRU + static tabular heads might be compared at equal information/compute budget; do not presume larger is better.
- **Graph neural networks:** optional later extension of weighted asset networks; compare to manually calculated centrality/Laplacian features first.

## 3. Public projects to study — verified repository identifiers

### 3.1 [koala73/worldmonitor](https://github.com/koala73/worldmonitor)

**Role:** real-time global situational intelligence with news/geopolitics, finance/commodities, infrastructure and cross-stream monitoring. Public docs also describe specialized site variants, SDK/API/CLI and interactive dashboards.

**Useful parts:** source ingestion architecture, asynchronous event stream normalization, UI for global risk events, event provenance, news summarization. This is **not** a validated causal macro forecasting signal and may include delayed or derived information. Avoid using current news feeds to reconstruct historical knowledge without publication-timestamp archive.

### 3.2 [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos)

**Role:** financial-market foundation model focused on market sequences. Its repo describes finetuning tokenizer and predictor stages; an A-share/Qlib example demonstrates preprocessing and a simple top-K backtest.

**Engineering warning from the project:** demonstration backtest is not a production trading system; risk factor neutralization, portfolio optimization, position sizing and high-fidelity transaction-cost models remain necessary.

**Experiment:** compare pretrained/finetuned Kronos feature/prediction against regression, GBDT and TCN with identical past-only timestamps, asset selection and forecast horizon. Evaluate inference latency and net economic returns, not only forecast loss.

### 3.3 [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)

**Role:** LLM multi-agent financial research framework. Agent teams specialize in technical/fundamental/sentiment/news analysis, bullish/bearish critique, trade proposal, risk and portfolio approval. Project has backtesting and portfolio-context features.

**Use:** research-orchestration pattern (analysts -> adversarial critique -> decision -> risk review -> logged outcome). **Do not treat agent debate as independent evidence or historical trading skill.** LLMs can share correlated errors, hallucinate citations, and read future information unless point-in-time access is controlled. Use deterministic market engine as source of trade truth.

### 3.4 [microsoft/qlib](https://github.com/microsoft/qlib)

**Role:** AI-oriented quantitative investment platform with separable data, feature, model, portfolio, execution and analysis modules. One PyQuant screenshot shows the data server / model / ensemble / portfolio / executor / analyzers and feedback workflow.

**Use:** conceptual architecture, experiment and result configuration conventions, feature/model swapability. Evaluate code compatibility with intended assets/frequencies before integrating.

### 3.5 [blackjax-devs/sampling-book](https://github.com/blackjax-devs/sampling-book)

**Role:** tutorial library for advanced samplers, especially MCMC/SMC, HMC, Langevin families and diagnostics. Read for posterior inference and stochastic volatility calibration, not as plug-and-play alpha.

### 3.6 [q-variance/challenge](https://github.com/q-variance/challenge)

**Role:** reproduce the empirical conditional realized-variance parabolic shape with a parsimonious continuous-time stochastic process. This is a **scientific modeling challenge**, not proof of a profitable strategy.

### 3.7 Other named tools and references

- QF-Lib: screenshot shows report with equity, rolling metrics, QQ plot and annual/monthly heatmaps. Confirm actual library version and availability before installation.
- Quantreo post: module examples `candle_information`, `compute_spread`, `price_distribution`, `kama_market_regime`, `derivatives`, `log_pct`, `auto_corr`, `hurst`, `skewness`, `kurtosis`, `adf_test`, `arch_test`, `sma`, `kama`, `linear_slope`, `close_to_close_volatility`, `parkinson_volatility`, `rogers_satchell_volatility`, `yang_zhang_volatility`.
- Oxford-Man/LQG/CQF and academic talks: education and source-discovery paths, not performance validation.
- David Orrell, *A Quantum of Variance, and the Challenge for Finance*, **Wilmott** 2025(138), DOI [10.54946/wilm.12155](https://doi.org/10.54946/wilm.12155).
- Bach & Huiberts, *Optimal Smoothed Analysis of the Simplex Method*, [arXiv:2504.04197](https://arxiv.org/abs/2504.04197).
- Chandra, de Lima Feltes & Weber, [arXiv:2402.05544](https://arxiv.org/abs/2402.05544), 2-d generalised parabolic Anderson model bounds; see math sheet.
- Carmona, **Lectures on BSDEs, Stochastic Control, and Stochastic Differential Games with Financial Applications**; Bäuerle/Rieder or Fleming/Soner texts for controlled Markov processes (book cover screenshot does not show authors; verify bibliographic metadata before formal citation).

## 4. Macro investing notes from LQG/Bloomberg/AllianceBernstein seminar photographs

Conference slide heading: **“Instability: Debt, Inflation & AI's Impact on Investing”**. Slides show **Inigo Fraser Jenkins**, AllianceBernstein, and future LQG seminar calendar for Nov/Dec 2025 (now past). The photos are an **archival snapshot of the presenters' arguments**, not current verified forecasts.

### 4.1 “Mega forces imply a new investment regime” [PRESENTATION CLAIM]

Four displayed drivers:

1. **Deglobalization** — fragmented labour, supply chains and constraints to growth.
2. **Public debt** — higher interest/fiscal burden potentially makes inflation a policy attraction.
3. **Demographics** — changing working-age populations and support ratios may reduce growth.
4. **Energy transition** — long capital spending/reallocation, commodity needs and supply constraints may raise inflation uncertainty.

The slide's stated bottom line: **higher equilibrium inflation and lower real growth**. Treat this as a macro scenario, not a deterministic conclusion or proof.

**Possible state features:** inflation breakevens, term premium/yields, debt servicing ratios, demographic dependency trends, energy commodity spreads, fiscal impulse, global trade shares, supply-chain disruption indicators.

### 4.2 AI automation, employment and distribution

One slide asks why employment survives 200 years of automation. Optimist case: technology creates new tasks/demand. Pessimist case: the median living standard and distribution of gains may deteriorate; poses UBI/corporate profit share questions.

Bar chart shows **potential automation exposure by sector** compared with **unionization** (source notes as of June 29, 2023). Illustrative exposure values visible on slide: Financial activities ~51, professional/business services ~45, information/media ~34.5, wholesale/retail ~34, healthcare and utilities ~27, manufacturing ~26, food/arts ~25, education/transport ~23, mining ~20, construction ~15, agriculture ~8 (units and measurement methodology require source paper). The statement “jobs most at risk are non-unionized” is an interpretation requiring labor-market nuance.

**Research implications:** wage shares, labor substitution/complementarity, productivity, job transitions, consumer demand, sector relative value, AI capex cycle; avoid naive mechanical “AI exposure -> stock return” forecasts.

### 4.3 “A painful epiphany: expect lower real Sharpe ratios”

Presentation shows asset classes plotted by historical real return and risk and challenges the persistence of historic U.S. equity/stock–bond favorable returns. Possible response options cited: factor risk, illiquid assets, active management and leverage. **Higher nominal Sharpe or leverage is not a free lunch**, and illiquidity can conceal rather than eliminate volatility.

In research, forecast forward real returns conservatively; stress lower factor premia and trading capacity. No guarantee next decade resembles a selected historical benchmark.

### 4.4 “The diversifying power of bonds likely to reduce”

Rolling ten-year stock–bond return correlation charts for U.S./U.K. show significant historical variation, with later parts of sample near/below zero. Slide challenges 60/40's permanent status as a passive default.

**Point:** correlation and bond duration depend on inflation regimes, monetary credibility and shocks. Re-estimate dynamically; assess rate/inflation tail scenarios and bond-equity drawdown co-movement. An observed negative correlation in the latest plotted interval is **not** proof bonds are always useful or useless.

### 4.5 U.S. exceptionalism: structural supports versus vulnerability

**Case for (visible bullets):** relatively favorable demographics, persistent corporate profitability, geographic/security advantages and home market scale, shareholder/corporate-friendly tax/policy environment.

**Case against (visible bullets):** international institutional backlash, dollar weaponization and alternatives, risk of brain drain at universities, weakening of U.S. soft power, possible energy transition leveling and working-age population shocks.

The presentation concludes exceptionalism is **strategic rather than tactical**, not necessarily ending. These are competing narratives, not trade triggers by themselves.

### 4.6 Government debt and fiscal constraints

Slides plot G7 government-debt-to-GDP (GDP-weighted), U.S. debt-to-GDP, projected U.S. interest expense as share of GDP and major CBO expenditure lines (Social Security, healthcare programs, net interest, discretionary and other mandatory). Presenter argues debt ratios resemble historical stress periods in some metrics.

Model channels: rates × debt stock -> interest expenses; growth and inflation affect denominator; fiscal policy and policy reaction determine paths. **Debt/GDP alone is not a sufficient timing model for bonds, FX or equities.** Use issuance, real rates, maturity profile and investor base.

### 4.7 “Smart beta fees: zero might not be a lower bound”

Historical slide charts selected smart-beta ETFs' fees declining sharply, from high early 2010s levels to significantly cheaper offerings by late 2010s/2020.

**Lesson:** systematic public factors can be commoditized; net performance and implementation capacity become more important than backtested gross premia. Negative fees/subsidized management are possible commercial scenarios but not guaranteed.

### 4.8 “What is risk?”

Slide contrasts **volatility as risk** against **real loss of purchasing power**. It lists active management/idiosyncratic alpha, illiquidity, factor risk, more equity exposure, longer equity holding periods and government bonds with lower risk/return, among options discussed.

**Use:** maintain multiple risk definitions—mark-to-market variance, liquidation risk, capital shortfall, inflation-adjusted drawdown, funding/rollover, liquidity and model uncertainty. Any strategy promising lower volatility by hiding price discovery may merely transfer risk.

### 4.9 LQG seminar calendar in slide [HISTORICAL]

- Nov 11, 2025: evening/hybrid talk **Ilia Bouchouev**, *Lock, Stock and Virtual Barrels: Quantitative Trading in the Oil Market*.
- Dec 9 or Dec 16, 2025: annual general meeting and annual debate (the slide gives alternatives, not finalized date).

These dates are past and are historical references, **not upcoming events**.

## 5. Commodity finance — oil futures versus physical barrels

The oil presentation states financial futures/option barrel-equivalents may trade many multiples of physical daily consumption, and argues futures can lead price discovery. Derivatives turnover cannot be read as unique barrels or available supply; gross contracts can offset and trade repeatedly.

**Research connections:** spot/futures basis, storage constraints, convenience yield, inventory squeeze, shocks to funding and hedging demand, lead-lag/price discovery. Crypo spot-perpetual basis is analogous in *some* mechanisms, but funding/collateral and physical storage differ.

## 6. Actuarial/risk references from textbook index

Screenshot's index is a **topic locator, not a statement of findings**:

- Statistical: Shapiro–Wilk normality test, skewed distribution, standard/stochastic error, seemingly unrelated regressions.
- Simulation/inference: Bayesian methods, bootstrap, stochastic methods and practical confidence intervals.
- Reserves: Chain Ladder link-ratio family, Bornhuetter–Ferguson, Schnieper's model, Clark LDF, separation method, smoothing-type models, Merz–Wüthrich method.
- Regulation: Solvency II capital, technical provisions, contract boundaries, Swiss Solvency Test.
- Long horizon: age-period-cohort, discounting and speed of settlement.
- Historical software mentioned: JAGS, WinBUGS and various reserving tools.

Finance transfers: uncertainty aggregation, extreme loss scenarios, longitudinal model risk and governance; reserving formulas do not become trading signals without reinterpretation.

## 7. Professional skill standard: emulate research disciplines, not proprietary knowledge

User's aspirational roles, preserved with practical tasks:

| Inspiration | Training exercise / deliverable |
|---|---|
| Citadel portfolio management | constrained multi-strategy allocation and gross/net risk budget |
| Citadel senior quantitative analyst | production-quality alpha research with leakage, regime and cost controls |
| Two Sigma research | rigorous historical stress, controls, walk-forward/OOS and experiment tracking |
| Bridgewater risk management | scenario/historical stress, economic exposures, portfolio resilience |
| Renaissance Technologies | exhaustive search for narrow statistical edges with multiple-testing defense |
| Goldman Sachs technical strategist | transparent structure, momentum, volatility, price-level and cross-asset technical work |
| Fundamental research (firm unspecified) | cash flows, valuation, balance-sheet, earnings and business risks |
| AQR factor researcher | multi-factor asset pricing, robustness, cross-sectional signals |
| Bridgewater macro analyst | rates, inflation, fiscal, demographics and global liquidity framework |
| Pershing Square analyst | concentrated position thesis, variant perception, downside and catalysts |
| D. E. Shaw options strategist | volatility surface, Greeks, options structures, execution and hedging |

This table is a **practice curriculum**, not a claim of what any firm's internal processes actually are.

## 8. Quant firm landscape — user-supplied watchlist

The conversation included a subjective employer tier image and the user's fuller target list. **Never present meme ranks or tier lists as objective quality/compensation rankings.** Categorization of the names and spellings below may need verification.

### Personal top-interest names as supplied

Renaissance Technologies (“RenTec”), TGS, XTX Markets; HRT (Hudson River Trading), Radix, Citadel/Citadel Securities, Headlands, Quadrature, PDT Partners, D. E. Shaw, Jump, Jane Street.

### Broader tracked names

Two Sigma, IMC, Voleon Group, G-Research, Xanthum [spelling to verify], DRW, Tower Research, Millennium, Point72, Optiver, Five Rings, SIG, Qube Research & Technologies (Qube RT), Virtu, Squarepoint, Ansatz, Aquatic, Vatic Labs, Arrowstreet, Marshall Wace (appearing in rough note as “Marshall W. engr. gate”, confirm intent), Old Mission, GSA Capital, Schonfeld, AQR, Akuna, Maven Securities, Chicago Trading Company (CTC), Voloridge, Quantlab, Man Group, Capital Fund Management (CFM), ExodusPoint, Verition, Balyasny, WorldQuant, Flow Traders, Belvedere, TransMarket, Gelber Group, Valkyrie, Wolverine, Peak6, Scientech, Group One, XR Trading, DV Trading, Teza and Trexquant.

### Satirical firm-specialty post [SCREENSHOT]

Examples in meme: Citadel Securities broad multiasset; Jane Street ETFs/market making; Jump and Tower low-latency; HRT ML/data; SIG options volatility; Five Rings secrecy; Optiver/IMC options HFT; XTX systematic FX/equities/crypto; Headlands niche futures; DRW options/volatility. **It explicitly labels itself “facetious.”** Use only to generate questions for interviews, not as verified firm descriptions.

### Separate promotional tier screenshot [UNVERIFIED]

S: Renaissance/Jane Street/HRT; A: D. E. Shaw/TGS/PDT; B: SIG/IMC and others; C: Two Sigma/Optiver/DRW; D: Belvedere/Flow/Akuna/Valkyrie; F: Fidelity/Bank of America/Royal Bank of Scotland. This is an arbitrary marketing ranking, mixing asset managers, market makers, prop firms and banks.

### Application planning

Compare by role rather than brand: QR vs QD vs PM vs market making vs risk, programming languages, mathematical focus, data ownership, HFT versus midfrequency, UK work authorization requirements, compensation structure, training, and interview process. Document independently verified facts per employer.

## 9. Academic and project funding leads [UNVERIFIED SCREENSHOT LIST]

The screenshot lists program names and **promotional dollar figures**, not confirmed active eligibility as of Nov 2026. Verify current official websites, country/citizenship rules, deadline, for-profit eligibility, equity conditions, application terms and award status before relying on them.

| Program | Amount described in image | Important qualification |
|---|---|---|
| Activate Fellowship | $100k stipend + $100k R&D, equity-free | deep-tech/program eligibility and location to verify |
| 776 Foundation Fellowship | $100k, young climate founders | climate focus, age and current applications to verify |
| Edge City Grants | $5k–$40k | program specific terms |
| Thiel Fellowship | $200k over 2 years, founders ≤22 | age/eligibility need verification |
| Vercel Open Source | $3.6k credits | **credits**, not cash |
| O'Shaughnessy Ventures Fellowship | $100k equity-free | verify exact program terms and cohort |
| Afore Capital Grants | $1k plus mentoring | verify active rounds |
| Google for Startups Cloud | up to $200k credits over 2 yrs | credits with usage restrictions, not grant |
| Astera Residency | $125k–$250k salary + research budget | **salary/residency**, not grant funding |
| 1517 Fund Medici | $1k | verify eligibility |
| Da Vinci Fellowship | claimed $150k equity-free | verify official program name and funding |

**Links supplied in post** (shorteners are not verified official pages): `https://www.776.org/`, `https://buff.ly/iYGayOr`, `https://buff.ly/GSb0yuM`, `https://buff.ly/A7WgDic`, `https://buff.ly/NZvtoIT`, `https://buff.ly/mF6Y4EJ`, `https://buff.ly/cqYr1DN`, `https://buff.ly/Xbddih7`, `https://buff.ly/MpcNSf6`, `https://buff.ly/JMdGzRz`. Use caution with tracking/redirect links.

Funding is separate from strategy validation. A research grant can support experiments but does not imply market alpha or commercial viability.

## 10. Professional profile/communication screenshot

One screenshot supplied a LinkedIn “About” example of a security-risk-management graduate who described education, internship, domain frameworks (NIS2, GDPR, ISO 27001), transferable analytical skills, desired roles and relevant keywords.

**Reusable structure**, not the person's identity or background:

1. One-sentence professional specialization.
2. Credible evidence: degree, relevant projects, measurable outputs, tools.
3. Most directly relevant domain competencies.
4. Value to a specific team, with limitations described truthfully.
5. Concrete roles sought and availability.
6. Relevant search keywords without excessive unrelated hashtags.

Apply to quant applications with mathematical statistics, stochastic processes, algorithmic research, Python/C++, scalable data engineering, risk/portfolio modeling, backtesting and demonstrable research artifacts. Good signaling is a transparent organization of real work, not exaggeration.

## 11. Cross-topic takeaways

1. **Data source and timestamp correctness dominate model sophistication.**
2. **Cross-disciplinary mathematics is a hypothesis generator**: graph Laplacians, optimal transport, random matrices, SPDEs and control theory are useful only with valid financial observables.
3. **Model choice follows the scientific question**: stochastic volatility for uncertainty, spectral features for periodicity, queue processes for order-book mechanics, control for sequential risk.
4. **Macroeconomic scenarios** belong as stress/factor-state inputs, not unconditional 1-minute trading signals.
5. **External repos** are engineering references to evaluate, not a license to copy unverified performance claims.
6. **Career and funding notes** should be indexed but kept conceptually separate from empirical alpha claims.


---

# 05 — Research Register, Prioritization, Roadmap & Reusable Master Prompt

> **Purpose:** turn notes into a functioning GitHub research program. A good idea is not a completed experiment. Each idea below should eventually have a GitHub issue, hypothesis, code artifact, data provenance, expected sign/effect, benchmark, costs, confirmatory test and explicit verdict.

## 1. Status taxonomy

| State | Meaning | Promote only when... |
|---|---|---|
| BACKLOG | idea/source captured | specific observable and objective defined |
| SPECIFIED | math, assumption, data and null fixed | data/code reproducible on small synthetic test |
| IMPLEMENTED | reproducible software and synthetic tests | streaming causality validated |
| DISCOVERY | experimental exploration allowed | model, parameters and tests frozen |
| CONFIRMATION | sealed holdout used once with frozen design | significant, practical net edge survives specified tests |
| PAPER | tiny/live-sim exposure or shadow execution | fill/cost assumptions confirmed against actual venues |
| LIVE_CANDIDATE | positive predeclared criteria and risk approval | minimal exposure, kill switches and reconciliation work |
| LIVE | deployed under controlled risk | audited live outcomes and monitoring |
| NEGATIVE | tested, not supported under studied conditions | retain failure notes and precise scope |
| OPEN_MATH | requires proof/identifiability checks before prediction | theorem or counterexample established |

Do **not** promote a screenshot, paper abstract or author's social-media results directly to CONFIRMATION.

## 2. Prioritized experiments — concrete issue candidates

### Foundation and integrity (P0)

**P0-01 — Canonical market-data loader.** Ingest spot one-minute bars for 5–11 assets; timestamps in UTC, missing intervals, overlaps and provenance. Validation: known synthetic gaps/duplicates detected and raw files checksummed.

**P0-02 — Causal feature interface.** `add_market_features(df)` returns only values observable by end of each bar. Test: randomly alter `df[t+1:]`; all features `≤t` unchanged. Special concern: SSA, global extrema and whole-sample detrending.

**P0-03 — Single accounting ledger.** Every run reconciles cash, inventory, fees, mark-to-market, realized P&L and exposure. Test using hand-calculable buy/hold/sell sequences, zero-price-change, partial fills and sign-flipped strategies.

**P0-04 — Cost/venue matrix.** Confirm actual execution venue fee tiers, available order types/symbols, minimum size, spreads, depth and connectivity; include maker non-fill and adverse selection assumptions in simulator.

**P0-05 — Evaluation report.** Equities, Sharpe, Sortino, PF, net bps/trade, max drawdown/duration, allocation, rolling metrics, QQ plot, yearly/monthly heatmaps, regime and asset attribution, full config and data checksum.

**P0-06 — Splits and contamination audit.** Time splits, embargo/purge for overlap, point-in-time features, frozen confirmation sample; count experiment trials and total tuned hyperparameters.

### Intraday alpha (P1)

**P1-01 — Low-volume drop reversal.** At thresholds `-0.3/-0.5/-1%` over `1/5/10/15/30` minutes, examine forward `1–60` minute returns conditional on volume quantiles; compete against unconditional and high-volume drop continuation. Reject if no net bps at realistic latency/cost.

**P1-02 — Detrended price / EMA / Bollinger fade.** Rolling past-only trend and Z-score. Compare `-2→0`, `-2→+2`, `±2–3σ` entries and 5/20/40 MA cross. Baselines sign flip, hold, random entry; split by trend/flat regimes.

**P1-03 — SSA denoised spread.** Test exact Hankel embedding/SVD/hankelization, past-only rank selection, current-point stability; compare standard raw-spread Z, OU and cointegration residual, with both legs and execution constraints.

**P1-04 — Action-like stationary trajectory signal.** Define any “stationary action” feature precisely and independently; trade on divergence/flattening/return to zero only if causal and predictive, benchmark against moving averages/curvature and randomized placements.

**P1-05 — Structure and breakout.** Confirmed local/global extrema, ATH, rising volume on level push, false-breakout absorption. Label pivots only after confirmation delay. Event and holding-time analysis by volatility/liquidity.

**P1-06 — Volume and US-open regimes.** Price moves by minute relative to US session openings versus controls and other regional sessions; adjust for risk-on macro releases and asset composition.

**P1-07 — Jump and turbulence.** 0.3–0.5% shock clustering, arrival intensities and conditional sign persistence; compare predictive survival to trivial jump-autocorrelation model.

**P1-08 — Spot/futures/basis lead–lag.** Synchronized price series and executable delay; test funding/basis predictability, BTC→alts propagation and cross-venue gaps; reject if reaction happens before orders could be placed.

### Market states and uncertainty (P1/P2)

**P1-09 — Baseline market-state engine.** Direction, volatility, breadth, liquidity and uncertain label; calibration tests, next-state transition probabilities. Compare to rolling vol and sign persistence.

**P1-10 — GARCH family comparison.** EWMA, historical, Parkinson, RS, Yang–Zhang vs ARCH/GARCH/EGARCH/GJR and stochastic-volatility option. Predict log realized variance and realized tail behavior across horizons and assets; proper scoring.

**P2-01 — Q-variance challenge.** Reproduce empirical conditional parabola independently; assess universality across asset classes/time horizons; simulate competing continuous-time models; document whether coefficient is robust.

**P2-02 — Factor uncertainty.** Rolling factor residual covariance, loading stability and forecast dispersion. Does it predict cross-asset drawdowns after controlling for realized volatility?

**P2-03 — Information-theoretic regimes.** Sample-corrected entropy, MI, NMI, transfer entropy, KL/JSD to reference distribution; test state transitions, not just visualization.

**P2-04 — Dynamic graph risk.** Asset network centrality and Laplacian spectral features; predict correlation convergence, breadth/crash risk; compare raw equal-weight correlations.

**P2-05 — Wasserstein distribution shift.** `W_1/W_2` return distribution drift versus KS/MMD/volatility change; target a *future* regime break; bootstrap intervals.

**P2-06 — Spectral / periodic structure.** Spectrogram, autocorrelation, wavelets, SSA, Hurst and spectral entropy; test true predictive horizons against surrogate and randomized seasonality controls.

**P2-07 — Representation models.** PCA -> GBDT/TCN/LSTM -> contrastive latent market representation -> Kronos baseline, equal data/splits. Only advance if signal net economic value improves.

### Microstructure and portfolio control (P1/P2)

**P1-11 — Queue imbalance and depletion.** Implement first-passage toy model and boundary tests; train/calibrate empirical order-book next-move classifier. Measure calibration, fillability, net returns.

**P2-08 — Hidden-liquidity identification.** Identify parameters only with extra observations/assumptions (trades, replenishment, cancellations), show non-identifiability when using one probability statistic.

**P2-09 — Absorption/void test.** Separate high market-order flow absorbed by resting liquidity versus thin-book level-skipping; event studies controlling spread, volatility, depth.

**P1-12 — Inventory and position allocation.** Fixed weight -> vol target -> constrained multi-alpha mean-variance -> CVaR/risk budgets; compare net portfolio return and exposure stability with no alpha selection leakage.

**P2-10 — Dynamic control.** Bellman/MDP or receding-horizon solution for target orders/inventory; simulate with conservative fill model and simple policy benchmarks; no RL until fill model validated.

**P2-11 — Stochastic posterior uncertainty.** BlackJAX/HMC/SMC or simpler Bayesian approximations for uncertainty in volatility/regime; compare calibration and business outcomes versus deterministic filter.

**P2-12 — Option-MM decomposition and implied vol inversion.** Where options data/permissions exist, verify quote-to-IV numerical inversion, Greeks, variance-risk carry and hedge P&L. “Fast near-closed IV” social post requires independent reproduction.

### Wider mathematics/long horizon (P3)

**P3-01 — SPDE existence and numerical stability.** Formalize a genuine financial SPDE; check applicability of regularity assumptions and discretization theorem before simulation claims.

**P3-02 — Rough paths and branched neural RDEs.** Equal-compute predictions vs TCN/LSTM. Test whether iterated-integral features add skill after strong baselines.

**P3-03 — Weight spectrum and model generalization.** Test layer eigenvalue metrics across seeds/model sizes and forward periods; compare normal validation score.

**P3-04 — Multiple-agent game/control.** Test whether alpha-potential game optimization or simple equilibrium approximations provide a real benefit for inventory competition; require a believable multi-agent market simulator.

**P3-05 — Path-integral/action analogy.** Develop a precise action and prediction, examine dimensional consistency and relation to known optimal control; no claim of quantum financial dynamics.

### Non-alpha backlog

**N-01 — Public-resource assessment:** audit code quality, licenses, dependencies, data contracts and timestamp fidelity for Qlib, Kronos, TradingAgents, WorldMonitor, BlackJAX Sampling Book and QF-Lib.

**N-02 — Employment/communication assets:** targeted resume and clean GitHub research proofs for quant research, development, market making and risk paths.

**N-03 — Funding programs:** independently verify official terms for grant/residency programs; separate cash awards, credits, salaries and cohort restrictions.

**N-04 — Macro regime observations:** reproduce seminar debt, inflation, demographics, bond-equity correlation and productivity data, distinguishing forecasts from historical facts.

**N-05 — External results audit:** reproduce sample five-model high-Sharpe screenshot only if original code/data and rules are obtainable; otherwise label illustrative/unverified.

## 3. Measurable pass/fail criteria (precommit before test)

Use a rule with economic and statistical thresholds rather than a vague “seems profitable.” An example candidate acceptance contract:

```yaml
experiment: P1-01
question: Does a low-volume down jump mean-revert after costs?
assets: [BTCUSDT, ETHUSDT, SOLUSDT]
discovery_period: must_be_specified
validation_period: must_be_specified
sealed_period: must_be_specified
signal_time: after_close_of_event_bar
execution: market_or_limit_with_explicit_queue_simulation
fees: per_venue_verified
holding_horizons_bars: [1, 5, 15, 30, 60]
benchmarks: [random_entry, sign_flip, unconditional, momentum_continuation]
primary_metric: net_bp_per_trade
secondary: [max_drawdown, sharpe, fill_rate, costs, turn_over]
confidence: blocked_or_clustered_bootstrap
multiple_tests: log_every_experiment
pass_rule: precommitted_positive_net_edge_plus_robustness
reject_rule: fails_holdout_or_execution_sensitivity
```

The specific positive threshold must be chosen **before** seeing confirmatory performance; do not invent a universal bps cutoff. Use confidence intervals and economically relevant effect size jointly.

## 4. One-week, one-month and long-horizon sequencing

### First week: make the research reliable

- Build common loaders/schemas on a handful of symbols; catch missing bars and look-ahead.
- Make zero-cost and realistic-fee accounting agree with hand calculations.
- Register 3–5 simple signals and implement a single benchmark scorecard.
- Log known-negative/insignificant results as seriously as winners.

### Weeks 2–4: decisive alpha comparisons

- Test basic price/volume features and reversion vs momentum on multiple assets.
- Measure rolling regime-dependent results and whether regimes can be known at decision time.
- Run SSA spread signal with causality and naive spread controls.
- If order-book data exist, test empirical depletion; if not, prioritize candles/volume and avoid claiming hidden-order detection.
- Freeze one confirmatory period and preserve timestamp provenance.

### Months 2–3: portfolio and execution

- Integrate risk budgets, position constraints, cross-strategy netting and inventory controls.
- Build simulated maker/taker order engine and compare with venue paper fills.
- Compare realized volatility forecasts, GARCH family, graph/network features, and information-theoretic state variables.
- Implement automatic nightly/weekly P&L attribution and research-status report.

### Long-term: expand mathematical depth

- Rough paths, continuous-time models, Bayesian posterior inference, nonlinear dynamics, stochastic optimal control, game-theoretic multiagent extensions and rigorous SPDE work—only when a clearly stated limitation of the simpler platform motivates them.

## 5. Hypothesis note template (copy to `research/ideas/ID.md`)

```markdown
# ID — Concise title

Status: BACKLOG
Priority: P1
Created: YYYY-MM-DD
Owner: ...
Source: screenshot / paper / user hypothesis / observation

## Question and economic mechanism
What specific result must be true for an executable edge?

## Mathematical specification
Variables, equations, units, assumptions, boundary cases.

## Data and availability
Symbols, venue, timestamps, update frequency, lookback and legal access.

## Competing explanations and negative controls
Random entry, opposite side, seasonality, price beta, volatility clustering, delays.

## Experimental protocol
Construction, horizon, costs, time splits, controls and test statistic.

## Anticipated disproof
Under what pattern of results should this idea be dropped?

## Results
Discovery / frozen validation / sealed confirmation, all attempts.

## Final assessment
VERIFIED MATH? EMPIRICALLY SUPPORTED? PROFITABLE NET? OPERABLE LIVE?

## Next action
Explicit test, owner, repo path and due date.
```

## 6. Rigorous master research prompt — expanded from user-supplied six phases

The user's notes identify six phases: **plan first**, **parallel cited research**, **force field-level synthesis**, **turn synthesis into data**, **independent verification**, **deliver two forms**. Below is a reusable expanded prompt. This is an authored research procedure, not a claim that every tool supports parallel workers or interactive dashboards.

```text
ROLE
You are a senior quantitative research lead and skeptical methodological reviewer.
Produce an accurate, falsifiable, citation-disciplined review and research plan.
Optimize for correctness, usefulness and reproducibility, not length or persuasion.

BRIEF
TOPIC: {{precise question}}
AUDIENCE: {{e.g. quantitative PM, ML researcher, risk committee}}
DECISION: {{what practical action the reader must choose}}
TIME WINDOW: {{e.g. last 5 years plus foundational results}}
QUANT LENS: {{e.g. stochastic processes, econometrics, microstructure, control}}
DEPTH: {{fast / standard / exhaustive}}
DATA ACCESS: {{specified sources, permissions, publication timestamps}}
OUTPUTS: {{Markdown article + evidence register/CSV; dashboard only if feasible}}

PHASE 1 — PLAN BEFORE SEARCH
Split the topic into 4–8 non-overlapping strands that cover the full question.
For each strand state questions, relevant data, theory, assumptions and deliverables.
Write an initial hypothesis map and explicitly define the exclusion boundaries.

PHASE 2 — GATHER PARALLEL EVIDENCE WITH TRACEABILITY
Research each strand independently when tools/resources permit.
For each source capture:
  [title, author, year, URL/DOI, publication date, study type,
   question, data, methods, assumptions, equations, actual findings,
   reported uncertainty, limitations, replication availability, confidence].
Keep not-opened or inaccessible sources in an UNVERIFIED list.
Never fabricate citations, numeric estimates or source access.
Do not rely solely on abstracts if full claims require methods/appendices.

PHASE 3 — SYNTHESIZE THE FIELD
Separate consensus, disagreements, partial agreement, research gaps,
contradictory evidence, known impossibility results and recent breakthroughs.
For every popular claim distinguish theorem, empirical estimate,
mechanism hypothesis, simulation and sales/marketing assertion.
Explicitly list assumptions that change the conclusion.

PHASE 4 — TURN SYNTHESIS INTO DATA
Create a machine-readable source register and a hypothesis/experiment matrix.
Provide normalized units, time scales, benchmark definitions and uncertainty.
Show a decision table: approach, supporting evidence, caveat, cost,
required data, known failure, minimum follow-up experiment.

PHASE 5 — VERIFY INDEPENDENTLY
Check primary sources and mathematical identities, re-derive central formulae,
reconcile contradictory numbers, inspect tables against text and verify links.
Run a toy implementation, unit check or synthetic simulation when feasible.
Check selection bias, overfitting, point-in-time integrity and cost assumptions.
List what remains unverified rather than concealing it.

PHASE 6 — DELIVER TWO FORMS
A. Plain-language but mathematically honest article, including executive
   conclusion, formulas, evidence, counterarguments and decision rules.
B. Compact, sortable dashboard/data register, if tools support it; otherwise
   CSV/Markdown tables with equivalent factual content.
Include references, assumptions, negative findings, confidence and next actions.

MANDATORY QUANT FINANCE GUARDRAILS
- No claim of trading profitability without net-of-cost OOS evidence.
- No inference of causality from correlation or predictive association alone.
- Keep physical- and risk-neutral probability measures distinct.
- Distinguish a market label computed with hindsight from a live forecast.
- Make every feature causal and every reported performance figure reproducible.
- Prefer the simplest model that answers the question.
- Treat unsupported personal/industry claims as unverified.
```

## 7. Institutional workflow as a research review board

A multi-agent research workflow can be adapted without granting an LLM authority over capital:

1. **Data and provenance analyst** verifies datasets/time stamps.
2. **Mathematical analyst** derives and boundary-checks models.
3. **Alpha analyst** proposes measurable experiments.
4. **Skeptical researcher** designs adversarial baselines and selection corrections.
5. **Execution analyst** estimates venue fees, spread, fills and operational feasibility.
6. **Portfolio/risk analyst** evaluates exposures, capital and tail risk.
7. **Independent audit** checks cash reconciliation, code reproducibility and holdout integrity.
8. **Decision owner** accepts/rejects research; live trading changes require separate risk controls.

This echoes the modularity of Qlib and TradingAgents without claiming that multi-agent discussions themselves provide empirical evidence.

## 8. The compact final principle

A candidate edge becomes defensible when it has: **(i) an explicit hypothesis; (ii) a causal observable at time of trade; (iii) a fair null model; (iv) positive stable net economics under realistic costs; (v) valid portfolio/risk constraints; and (vi) an independent replication.** Keep all six in one research file.



# fundamental idea

The fundamental idea in trading:
 **fair value depends on who else is in the market.** The asset is worth whatever the next counterparty will pay, and that depends on whether anyone shows up, how many show up, and how well informed they are.

## The core statement

> **Trading is the act of standing between counterparties whose valuations disagree, and capturing part of the gap. How big a gap exists, and how much of it you keep, depends on how much interest there is and how much competition you face.**

Or more compactly: *buy from those who value it less than the next buyer will; sell to those who value it more than the last seller did.*

## The two axes

Your three scenarios fit on two dimensions:

| | **Low competition** | **High competition** |
|---|---|---|
| **High interest** | *Price setter.* You're the only one supplying liquidity, so you set the spread and earn a rent. Your own impact is the dominant force. | *Error harvester.* The price is roughly efficient, and you profit only from mismatches between buyers and sellers. Your edge shrinks as more skilled players join. |
| **Low interest** | *Illiquid.* There's nobody to trade with. Price is undefined or meaningless, and any trade happens at a large discount or premium. | *Crowded and dead.* Many traders chase a few counterparties. Spreads collapse and nobody makes money. |

**Interest** sets how much flow exists. **Competition** sets who captures it.

## The errors you harvest in the competitive quadrant

These are the drifts and reversions you described. They come from three sources:

1. **Information errors.** A counterparty doesn't know something yet: news, an event, a structural fact.
2. **Behavioural errors.** A counterparty knows but reacts badly: overreaction, anchoring, herding, panic.
3. **Constraint errors.** A counterparty knows and reacts rationally, but is *forced* to trade at a bad price: margin calls, rebalancing, mandates, inventory limits, needing immediacy.

Each source shows up at different horizons. Constraint and behavioural errors dominate at short horizons (microstructure, flow). Information errors tend to play out at medium and long horizons (repricing on fundamentals, regime shifts).

## Two refinements

- **Errors are relative.** You don't need to be right. You only need to be *less wrong than the person on the other side*, by more than your costs and your own price impact. That means edge isn't absolute. It's a function of your counterparties, which closes the loop back to "it depends on your audience."
- **You are part of the market.** In the monopoly and thin-market cases, your own trading moves the exit price. Strictly, the question isn't "is this price good versus fair value?" It's "is this price good versus the price I can *exit* at, given that I'm the one exiting?"

## As a single expression

$$
\text{Edge} \approx \underbrace{\mathbb{E}[\text{exit price} \mid \text{future counterparties}] - \text{entry price}}_{\text{gap you capture}}  - \underbrace{\text{impact}(q, \text{depth})}_{\text{your own footprint}} - \text{costs}
$$

Here the expected exit price depends on interest (is anyone there?) and competition (how much of the gap survives others getting to it first?).

If you want formal anchors for this, two classic models from market microstructure each formalise part of it. Kyle (1985) covers informed traders versus noise traders and how price impact depends on depth. Glosten–Milgrom (1985) explains why spreads exist when some counterparties know more than others. Your framing essentially generalises both by letting participation and competition vary.


*Note: We are therefore looking to hit these ideas best*\

reference   v[i,t] = a[i] + b[i]·F[t]              b from a trailing window\
deviation   d[i,t] = p[i,t] − v[i,t]               scaled by its own trailing volatility\
state       s[t]                                   two or three states at most\
forecast    E[r(i, t→t+h)] = b[i]·E[r(F) | s] − (1 − exp(−κ(s)·h))·d[i,t]

# Our idea

with the above as our premise, we have the following conditions.
1. We must be able to get in and out of a trade, meaning we do not want to be in illiquid markets.
2. 

We ought to earn money because of:
1. We utilise market "inevitabilities" to earn money on holding, buy, selling between events that are bound to happen.
2. We utilise market "inefficiencies" to earn money on minimising errors in the markets.
3. We utilise market "matching" to earn money on providing liquidity


## market inevitabilities
Here we are considering things that WILL happen in the markets at some point, regardless of how much we try to reduce errors in prices.

## market inefficiencies
- price discrepancies in currency pairs
- price discrepancies in lead-lag between currencies
- price discrepancies in venue-lag
- relative value discrepancy within an asset
- price discrepancy based on information
- liquidity gaps

## market matching
market making, 




# Market dynamics
# Research hypothesis log

Every hypothesis in `research_upgraded.ipynb`: how it was tested, what came out, and what is still open.

- **Data in the notebook:** 1-minute bars through 2026-10-24
- **Compiled:** 2026-11-14
- **Updated:** 2026-11-15. Rows V-27 to V-32, P-13 to P-25, TR-01 to TR-06 and PS-13 to PS-17 filled in; TD, SE, PR, MB and ST added. All from `hypothesis_tests.ipynb` (source code `HYP`).
- **Convention:** add rows, don't delete them. When a result changes, update the status and keep the old number in the result cell.

## Contents

1. [How to read this](#1-how-to-read-this)
2. [Where things stand](#2-where-things-stand)
3. [Volume](#3-volume)
4. [Price](#4-price)
5. [Trend/direction study](#5-trenddirection-study)
6. [Path study](#6-path-study)
7. [Volatility](#7-volatility)
8. [Cross-asset](#8-cross-asset)
9. [Backtests](#9-backtests)
10. [Shocks, precursors and the order book](#10-shocks-precursors-and-the-order-book)
11. [Contradictions and checks](#11-contradictions-and-checks)
12. [Backlog](#12-backlog)
13. [Template for a new hypothesis](#13-template-for-a-new-hypothesis)

---

## 1. How to read this

### Status

| Mark | Meaning |
|---|---|
| ✅ | Holds: robust in the test as it was run |
| 🟡 | Weak or mixed: small, only on some assets, or only before costs |
| ❌ | Does not hold |
| 🔁 | The opposite holds |
| 🔧 | Inconclusive: the test ran but needs fixing or more data |
| ⏳ | Not run, or no result on file |

### Where each result comes from

| Code | Meaning |
|---|---|
| `NB` | Output stored in this notebook copy, run on up to 26 assets: 22 coins, GBPUSD, USDJPY, XAGUSD, XAUUSD. |
| `NOTE` | Your own conclusion written in the notebook. No table is stored with it. |
| `HYP` | `hypothesis_tests.ipynb` (the `hyp_*` files). Six coins: BTC, ETH, SOL, XRP, ADA, TRX, 1-minute bars 2021-01-01 to 2026-10-24, run on 2026-11-15 outside your machine. Numbers are pooled over the six coins unless a coin is named; "6 of 6" counts coins with the same sign, or robust alone where it says so. Not yet run on the 26 assets. |
| `PREV` | Earlier run on BTC, ETH, DOGE, SOL, EURUSD and XAUUSD, read off your scoreboards on 12 and 13 Nov (chats "Volume and price revisit analysis" and "Crypto volume-price dynamics research"). Not stored in this copy and not repeated on the 26 assets yet. |

### What this copy of the notebook contains

| Section | Stored results |
|---|---|
| Data and the data-kit test | Yes |
| Volume (9 suites) | No. Only the taker-flow test on the flow files |
| Price (3 suites) | No |
| Path study | Yes |
| Volatility | No |
| Cross-asset (X1 to X5, F1, B1 to B3) | Yes |
| Everything on one board | Cross-asset rows only: 2,457 tests |
| Backtests (pattern, liquidity gap, market maker, cross-asset) | Yes |

The "what is already computed" table shows only `xa_pair` and `xa_relval` as done. Thirteen suites show "-", so the older rows of sections 3, 4 and 7 rest on your notes and on the earlier run. EURUSD could not be read in this run (`No timestamp column/index found`).

### Verdict rule

The notebook counts an effect when its Benjamini-Hochberg q is at most 0.05 inside its family **and** the sign is the same in both halves of the history. The older volume and price boards use an absolute z of 3 or more with both halves agreeing. Rows that only describe same-bar co-movement never count.

The `HYP` rows use the same rule on a pooled board: the effect is the equal-weight mean over the coins, its standard error adds the coins' contributions day by day (a day on which all six moved together counts once), and the p-value comes from a t distribution with as many degrees of freedom as there are independent blocks behind the row. Every input is known at the close of bar t; thresholds are ranks against the previous 30 days.

### Data

- 20 coins: 2021-01-01 to 2026-10-24, about 3.06 million 1-minute rows each.
- AURORAUSDT (from 2024-06, 36% of minutes with zero volume) and CROUSDT (from 2024-01, 30%) are thin.
- GBPUSD, USDJPY, XAGUSD, XAUUSD: 2023-01 to 2026-10-01, mid prices, tick volume.
- Taker-flow files for BTC, ETH, SOL: 2023-01 to 2026-08.
- Order books: BTC spot 4 days, BTC futures 3 days.

---

## 2. Where things stand

161 rows are logged below: 38 hold, 48 are weak or mixed, 35 do not hold, 14 show the opposite, 15 are inconclusive and 11 have not been run. Of these, 95 are from the 2026-11-14 compilation (20 hold, 26 weak or mixed, 24 do not hold, 4 opposite, 10 inconclusive, 11 not run) and 66 were added on 2026-11-15 (18 hold, 22 weak or mixed, 11 do not hold, 10 opposite, 5 inconclusive).

The model in the first two cells: a reference value `v = a + b·F`, the deviation `d = p - v`, a state `s`, and a forecast in which the deviation closes at speed `κ(s)`.

**Holds so far**

- Volume and absolute return move together in the same bar (V-05). Volatility persists: quiet stays quiet and expansion stays wide (PS-01, PS-03).
- Coins are tied together more in crashes than in rallies (X1-b). Crashes cluster in time and spread across coins (X4-b, X4-d).
- A BTC jump carries into the other coins for up to an hour, by about 1 bp (X2-c).
- Taker flow is positive for the next minute and negative over 15 to 60 minutes, within a coin and from BTC to the others (V-25, X5).
- Futures lead spot at sub-second scale, on three days of data (F1-a).

**Does not hold so far**

- The relative-value idea itself. The gap to β × BTC or β × market mostly does not close, and at one day it widens (X3-a). κ is near zero or negative for most coins.
- Price levels as magnets: high-volume zones, absorption bars, yesterday's point of control, VWAP (V-08 to V-12, V-20).
- "Squeeze, then expansion" (P-03), "H, L and C rising together is a trend" (P-02), and the session-gap and US-open rules (P-09, P-10).
- Buying a 1% drop with a fixed bracket (BT-06), and the 0.45% stop (BT-11).

**Nothing is shown to be tradable yet.** Sign patterns are worth about 0.4 bps per trade and die with a 0.5 bp offset (BT-02, BT-03). At 9 bps per side almost no cross-asset rule stays positive in both halves (BT-19). The maker results need a fill at the touch (BT-12) and do not carry out of sample (BT-14). The closest are the resting-order entries in BT-21, which are long only and include market drift.

**Added on 2026-11-15** (`HYP`: six coins, sizes in σ, no costs, nothing here is a backtest)

Holds:

- Dollar volume and volatility have both fallen since 2021, and they move together week by week (V-27, V-28).
- Below-normal volume for 10 to 30 minutes means a quieter next window, even at the same current volatility (V-32).
- Shocks behave like earthquakes. Aftershocks decay as a power of time with the same exponent on every coin (SE-01), recent shocks raise the chance of the next one far beyond what the last hour's volatility says (SE-03, SE-07), and shocks spread across coins within minutes, BTC and ETH first (SE-09).
- The minutes before a shock look different: ranges widening, volume ramping, moves speeding up, straighter paths, gaps between bars (PR-01, PR-05, PR-08, PR-09, PR-11).
- In standard units the six coins share one distribution (ST-01).

The opposite of the claim:

- Runs of closes reverse (TR-01), path extremes down bounce (PS-17), and a quiet stretch inside a trend comes before continuation, not the fade (TR-06).
- Big 1-hour falls rebound more often than they continue (P-25). Price moves away from the volume × return "action", not toward it (P-24). High-volume breaches extend less than low-volume ones (P-21).

Does not hold:

- The drop "landing" where volume comes back down, as a statement about direction (V-29); the regrowth-volume level (V-31); the O-H-L-C trend and its fade (P-13); record-high tops and "global bottoms" (P-17 to P-19); a short list of trend patterns (TR-02); trends ending on two smaller bars (TR-05); hourly range breakouts (TD-02, TD-04).

Small but consistent, the candidates to work on:

- Hourly momentum (TD-01) and the change-point alarm (TD-03).
- A break of the regression band tilts the next large move that way by 1 to 3 pp (P-22, P-23).
- A close 2 sd under its average: up more often than down by about 10 pp, mean return unchanged (PS-13; check 13).
- A quiet market in which volume picks up (SE-08).
- On one day of order book: imbalance, taker flow and one-sided pulling of depth all point the right way for the next 1 to 30 seconds (MB-07 to MB-09).

---

## 3. Volume

No tables are stored for this section in this copy, apart from the data-kit test and the flow files.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| V-01 | Volume is roughly lognormal; gold is the exception | Distribution tables per asset and per year (`volume_basics`) | Your note: holds for every asset except gold. Still open: is gold the exception for more of the market, and do the distributions change by year? | ✅ | NOTE |
| V-02 | Volume is mean reverting | Chunk means, mean crossings against a sine curve, proper tests (`volume_meanrev`) | Your notes disagree. Section summary: "roughly mean reverting". Test cell: "No, but it has lots of memory" and "yes and no, long and short memory". More mean crossings than a sine curve. | 🟡 | NOTE |
| V-03 | The volume mean drifts over time | Means of 10, 100 and 1,000 chunks | Yes. It swings both ways, with a long-term downtrend. | ✅ | NOTE |
| V-04 | Low and slowing volume goes with negative returns | `volume_meanrev`, question 3 | Your note says something different: "low volume and imbalance leads to drift in the imbalance direction". | 🟡 | NOTE |
| V-05 | High volume goes with high absolute return (Q1) | Relative volume against absolute return, seasonality removed; held-out fit | Held-out rank correlation 0.42, 0.42, 0.37 for BTC, ETH, SOL (Jan to Mar 2026, p below 1e-110). Earlier run: a top-10% volume minute is 4.0 to 4.3 times as likely to be a top-10% move (FX and gold 2.8 to 2.9), and the next minute still 2.9 to 3.3 times. | ✅ | NB, PREV |
| V-06 | Low volume goes with low absolute return (Q2) | Same | Yes, weaker. A bottom-10% volume minute is 2.2 to 3.7 times as likely to be a bottom-10% move. In the lowest volume fifth a top-fifth move is 7 to 10 times less likely. | ✅ | PREV |
| V-07 | Rolling volume predicts the next window's volatility (Q3) | Correlation, and partial correlation given current volatility | Mostly a repeat of current volatility. Correlation with the next window 0.31 to 0.40 in crypto. Beyond current volatility: about +0.05 at 5 minutes, near 0 at 15, -0.1 to -0.25 from 1 hour to 1 day. Next-hour volatility is 1.39 to 1.61 times its average in the top quartile of relative volume and 0.67 to 0.77 in the bottom. | 🟡 | PREV |
| V-08 | High-volume price levels are revisited 1 to 2 hours later (Q4) | Zone around the bar, conditional on price leaving, against a volatility-matched null | Barely. Raw lift 1.2 to 1.6 shrinks to about 1.05 (BTC 28.4% against 27.1%). Nothing in FX. | 🟡 | PREV |
| V-09 | A big move on low volume returns to the pre-jump price within 1 hour (Q5, Q6b) | Top-1% jumps over 1 to 10 minutes, split by volume | No. 1 to 2 minute jumps pull back slightly whatever the volume. 10-minute jumps keep going (retrace to extend 0.74 to 0.85, z -5 to -10), and the high-volume ones continue more (4 of 6 assets). "Fade halfway, then continue" shows nothing. | ❌ | PREV |
| V-10 | A high-volume tight range is revisited within 1 to 3 days after price leaves (Q6a) | Against low-volume ranges of the same shape | Revisited less in crypto (BTC 76% against 81% within a day, z -7). No difference in FX. | 🔁 | PREV |
| V-11 | Absorption bars (very high volume, small move) mark levels that get revisited (P1) | Against impulse bars with the same volume | Not special (BTC 81% against 83%, z -4.6). | ❌ | PREV |
| V-12 | Yesterday's point of control is a magnet (P2) | Touch within a day against the mirror level; against VWAP and the mid-range | No. Lifts 0.93 to 1.08. | ❌ | PREV |
| V-13 | Fair-value-gap midpoints get filled, low-volume gaps more often (P3) | 3-candle gaps on 5-minute bars against the mirror level | The midpoint is reached slightly more than chance on 5 of 6 assets (BTC 72% against 70%). Displacement volume makes no difference. | 🟡 | PREV |
| V-14 | Busy price areas (30-day volume at price) are revisited more than quiet ones at the same distance | `volume_vap` | No result on file. | ⏳ | |
| V-15 | Moves come with recognisable volume profiles before, during and after | `volume_shapes`: moves of 1 minute to 1 day, volume around them, continuation after 60 minutes and 1 day | Your note: "rough first results: yes there are volume profiles". The path study adds that U-shaped or ramping volume inside a trend says nothing about continuation (PS-09). | 🟡 | NOTE, NB |
| V-16 | Volume is seasonal within the day and the week | `volume_signals`, question 1 | Your note: yes, by hour and by weekday. | ✅ | NOTE |
| V-17 | The volume level was properly adjusted before the tests (weekday, daylight saving) | Old against new relative volume | Your note: "already accounted for". | ✅ | NOTE |
| V-18 | sign(Σ volume × return) predicts direction | Balanced accuracy over lookback L and horizon h | In reverse. It is right 47% to 49% of the time ("anti-memory"). Plain momentum does the same and is slightly better on 5 to 15 minute lookbacks. | 🔁 | NOTE |
| V-19 | 30-day breakouts continue more when volume is stronger than on the first leg, or ramping in | `volume_signals`, question 4 | Blank in your notes. | ⏳ | |
| V-20 | When volume-weighted flow is balanced, price converges to VWAP | Touch VWAP against the mirror level | No note. Earlier run: VWAP did not act as an anchor. | ❌ | PREV |
| V-21 | Downtrend, then a high-volume jump down, then flat volume: continuation comes first more than 52% of the time (jump H1) | `jump_volume` on 1-hour, 4-hour and daily bars | Not run on real data. Only the synthetic self-test was run. | ⏳ | |
| V-22 | The same followed by high volume: reversion is more likely (jump H2) | Same | Not run. | ⏳ | |
| V-23 | The two cases differ (jump H3) | Same | Not run. | ⏳ | |
| V-24 | After a jump down, another one is more likely than usual, more so in crypto (jump Q1) | Same | Single-asset version not run. Across coins it holds (X4-b, X4-d). Earlier run: after a 2σ move over 10 minutes, another full move the same way within the hour followed 42.4% of drops and 38.5% of rises. | 🟡 | NB, PREV |
| V-25 | Net taker buying predicts the next return (FL) | Imbalance over L minutes against the next L minutes, given the same-window return | Flow files, BTC, ETH, SOL: positive at 1 minute (BTC z 13.0, ETH 5.6, SOL 2.8), nothing at 5, negative at 15 minutes (BTC z -5.4, SOL -3.0) and at 60 (BTC z -3.6). | ✅ | NB |
| V-26 | When flow and price disagree, the next move follows the flow | Same | No. At 1 minute the next move goes against the flow for BTC (z -7.6) and ETH (z -6.5). | 🔁 | NB |
| V-27 | Corrected for dollar volume, is the volume going up or down over time? | Slope of log daily dollar volume, and of coin volume, on time (30-day blocks); table by year. `hyp_volume` | Down. Dollar volume falls about 10% a year pooled (-0.11 log a year, z -2.9): robust on 4 of 6 coins, up only on SOL (2024 and 2025 were about 3 times 2021). Coin volume falls about 23% a year (-0.26, z -12.6, 6 of 6). 2026 dollar volume is 0.07 to 0.41 of 2021 on five coins and 1.22 on SOL. | ✅ | HYP |
| V-28 | If the notional volume is decreasing over time, does the absolute return sizes decrease? | Both share a trend, so levels prove nothing. Tested in changes: weekly and 30-day change in volatility on the change in dollar volume. | Yes. Volatility falls about 13% a year (-0.14 log a year, 6 of 6). A week with 10% less dollar volume has about 6.8% less volatility (elasticity 0.68, z 23.6, 6 of 6); over 30 days the elasticity is 0.45 (z 8.9, 6 of 6); same day with the trend held fixed, 0.42. | ✅ | HYP |
| V-29 | a "normal distributed" volume distribution( as in increasing until the peak of the drop, decreasing after the drop returns normalise) with a drop in price "lands" where the volume drops down, the accumulation distribution indicator helps here | Drops and jumps of 3σ over 5 or 15 bars. Volume clock = first bar where smoothed relative volume is back to half its peak (median 4 bars after the move is detected). Compared with a plain clock the same number of bars later, chosen without looking at volume. | The shape is there: volume peaks with the move and decays over the next hour, and the price extreme prints a median 1 to 9 bars after the volume peak (within 2 bars in 27% to 42% of cases). The landing is not. A new low within 15 bars follows 48% to 51% of volume-clock bars against 51% to 54% of plain-clock bars (-3.3 pp, z -15.6, 6 of 6), but an equal move up becomes rarer too: the directional part is +0.8 pp (wrong sign, z 2.3) and the bounce is no larger (-0.003σ). After jumps there is a small give-back (+0.014 to +0.028σ, z 2.5 to 3.4). Volume coming back down says the market is calmer, not that the drop is over. | 🟡 | HYP |
| V-30 | The slope of the Accumulation distribution indicator correlates with the returns. Low ACC DIST correlates with a drop in the current price to relative value. Meaning price will reverse | A/D slope = volume-weighted close location over 15, 60, 240 bars. Next 5 to 60 bars on the slope with the past return held fixed; A/D against price after falls and after rises. | Same window: A/D and return move together, by construction. Forward: the sign you expected, small. High A/D is followed by lower returns in 7 of 8 pooled rows (-0.02 to -0.06σ per unit of A/D, z -3.5 to -6.9); TRX goes the other way from a 60-bar lookback up. The divergence reading fails: after a fall, accumulation is followed by lower returns than distribution (-0.04 to -0.07σ on a 60-bar lookback, z -3.4 and -3.5), not higher. | 🟡 | HYP |
| V-31 | a range of continuously growing volumes, than 1 or 2 decreasing volume, than 1 growing is the sign of a "settled level". Meaning the prices will either increase/decrease until that decreasing volume and than reverse a bit on that next growing volume. | 3, 4 or 5 rising-volume bars, then 1 or 2 falling, then a rising one, on 1- and 5-minute bars. Return against the move after that bar, compared with the falling-volume branch and with any bar after a similar move. | No. The regrowth bar itself goes with the move (-0.14 to -0.41σ against it, 6 of 6): volume picking up again means the move resumes, not that it has settled. After that bar: nothing in 53 of 54 pooled rows. The one exception is tiny: the first falling-volume bar after 3 rising ones is followed by a 0.017σ give-back on 1-minute bars (z -4.8). | ❌ | HYP |
| V-32 | A range say something like 10 out of 15( 20 out of 30, etc.) of "below average" volume indicates relates to a period of lower than usual absolute returns | Windows in which at least two thirds of the bars have below-normal volume (10 of 15, 20 of 30, 40 of 60). Next window's volatility, raw and at equal current volatility; rate of 3σ moves. | Yes for 10 of 15 and 20 of 30, also at equal current volatility: the next window is 8.6% and 4.3% quieter (z -48 and -21, 6 of 6) and 3σ moves are 1.4 and 0.8 pp rarer. Not for 40 of 60 (z 1.6 at equal volatility). The information lasts about half an hour. | ✅ | HYP |

---

## 4. Price

No tables are stored for this section in this copy. The "primary conclusions" line in the notebook is still blank.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| P-01 | Chains of close-return signs predict the next close; adding open, high and low signs helps (H1) | Pattern tables trained on one half and scored on the other, 1 to 60 minute bars | Real but tiny: under 1 bp per bar out to 15 minutes. In the pattern backtest's training table, after 10 down closes the next is up 53.3% of the time (n 882); after 10 up closes, 45.3% (n 969). | 🟡 | PREV, NB |
| P-02 | A trend is 3 or more of O, H, L, C rising together; it fades when 2 or more slow (H2) We would expect this to continue for | Forward return after "k of 4 agree" and after fades | No continuation, except a two-day drift of 36 to 85 bps in crypto that looks like the common market factor. Path study: H, L, C all up is followed by up 47.9% of the time against 50.2% otherwise (PS-07). | ❌ | PREV, NB |
| P-03 | Shrinking ranges are consolidation and lead to expansion; growing ranges are diffusion (H3) | Efficiency ratio against the mirror surrogate; next range against baseline | "Contraction leads to expansion" failed in 23 of 24 cells. Quiet stays quiet (PS-01). | ❌ | PREV, NB |
| P-04 | Trend spec: slopes agree, spreads diverge, MA distance grows; the end shows as all three shrinking (TS) | Ingredients, trend anatomy, exit triggers | No result on file. | ⏳ | |
| P-05 | "Glorified Fibonacci 1": a move that stays inside X% reverts more than 51% of the time (H4) | Fade bracket against the mirror | Asymmetric. For σ-sized moves over 5 to 15 minutes, fading a rise beat its null in 115 cells and lost in none; fading a drop won in 3 and lost in 17. | 🟡 | PREV |
| P-06 | "Glorified Fibonacci 2": a move that breaches X% continues more than 51% of the time (H5) | Continuation bracket against the mirror | Modest, and stronger for drops. After a move of 2σ or more over 10 minutes, another full move the same way within the hour followed 42.4% of drops and 38.5% of rises; a full return followed 41.1% and 39.1%. | 🟡 | PREV |
| P-07 | Pullback and continuation areas: back to the pre-move level against an equal extension, by volume (H6) | Revisit against the mirror, low against high volume | Low-volume moves continue more here (retrace to extend 0.80 to 0.87, against 0.91 to 0.98 for high volume, 3σ moves at 60 minutes). That is the opposite of V-09. | 🔧 | PREV |
| P-08 | Retests of a swing high or low hold (H7) | Second and third touch, band in units of 1-hour volatility | Level-memory tests came back empty. Your "max price ± X%" version is a different test and is not built yet. | ❌ | PREV |
| P-09 | Today opens below yesterday's close and low: the high ends above the open, or above yesterday's low (H8) | New York session gaps against the mirror | Null so far. | ❌ | PREV |
| P-10 | The direction of the US open, from 5 minutes before to 15 minutes after, continues (H9) | Continuation and pullback entries | Null so far. | ❌ | PREV |
| P-11 | Chain probabilities ("the stupid Markov version") | P(next bar up) after each run of 3 to 10 closes (`price_extra`) | Not run here. See P-01 for the length-10 table. | ⏳ | |
| P-12 | OHLC bar states have different next-bar returns | State tables and transitions (`price_extra`) | Not run here. | ⏳ | |
| P-13 | A trend is 3 or more of O, H, L, C rising together for a period of 3 or more timesteps; it fades when 2 or more slow (H2) for 2 or more timesteps | Trend on = at least 3 of O, H, L, C rising (falling) for 3 bars; fade = at least 2 of them slowing for 2 bars. Next 1 to 12 bars on 5-, 15- and 60-minute bars. `hyp_price` | No. After the trend switches on: nothing, or a slight reversal (5-minute bars, next 3 bars: -0.014σ, z -4.4, not the same in both halves). The fade signal does the opposite of its name: the trend carries on a little after it (+0.019σ on 5-minute bars, +0.022σ on 15-minute, z 4.9 and 3.4). Nothing on hourly bars. Same answer as P-02. | ❌ | HYP |
| P-14 | Discontinuations between close,low and open, say last close and low is above current open, this timestep's price will move up towards the prices it dropped from | Bars that open beyond the previous close and low (or high) by 0, 0.1, 0.25σ on 1-, 5- and 15-minute bars. The gap bar's own move, first touch of the previous edge against the mirror level, and the next bar. | It holds inside the gap bar, mostly on coins with a coarse tick. Gaps of 0.25σ or more: enough events on 4 of 6 coins (not BTC or ETH); the bar reaches the previous edge 31 pp more often than the mirror level (z 78) and closes 0.06σ back toward it. For any gap at all the edge is reached 7 pp more often (4 of 6 coins). The next bar adds about 0.01σ where it adds anything. A one-tick gap that fills within the minute is the bid-ask bounce: something a resting order earns, not a taker. | 🟡 | HYP |
| P-15 | Shrinking ranges have shrinking absolute returns | Range trend over 10 and 30 bars on 1-, 5- and 60-minute bars. Same window (a description), the next half-window, and next volatility at equal current volatility. | Same window: yes, by construction (-0.44 to -0.69 log). Next: the change undoes itself (absolute returns rise 0.08 to 0.30 log in the next half-window) while the level persists (at equal current volatility the next window is 1% to 21% quieter, 6 of 6). | ✅ | HYP |
| P-16 | expanding ranges have expanding absolute returns | As P-15, for expanding ranges. | Same window: yes (+0.51 to +0.76 log). Next: absolute returns fall back 0.06 to 0.31 log, and at equal current volatility the next window is 5% to 15% more volatile (6 of 6). | ✅ | HYP |
| P-17 | After a range of new All time highs(say the new all time high is being pushed upwards for a while until it turns around) and than drops by 2%, that downwards trend continues, with noise, but with clear downwards stability | Zigzag (directional-change) tops confirmed by a fall of 1%, 2% or 5%, by kind of high: any, 30-day, 365-day, record. Does the fall continue first, how far does it overshoot, and the return in its direction over 4 and 24 hours; all minus sign-shuffled copies of the same path. | No. On BTC, after a 2% fall from any high the fall continues first 50.4% of the time (2,048 tops) and overshoots as a random walk does. Pooled: 35 of 36 testable rows show nothing, and the one that does goes the other way (tops at a 30-day high, 2%: the next 4 hours are up 0.12σ, z -3.4). Tops at a record high: 28 on BTC at 2%, too few to judge. | ❌ | HYP |
| P-18 | After new all time highs and than downwards trend continuation, we may reach a "global bottom" for a bit, from which there is a rebounce, we detect that rebounce by running continued bottom price since last all time high, than confirming with a positive 2% return. | As P-17, for the first bottom confirmed after that top. | No. One pooled row of 36 testable, which is what chance gives: after the first 2% bottom (any high) the next 4 hours are up 0.046σ (z 3.3, positive on 6 of 6, robust alone on none). Continuation-first and overshoot match a random walk. | ❌ | HYP |
| P-19 | After a global bottom a "global maximum" is a repeat of the if the price continues increasing after the global bottom and is confirmed after a rebounce downwards. | As P-17, for the next top confirmed after that bottom. | No. Nothing in 20 testable rows; 16 have too few events. | ❌ | HYP |
| P-20 | a move that moves up but stays inside X% with low volume reverts more than 51% of the time (H4) | After a 5- or 15-bar move of 1σ (and under 2σ): which is touched first, a level 0.5 or 1 move back or the same distance on. Low against high volume of the move. | Yes, small, and mainly for rises. After small rises on low volume the retrace comes first in 51.9% to 53.4% of resolved cases (z 9 to 20, 6 of 6); after small falls 50.8% to 51.6% (3 to 4 of 6). Low volume adds 0.5 to 1.0 pp over high volume. Rises fade more than falls, as in P-05. | 🟡 | HYP |
| P-21 | a move that moves up but breaches X% with high volume continues more than 51% of the time (H5) | After a 5- or 15-bar move of 2σ or more: extension or retrace first; high against low volume. | No. Rises that breach on high volume reverse slightly more often than they extend (49.1% extension first, z -3.4 to -4.7). Falls extend slightly more often (50.7% to 50.9%, z 2.2 to 2.6). High volume does not help: high-volume breaches extend 1.5 to 2.3 pp less often than low-volume ones (z -2.5 to -3.9). Same asymmetry as P-06, and the same answer on volume as P-07. | 🔁 | HYP |
| P-22 | running a linear regression between lows has a predictive ability on the next few lows, if a low is outside(below) of the expected confidence area, that is indicative of a drop within 10 minutes to 1 hour | Rolling line through the previous 20 or 60 lows with a 2-sd prediction band, 1- and 5-minute bars. After a break below: chance of a 1.5σ move down minus the chance of the same move up within 10, 30, 60 minutes, and the return; against bars with the same own return and volatility. | Half. The line does not forecast lows: it misses the next low by 0.7σ to 1.5σ more than simply using the last low. A break below the band does tilt the next large move: down is 0.2 to 2.6 pp more likely than up in 10 of 12 pooled rows (z 2.4 to 10.7; 5-minute bars with a 60-bar line: +2.2 to +2.6 pp, 6 of 6). The mean return barely moves (+0.01σ at 10 minutes). | 🟡 | HYP |
| P-23 | running a linear regression between highs has a predictive ability on the next few high, if a high is outside(above) of the expected confidence area, that is indicative of a jump within 10 minutes to 1 hour | As P-22, for highs. | Half, and a little stronger than for lows. The line forecasts highs worse than the last high (by 0.7σ to 1.5σ). After a break above the band, a 1.5σ move up is 0.4 to 3.3 pp more likely than the same move down (z 4.9 to 18.5; 5-minute bars with a 60-bar line: +2.4 to +3.3 pp, 6 of 6). Mean return +0.008σ at 10 minutes. | 🟡 | HYP |
| P-24 | A rolling cumulative volume * return action principle over all of the prices, with taker buy volume added on multiple horizons, say 20, 60, 1440, 7 days, can help us understand if the price has been misplaced a bit and will go up or down to match the rolling action principle indicator | Action = Σ(dollar volume × return) / Σ(dollar volume × absolute return) over 20, 60, 1440, 10080 bars. Next 5 to 240 bars on the action with the past return held fixed; on net taker buying; on the gap between action and price. | The opposite at short lookbacks. With the past return held fixed, a high action over 20 or 60 bars is followed by lower returns (-0.012 to -0.039σ per unit, z -2.8 to -7.8), and when the action is ahead of price the price moves further away, not toward it (z -3.1 to -5.8). At long lookbacks there is a weak hint the right way: net taker buying over the last day (+0.15 to +0.33σ per unit over 1 to 4 hours, z 2.4 to 2.6, positive on 6 of 6, robust alone on none) and the 7-day action (z 2.6). | 🔁 | HYP |
| P-25 | A 1 hour drop in prices with accumulated returns below -10% is likely to be followed by another drop in prices to a further down level below -15% within 1 to 3 days | 1-hour moves beyond 3%, 5%, 10% or 4σ, 6σ, falls and rises. Within 1, 2, 3 days: is a further half-move the same way reached before the mirror level. | The opposite. After a 1-hour fall of 10% (116 cases on the 3 coins that have enough) a further 5% down comes first 28 to 31 pp less often than 5% up (z -4.3 to -4.6). After 5% falls: 10 pp less often within 3 days (z -3.1). Nothing for σ-sized moves or for rises. These coins survived; LUNA and FTT are not in the data (check 9). | 🔁 | HYP |

---

## 5. Trend/direction study

`hyp_trend`, 1- and 5-minute bars unless stated. Each claim is run as a description (among windows that turned out to be trends) and as a detector (given the pattern now, what follows). Only the second is a signal. "Pip" in your wording is read as one bar.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| TR-01 | A window of 3 to 10 pips with positive close returns is a trend, the cumulative return is in the upper 20% | How often a run of k closes is a top-20% window (a description). Then: after k = 3 to 10 closes one way on 1-, 5-, 15-, 60-minute bars, the share of next bars with the run minus against it, and the return over the next k bars. `hyp_trend` | As a description a run is a trend by construction (74% to 98% of runs are top-20% windows). As a signal it is the opposite: after 3 closes one way the next bar goes against the run more often than with it, by 2.6 pp on 1-minute bars, 4.5 pp on 5-minute, 8.5 pp on 15-minute and 9.6 pp on hourly bars (z -14 to -23, 5 to 6 of 6 coins; 21 of 22 testable rows), and more after longer runs (hourly, 6 in a row: 14.7 pp). The return over the next k bars is slightly negative too (-0.007 to -0.023σ). Same as P-01 and TR-02: runs end. | 🔁 | HYP |
| TR-02 | Trends(the cumulative return is in the upper 20%) with varying window lenghts, 3 to 20 pips, have a short range of "Stupid markov indicator windows", like "UUUDUUUDU" | Up/down patterns inside top-20% windows of 5, 8, 10 bars against the same bars in random order: first bar, last bar, where the against-trend bars sit, longest run. | No short list. Pattern shares match the random-order shares almost exactly (BTC, 5 bars: UUDUU 8.76% against 8.67%). What differs from chance is small: the first bar goes with the trend 0.8 to 2.4 pp more often, the last bar 0.2 to 0.9 pp less often on 5- and 60-minute bars, and runs are slightly shorter than chance. A trend is defined by where it ends up, not by its order of ups and downs. | ❌ | HYP |
| TR-03 | Trends(the cumulative return is in the upper 20%) has quite similar yet specific volume profiles. | Relative volume before and inside trend windows (10, 30, 60 bars) against chop windows: ramp into and inside the window, position of the peak, how alike the shapes are. | Yes for the level and the ramp, no for a shape of their own. On BTC, trend windows run at about 1.3 to 1.7 times normal volume and chop windows at 0.75 to 1.0; on all six coins volume rises through a trend window (ramp +0.27 to +0.31 log against chop). The peak sits later in the window (+0.08 to +0.11 of its length). Down-trends ramp slightly more than up-trends. Single trends are no closer to the average trend shape than chop windows are to theirs (correlation lower by 0.02 to 0.04). A description: it needs the window to be over. | 🟡 | HYP |
| TR-04 | Trends(the cumulative return is in the upper 10%) has lows getting higher, highs getting higher, they are outside of the confidence area of the rolling regressions for highs and lows. | Share of bars stepping both high and low with the trend, and outside the 2-sd band of a regression through the previous highs / lows, in trend windows against chop. Detector: after a band break, the chance the next window is a trend that way minus the other way, and the return. | As a description, yes: in trends 10 to 20 pp more bars step both high and low with the trend, and 6 to 7 pp more sit outside the band. As a detector, no: after a break the next window is a trend that way 0.4 pp more often than the other way on 1-minute bars with 10-bar lines (z 6.4, 4 of 6), and 0.3 to 0.7 pp less often in the other three settings (z -3.5 to -5.0). | 🟡 | HYP |
| TR-05 | Trends(the cumulative return is in the upper 10%) trends end with the last two pips having lower absolute returns than the previous 2 pips, same goes for volume | Share of trend windows that end on two bars smaller than the two before (a description). Detector: inside a trend, after two smaller bars, the next half-window. | No. About half of all trend windows end on two smaller bars, as chance says (49.4% to 50.5% for returns, 49.1% to 53.0% for volume). Inside a trend the next half-window goes against the trend 5 to 8 pp more often than with it whether or not the last two bars were smaller, and after two smaller bars slightly less so (-0.6 to -1.5 pp, z -2.3 to -4.7, 4 of 6 rows): the slowing is not the signal. | ❌ | HYP |
| TR-06 | The short window volatility(3, 5, or 10) of a long term Trends(the cumulative return is in the upper 10%)(60,240, 1440) lowers relative to a longer rolling window volatility(30,60,90) before the trend fades | In a 60-, 240- or 1440-bar trend with the short/long volatility ratio (5 or 10 against 30, 60, 90 bars) in its lowest fifth: return over the next quarter-window in the trend's direction, and the share of cases going against the trend minus with it. Control: the other in-trend bars. | The opposite, small. After a long trend the next quarter-window goes against it about 7 to 8 pp more often than with it in any case. With short-window volatility low that is 1.1 to 3.1 pp less, not more (z -2.4 to -7.4, 16 of 18 pooled rows; 5 of 6 coins for 60-bar trends). The return in the trend's direction does not differ. A quiet stretch inside a trend comes before a little more continuation, not before the fade. | 🔁 | HYP |

### Hourly trend rules (added 2026-11-15)

The plain rules any trend detector has to beat, on 1-hour bars (15-minute for the alarm). Outcomes are returns in units of the bar's volatility.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| TD-01 | Hourly momentum: the return of the last 4 hours to 7 days continues over the next 1 to 24 hours | Slope of the next return on the past return, both standardised, 1-hour and 4-hour bars. | Small and consistent. Positive at every lookback: 18 of 29 pooled rows support, none goes against (last 12 hours on the next 12: 0.027σ per σ, z 3.9, positive on 6 of 6, robust alone on 3). A 2σ move over 12 hours is followed by about 0.05σ more: a tilt, not a trade. | 🟡 | HYP |
| TD-02 | A close outside the range of the last 1 to 7 days continues | Breakout of the 24-, 72-, 168-hour range: return that way over the next 1 to 24 hours, against bars with the same own return. | No. Nothing in 12 pooled rows (best: 7-day range, next 12 hours, +0.059σ, z 2.0). | ❌ | HYP |
| TD-03 | A change-point alarm (CUSUM) on 15- or 60-minute returns marks the start of a trend | Alarm when the cumulative standardised return drifts 4 or 6 beyond its allowance: return in that direction over the next 4 to 24 bars. | Weak. After an alarm the next 12 bars continue: +0.046 to +0.065σ on 15-minute bars (z 3.1 to 3.2), +0.067 to +0.10σ on hourly bars (z 2.6 to 2.9). Positive on 5 to 6 of 6 coins, robust alone on at most one. 4 of 12 pooled rows. | 🟡 | HYP |
| TD-04 | Breakouts on high volume continue more than breakouts on low volume | TD-02 split by the breakout hour's relative volume. | No difference (8 rows nothing, 4 with too few events). | ❌ | HYP |
| TD-05 | After an hour with a range spike, the next hours go the same way | Hours with a range in the top 5% of the last 30 days: return in the hour's direction over the next 1, 6, 24 hours. | Weak. The next hour continues by 0.057σ (z 2.7, positive on 6 of 6, robust alone on 3), the next 6 hours by 0.046σ, nothing at 24. Volatility stays 6% higher over the next 6 hours. | 🟡 | HYP |

---

## 6. Path study

`ohlcv_path_research`. BTC, ETH, DOGE and SOL pooled, 1-hour bars unless stated, scored from 2025-01-01 in weekly blocks, q adjusted within the family. Each row compares event bars with control bars. Gold and daily bars mostly had too few samples. All rows are `NB`.

| ID | Hypothesis | Result (event against control) | Status |
|---|---|---|---|
| PS-01 | After a quiet contraction, volatility stays low | Next-6-hour volatility ratio 0.48 against 0.90 (q 0.014). The "plateau" outcome follows 81% of the time against 42%. Still lower after 24 hours (0.68 against 0.98). | ✅ |
| PS-02 | Narrowing ranges with falling volume: volatility stays low | 0.75 against 0.91 over 6 hours (q 0.014). Gone after 24 hours. | ✅ |
| PS-03 | After an expansion, volatility stays high | 1.50 against 0.88 over 6 hours, 1.54 against 0.95 over 24 hours, 1.63 against 0.89 on 4-hour bars (q 0.014 each). | ✅ |
| PS-04 | Both close gaps narrowing: lower volatility next | 0.87 against 0.90 (q 0.18). | ❌ |
| PS-05 | Below the moving average: the next 6 hours are up | 51.8% against 48.0% (+3.9 pp, interval 1.4 to 6.2, q 0.014). Not above 50% after correction (q 0.22). Nothing at longer horizons or on 4-hour and daily bars. | 🟡 |
| PS-06 | Above the moving average: the next 6 hours are down | 53.0% against 48.2% (+4.8 pp, interval 2.1 to 7.4, q 0.014). Against 50%: q 0.07. Nothing at longer horizons. | 🟡 |
| PS-07 | H, L and C moving together: continuation | All up: up 47.9% against 50.2%. All down: down 47.0% against 51.2% (-4.2 pp, interval -7.2 to -1.5). It leans to reversal. | ❌ |
| PS-08 | Below the moving average inside a downtrend, or inside an uptrend: up | Not significant (q 0.37 and 0.34). | ❌ |
| PS-09 | U-shaped or ramping volume inside a trend: continuation | No effect (q 0.12 or higher in every cell). | ❌ |
| PS-10 | Volume ramps, then drops: quieter next | Volatility ratio 0.81 against 0.97 (q 0.024). No effect on direction. | ✅ |
| PS-11 | Path features forecast the next window's volatility | BTC, next 6 hours: R² 0.164 with price only, 0.222 with volume shapes, 0.231 with action, 0.254 with signatures. | ✅ |
| PS-12 | Path features forecast the next window's direction | BTC, next 6 hours, price-only model: R² about -0.001, sign accuracy 48.6%. | ❌ |



### Added 2026-11-15: 1-minute and 5-minute bars, six coins (`hyp_trend`)

Direction is scored as the share of ups minus the share of downs, not as the share of ups: unchanged bars are common when the market is quiet, so a share of ups rises after any active state.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| PS-13 | close price is Below the moving average-2sigma of the average distance to the moving average, the accumulative return is going to be positive within the next 10 minutes | Distance of the close to its 20-, 60-, 240-bar average in units of that distance's own 1-day sd. Next 5, 10, 30 bars: return, return against bars with the same recent return, and share of ups minus share of downs. | Yes for how often, no for how much. Ups outnumber downs by 9.4 to 12.1 pp over the next 5 to 30 bars (ordinary bars: 0.5 to 1.0 pp), z 15 to 29, 6 of 6, for all three averages. The mean return is not different from other bars (one row of 18: 240-bar average, next 5 bars, +0.02σ). The down moves that do come are larger. | 🟡 | HYP |
| PS-14 | close price is above the moving average+2sigma of the average distance to the moving average, the accumulative return is going to be negative within the next 10 minutes | As PS-13, above the average. | Split. Downs outnumber ups by 7.3 to 9.1 pp (z -12 to -22, 6 of 6), as you expected. The mean return is positive, the opposite (+0.02 to +0.04σ in all 18 rows, z 2.7 to 5.9, positive on 6 of 6): fewer up moves, but bigger ones. See check 13. | 🟡 | HYP |
| PS-15 | most of H, L and C moving together: continuation for a period of 5 to 30 minutes | At least 2 of high, low, close stepping the same way for 3 or 5 bars on 1- and 5-minute bars. Return that way over the next 5 to 30 minutes, against bars with the same own return. | No, it leans the other way: -0.003 to -0.020σ over the next 5 to 15 minutes (z -2.2 to -4.7) in 6 of 16 pooled rows, nothing in the rest. Same as PS-07 and P-02. | 🔁 | HYP |
| PS-16 | "path extremes" have an above 51% chance of predicting the next direction. If a pip is at the same time "above the moving averages", say at the same time above moving average 10, 20, 60 with at least 1.5 standard deviation distance from moving average on both the high, low and close. The sign indicator is "up, up, up, up, up" and the cumulative return is in the top 10% quantile. Along with the volume having been ramping up. We are more than 51% likely to have a positive return on the next pip as well. | The conditions added one at a time: return in the top 10%; + 5 closes in a row; + 1.5 sd beyond the 10-, 20-, 60-bar averages on high, low and close; + volume rising. Next bar up minus down, and the return over 1 and 5 bars, against ordinary bars. | Split, like PS-14. The next bar is down more often than up after every stage: by 3.3 to 4.0 pp on 1-minute bars and 6.3 to 9.4 pp on 5-minute bars (z -5 to -24). With all conditions on, the mean return is positive on 1-minute bars (+0.04 to +0.07σ next bar, +0.08 to +0.10σ over 5, z 2.9 to 3.8, 30,000 to 37,000 cases) and slightly negative on 5-minute bars at stage 2 (-0.023σ). "More than 51% up" fails; "positive on average" holds on 1-minute bars. | 🟡 | HYP |
| PS-17 | "path extremes" have an above 51% chance of predicting the next direction. If a pip is at the same time "below the moving averages", say at the same time below moving average 10, 20, 60 with at least 1.5 standard deviation distance from moving average on both the high, low and close. The sign indicator is "down, down, down, down, down " and the cumulative return is in the bottom 10% quantile. Along with the volume having been ramping up. We are more than 51% likely to have a negative return on the next pip as well. | As PS-16, mirrored. | The opposite, on both counts: a bounce. After a down extreme the next bar is up more often than down by 4.4 to 10.2 pp on 1-minute bars and 6.5 to 11.3 pp on 5-minute bars (z 7 to 31, 5 to 6 of 6), growing with each added condition, and the mean return is positive (+0.016σ at stage 1 to +0.06σ with all conditions on 1-minute bars, +0.10σ on 5-minute, z 2.7 to 8.2). | 🔁 | HYP |

---

## 7. Volatility

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| VO-01 | In some periods the highs are the more volatile series (sellers coming down to meet price), in others the lows (buyers coming up) | Open slot. `vt.volatility_features` gives the rolling volatility of O, H, L, C | Not tested. | ⏳ | |
| VO-02 | Volatility is cyclical: low to high and back | Open slot | The persistence half holds (PS-01, PS-03). Cycle length, and whether the position in the cycle says anything about the next move, are not tested. | 🟡 | NB |
| VO-03 | A random forest can call the direction of rolling volatility | Forest against the majority class, a one-line window rule and shuffled bars; 80 / 20 split in time order | No result on file. The earlier cell was interrupted. | ⏳ | |

---

## 8. Cross-asset

Leader: BTCUSDT. All rows are `NB`. Returns are scaled by each asset's own trailing volatility.

| ID | Hypothesis | Test | Result | Status |
|---|---|---|---|---|
| X1-a | Returns are correlated across assets | Correlation at 5 minutes to 1 day | With BTC: 0.52 to 0.73 for most coins at every horizon, ETH 0.82 to 0.85. Thin coins rise with the horizon (AURORA 0.07 to 0.38, CRO 0.47 to 0.62). FX about 0 to 0.16, metals 0.13 to 0.26. Mean coin-to-coin 0.56 to 0.59. | ✅ |
| X1-b | Coins are tied to BTC more in crashes than in rallies | Share of BTC's worst 5% bars that are also the coin's worst 5%, against the same for the best 5% | 1-hour bars: 47% to 58% in the lower tail (ETH 67%) against 35% to 47% in the upper tail and 28% to 42% implied by correlation alone. Lower minus upper is +10 to +15 pp (z 7 to 10), and +16 to +36 pp on daily bars. Robust on 19 of 21 coins. Nothing in FX or metals. | ✅ |
| X2-a | BTC leads the other coins at 1 minute | Slope of the coin's next bar on BTC's last bar, own bar held fixed; then one bar late | At once: every coin (z 11 to 59). One bar late: about zero for liquid coins (z -2.0 to 5.8), large only for AURORA (19.2) and CRO (24.4), whose closes are unchanged in 51% and 34% of minutes. Following BTC's sign earned 0.1 to 0.5 bps on the next minute before costs. | 🟡 |
| X2-b | Other assets lead BTC | The same in reverse | ETH leads BTC more than it follows (z -5.3). Gold, silver and GBPUSD lead BTC at 1 and 5 minutes more than they follow (z -2.2 to -6.2). | ✅ |
| X2-c | After a BTC jump (a 1-minute bar of 3σ or more) the others continue and catch up | 34,780 jumps. Catch-up = the coin's continuation minus β × BTC's own | +0.6 to +1.7 bps of catch-up in the next minute (z 7 to 16), up to about 2.6 bps over 5 to 60 minutes. Robust on 19 of 21 coins for the next 1 and 5 minutes, 17 to 18 for 15 and 60. Mostly gone for 5-minute jump bars (10 of 21). | ✅ |
| X3-a | The gap to β × BTC, or to β × market, closes (κ above 0) | 5-minute bars, β from a trailing 3-day regression, slope of the next W bars' gap on today's gap D | Mostly no: 9 robust closing, 6 robust widening, 759 not robust. Over 1 hour it closes on a few coins (LTC z 3.3, NEAR 3.9, XRP 3.4, DOGE 2.6 to 3.2) and widens on TRX (z -5.6), AURORA and ETH. Over 1 day the sign is mostly negative. | ❌ |
| X3-b | Fading a gap of 2 or more pays | Return of holding -sign(D) × (coin - β × BTC) for W bars | 1 hour: positive on 16 of 21 coins, +0.2 to +10 bps per trade before costs (NEAR 10.0, CRO 9.4, DOGE 8.2, XRP 6.6), but robust on only 2; negative on TRX, AURORA, BNB, ETH, FIL. 1 day: -9 to -156 bps on 18 of 21 coins. | 🟡 |
| X3-c | The gap closes faster when the factor is calm | Slope when BTC's volatility is below against above its median | No consistent difference. | ❌ |
| X4-a | When BTC crashes (a 1-hour bar beyond 3σ down) the others crash in the same hour | Hourly panel | 31% to 50% of the time (ETH 63%) against a usual 0.7% to 1%. | ✅ |
| X4-b | After a BTC crash, coins that did not crash follow later | Excess over the usual rate | +3.7 pp within 1 hour (robust on 19 of 21), +6.2 pp within 6 hours (16 of 21), +6.6 pp within 24 hours (13 of 21). | ✅ |
| X4-c | It spreads as a crash: down more than up | Excess for down-jumps minus excess for up-jumps | Robust on only 8 of 21 within 1 hour and 2 of 21 within 6 hours. | 🟡 |
| X4-d | A broad crash (a quarter of the coins in one hour) is followed by another | 467 broad crashes | Another one is +5.9 pp more likely within 1 hour (z 5.3), +9.5 pp within 6 hours (z 6.0), +11.0 pp within 24 hours (z 5.3). Broad crashes repeat more than narrow ones: +4.6 pp within 1 hour (z 4.0). | ✅ |
| X4-e | FX and metals jump when crypto crashes | Same hour and the next | +5.6 to +6.7 pp in the same hour (z 3.3 to 3.7), almost all of it from the second half of the sample. | 🟡 |
| X5 | Net taker buying in BTC predicts the other coins beyond both prices | Slope on the coin's next L minutes, given both returns and the coin's own flow | It predicts lower returns: about -0.009 over 15 minutes (robust on 14 of 19 coins) and -0.016 over 60 minutes (19 of 19). Nothing at 5 minutes. | 🔁 |
| F1-a | Futures lead spot | BTC order-book mids on 250 ms steps, 3 common days | Slope 0.31 at 0.25 s (z 69) and 0.26 at 1 s and 5 s. One step late: 0.07 to 0.09 (z 9 to 31). Spot to futures: 0.01 to 0.02. Worth 0.2 to 0.3 bps per step before costs. | ✅ |
| F1-b | One side closes the basis | Basis against its 15-minute average | Basis mean -4.5 bps, sd 0.71 bps, half-life about 3.8 seconds. The closing tests returned unstable slopes (hundreds to thousands, the two halves far apart). | 🔧 |
| F1-c | A jump on one side is followed on the other | Bars of 4σ or more | After a spot jump, futures continue 0.4 to 0.7σ (z 4 to 19). Several futures-jump rows blew up. | 🔧 |
| F1-d | The same on 1-minute futures bars over years | Needs futures klines | No futures klines in the data folder. | ⏳ |
| B1 | Order-book imbalance and the microprice gap predict the next mid move | 250 ms grid, next 1 to 60 seconds, BTC spot (4 days) and futures (3 days) | No robust effect. Slopes explode in one half (for example 50,088 against 0.29). | 🔧 |
| B2 | A wide spread precedes a bigger move | Same | No robust effect, same problem. | 🔧 |
| B3 | Trade flow predicts the next move | Net aggressive buying over w seconds | No robust effect, same problem. | 🔧 |

**The board.** 2,457 tests. Robust rows: X1 38; X2 and X5 443 positive and 51 negative; X3 9 positive and 6 negative; X4 73; books 26, all from F1. 29 test-and-variant combinations are robust on at least 2 assets.

**Book facts.** Median spread 0.002 bps on spot and 0.016 bps on futures. Top-level imbalance has a 1-second autocorrelation of 0.83 and 0.73.


Proposed additions
N-11 — Microshocks arrive increasingly often before a larger move
- Hypothesis: A rising arrival rate of small price shocks predicts a new large move beyond current volatility, recent returns, volume, and recent large-event history.
- Data: Liquid assets, one-minute OHLCV.
- Features: Counts of microshocks in each of the last six 10-minute blocks; latest-10-minute count minus the earlier-50-minute count divided by five; elapsed time since the last microshock; shock magnitudes. The count slope tests acceleration rather than just elevated activity.
- Outcome: A new large-move event within the next 60 minutes. Test up and down events separately as secondary outcomes.
- Null: M0; also compare equally volatile periods with similar cumulative returns and volume but stable or falling shock arrival rates.
- Pass: Positive held-out incremental event-probability value, including in the first-event stratum. An effect confined to the aftershock stratum is useful but must be labelled accordingly.
- Next model only if justified: Signed marked Hawkes intensities, or a discrete-time analogue for minute-binned observations. Do not fabricate precise within-minute event times.
- Status: Untested.
N-12 — One-sided shocks become less reversible before directional persistence
- Hypothesis: Given the same total volatility and past return, increasingly one-sided shocks whose price impact remains after five minutes predict further movement in that direction.
- Features: RV+ = sum(r^2 for r > 0), RV- = sum(r^2 for r < 0), and A = (RV+ - RV-) / (RV+ + RV-) over the last hour. Separately measure five-minute retention after completed microshocks: sign(r_s) * log(C_(s+5)/C_(s-1)) / abs(r_s). A value near one means the initial displacement remains; zero means it has reversed at that checkpoint. Use only shocks with s+5 <= t, require a minimum count, and otherwise mark retention missing.
- Outcome: sign(A) times the next-hour return, plus directional trend probability. Test the opposite sign as a declared alternative, not a post-hoc relabelling of failure.
- Null: M0 including the past-hour return and total realised variance; assess imbalance, retention, and their interaction separately before combining them.
- Why new: It tests shock polarity and observed recovery, rather than the already weak volume-times-return signal or simple runs of candle signs.
- Literature boundary: Realised semivariance has evidence for volatility forecasting in equities [2]. That does not demonstrate this proposed directional effect in crypto.
- Status: Untested.
N-13 — Price becomes more responsive to a given amount of trading
- Hypothesis: An unusually large and increasing range for the prevailing participation level precedes larger future movements.
- Features: Fit a trailing model of log positive range on log positive quote notional, prior volatility and time of week. Use the out-of-sample range residual and its recent change. Compare against the absolute-return residual as a separately declared variant.
- Outcome: Next-hour large-move probability and range. Direction is a separate test using an explicitly signed feature; the range residual has no inherent buy/sell direction.
- Null: M0 plus raw range and volume, including their ordinary nonlinear relationship.
- Interpretation: A possible proxy for changing liquidity sensitivity. OHLCV alone cannot identify depth depletion, trader intent, or causal price impact. Exclude or flag zero-volume/zero-range observations rather than hiding them behind a tiny denominator.
- Why new: V-05 establishes co-movement of activity and price variation. This asks whether an unusual change in that relationship forecasts a later event.
- Status: Untested.
N-14 — Two-sided oscillation converts into directional displacement
- Hypothesis: After substantial back-and-forth activity, the start of more efficient directional movement predicts continuation beyond an equivalent momentum signal without the preceding oscillation.
- Features: In the earlier 45 minutes, measure high summed log high–low ranges with low net displacement. In the latest 15 minutes, measure increasing efficiency ER = abs(sum(r)) / sum(abs(r)), directional close location, and overlap between adjacent candle ranges. Set ER missing in an entirely flat window.
- Outcome: Next-hour signed return and sustained-trend probability, using the latest 15-minute direction known at t.
- Null: Match the same recent momentum, current volatility, volume, and latest efficiency but without the earlier high-oscillation condition. Test whether the sequence adds value beyond its individual ingredients.
- Why new: This is a transition from repeated excursions to retained displacement; it does not repeat the rejected claim that quiet ranges must expand.
- Timing: This is early trend confirmation. The first directional movement is already observed. OHLC bars reveal extrema and closes, not the exact within-bar sequence of excursions.
- Status: Untested.
N-15 — A sequential drift change identifies hourly trends earlier
- Hypothesis: A causally detected change in return drift, supported across short and longer windows, predicts remaining movement over the next 1–4 hours.
- Features: An online two-sided cumulative-sum detector on standardised returns; signed returns/efficiency over 15, 60 and 240 minutes; an explicit record of the first detection time. Set the detector threshold using training data and a chosen false-alert rate. Begin with one detector and a small fixed set of horizons.
- Outcome: Remaining signed return from the observable detection time, trend-label probability, and adverse excursion. Compare at completed hourly endpoints as the primary analysis, then study minute-level updates separately.
- Null: Ordinary 1-hour and 4-hour momentum, matched on signal size and volatility; assess drift detection and cross-horizon agreement separately.
- Why new: P-02/PS-07 used aligned highs/lows/closes. This asks whether a sequential change detector adds information after controlling for existing momentum.
- Timing: Never move the signal timestamp back to the low/high that was identified only afterwards. Detection delay is part of the result.
- Status: Untested.
N-16 — Patterns transfer better when time is measured by participation
- Hypothesis: A fixed pattern of price/volume behaviour predicts the next hourly outcome more consistently in equal-notional-volume bars than in equal-clock-time bars. Shortening bar completion times may add further information.
- Construction: Set each asset's notional threshold from prior complete days; for example, the prior 20-day median daily quote notional divided by 288. Freeze it for the next day. The numerical target is a starting choice, not an optimum.
- Minute-only approximation: Aggregate whole completed minute bars until the threshold is crossed. Keep overshoot and elapsed time. Do not split or reorder unknown intraminute trades. Exact volume bars require trade-level data.
- Features: Apply a prespecified price-pattern feature to the completed volume bars; include bar duration relative to normal duration for that time of week.
- Outcome: The same next 60/240 clock minutes used by the time-bar model. Comparing next five volume bars with next five minutes would confound the horizon.
- Null: Time-bar features with equivalent elapsed-history coverage and controls for recent volume/volatility; compare at the same real decision timestamps.
- Status: Untested.
N-17 — Broadening small-shock activity precedes a market event
- Hypothesis: A rising share of liquid assets experiencing small shocks predicts a target asset's next large move beyond its own state and BTC/ETH activity.
- Features: In each completed five-minute interval, calculate the fraction of eligible peers with upward and downward microshocks, change in these fractions over 30 minutes, and concentration in a few leaders versus broad participation. Exclude the target from its peer signal.
- Outcome: Target-asset jump probability and direction over the next hour; market-wide event probability as a distinct secondary outcome.
- Null: Own state, BTC and ETH returns/volatility/shock counts, and a trailing market factor. Run raw and market-residual versions; both can be useful, but they answer different questions.
- Why new: X4 tests propagation after crashes. This version explicitly tests broadening small disturbances before the next large event, separating first-event and aftershock periods.
- Data controls: Common UTC close times, source latency where known, stale-price filters, and universe membership decided from information then available. AURORA/CRO should be excluded from the initial liquid-universe test described in your log. Resample all assets jointly by time; correlated coins are not independent replications.
- Status: Untested.
N-18 — Spread widening with one-sided depth withdrawal precedes movement
- Hypothesis: Quote spread widening combined with depletion on one side of the book predicts future mid-price direction more effectively than spread widening alone.
- Features: Quoted spread in basis points and its trailing percentile, bid/ask depth changes, depth imbalance, and order-flow imbalance where event data allow. Spread alone is unsigned.
- Outcome: Mid-price movement over 1–5 minutes first; then whether it survives at 15–60 minutes and remains executable.
- Null: Spread-only and volatility/momentum baselines; compare depth effects conditional on current flow and book state.
- Evidence boundary: Order-flow imbalance and depth have a microstructure basis [3], but the cited contemporaneous relation is not evidence of this proposed forecasting edge.
- Prerequisite: Repair B1–B3's unstable estimates; verify price units, crossed books, timestamp alignment, stale quotes, and near-zero regressors. Collect substantially more independent days. The present 3–4-day book sample can support pipeline checks, not a durable alpha claim.
- Data distinction: A high–low candle range is not a quoted bid–ask spread. This test cannot be inferred from plain OHLCV.
- Status: Untested; deferred until book data are reliable.
N-19 — A normalised pattern generalises to unseen assets and later dates
- Hypothesis: The same prespecified mapping from normalised features to outcomes works on assets absent from model fitting, in a later test period.
- Test: Compare volatility units, robust seasonal z-scores, and trailing percentile ranks using the same model, feature set and temporal splits. Hold out complete assets AND later dates. The held-out asset's own past may update an unsupervised scaler; its outcomes cannot be used to tune the mapping.
- Outcomes: Incremental predictive value, calibration, and effect size across held-out assets and regimes. Report market-factor and asset-specific results separately.
- Null: Per-asset models, raw-feature pooled models, and M0. Similar-looking charts without held-out outcome improvement do not pass.
- Status: Untested.







### Additional hypothesis





---

## 9. Backtests

All rows are `NB`.

### Pattern maker ("the stupid pattern"), BTC

The first 60% of the history trains, the next 20% is scored, the last 20% has not been evaluated. Zero fees, zero slippage.

| ID | What was run | Result | Status |
|---|---|---|---|
| BT-01 | Baseline: length 5, up-then-down, quote 1 bp away, fill at touch | -81.6% against +78.1% for buy and hold. 7,360 trades, 56.2% wins, -2.2 bps per trade, buy markout -1.15 bps. | ❌ |
| BT-02 | Zero offset | Length 5 +60.0%, length 7 about +144% (22,553 trades, +0.42 bps per trade, daily Sharpe 2.79), length 10 +106.9%. A cost-free bound. | 🟡 |
| BT-03 | Any price improvement needed | Offsets of 0.5 to 5 bps lose 44% to 100%. Fill only when price trades 1 bp through: -93.0%. 3 bps through: -96.8%. Always quoting: -99.8% or worse. | ❌ |
| BT-04 | Fill-conditioned policy, length 10 | The one positive family with an offset: +10% to +57% at 0.5 to 2 bps (1,087 to 1,681 trades, +1.7 to +4.2 bps per trade), -2% at 5 bps. One family in a 105-row grid on the scored segment. Not checked with through fills or on the hold-out. | 🔧 |

### Liquidity gap (low-volume drop), BTC, ETH, DOGE, SOL, XAUUSD

Maker 0, taker 9 bps, 2 bps slippage on market exits. Gold: signal and exit on bid, entry on ask.

| ID | What was run | Result | Status |
|---|---|---|---|
| BT-05 | Event study: a 1% drop on low volume (lowest 10%) is a gap that refills | Such drops barely exist in the majors (BTC 0 to 1 raw cases, ETH 14). Where they do, recovery is more frequent (DOGE 77% to 85%, SOL 65% to 68%, against 58% to 63% for other drops), but the mean return over the horizon is often negative, and only a quarter to a third of 1% drops recover before a 50 bp stop. | 🟡 |
| BT-06 | Buy every 1% drop: bid 1% under the last close, target +0.5%, stop -0.5% | BTC: 779 trades, 46.3% wins, -9.5 bps per trade, -53%. ETH -86%, DOGE -100%, SOL -99.8%. With touch fills and no slippage BTC is still -7.6 bps per trade at 47.1% wins. Break-even at these exits is about 55%. | ❌ |
| BT-07 | The same, only on low-volume drops | 5 to 48 trades per asset (BTC +5.6 bps on 5, SOL +7.5 on 47, ETH -5.5 on 14, DOGE -3.2 on 48). Too few to judge. | 🔧 |
| BT-08 | Volatility-scaled distances (ATR), and a threshold search | Every ATR variant is negative (-1.6 to -11.2 bps per trade). The search over 39 candidates ended with "no candidate passed train/validation requirements". | ❌ |
| BT-09 | Smaller and larger drops (exploratory, BTC) | After 0.5% drops, low-volume recovery is 72% to 85% against 61% to 68% for other drops (15 minutes, lowest 10%: 77.8%, interval 69.4 to 84.4, n 117). Payoff mixed: -13 to +21 bps. Deeper drops recover less often: 47% to 56% after 1%, 40% to 52% after 1.5%. | 🟡 |

### Market-maker idea (your spec)

3,456 backtests per asset (36 bids × 12 sell rules × 2 stop settings × 4 fill rules) on BTC, ETH, DOGE, SOL, XAUUSD. Zero fees. The first 60% is in sample.

| ID | What was run | Result | Status |
|---|---|---|---|
| BT-10 | Bid distance under the rolling low | Median out-of-sample Sharpe is negative at every distance except 2% under the lowest (+0.12, 57.8% of setups positive). Window, and low against close, change little. | 🟡 |
| BT-11 | A 0.45% stop | With the stop: 37.6% wins, -2.06 bps per trade, out-of-sample Sharpe -0.90. Without: 87.9% wins, +40.7 bps per trade, out-of-sample Sharpe +0.09, but 75% exposure, 41% drawdown and positions left open. The stop is better in 12% of 1,656 matched pairs (median change -1.11). | ❌ |
| BT-12 | Fill rule | Touch +3.79 bps per trade, 1 bp through +2.06, close at the level -8.72, close through -10.13. | 🟡 |
| BT-13 | Target by volume state, or in units of σ | Wider targets earn more per trade (high-volume fills: +1.57 bps at 0.3%, +10.22 at 1%; σ targets: +0.31 at 1σ, +7.06 at 3σ), but the median out-of-sample Sharpe stays negative (-0.15 to -0.28). | 🟡 |
| BT-14 | The best in-sample setups carry forward | No. On BTC, in-sample Sharpe 1.3 to 1.8 becomes -0.75 to -7.2. 2021 carries the result; 2024 to 2026 are negative for the best three. A 9 bps fee on the stop turns +0.30 into -1.85 bps per trade. Top tenth, in sample to out of sample: BTC 0.88 to -0.57, ETH 0.65 to -0.21, DOGE 0.69 to -0.22, SOL 1.58 to +0.25. | ❌ |
| BT-15 | Gold | Holds out of sample (top tenth 1.80 to 1.12; best setup 2.40 to 1.80, +2.78 bps per trade). The gold bars are mid prices, so no spread is charged. | 🔧 |
| BT-16 | Regimes of the best BTC setup | Low-volume fills +1.90 bps (80.8% wins) against +0.15. Wild volatility +1.35 against calm -0.24. Europe 8 to 13 UTC +1.11. After a leader drop +0.73 against +0.12. Weekend +0.69 against +0.16. Whole sample, setup chosen in sample: leads, not results. | 🔧 |

### Cross-asset rules

178 rules per asset (follow 104, reverse 36, relative value 24, flow 8, contagion 6). Costs 0 to 9 bps per side. Entered at the close of the signal bar and one bar late.

| ID | What was run | Result | Status |
|---|---|---|---|
| BT-17 | Follow the leader after a BTC jump | The best rules bear 1 to 3.5 bps per side when entered at once. One bar late the family keeps about 10% (median 0.51 to 0.04 bps). | ❌ |
| BT-18 | Fade after contagion; fade a 1-day relative-value gap | Highest break-even costs: contagion fade on 60-minute bars, hold 24 (13.6 bps median, -22 to +35 across coins, 0.2 trades a day), and relative value W=288 fade (11.2 bps, -55 to +53, positive in both halves on 6 to 7 of 20 coins). | 🟡 |
| BT-19 | What survives 9 bps per side | Pairs positive in both halves: follow 10 of 1,300 at once and 0 one bar late; relative value 13 of 288 at once and 10 one bar late; contagion 5 of 150; flow 0 of 208; reverse 0 of 450. About half of the best rows are AURORA (stale prices). | ❌ |
| BT-20 | Portfolio of the relative-value fade (equal weight, one bar late) | Both sides: 5.6% a year at zero cost, -3.6% at 9 bps. Long only: 13.6% falling to 8.7% (Sharpe 0.73 to 0.51), which includes market drift. | 🟡 |
| BT-21 | Resting-order entries, long side | Relative-value fade W=288: +91 to +95 bps per fill, but only 2.2% of signals fill (16 of 16 coins positive, Sharpe about 0.65). Contagion fade: +25 to +28 bps at 71% fills. Follow 5-minute jumps, hold 60: +10 to +12 bps at about 64% fills, with drawdowns of about 80% to 85%. Long only, so drift is included. | 🟡 |

---

## 10. Shocks, precursors and the order book

Added 2026-11-15. All rows are `HYP`.

**Units.** The magnitude of a 1-minute bar is m = |return| / (1-day volatility known before the bar). A *shock* is a bar with m of 2 or more; a *main shock* has m of 5 or more (or 8) with none that large in the hour before. In these units a main shock is the same thing on every coin and in every year.

### Standard units

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| ST-01 | In standard units the coins have the same distribution, and the hour of day drops out | Quantiles of raw and standardised returns, volume and ranges per coin; spread of each quantile across the six coins relative to its size; hour-of-day profile. | Yes for returns, mostly for volume. The 1% and 99% points of z differ across coins by 2% to 3% of their size (raw returns: 33% to 35%), the 0.1% points by 7% to 10% (raw: 34% to 36%). Relative volume agrees within 2% to 9% above the median; below it the thin coins still differ by 23% to 31% (more near-empty minutes). BTC by hour: the raw absolute return swings from 0.80 to 1.38 of its daily mean and raw volume from 0.75 to 1.56; z2 stays within 0.97 to 1.02 and relative volume within 0.96 to 1.05. | ✅ | HYP |

### Shocks as earthquakes

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| SE-01 | Omori: after a main shock, aftershocks become rarer as a power of the time elapsed | Share of bars with a move of 2+ (in 1-day sigmas) at each lag after a main shock (5+ or 8+, none in the hour before), minus the same event's rate 2 to 1 hours earlier; exponent p fitted over lags 1 to 240 with a jackknife error. | Yes, the same law on all six coins. After a shock of 5+ the shock rate is 36 pp above its pre-shock level in the next minute, 17 pp after 4 to 7 minutes, 4 pp after 32 to 63, and back to normal after about two hours. Excess rate ∝ lag^-p with p = 0.67 pooled (0.64 to 0.74 by coin); 0.72 for shocks of 8+. | ✅ | HYP |
| SE-02 | Foreshocks: shocks become more frequent in the hour before a main shock | Shock rate 60-31, 30-16, 15-6, 5-1 bars before a main shock, minus the baseline. A description: the main shock is in the future. | Yes. 9.8 pp above normal in the last 5 minutes and 2.8 pp in the 10 before that (17.3 and 5.7 pp before shocks of 8+). Half an hour or more before: nothing. | ✅ | HYP |
| SE-03 | A count of recent shocks raises the chance of a main shock beyond what the last hour's volatility already says | 1+ or 2+ shocks in the last 5 bars, 2+ or 4+ in 15, 4+ or 8+ in 60: a main shock within 15 or 60 bars, against other bars in the same cell of last-hour volatility (22 steps) and hour of day. | Yes: all 48 pooled rows, 6 of 6. After 2 or more shocks in the last 5 minutes a main shock follows within the hour 27.9% of the time against 8.5% otherwise; at the same volatility and hour the difference is +15.7 pp (z 55). After one or more: 18.2% against 7.4%, +8.5 pp matched. Holding the last hour's volatility fixed removes only about a tenth of the raw difference (+18.0 pp same hour, +15.7 pp same volatility): the clustering is faster than an hourly volatility measure can see. | ✅ | HYP |
| SE-04 | b-value: when large shocks are frequent relative to small ones, a main shock is near | Tail exponent (Hill) of the shock sizes of the last day or week in its lowest fifth: a main shock within 1 hour to 1 day, at the same volatility and hour. | No. At the 1-day window the sign is reversed for a mechanical reason: after a day with outsized shocks the 1-day yardstick is larger, so fewer bars count as main shocks (-1.5 to -4.7 pp, 5 to 6 of 6). One row of 12 supports (1-week window, shocks of 8+, next day: +5.3 pp). The tail exponent itself is 3.26 pooled and 3.1 to 3.5 by coin: one size law. | ❌ | HYP |
| SE-05 | Bigger main shocks have more and bigger aftershocks | Log-log slopes of the aftershock count, and of the largest aftershock, in the next hour on main-shock size; how often a bigger shock follows. | Yes. A main shock twice as large has about 31% more aftershocks (slope 0.39) and a largest aftershock about 35% bigger (slope 0.43), 6 of 6. The first shock of a sequence is not its largest in 22% of cases (16% for shocks of 8+); the largest aftershock is typically 0.69 of the main shock (median, BTC). | ✅ | HYP |
| SE-06 | After a main shock, price carries on or comes back; falls differ from rises | Standardised return over lags 1-5, 6-15, 16-60, 61-240 in the shock's direction, for falls, rises and the difference. | Mostly no. One row of 24: after an up-shock the next 5 minutes continue by 0.17σ (z 5.1, positive on 6 of 6, robust alone on 4). Nothing after falls, nothing beyond 5 minutes, and falls do not differ reliably from rises. | 🟡 | HYP |
| SE-07 | The chance of a main shock falls with the time since the last one | A main shock within the hour when the last one was under 1 hour ago against over 3 days ago, at the same hour, and at the same volatility and hour. | Yes. +15.7 pp (+14.1 pp at the same volatility); +8.3 and +7.4 pp for shocks of 8+. On BTC the hourly hazard is 25.9% under an hour after a shock, 11.0% at 1 to 6 hours and 7.5% to 8.6% beyond. | ✅ | HYP |
| SE-08 | A dead-quiet market in which volume starts to pick up is about to move | Lowest volatility fifth, no shock for an hour, last 15 bars' relative volume 1.3 times the hour's: a main shock, or a 3σ move, within 15 and 60 bars, against quiet bars without the pickup. | Yes, small. A 3σ move in the next 15 minutes follows 3.4% of quiet bars with a volume pickup against 2.5% without (+0.87 pp matched, z 10.3, 6 of 6); a main shock 1.3% against 0.9% (+0.35 pp, z 6.3). About +0.5 pp at 60 minutes. | 🟡 | HYP |
| SE-09 | Shocks in other coins raise this coin's chance of a shock, and some coins move first | Number of other coins with a move of 3+ in the last 5 minutes: a main shock here within 5, 15, 60 minutes, at the same own volatility and own recent shock. Net direction of the others' shocks: return here. Market-wide shocks (half the coins within 3 minutes): who is first. `hyp_xseis` | Yes, 6 of 6. With 2 or more other coins shocked, a main shock here in the next 15 minutes is 4.8 pp more likely (z 33.5); with half of them, +6.4 pp; still +8 to +9 pp over the next hour. Direction carries over weakly: +0.011σ over 5 minutes (z 4.0). In market-wide shocks BTC and ETH are among the first movers 60% of the time, XRP, SOL and ADA 47% to 48%, TRX 31%. | ✅ | HYP |

### What the last minutes look like before a shock or a trend

Top tenth and bottom tenth of the last 30 days against the middle (30% to 70%). Outcomes: a main shock (5+) within 15 bars; a 2σ trend over the next 60. Numbers below are pooled and at the same volatility, hour and size of the latest burst unless stated; w = 5 and 15 bars.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| PR-01 | Ranges widening over the last 5 to 15 minutes come before a shock or a trend | Mean range of the last w bars against the last 60. Same volatility and hour only (it is the burst). | Yes, the strongest single feature. A main shock within 15 bars follows 7.7% of top-tenth bars against 2.3% of middle bars (+5.1 pp matched, z 47; +4.9 pp for w = 15). A 2σ trend: 8.7% against 5.4% (+2.8 and +2.9 pp). Bottom tenth: -0.6 pp and -0.8 to -0.9 pp. 6 of 6. | ✅ | HYP |
| PR-02 | Long wicks (small bodies) come before a shock | Mean of 1 - body share over w bars. | Yes once the size of the burst is held fixed: +0.9 and +0.7 pp for a shock, +0.7 and +0.8 pp for a trend; full bodies with no wicks: -0.6 and -0.3 pp. At the same volatility alone the effect is zero, so wicks matter only relative to how much the closes moved. | 🟡 | HYP |
| PR-03 | Ranges large relative to close-to-close moves come before a shock | Range-based variance of the last w bars over their close-to-close variance. | Yes: +1.2 and +1.0 pp for a shock, +1.3 and +1.2 pp for a trend; low values -0.2 to -0.9 pp. The bars are travelling further than their closes show. | 🟡 | HYP |
| PR-04 | Closes pressed against the highs (or lows) come before a move that way | Mean close location over w bars. Also the next return after high minus after low. | A shock is a little more likely after either extreme (+0.2 to +1.0 pp). Direction is the other way for 5 bars: after closes pressed to the highs the next 5 bars are 0.021σ lower than after closes pressed to the lows (z -6.6, w = 5); nothing at 60. | 🔁 | HYP |
| PR-05 | Volume ramping up over the last 5 to 15 minutes comes before a shock or a trend | Relative volume of the last w bars against the last 60. | Yes, and beyond the burst: +2.6 and +2.2 pp for a shock (6.8% of top-tenth bars against 2.4% of middle bars, raw), +1.4 and +1.3 pp for a trend; falling volume -0.4 and -0.2 pp. At the same volatility alone: +4.3 and +4.2 pp. 6 of 6. | ✅ | HYP |
| PR-06 | Larger trades than usual come before a shock | Volume per trade over w bars against the previous day's (needs the trade count). | Yes: +1.2 pp for a shock at both windows, +0.4 to +0.5 pp for a trend; small trades -0.3 to -0.5 pp. | ✅ | HYP |
| PR-07 | One-sided taker flow comes before a move that way | Net taker buying / volume over w bars (needs taker buy volume). Also the next return after high minus after low. | One-sided flow either way raises shock odds over 15 bars (+0.4 pp after heavy buying, +0.8 pp after heavy selling). Direction is the other way: the next 5 bars go against the flow by 0.013 to 0.016σ (z -5.0 and -5.3); nothing at 60. Same sign as V-25 beyond one minute. | 🔁 | HYP |
| PR-08 | Straight-line price paths (high efficiency) come before a trend | Absolute return over w bars / sum of the absolute 1-bar returns. | Yes: +1.1 pp (w = 5) and +2.4 pp (w = 15) for a shock, +0.7 and +1.4 pp for a trend. Choppy paths: -0.1 to -0.2 pp. | ✅ | HYP |
| PR-09 | Gaps between one bar's close and the next bar's open (a thin market) come before a shock | Mean absolute gap between a bar's open and the previous close, in σ, over w bars. | Yes, in both directions: large gaps +0.6 pp for a shock and +1.1 to +1.3 pp for a trend; no gaps at all -0.7 to -1.3 pp and -0.8 to -1.5 pp. The nearest thing 1-minute bars have to a spread. | ✅ | HYP |
| PR-10 | Upper wicks longer than lower wicks (or the reverse) come before a move | Mean (upper wick - lower wick) / range over w bars. Also the next return after high minus after low. | No. +0.1 to +0.2 pp for a shock at either extreme, and no direction (z -0.0 to 1.3). | ❌ | HYP |
| PR-11 | Moves speeding up over the last 5 to 15 minutes come before a shock | Mean absolute z of the last w bars against the last 60. Same volatility and hour only (it is the burst). | Yes: +3.6 pp for a shock at both windows (6.0% to 6.4% against 2.4% to 2.5%), +1.9 and +2.1 pp for a trend; slowing -0.5 and -0.6 to -0.8 pp. 6 of 6. | ✅ | HYP |
| PR-12 | A large range per unit of volume (price moving easily) comes before a shock | Range expansion minus volume ramp. | The opposite. A large range per unit of volume does nothing or slightly less (-0.3 to -0.1 pp). A small one, heavy volume with little range, comes before shocks (+0.7 to +0.8 pp) and trends (+0.4 to +0.5 pp). | 🔁 | HYP |

### Order book and trades in the seconds before a jump

BTC spot, one day (2026-10-01), 1-second grid, 86,398 seconds. A jump = a 1-second mid move of 8σ or more (σ from the last 5 minutes), first in a minute. Features ranked against their own last 30 minutes; top and bottom tenth against the middle, at the same volatility and last-5-second burst. Standard errors from 5-minute blocks; the two halves are the two halves of that day. One day: a first look.

| ID | Hypothesis | Test | Result | Status | Source |
|---|---|---|---|---|---|
| MB-01 | A wide spread comes before a 1-second jump | Spread relative to its last 10 minutes: a jump within 10 and 60 seconds. | Cannot be judged here. BTC spot sits at a one-tick spread (median 0.0012 bps), so there is almost nothing to rank; z under 1. Needs a book where the spread moves (futures, thinner coins). | 🔧 | HYP |
| MB-02 | A thin book (little size on 5 levels) comes before a jump | Depth on 5 levels, both sides, relative to its last 10 minutes. | Nothing on this day (z under 2 either way). | 🔧 | HYP |
| MB-03 | Book levels far apart come before a jump | Distance from the best price to the 5th level. | Nothing on this day (z under 1). | 🔧 | HYP |
| MB-04 | Trades arriving fast come before a jump | Trade count of the last 5 and 30 seconds relative to the last 10 minutes. | For the last 5 seconds, yes: a jump within 10 seconds is 2.1 pp more likely on a base of 2.5% (z 3.8, both halves of the day positive); within 60 seconds +4.3 pp on 14.3% (z 2.6, not robust). Nothing from the 30-second rate. | 🟡 | HYP |
| MB-05 | Large trades come before a jump | Volume per trade over the last 5 and 30 seconds. | Nothing robust (best: last 30 seconds, jump within 60, +4.6 pp, z 2.2). | 🔧 | HYP |
| MB-06 | Quotes changing fast come before a jump | Mid changes per second over the last 5 and 30 seconds. | Nothing robust (z 1.2 to 2.3 for the high state). | 🔧 | HYP |
| MB-07 | The book's imbalance says which way the next move goes | Top tenth = +1, bottom tenth = -1 against the middle: mid return over the next 1, 5, 30 seconds, at the same own return over the last 5 seconds. | Yes on this day. The mid moves toward the heavier side by 0.64σ over the next second and 0.70σ over 5 (z 36 and 32; 1σ is about 0.35 bps here), still 0.58σ at 30 seconds; the same at the best prices and over 5 levels, and the same in both halves of the day. Ranks instead of raw slopes: no exploding estimates (B1, N-10). | 🟡 | HYP |
| MB-08 | Taker flow imbalance says which way the next move goes | Net taker buying / volume over the last 5 and 30 seconds. | Yes on this day, weaker than the book: +0.17 to +0.20σ over 1 to 5 seconds (z 10 to 13), +0.15 to +0.17σ at 30 seconds (B3). | 🟡 | HYP |
| MB-09 | When one side of the book is pulled, price moves toward that side | Change in log bid depth minus change in log ask depth over the last 5 and 30 seconds. | Yes on this day: +0.41 to +0.46σ over 1 to 5 seconds toward the side that thinned (z 24 to 30), +0.30 to +0.35σ at 30 seconds. | 🟡 | HYP |

**Null check.** Every test about direction was run again on mirrored copies of BTC and SOL: each bar reflected around the previous close with probability ½, two paths per coin, full history. Sizes, ranges and volume are untouched; direction is a coin flip. Result: 3,032 direction rows, 4 with a verdict, 0 with a verdict on every path, and 4.4% of rows beyond |z| 1.96 where 5% is expected. The first version of P-22, P-23 and TR-04 failed this check: it counted moves in one direction only, and the bars after a band break are more volatile than their controls. Those rows now score a move that way minus the same move the other way, and pass. Tests about size (shocks, volatility, volume) are not covered by this check: mirroring leaves sizes as they are.

---

## 11. Contradictions and checks

Settle these before building on the results.

1. **Is volume mean reverting?** The section summary says "roughly mean reverting"; the test cell says "No, but it has lots of memory" (V-02). The long-memory estimate in your notes (fractional d, Hurst) is the test that settles the wording.
2. **Volume flips sign between two modules.** V-09: high-volume 10-minute jumps continue more (retrace to extend 0.63 to 0.81, against 0.83 to 0.95 for low volume). P-07: low-volume moves continue more (0.80 to 0.87 against 0.91 to 0.98). The event definitions differ. Resolve it before volume becomes a state feature.
3. **Relative value at one day.** X3-a says the hedged gap widens at one day, yet the W=288 fade rule shows a positive median break-even (BT-18). That rule trades the coin unhedged, its range across coins is -55 to +53 bps, and the hedged *follow* version is positive too (3 bps). Compare hedged and unhedged side by side before reading it as relative value.
4. **Unstable order-book estimates.** F1-b, F1-c and B1 to B3 have slopes thousands of times larger in one half than in the other. Those rows can't be read until that is fixed.
5. **AURORA and CRO.** Their closes are unchanged in 51% and 34% of minutes. Their lead-lag scores, and about half of the best 9 bps rows, are probably stale prices.
6. **Gold maker results** (BT-15) are on mid prices without a spread.
7. **EURUSD is missing** from this run. The earlier results used it as one of the two non-crypto checks.
8. **Four coins are one factor.** ETH, DOGE and SOL correlate 0.55 to 0.84 with BTC on 1-hour returns, so four agreeing results are closer to one. The path study and most `PREV` rows rest on these four.
9. **Survivors only.** The coin list has no dead coins (LUNA, FTT), so tail and floor estimates are too kind.
10. **Not causal yet.** The earlier event studies used full-sample volume terciles, quantiles and hour-of-week profiles. That is fine for discovery and a leak once they become model inputs.
11. **Hold-outs.** The pattern maker's last 20% is unevaluated. The market-maker and cross-asset grids have now seen the whole sample.
12. **Many tests.** 2,457 on the cross-asset board alone. Trust what repeats across assets and across both halves.
13. **Hit rate and mean return disagree** (PS-13, PS-14, PS-16). After a close 2 sd under its average the next move is up more often than down, yet the mean return is about zero; above the average the next move is down more often and the mean is positive. A fixed target and stop scores the first, a hold-for-h-bars rule scores the second. Decide which one the strategy is before reading these rows.
14. **Calmer is not the same as over** (V-29, P-22, P-23, TR-04). After a drop, volume falling back makes every further move rarer, up and down alike. A test that counts only moves in one direction reads that as a signal. The `HYP` rows therefore score "that way minus the other way"; older rows that count one side only (V-24, P-06) should be re-read with this in mind.
15. **Shares of up bars** are biased wherever unchanged bars are common. Use ups minus downs.
16. **P-14 on coarse-tick coins is the bid-ask bounce.** On TRX, ADA and XRP a 0.25σ gap is about one tick.
17. **Six coins, one factor.** The `HYP` rows are BTC, ETH, SOL, XRP, ADA, TRX. The pooled standard errors count common days once, but it is still one market and one period, with no dead coins.
18. **Sizes are in σ, before costs.** 0.05σ on an hourly BTC bar is roughly 2 to 3 bps; 9 bps per side is far above almost every directional effect in section 10. Read those rows as states for a maker (when to quote, how wide, which side), not as taker entries.
19. **One day of order book** behind MB-01 to MB-09.

---

## 12. Backlog

### A. Ideas written in the notebook, not tested yet

From the first cell:

- [ ] Take out the top 60% of volume. How much does price move in the windows that are left?
- [ ] Are the windows with the flattest volume also the windows with the flattest returns?
- [ ] Participation on sudden corrections: is it nominal or dollar value?
- [ ] Does a higher mean volume for a period mean higher absolute returns once the top 5% or 10% of outliers are removed?
- [ ] Large volume on a drop or jump as participation when price is off its relative value; low volume at the "correct" price.
- [ ] Large volume into a rebound.
- [ ] What happens between "significantly smaller volumes"?
- [ ] Do prices stay inside the area between big negative-volume and big positive-volume bars?
- [ ] "En ulykke kommer sjældent alene": after a drop, how long until the next one, with drops defined as volume above 2σ? (Across coins: X4. Per coin: V-21 to V-24.)

Volume:

- [ ] Big volume followed by continued big volume, against big volume fading into smaller (the peak profile): does the second mean a drop and a recovery of less than 100%?
- [ ] Is gold the exception for more of the market? Do the distributions differ by year?
- [ ] Long and short memory: fractional d (GPH or local Whittle), DFA Hurst exponent, autocorrelation at 1 hour, 1 day and 1 week.
- [ ] One model with total volume share at the level, time and volume combined.
- [ ] At a high-volume area, does price bounce or pass through? A touch says price got there; a reaction says the level mattered.
- [ ] Volume "before but leading up to" a move, against volume "during" it.
- [ ] "Proper mean reversion of low volume / high volume to price before."

Price:

- [ ] Retests inside "max price ± X%" with a fixed band (P-08 uses volatility bands).
- [ ] Session-gap and US-open tests on index data (the optional US500 and US100 download was not run).

Volatility:

- [ ] High-more-volatile against low-more-volatile periods, and what the highs and lows do next (VO-01).
- [ ] Length of the volatility cycle, and whether the position in it says anything about the next move (VO-02).

Backtests and data:

- [ ] Your own market-maker slot: more entry, exit and stop features.
- [ ] Your own cross-asset rule.

### B. Hypotheses the results point to

These are suggestions drawn from the tables above, not results. The first three can be tested by joining regime-engine states to the trades.

| ID | Hypothesis | Comes from | First test |
|---|---|---|---|
| N-01 | The 1% dip bracket wins more often when the fill bar is on low volume | BT-16 (+1.90 against +0.15 bps), BT-09 | Win rate and bps by `participation` state, scored out of sample. Baseline to beat: 46% to 47% wins against about 55% needed (BT-06). |
| N-02 | The dip bracket does better in high-volatility states than in calm ones | BT-16 (wild +1.35, calm -0.24) | The same split by `vol_level`. |
| N-03 | Dip-buying in the 1 to 6 hours after a BTC crash or a broad crash loses more than usual | X4-b, X4-d | Split by hours since the last 3σ hourly down-jump in BTC, and by `risk` state. |
| N-04 | Rises fade and drops do not: a sell-the-rise bracket beats its mirror, a buy-the-drop bracket does not | P-05, P-06 | Re-run the fade and continuation brackets on the 26 assets, both directions under one rule. |
| N-05 | Heavy BTC taker buying over the last 15 to 60 minutes is followed by lower returns in the other coins, by enough for a maker to use | X5, V-25 | Use it as a filter on bids; score with touch and through fills. |
| N-06 | After a BTC 3σ minute, a resting order in the other coins captures the catch-up | X2-c, BT-21 | Hedged instead of long only, one bar late, AURORA and CRO left out. |
| N-07 | Targets and stops in units of current volatility beat fixed percentages | PS-01, PS-03, BT-13 | The same bracket with distances scaled by the volatility state, compared out of sample. |
| N-08 | The 1-hour gap to β × BTC closes on a fixed set of coins (LTC, NEAR, XRP, DOGE) and not on the rest | X3-a | Freeze the list, then test on data after 2026-10-24 with a maker entry. |
| N-09 | High volume at the start of a move means continuation; high volume late in a move means exhaustion | Check 2 in section 11 | One event definition, with volume measured before, during and after the move. |
| N-10 | Order-book imbalance predicts the next 1 to 10 seconds once the regression is stable | B1 to B3 | Rank or winsorised regression, checked day by day. |
| N-11 | After 2 or more shocks in 5 minutes, a resting bid is filled into a further shock more often than it earns: pulling or widening quotes for the next 15 to 60 minutes improves markout | SE-03, SE-07 | Join the shock count to the fills of the maker backtest; compare markout and stop-outs with and without the filter, out of sample. |
| N-12 | Quotes can come back on a schedule: the extra shock rate decays as lag^-0.67, so half of it is gone after about 3 minutes and three quarters after about 8 | SE-01 | Re-entry delay of 1, 3, 8, 20 minutes after a shock, same backtest. |
| N-13 | Range expansion, volume ramp and efficiency together mark the start of a 60-minute trend better than any one of them | PR-01, PR-05, PR-08, TD-01 | One state = all three in their top fifth; 2σ-trend rate and direction (ups minus downs), on the 26 assets. |
| N-14 | A band break (P-22, P-23) is a usable skew for a maker: quote one side only for 10 to 30 minutes | P-22, P-23 | Markout of bids against asks after breaks, one bar late, touch and through fills. |
| N-15 | Buying 2 sd under the 20-bar average works with a small target and no tight stop, and fails as hold-for-h | PS-13, check 13 | Bracket grid on the same events; compare with the hold-for-h mean. |
| N-16 | Shocks in other coins are an earlier warning than the coin's own volatility | SE-09 | Add the count of other coins shocked in the last 5 minutes to the regime engine's `risk` axis; score the hazard out of sample. |
| N-17 | Book imbalance and one-sided pulling of depth predict the next 1 to 30 seconds on every day and on futures | MB-07, MB-09, N-10 | `hyp_micro.run_lab(L)` over all book days; the rank-based rows do not blow up the way B1 to B3 did. |

### C. Re-runs and fixes

- [ ] Run `hypothesis_tests.ipynb` on the 26 assets (about 5 minutes per asset per core) and replace the six-coin numbers in the `HYP` rows.
- [ ] Run the 13 suites on the 26 assets and save their scoreboards, so this log can cite stored numbers: `volume_basics`, `volume_meanrev`, `volume_memory`, `volume_vap`, `volume_shapes`, `volume_signals`, `jump_volume`, `return_volume`, `taker_flow`, `price_structure`, `price_events`, `price_extra`, `volatility`.
- [ ] Fix the EURUSD loader (timestamp column).
- [ ] Run the mirror-surrogate null check on the 26-asset run.
- [ ] Evaluate the pattern maker's last 20% once, with the config frozen first.
- [ ] Add 1-minute futures klines for F1-d, and ETH and SOL order books for B1 to B3.
- [ ] Fix the unstable slopes in F1-b, F1-c and B1 to B3.

---

## 13. Template for a new hypothesis

Copy this block, fill it in before running anything, and add a row to the right table when the result is in.

```markdown
### N-xx: <short name>

- **Hypothesis:** <one sentence that can turn out wrong>
- **Why:** <the result or idea it comes from>
- **Data:** <assets, period, bar size>
- **Event or state:** <what has to be true at time t, using only data up to t>
- **Outcome:** <what is measured, and over which horizon>
- **Null:** <control bars, mirror surrogate, or one bar late>
- **Pass rule, set before running:** <for example q at most 0.05 in its family, same sign in both halves, on at least N assets, above X bps after costs>
- **Result:**
- **Status:** ⏳
- **Date:**
```

Row format for the tables:

```markdown
| N-xx | hypothesis | test | result with the key numbers | status | source |
```

Before a row gets a ✅:

- [ ] Same sign in both halves, and q at most 0.05 inside its family
- [ ] Repeats on assets outside BTC, ETH, DOGE and SOL
- [ ] Still there one bar late, with AURORA and CRO left out
- [ ] Scored at 0 and at 9 bps per side, with touch and with through fills
- [ ] Every input is known at time t: no full-sample quantiles
- [ ] Direction is scored as "that way minus the other way" (returns, or ups minus downs), never as a one-sided share
- [ ] The mirrored-path null shows nothing for it on every path (`hs.null_report`)




# Quantitative Finance Research Notes — Extracted from 10 Screenshots

The screenshots come from Quant Research Decoded and cover several connected ideas: volatility forecasting, regime classification, jump clustering, mathematical physics applied to financial markets, and dynamic position sizing.

The most useful underlying concept is that market behaviour should be classified across multiple dimensions, and trading strategies and position sizes should adapt to those dimensions.

I'll separate what is actually presented in the screenshots from the mathematical interpretation, potential trading applications, and claims that still require validation.

## 1. Overview of the extracted models

| Model / concept              | Main purpose                                                       | Potential trading application                |
| ---------------------------- | ------------------------------------------------------------------ | -------------------------------------------- |
| ZERO­LINE_δ.1                | Regime classification using jump clustering and discrete states    | Detect transitions between market regimes    |
| HARMONIC_Ψ.1 / CVRC          | Volatility resolution clustering across time scales                | Forecast volatility expansion                |
| TITAN_0.1                    | Implied-volatility surface and regime probabilities                | Volatility forecasting and risk allocation   |
| WAVE_σ.9                     | Distinguish smooth trends from choppy price movement               | Trend versus mean-reversion selection        |
| ζ-Field                      | Combine multiple mathematical fields into a market-state surface   | Multidimensional regime representation       |
| Time Dynamics Model          | Measure changing temporal characteristics of returns               | Identify unstable or accelerating conditions |
| Effective Mass / Temperature | Translate spatial dispersion into a risk indicator                 | Adaptive leverage and position sizing        |
| Position Size Optimisation   | Change exposure without necessarily changing directional forecasts | Portfolio risk management                    |

These are names and descriptions from the posts, not independently established or validated quantitative models.

## 2. ZERO­LINE_δ.1 — Jump clustering and regime classification

Screenshot 1

This model discretises a return-related process into levels and measures how frequently the process moves between those levels.

### Mathematical construction

The screenshot gives:

\\[ n(t)=\left\lfloor \frac{R_t-R\_{\min}}{\Delta R}(N_L-1) \right\rfloor \\]

where:

- \\(R_t\\): cumulative return or another return-derived state variable.
- \\(R\_{\min}\\): lower boundary.
- \\(\Delta R\\): scaling range.
- \\(N_L\\): number of discrete levels.
- \\(n(t)\\): current discrete state.

For a bounded state variable, this should be clipped to \\([0,N_L-1]\\), and the scaling parameters should be estimated using historical information only.

The screenshot then defines upward and downward level-crossing events:

\\[ \Delta n_t=n_t-n\_{t-1} \\]

\\[ a_t^\dagger= \mathbf 1\_{\\{\Delta n_t>0\\}}|\Delta n_t| \\]

\\[ a_t= \mathbf 1\_{\\{\Delta n_t<0\\}}|\Delta n_t| \\]

These are labelled creation and annihilation events, borrowing terminology from quantum mechanics.

Their practical meaning is much simpler: upward and downward movements across discrete return levels.

The rolling occupation density is:

\\[ P(n,t)=\frac{1}{W} \sum\_{\tau=t-W+1}^{t}\delta\_{n,n\_\tau} \\]

This measures the fraction of observations spent in each discrete level over a rolling window.

### Useful features to extract

We can derive:

State occupancy entropy

\\[ H_t=-\sum_n P(n,t)\log P(n,t) \\]

Transition intensity

\\[ J_t=\frac{1}{W}\sum\_{\tau=t-W+1}^{t}|\Delta n\_\tau| \\]

Directional imbalance

\\[ I_t=\frac{\sum a\_\tau^\dagger-\sum a\_\tau} {\sum a\_\tau^\dagger+\sum a\_\tau+\epsilon} \\]

State persistence

\\[ S_t=\frac{1}{W-1}\sum\_{\tau} \mathbf1\_{\\{n\_\tau=n\_{\tau-1}\\}} \\]

These quantities could help distinguish stable, directional, turbulent and transitional regimes.

The screenshot also reports a sample entropy of 36%, purity of 38%, and an occupation-related statistic. Their exact normalisations are not sufficiently documented to reproduce them.

### Trading hypothesis

When state occupancy becomes more dispersed and transitions become more frequent, the market may be entering a turbulent regime.

Test whether increases in \\(H_t\\) and \\(J_t\\) predict future realised volatility, jumps or trend breakdowns.

Important: This does not automatically imply a sell signal. Increasing volatility can accompany both upward and downward moves.

## 3. HARMONIC_Ψ.1 — Convolutional Volatility Resolution Clustering

Screenshot 2

This is one of the more interesting ideas in the collection.

The model represents volatility across two dimensions:

- Time, or observation window.
- Resolution, measured in weeks in the screenshot.

The resulting 3D surface contains peaks and ridges corresponding to volatility concentrations at different scales.

### Mathematical interpretation

Define realised volatility over horizon \\(h\\):

\\[ \sigma_t(h)= \sqrt{\frac{A}{h} \sum\_{i=0}^{h-1}(r\_{t-i}-\bar r\_{t,h})^2} \\]

where \\(A\\) is an annualisation factor appropriate to the sampling frequency.

We can construct a multiscale volatility surface:

\\[ V(t,h)=\sigma_t(h) \\]

and apply convolutional smoothing:

\\[ \widetilde V(t,h) =\sum\_{i,j}K(i,j)V(t-i,h_j) \\]

The exact CVRC kernel and algorithm are not disclosed in the screenshots, so this is a proposed reconstruction rather than the author's implementation.

### Trading application

Potential features include:

- Volatility-surface slope across horizons.
- Surface curvature.
- Concentration of high-volatility regions.
- Volatility clustering persistence.
- Short-horizon versus long-horizon volatility ratios.
- Speed of volatility-surface expansion.

For example:

\\[ Q_t=\frac{\sigma_t(5)}{\sigma_t(60)} \\]

where the horizons refer to five and sixty bars.

If short-horizon volatility rises sharply relative to long-horizon volatility, this may signal a developing volatility shock.

The valuable research question is whether the multiscale surface predicts future volatility better than standard HAR-RV, EWMA or GARCH benchmarks.

## 4. TITAN_0.1 — Implied volatility and regime probabilities

Screenshot 7

The displayed model uses an implied-volatility surface with:

- Moneyness \\(K/S\\).
- Time to expiration.
- Implied volatility.
- Regime probabilities.

The screenshot shows:

\\[ P(\text{Low})=59\\%,\quad P(\text{Medium})=40\\%,\quad P(\text{High})=1\\% \\]

These are an example of the model's output, not probabilities we can independently verify.

### Potential feature engineering

Given an implied-volatility surface:

\\[ \sigma\_{\mathrm{IV}}(K/S,\tau,t) \\]

we can calculate:

| Feature                      | Interpretation                                     |
| ---------------------------- | -------------------------------------------------- |
| ATM implied volatility       | Market-implied volatility level                    |
| Term-structure slope         | Near-term versus longer-term uncertainty           |
| Skew                         | Relative pricing of downside versus upside options |
| Surface curvature            | Smile shape and tail-risk pricing                  |
| IV minus realised volatility | Implied versus historical volatility premium       |
| Surface change               | How option-market expectations are evolving        |

A regime model could estimate:

\\[ P(Z\_{t+h}=k\mid\mathcal F_t) \\]

for \\(k\in\\{\text{low, medium, high volatility}\\}\\).

For crypto trading, this may be particularly interesting for BTC and ETH, where options-market information can complement spot and futures data.

However, an implied-volatility surface cannot be reconstructed from spot OHLCV alone. Historical options quotes would be required.

## 5. WAVE_σ.9 — Smooth trends versus turbulent markets

Screenshot 8

The post makes an important distinction:

> A smooth upward trend and a choppy upward trend can have similar net returns but very different trading characteristics.

It proposes using the geometry of a surface to distinguish smooth directional movement from repeated oscillations.

### A practical reconstruction

Define directional efficiency:

\\[ ER_t= \frac{|p_t-p\_{t-W}|} {\sum\_{i=t-W+1}^{t}|p_i-p\_{i-1}|} \\]

where \\(p_t\\) is log price.

This quantity lies between zero and one.

- High \\(ER_t\\): movement is relatively directional.
- Low \\(ER_t\\): movement is relatively oscillatory.

We can also calculate realised variance:

\\[ RV_t=\sum\_{i=t-W+1}^{t}r_i^2 \\]

and a roughness measure:

\\[ C_t= \frac{\sum\_{i=t-W+2}^{t}|r_i-r\_{i-1}|} {\sum\_{i=t-W+1}^{t}|r_i|+\epsilon} \\]

Together these describe different aspects of market movement.

### Trading implications

| Market condition                 | Candidate approach                                     |
| -------------------------------- | ------------------------------------------------------ |
| High efficiency, low roughness   | Trend following                                        |
| Low efficiency, high roughness   | Mean reversion, subject to costs                       |
| High efficiency, high volatility | Momentum with reduced risk                             |
| Low efficiency, high volatility  | Defensive positioning or selective liquidity provision |
| Low volatility, rising roughness | Watch for a possible regime transition                 |

The screenshot's claim that a 3D surface reveals future strategy P&L is not established by the image. It would require prospective validation.

## 6. ζ-Field — Combining multiple mathematical fields

Screenshot 9

The post shows a proprietary composite field:

\\[ \Xi_t(x,y)= \operatorname{Norm}\_{[0,100]} \left[ V+F+C+B+S+A+H+J+Q+T \right] \\]

The terms have additional arguments in the original expression, but their precise definitions are not supplied.

The broad concept is a multidimensional representation of market state, incorporating several interacting effects.

### Useful interpretation

Instead of representing a market with a single regime label, define a state vector:

\\[ \mathbf z_t= \begin{bmatrix} \text{trend}\\\ \text{mean reversion}\\\ \text{volatility}\\\ \text{jump intensity}\\\ \text{liquidity}\\\ \text{market breadth}\\\ \text{turbulence}\\\ \text{cross-asset dependence} \end{bmatrix} \\]

Then a transformation:

\\[ \Xi_t=f\_\theta(\mathbf z_t) \\]

could produce a low-dimensional state representation.

This could be constructed using PCA, autoencoders, Gaussian mixtures, hidden Markov models or a carefully specified composite score.

Research warning: Combining many indicators into one visually impressive surface does not guarantee more predictive information. Feature redundancy, unstable scaling and overfitting become major concerns.

## 7. Time Dynamics Model — Temporal gradients

Screenshot 10

The post displays:

\\[ Z(x,y)=F(\beta,\alpha,\tau,\nabla\tau;x,y,t) \\]

and defines a temporal gradient:

\\[ \nabla\tau= \frac{\operatorname{sd}(|\Delta r_t|)} {\operatorname{mean}(|r_t|)} \\]

with:

\\[ \Delta r_t=r\_{t+1}-r_t \\]

This is a measure of variability in changes of returns, relative to the typical absolute return.

### Important look-ahead issue

The screenshot explicitly uses \\(r\_{t+1}\\).

That is future information when predicting at time \\(t\\).

For a causal implementation, define:

\\[ \Delta r_t=r_t-r\_{t-1} \\]

and compute the rolling feature using only observations available at the decision time.

A candidate implementation is:

\\[ G_t= \frac{ \operatorname{std}\_{W}(r_i-r\_{i-1}) }{ \operatorname{mean}\_{W}(|r_i|)+\epsilon } \\]

This may help detect changes in market roughness, although its predictive value remains untested.

The accompanying S&P 500 chart shows a strategy line outperforming buy-and-hold over the displayed period, but does not establish out-of-sample performance.

## 8. Effective Mass and Temperature — Physics-inspired risk allocation

Screenshot 4

The post references the Hawking temperature equation:

\\[ T_H=\frac{\hbar c^3}{8\pi GMk_B} \propto\frac{1}{M} \\]

It then proposes an effective mass based on pairwise distances between points:

\\[ M\_{\mathrm{eff}}= \frac{2}{n(n-1)} \sum\_{i\<j}\\|\mathbf r_i-\mathbf r_j\\| \\]

The screenshot writes this in terms of pairwise spatial distances, followed by an inverse relationship:

\\[ T=\frac{1}{M\_{\mathrm{eff}}} \\]

The proposed trading interpretation is:

- High temperature: reduce exposure.
- Low temperature: more stable conditions, potentially permitting greater exposure.

### Mathematical caveat

The physics analogy is not a derivation of financial risk.

In particular, larger pairwise dispersion produces larger \\(M\_{\mathrm{eff}}\\) and therefore lower \\(T\\). Depending on how the points are defined, greater dispersion could actually represent greater market instability.

Therefore, the mapping between mass, temperature and risk must be empirically established.

### Better trading implementation

Treat the proposed temperature as a candidate feature:

\\[ T_t=\frac{1}{M\_{\mathrm{eff},t}+\epsilon} \\]

Then test whether it predicts:

- Future realised volatility.
- Maximum adverse excursion.
- Future drawdown.
- Cross-asset correlation changes.
- Liquidity deterioration.

Only after validation should it influence position sizing.

## 9. Dynamic position sizing

Screenshots 3, 5 and 10

This is perhaps the most immediately applicable idea.

One screenshot displays a position-sizing expression of the approximate form:

\\[ g_t= \frac{\nu}{\sqrt{T}\hat\sigma_t} \cdot \Psi(\Gamma_t^{(\beta)}) \cdot \mathcal J[\tilde s_t] \\]

The exact definitions of \\(\Psi\\), \\(\Gamma\\) and \\(\mathcal J\\) are not given.

Its broad structure is:

\\[ \text{Position size} = \text{Volatility scaling} \times \text{Market-state adjustment} \times \text{Signal adjustment} \\]

### Practical formulation

For asset \\(i\\):

\\[ w\_{i,t}= \operatorname{clip} \left( \frac{\sigma\_{\mathrm{target}}} {\hat\sigma\_{i,t}+\epsilon} \\,c\_{i,t}\\,s\_{i,t}, -w\_{\max},w\_{\max} \right) \\]

where:

- \\(\sigma\_{\mathrm{target}}\\): target risk.
- \\(\hat\sigma\_{i,t}\\): forecast volatility.
- \\(c\_{i,t}\\): regime-dependent confidence or risk multiplier.
- \\(s\_{i,t}\\): signed trading signal.
- \\(w\_{\max}\\): maximum exposure.

This formulation can be applied to trend following, mean reversion or breakout strategies.

### Critical point from the caption

The author explicitly warns that full-sample means and standard deviations, as well as future returns \\(r\_{t+1}\\), can introduce look-ahead bias.

This is one of the most valuable observations in the entire collection.

For a legitimate backtest:

- All features must be available before the order decision.
- Rolling normalisation must use historical observations.
- Parameters must be fitted only on training data.
- Orders must be executed at achievable prices.
- Transaction fees, spread, slippage and partial fills must be included.

## 10. An integrated research framework

The screenshots collectively suggest a system with three main layers.

Layer 1 — Market observations

OHLCV · Order book · Trades · Futures · Options · Cross-asset data

Volatility

Multiscale RV, IV, clustering

Market structure

Trend, efficiency, roughness

Transitions

Jumps, entropy, occupancy

Dependence

Breadth, correlations, lead–lag

Layer 2 — Regime engine

Probabilities of direction, volatility, turbulence and transition

Strategy selection

Trend, reversion, breakout, defensive

Risk allocation

Sizing, inventory, leverage, limits

Layer 3 — Execution and validation

Net P&L · Drawdown · Turnover · Fill probability · Calibration · Out-of-sample results

### Research priorities for your crypto trading system

Given your interest in minute-level crypto strategies and adaptive market states, I would prioritise the following experiments:

| Priority | Experiment                                | Primary test                                                      |
| -------- | ----------------------------------------- | ----------------------------------------------------------------- |
| 1        | WAVE-style trend efficiency and roughness | Does it improve trend/reversion strategy selection?               |
| 2        | Multiscale volatility surface             | Does it predict volatility better than HAR-RV/EWMA?               |
| 3        | ZEROLINE jump clustering                  | Does state-transition intensity predict future jumps?             |
| 4        | Regime-adjusted position sizing           | Does it improve risk-adjusted net returns?                        |
| 5        | Cross-asset volatility and breadth        | Does market-wide information improve individual-asset forecasts?  |
| 6        | Composite ζ-Field                         | Does nonlinear feature combination outperform simpler models?     |
| 7        | Effective-mass temperature                | Does it add predictive value beyond ordinary dispersion measures? |
| 8        | Options-implied volatility surface        | Does IV add information beyond spot/futures features?             |

These should be tested as separate hypotheses before combining them.

## 11. What is credible, and what remains speculative?

| Claim or idea                                                 | Assessment                                    |
| ------------------------------------------------------------- | --------------------------------------------- |
| Volatility clustering                                         | Well-established empirical phenomenon         |
| Multiscale volatility modelling                               | Established and worth testing                 |
| Regime-dependent position sizing                              | Sound research direction                      |
| Return-path roughness matters                                 | Reasonable and testable                       |
| Jump clustering may reveal transitions                        | Plausible, requires forecasting tests         |
| 3D surfaces predict future strategy P&L                       | Not demonstrated                              |
| Volatility spikes can reliably be predicted before they occur | Not demonstrated                              |
| Physics-inspired effective temperature measures market risk   | Speculative                                   |
| Proprietary ζ-Field offers superior forecasts                 | Cannot assess without definitions and results |
| Attractive backtest charts prove profitable strategies        | No; insufficient evidence                     |

A particularly important distinction is between descriptive state estimation and predictive state forecasting. A model may classify today's market accurately without providing any useful information about tomorrow's market.

Similarly, a volatility forecast is not automatically a profitable trading signal. Its value depends on how it changes trade selection, execution and risk.

## 12. Recommended research outputs

For each model, I would preserve a consistent research record containing its mathematical definition, feature inputs, forecast target, causal implementation, baseline comparison, test results and limitations.

The first four models I would implement are:

1. Market roughness and directional efficiency, to distinguish trend from oscillation.
2. Multiscale volatility clustering, to estimate volatility states and transitions.
3. Discrete-state jump and occupation statistics, to measure jump intensity, persistence and entropy.
4. Dynamic risk and inventory sizing, to translate validated state information into portfolio decisions.

For Revolut X, these should ultimately be evaluated against maker/taker fees, realistic fill assumptions and the actual net returns of your strategies.

The main insight worth retaining from these screenshots is not the physics terminology or the 3D visualisations. It is the possibility of constructing a multidimensional, probabilistic market-state model that controls both strategy selection and position sizing, with every component independently validated before integration.


# Quantitative Finance Research Notes — Part 2

These 10 additional screenshots expand the earlier collection in three particularly useful directions: time dynamics, conditional drawdown risk, and multiscale volatility decomposition.

Several images show different frames of the same model, so I'll consolidate them rather than repeat the same material.

## 13. Time Dynamics Model — Four dimensions of market behaviour

The first three screenshots provide the missing definitions for the previously discussed time-dynamics model:

\\[ Z(x,y)=F(\beta,\alpha,\tau,\nabla\tau;x,y,t) \\]

The model combines four quantities.

| Component                          | Formula shown                                                         | Interpretation                  |
| ---------------------------------- | --------------------------------------------------------------------- | ------------------------------- |
| Velocity / drift \\(\beta\\)       | \\(\mu/\sigma\\)                                                      | Risk-adjusted directional drift |
| Jerk \\(\alpha\\)                  | Mean second difference                                                | Changes in return dynamics      |
| Proper time deviation \\(\tau\\)   | \\(S_n/(\sigma\sqrt n)\\)                                             | Normalised cumulative deviation |
| Temporal gradient \\(\nabla\tau\\) | Standard deviation of return changes divided by mean absolute returns | Instability of return dynamics  |

### 13.1 Velocity — Risk-adjusted drift

The screenshot defines:

\\[ \boxed{\beta=\frac{\mu}{\sigma}} \\]

This is essentially a per-period signal-to-noise ratio for returns, rather than physical velocity.

A rolling implementation is:

\\[ \beta_t= \frac{\operatorname{mean}(r\_{t-W+1:t})} {\operatorname{std}(r\_{t-W+1:t})+\epsilon} \\]

A positive value indicates positive average returns relative to their dispersion; a negative value indicates the opposite.

Trading application: Compare risk-adjusted drift across assets and time horizons to help distinguish directional conditions from noisy markets.

### 13.2 Jerk — Second differences

The screenshot gives:

\\[ \boxed{ \alpha= \frac{1}{n-2} \sum\_{t=1}^{n-2} (r\_{t+2}-2r\_{t+1}+r_t) } \\]

This measures the average second difference of returns.

Strictly speaking, if returns are treated as the first differences of log prices, this is a third finite difference of log prices. That explains the use of the word jerk.

An important mathematical observation is that this sum telescopes:

\\[ \alpha= \frac{(r_n-r\_{n-1})-(r_2-r_1)} {n-2} \\]

Consequently, the mean largely depends on the differences at the endpoints, not the full internal path.

For regime classification, I would therefore also test:

\\[ J_t^{\mathrm{RMS}}= \sqrt{\frac1{W-2} \sum\_{i=t-W+3}^{t} (r_i-2r\_{i-1}+r\_{i-2})^2} \\]

This captures the magnitude of fluctuations in return acceleration without cancellation between positive and negative values.

### 13.3 Proper time deviation

The third screenshot defines:

\\[ \boxed{ \tau=\frac{S_n}{\sigma\sqrt n}, \qquad S_n=\sum\_{t=1}^{n}(r_t-\mu) } \\]

This resembles a normalised cumulative-sum statistic.

There is a crucial detail: if \\(\mu\\) is the sample mean calculated over exactly those \\(n\\) observations, then \\(S_n=0\\) identically.

A meaningful implementation therefore needs a separately specified reference drift, such as a historical estimate fixed before the evaluation window.

For example:

\\[ \tau_t= \frac{\sum\_{i=t-W+1}^{t}(r_i-\mu\_{\mathrm{ref}})} {\sigma\_{\mathrm{ref}}\sqrt W} \\]

This can indicate how far the current return process has deviated from an established reference regime.

### 13.4 Temporal gradient

From the earlier screenshot:

\\[ \nabla\tau= \frac{\operatorname{sd}(|\Delta r_t|)} {\operatorname{mean}(|r_t|)} \\]

where the original uses \\(r\_{t+1}-r_t\\). In live trading, this must be calculated with historical differences only.

A causal rolling version could be:

\\[ G_t= \frac{\operatorname{std}\_W(|r_i-r\_{i-1}|)} {\operatorname{mean}\_W(|r_i|)+\epsilon} \\]

Together, these four features could form a useful time-dynamics vector:

\\[ \mathbf T_t= (\beta_t,\alpha_t,\tau_t,G_t) \\]

The proposed research question is whether this vector improves future volatility, direction or regime-transition forecasts beyond simpler return and volatility features.

## 14. Enhanced Conditional Drawdown-at-Risk — KERR and SCHW

Screenshots 5 and 6

This is the most immediately useful addition for portfolio management.

The screenshots describe two enhanced CDaR models, labelled KERR and SCHW, that adjust position size using:

\\[ \boxed{ \text{Position} =f( \text{CDaR depth}, \text{recovery strength}, \text{vol-of-vol}, \text{regime} ) } \\]

### 14.1 Standard Conditional Drawdown-at-Risk

Let portfolio equity be \\(E_t\\).

Define the running peak:

\\[ M_t=\max\_{s\le t}E_s \\]

and fractional drawdown:

\\[ D_t=1-\frac{E_t}{M_t} \\]

For confidence level \\(\alpha\\), define the drawdown quantile:

\\[ d\_\alpha=\operatorname{VaR}\_\alpha(D) \\]

Then:

\\[ \boxed{ \operatorname{CDaR}\_\alpha = \mathbb E[D\mid D\ge d\_\alpha] } \\]

This is the conditional expectation of drawdown in the worst tail of the drawdown distribution, subject to the usual care about quantile ties.

Unlike ordinary VaR, CDaR directly describes portfolio losses relative to previous equity peaks.

### 14.2 Enhanced CDaR

The post proposes extending the basic risk measure using three additional dimensions.

Drawdown depth

How far has the portfolio fallen from its running maximum?

Recovery strength

How quickly is the portfolio recovering after a drawdown?

Possible measurements include recovery slope, time since trough and the fraction of the previous drawdown recovered.

Volatility of volatility

How unstable is the volatility process itself?

For example:

\\[ VoV_t=\operatorname{std}\_W(\hat\sigma_i) \\]

A volatility estimate rising sharply and erratically may indicate a less stable risk environment.

### 14.3 Dynamic allocation

A candidate model is:

\\[ w_t=w_t^{\mathrm{base}} \cdot f_D(D_t,\operatorname{CDaR}\_t) \cdot f_R(\text{recovery}\_t) \cdot f_V(VoV_t) \cdot f_Z(Z_t) \\]

Each adjustment should be estimated and validated rather than chosen solely by intuition.

For example, a risk multiplier might decrease when conditional drawdown risk rises, but this could also cause the strategy to sell after losses and miss recoveries.

### 14.4 Results displayed in the screenshots

One example dated 15 July 2011 shows the following approximate portfolio values:

| Strategy     | Portfolio value | Return from $100 |
| ------------ | --------------- | ---------------- |
| Buy and hold | $103            | +3%              |
| SCHW         | $132            | +32%             |
| KERR         | $167            | +67%             |

These are values displayed in the post, not independently verified backtest results. They are also one snapshot rather than a complete performance evaluation.

The caption says the enhanced CDaR strategies were tested using walk-forward evaluation, which is the right general direction, but the screenshots do not provide enough information to verify the procedure, costs, parameter selection or robustness.

Research priority: Implement standard CDaR first, then test whether recovery strength and volatility-of-volatility improve out-of-sample drawdown control.

## 15. SHIELD — Field-based portfolio risk control

Screenshot 7

Another screenshot presents a PhD thesis proposal involving a field-based risk model.

The visible expression has the general structure:

\\[ s_t= \frac{\nu}{\sqrt T\hat\sigma_t} \cdot \Phi(\Lambda_t^{(\alpha)}) \cdot \mathcal K[\mathfrak M_t] \\]

The model also includes a spatial integral of a field against a weighting function.

Its exact definitions are not supplied, so the model cannot be reproduced from the screenshot alone.

The central idea appears to be combining volatility scaling with a nonlinear transformation of market-state information and a field-derived adjustment.

A screenshot dated 7 December 2007 displays approximately:

| Strategy     | Portfolio value |
| ------------ | --------------- |
| Buy and hold | $118            |
| GAUNTLET     | $116            |
| SHIELD       | $119            |

The small displayed difference is not enough to establish that SHIELD improves performance.

### Practical interpretation

The useful concept is a risk-control layer that responds to a multidimensional representation of the market, rather than just realised volatility.

For a trading system, this could mean:

\\[ \text{Exposure}\_t = f( \text{forecast volatility}, \text{market turbulence}, \text{drawdown risk}, \text{liquidity}, \text{signal confidence} ) \\]

The model's contribution would need to be tested against ordinary volatility targeting and simpler drawdown controls.

## 16. CVRC — Additional details on multiscale volatility

Screenshot 10

The new caption clarifies the earlier CVRC model.

It says that convolution operations are used to decompose return variances across trading frequencies, with the aim of identifying whether market activity is concentrated in:

- Noise.
- Cycles.
- Persistent trends.

This gives us a more specific research direction than merely plotting realised volatility at different horizons.

### Multiresolution decomposition

A candidate implementation could use wavelets or a bank of convolution filters to decompose returns:

\\[ r_t=\sum\_{j=1}^{J}d\_{j,t}+a\_{J,t} \\]

where \\(d\_{j,t}\\) represents activity at different scales and \\(a\_{J,t}\\) is the residual low-frequency component.

We can then calculate energy at each scale:

\\[ E\_{j,t}=\sum\_{i=t-W+1}^{t}d\_{j,i}^2 \\]

and normalised energy shares:

\\[ q\_{j,t}=\frac{E\_{j,t}}{\sum_k E\_{k,t}+\epsilon} \\]

These features may reveal whether recent movement is dominated by short-scale fluctuations or longer-scale behaviour.

A scale-entropy statistic is:

\\[ H_t^{\mathrm{scale}}=-\sum_jq\_{j,t}\log q\_{j,t} \\]

This would complement the state-occupation entropy extracted from ZEROLINE.

A qualification: frequency decomposition alone does not reliably separate noise, cycles and trends. That interpretation requires additional statistical tests. Likewise, the caption's suggestion that variance decomposition locates volume concentration is not established without volume data.

## 17. Updated integrated feature inventory

Combining both batches of screenshots gives us the following candidate research features.

| Category             | Features                                                               |
| -------------------- | ---------------------------------------------------------------------- |
| Direction            | Drift, risk-adjusted drift, directional efficiency                     |
| Return dynamics      | Second differences, normalised cumulative deviation, temporal gradient |
| Volatility           | Realised volatility, multiscale volatility, volatility of volatility   |
| Frequency structure  | Scale energy, scale entropy, convolutional features                    |
| Jump dynamics        | Jump intensity, discrete level crossings, transition persistence       |
| Regime structure     | State occupation, state entropy, transition probabilities              |
| Drawdown             | Current depth, CDaR, recovery slope, recovery duration                 |
| Market stability     | Roughness, turbulence, dispersion, cross-asset dependence              |
| Portfolio allocation | Volatility scaling, regime multiplier, drawdown multiplier             |
| Nonlinear modelling  | Composite fields, nonlinear state embeddings                           |

## 18. How I would incorporate these into your research

The strongest approach is to treat each model as a set of testable feature hypotheses rather than as a ready-made trading strategy.

For your minute-level cryptocurrency research, I would use three successive stages.

Stage A — Feature validation. Calculate the proposed features causally across BTC, ETH and other liquid assets. Test their persistence, stability, cross-asset relationships and incremental predictive value.

Stage B — Market-state prediction. Compare simple benchmarks against models that predict future volatility, jump probability, direction and transition likelihood over horizons such as 1, 5, 15, 30 and 60 minutes.

Stage C — Trading and portfolio validation. Feed only validated forecasts into your existing trend, reversion and breakout strategies. Compare fixed sizing, volatility targeting, CDaR controls and regime-adjusted allocation, with realistic Revolut X trading costs and execution assumptions.

The two most promising additions from this batch are Enhanced CDaR for portfolio risk management and multiscale variance decomposition for market-state detection. The time-dynamics features are also worth testing, but some of the formulas need careful correction or interpretation before they can be used.

The overarching research objective is now clearer: build a system that estimates not only where prices may move, but also how the market is moving, how stable that behaviour is, and how much risk the portfolio should take under those conditions.



I've received the additional screenshots from Quant Research Decoded. They expand the collection into several useful areas of quantitative finance, particularly market microstructure, volatility modelling, regime classification, tail-risk estimation, and probability-based position sizing.

The most important concepts in this batch are:

| Research area            | Model or concept                                        | Potential application                                    |
| ------------------------ | ------------------------------------------------------- | -------------------------------------------------------- |
| Market microstructure    | Drift–volatility surfaces and evolving return densities | Detect distributional regime shifts                      |
| Regime classification    | ZEROLINE σ.1, jump clustering and occupation density    | Identify persistent market states                        |
| Cross-venue liquidity    | VenueFrag and VenueVolSpread                            | Detect liquidity fragmentation and execution risk        |
| Volatility modelling     | Λ-Vol and feedback dynamics                             | Model volatility propagation and instability             |
| Tail-risk modelling      | VaR reliability surfaces                                | Detect when risk-model assumptions break down            |
| Market-state geometry    | Momentum–volatility regime surfaces                     | Select strategies conditional on market conditions       |
| Order-flow dynamics      | Churn, liquidity bursts and memory surfaces             | Distinguish persistent activity from temporary shocks    |
| Cross-asset structure    | Sector and factor coupling                              | Detect correlation breakdowns and market rotations       |
| Probability-based sizing | Distribution concentration, entropy and multimodality   | Adjust exposure based on estimated outcome distributions |

A particularly useful distinction is between descriptive models, which characterize current market conditions, predictive models, which estimate future outcomes, and decision models, which convert those estimates into trading positions.

The screenshots contain interesting research hypotheses, but the visualizations alone do not establish predictive power or profitability. For example, a concentrated probability distribution does not automatically imply a positive expected return, and a regime surface needs independently validated definitions before its geometric features can guide trading decisions.

These concepts fit naturally into the broader research framework we've been developing:

Market data → Feature extraction → Market-state estimation → Predictive distributions → Strategy selection → Position sizing → Risk management → Execution → Performance validation.

I can continue consolidating the screenshots into structured research notes, preserving the mathematical definitions, proposed mechanisms, practical applications, and hypotheses that would need empirical testing.
## Quantitative Research Notes — Part 14: Shock Modelling, Nonlinear Regimes and Volatility Dynamics

These additional screenshots from Quant Research Decoded (2–16 February) extend the previous material into a more sophisticated framework for anticipating market shocks, detecting regime transitions, modelling volatility as a dynamic system, and adjusting portfolio exposure accordingly.

The central idea is that volatility, liquidity, momentum, market memory and jump intensity may contain information about impending changes in market behaviour that is not immediately visible in price alone.

The following notes distinguish the author's claims from established mathematical concepts and hypotheses worth testing.

### 14.1 Shock anticipation and regime-dependent positioning

Source: 2 February

The author describes a strategy designed to perform particularly well during market shocks, periods of elevated volatility and financial crises.

The proposed mechanism is:

1. Detect the accumulation of market instability before it is fully reflected in prices.
2. Estimate whether a shock is becoming more probable.
3. Reduce exposure while volatility pressure is building.
4. Identify when volatility has peaked or selling pressure is becoming exhausted.
5. Increase exposure when the expected risk-adjusted return becomes favourable.

The author claims that anticipating shocks allows the strategy to take larger positions when conviction is high.

A possible mathematical representation is:

\\[ w_t=f\left( P(\text{shock}\_{t+h}\mid\mathcal F_t), E[r\_{t+h}\mid\mathcal F_t], \sigma\_{t+h}, L_t \right) \\]

where \\(w_t\\) represents portfolio exposure, \\(L_t\\) represents liquidity conditions and \\(\mathcal F_t\\) represents information available at time \\(t\\).

Research hypothesis: Shock probability and expected post-shock returns can be estimated sufficiently accurately to improve risk-adjusted portfolio performance.

Importantly, a high shock probability does not automatically imply that increasing exposure is appropriate. Shock direction, loss severity, recovery probability and liquidity must also be considered.

### 14.2 Volatility buildup, capitulation and exhaustion

Source: Early February

The screenshots describe several visual signals corresponding to different market conditions.

| Indicator         | Author's interpretation                    | Proposed response            |
| ----------------- | ------------------------------------------ | ---------------------------- |
| Red sphere        | Volatility pressure accumulating           | Reduce exposure              |
| Blue sphere       | Capitulation                               | Watch for reversal           |
| Red diamond       | Volatility has peaked                      | Consider increasing exposure |
| Rising red dome   | Increasing shock probability               | Reduce risk                  |
| Flat cyan surface | Seller exhaustion and order-book imbalance | Seek long exposure           |
| Red dashed line   | Regime transition timing                   | Reassess positioning         |

The author also proposes a continuous parameter, \\(\alpha_t\\), controlling position size.

A useful formulation would be:

\\[ w_t=\alpha_t w_t^{\mathrm{target}}, \qquad 0\leq\alpha_t\leq1 \\]

where \\(\alpha_t\\) is determined by estimated market risk, model confidence and expected returns.

The interesting research question is whether volatility exhaustion can be distinguished from temporary pauses during continuing selloffs.

### 14.3 Dual-surface volatility model

Source: 6 February

The author describes two interacting surfaces.

Lower surface — accumulated volatility residuals

Represents unresolved market pressure, interpreted as instability accumulating before a breakout or regime transition.

Upper surface — realised market response

Represents observable changes in price, volume, range and momentum after market activity develops.

The interaction is interpreted as follows:

| Lower surface | Upper surface | Hypothesised market state  |
| ------------- | ------------- | -------------------------- |
| High pressure | Low activity  | Potential breakout buildup |
| High pressure | High activity | Active directional move    |
| Low pressure  | High activity | Potential trend exhaustion |
| Low pressure  | Low activity  | Quiet consolidation        |

This suggests separating a latent instability state \\(z_t\\) from observed market activity \\(y_t\\):

\\[ z\_{t+1}=F(z_t,x_t)+\eta_t \\]

\\[ y_t=G(z_t,x_t)+\epsilon_t \\]

where \\(x_t\\) contains observed market features.

The crucial challenge is defining accumulated volatility pressure in a measurable, non-arbitrary way. Volatility itself is not a conserved quantity, so the analogy to stored mechanical energy should be treated as a modelling hypothesis rather than a physical law.

### 14.4 Time-frequency regime detection

Source: 9–10 February

The author proposes a sonar-inspired approach to market-state detection.

Rather than observing volatility at one horizon, the model compares signals across several time scales.

Potential techniques include:

- Short-time Fourier transforms.
- Continuous wavelet transforms.
- Cross-wavelet coherence.
- Multiscale volatility decomposition.
- Time-frequency entropy.
- Cross-horizon phase relationships.

For example, a continuous wavelet transform can be written as:

\\[ W_r(a,b)=\frac{1}{\sqrt{|a|}} \int\_{-\infty}^{\infty} r(t)\psi^\*\left(\frac{t-b}{a}\right)\\,dt \\]

where \\(a\\) represents scale and \\(b\\) represents time.

The proposed interpretation is that stable markets exhibit more coherent multiscale structures, whereas stressed markets exhibit interference, fragmentation or changing phase relationships.

Testable hypothesis: Changes in cross-scale coherence predict future volatility, jumps or regime transitions beyond conventional realised-volatility estimators.

Care is required because centred transforms can use future observations. A trading implementation must calculate features causally.

### 14.5 Volatility as an emergent system

Source: 10 February

The author argues that volatility should be modelled as the aggregate outcome of several interacting market behaviours, rather than solely as the standard deviation of returns.

Possible components include:

\\[ \mathcal V_t= F( \sigma_t, J_t, Q_t, I_t, C_t, M_t, B_t ) \\]

where:

- \\(\sigma_t\\): realised volatility.
- \\(J_t\\): jump intensity.
- \\(Q_t\\): liquidity conditions.
- \\(I_t\\): order-flow imbalance.
- \\(C_t\\): cross-asset coupling.
- \\(M_t\\): market memory or persistence.
- \\(B_t\\): market breadth.

This can be useful as a multidimensional volatility-state representation.

However, the resulting score is not automatically a volatility forecast. It must be calibrated against a defined future target, such as realised variance, jump probability or expected shortfall.

### 14.6 Nonlinear regime dynamics and the Twistor model

Source: 11 February

The author describes a regime-detection model inspired by nonlinear dynamics and atmospheric or oceanographic modelling.

The model reportedly combines multiple factors into an aggregate metric called Twistor, visualised through a three-dimensional regime surface.

The underlying idea is that financial regimes may exhibit nonlinear interactions, feedback loops, persistent structures and abrupt transitions.

Relevant mathematical frameworks include:

\\[ dX_t=f(X_t,u_t)\\,dt+G(X_t)\\,dW_t \\]

for stochastic nonlinear dynamics, and

\\[ P(S\_{t+1}=j\mid S_t=i,X_t) \\]

for state-dependent regime transitions.

A useful extension would be to estimate whether nonlinear indicators improve the prediction of future regime changes compared with simpler Markov-switching, change-point and volatility-threshold models.

The screenshots do not provide enough information to reconstruct the author's proprietary Twistor metric.

### 14.7 MESH — regime-conditioned market exposure

Source: 15 February

The author introduces a long-only strategy called MESH, whose primary objective is to determine when to increase or reduce market exposure.

The stated training period is 2000–2018, with subsequent performance described as out-of-sample.

One screenshot shows an illustrative comparison dated 10 February 2012:

| Strategy      | Displayed portfolio value | Return from $100 |
| ------------- | ------------------------- | ---------------- |
| Buy and hold  | $105                      | +5.8%            |
| MESH model 46 | $241                      | +141.2%          |
| MESH model 95 | $189                      | +88.6%           |

These are figures shown in the post, not independently verified backtest results.

The broader concept is regime-conditioned exposure:

\\[ w_t=g(S_t,\widehat{\mu}\_t,\widehat{\sigma}\_t) \\]

where \\(S_t\\) is the estimated regime.

The important validation questions are whether the strategy remains effective after transaction costs, how leverage is handled, whether the regime estimator was fixed before the test period, and whether the reported results survive comparisons with volatility targeting and simpler trend-following baselines.

### 14.8 Pure-jump stochastic volatility

Source: 16 February

The author references Lévy-driven stochastic volatility and state-dependent jump intensity, including the Duffie–Pan–Singleton affine jump-diffusion literature.

The proposed simplification removes continuous diffusion from the volatility state and focuses on nonlinear, state-dependent jumps.

A generic pure-jump volatility process can be written as:

\\[ dV_t=b(V\_{t-})\\,dt+ \int\_{\mathbb R} \gamma(V\_{t-},z)\\,\widetilde N(dt,dz) \\]

where \\(\widetilde N\\) is a compensated jump measure whose intensity may depend on the current volatility state.

If the intended model is strictly piecewise constant between jumps, the continuous drift and compensation conventions must be specified accordingly.

The research objective is to capture abrupt volatility transitions, asymmetric responses and nonlinear jump clustering.

This connects naturally to Hawkes processes, Markov-modulated jump processes and self-exciting volatility models.

## Part 15: Integrating the research into a trading architecture

The new material suggests an expanded market-state model with several independent but interacting dimensions.

| Dimension            | Candidate measurements                                  | Primary purpose                  |
| -------------------- | ------------------------------------------------------- | -------------------------------- |
| Direction            | Momentum, drift, trend strength                         | Estimate directional bias        |
| Volatility           | Realised, conditional and multiscale volatility         | Estimate future risk             |
| Jump dynamics        | Jump intensity, clustering, asymmetry                   | Anticipate discontinuities       |
| Market pressure      | Volume imbalance, liquidity depletion                   | Detect instability               |
| Regime persistence   | Transition probabilities, duration, memory              | Estimate state stability         |
| Cross-asset coupling | Correlation, factor exposure, contagion                 | Detect systemic risk             |
| Distribution shape   | Skewness, kurtosis, entropy, multimodality              | Characterise outcome uncertainty |
| Model reliability    | Calibration error, distribution shift, VaR exceptions   | Determine confidence             |
| Portfolio response   | Exposure multiplier, risk budget, liquidity constraints | Convert estimates into decisions |

A coherent implementation would separate three outputs:

1\. Market-state estimate

\\[ \widehat S_t= (\text{direction},\text{volatility}, \text{jump risk},\text{liquidity}, \text{persistence}) \\]

2\. Forecast distribution

\\[ p(r\_{t+h}\mid \mathcal F_t) \\]

3\. Portfolio decision

\\[ w_t^\*= \arg\max_w \left\\{ E[U(W\_{t+h})\mid\mathcal F_t] -\text{transaction costs} \right\\} \\]

subject to leverage, drawdown, liquidity and concentration constraints.

## Part 16: Research priorities

For the cryptocurrency market-state and algorithmic trading framework, I would prioritise these experiments:

1. Shock anticipation: Test whether jump clustering, volatility acceleration and liquidity deterioration improve forecasts of large future price movements.
2. Volatility exhaustion: Test whether volatility peaks combined with declining selling pressure predict reversals.
3. Multiscale coherence: Determine whether agreement or disagreement between 1-, 5-, 15-, 30- and 60-minute signals predicts future market conditions.
4. Regime-dependent exposure: Compare fixed exposure, volatility targeting, trend filtering and probabilistic regime-based sizing.
5. Pure-jump volatility: Compare state-dependent jump models with EWMA, GARCH and simpler empirical jump estimators.
6. Model reliability: Build a monitoring layer that reduces exposure when forecast calibration deteriorates.

For each experiment, the primary requirement should be incremental predictive value on genuinely unseen data, followed by incremental net trading performance.

### Overall synthesis

Across both batches of screenshots, the author's framework can be summarised as:

\\[ \boxed{ \text{Market structure} \rightarrow \text{Latent dynamics} \rightarrow \text{Regime probabilities} \rightarrow \text{Shock forecasts} \rightarrow \text{Optimal exposure} } \\]

The most promising research direction is not necessarily reproducing the elaborate three-dimensional surfaces. It is identifying which measurable components genuinely improve forecasts, how those improvements depend on market conditions, and whether they translate into profitable decisions after costs.

The screenshots provide a substantial collection of ideas for that research programme, but not sufficient evidence to establish that the proprietary models work as claimed.
## Quantitative Research Notes — Part 17: Continuous Regime Fields, Quantum-Inspired Probability and Momentum–Mean Reversion Coupling

These additional posts from Quant Research Decoded extend the framework into continuous market-state representations, probability-distribution geometry, nonlinear dependencies between trading strategies, and quantum-inspired modelling.

The main theme is that markets may be better represented by multiple continuously evolving behaviours than by mutually exclusive labels such as trending, mean-reverting, bullish or bearish.

The author's proprietary mathematical constructions are not disclosed, so the following notes distinguish the described ideas from mathematically reproducible interpretations.

### 17.1 Continuous regimes rather than discrete market states

Source: Quantum-inspired regime modelling series

Traditional regime models often represent market conditions using a finite collection of states:

\\[ S_t\in\\{1,2,\ldots,K\\} \\]

For example, a hidden Markov model might classify observations into trending, mean-reverting and high-volatility regimes.

The author proposes replacing this discrete classification with a continuous representation of the market's internal condition.

A general formulation is:

\\[ z_t= \begin{bmatrix} m_t\\\ q_t\\\ v_t\\\ j_t\\\ \ell_t \end{bmatrix} \\]

where:

- \\(m_t\\): momentum strength.
- \\(q_t\\): mean-reversion strength.
- \\(v_t\\): volatility state.
- \\(j_t\\): jump or shock intensity.
- \\(\ell_t\\): liquidity conditions.

The state evolves through time:

\\[ z\_{t+1}=F(z_t,x_t)+\eta_t \\]

Rather than forcing the market into one regime, the model attempts to estimate its position in a continuous state space.

This permits simultaneous momentum and mean-reversion behaviour at different horizons.

Research implication: Compare continuous-state models with HMMs, Markov-switching models and conventional threshold classifiers.

### 17.2 Momentum and mean reversion as coexisting processes

Sources: 18 April and early May

The author challenges the assumption that markets must be either trending or mean-reverting.

Instead, both behaviours may coexist across different time scales, with their relative strengths changing continuously.

The proposed model reportedly contains three momentum ensembles and three mean-reversion ensembles.

Let:

\\[ M_t=\sum\_{i=1}^{3}a_iM\_{i,t} \\]

\\[ R_t=\sum\_{j=1}^{3}b_jR\_{j,t} \\]

where \\(M\_{i,t}\\) and \\(R\_{j,t}\\) are individual strategy or signal outputs.

A continuous momentum–reversion balance can be defined as:

\\[ B_t= \frac{M_t-R_t} {|M_t|+|R_t|+\epsilon} \\]

Here, \\(B_t\\) measures relative dominance rather than assuming the market belongs to a single category.

The author describes two interacting surfaces representing momentum and mean-reversion factors, with surface amplitude indicating where each behaviour dominates.

Red and blue critical points identify local concentrations of momentum persistence and mean-reversion opportunities.

The model then determines a dynamic portfolio tilt from the resulting state.

### 17.3 Market-state coherence and nonlinear strategy dependence

Source: Momentum–mean reversion structural coupling

An important observation is that two trading strategies can have low linear correlation while remaining exposed to the same underlying risk.

For example, a momentum strategy and a mean-reversion strategy might have:

\\[ \operatorname{Corr}(r_t^{M},r_t^{R})\approx0 \\]

but still suffer simultaneous losses during a liquidity crisis.

This can occur because their dependence is nonlinear, conditional on market states, or concentrated in the tails.

The author describes green spheres representing structural coupling between momentum and mean-reversion regimes.

Dense regions indicate strong coupling, while fragmentation is interpreted as a potential precursor to regime transitions.

A more directly testable approach would estimate:

\\[ D_t=I(r_t^{M};r_t^{R}\mid Z_t) \\]

where \\(I\\) is conditional mutual information and \\(Z_t\\) represents market conditions.

Additional measures include:

- Tail-dependence coefficients.
- Conditional correlation.
- Distance correlation.
- Copula-based dependence.
- Conditional drawdown overlap.
- Common exposure to volatility and liquidity shocks.

Portfolio implication: Apparent diversification should be tested under stressed market conditions, not just through unconditional return correlations.

### 17.4 Continuous factor surfaces and critical points

Source: 4 May

The author describes a continuous field constructed from micro-volatility, micro-momentum and micro-mean-reversion interactions.

Its visual components include:

| Component             | Described interpretation                        |
| --------------------- | ----------------------------------------------- |
| Red critical points   | Local momentum concentrations                   |
| Blue critical points  | Mean-reversion basins                           |
| Covariance ellipsoids | Local coupling between signals                  |
| Connecting curves     | Geometric relationships between critical points |
| Underlying surface    | Phase-covariance field                          |
| Surface evolution     | Changes in market structure through time        |

A mathematical analogue would construct a scalar field:

\\[ \Phi(z,t)= F\left(M(z,t),R(z,t),V(z,t)\right) \\]

Critical points satisfy:

\\[ \nabla_z\Phi(z,t)=0 \\]

The Hessian determines whether each critical point is a local maximum, minimum or saddle.

Such a representation could potentially reveal where momentum and mean-reversion signals reinforce or oppose one another.

However, a surface's visual complexity does not establish predictive value. The relevant question is whether its critical-point dynamics forecast future returns or regime changes.

### 17.5 Quantum-inspired regime representations

Source: Quantum regime series

The author describes market-state modelling using ideas associated with quantum probability, complex-valued functions, phase and interference.

A complex-valued state representation can be written as:

\\[ \psi(z,t)=A(z,t)e^{i\theta(z,t)} \\]

where:

- \\(A(z,t)\\) is the amplitude.
- \\(\theta(z,t)\\) is the phase.
- \\(|\psi(z,t)|^2\\) is a probability density when properly normalised.

The author argues that two states may have similar probability magnitudes but different phases, potentially revealing structural relationships invisible in a conventional probability histogram.

This is mathematically possible within a chosen complex-valued model.

However, classical financial data do not inherently possess quantum probability amplitudes. A complex representation requires a justified construction, and its phase information must demonstrate predictive usefulness rather than merely reflecting arbitrary modelling choices.

The author's references to quantum radar and quantum illumination are conceptual inspirations, not evidence that financial markets exhibit quantum-mechanical behaviour.

### 17.6 Probability-distribution morphology

Source: 13 June

The author argues that mean and variance are insufficient to describe market-return distributions.

Financial returns may exhibit skewness, excess kurtosis, volatility clustering, multimodality and time-varying tail behaviour.

Rather than estimating only:

\\[ \mu_t=E[r_t],\qquad \sigma_t^2=\operatorname{Var}(r_t) \\]

the proposed framework examines the entire conditional distribution:

\\[ p(r\_{t+h}\mid\mathcal F_t) \\]

and how its shape evolves.

Potential measurements include:

- Distributional skewness and kurtosis.
- Quantile dynamics.
- Tail probabilities.
- Distributional entropy.
- Wasserstein distance between consecutive distributions.
- Changes in modality.
- Conditional expected shortfall.

A useful regime-transition indicator could be:

\\[ D_t= W_2\left( \widehat P_t,\widehat P\_{t-\Delta} \right) \\]

where \\(W_2\\) is the Wasserstein distance between estimated distributions.

This measures changes in distributional shape, although it does not by itself identify the direction of the next price movement.

### 17.7 Moment reconstruction and the Ghost Dimension

Source: SPY Ghost Dimension strategy

The screenshot includes the mathematical sequence:

\\[ \varphi(c^n) \longrightarrow G_c(z)= \sum_n\frac{\varphi(c^n)}{z^{n+1}} \longrightarrow f(c) \\]

This resembles a moment-based generating or resolvent transform followed by an inversion procedure.

In an appropriate mathematical setting, moments may encode information about a probability distribution or underlying measure.

The general research concept is to reconstruct richer distributional information from a sequence of moments rather than relying only on the first two.

However, moment reconstruction can be numerically unstable, and a finite collection of moments does not always uniquely determine a distribution.

The screenshot also shows a SPY strategy comparison dated 30 July 2019:

| Portfolio         | Displayed value |
| ----------------- | --------------- |
| Buy and hold      | $1.19           |
| Ensemble strategy | $1.14           |

At that displayed point, buy and hold was ahead. The screenshot does not establish the ensemble's longer-term performance.

### 17.8 Volatility term structure and metastable regimes

Sources: 11–12 May

The author describes volatility as a geometric field containing local clusters or metastable concentrations.

A sphere is used to represent changes in the volatility term structure.

Two conditions are highlighted:

Backwardation

Short-horizon implied volatility exceeds longer-horizon implied volatility:

\\[ \sigma\_{\mathrm{short}}^{\mathrm{imp}}> \sigma\_{\mathrm{long}}^{\mathrm{imp}} \\]

This may indicate elevated near-term uncertainty.

Contango

Short-horizon implied volatility is below longer-horizon implied volatility:

\\[ \sigma\_{\mathrm{short}}^{\mathrm{imp}}< \sigma\_{\mathrm{long}}^{\mathrm{imp}} \\]

This may reflect relatively calmer near-term expectations.

The author associates an expanding sphere with stress spreading across multiple volatility clusters and potentially interacting regimes.

The model reportedly incorporates Bloomberg options-flow data, which is an important limitation for reproducibility using freely available market data.

A practical alternative is to construct a term-structure representation using available options-implied volatility, realised-volatility forecasts or futures-derived information, while recognising that these are not interchangeable.

### 17.9 Regime uncertainty and transition boundaries

Source: 12 May

The author describes red pillars representing states where several regimes are approximately equidistant.

These are interpreted as high-uncertainty regions where the market may transition between competing behaviours.

A conventional probabilistic analogue is regime entropy:

\\[ H_t=-\sum\_{k=1}^{K}p\_{k,t}\log p\_{k,t} \\]

where \\(p\_{k,t}\\) is the estimated probability of regime \\(k\\).

High entropy indicates that the model assigns relatively similar probabilities to several possible states.

The author suggests these regions may create contrarian opportunities.

That claim requires separate testing: high regime uncertainty does not necessarily imply a reversal, nor does it automatically produce positive expected returns.

A useful experiment would compare future reversal probabilities conditional on high versus low regime entropy.

## Part 18: Unified research architecture

Combining these posts with the earlier material suggests the following architecture:

Market observations

Returns · Volume · Order flow · Options · Cross-asset data

Momentum and reversion

Volatility and jumps

Distribution morphology

Liquidity and dependence

Continuous latent market-state model

Regime strength · Coherence · Transition risk · Forecast uncertainty

Conditional forecasts

Future returns · Volatility · Jump risk · Tail losses

Strategy selection and portfolio optimisation

Alpha selection · Position sizing · Exposure · Risk limits

### Recommended empirical tests

| Research question                            | Baseline               | Experimental approach            |
| -------------------------------------------- | ---------------------- | -------------------------------- |
| Are regimes continuous?                      | HMM                    | Continuous latent-state model    |
| Do momentum and reversion coexist?           | Binary trend filter    | Multiscale factor strengths      |
| Is diversification misleading?               | Pearson correlation    | Tail and nonlinear dependence    |
| Does distribution shape predict transitions? | EWMA/GARCH             | Distribution-distance features   |
| Does phase contain useful information?       | Real-valued features   | Complex-valued representation    |
| Can volatility structure anticipate shocks?  | Realised volatility    | Term-structure and jump features |
| Does regime uncertainty predict reversals?   | Random-entry benchmark | Entropy-conditioned entries      |

For trading applications, each experimental model should be compared with simpler alternatives using chronological out-of-sample testing, transaction costs, calibration and portfolio-level risk metrics.

## Overall conclusion

The strongest ideas across these screenshots are not necessarily the quantum terminology or sophisticated visualisations. They are four substantive hypotheses:

1. Market behaviour is multidimensional: momentum, mean reversion and volatility can coexist and evolve continuously.
2. Regime transitions may be detectable through changes in relationships: dependence, coherence and distributional shape may contain information beyond individual indicators.
3. Strategy diversification is state-dependent: low unconditional correlation does not guarantee independence during stress.
4. Portfolio exposure should depend on predictive distributions and model uncertainty: a regime estimate is useful only insofar as it improves trading or risk decisions.

These ideas provide a coherent foundation for extending the market-state engine into a continuous, multiscale, distribution-aware model. The next scientific step is to turn each proposed structural property into a causal, measurable feature and determine whether it produces genuine incremental forecasting or trading value.


I've received the additional screenshots from Quant Research Decoded. They extend the earlier material with several interesting approaches to market-state modelling, volatility, regime transitions, and trading strategies.

The most relevant ideas for our quantitative trading research are:

1. Nonlinear jump-volatility models: Modelling volatility through state-dependent jump intensities rather than relying exclusively on diffusion processes, EWMA, or GARCH.
2. Market-shock detection: Identifying structural breakdowns through the propagation of momentum and volatility across assets and timescales.
3. Continuous regime detection: Treating momentum and mean reversion as simultaneously active forces rather than mutually exclusive market states.
4. Dynamic strategy dependence: Measuring whether apparently uncorrelated strategies share underlying volatility exposures and therefore become correlated during market stress.
5. Time-frequency regime analysis: Using multiscale signal interactions to detect structural changes that may precede large price movements.
6. Path-dependent information: Investigating the so-called ghost dimension, where the trajectory between two observations contains information not captured by their endpoints.
7. Regime-dependent portfolio allocation: Using detected market states to adjust exposure, leverage, and strategy selection.

An important distinction: these are research hypotheses and modelling ideas, not independently verified trading advantages. Several descriptions omit the actual mathematical construction, and the screenshots alone do not establish that the reported strategies are profitable out of sample.

For our existing market-state and algorithmic-trading framework, I would particularly prioritize multiscale regime detection, nonlinear volatility dynamics, cross-asset dependencies, and momentum–mean-reversion interactions.

Would you like me to consolidate all the screenshots you've shared into one comprehensive set of mathematical research notes, including the underlying theory, candidate equations, practical Python implementations, and testable trading hypotheses?

# Comprehensive Quantitative Finance Research Notes

Consolidated research framework — market regimes, volatility, nonlinear dynamics, signal construction, portfolio management, and systematic trading

This consolidates the material shared throughout our discussion, including the Quant Research Decoded screenshots, mathematical concepts, modelling approaches, strategy ideas, and their implications for building a quantitative trading system.

The objective is not merely to summarize the posts. It is to organize the underlying ideas into a coherent research framework that can eventually support:

- Market-state identification and forecasting.
- Nonlinear volatility and jump modelling.
- Structural-break and crisis-transition detection.
- Cross-asset and cross-timescale information propagation.
- Momentum, mean-reversion, and regime-dependent strategies.
- Portfolio construction and dynamic risk allocation.
- Rigorous hypothesis testing, backtesting, and live implementation.

A crucial distinction runs throughout these notes: a mathematically interesting representation is not automatically a predictive signal, and a predictive signal is not automatically a profitable trading strategy.

I will distinguish established mathematical methods, interpretations of the screenshots, and proposed extensions that require empirical testing.

## Part I — The central research philosophy

### 1. Markets are evolving systems, not isolated return distributions

A traditional model often starts with a return series:

\\[ r_t=\log(P_t/P\_{t-1}) \\]

and attempts to characterize it through a conditional mean and variance:

\\[ r_t=\mu_t+\sigma_t\epsilon_t. \\]

This is useful, but the material highlights several dimensions that can be lost when market behaviour is reduced to a return distribution:

- The ordering and trajectory of returns.
- Interactions between short- and long-horizon behaviour.
- How shocks propagate between assets.
- Whether volatility is diffusive, jump-driven, or persistent.
- Whether market states are becoming more or less stable.
- How the relationships between strategies change during stress.

The proposed broader representation is a multivariate state:

\\[ X_t= \begin{bmatrix} M_t\\\ V_t\\\ J_t\\\ L_t\\\ B_t\\\ C_t\\\ A_t \end{bmatrix} \\]

where \\(M\\) is momentum, \\(V\\) volatility, \\(J\\) jump activity, \\(L\\) liquidity, \\(B\\) breadth, \\(C\\) cross-market dependence, and \\(A\\) path-dependent information.

The research problem becomes:

\\[ \boxed{ P(X\_{t+h},r\_{t:t+h}\mid\mathcal F_t) } \\]

rather than simply estimating the next return.

Here \\(\mathcal F_t\\) represents all information actually available at decision time.

### 2. Model development should begin with failure analysis

One of the screenshots emphasizes a particularly useful research principle: identify not only when a model works, but when it fails.

A disciplined process is:

1. Define the exact problem and measurable target.
2. Select a simple baseline model.
3. State its assumptions and likely failure modes.
4. Construct an alternative that addresses a specific weakness.
5. Test whether the alternative improves out-of-sample predictions or decisions.
6. Reject added complexity when it provides no measurable improvement.

For example, a standard HMM assumes that latent states follow a first-order Markov process with transition probabilities that are usually fixed through time.

A possible weakness is that the probability of entering a crisis regime may depend on current volatility, liquidity, market breadth, and recent shock propagation.

A proposed solution is to make transition probabilities state-dependent.

But this is only an improvement if the resulting model performs better on genuinely unseen data.

## Part II — Hidden Markov models and regime identification

### 3. Standard hidden Markov models

A hidden Markov model assumes that observations arise from an unobserved discrete state \\(S_t\\).

The state transition is:

\\[ P(S_t=j\mid S\_{t-1}=i)=A\_{ij} \\]

and the observation distribution is:

\\[ Y_t\mid S_t=k\sim f_k(y). \\]

For example, a three-state model might represent:

| State | Interpretation | Characteristics                                         |
| ----- | -------------- | ------------------------------------------------------- |
| 0     | Calm           | Low volatility, limited directional movement            |
| 1     | Trending       | Persistent directional returns                          |
| 2     | Stress         | High volatility, jumps, stronger cross-asset dependence |

The primary algorithms include Baum–Welch for parameter estimation, the forward algorithm for filtering, and Viterbi for finding a most likely historical state sequence.

Important implementation distinction: Viterbi states estimated over an entire historical sample are not appropriate as real-time backtest signals because they use future observations. Live decisions must use filtered probabilities:

\\[ P(S_t=k\mid Y_1,\ldots,Y_t). \\]

### 4. Why a standard HMM may be insufficient

The screenshots characterize conventional HMMs as useful but potentially simplistic. The main weaknesses are:

| Assumption                    | Potential failure                                |
| ----------------------------- | ------------------------------------------------ |
| First-order Markov states     | Longer-term market history matters               |
| Fixed transition matrix       | Crisis probabilities vary with conditions        |
| Prespecified state count      | Real markets may have overlapping behaviours     |
| Simple emission distributions | Returns exhibit skewness, tails, and jumps       |
| Geometric state durations     | Market regimes can have more complex persistence |
| Discrete classification       | Uncertainty and gradual transitions are lost     |

These limitations motivate several extensions.

### 5. Time-varying transition probabilities

Instead of a constant transition matrix, define:

\\[ P(S\_{t+1}=j\mid S_t=i,X_t) = \frac{\exp(\alpha\_{ij}+\beta\_{ij}^{\top}X_t)} {\sum_k\exp(\alpha\_{ik}+\beta\_{ik}^{\top}X_t)}. \\]

The transition probability now depends on observable market features.

For example, the probability of moving from a calm state into a stress state could increase when:

- Short-horizon volatility accelerates relative to long-horizon volatility.
- Liquidity deteriorates.
- Market breadth collapses.
- Cross-asset correlations strengthen.
- Jump frequency rises.
- Momentum becomes unstable across timescales.

This creates a model of regime instability, rather than merely assigning labels to existing regimes.

### 6. Hidden semi-Markov models

A conventional HMM implies geometrically distributed state durations.

A hidden semi-Markov model explicitly models duration:

\\[ P(D=d\mid S=k). \\]

This may be useful when distinguishing between short-lived shocks and persistent volatility regimes.

For instance, two markets can have the same volatility today but very different probabilities of remaining volatile for another hour.

### 7. Continuous latent-state alternatives

Not every market characteristic should be discretized.

A continuous state-space model is:

\\[ X\_{t+1}=f(X_t,U_t)+\eta_t \\]

\\[ Y_t=g(X_t)+\epsilon_t. \\]

Potential methods include Kalman filters, extended or unscented Kalman filters, particle filters, and nonlinear neural state-space models.

A particularly useful architecture is a hybrid:

\\[ \text{Continuous market features} \longrightarrow \text{Regime probabilities} \longrightarrow \text{Strategy decisions}. \\]

The discrete regime represents a convenient interpretation of a richer continuous system.

## Part III — Regime transitions and most likely crisis trajectories

### 8. Predicting how a market exits a stable regime

The March 18 screenshot describes a model concerned with a more sophisticated question than ordinary regime classification:

If the market leaves a stable regime, what path through feature space is most likely to lead to the new regime?

This resembles the mathematical study of rare transitions, large deviations, and most probable paths.

A plausible theoretical connection is the Freidlin–Wentzell framework, although the screenshot does not establish which mathematician or exact formulation the author used.

Consider:

\\[ dX_t=b(X_t)\\,dt+\sqrt{\epsilon}\\,\Sigma(X_t)\\,dW_t. \\]

Here:

- \\(b(X)\\) is the deterministic drift of the market-state system.
- \\(\Sigma(X)\\) describes stochastic disturbances.
- \\(\epsilon\\) controls noise intensity.

In the small-noise setting, a candidate path \\(\phi\\) can be associated with an action functional:

\\[ I[\phi] = \frac12\int_0^T (\dot\phi-b(\phi))^\top a(\phi)^{-1} (\dot\phi-b(\phi))\\,dt \\]

where \\(a=\Sigma\Sigma^\top\\), assumed invertible.

The minimum-action transition path solves:

\\[ \phi^\*=\arg\min\_{\phi\in\mathcal A} I[\phi] \\]

subject to appropriate starting and ending conditions.

Intuitively, the model asks which sequence of state changes is least improbable under its assumed dynamics.

### 9. Trading implications

Instead of forecasting only:

\\[ P(\text{crisis in next }h) \\]

we might forecast a sequence such as:

\\[ \text{Volatility acceleration} \rightarrow \text{Breadth deterioration} \rightarrow \text{Liquidity contraction} \rightarrow \text{Large downside move}. \\]

A strategy could reduce exposure when the early stages of this sequence appear.

However, a most probable transition path is not necessarily a reliable warning signal. The probability of the transition occurring, the time to transition, and the false-alarm rate must all be estimated separately.

Research hypothesis H1: State-transition path information improves crash or breakout prediction beyond current volatility, momentum, and a conventional HMM.

The appropriate evaluation is a rolling out-of-sample comparison using probabilistic calibration, precision–recall, lead time, and economic value after transaction costs.

## Part IV — Volatility as a multiscale dynamic system

### 10. Conventional volatility models

The screenshots contrast traditional volatility estimation with richer behavioural models.

A rolling realized-variance estimator is:

\\[ \hat\sigma_t^2 = \frac{1}{n-1} \sum\_{i=0}^{n-1}(r\_{t-i}-\bar r_t)^2. \\]

EWMA volatility uses:

\\[ \sigma_t^2 = \lambda\sigma\_{t-1}^2+(1-\lambda)r\_{t-1}^2. \\]

A GARCH(1,1) model uses:

\\[ \sigma_t^2 = \omega+\alpha r\_{t-1}^2+\beta\sigma\_{t-1}^2. \\]

These are valuable baselines. Their limitations depend on the particular specification and application; GARCH extensions can already incorporate asymmetry, heavy tails, and other nonlinear effects.

The research opportunity is not to discard them, but to test whether additional structural information improves forecasts.

### 11. Multiscale volatility

Volatility measured over different horizons carries different information.

Define:

\\[ V_t= \begin{bmatrix} \sigma_t^{(1m)}\\\ \sigma_t^{(5m)}\\\ \sigma_t^{(15m)}\\\ \sigma_t^{(1h)}\\\ \sigma_t^{(4h)}\\\ \sigma_t^{(1d)} \end{bmatrix}. \\]

For comparability, each estimate must be expressed in consistent units.

Useful features include the short-to-long volatility ratio:

\\[ R_t^{SL} = \frac{\sigma_t^{short}} {\sigma_t^{long}+\varepsilon} \\]

and volatility acceleration:

\\[ A_t^V=\Delta\log(\sigma_t+\varepsilon). \\]

A sharp increase in short-term volatility relative to the longer-term background may indicate an emerging shock.

But volatility ratios can also be large for harmless reasons, especially when the denominator is very small.

### 12. Dark volatility and latent risk fields

The March 20 screenshot introduces dark volatility as a latent field containing concentrated risk peaks, broad tails, and interactions between timescales.

This is not a uniquely specified standard statistical model. It is best treated as a proposed representation.

One possible implementation is a risk-intensity field:

\\[ \mathcal R_t(x) = \sum\_{k=1}^{K} w\_{k,t}K_k(x;\theta\_{k,t}) \\]

where \\(x\\) represents a location in a chosen feature space, \\(w_k\\) are component intensities, and \\(K_k\\) are kernels.

A candidate heavy-tailed radial kernel is:

\\[ K(r;a,p) = \left(1+\frac{r}{a}\right)^{-p}. \\]

This has a characteristic scale \\(a\\) and power-law tail, although it does not have a true central singularity.

An alternative with a central cusp is:

\\[ K(r;a,p,q) = \left(\frac{r}{a}\right)^{-q} \left(1+\frac{r}{a}\right)^{q-p}. \\]

For \\(q>0\\), this diverges as \\(r\to0\\). Its suitability depends on the dimension and whether the resulting field is integrable. A numerical implementation would normally regularize the centre.

The screenshot does not provide the author's actual kernel, so these are illustrative mathematical constructions rather than reconstructions of their proprietary model.

### 13. Risk-field geometry

The post describes:

| Visual concept | Possible mathematical interpretation     |
| -------------- | ---------------------------------------- |
| Peaks          | Concentrated risk intensity              |
| Voids          | Low signal magnitude or opposing effects |
| Filaments      | Connected high-dependence regions        |
| Rings          | Level sets of a risk field               |
| Caustics       | Sharp changes in a nonlinear mapping     |
| Broad tails    | Persistent influence across scales       |

These interpretations can be made precise, but the geometry alone does not establish economic significance.

For example, a risk-field peak might be associated with higher future realized variance. That association must be tested directly.

Research hypothesis H2: Multiscale volatility interactions forecast future volatility and tail losses better than single-scale realized volatility and standard HAR/GARCH baselines.

## Part V — Pure-jump stochastic volatility

### 14. Jump processes versus diffusion processes

The February 16 screenshot discusses a nonlinear pure-jump Markov volatility process motivated by Lévy-driven stochastic volatility and affine jump-diffusion literature.

A general jump-driven model can be written:

\\[ dV_t = b(V\_{t-})\\,dt + \int\_{\mathbb R}z\\,N(dt,dz) \\]

where the jump measure has a state-dependent compensator:

\\[ \nu(V\_{t-},dz)\\,dt. \\]

The jump arrival intensity and jump-size distribution may both depend on the current volatility state.

A simplified compound-Poisson version is:

\\[ dV_t=b(V\_{t-})dt+J(V\_{t-})dN_t \\]

with:

\\[ P(dN_t=1\mid V\_{t-}=v) = \lambda(v)\\,dt+o(dt). \\]

If \\(b=0\\), the process remains constant between jumps. If \\(b\neq0\\), it evolves between jumps.

This distinction matters because the screenshot specifically describes piecewise-constant volatility paths.

### 15. State-dependent jump intensity

One candidate specification is:

\\[ \lambda(v)=\lambda_0+\lambda_1v^\gamma. \\]

A higher current volatility level can then imply a higher frequency of future jumps.

Asymmetric jump magnitudes can be represented by:

\\[ J(v)\sim F(\cdot\mid v) \\]

where positive and negative jumps have different conditional distributions.

For market returns, a related model is:

\\[ dr_t=\mu_tdt+\sigma_tdW_t+Y_t\\,dN_t. \\]

Here, diffusion and jumps can coexist even if the latent volatility process itself is pure-jump.

### 16. Why this matters for trading

A jump model can help distinguish:

- Ordinary high volatility from unusually frequent discontinuities.
- Isolated shocks from clusters of shocks.
- Downside jumps from upside jumps.
- Persistent post-shock instability from rapid normalization.

Potential trading uses include adjusting stops, suppressing mean-reversion entries during cascading downside jumps, and reducing position sizes when conditional jump intensity rises.

The relevant empirical target is not simply whether the model produces attractive simulated paths. It is whether its estimated jump intensity forecasts observable events better than simpler features.

## Part VI — Momentum, mean reversion, and competing market forces

### 17. Momentum and mean reversion need not be mutually exclusive

A market can display momentum at one horizon and mean reversion at another.

For example:

- One-minute returns may show short-term reversal.
- Fifteen-minute returns may exhibit weak directional continuation.
- Four-hour returns may follow a persistent trend.

A single categorical label such as trending or mean-reverting can hide this structure.

Define horizon-specific momentum:

\\[ M_t^{(h)} = \sum\_{j=0}^{h-1}r\_{t-j} \\]

and a mean-reversion measure, such as an estimated autoregressive coefficient:

\\[ r_t=\alpha+\phi_h r\_{t-h}+\epsilon_t. \\]

Negative \\(\phi_h\\) can indicate reversal at the selected lag, although its statistical significance and stability must be assessed.

### 18. Directional competition

A useful conceptual representation is:

\\[ F_t=M_t-R_t \\]

where \\(M_t\\) is a standardized momentum force and \\(R_t\\) is a standardized opposing reversion force.

This is a constructed indicator, not a physical law.

Three possibilities arise:

| Condition            | Interpretation                       |
| -------------------- | ------------------------------------ |
| \\(M_t\gg R_t\\)     | Momentum dominance                   |
| \\(R_t\gg M_t\\)     | Reversion dominance                  |
| \\(M_t\approx R_t\\) | Competing effects or weak net signal |

The screenshots describe low-information regions where momentum and mean reversion cancel.

A key distinction is that cancellation does not necessarily imply stability. Both forces could be strong and opposing, producing a market that is fragile rather than calm.

We should therefore retain both net force and gross activity:

\\[ F_t=M_t-R_t \\]

\\[ G_t=|M_t|+|R_t|. \\]

A low \\(F_t\\) with high \\(G_t\\) is fundamentally different from a low \\(F_t\\) with low \\(G_t\\).

### 19. Regime-dependent strategy allocation

This suggests a conditional strategy-selection rule:

\\[ w\_{k,t} = g_k(M_t,R_t,V_t,L_t,\ldots) \\]

where \\(w\_{k,t}\\) is the allocation to strategy \\(k\\).

A practical mapping might be:

| State                                      | Candidate strategy                    |
| ------------------------------------------ | ------------------------------------- |
| Stable, low volatility, strong reversion   | Passive mean-reversion orders         |
| Stable, directional momentum               | Trend-following                       |
| Rising volatility, directional persistence | Breakout trading                      |
| High jump intensity, poor liquidity        | Reduced exposure                      |
| High volatility, strong reversal evidence  | Selective volatility-normalized fades |
| Uncertain regime                           | Smaller positions or no trade         |

This is a research design, not a validated allocation policy.

## Part VII — Market-state propagation across timeframes

### 20. The PLASMA concept

The screenshots describe a model called `PLASMA_Ξ.1`, designed to detect market shocks and structural breakdowns through the propagation of directional momentum and volatility.

The central idea is that a disturbance may first appear at a short horizon and subsequently influence longer horizons.

A possible progression is:

\\[ 1m\rightarrow5m\rightarrow15m\rightarrow1h\rightarrow4h. \\]

However, these horizons are mathematically related because they are aggregated from overlapping observations. Apparent propagation may therefore arise mechanically rather than from genuine predictive transmission.

### 21. Cross-scale dependence

Define features \\(F_t^{(h)}\\) at different horizons.

A lagged cross-scale dependence measure is:

\\[ C\_{h_1,h_2}(\tau) = \operatorname{Corr} \left(F_t^{(h_1)},F\_{t+\tau}^{(h_2)}\right). \\]

For a useful predictive relationship, we need to establish that information at horizon \\(h_1\\) improves the forecast of future behaviour at horizon \\(h_2\\).

This should be tested using strictly causal features and nonoverlapping prediction targets where appropriate.

### 22. Cross-scale propagation networks

We can represent timescales as nodes in a directed network.

Let:

\\[ G_t=(V,E_t) \\]

where \\(V\\) contains the timescales and \\(E_t\\) contains estimated predictive relationships.

A weighted adjacency matrix might be:

\\[ A\_{ij,t} = \operatorname{PredictiveStrength} (F^{(h_i)}\rightarrow F^{(h_j)}). \\]

Possible estimation methods include:

- Vector autoregression.
- Granger-predictive testing.
- Transfer entropy.
- Conditional mutual information.
- Sparse multivariate forecasting.
- Temporal neural networks.

Transfer entropy is particularly relevant because it can capture nonlinear statistical dependence:

\\[ TE\_{X\rightarrow Y} = I(Y\_{t+1};X_t^{past}\mid Y_t^{past}). \\]

This measures incremental information about the future of \\(Y\\) provided by the history of \\(X\\).

It does not, by itself, establish causality.

### 23. Shock propagation indicators

Candidate summary statistics include propagation speed, the number of affected horizons, persistence, and the concentration of predictive influence.

For example:

\\[ P_t^{shock} = \sum\_{i\neq j}w\_{ij}|A\_{ij,t}|. \\]

A sharp rise might indicate that disturbances are becoming more synchronized across scales.

Research hypothesis H3: Changes in cross-scale propagation predict future jumps or structural breaks beyond volatility acceleration alone.

## Part VIII — Time-frequency analysis and the sonar analogy

### 24. The sonar-inspired regime detector

The February 9 screenshot describes probing market data at multiple horizons and examining how signals overlap in joint time-frequency space.

The analogy is that stable markets produce coherent signals, while stressed markets produce separated or interfering responses.

This is a metaphor for multiscale signal analysis, not evidence of an actual sonar-like physical process.

Relevant established mathematical methods include wavelets, short-time Fourier transforms, Hilbert transforms, and multiresolution decomposition.

### 25. Wavelet analysis

A continuous wavelet transform is:

\\[ W_x(a,b) = \frac{1}{\sqrt{|a|}} \int\_{-\infty}^{\infty} x(t)\psi^\* \left(\frac{t-b}{a}\right)dt. \\]

Here \\(a\\) controls scale and \\(b\\) controls location in time.

The result shows how signal energy is distributed across time and frequency.

For financial markets, candidate inputs include returns, signed volume, volatility innovations, and liquidity changes.

A wavelet-energy feature is:

\\[ E_t(a)=|W_x(a,t)|^2. \\]

### 26. Cross-scale coherence

The relationship between two signals can be studied using wavelet coherence.

A standard squared wavelet coherence takes the form:

\\[ R^2\_{xy}(a,b)= \frac{ |S(a^{-1}W\_{xy})|^2 }{ S(a^{-1}|W_x|^2) S(a^{-1}|W_y|^2) } \\]

where \\(S\\) is a smoothing operator.

Potential applications include measuring whether BTC and altcoins become synchronized during stress, or whether short- and long-horizon volatility begin moving together.

### 27. Spectral fragmentation

A candidate regime-instability measure is the normalized entropy of spectral energy:

\\[ H_t= -\frac{1}{\log K} \sum\_{k=1}^K p\_{k,t}\log p\_{k,t} \\]

where:

\\[ p\_{k,t} = \frac{E\_{k,t}}{\sum_jE\_{j,t}}. \\]

Higher entropy means energy is more evenly distributed across scales. Lower entropy means energy is more concentrated.

Neither is inherently a crisis signal. The predictive direction must be learned from historical observations.

The important research question is whether changes in the spectral structure occur before meaningful market transitions.

## Part IX — Nonlinear interactions and the Twistor/WRAITH framework

### 28. Inspiration from nonlinear dynamical systems

The February 11 screenshot references Boussinesq dynamics and geophysical modelling.

Boussinesq-type equations describe fluid systems involving coupled momentum, buoyancy, and transport effects.

The useful conceptual connection to finance is not that markets obey fluid mechanics, but that nonlinear systems can exhibit:

- Feedback loops.
- Instability thresholds.
- Persistent coherent structures.
- Propagating disturbances.
- Abrupt transitions between qualitatively different behaviours.

These ideas motivate nonlinear market-state models.

### 29. A coupled market-state system

Consider a simplified state vector:

\\[ X_t= \begin{bmatrix} m_t\\\ v_t\\\ \ell_t \end{bmatrix} \\]

where \\(m\\) is momentum, \\(v\\) volatility, and \\(\ell\\) liquidity stress.

A hypothetical continuous-time system is:

\\[ \dot m = a_1m-a_2m^3-a_3v m+\eta_m \\]

\\[ \dot v = b_0+b_1m^2-b_2v+b_3\ell+\eta_v \\]

\\[ \dot\ell = c_0+c_1v-c_2\ell+\eta\_\ell. \\]

The cubic term can limit momentum growth; volatility can suppress or amplify momentum depending on coefficients; and liquidity stress can reinforce volatility.

This is an illustrative model, not a derivation of `WRAITH_Ξ.1`.

### 30. Local stability

For a nonlinear system:

\\[ \dot X=f(X), \\]

local stability near an equilibrium \\(X^\*\\) can be studied through the Jacobian:

\\[ J(X^\*) = \left. \frac{\partial f}{\partial X} \right|\_{X=X^\*}. \\]

If the real parts of all eigenvalues are negative, the equilibrium is locally asymptotically stable under the usual regularity conditions.

If an eigenvalue crosses into the positive real half-plane, the equilibrium can become unstable.

A market application would be to estimate whether the local dynamics of a fitted feature system are becoming less stable.

### 31. Critical slowing down

Near some transitions, a system may recover more slowly from disturbances.

Candidate warning indicators include increasing autocorrelation, increasing variance, and longer estimated recovery times.

These are not universal precursors to financial crashes, but they are testable.

Research hypothesis H4: Estimated local instability and recovery-time changes improve regime-transition forecasting beyond conventional volatility and momentum features.

## Part X — Path dependence and the ghost dimension

### 32. Why endpoints do not describe a complete path

The screenshot introduces a ghost dimension using the example of two people travelling from the same starting point to the same destination along different routes.

Both journeys have the same net displacement, but the trajectories differ.

In financial terms, two return sequences may have identical cumulative returns while exhibiting very different intermediate behaviour.

For example:

\\[ A=(+2\\%,-2\\%) \\]

\\[ B=(-2\\%,+2\\%). \\]

Both have the same arithmetic sum, but their temporal ordering differs.

A path-sensitive feature can distinguish them.

### 33. Connection to stochastic area

For a two-dimensional path \\(X_t=(X_t^1,X_t^2)\\), define its signed area:

\\[ \mathcal A\_{0,T} = \frac12\int_0^T \left( X_t^1\\,dX_t^2-X_t^2\\,dX_t^1 \right). \\]

This is related to Lévy area and the second level of a path signature.

It captures information about the ordering of movements between two coordinates.

For example, the coordinates might be cumulative returns and cumulative signed volume.

The resulting area can differ depending on whether volume changes lead or lag price movements.

### 34. Path signatures

For a path \\(X:[0,T]\rightarrow\mathbb R^d\\), the first signature level is:

\\[ S^{(1)}(X)=\int_0^T dX_t. \\]

The second level is:

\\[ S^{(2)}(X) = \int\_{0\<u\<v\<T}dX_u\otimes dX_v. \\]

Higher levels encode increasingly complex ordered interactions.

This provides a rigorous framework for studying path information beyond endpoints.

### 35. Trading applications

Candidate uses include:

- Detecting whether volume precedes price.
- Distinguishing smooth trends from unstable oscillations.
- Identifying different routes into volatility spikes.
- Comparing recovery paths after crashes.
- Detecting accumulation or distribution patterns.

For instance, two markets may have identical five-minute returns and realized volatility, yet different price-volume signature features.

The question is whether those differences predict future returns, volatility, or liquidity.

### 36. Important corrections to the screenshot's claims

The post suggests that normal distributions, Student's \\(t\\)-distributions, resampling, and MCMC inherently fail to preserve path information.

The precise statement is more nuanced.

A univariate marginal return distribution does not encode temporal ordering. But a multivariate time-series model can represent path dependence, and MCMC is an inference method rather than a particular model of market dynamics.

Similarly, randomly shuffling returns destroys their original ordering, but block bootstrapping and model-based resampling can preserve specified dependence structures.

The valid underlying point is that path information must be explicitly retained or modelled.

Research hypothesis H5: Low-order path signatures improve forecasts of reversal, continuation, or liquidity deterioration after controlling for returns, volatility, and volume.

## Part XI — Dynamic cross-asset dependence

### 37. Why a correlation matrix is not a complete dependence model

The March 6 screenshot argues that ordinary correlation matrices omit important structural information.

Pearson correlation measures linear dependence:

\\[ \rho\_{ij} = \frac{\operatorname{Cov}(r_i,r_j)} {\sigma_i\sigma_j}. \\]

It does not fully characterize nonlinear dependence, asymmetry, temporal ordering, or extreme-event co-movement.

Moreover, dependence may change significantly across market regimes.

### 38. Dynamic correlations

A basic approach is rolling correlation:

\\[ \rho\_{ij,t}^{(w)} = \operatorname{Corr} (r\_{i,t-w+1:t},r\_{j,t-w+1:t}). \\]

More sophisticated alternatives include dynamic conditional correlation models, stochastic correlation models, copulas, and multivariate volatility models.

A useful feature is the difference between short- and long-term dependence:

\\[ \Delta\rho\_{ij,t} = \rho\_{ij,t}^{short}-\rho\_{ij,t}^{long}. \\]

### 39. Tail dependence

For standardized return variables \\(U\\) and \\(V\\), lower-tail dependence is:

\\[ \lambda_L = \lim\_{u\downarrow0} P(V\leq u\mid U\leq u). \\]

This captures the tendency for assets to experience simultaneous extreme downside outcomes.

Two assets can have similar ordinary correlations but very different tail dependence.

That distinction is particularly important for portfolio risk.

### 40. Cross-asset information networks

A directed network can represent predictive relationships among assets:

\\[ A\_{ij,t} = I(r\_{j,t+h};\mathcal F\_{i,t}\mid\mathcal F\_{-i,t}) \\]

where the conditional mutual information measures whether asset \\(i\\)'s history adds information about asset \\(j\\)'s future.

Candidate applications include BTC-to-altcoin transmission, sector-level shock propagation, and identifying assets that tend to react later than others.

A lead-lag relationship should be tested after controlling for common market factors, asynchronous timestamps, and execution latency.

### 41. Portfolio implications

The screenshot correctly raises an important extension: the nodes need not represent assets.

They can represent strategies.

A portfolio might contain:

\\[ \mathcal S= \\{ \text{Momentum}, \text{Mean Reversion}, \text{Breakout}, \text{Statistical Arbitrage}, \text{Carry} \\}. \\]

The dependence between these strategies may vary with market state.

A regime-conditioned covariance matrix is:

\\[ \Sigma_t^{strategy} = \sum_k P(S_t=k\mid\mathcal F_t)\Sigma_k. \\]

This can inform allocation, but estimation uncertainty and sudden correlation changes must be included in the risk controls.

## Part XII — Market liquidity and structural-break detection

### 42. The liquidity-signature idea

The March 8 screenshot describes a model that is supposedly more informative than a volatility surface because it captures a latent liquidity signature.

The exact construction is not disclosed.

A testable version would begin with observable liquidity variables:

\\[ L_t= \begin{bmatrix} \text{Spread}\\\ \text{Depth}\\\ \text{Order imbalance}\\\ \text{Trade intensity}\\\ \text{Price impact}\\\ \text{Cancellation intensity} \end{bmatrix}. \\]

When full order-book data are unavailable, proxies can include turnover, volume shocks, candle range, Amihud illiquidity, and realized price impact.

These proxies should not be mistaken for direct measurements of order-book liquidity.

### 43. Structural-break detection

Candidate methods include CUSUM, Bayesian online changepoint detection, generalized likelihood-ratio tests, and sequential probability-ratio tests.

A simple CUSUM statistic is:

\\[ G_t^+ = \max(0,G\_{t-1}^++x_t-\mu_0-k). \\]

A warning is generated when:

\\[ G_t^+>h. \\]

Here \\(k\\) controls sensitivity and \\(h\\) controls the alarm threshold.

For market-state analysis, \\(x_t\\) could represent standardized volatility, liquidity stress, or a multivariate anomaly score.

### 44. Crisis timing versus crisis recognition

A model that identifies a crash after prices have already fallen may be useful for descriptive analysis but not necessarily for trading.

The critical metrics are:

- How early the warning occurs.
- How often it generates false alarms.
- How much downside it avoids.
- How much upside it sacrifices.
- Whether its decisions remain profitable after costs.

A strategy that avoids every major crash but exits during hundreds of harmless fluctuations may underperform buy-and-hold.

## Part XIII — Regime models described in the screenshots

The screenshots introduce several named systems. Their exact implementations are not available, but their stated objectives can be summarized.

| Model                 | Stated purpose                       | Reproducible research analogue                  |
| --------------------- | ------------------------------------ | ----------------------------------------------- |
| `PLASMA_Ξ.1`          | Momentum and volatility propagation  | Multiscale directed dependence model            |
| `MESH_Ξ.1`            | Independent risk-on/risk-off signals | Regime-conditioned exposure model               |
| `WRAITH_Ξ.1`          | Nonlinear structural interactions    | Coupled nonlinear state-space model             |
| Twistor               | Aggregate market-structure metric    | Composite feature and network instability score |
| Dark volatility       | Latent multiscale risk field         | Multiscale volatility-intensity model           |
| Sonar regime detector | Time-frequency structural analysis   | Wavelet coherence and spectral features         |
| Ghost dimension       | Path-dependent information           | Path signatures and Lévy-area features          |
| Pure-jump volatility  | State-dependent discontinuities      | Jump-driven stochastic volatility model         |

These names are the author's labels. They should not be treated as established model classes or independently reproduced systems.

The screenshots also claim that some strategies were trained on 2000–2018 data and evaluated afterward. That is a potentially meaningful separation, but it does not establish robustness without information about model selection, revisions, transaction costs, survivorship, leverage, and the full out-of-sample record.

## Part XIV — Combining everything into a single market-state engine

### 45. A unified mathematical representation

Rather than implementing each model as an independent, competing regime detector, we can treat them as different measurement systems observing the same evolving market.

Define a market-state vector:

\\[ Z_t= \begin{bmatrix} D_t\\\ V_t\\\ J_t\\\ R_t\\\ L_t\\\ B_t\\\ C_t\\\ T_t\\\ Q_t \end{bmatrix} \\]

with:

| Variable  | Meaning                | Candidate measurements                         |
| --------- | ---------------------- | ---------------------------------------------- |
| \\(D_t\\) | Direction              | Trend, momentum, slope                         |
| \\(V_t\\) | Volatility             | Realized volatility, HAR, GARCH                |
| \\(J_t\\) | Jump behaviour         | Jump frequency, intensity, asymmetry           |
| \\(R_t\\) | Mean reversion         | Autocorrelation, OU estimates, variance ratios |
| \\(L_t\\) | Liquidity              | Spread, depth, volume, price impact            |
| \\(B_t\\) | Breadth                | Fraction of assets rising, dispersion          |
| \\(C_t\\) | Dependence             | Correlation, tail dependence, lead-lag         |
| \\(T_t\\) | Transition instability | Changepoints, transition hazards               |
| \\(Q_t\\) | Path structure         | Signatures, spectral features                  |

The model should retain both the raw measurements and their inferred latent states.

### 46. Separate current-state estimation from forecasting

This distinction is essential.

Current-state estimation:

\\[ \hat Z_t=E[Z_t\mid\mathcal F_t]. \\]

Future-state prediction:

\\[ P(Z\_{t+h}\mid\mathcal F_t). \\]

Trading decision:

\\[ a_t^\* = \arg\max_a E[U(a,R\_{t:t+h})\mid\mathcal F_t]. \\]

These are three different problems.

A model can accurately identify the current volatility regime without forecasting future volatility. It can forecast volatility without forecasting return direction. And it can forecast returns without producing profitable trades after fees.

### 47. Proposed system architecture

Market data

Crypto prices • Volume • Order books • Futures • Macro • Cross-assets

Feature and signal layer

Trend • Reversion • Volatility • Jumps • Liquidity • Dependence • Path features

Current-state inference

Future-state forecasting

Structural-break detection

Uncertainty calibration

Strategy and portfolio decision layer

Expected net alpha • Strategy selection • Sizing • Risk • Execution

Backtesting, monitoring, and live trading

Causal simulation • Costs • Calibration • Drift • Performance attribution

### 48. Proposed output format

The market-state engine could return:

```
{
  "timestamp": "2026-11-06T12:00:00Z",
  "asset": "BTCUSDT",
  "horizon_minutes": 30,
  "direction": {
    "up": 0.48,
    "down": 0.32,
    "flat": 0.20
  },
  "volatility": {
    "low": 0.15,
    "medium": 0.60,
    "high": 0.25
  },
  "dynamics": {
    "momentum_strength": 0.62,
    "mean_reversion_strength": 0.31,
    "jump_intensity": 0.18,
    "transition_risk": 0.27,
    "liquidity_stress": 0.22
  },
  "uncertainty": {
    "model_disagreement": 0.14,
    "calibration_status": "unverified"
  }
}
```

All values here are illustrative, not measured market estimates.

The directional and volatility probabilities should be calibrated separately. The other scores need explicitly documented scales and interpretations.

## Part XV — Translating regimes into trading strategies

### 49. Strategy classes

The research framework supports several strategy families.

| Strategy              | Entry hypothesis                            | Main failure mode                |
| --------------------- | ------------------------------------------- | -------------------------------- |
| Mean reversion        | Temporary deviations reverse                | Persistent trend or jump         |
| Momentum              | Directional movement persists               | Whipsaw and reversal             |
| Breakout              | Structural change creates continuation      | False breakout                   |
| Volatility swing      | Price oscillates within a conditional range | Volatility expansion             |
| Statistical arbitrage | Relative-value deviation converges          | Relationship breakdown           |
| Cross-asset lead-lag  | One market reacts later                     | Latency or common-factor effects |
| Jump reversal         | Post-jump overreaction unwinds              | Jump clustering                  |
| Regime risk-off       | Warning signals precede losses              | Excessive false alarms           |

A key idea from the screenshots is that the strongest trading advantage may come not from predicting every price movement, but from deciding when an existing strategy should be active.

### 50. Conditional expected returns

For each strategy \\(k\\), define:

\\[ \alpha\_{k,t} = E[R\_{k,t:t+h}\mid Z_t]. \\]

Then subtract expected trading costs:

\\[ \alpha\_{k,t}^{net} = \alpha\_{k,t} - C\_{k,t}^{fees} - C\_{k,t}^{spread} - C\_{k,t}^{slippage} - C\_{k,t}^{impact}. \\]

For the previously discussed Revolut X fee assumptions, a taker entry and taker exit cost approximately 18 basis points in exchange fees alone, assuming 9 basis points per side.

A maker entry and maker exit may have zero stated maker fees, but that does not mean zero economic execution cost. Fill probability, adverse selection, and missed opportunities remain important.

### 51. Strategy selection as an optimization problem

The objective is not necessarily to select the strategy with the highest expected return.

We may instead maximize risk-adjusted utility:

\\[ w_t^\* = \arg\max_w \left[ w^\top\hat\alpha_t - \frac{\gamma}{2}w^\top\hat\Sigma_tw - C(w,w\_{t-1}) \right] \\]

subject to position limits, exposure limits, and execution constraints.

Here \\(\hat\alpha_t\\) is the vector of conditional strategy returns and \\(\hat\Sigma_t\\) their conditional covariance.

This naturally extends the screenshots' idea of constructing a portfolio of strategies rather than merely a portfolio of assets.

## Part XVI — Research hypotheses to test

The combined material suggests a substantial empirical research programme.

| ID  | Hypothesis                                                      | Primary benchmark                |
| --- | --------------------------------------------------------------- | -------------------------------- |
| H1  | Transition paths improve crash forecasting                      | HMM and logistic regression      |
| H2  | Multiscale volatility improves tail-risk forecasts              | HAR-RV and GARCH                 |
| H3  | Cross-scale propagation predicts shocks                         | Volatility acceleration          |
| H4  | Nonlinear instability predicts structural breaks                | CUSUM and simple changepoints    |
| H5  | Path signatures contain incremental predictive information      | Return/volume lag features       |
| H6  | Jump intensity improves reversal selection                      | Volatility and return thresholds |
| H7  | Dynamic cross-asset networks improve risk forecasts             | Rolling covariance               |
| H8  | Strategy dependence changes materially across regimes           | Static strategy covariance       |
| H9  | Regime-conditioned strategy allocation improves net performance | Fixed strategy allocation        |
| H10 | Liquidity deterioration predicts adverse execution outcomes     | Spread and volume baselines      |
| H11 | Spectral coherence predicts market transitions                  | Multihorizon momentum            |
| H12 | Model disagreement identifies unreliable market conditions      | Single-model confidence          |

The important word is incremental.

For example, if a complex spectral model forecasts volatility accurately, but all its information is already contained in a simple volatility ratio, the extra complexity may not be justified.

### 52. Testing methodology

Every hypothesis should have a documented experimental protocol.

Data separation

Use chronological discovery, validation, and untouched test periods. Model revisions after observing the test set invalidate its status as untouched.

Causal feature construction

At time \\(t\\), every input must be available at or before \\(t\\). This includes market data publication delays and the actual timing of order submission.

Model comparisons

Test against simple baselines, not just random predictions. Include ablations that remove one feature family at a time.

Statistical evaluation

Use appropriate metrics for each task:

| Task                   | Evaluation                             |
| ---------------------- | -------------------------------------- |
| Direction prediction   | Log loss, Brier score, calibration     |
| Volatility forecasting | QLIKE, forecast errors                 |
| Jump prediction        | Precision–recall, event lead time      |
| Transition prediction  | Hazard calibration, false alarms       |
| Trading                | Net PnL, Sharpe, drawdown, turnover    |
| Portfolio risk         | VaR/ES backtests, realized losses      |
| Execution              | Fill rate, slippage, adverse selection |

Multiple-testing controls

If hundreds of features, strategies, and parameter combinations are evaluated, the best observed result is likely to be upward biased.

Use a research ledger, nested selection procedures, and suitable multiple-testing adjustments.

## Part XVII — Implementation priorities

For a practical crypto trading system, I would not implement every theoretical model simultaneously.

A useful development sequence is:

Phase 1 — Reliable data and baseline features

Build synchronized multi-asset datasets, volatility estimates, momentum, mean-reversion indicators, jump proxies, and execution-cost estimates.

Phase 2 — Baseline market-state engine

Implement simple continuous-state features, HMM or mixture-model baselines, transition probabilities, and confidence calibration.

Phase 3 — Advanced structural features

Introduce wavelets, path signatures, jump models, cross-asset propagation, and nonlinear stability indicators individually.

Phase 4 — Strategy-regime matching

Evaluate momentum, reversion, breakout, and jump strategies conditionally on observable market states.

Phase 5 — Portfolio and live execution

Add strategy covariance, risk limits, inventory management, execution simulation, and paper trading before deploying capital.

## Part XVIII — Reference literature and mathematical foundations

The ideas discussed connect to several established research areas. These references are useful starting points, not evidence that they support the specific proprietary models in the screenshots.

| Research area            | Foundational reference                                                                          |
| ------------------------ | ----------------------------------------------------------------------------------------------- |
| Hidden Markov models     | Rabiner (1989), A Tutorial on Hidden Markov Models                                              |
| Affine jump diffusions   | Duffie, Pan & Singleton (2000), Transform Analysis and Asset Pricing for Affine Jump-Diffusions |
| Stochastic volatility    | Heston (1993), A Closed-Form Solution for Options with Stochastic Volatility                    |
| Realized volatility      | Andersen et al., realized-volatility literature                                                 |
| Heterogeneous volatility | Corsi (2009), HAR-RV model                                                                      |
| Rare-event transitions   | Freidlin & Wentzell, Random Perturbations of Dynamical Systems                                  |
| Nonlinear dynamics       | Strogatz, Nonlinear Dynamics and Chaos                                                          |
| Wavelet analysis         | Mallat, A Wavelet Tour of Signal Processing                                                     |
| Path signatures          | Lyons, rough paths and signature theory                                                         |
| Transfer entropy         | Schreiber (2000), Measuring Information Transfer                                                |
| Dynamic correlation      | Engle (2002), dynamic conditional correlation                                                   |
| Structural breaks        | Page (1954), CUSUM; Adams & MacKay (2007), Bayesian online changepoint detection                |
| Market microstructure    | Hasbrouck, Empirical Market Microstructure                                                      |
| Statistical overfitting  | White's Reality Check; Hansen's SPA test; deflated Sharpe-ratio literature                      |

The exact construction of the social-media author's named models remains undisclosed. Reproducing the general research ideas is feasible; claiming to reproduce those specific systems would require their actual equations, code, or sufficiently detailed methodology.

## Part XIX — Final synthesis

The most important idea connecting all these notes is that market behaviour is simultaneously directional, volatile, path-dependent, interconnected, and time-varying.

The screenshots repeatedly approach this problem from different mathematical perspectives:

- HMMs attempt to identify latent regimes.
- Jump processes model discontinuities and clustering.
- Wavelets study how behaviour differs across timescales.
- Nonlinear dynamical systems describe interactions and instability.
- Path signatures preserve information about trajectories.
- Dependence networks represent how shocks spread.
- Portfolio models convert these observations into exposure decisions.

These approaches are complementary, but they are not interchangeable.

A useful unified formulation is:

\\[ \boxed{ \begin{aligned} &\text{Observe market information }\mathcal F_t\\\ &\downarrow\\\ &\text{Estimate current state }P(Z_t\mid\mathcal F_t)\\\ &\downarrow\\\ &\text{Forecast future states and returns}\\\ &\downarrow\\\ &\text{Estimate conditional strategy profitability}\\\ &\downarrow\\\ &\text{Optimize positions subject to risk and costs}\\\ &\downarrow\\\ &\text{Execute, monitor, and update} \end{aligned} } \\]

The ultimate research objective is therefore not to produce the most elaborate market-state visualization.

It is to determine whether a richer description of market structure leads to earlier warnings, better-calibrated forecasts, more reliable strategy selection, and higher risk-adjusted returns after realistic execution costs.

### The central research questions to preserve

1. What aspects of market behaviour are lost when we reduce the system to returns and volatility?
2. Which additional features genuinely contain predictive information?
3. Can we distinguish a stable regime from a regime approaching transition?
4. Can we estimate not only transition probabilities but also the paths leading into transitions?
5. How do momentum, reversion, volatility, and liquidity interact?
6. How do these interactions propagate across assets and timescales?
7. When does a particular trading strategy have a measurable conditional advantage?
8. How should portfolio exposure change as market structure changes?
9. Which models remain robust under distribution shifts, execution costs, and unseen data?
10. Can the entire system operate causally and reliably in live trading?

These questions provide a coherent foundation for a long-term quantitative research programme.

Scope note: This is a comprehensive thematic consolidation of the screenshots visible in this conversation and the related market-state research context. It is not a verbatim archive of every earlier message or an independent verification of the social-media author's performance claims.



