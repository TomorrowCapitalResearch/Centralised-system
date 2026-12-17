# Trend, breakouts and price paths

[Category index](../START_HERE.md) · [Source guide](../source_index/Sources.md)

**When does a directional move continue?** Runs, path efficiency, confirmed breaks, trend anatomy and failed breaks.

Hourly momentum tilted the next 12 h return by 0.027σ per σ of past 12 h return in the pooled six-coin study. A 1–7 day hourly range breakout showed no robust continuation in 12 pooled rows. These give different starting points for an additional breakout rule. (LOG/TD-01, LOG/TD-02, HYP.)

**Test design.** A trend identified from the whole path can describe that path. A forecast needs a trigger observable at its timestamp. Score direction, move magnitude and trend duration separately. A confirmed pivot starts a test only when confirmed.


for this we will be looking at the features.
volumes, open, high, low, close
high - low, high - close, close - low
returns
open2open, high2high, low2low, close2close returns
H-L, H-C, C-L returns
linear slopes 
linear slope of highs, lows, close
linear slopes of H-L, H-C, C-L
outliers
Outlier counter.
Ranges
previous day's max and min.
Current day's max and min.

Moving averages
simple moving average of a window of 20, 60, 120 minutes on open, high, low, close and H-L, H-C, C-L
Distances 
Distances from the current prices to the simple moving averaes

## Category map

| Category | Main question | Boundary |
| --- | --- | --- |
| Detection and current state | Is the observed market trending up, trending down, or ranging? | Classify the state using information available now; this alone does not establish future continuation. |
| Indication and onset | Is a trend beginning or becoming established? | Separate a warning before onset from confirmation after the first directional move. |
| Strength and quality | How directional, coherent and persistent is the observed move? | Separate steepness, path efficiency and consistency. A large volatile move need not be a clean trend. |
| Longevity and remaining life | How long do trends last, and how much life might remain? | Separate total completed duration from remaining duration conditional on current age and observed state. |
| Size and extension | How far do trends travel, and how stretched are they? | Separate total move size, distance from a reference and additional future extension. |
| Volume and participation | How much trading accompanies the trend, and how does activity evolve? | Describe volume level, accumulated dollar volume and shape; prediction belongs in a separate test. |
| Continuation and breakout persistence | Will the observed direction persist from this point? | Keep next-bar direction, fixed-horizon return, sustained trend and first-hit outcomes distinct. |
| Exhaustion, reversal and recovery | Is the trend weakening, ending, reversing, or recovering? | Treat slowing, flattening, a pullback and a full reversal as different outcomes. |

## Grouped ideas

### 1. Detection and current state

Is the observed market trending up, trending down, or ranging?

| Original IDs | Summary | Reported evidence / status |
| --- | --- | --- |
| TR-IN-03, TR-IN-05 | Rolling regression slope identifies upward/downward versus flat conditions. | Open: no recorded result for these exact thresholds. |
| LOG/P-02, LOG/P-13, LOG/TR-04, LOG/PS-07, LOG/PS-15 | Agreement among OHLC movements, higher highs/lows and regression bands identifies trend structure. | Structure can describe completed trends. Forward tests were mixed, unsupported or leaned toward reversal; P-13 also tests fading. |
| LOG/TR-01 | Runs of same-direction closes identify strong completed windows. | Descriptive classification works largely by construction; reported next-bar results lean against the run. |
| TR-RA-01 | Yesterday’s high–low range contains or resembles today’s range. | Open; source calls it vague/expected false. Specify containment, overlap or equality before testing. |

### 2. Indication and onset

Is a trend beginning or becoming established?

| Original IDs | Summary | Reported evidence / status |
| --- | --- | --- |
| TR-IN-01 | Expanding price structure and closes approaching the high indicate an emerging trend. | Open exact combination. Related OHLC/close-location tests do not establish it. |
| TR-IN-06, LOG/P-22, LOG/P-23 | Regression-band departures or outliers signal the start of a directional move. | TR-IN-06 is open. P-22/P-23 report modest directional barrier tilts, but poor extrema forecasts and tiny mean-return effects. |
| LOG/PR-04 | Repeated closes near a candle extreme warn of an impending move. | Reported shock probability rises slightly; short-horizon direction is opposite the proposed direction. |
| BACKLOG/N-13, DRAFT/N-14 | Combined expansion/volume/efficiency, or oscillation followed by efficient movement, identifies trend onset. | Both open. DRAFT/N-14 is early confirmation after some movement is already visible. |

