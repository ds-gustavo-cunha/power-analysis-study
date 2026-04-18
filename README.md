# Power Analysis Study

A hands-on exploration of statistical power analysis through first-principles derivations and Monte Carlo simulations.

## What's covered

- **Significance level vs. Power** — the FP/FN framing and why the α = 0.05 / power = 0.80 convention exists
- **Four hypothesis testing scenarios** — what small/large p-value × low/high power each mean in practice
- **p-value from scratch** — manual Z-test and Welch's t-test implementations verified against `scipy`
- **Power via Monte Carlo** — simulating power as the rejection rate under H₁ (two-sample and one-sample)
- **Power sensitivity analysis** — how power changes with sample size, effect size, α, and standard deviation

## Stack

- Python 3 · NumPy · SciPy · statsmodels · pandas · matplotlib · seaborn

## Usage

Open `Power_Analysis_Exploration.ipynb` in Jupyter and run all cells top to bottom.
