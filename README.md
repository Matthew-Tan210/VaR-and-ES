# Portfolio-Management
Introduction to Risk Management
#In this repository, I experiemnt with ideas of VaR and ES in accordance to the Basel framework 

# Tail Risk in Bitcoin, the S&P 500 and Gold

A market-risk study of Bitcoin (BTC-USD), the S&P 500 (SPY) and gold (GLD) from January 2020 to December 2026, using Value at Risk (VaR), Expected Shortfall (ES), Kupiec backtesting and a portfolio grid search.

## Research questions

1. **RQ1:** Is a 2-week Student-t VaR better calibrated when it is built from **daily** returns or from **weekly** returns?
2. **RQ2:** Which mix of Bitcoin, the S&P 500 and gold reaches an **expected annual return of at least 15%** with the **lowest 2-week 97.5% Expected Shortfall**?

## Key findings

- **Returns have fat tails.** Normality is rejected for all six series (three assets, daily and weekly), so a Student-t distribution is used instead of a normal one.
- **The Student-t is more precise than historical simulation.** Its bootstrap confidence interval is narrower in 34 of 36 comparisons, including every VaR.
- **RQ1: daily data did not improve calibration.** Both routes passed the Kupiec test at every level for every asset, and breach counts differed by at most [3] out of about 150 forecasts. The simpler weekly route is used for the portfolio.
- **RQ2:** the lowest-tail-risk mixes reaching [15]% a year hold about **[X]% Bitcoin, [Y]% S&P 500 and [Z]% gold**, with a 2-week 97.5% ES of about **[ES]%**, compared with **[ES]%** for 100% S&P 500 and **[ES]%** for 100% Bitcoin.

![Return vs tail risk](figures/es_vs_return.png)

## Data

| | Weekly | Daily |
|---|---|---|
| Source | Yahoo Finance via `yfinance`, adjusted closes | Same |
| Period | January 2020 – December 2026 | Same |
| Observations | about 360 per asset | about 2,500 (BTC, trades every day), about 1,750 (SPY, GLD) |

**Why start in 2020:** it is when corporate and institutional buying of Bitcoin began, and the sample still covers the COVID crash and the 2022 bear market.

## Method

### 1. Distribution checks (`01_data_and_checks.ipynb`)
Shapiro-Wilk normality tests, excess kurtosis and skew for each series. All six reject normality; tails are fat (positive excess kurtosis) while skew is mild to moderate, which suits a symmetric fat-tailed Student-t.

### 2. Choosing the method (`02_var_es_methods.ipynb`)
Four methods at 95%, 97.5% and 99%:

| Method | Role |
|---|---|
| Historical simulation | Non-parametric benchmark |
| Bootstrap | Check on historical |
| Parametric Student-t | Main model (closed-form VaR and ES) |
| Monte Carlo Student-t | Check on the closed-form formula |

Bootstrap matched historical, and Monte Carlo matched the closed-form Student-t, to within a few percent at every level.

**1-week weekly VaR and ES (%, positive = loss):**

| Asset | Level | Historical VaR | Historical ES | Student-t VaR | Student-t ES |
|---|---|---|---|---|---|
| BTC | 95% | 11.45 | 17.51 | 11.94 | 18.61 |
| BTC | 99% | 22.16 | 26.11 | 21.91 | 31.44 |
| S&P 500 | 95% | 3.26 | 6.20 | 3.62 | 5.76 |
| S&P 500 | 99% | 8.77 | 11.06 | 6.80 | 9.89 |
| Gold | 95% | 3.49 | 5.22 | 3.60 | 5.24 |
| Gold | 99% | 5.48 | 8.67 | 6.14 | 8.12 |

Bootstrap confidence intervals (500 resamples) showed the Student-t is narrower in 34 of 36 cases. The two exceptions, BTC weekly ES at 97.5% and 99%, reflect historical ES being capped at the worst observed week, not genuine extra precision.

**Why three confidence levels:**
- **95%:** the most breaches to backtest and the least noisy estimate.
- **97.5% ES:** the headline risk measure, matching the Basel FRTB standard, which replaced 99% VaR with 97.5% ES.
- **99%:** the traditional regulatory VaR level; reported with caution, since only a handful of observations fall in the tail.

### 3. RQ1: daily vs weekly backtest (`03_rq1_kupiec_backtest.ipynb`)
- **Horizon:** 2 weeks, aligned with the 10-trading-day holding period in the Basel market-risk framework (the time assumed to close out or hedge positions in an orderly way under stress).
- **Rolling, out-of-sample:** each forecast uses only the previous year of data (52 weeks, or 252 / 365 days).
- **Non-overlapping** 2-week windows: about 150 forecasts per asset.
- Each route fits a Student-t and simulates 10,000 compounded 2-week returns: 2 weekly steps, or 10 daily steps (14 for BTC, which trades every day).
- **Kupiec proportion-of-failures test** at the 5% significance level (critical LR = 3.84).

| Asset | Level | Expected breaches | Weekly breaches | Daily breaches | Result |
|---|---|---|---|---|---|
| BTC | 95% | 7.7 | 12 | [ ] | [Both pass] |
| BTC | 97.5% | 3.9 | 7 | [ ] | [Both pass] |
| S&P 500 | 95% | 7.7 | 10 | [ ] | [Both pass] |
| S&P 500 | 97.5% | 3.8 | 4 | [ ] | [Both pass] |
| Gold | 95% | 7.7 | 9 | [ ] | [Both pass] |
| Gold | 97.5% | 3.8 | 3 | [ ] | [Both pass] |

### 4. RQ2: portfolio grid (`04_rq2_portfolio.ipynb`)
- Every long-only mix in 1% steps (5,151 mixes), rebalanced weekly.
- **Return:** realised compound annual growth, 2020–2026 (includes volatility drag).
- **Risk:** 2-week 97.5% ES from a Student-t fitted to each mix's weekly returns (the weekly route validated in RQ1).
- **Robustness:** the same grid at a 4-week horizon, and a stress test of the winning mix against its worst actual 2-week loss.

| Mix | BTC | S&P 500 | Gold | Annual return | 2-week 97.5% ES |
|---|---|---|---|---|---|
| Lowest-ES mix at ≥ [15]% | [ ] | [ ] | [ ] | [ ] | [ ] |
| 100% S&P 500 | 0% | 100% | 0% | [ ] | [ ] |
| 100% Bitcoin | 100% | 0% | 0% | [ ] | [ ] |
| 100% gold | 0% | 0% | 100% | [ ] | [ ] |

## Limitations

1. **In-sample returns.** 2020–2026 was an exceptional period for Bitcoin; future returns may be much lower.
2. **BTC tail risk is likely understated.** BTC breaches sat near the top of the Kupiec passing range at every level.
3. **Low test power.** About 150 forecasts give only about 1.5 expected breaches at 99%, and the Kupiec test checks how often breaches happen, not whether they cluster.
4. **Simplifying assumptions:** weekly rebalancing, no trading costs, long-only weights.
5. **Basel-aligned, not Basel-compliant.** The study borrows the 97.5% ES measure and 10-day horizon; it does not apply stressed-period calibration or varying liquidity horizons.

## How to run

```bash
pip install -r requirements.txt
```

Run the notebooks in order (01 → 04). Shared settings and functions are in `risk_utils.py`. Notebook 4 takes several minutes, since it simulates 10,000 paths for each of 5,151 mixes at two horizons.

---

*This is a personal research project, not investment advice.*
