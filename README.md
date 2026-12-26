# Risk-Management Exploration
Here, I experiment with ideas of VaR and ES in accordance with the Basel framework.

# Tail Risk in Bitcoin, the S&P 500 and Gold

A market-risk project using Value at Risk (VaR), Expected Shortfall (ES), Kupiec backtesting and a portfolio grid search to measure and manage the tail risk of Bitcoin, the S&P 500 and gold.

## About

This project began as an attempt to understand how much an investor could realistically lose holding Bitcoin, US equities and gold, and whether combining them reduces that risk. As a finance student who actively trades and invests, I found that knowing how much a portfolio could lose in a bad fortnight is more useful than knowing its average volatility, because it decides how much of each asset to hold and how much cash to keep in reserve.

The objectives are to investigate whether a fat-tailed Student-t model estimates tail risk better than historical simulation, whether daily data produces better-calibrated 2-week VaR forecasts than weekly data, and which mix of the three assets reaches a return target with the least tail risk, while examining the statistical limitations of each result.

### Research questions

1. **RQ1:** Is a 2-week Student-t VaR better calibrated when it is built from **daily** returns or from **weekly** returns?
2. **RQ2:** Which mix of Bitcoin, the S&P 500 and gold reaches an **expected annual return of at least 20%** with the **lowest 2-week 97.5% Expected Shortfall**?

## Methodology

### 1. Data Preparation

The dataset contains weekly and daily adjusted closing prices for Bitcoin (BTC-USD), the S&P 500 (SPY) and gold (GLD), downloaded from Yahoo Finance, from January 2020 to December 2026. Prices are converted to simple percentage returns, which include overnight and weekend gaps.

| | Weekly | Daily |
|---|---|---|
| Observations | about 360 per asset | about 2,500 (BTC, trades every day); about 1,750 (SPY, GLD) |

The sample starts in January 2020, when corporate and institutional buying of Bitcoin began, and covers the COVID crash and the 2022 bear market in both equities and crypto.

VaR and ES are reported as positive percentage losses.

### 2. Distribution Analysis

The Shapiro–Wilk test is applied to each of the six series (three assets, weekly and daily) to test for normality. Excess kurtosis measures tail thickness, and skewness measures asymmetry.

These diagnostics determine whether a normal distribution is appropriate, or whether a fat-tailed alternative is needed.

### 3. VaR and ES Estimation

Four methods are estimated at the 95%, 97.5% and 99% confidence levels:

| Method | Assumes a distribution? | Role |
|---|---|---|
| Historical simulation | No | Non-parametric benchmark |
| Bootstrap | No | Check on historical simulation |
| Parametric Student-t | Yes | Main model |
| Monte Carlo Student-t | Yes | Check on the closed-form formula |

For historical simulation, VaR is the empirical loss quantile and ES is the average loss beyond it:

$$\text{VaR}_\alpha = -\,Q_{1-\alpha}(r), \qquad \text{ES}_\alpha = -\,\mathbb{E}\left[\,r \mid r \le Q_{1-\alpha}(r)\,\right]$$

For the Student-t, the degrees of freedom $\nu$, location $\mu$ and scale $s$ are estimated by maximum likelihood. With $q = t_\nu^{-1}(1-\alpha)$:

$$\text{VaR}_\alpha = -(\mu + s\,q)$$

$$\text{ES}_\alpha = -\mu + s \cdot \frac{f_\nu(q)}{1-\alpha} \cdot \frac{\nu + q^2}{\nu - 1}$$

where $f_\nu$ is the standard Student-t density.

The three confidence levels each serve a purpose:

- **95%:** the most breaches to backtest against and the least noisy estimate; the main level for comparing methods.
- **97.5% ES:** the headline risk measure, matching the Basel Fundamental Review of the Trading Book (FRTB), which replaced 99% VaR with 97.5% ES.
- **99%:** the traditional regulatory VaR level; reported with caution, since only a handful of observations fall in the tail.

### 4. Precision: Bootstrap Confidence Intervals

Each series is resampled with replacement 500 times. Historical and Student-t VaR and ES are recomputed on every resample, and the middle 95% of the results forms each confidence interval. A narrower interval indicates a more precise estimator.

### 5. RQ1: Daily vs Weekly Backtest

A 2-week horizon is used, aligned with the 10-trading-day holding period in the Basel market-risk framework: the time assumed to close out or hedge positions in an orderly way under stressed conditions. It also leaves about 150 non-overlapping forecasts for backtesting, against about 75 at a 1-month horizon.

