volume - done \
volatility - ... \
trend - ... \
time - done \
spreads - ... \
directional - done 



### Volume summary
- **Holds (strengthened by run 2):**
  - Volume and volatility move together, and lower-than-usual volume means lower volatility even after the market-wide trend is removed (V-11/12, RV-05/06/09, FU-V13).
  - Volume is seasonal (VT-01/02/04/05).
  - Volume has strong long memory: d ≈ 0.5, so its deviations persist rather than overshoot (V-03, V-04, RV-07).
  - Deviations still decay toward a *local* centre within days (V-02).
  - High-volume spells can be anticipated, and their end forecast, better than seasonal baselines (V-05, V-06).
  - High-volume price areas get revisited, on 1-day and 30-day profiles (FU-VP01, VP-14).
  - Low-volume drops and jumps are recovered more, at the same jump size (VP-02, FU-VP04), and low-volume gaps fill more (VP-13).
  - Very low A/D leads to a bounce (VA-07).
- **Weakened or dropped by run 2:**
  - The POC magnet does not hold when conditioned on volume known in advance (FU-VP12).
  - The flow-disagreement edge is far below trading costs (FU-VP22).
  - Breakout volume does not help, and at 30 days it hurts (FU-VA01).
  - Only the middle dip of the down-trend volume profile holds up (FU-VTR02).
- **Opposite of the expectation:**
  - Short-horizon volume × return and taker-flow signals predict **reversal** (VP-16–21).
  - Low-volume periods are, if anything, *up* days (V-10, V-16).
  - Volume spikes are followed by more high volume, not less (RV-07, V-04, V-05).
- **Volume adds nothing over price:** forecasting realised volatility (RV-03/04), the action principle (VP-19) and the "settled level" pattern (VA-08).







### directional ideas
We are just doing this section out of spite towards the AI conclusions given from the notes I had loaded in.\
I am trying to prove that even an idiot can predict direction with a simple model.\
But at the same time I am under no delusion that predicting direction is of any genuine value.


1. longer lived continuous trends, say the close price continuously is decreasing over a window of length T. The longer the window length in time, the more likely the next step is to be opposite.\
if we have positive returns for 3, 5, 10, ... the more likely it is that the next window has negative returns, the smaller the amount of events with that length is too.\
If we have negative returns for 3, 5, 10, ... the more likely it is that the next window has positive returns, the smaller the amount of events with that length is too. 

-> these are of no genuine use, but showcase a model that can predict direction reasonably well. above 52%

2. Larger lived continuous trends, say the close price increases/decreases exceptionally over a pre-determined window length T. The larger the move, the more likely the reversal is.\
If we have a positive trend for 3, 5, 10 minutes, with a increase of 2%, 5%, 10%, the next window is more likely to have a negative return.\
If we have a negative trend for 3, 5, 10 minutes, with a increase of -2%, -5%, -10%, the next window is more likely to have a positive return.

-> these are of no genuine use, but showcase a model that can predict direction reasonably well. above 52%

3. MACD, RSI, when "extremely stretched" has higher chance of reversing the sign on next step.


These all passed the proposed test, they indicate direction, but are simply mean reversion ideas
