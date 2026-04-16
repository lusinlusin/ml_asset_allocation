# ML Asset Allocation

A small research project for monthly ETF allocation using a simple, debuggable machine learning pipeline.

The project started as a V1 ETF ranking baseline inspired by Gu, Kelly, and Xiu (2020), but intentionally keeps the scope much smaller and easier to inspect. The current code focuses on:

- a small 8-ETF universe
- monthly panel data
- a pooled Elastic Net model
- walk-forward validation
- simple benchmark comparison
- optional portfolio construction rules, including equal-weight top-N selection and a long-only Markowitz overlay

This repository is meant to be a research sandbox, not a production trading system.

## Current Scope

### Universe

- `SPY` - US Large Cap
- `EFA` - Developed Markets ex-US
- `EEM` - Emerging Markets
- `IEF` - US 7-10Y Treasury
- `TLT` - US 20Y+ Treasury
- `HYG` - High Yield Credit
- `GLD` - Gold
- `VNQ` - US REITs

### Data Sources

- ETF prices: `yfinance`
- Macro data: `FRED`

### Current Default Model

- model: `small_sample_rank_elastic_net`
- training style: expanding-window walk-forward
- minimum training window: `36` months
- validation window: `12` months
- alpha grid: `[0.0001, 0.001, 0.01]`
- l1 ratio grid: `[0.0, 0.1]`

The current default feature set is intentionally small because the ETF universe is small:

- `feat_rank_ret_1m`
- `feat_rank_mom_12m`
- `feat_rank_vol_3m`
- `feat_small_sample_signal`
- ETF identity one-hot columns

### Current Default Portfolio Construction

The repository originally centered on a top-`N` ranking portfolio. The current default configuration uses a long-only Markowitz step on top of the model predictions:

- covariance lookback: `36` months
- minimum history: `12` months
- risk aversion: `5.0`
- covariance shrinkage: `0.25`
- max asset weight: `0.60`

Benchmarks:

- `equal_weight`
- `60/40` using `SPY 60% + IEF 40%`

## Pipeline Overview

The end-to-end flow is:

1. Download ETF prices and FRED macro data.
2. Convert daily prices to monthly prices and monthly returns.
3. Build a long panel with one row per `date x asset`.
4. Create lagged macro variables and next-month excess return targets.
5. Build features.
6. Train a pooled Elastic Net in a walk-forward loop.
7. Convert predictions into portfolio weights.
8. Compare the strategy against benchmark portfolios.
9. Save tables and a summary plot.

## Current Results

The latest saved performance summary in `results/tables/performance_summary.csv` is:

| Strategy | Months | Ann. Return | Ann. Vol | Sharpe | Max Drawdown |
|---|---:|---:|---:|---:|---:|
| `ml_markowitz` | 146 | 6.49% | 9.20% | 0.53 | -21.01% |
| `equal_weight` | 146 | 6.37% | 9.49% | 0.50 | -22.36% |
| `sixty_forty` | 146 | 8.49% | 9.31% | 0.72 | -20.51% |

How to read these results:

- The current ML + Markowitz version is slightly better than the equal-weight benchmark on return and Sharpe.
- It still underperforms the simple `60/40` benchmark.
- This suggests the project is useful as a research baseline, but the signal is not yet strong enough to claim a robust edge.

## Design Notes

- The code is intentionally written in a fairly direct style so the pipeline is easy to debug.
- The current feature set is deliberately small because the ETF universe is small and monthly data is limited.
- Macro variables are lagged conservatively to reduce look-ahead risk.
- The project uses pooled cross-sectional learning rather than separate models for each ETF.

## Limitations

- The universe is very small for machine learning.
- Monthly ETF prediction is noisy and sample size is limited.
- The current strategy mostly relies on price-based and macro features, not richer ETF/fund characteristics.
- Results are sensitive to portfolio construction choices.
- This is not a paper replication and not a stock-level cross-sectional asset pricing platform.

## Future Work

The current plan is to keep the project as a transparent baseline and then extend it gradually. Likely next steps include:

- compare `top_n` and more constrained Markowitz variants more systematically
- add ETF or fund-level characteristics such as flows, fees, holdings concentration, and liquidity
- use ETF holdings to build richer exposure-based features
- test a larger universe or a mutual fund version
- move toward a stock-level cross-sectional project after the data pipeline is stable

## Status

This repository is still an active research project. The current version should be read as:

- a working V1 baseline
- an initial set of empirical results
- a starting point for future ETF or fund-level ML research