At each forecast date, using only the previous year of data:

1. Each route fits a Student-t and simulates 10,000 compounded 2-week returns: **2 weekly steps**, or **10 daily steps** (14 for Bitcoin, which trades every day).
2. Both routes are compared against the same realised 2-week return.
3. A **breach** is recorded when the realised loss exceeds the forecast VaR.

Forecast windows are non-overlapping, and the first year of data is reserved for the initial estimation, so every forecast is out of sample.

Calibration is assessed using the **Kupiec proportion-of-failures test**, with $x$ breaches in $n$ forecasts and promised breach rate $p = 1 - \alpha$:

$$LR_{POF} = 2\ln\left[\left(1-\tfrac{x}{n}\right)^{n-x}\left(\tfrac{x}{n}\right)^{x}\right] - 2\ln\left[(1-p)^{n-x}\,p^{x}\right] \sim \chi^2_1$$

The test is conducted at the 5% significance level (critical value 3.84). The 95% level decides between routes, 97.5% supports the decision and 99% is descriptive only.

### 6. RQ2: Portfolio Grid Search

Following RQ1, portfolio risk is measured with the **daily route**. Bitcoin trades every day while SPY and GLD trade on weekdays only, so prices are lined up on the days all three trade before returns are taken. Bitcoin's weekend moves therefore fall into Monday's return, and 2 weeks is 10 trading days for every asset.

Every long-only mix of the three assets in 1% steps is evaluated (5,151 mixes), with daily rebalancing:

- **Return:** the realised compound annual growth rate over 2020–2026, which includes volatility drag.
- **Risk:** the 2-week 97.5% ES from a Student-t fitted to the mix's daily returns, simulating 10,000 compounded 10-day returns.

Correlation between the assets is captured directly, because each mix's returns are built day by day from the real data. Mixes reaching the return target are ranked by ES.

### 7. Robustness Checks

- **Horizon sensitivity:** the grid is repeated with a 4-week (20-trading-day) horizon to check whether the best mixes change.
- **Stress test:** the winning mix's worst realised 10-day loss, across every 10-day window in the sample, is compared with its modelled ES.
- **Crisis correlation:** correlations are compared between all days and the S&P 500's worst 10% of days.

## Model Selection and Results

### Distribution Analysis

| Series | Shapiro–Wilk p | Excess kurtosis | Skew |
|---|---|---|---|
| Bitcoin weekly | < 0.0001 | 1.91 | −0.06 |
| S&P 500 weekly | < 0.0001 | 5.36 | −0.53 |
| Gold weekly | < 0.0001 | 2.02 | −0.22 |
| Bitcoin daily | < 0.0001 | 11.44 | −0.47 |
| S&P 500 daily | < 0.0001 | 12.97 | −0.26 |
| Gold daily | < 0.0001 | 5.52 | −0.61 |

Normality was rejected for all six series. Every series showed positive excess kurtosis, much larger for daily data, while skewness was mild to moderate (no series above 1 in absolute value). A symmetric, fat-tailed Student-t was therefore preferred to a normal distribution, which would understate tail risk.

### Method Selection

Bootstrap estimates matched historical simulation, and Monte Carlo Student-t estimates matched the closed-form Student-t, to within a few percent at every level.

**1-week VaR and ES from weekly returns (%)**

| Asset | Level | Historical VaR | Historical ES | Student-t VaR | Student-t ES |
|---|---|---|---|---|---|
| Bitcoin | 95% | 11.45 | 17.51 | 11.94 | 18.61 |
| Bitcoin | 99% | 22.16 | 26.11 | 21.91 | 31.44 |
| S&P 500 | 95% | 3.26 | 6.20 | 3.62 | 5.76 |
| S&P 500 | 99% | 8.77 | 11.06 | 6.80 | 9.89 |
| Gold | 95% | 3.49 | 5.22 | 3.60 | 5.24 |
| Gold | 99% | 5.48 | 8.67 | 6.14 | 8.12 |

The Student-t confidence interval was narrower in **34 of 36** comparisons, including every VaR at every level. The two exceptions, Bitcoin weekly ES at 97.5% and 99%, reflect historical ES being capped at the worst observed week rather than genuine extra precision.

The Student-t was selected for all subsequent analysis, with historical simulation retained as a benchmark.

### RQ1: Kupiec Backtest Results

