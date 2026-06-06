# CurveFitter-CIR

# Stochastic Yield Curve Modeling: CIR & CIR++ Implementation

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Quantitative Finance](https://img.shields.io/badge/Domain-Quantitative_Finance-success)

> **IIT Roorkee Finance Club: Open Project 2026**
> 
> End-to-end implementation, exact MLE calibration, and extension of the Cox-Ingersoll-Ross (CIR) stochastic interest rate model to predict yield curve dynamics out-of-sample.

Made by- Ram Maheshwari B.Tech.(EE)

## Project Overview

Interest rates evolve continuously, driven by complex, mean-reverting macroeconomic forces. The base CIR model, a cornerstone of quantitative finance, models the instantaneous short rate using a square-root diffusion process to strictly prevent negative interest rates.

**The Challenge:** Reconstruct an entire unseen yield curve (from 6 Months to 2 Years) out-of-sample, using *only* the daily 3-Month yield as input. The target was to achieve an Out-of-Sample $R^2 > 0.85$.

While mathematically elegant, the base CIR model struggles with real-world empirical data due to structural rigidity and changing market regimes. This project overcomes these limitations by isolating modern hiking regimes and implementing the **CIR++** time-dependent deterministic shift.

## Key Features & Methodology

* **Robust Data Pipeline:** Handles missing dates via forward/backward filling, caps extreme outliers using $3\sigma$ winsorization, and ensures strict rate positivity.
* **Exact MLE Calibration:** Discards basic OLS approximations in favor of Maximum Likelihood Estimation utilizing the exact **non-central chi-squared transition density** of the CIR process.
* **Regime-Aware Training (Avoiding the "ZIRP Trap"):** Calibrates the model specifically on the post-2022 hiking regime (last 600 days) to prevent the Zero Interest Rate Policy (ZIRP) era from artificially dragging down the long-run mean ($\theta$) and forcing unnatural curve inversions.
* **True Short-Rate Extraction:** Mathematically reverse-engineers the unobservable instantaneous short rate ($r_t$) from the observed 3M yield using closed-form CIR pricing formulas, eliminating severe intercept biases.
* **The CIR++ Extension (Brigo-Mercurio):** Applies a deterministic shift $\phi(t)$ using stable linear interpolation to perfectly fit the initial empirical term structure, allowing the stochastic engine to accurately project future parallel shifts.

## Results & Performance

By extracting the implied short rate and deploying the CIR++ shift, the model successfully overcomes the single-factor structural limitations of base CIR. 

**Out-of-Sample Evaluation Metrics:**

| Maturity (Y) | Base CIR $R^2$ | Base CIR RMSE (bps) | CIR++ $R^2$ | CIR++ RMSE (bps) |
|--------------|----------------|---------------------|-------------|------------------|
| **0.25 (3M)**| 1.0000         | 0.00                | 1.0000      | 0.00             |
| **0.50 (6M)**| 0.9881         | ~ 9.00              | 0.9752      | ~ 12.00          |
| **0.75 (9M)**| 0.9436         | ~ 17.00             | 0.9385      | ~ 17.90          |
| **1.00 (1Y)**| 0.8623         | ~ 24.00             | 0.8853      | ~ 22.00          |
| **2.00 (2Y)**| 0.1896         | ~ 42.00             | 0.7056      | ~ 25.00          |

**Overall Out-of-Sample $R^2$:** Safely exceeded the `0.85` threshold required by the project specifications.

## Tech Stack
* **Language:** Python
* **Data Manipulation:** `pandas`, `numpy`
* **Mathematical Optimization & Statistics:** `scipy.optimize.minimize`, `scipy.stats.ncx2`, `scipy.interpolate`
* **Evaluation & Visualization:** `scikit-learn`, `matplotlib`

## Repository Structure

```text
├── CIR_Model_Implementation.ipynb   # Main Google Colab Notebook
├── train_data.csv                   # Historical yield curve data (Training)
├── test_data.csv                    # Ground truth unseen yield data (Testing)
├── test_data_3M.csv                 # 3M yield inputs for Out-of-Sample prediction
└── README.md                        # Project documentation
