# Participation, returns and volatility

Core notion:
participation scales volatility, which in turn scales absolute returns.\
returns should be directly related to the behaviors of supply and demand over time.




















[Category index](../START_HERE.md) · [Source guide](../source_index/Sources.md)

**What does volume say about size or direction?** Same-bar association, forward risk, dollar volume and directional asymmetry.

The earlier six-coin comparison found forward volatility 8.6% lower after 10 of 15 below-normal-volume minutes at equal current volatility. The effect was 4.3% for 20 of 30 and did not survive the same control at 40 of 60. (LOG/V-32, HYP.)

**Test design.** State whether the outcome is contemporaneous absolute return, forward absolute return, forward realised variance or signed return. Use disjoint feature and target windows and a baseline using the current volatility state.

### Your current rows

| ID | Hypothesis | Test or next comparison | Reported result and scope | Assessment | Source |
| --- | --- | --- | --- | --- | --- |
| <a id="r-v-08"></a>**V-08** | An increasing mean volume is associated with a higher share of positive returns. | Estimate the past volume slope. Compare same-window up minus down and the next-window value separately, conditional on current return and market direction. | Open for signed direction. The archive’s dollar-volume and volatility results concern movement size. | Open · supplied “unknown” | Current list |
| <a id="r-v-09"></a>**V-09** | A decreasing mean volume is associated with a higher share of negative returns. | Repeat the V-08 design for decreasing slopes. Estimate both sides in a single nonlinear model and retain zero returns. | Open for signed direction. A lower rate of large moves alone cannot establish a negative drift. | Open · supplied “unknown” | Current list |
| <a id="r-v-10"></a>**V-10** | Below-normal volume is associated with negative signed returns. | Compare signed returns and up minus down across relative-volume deciles within asset, hour and market regime. Repeat at fixed taker imbalance where available. | An older note associated low volume plus imbalance with drift in the imbalance direction. It did not establish an unconditional negative return. | Related evidence only · supplied “expected vague or untrue” | Current list + [LOG/V-04](#r-log-v-04) (NOTE) |
| <a id="r-v-11"></a>**V-11** | High volume coincides with large absolute returns. | Compare same-bar absolute returns across deseasonalised volume ranks. Keep the forward-volatility test in RV-03 separate. | Held-out rank correlations 0.42, 0.42 and 0.37 for BTC, ETH and SOL. Earlier crypto runs found 4.0–4.3× the usual top-decile move rate on top-decile-volume minutes. | Supported in earlier sample · supplied “expected true” | Current list + [LOG/V-05](#r-log-v-05) (NB, PREV) |
| <a id="r-v-12"></a>**V-12** | Low volume coincides with small absolute returns. | Compare the probability of a bottom-decile move at low relative volume with its unconditional rate. Stratify zero-move and low-liquidity bars. | Earlier tests reported a 2.2–3.7× higher rate of bottom-decile absolute moves on bottom-decile-volume minutes. | Supported in earlier sample · supplied “expected true” | Current list + [LOG/V-06](#r-log-v-06) (PREV) |
| <a id="r-v-13"></a>**V-13** | Months or years with mean volume below the preceding two-year average have smaller absolute returns than earlier high-volume periods. | Set the two-year benchmark before each evaluation period. Compare mean within-period absolute returns with matched earlier periods. Specify monthly and yearly estimates separately. | Weekly changes in notional and volatility moved together in the archive. The stated two-year comparator and monthly/yearly windows remain open. | Related evidence only · supplied “unknown” | Current list + [LOG/V-28](#r-log-v-28) (HYP) |
| <a id="r-v-14"></a>**V-14** | Below-baseline volume can coincide with higher relative volatility and a steadier trend interrupted by jumps. | Use the two-year benchmark from V-13. Record return volatility, volatility relative to its own historical level, path efficiency, and jump share as distinct outcomes. | Open for the compound claim. The archive reports lower volatility with declining notional on average. It does not report these conditional path outcomes. | Open by component · supplied “unkown” | Current list + [LOG/V-28](#r-log-v-28) (HYP) |
| <a id="r-v-15"></a>**V-15** | When notional volume declines, typical absolute returns decline too. | Compare within-asset changes in quote notional with changes in mean absolute return and realised volatility. Estimate weekly and monthly effects independently of common trends. | Weekly volatility elasticity to dollar-volume change 0.68 (z 23.6, 6/6), 30-day elasticity 0.45 (z 8.9). The logged target was volatility. The specific mean-absolute-return target still merits its own estimate. | Supported for volatility proxy | Current list + [LOG/V-28](#r-log-v-28) (HYP) |
| <a id="r-v-16"></a>**V-16** | Below-normal dollar volume raises the probability of a negative return. | Use quote notional relative to its own seasonal history. Estimate negative, zero and positive shares conditional on market return, price level and asset. Separate same-bar association from next-bar forecasting. | Open. Amount traded and sign of flow measure different things. | Open | Current list |
| <a id="r-rv-03"></a>**RV-03** | Past rolling volume predicts future realised volatility. | Predict the next non-overlapping 5 min, 15 min and 1 h realised variance with lagged variance and calendar features, then add the W-bar volume sum. | Older lead correlations were 0.31–0.40. Partial correlations controlling current volatility were about +0.05 at 5 min, near zero at 15 min and negative at 1 h to 1 day. Forecast gains at fixed horizons remain open. | Mixed by horizon · supplied “expected true” | Current list + [LOG/V-07](#r-log-v-07) (PREV) |
| <a id="r-rv-04"></a>**RV-04** | Past rolling mean volume predicts future realised volatility. | Repeat RV-03 using the mean over the same complete W bars. A rescaled sum contains the same information. Estimate a distinct effect only if the window or weighting changes. | The evidence for RV-03 applies to this equivalent input. | Linked specification · supplied “expected true” | Current list + [LOG/V-07](#r-log-v-07) (PREV) |
| <a id="r-rv-05"></a>**RV-05** | A volume observation above its rolling mean goes with above-normal realised volatility. | Use an expectation computed before the current bar. Compare same-bar movement and next-window variance separately against a lagged-variance baseline. | Same-bar volume and absolute return were positively associated. Earlier highest relative-volume quartiles had next-hour volatility 1.39–1.61× average. The precise above-mean split was not reported. | Related evidence only · supplied “expected true” | Current list + [LOG/V-05](#r-log-v-05) (NB, PREV), [LOG/V-07](#r-log-v-07) (PREV) |
| <a id="r-rv-06"></a>**RV-06** | A volume observation below its rolling mean goes with below-normal realised volatility. | Use RV-05’s trailing benchmark and compare the lower side. Estimate forward variance at comparable current variance. | Earlier lowest relative-volume quartiles had next-hour volatility 0.67–0.77× average. See RV-09 for a separate run-length result. | Related evidence only · supplied “expected true” | Current list + [LOG/V-07](#r-log-v-07) (PREV), [LOG/V-32](#r-log-v-32) (HYP) |
| <a id="r-rv-09"></a>**RV-09** | A window with many below-normal-volume bars is followed by a window with smaller absolute moves. | Flag at least 10/15, 20/30 or 40/60 bars below the trailing seasonal normal. Score volatility and mean absolute return in the following equal-length window. | At equal current volatility, next-window volatility was 8.6% and 4.3% lower for 10/15 and 20/30, respectively (6/6). The 40/60 result failed that control (z = 1.6). | Supported for two windows | Current list + [LOG/V-32](#r-log-v-32) (HYP) |

### Proposed tests

Each row is open. The data column identifies the inputs needed for the comparison.

| ID and origin | Hypothesis | Decisive comparison | Data | Source and related IDs |
| --- | --- | --- | --- | --- |
| <a id="r-part-01"></a>**PART-01** · Follow-up | In low-notional months the typical bar can be quieter while rare jumps account for more variance and price paths become straighter. | Against the trailing two-year benchmark, estimate four separate low-minus-usual contrasts: median absolute bar return, realised volatility relative to its prior level, jump contribution to total squared returns, and absolute net move / summed absolute moves. Match market era. Report uncertainty across non-overlapping months. | Two years of prior quote volume and minute prices per evaluation month | Proposed from V-13 and V-14. [V-13](#r-v-13), [V-14](#r-v-14), [V-15](#r-v-15) |
| <a id="r-part-02"></a>**PART-02** · Follow-up | The sign of taker imbalance explains the apparent link between low or falling volume and negative returns. | For each volume level and slope bucket, compare next-15-min up minus down and mean signed return, before and after controlling for current imbalance, market return and same-window momentum. Test a volume × imbalance interaction on later dates. | Minute bars with taker-side notional | Proposed from V-08–V-10 and V-16. [V-08](#r-v-08), [V-09](#r-v-09), [V-10](#r-v-10), [V-16](#r-v-16), [VP-21](09_order_flow_depth_and_liquidity.md#r-vp-21) |
| <a id="r-part-03"></a>**PART-03** · New question | At equal traded notional, activity spread across almost every minute predicts different next-30-min variance from activity concentrated in a brief burst. | Within matched 30-min total notional, current variance and clock cells, compare the concentration sum of squared minute-notional shares. Compare next-window variance loss with a model already using notional, variance and last-minute activity. | One-minute quote notional | New participation-shape comparison. [RV-03](#r-rv-03), [RV-09](#r-rv-09) |

## Earlier research in this category

### Historical study rows

Source wording is retained below. A bare ID inside quoted study text refers to the older log. NB, HYP, NOTE and PREV are defined in the source guide.

| Historical ID | Source question or run | Source test | Reported result | Source assessment | Evidence code |
| --- | --- | --- | --- | --- | --- |
| <a id="r-log-v-04"></a>**LOG/V-04** | Low and slowing volume goes with negative returns | `volume_meanrev`, question 3 | Your note says something different: "low volume and imbalance leads to drift in the imbalance direction". | Weak or mixed | NOTE |
| <a id="r-log-v-05"></a>**LOG/V-05** | High volume goes with high absolute return (Q1) | Relative volume against absolute return, seasonality removed; held-out fit | Held-out rank correlation 0.42, 0.42, 0.37 for BTC, ETH, SOL (Jan to Mar 2026, p below 1e-110). Earlier run: a top-10% volume minute is 4.0 to 4.3 times as likely to be a top-10% move (FX and gold 2.8 to 2.9), and the next minute still 2.9 to 3.3 times. | Supported in the source test | NB, PREV |
| <a id="r-log-v-06"></a>**LOG/V-06** | Low volume goes with low absolute return (Q2) | Same | Yes, weaker. A bottom-10% volume minute is 2.2 to 3.7 times as likely to be a bottom-10% move. In the lowest volume fifth a top-fifth move is 7 to 10 times less likely. | Supported in the source test | PREV |
| <a id="r-log-v-07"></a>**LOG/V-07** | Rolling volume predicts the next window's volatility (Q3) | Correlation, and partial correlation given current volatility | Mostly a repeat of current volatility. Correlation with the next window 0.31 to 0.40 in crypto. Beyond current volatility: about +0.05 at 5 minutes, near 0 at 15, -0.1 to -0.25 from 1 hour to 1 day. Next-hour volatility is 1.39 to 1.61 times its average in the top quartile of relative volume and 0.67 to 0.77 in the bottom. | Weak or mixed | PREV |
| <a id="r-log-v-28"></a>**LOG/V-28** | If the notional volume is decreasing over time, does the absolute return sizes decrease? | Both share a trend, so levels prove nothing. Tested in changes: weekly and 30-day change in volatility on the change in dollar volume. | Yes. Volatility falls about 13% a year (-0.14 log a year, 6 of 6). A week with 10% less dollar volume has about 6.8% less volatility (elasticity 0.68, z 23.6, 6 of 6); over 30 days the elasticity is 0.45 (z 8.9, 6 of 6); same day with the trend held fixed, 0.42. | Supported in the source test | HYP |
| <a id="r-log-v-32"></a>**LOG/V-32** | A range say something like 10 out of 15( 20 out of 30, etc.) of "below average" volume indicates relates to a period of lower than usual absolute returns | Windows in which at least two thirds of the bars have below-normal volume (10 of 15, 20 of 30, 40 of 60). Next window's volatility, raw and at equal current volatility; rate of 3σ moves. | Yes for 10 of 15 and 20 of 30, also at equal current volatility: the next window is 8.6% and 4.3% quieter (z -48 and -21, 6 of 6) and 3σ moves are 1.4 and 0.8 pp rarer. Not for 40 of 60 (z 1.6 at equal volatility). The information lasts about half an hour. | Supported in the source test | HYP |
| <a id="r-log-ps-10"></a>**LOG/PS-10** | Volume ramps, then drops: quieter next | Event vs control bars from the path study, weekly blocks. | Volatility ratio 0.81 against 0.97 (q 0.024). No effect on direction. | Supported in the source test | NB |
| <a id="r-log-pr-05"></a>**LOG/PR-05** | Volume ramping up over the last 5 to 15 minutes comes before a shock or a trend | Relative volume of the last w bars against the last 60. | Yes, and beyond the burst: +2.6 and +2.2 pp for a shock (6.8% of top-tenth bars against 2.4% of middle bars, raw), +1.4 and +1.3 pp for a trend; falling volume -0.4 and -0.2 pp. At the same volatility alone: +4.3 and +4.2 pp. 6 of 6. | Supported in the source test | HYP |

### Earlier proposals and unnumbered ideas

| Historical ID | Question | Original comparison or inputs | Status / provenance |
| --- | --- | --- | --- |
| <a id="r-log-idea-01"></a>**LOG-IDEA/01** | Take out the top 60% of volume. How much does price move in the windows that are left? |  | Open in source · Pasted text(20261124-205427).txt §12A |
| <a id="r-log-idea-02"></a>**LOG-IDEA/02** | Are the windows with the flattest volume also the windows with the flattest returns? |  | Open in source · Pasted text(20261124-205427).txt §12A |
| <a id="r-log-idea-03"></a>**LOG-IDEA/03** | Participation on sudden corrections: is it nominal or dollar value? |  | Open in source · Pasted text(20261124-205427).txt §12A |
| <a id="r-log-idea-04"></a>**LOG-IDEA/04** | Does a higher mean volume for a period mean higher absolute returns once the top 5% or 10% of outliers are removed? |  | Open in source · Pasted text(20261124-205427).txt §12A |
