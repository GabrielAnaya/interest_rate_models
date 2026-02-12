
# 📈 Interest Rate Models

> A progressive Python library of interest rate models  (from simple compounding to the LIBOR Market Model) with full mathematical derivations, calibration to real market data, and interactive Jupyter notebooks.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen)]()

---

## 🧭 Overview

This repository is a structured, self-contained reference library for **interest rate modelling in quantitative finance**. Each model is implemented as a clean Python module, paired with a Jupyter notebook that covers:

- 📐 **Mathematical derivations** — SDEs, closed-form solutions, and key formulas
- 💻 **Production-quality Python code** — modular, typed, and documented
- 📊 **Visualisations** — yield curves, simulated rate paths, volatility surfaces
- 🏦 **Real market data examples** — calibration to observable rates and bond prices

The models are organised from simplest to most complex, making this repository suitable both as a **learning resource** and as a **reference implementation** for practitioners.

---

## 📚 Model Index

### Tier 1 — Deterministic / Foundational
| # | Model | Key Concept | Notebook |
|---|-------|-------------|---------|
| 1 | Simple & Compound Interest | $P(1 + rt)$ and $P\left(1 + \frac{r}{n}\right)^{nt}$ | [`01_simple_compound.ipynb`](notebooks/01_simple_compound.ipynb) |
| 2 | Continuous Compounding | $Pe^{rt}$ | [`01_simple_compound.ipynb`](notebooks/01_simple_compound.ipynb) |
| 3 | Discount Factors & Present Value | $D(t) = e^{-rt}$, NPV of cash flows | [`01_simple_compound.ipynb`](notebooks/01_simple_compound.ipynb) |

### Tier 2 — Yield Curve Models
| # | Model | Key Concept | Notebook |
|---|-------|-------------|---------|
| 4 | Nelson-Siegel | Parametric curve: level, slope, curvature | [`02_yield_curves.ipynb`](notebooks/02_yield_curves.ipynb) |
| 5 | Nelson-Siegel-Svensson | Extended NS with second hump term | [`02_yield_curves.ipynb`](notebooks/02_yield_curves.ipynb) |

### Tier 3 — Short-Rate Models *(coming soon)*
| # | Model | Key Concept |
|---|-------|-------------|
| 6 | Vasicek | Mean-reverting Gaussian; analytical bond prices |
| 7 | Cox-Ingersoll-Ross (CIR) | Square-root diffusion; non-negative rates |
| 8 | Ho-Lee | First arbitrage-free model; time-dependent drift |

### Tier 4 — Arbitrage-Free Models *(coming soon)*
| # | Model | Key Concept |
|---|-------|-------------|
| 9 | Hull-White (1-factor) | Generalised Vasicek; fits term structure exactly |
| 10 | Hull-White (2-factor) | Two stochastic factors; richer dynamics |
| 11 | Black-Karasinski | Log-normal short rate; ensures positive rates |

### Tier 5 — Market Models *(coming soon)*
| # | Model | Key Concept |
|---|-------|-------------|
| 12 | LIBOR Market Model (LMM/BGM) | Forward rates directly; industry cap/swaption standard |
| 13 | Swap Market Model | Swap rates modelled directly |
| 14 | SABR | Stochastic volatility; smile calibration |

---

## 🗂️ Repository Structure

```
interest-rate-models/
│
├── README.md                        ← You are here
├── requirements.txt                 ← Python dependencies
│
├── models/                          ← Core Python modules
│   ├── __init__.py
│   ├── deterministic.py             ← Tier 1: compounding, discounting, NPV
│   ├── yield_curve.py               ← Tier 2: Nelson-Siegel, NSS calibration
│   ├── short_rate.py                ← Tier 3: Vasicek, CIR, Ho-Lee
│   ├── hull_white.py                ← Tier 4: Hull-White 1F & 2F
│   └── market_models.py             ← Tier 5: LMM, SABR
│
├── notebooks/                       ← Interactive Jupyter notebooks
│   ├── 01_simple_compound.ipynb     ← Tier 1 walkthrough
│   ├── 02_yield_curves.ipynb        ← Tier 2 with real market calibration
│   ├── 03_short_rate_models.ipynb   ← Tier 3 Monte Carlo simulations
│   ├── 04_hull_white.ipynb          ← Tier 4 calibration & pricing
│   └── 05_market_models.ipynb       ← Tier 5 smile modelling
│
├── tests/                           ← Unit tests
│   ├── test_deterministic.py
│   ├── test_yield_curve.py
│   ├── test_short_rate.py
│   └── test_hull_white.py
│
└── plots/                           ← Saved figures used in notebooks & README
```

---

## ⚙️ Installation

### Prerequisites
- Python 3.10 or higher
- Git

### Clone and Set Up

```bash
# 1. Clone the repository
git clone git@github.com:yourusername/interest-rate-models.git
cd interest-rate-models

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Mac/Linux
.venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt
```

### Launch Jupyter

```bash
jupyter notebook
# or, inside VS Code: open any .ipynb file directly
```

---

## 🧮 Mathematical Foundations

### Tier 1 — Compounding & Discounting

The three core compounding conventions and their relationship:

| Convention | Formula | Limit |
|---|---|---|
| Simple | $V(t) = P(1 + rt)$ | Linear growth |
| Compound ($n$ periods/year) | $V(t) = P\left(1 + \frac{r}{n}\right)^{nt}$ | Approaches $Pe^{rt}$ as $n \to \infty$ |
| Continuous | $V(t) = Pe^{rt}$ | Upper bound for all compounding |

