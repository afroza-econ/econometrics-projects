# Econometrics Projects & Assignments

This repository contains my academic assignments and research models developed during my Economics (Honors) degree at Narsingdi Govt. College.

### Key Methodologies Applied:
* **Ordinary Least Squares (OLS) Regression:** Applied to estimate the relationships between economic variables and test for statistical significance.
* **Time Series Analysis:** Analyzed historical economic datasets to identify trends, seasonality, and forecasting behaviors.
* **Hypothesis Testing:** Conducted t-tests, F-tests, and chi-square tests for econometrics model validation.

*All assignments are uploaded in PDF format for detailed review.*

🌟 Featured Project: Multivariate Econometric Revenue Modeling & Q1 2027 Forecasting

Econometric Forecasting Dashboard](econometric_forecasting_dashboard.png
📌 Project Overview

This project presents a quantitative econometric framework built in Python to isolate the marginal impact of marketing expenditure, promotional pricing, seasonality, and macroeconomic inflation on monthly e-commerce revenue (2025–2026), followed by out-of-sample forecasting for Q1 2027.

📊 Econometric Specification & Key Findings

$$Revenue_t = \beta_0 + \beta_1(Ad\_Spend_t) + \beta_2(Discount\_Rate_t) + \beta_3(Inflation\_Index_t) + \beta_4(Holiday\_Season_t) + \epsilon_t$$
• Goodness of Fit: Achieved an R² of 0.977 (Adjusted R² = 0.973, F-stat = 205.3, p < 0.001), explaining 97.7% of revenue variance.
• Marketing ROI Elasticity: Each $1.00 increase in advertising expenditure yields an average marginal revenue return of $5.12 (t = 13.71, p < 0.001).
• Promotional & Seasonal Effects: A 1% increase in promotional discount rates generates $535.94 in incremental revenue (p < 0.001), while peak holiday months (November–December) add an average premium of $8,571.83 (p < 0.001).
• Diagnostic Rigor (VIF & Collinearity): Variance Inflation Factor (VIF) testing detected trend-induced multicollinearity between Ad_Spend_USD (VIF = 18.92) and Inflation_Index (VIF = 18.69), explaining the statistical insignificance (p = 0.120) of the inflation parameter despite a negative point estimate.

📂 Project Files

•[Econometric_Revenue_Forecasting_Model.ipynb](Econometric_Revenue_Forecasting_Model.ipynb) — Executable Python / Google Colab notebook with OLS summary tables, VIF diagnostics, and plots.
•[ecommerce_econometric_data.csv](ecommerce_econometric_data.csv) — 24-month operational and macroeconomic dataset (Jan 2025 – Dec 2026).
• [econometric_forecasting_dashboard.png](econometric_forecasting_dashboard.png) — High-resolution (300 DPI) 4-panel diagnostic and Q1 2027 forecast dashboard.
