
The mass/flow data plays the role of the conservation laws.
The Kramers–Moyal drift field is your parameterisation.
The diffusion term stands in for everything unresolved.
The memory term is why velocity, or recent history, belongs in the state.
The Monte Carlo paths are your ensemble.



# Market states

## Time state 
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/time)
- asset longevity(how many days has the asset been public for?) 
- Season (what is the month? is it in the winter, summer, spring, fall?)
- Day of month
- Day of week
- Hour of day
- US open hour?
- busy hours? quiet hours? weekend or etc?

## Volume state 
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/volume)
- is the current above, around or below the average volume?
- is the current volume above or below expectation?
- is the current rolling average volume above, around or below ...
- is the current rolling average moving upwards over time or downwards over time?
- is the current dollar volume moving up or down?
- does the current period of volume match one of the volume profiles?
- volume in the top Q or bottom Q, is the abs return matching expectation?
- is this volume tick an outlier?
- Volume seismics?

## volatility state 
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/volatility)
- Is volatility high/ mid/ low?
- Which part of the volatility cycle are we in?
- is volatility increasing or decreasing?

## Jump states 
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/jumps)
- asda
- asda
- 

## Market cap state 
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/prices)
- current market cap(all time high)
- current time since last all time high
- current lowest low since last all time high
- current time since last lowest low since last all time high
- placement between all time high and last lowest low (0% is we are currently at lowest low, 100% is we are currently at all time high)
- did we reach a swing, at least 10% up, since last lowest low? or did we simply continue down?
- the zigzag pattern between ATH, ATL, GH, GL, LH, LL.
All time high, should swing down to a lowest low since last all time high, than back up to a global high(which is below all time high), than down to a global low(which is above lowest low since all time high, but below global high) and so on. This should help us find fixed points in the short to medium horison of maximum and minimum price levels, between which we can build some amount of stability.
Further more if we can see that the global high isn't being revisited often enough, but the global low and all time low are being pushed further down, we can see it is bad to trade around the highs, but easier to trade around the lows.


## Intraday range state 
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/spreads)
- are open, high, low, close all moving in the same direction?
- is the distance between High, low, close and open getting smaller or larger?
- are the distances above or below their rolling norm?
- is the low to close getting smaller and the high to close getting bigger?
- is any of the distances abnormal?
- how do the above statements look for a window 10, 20, 30 minutes?


## Direction patterns
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/direction)
continuations of "+", "+", "+", ... and certain chains of signs of returns, indicate a higher chance of a reversal.
Say +++ has an above 50% of the next return being -(negative).
Similarly continuations of size returns, +2%, +1%, +0.5%, has an above 50% chance of the next return being - (negative).
cumulative Returns on a period of 10, 20, 30 minutes, say cumulative returns in the ranges X>5%, X>10% and X>15%, have an above 50% chance of the next return being -(negative).
And likewise for the opposite, negative runs have an above 50% chance of positive returns.


## Trend State
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/trends)

## Returns State
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/returns)


## Moving Average States
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/relative_value)


## cross-asset States
[link](https://github.com/TomorrowCapitalResearch/Centralised-system/tree/main/hypotheses/market_dynamics/cross_asset)



