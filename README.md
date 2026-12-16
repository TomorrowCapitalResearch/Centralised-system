<img width="952" height="302" alt="image" src="https://github.com/user-attachments/assets/173b439d-1de0-4900-a260-10942f203265" />

# DATA

## DATA INTAKE

## CLEANING

## TRANSFORMS and FEATURES

# Market State/Regime Detection

# STRATEGY

## SIGNALs AND TARGETs
[research]() \

## MARKET DYNAMICS
[research]() \

# Portfolio and risk.
Net overlapping targets, check gross and net exposure, estimate capital and liquidity usage, and size using stressed fills of live orders. Maintain limits on inventory, leverage, concentration, and drawdown. Treat stop orders as execution instructions whose realised price depends on liquidity.

## inventory sizing

# Order manager. 
Handle order identifiers, rate limits, authentication and nonces, routing, partial fills, rejects, and cancels. Reconcile uncertain state before a retry so an acknowledgement timeout cannot silently duplicate an order.



## Quote mechanics and Fills

## Execution algorithms


# Monitoring.
Record P&L and the cash and position ledger, quote age, round-trip latency, fill rate, rejects, spread costs, slippage, and the difference between predicted and realised risk. Add alerts and a defined safe state for stale data, a position mismatch, or missing acknowledgements.
