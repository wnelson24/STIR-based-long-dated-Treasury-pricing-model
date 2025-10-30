# STIR-based-long-dated-Treasury-pricing-model

"""
# 🧮 STIR Curve Model — Time-Varying Term Premium Tracker

Tracks how far long-end U.S. Treasury yields deviate from their policy-path fair value.

## Method
- Pulls 1Y, 2Y, 5Y, 10Y constant-maturity yields from FRED
- Fits OLS: 5Y & 10Y vs (1Y, 2Y) to isolate the policy-path component
- Decomposes residuals into:
  - **Term Premium (TP)** — AR(1) Kalman filter process
  - **Measurement Noise (εₜ)** — short-lived dislocation
- Computes rolling z-scores for TP and flags rich/cheap long ends

## Interpretation
- **Positive TP:** long end cheap (higher yield for duration risk)
- **Negative TP:** long end rich (safe-haven or QE compression)
- **εₜ:** short-term flow or liquidity imbalance

## Outputs
- Terminal summary with R², φ (TP persistence), residuals, TP, εₜ
- Plots: Actual vs Policy-Implied curve, Term Premium (levels + z-scores)

## Typical Ranges
- 10Y term premium: −25 to +75 bps
- AR(1) φ ≈ 0.95 → half-life ~30–60 business days

## Dependencies
fredapi · pandas · statsmodels · matplotlib

## Usage
1. Create a FRED API key → https://fred.stlouisfed.org
2. Add it as an env var or inline string:
   `fred = Fred(api_key="your_fred_key")`
3. Run:
   `python3 STIR_timevarying_term_premium_vFixed.py`

---
Built by **William Nelson** — personal macro / rates research project
"""