| Asset | Level | Expected breaches | Weekly breaches | Daily breaches | Result |
|---|---|---|---|---|---|
| Bitcoin | 95% | 7.7 | 12 (p = 0.14) | 7 (p = 0.79) | Both pass |
| Bitcoin | 97.5% | 3.9 | 7 (p = 0.14) | 4 (p = 0.94) | Both pass |
| Bitcoin | 99% | 1.5 | 4 (p = 0.10) | 1 (p = 0.64) | Both pass |
| S&P 500 | 95% | 7.7 | 10 (p = 0.42) | 10 (p = 0.42) | Both pass |
| S&P 500 | 97.5% | 3.9 | 5 (p = 0.57) | 4 (p = 0.94) | Both pass |
| S&P 500 | 99% | 1.5 | 2 (p = 0.72) | 3 (p = 0.30) | Both pass |
| Gold | 95% | 7.7 | 9 (p = 0.64) | 7 (p = 0.79) | Both pass |
| Gold | 97.5% | 3.9 | 3 (p = 0.65) | 2 (p = 0.29) | Both pass |
| Gold | 99% | 1.5 | 2 (p = 0.72) | 1 (p = 0.64) | Both pass |

Each asset has 154 non-overlapping 2-week forecasts.

Both routes passed the Kupiec test at every confidence level for every asset, but the **daily route was better calibrated**:

- **Bitcoin:** daily breaches (7, 4 and 1) almost exactly matched the expected 7.7, 3.9 and 1.5. Weekly breaches (12, 7 and 4) sat near the top of the passing range at every level, meaning the weekly route understated Bitcoin's tail risk. Fifty-two weekly observations per window are too few to capture Bitcoin's fat tails; a year of daily data can.
- **Gold:** the daily route was closer at the deciding 95% level (7 vs 9 breaches).
- **S&P 500:** the two routes tied at 95% (10 breaches each).

The daily route was therefore selected for the portfolio analysis.

### RQ2: Portfolio Results

| Portfolio | Bitcoin | S&P 500 | Gold | Annual return | 2-week 97.5% ES |
|---|---|---|---|---|---|
| Lowest-ES mix at ≥ 20% | 21% | 24% | 55% | 20.18% | 8.24% |
| 100% S&P 500 | 0% | 100% | 0% | 13.41% | 10.33% |
| 100% gold | 0% | 0% | 100% | 12.74% | 8.76% |
| 100% Bitcoin | 100% | 0% | 0% | 29.64% | 31.79% |

Data: 1,742 aligned trading days, January 2020 to December 2026 (6.92 years). Of the 5,151 mixes tested, 3,218 reached the 20% target.

The ten lowest-ES mixes all hold **20–21% Bitcoin**, with the rest split between the S&P 500 (22–41%) and gold (39–57%), and their ES spans only 0.10 percentage points (8.24% to 8.34%). Differences this small are within simulation noise, so the result is best read as a region rather than one exact mix:

- **The return target sets the Bitcoin weight.** Bitcoin is the only asset returning above 20% a year, so the lowest-risk mixes hold just enough of it to reach the target, and no more.
- **The S&P 500 / gold split barely matters** for tail risk within that region, as long as gold makes up roughly 40–55%.

Compared with holding the S&P 500 alone, the lowest-ES mix earned **6.8 percentage points more per year** (20.2% vs 13.4%) with **20% lower** 2-week 97.5% ES (8.24% vs 10.33%). Its modelled tail risk was also **lower than gold alone** (8.76%), despite returning 7.4 percentage points more per year: diversification more than offset adding Bitcoin.

![Return vs Tail Risk](figures/es_vs_return.png)

### Robustness

**4-week horizon: the result holds.** At a 20-trading-day horizon, the ten lowest-ES mixes again all hold 20–21% Bitcoin, with gold at 38–55%. The best 4-week mix was 20% Bitcoin, 39% S&P 500 and 41% gold (4-week ES 10.61%), and the 2-week winner remained in the 4-week top ten (10.89%).

**Stress test: the model understates crash risk.** The winning mix's worst realised 2-week loss was **18.33%**, starting 5 March 2020 during the COVID crash, more than twice its modelled 2-week 97.5% ES of 8.24%. A Student-t fitted to the whole 2020–2026 sample is dominated by ordinary periods, so it does not capture a crash of that size. This is the gap Basel's stressed-period calibration is designed to close.

**Crisis correlation: Bitcoin diversifies less when it matters most.**

| Pair | All days | S&P 500's worst 10% of days |
|---|---|---|
| Bitcoin – S&P 500 | 0.39 | 0.43 |
| Bitcoin – gold | 0.15 | 0.26 |
| S&P 500 – gold | 0.17 | 0.11 |