### 3. Strength and quality

How directional, coherent and persistent is the observed move?

| Original IDs | Summary | Reported evidence / status |
| --- | --- | --- |
| LOG/P-04 | Aligned slopes, expanding spreads and growing moving-average distance describe a strengthening trend. | No recorded result; the same proposal also describes trend endings. |
| LOG/PR-08 | Path efficiency measures how directly price travels toward its net displacement. | Source reports higher subsequent shock/trend incidence. This does not by itself establish continuation in the current direction. |
| LOG/TR-02 | The ordering of up/down bars describes internal trend structure. | No distinctive short pattern vocabulary found; most pattern shares match shuffled order. |

### 4. Longevity and remaining life

How long do trends last, and how much life might remain?

| Original IDs | Summary | Reported evidence / status |
| --- | --- | --- |
| TR-LI-01 | Estimate the distribution of completed trend durations in minutes. | Open; depends on a consistent trend start/end definition. |
| TR-LI-04 | Use current state, volume, move size and age to estimate remaining trend life. | Open; the explicit conditional remaining-life proposal in the supplied notes. |

### 5. Size and extension

How far do trends travel, and how stretched are they?

| Original IDs | Summary | Reported evidence / status |
| --- | --- | --- |
| TR-LI-02 | Estimate the distribution of total trend percentage moves. | Open; magnitude is distinct from trend quality and remaining upside/downside. |
| TR-LI-05 | Describe the path of distance from a moving average and whether extension tends to precede convergence. | Open; descriptive lifecycle profile and forward extension/reversion are separate questions. |

### 6. Volume and participation

How much trading accompanies the trend, and how does activity evolve?

| Original IDs | Summary | Reported evidence / status |
| --- | --- | --- |
| TR-LI-03 | Estimate the distribution of accumulated dollar volume during a trend. | Open; dollar turnover measures participation, not the number of participants or directional strength by itself. |
| VTR-01, LOG/V-15, LOG/TR-03 | Describe volume before, during and after price moves. | Partial descriptive support: trends had higher/ramping volume in reported samples; individual shapes were not reliably distinctive. |
| VTR-02a, VTR-02b | Test specific three-part volume shapes for downtrends and uptrends. | Exact shapes remain open; related average ramps do not establish these templates. |
| LOG-IDEA/15 | Compare volume leading into a move with volume during the move. | Open; needs a precise comparison and, if predictive, a fixed forecast time. |

### 7. Continuation and breakout persistence

Will the observed direction persist from this point?

| Original IDs | Summary | Reported evidence / status |
| --- | --- | --- |
| TR-RA-02, LOG/TD-02, TRD-01, TRD-03 | Test whether range breaks continue, whether several closes confirm a break, and whether repeated approaches matter. | TR-RA-02/TRD-01/TRD-03 open. Basic 1–7-day range breakout tests in TD-02 reported no support. |
| VA-01, LOG/V-19, LOG/TD-04 | Test whether strong or ramping volume improves breakout continuation. | Exact 30-day/first-leg comparison open; tested shorter-range high-volume split showed no improvement. |
| RV-08, TRD-02, LOG/PS-09 | Use the volume profile already observed to forecast subsequent continuation. | RV-08 unresolved beyond tested definitions; TRD-02 open. PS-09 reported no continuation effect for U-shaped/ramping profiles. |
| LOG/P-01, LOG/P-11, LOG/P-12, LOG/PS-12 | Use sign chains, OHLC states or broader path features to forecast the next direction. | P-01 weak/tiny; P-11/P-12 no recorded dedicated run; PS-12 unsupported in its reported BTC 6-hour test. |
| LOG/P-06, LOG/P-21 | Test whether sufficiently large moves continue and whether high volume helps. | Small/asymmetric effects; no general continuation rule established. P-21 reports high volume did not improve extension. |
| LOG/TD-01, LOG/TD-05 | Test continuation after multi-hour momentum or an unusually wide-range hour. | Small reported momentum tilt and weak short-horizon range-spike continuation; not demonstrated standalone profitability. |

### 8. Exhaustion, reversal and recovery

Is the trend weakening, ending, reversing, or recovering?

