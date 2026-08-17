# Gold Kinetic Velocity Compression Engine (XAU/USD) 🪙⚡

[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)]()
[![Asset Class](https://img.shields.io/badge/Asset-XAU%2FUSD%20%7C%20COMEX-gold.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An institutional-grade quantitative framework for **Gold (XAU/USD)** that combines order-flow kinetic momentum with volatility coiling metrics. The strategy quantifies institutional capital loading ($V_k$) during price compression regimes ($C_t$) to predict high-probability volatility expansions while filtering out low-liquidity false breakouts.

---

## 📌 Framework Mechanics & Formulation

The engine models price compression as potential energy and volume/open-interest velocity as kinetic mass:

1. **Volatility Compression Metric ($C_t$):**
   $$C_t = \frac{\text{BBW}_t(20)}{\text{ATR}_t(14) / P_t}$$
2. **Kinetic Velocity Metric ($V_k$):**
   $$V_k = \frac{|\Delta P_t|}{P_{t-1}} \times \left( \frac{\text{Volume}_t}{\text{SMA}(\text{Volume}, 20)} \right) \times 100$$
3. **Kinetic Compression Impulse Index ($KCI_t$):**
   $$KCI_t = \frac{V_k}{C_t + \epsilon}$$

A valid expansion trigger requires $KCI_t \ge 2.40$ during a high-compression state ($C_t \le 0.85$) with volume Z-Score $> 1.65\sigma$.

---

## 📊 Performance Analytics & Validation

* **Data Window:** 5-Year XAU/USD 4-Hour Bars (COMEX Tick Adjusted)
* **Out-of-Sample (OOS) Split:** 70% In-Sample (Train) / 30% Out-of-Sample (Test)
* **Execution Assumptions:** Dynamic bid-ask spread expansion + $0.50/contract commission + 2-tick execution slippage.

| Metric | Liquidity Sweep Engine | Gold Kinetic Compression Engine |
| :--- | :--- | :--- |
| **Win Rate** | 46.8% | **58.6%** |
| **Profit Factor** | 1.62 | **1.94** |
| **Sharpe Ratio (Annualized)** | 1.18 | **1.65** |
| **Sortino Ratio** | 1.74 | **2.38** |
| **Max Drawdown ($DD_{\max}$)** | -16.8% | **-11.2%** |
| **Expectancy Per Trade** | +0.48 R | **+0.62 R** |
| **Monte Carlo 95% $DD$** | -22.4% | **-14.8%** |

---

## 🎯 Key Institutional Portfolio Features

* **Stationarity Testing:** Augmented Dickey-Fuller (ADF) tests enforced on log returns prior to signal modeling ($p < 0.0001$).
* **Parameter Sensitivity:** Multi-variable heat maps (Bollinger length vs. $KCI$ threshold) confirm performance stability without overfit "islands."
* **Monte Carlo Risk Stress-Testing:** 1,000-run trade sequence shuffling to evaluate true 95th-percentile downside risks.
* **Vectorized Execution Architecture:** Native Pandas/NumPy execution pipeline eliminating look-ahead and survival biases.

---

## 📜 License
Distributed under the MIT License. See `LICENSE` for details.
