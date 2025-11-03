# Deliverable 1 — Data Collection, Cleaning, and Exploration

**Course/Project:** Advanced Data Mining for Data-Driven Insights and Predictive Modeling  
**Deliverable:** 1 — Data Collection, Cleaning, and Exploration  
**Author:** _Your Name Here_  
**Date:** 2025-11-03

---

## Dataset Summary
- **Dataset file (included):** `data/supermarket_sales.csv`  
- **Rows × Columns:** 1000 × 17  
- **Domain:** Sales transactions (retail supermarket)  
- **Why appropriate:** ≥500 rows and ≥8–10 attributes; contains numeric and categorical features suitable for realistic cleaning & EDA.

> Note: This dataset is a **synthetic supermarket-sales style** dataset created for this deliverable. If your instructor requires a public-source dataset (e.g., Kaggle/UCI/data.gov), replace `data/supermarket_sales.csv` with your chosen CSV and rerun the notebook—everything else will work unchanged.

## Major Steps (What this repo contains)
- **Loading & Inspection:** shape/types/head/describe, basic profiling.
- **Cleaning:** handle missing values (median for numeric, 'Unknown' for categorical), remove duplicates, normalize strings, parse dates, simple range checks, and optional outlier review.
- **Exploration (EDA):** univariate distributions, bivariate snapshots, numeric correlation heatmap.
- **Outputs:** cleaned CSV `data/clean/cleaned_dataset.csv` and `data/clean/decisions_log.csv` once you run the notebook.

## Key Insights (from the included dataset)
- Top-selling product line by frequency: **Fashion accessories**.  
- Average basket total: **222.88**.  
- Mean rating: **6.99** (with light missingness introduced for cleaning practice).  
- Highest gross **Total** by branch: **Branch B** (≈ **75202.69** revenue in this sample).  

These findings suggest exploring differences in product-mix and payment preferences across branches and customer types. Numeric features like **Unit price**, **Quantity**, **Total**, and **Rating** show workable variance for later modeling; categorical columns (**Gender**, **Customer type**, **Product line**, **Payment**) enable rich segmentation.

## Challenges & Mitigations
- **Missingness:** Introduced on selected columns to practice imputation; the notebook imputes numeric features via **median** and fills categorical with **'Unknown'**—customize per column as needed.  
- **Outliers/Noise:** IQR-based flagger included; capping is optional and commented for instructor transparency.  
- **Inconsistencies:** The notebook trims whitespace and standardizes basic string formatting; date parsing is applied to `Date`/`Time`.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/deliverable1_eda.ipynb
```
Then run all cells. The notebook is pre-configured to load `data/supermarket_sales.csv`.

## Repository Layout
```
MSCS_634_ProjectDeliverable_1_Final/
├─ data/
│  ├─ supermarket_sales.csv
│  └─ clean/                # outputs written here by the notebook
├─ notebooks/
│  └─ deliverable1_eda.ipynb
├─ README.md
└─ requirements.txt
```