| Original IDs | Summary | Reported evidence / status |
| --- | --- | --- |
| TR-IN-02, TR-IN-04 | Diverging highs/lows or adverse regression outliers signal a trend ending. | Open. Widening highs/lows must be distinguished from directional reversal. |
| VA-08, LOG/V-31 | A rising–falling–rising volume sequence marks settling or a small reversal. | Earlier test unsupported: regrowth coincided with resumption; nearly all forward comparisons showed no effect. |
| LOG/TR-05, LOG/TR-06 | Smaller returns/volume or low short-term volatility predict a fade. | Unsupported or opposite sign: reported quiet/slower stretches did not reliably signal exhaustion. |
| LOG/P-17, LOG/P-18, LOG/P-19 | Confirmed directional-change tops and bottoms forecast subsequent down/up legs. | Continuation/overshoot claims unsupported in tested samples; some record-high subsets too small. |
| LOG/P-20 | Small moves on low volume are more likely to retrace. | Small reported effect, stronger after rises; reported first-hit percentages concern resolved cases. |
| TRD-04 | Equal-depth drawdowns recover differently when formed gradually versus in a burst. | Open; compares recovery with further extension conditional on drawdown path. |

## How to keep this organised

- Keep original IDs stable. Add a primary category and secondary tags instead of renumbering historical references.
- Keep each research question separate from its test runs. For example, VA-01 is the 30-day breakout question; LOG/V-19 records an earlier version with no stored result; LOG/TD-04 is a related shorter-range test. These are related evidence, not three independent confirmations.
- Record the role as descriptive anatomy, current-state classification or forward forecast. A row can contain more than one role; split its tests when evaluating it.
- Record exact outcome and horizon, trend definition, asset universe, sampling period, decision time, controls, result and evidence status. “Next bar up”, “trend continues for ten minutes” and “extension barrier hit first” are different targets.
- Keep workflow status (idea, specified, tested, archived) separate from evidence status (descriptive support, predictive support in a stated sample, mixed, unsupported, opposite sign). “Open” does not mean promising; “unsupported” applies to the test performed, not every possible variation.
- For lifecycle work, distinguish completed-trend statistics from forecasts made during a trend. Completed duration, total volume and the final third of the move are not available at an earlier decision time.

## What the collection currently emphasises

Most rows investigate continuation, onset and reversal. Dedicated longevity and size work is still largely open: TR-LI-01/04 concern duration and remaining life; TR-LI-02/05 concern magnitude and extension. Strength and quality appear mainly as ingredients inside larger hypotheses rather than as a mature standalone research block.

The repeated finding in the notes is that a feature may describe a completed trend without forecasting its continuation. Volume ramps, OHLC agreement and runs of closes should therefore retain distinct descriptive and forecasting records.

## Scope and source preservation

The accompanying CSV has one row per original hypothesis/study and preserves original question, comparison, results/status and source fields alongside the category and family summary. Original Markdown reference links are provenance text; their linked documents were not supplied or inspected.

The trailing strategy/model index contains IDs without descriptions. They are retained below as unclassified references; assigning trend categories from their names alone would be speculative.

The following source IDs are indexed under this category in [Alpha_and_model_cards.csv](../source_index/Alpha_and_model_cards.csv).

ALPHA/TEST-07, ALPHA/TEST-08, ALPHA/TEST-24, ALPHA/TEST-29, ALPHA/TEST-32, ALPHA/TEST-35, ALPHA/T1, ALPHA/T2, ALPHA/T3, ALPHA/T4, ALPHA/T5, ALPHA/Lab-1.1, ALPHA/LEGACY-TR01, ALPHA/LEGACY-TR02, ALPHA/LEGACY-TR03, ALPHA/LEGACY-TR04, ALPHA/LEGACY-TR05, ALPHA/LEGACY-TR06, ALPHA/LEGACY-TR07, ALPHA/BAND-1-RETURN, ALPHA/BAND-2-RETURN, ALPHA/BAND-3-RETURN, ALPHA/BAND-4-RETURN, ALPHA/BAND-5-RETURN, ALPHA/BAND-6-RETURN, ALPHA/BAND-7-RETURN, ALPHA/LEGACY-N1, ALPHA/LEGACY-N2, ALPHA/IND-01, ALPHA/IND-02, ALPHA/IND-07, ALPHA/IND-10, ALPHA/IND-11, ALPHA/IND-12, ALPHA/IND-13, ALPHA/IND-14, ALPHA/IND-15, ALPHA/H5, ALPHA/E01, ALPHA/E03, ALPHA/E09, ALPHA/E19