Bitcoin's correlation with both other assets rose on the S&P 500's worst days, while gold's correlation with the S&P 500 fell. Gold, not Bitcoin, provided the diversification in sell-offs, which explains its large weight in the lowest-ES mixes.

## Project Structure

```
btc-sp500-gold-risk/
├── figures/
│   └── es_vs_return.png
├── results/
│   ├── var_es_methods.csv
│   ├── confidence_intervals.csv
│   ├── kupiec.csv
│   ├── grid_2week.csv
│   └── grid_4week.csv
├── risk_utils.py
├── 01_data_and_checks.ipynb
├── 02_var_es_methods.ipynb
├── 03_rq1_kupiec_backtest.ipynb
├── 04_rq2_portfolio.ipynb
├── requirements.txt
└── README.md
```

### Source Module

| Function in `risk_utils.py` | Description |
|---|---|
| `load_data` | Downloads weekly and daily returns for each asset separately, with dates as the index |
| `load_aligned_daily` | Daily returns for all three assets on the days all three trade (used for the portfolio) |
| `var_es_from_sample` | VaR and ES read directly from a set of returns (historical, bootstrap, Monte Carlo) |
| `t_var_es` | Closed-form VaR and ES from a fitted Student-t |
| `t_multi_period` | Fits a Student-t and simulates compounded multi-period returns |

### Notebooks

| Notebook | Description |
|---|---|
| `01_data_and_checks.ipynb` | Summary statistics, normality tests, kurtosis and skewness |
| `02_var_es_methods.ipynb` | Four VaR and ES methods, consistency checks and bootstrap confidence intervals |
| `03_rq1_kupiec_backtest.ipynb` | Rolling out-of-sample 2-week backtest of the daily and weekly routes |
| `04_rq2_portfolio.ipynb` | Portfolio grid search, return vs ES chart, correlation and robustness checks |

## Running the Project

Clone the repository and navigate to its root directory.

Install the required dependencies:

```bash
python3 -m pip install -r requirements.txt
```

Run the notebooks in order, from `01` to `04`, in Jupyter or VS Code. Shared settings (dates, confidence levels, random seed) are in `risk_utils.py`.

Notebook 4 takes 15–25 minutes, since it simulates 10,000 paths for each of 5,151 mixes at two horizons. Charts are saved to `figures/` and tables to `results/`.

## Limitations

Several limitations should be considered when interpreting the results.

**1. In-sample returns**

Annual returns are measured over 2020–2026, an exceptional period for Bitcoin. Future returns may be considerably lower, which would require a different mix to reach the same target.

**2. Crash risk understated in the portfolio model**

The portfolio grid fits one Student-t to each mix's 2020–2026 daily returns, so it describes average tail risk over the period. The stress test showed the winning mix's worst real fortnight (18.33%, COVID crash) was more than twice its modelled ES (8.24%), so the ES figures should be read as typical-conditions tail risk, not worst-case losses.

**3. Low backtest power**

About 150 forecasts give only about 1.5 expected breaches at 99%, so the test can only reject a model that is badly miscalibrated.

**4. Breach clustering not tested**

The Kupiec test checks how often breaches occur, not whether they cluster in periods of stress. Several breaches in one crash would still pass.

**5. Constant volatility within each backtest window**

Each backtest forecast fits one distribution to the previous year of data, so the model reacts slowly when volatility rises suddenly.

**6. Simplifying assumptions**

The portfolio analysis assumes daily rebalancing, no trading costs and long-only weights.

**7. Basel-aligned, not Basel-compliant**

The project borrows the 97.5% ES measure and 10-day horizon from the Basel framework, but not its stressed-period calibration or varying liquidity horizons.

## Potential Extensions

Future developments could include:

- Applying the Christoffersen test to check whether breaches cluster.
- Using GARCH or EWMA volatility so forecasts adapt faster to changing market conditions, particularly for Bitcoin.
- Calibrating ES to a stressed period, as required under the FRTB.
- Selecting portfolio weights on 2020–2023 and testing them on 2024–2026, to evaluate the allocation out of sample.
- Comparing the daily and weekly routes using quantile (pinball) loss, which uses every forecast rather than only breaches.
- Modelling tail dependence between assets with copulas.
- Adding transaction costs and less frequent rebalancing.

## Technologies

- Python
- pandas and NumPy
- SciPy
- Matplotlib
- yfinance

---

*This is a personal research project, not investment advice.*
