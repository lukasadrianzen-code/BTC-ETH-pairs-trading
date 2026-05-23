# BTC-ETH Pairs Trading Backtest

## Overview
Quantitative research project testing a pairs trading strategy 
on BTC/USD and ETH/USD using rolling correlation and z-score signals.

## Methodology
- **Data:** Daily OHLCV prices 2020-2024 via Yahoo Finance
- **Signal:** Z-score of normalized BTC-ETH spread (60-day rolling window)
- **Filter:** Only trade when 60-day rolling correlation > 0.70
- **Entry:** |z| > 2.0 — spread too far from mean
- **Exit:** |z| < 0.5 — spread reverted / Stop Loss at |z| > 3.5
- **Position sizing:** Proportional to z-score magnitude

## Key Results
| Strategy | Return | Sharpe | Max Drawdown |
|---|---|---|---|
| v1 — binary signal | -87.1% | -0.559 | -90.3% |
| v2 — SL + position sizing | -70.6% | -0.536 | -75.7% |
| Buy & Hold BTC (benchmark) | +968.2% | — | — |

## Conclusion
Despite high average correlation (0.819), BTC and ETH show no 
statistically significant cointegration (Engle-Granger p-value: 0.9286). 
The spread does not exhibit stable mean reversion, making this 
simple pairs trading approach ineffective in this period.

Risk management improved results by ~17pp but did not fix the 
fundamental weakness of the hypothesis.

## Tech Stack
Python · pandas · numpy · statsmodels · yfinance · matplotlib

## Future Work
- Markov Switching Models for regime detection
- On-chain signals (funding rate, MVRV, open interest)
- Walk-forward validation
