# Financial Time Series Analysis: AR(2) and ARMA(p,q) on Brazilian Stocks (B3)

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![statsmodels](https://img.shields.io/badge/statsmodels-0.14-green.svg)](https://www.statsmodels.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

This project applies **AR(2)** and **ARMA(p,q)** models to daily stock returns from the Brazilian stock exchange (B3), using **PETR4** (Petrobras) and **VALE3** (Vale) as case studies.

The theoretical foundation comes from applied physics and econometrics: autoregressive models describe how the present value of a series depends on its past values — the same principle used in physical signal processing and geophysical time series analysis.

> **Background:** The AR(2) and ARMA(p,q) models were originally implemented in **C** during an applied physics course on linear time series simulation. This project translates that rigorous mathematical foundation into Python, applied to real financial data.

---

## Objectives

1. **Regime Classification** — identify which ARMA(p,q) model best describes each asset's return dynamics
2. **Forecasting** — predict returns for the next 10 trading days with 95% confidence intervals
3. **Validation** — evaluate model performance via walk-forward validation (no data leakage)
4. **Business Communication** — translate technical results into actionable insights for non-technical stakeholders

---

## Assets and Data

| Asset | Company | Sector | Period |
|-------|---------|--------|--------|
| PETR4.SA | Petrobras PN | Energy | 2020-01-02 → 2024-12-30 |
| VALE3.SA | Vale ON | Mining / Commodities | 2020-01-02 → 2024-12-30 |

- **Source:** Yahoo Finance via `yfinance`
- **Observations:** 1,243 daily log-returns per asset
- **Target variable:** Log-return `r_t = ln(P_t / P_{t-1})`

### Return Statistics (daily, %)

| Statistic | PETR4 | VALE3 |
|-----------|-------|-------|
| Mean | 0.1050% | 0.0378% |
| Std Dev | 2.8822% | 2.3485% |
| Min | -35.24% | -16.49% |
| Max | — | — |

---

## Methodology

### 1. Stationarity Test (ADF)

ARMA models require **stationary** series. The **Augmented Dickey-Fuller** test confirms:

| Series | ADF Statistic | p-value | Result |
|--------|--------------|---------|--------|
| PETR4 price | 0.3719 | 0.9804 | ❌ Non-stationary |
| VALE3 price | -2.1336 | 0.2312 | ❌ Non-stationary |
| PETR4 log-return | -10.7733 | 0.0000 | ✅ Stationary |
| VALE3 log-return | -13.8578 | 0.0000 | ✅ Stationary |

Raw prices fail the stationarity test; log-returns pass. This confirms the log transformation is appropriate.

---

### 2. Prices and Returns

![Prices and Returns](images/figure_01.png)

*PETR4 and VALE3: closing prices (top) and daily log-returns (bottom). Prices show clear upward trends while returns fluctuate around zero.*

---

### 3. ACF and PACF Analysis

![ACF and PACF](images/figure_02.png)

*Autocorrelation (ACF) and Partial Autocorrelation (PACF) functions for both assets. These plots guide the identification of AR order (p) from PACF and MA order (q) from ACF.*

---

### 4. Model Selection — AIC Criterion

All ARMA(p,q) combinations with p,q ∈ {0,1,2} were tested. Best model selected by lowest AIC:

**PETR4 — Full AIC ranking:**

| Model | AIC | BIC |
|-------|-----|-----|
| **ARMA(1,2)** | **-5295.64** | **-5270.01** |
| ARMA(2,1) | -5294.29 | -5268.67 |
| ARMA(2,2) | -5291.94 | -5261.18 |
| ARMA(1,0) | -5290.22 | -5274.85 |
| ARMA(0,1) | -5289.90 | -5274.53 |

✅ **Best model: ARMA(1,2)**

**VALE3 — Full AIC ranking:**

| Model | AIC | BIC |
|-------|-----|-----|
| **ARMA(0,1)** | **-5803.41** | **-5788.03** |
| ARMA(1,0) | -5803.33 | -5787.95 |
| ARMA(2,0) | -5801.44 | -5780.94 |
| ARMA(1,1) | -5801.41 | -5780.91 |
| ARMA(0,2) | -5801.39 | -5780.89 |

✅ **Best model: ARMA(0,1)**

The different optimal models reflect distinct market dynamics: PETR4 (energy sector) shows more complex autocorrelation structure, while VALE3 (mining/commodities) is better described by a simple MA(1) process driven by international commodity shocks.

---

### 5. Residual Diagnostics

**PETR4 — ARMA(1,2):**

![PETR4 Diagnostics](images/figure_03.png)

- Ljung-Box p-value: **0.0000** → some residual autocorrelation detected
- AIC: -5295.64 | BIC: -5270.01

**VALE3 — ARMA(0,1):**

![VALE3 Diagnostics](images/figure_04.png)

- Ljung-Box p-value: **0.0505** → residuals are white noise ✅
- AIC: -5803.41 | BIC: -5788.03

> **Note:** The residual autocorrelation in PETR4 suggests that volatility clustering (heteroskedasticity) is present — a natural motivation to extend the model to ARMA-GARCH.

---

### 6. Forecast — Next 10 Trading Days

**PETR4 — ARMA(1,2):**

![PETR4 Forecast](images/figure_05.png)

| Date | Return (%) | IC Lower (%) | IC Upper (%) | Estimated Price (R$) |
|------|-----------|-------------|-------------|---------------------|
| 2024-12-31 | -0.0700 | -5.6812 | 5.5412 | 32.05 |
| 2025-01-01 | 0.1243 | -5.5039 | 5.7525 | 32.09 |
| 2025-01-02 | 0.1204 | -5.5149 | 5.7557 | 32.13 |
| 2025-01-03 | 0.1173 | -5.5226 | 5.7571 | 32.16 |
| 2025-01-06 | 0.1147 | -5.5281 | 5.7575 | 32.20 |

**VALE3 — ARMA(0,1):**

![VALE3 Forecast](images/figure_06.png)

| Date | Return (%) | IC Lower (%) | IC Upper (%) | Estimated Price (R$) |
|------|-----------|-------------|-------------|---------------------|
| 2024-12-31 | 0.0760 | -4.5069 | 4.6589 | 48.23 |
| 2025-01-01 | 0.0375 | -4.5636 | 4.6387 | 48.25 |
| 2025-01-02 | 0.0375 | -4.5636 | 4.6387 | 48.27 |

---

### 7. Walk-Forward Validation

Model performance evaluated on the **last 60 trading days** without data leakage:

![PETR4 Walk-Forward](images/figure_07.png)
![VALE3 Walk-Forward](images/figure_08.png)

| Asset | Model | RMSE | MAE | Direction Accuracy |
|-------|-------|------|-----|-------------------|
| PETR4 | ARMA(1,2) | 1.1584% | 0.9049% | **51.7%** |
| VALE3 | ARMA(0,1) | 1.7118% | 1.2905% | 46.7% |

---

## Executive Summary

```
===========================================================
  EXECUTIVE REPORT — B3 TIME SERIES ANALYSIS
===========================================================
  PETR4: Best model = ARMA(1,2) | Direction accuracy = 51.7%
  VALE3: Best model = ARMA(0,1) | Direction accuracy = 46.7%

  BUSINESS INTERPRETATION:
  - ARMA models capture short-term temporal structure of returns
  - 95% CI quantifies forecast uncertainty for risk management
  - Direction accuracy > 50% is actionable for long/short strategies
  - Natural next step: GARCH for volatility modeling
===========================================================
```

**Key insight:** The two assets exhibit fundamentally different return dynamics. PETR4 requires a more complex ARMA(1,2) model, suggesting stronger autocorrelation from domestic market factors. VALE3 is best described by MA(1), consistent with a commodity-driven asset reacting primarily to international price shocks.

---

## Known Limitations & Future Work

This project intentionally focuses on the ARMA family to demonstrate the full modeling pipeline. The following limitations are acknowledged and represent natural next steps:

### Current Limitations

| Issue | Description | Impact |
|-------|-------------|--------|
| **PETR4 residual autocorrelation** | Ljung-Box p=0.0000 — ARMA(1,2) does not fully capture PETR4 dynamics | Confidence intervals may be underestimated |
| **VALE3 direction accuracy 46.7%** | Marginally below 50% over 60 days | Limited actionability for directional trading |
| **No baseline comparison** | Naive forecast (historical mean) not included | Cannot quantify how much ARMA actually adds |
| **No transaction cost analysis** | 51.7% accuracy for PETR4 may not be profitable after fees | Results may not translate to real trading |
| **Extreme outliers not treated** | PETR4 had a minimum daily return of -35.24% (COVID crash) | Outliers inflate RMSE and distort model fit |
| **No statistical significance test** | Direction accuracy not tested against H0: 50% | Cannot confirm results are not due to chance |

### Planned Improvements

**Short term:**
- [ ] Add naive baseline (historical mean forecast) for fair comparison
- [ ] Statistical significance test for direction accuracy (binomial test)
- [ ] Fix date index frequency to eliminate `ValueWarning` during forecast
- [ ] Winsorize extreme returns before model fitting

**Medium term:**
- [ ] **GARCH(1,1)** on PETR4 residuals to model volatility clustering
- [ ] **ARMAX** — add exogenous variables (Brent oil price, USD/BRL) for PETR4
- [ ] Extend walk-forward window to 252 days (1 full trading year)
- [ ] Transaction cost simulation to evaluate real profitability

**Long term:**
- [ ] **Markov Switching ARMA** to capture bull/bear market regimes
- [ ] **Production pipeline** with MLflow tracking, monthly retraining, and REST API
- [ ] Expand to full B3 universe with sector-level analysis

> Acknowledging model limitations is not a weakness — it demonstrates analytical maturity and production readiness. A model deployed without documented failure modes is far more dangerous than one with known limitations.

---

## Theoretical Background

### From Physics to Finance

The AR(2) and ARMA(p,q) models are rooted in the theory of **linear difference equations**:

```
X_t = φ₁X_{t-1} + φ₂X_{t-2} + θ₁ε_{t-1} + εt
```

The stability of an AR(2) process is determined by the **Yule-Walker determinant**, which divides the φ₁-φ₂ plane into 4 regions:

| Field | Root Characteristics | Behavior |
|-------|---------------------|----------|
| 1 | Real roots, modulus < 1 | Monotonic exponential decay |
| 2 | Complex conjugate roots | Damped oscillations (business cycles) |
| 3 | Real negative roots | Sign-alternating decay |
| 4 | Complex, high frequency | Fast damped oscillations |

This classification was originally implemented in **C** using the spectral density function and autocorrelation equations, and forms the theoretical foundation for the model selection performed here.

---

## Project Structure

```
arma_b3_portfolio/
├── README.md
├── arma_b3_portfolio.ipynb    ← Main notebook (executed with outputs)
├── arma_b3_portfolio.html     ← Rendered version (open in browser)
├── requirements.txt
├── .gitignore
└── images/
    ├── figure_01.png          ← Prices and returns
    ├── figure_02.png          ← ACF and PACF
    ├── figure_03.png          ← PETR4 residual diagnostics
    ├── figure_04.png          ← VALE3 residual diagnostics
    ├── figure_05.png          ← PETR4 forecast
    ├── figure_06.png          ← VALE3 forecast
    ├── figure_07.png          ← PETR4 walk-forward
    └── figure_08.png          ← VALE3 walk-forward
```

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/arma_b3_portfolio.git
cd arma_b3_portfolio

# 2. Create environment
conda create -n arma_b3 python=3.11
conda activate arma_b3

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the notebook
jupyter notebook arma_b3_portfolio.ipynb
```

---

## Dependencies

```
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
statsmodels>=0.14
scikit-learn>=1.3
yfinance>=0.2
nbformat>=5.9
scipy>=1.11
```

---

## References

- Hamilton, J.D. (1994). *Time Series Analysis*. Princeton University Press.
- Box, G.E.P. & Jenkins, G.M. (1976). *Time Series Analysis: Forecasting and Control*. Holden-Day.
- Brockwell, P.J. & Davis, R.A. (2002). *Introduction to Time Series and Forecasting*. Springer.
- Akaike, H. (1974). A new look at the statistical model identification. *IEEE Transactions on Automatic Control*, 19(6), 716–723.

---

## Author

Built as part of a Data Science portfolio — demonstrating the connection between rigorous physical modeling (AR/ARMA implemented in C during applied physics coursework) and practical financial data science using Python.