The **discount factor** $D(t)$ maps a future cash flow back to present value:

$$D(t) = e^{-rt} \quad \text{(continuous)} \qquad D(t) = \frac{1}{(1+r)^t} \quad \text{(annual)}$$

The **Net Present Value** of a stream of cash flows $\{C_i\}$ at times $\{t_i\}$:

$$NPV = \sum_{i=1}^{n} C_i \cdot D(t_i)$$

---

### Tier 2 — Nelson-Siegel Model

The **Nelson-Siegel (1987)** model fits the zero-coupon yield curve $r(\tau)$ as a function of maturity $\tau$ using four parameters $(\beta_0, \beta_1, \beta_2, \lambda)$:

$$r(\tau) = \beta_0 + \beta_1 \frac{1 - e^{-\tau/\lambda}}{\tau/\lambda} + \beta_2 \left(\frac{1 - e^{-\tau/\lambda}}{\tau/\lambda} - e^{-\tau/\lambda}\right)$$

**Parameter interpretation:**
- $\beta_0$ — long-run level (the yield as $\tau \to \infty$)
- $\beta_1$ — slope (difference between short and long end)
- $\beta_2$ — curvature (hump shape in the middle)
- $\lambda$ — decay factor (controls where the hump appears)

The **Nelson-Siegel-Svensson (1994)** extension adds a second hump term with parameters $(\beta_3, \lambda_2)$:

$$r(\tau) = \beta_0 + \beta_1 \frac{1 - e^{-\tau/\lambda_1}}{\tau/\lambda_1} + \beta_2 \left(\frac{1 - e^{-\tau/\lambda_1}}{\tau/\lambda_1} - e^{-\tau/\lambda_1}\right) + \beta_3 \left(\frac{1 - e^{-\tau/\lambda_2}}{\tau/\lambda_2} - e^{-\tau/\lambda_2}\right)$$

---

## 🚀 Quick Start Example

```python
from models.deterministic import compound_interest, present_value, npv
from models.yield_curve import NelsonSiegel

# --- Tier 1: Compounding ---
# Value of $10,000 invested at 5% for 10 years, compounded monthly
fv = compound_interest(principal=10_000, rate=0.05, n=12, t=10)
print(f"Future Value: ${fv:,.2f}")   # $16,470.09

# Present value of $50,000 received in 15 years at 4% continuous rate
pv = present_value(future_value=50_000, rate=0.04, t=15, continuous=True)
print(f"Present Value: ${pv:,.2f}")  # $27,440.58

# NPV of a bond: $5 coupon annually for 5 years + $100 face at maturity
cash_flows = [5, 5, 5, 5, 105]
times      = [1, 2, 3, 4, 5]
bond_npv   = npv(cash_flows=cash_flows, times=times, rate=0.04)
print(f"Bond Price (NPV): ${bond_npv:.4f}")

# --- Tier 2: Yield Curve ---
# Fit Nelson-Siegel to observed market rates
maturities     = [0.25, 0.5, 1, 2, 3, 5, 7, 10, 20, 30]
observed_rates = [0.045, 0.044, 0.043, 0.041, 0.040, 0.039, 0.039, 0.040, 0.042, 0.043]

ns = NelsonSiegel()
ns.fit(maturities, observed_rates)
print(f"Fitted parameters: {ns.params}")

# Predict rates at any maturity
fitted_curve = ns.predict(maturities)
```

---

## 📦 Dependencies

| Package | Version | Purpose |
|---|---|---|
| `numpy` | ≥1.24 | Core numerical computations |
| `scipy` | ≥1.10 | Optimisation (curve fitting, calibration) |
| `pandas` | ≥2.0 | Time series and term structure data |
| `matplotlib` | ≥3.7 | Plotting yield curves and rate paths |
| `seaborn` | ≥0.12 | Statistical visualisations |
| `jupyter` | ≥1.0 | Interactive notebooks |
| `pytest` | ≥7.0 | Unit testing |

Install all with:
```bash
pip install -r requirements.txt
```

---

## 🧪 Running Tests

```bash
# Run all tests
pytest tests/

# Run with verbose output
pytest tests/ -v

# Run a specific test file
pytest tests/test_deterministic.py -v
```

---

## 📖 References

- Nelson, C.R. & Siegel, A.F. (1987). *Parsimonious Modeling of Yield Curves*. Journal of Business, 60(4), 473–489.
- Svensson, L.E.O. (1994). *Estimating and Interpreting Forward Interest Rates*. NBER Working Paper No. 4871.
- Vasicek, O. (1977). *An Equilibrium Characterization of the Term Structure*. Journal of Financial Economics, 5(2), 177–188.
- Cox, J.C., Ingersoll, J.E. & Ross, S.A. (1985). *A Theory of the Term Structure of Interest Rates*. Econometrica, 53(2), 385–408.
- Hull, J. & White, A. (1990). *Pricing Interest-Rate Derivative Securities*. Review of Financial Studies, 3(4), 573–592.
- Brigo, D. & Mercurio, F. (2006). *Interest Rate Models — Theory and Practice* (2nd ed.). Springer Finance.
- Brace, A., Gątarek, D. & Musiela, M. (1997). *The Market Model of Interest Rate Dynamics*. Mathematical Finance, 7(2), 127–155.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

## 🤝 Contributing

Contributions, corrections, and suggestions are welcome. Please open an **Issue** first to discuss what you'd like to change, then submit a **Pull Request**.

---

*Built with Python 🐍 | Maintained actively | Feedback welcome via Issues*
