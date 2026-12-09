# Soccer Club Data: Drivers of Market Return & Coach Dismissals

An applied data mining project in **R** examining two questions across 20 publicly listed football clubs (January 2021 – December 2025):
1. Which financial, market, and on-pitch variables drive monthly market returns (`market_return`), and how accurately can they be predicted?
2. Can monthly coach dismissals (`coach_sacked`) be predicted from club performance and market data?

## Dataset
* **Scope:** 823 complete club-month observations (cleaned from 1,200 rows after removing off-season/incomplete months) across 20 listed clubs.
* **Train / Test Split:** 600 training rows / 223 test rows (fixed seed for fair cross-model comparison).
* **Target Characteristics:**
  * `market_return`: High noise (SD = 6.39 percentage points).
  * `coach_sacked`: Severe class imbalance — only 26 dismissals in 823 months (3.2%; 6 in the test set).

## Methodology
* **Regression (`market_return`):** Multiple Linear Regression (full model, significant-only, and 8-variable best subset via Adjusted $R^2$), Regression Trees (full & CV-pruned), and Random Forest (500 trees). Evaluated via RMSE and MAE against a mean-prediction benchmark.
* **Classification (`coach_sacked`):** Logistic Regression (full, `stepAIC` / single-variable, and combined rule), Classification Trees, and Random Forest (500 trees). Thresholds were tuned to the mean predicted probability (~3.4%) to account for class imbalance; evaluated via Sensitivity, Specificity, and AUC.

## Key Results

### 1. Market Return (`market_return`)
| Model | Test RMSE | Test MAE | vs. Benchmark |
| :--- | :---: | :---: | :---: |
| Benchmark (Predict Mean) | 6.929 | 5.234 | — |
| **Linear: Best Subset (8 vars)** | **6.371** | **4.972** | **−8.1%** |
| Regression Tree (CV-pruned, 1 split) | 6.373 | 5.096 | −8.0% |
| Linear: All Variables (15 vars) | 6.408 | 5.003 | −7.5% |
| Random Forest (500 trees) | 6.499 | 5.056 | −6.2% |
| Regression Tree (Deep, 249 leaves) | 9.006 | 6.628 | +30.0% |

* **Main Drivers:** `previous_month_volatility` (higher prior volatility strongly predicts higher subsequent returns: +5.55% avg after turbulent months vs. +0.99% after calm months) and `european_competition` (−1.44 percentage points).
* **Takeaway:** On-pitch match results barely move the market. Overall explanatory power remains modest (Adjusted $R^2 \approx 0.109$), making the model useful for directional tendencies rather than point forecasts.

### 2. Coach Dismissals (`coach_sacked`)
* **Takeaway:** None of the classifiers are actionable in practice. Because dismissals are rare, always predicting "not sacked" achieves 97.3% accuracy.
* No predictor reached statistical significance in the full logistic regression (smallest $p = 0.145$). A single-variable `follower_growth` logistic model achieved the highest AUC (`0.757`, catching 6/6 dismissals) but generated 101 false positives out of 217 non-dismissal months.

## Limitations & Next Steps
* `market_return` reflects the broader listing market rather than each club's idiosyncratic stock return (`end_price / start_price - 1`).
* Future iterations should use chronological (time-series) validation, normalize financial figures to a single currency, and incorporate rolling 5-match form and league-table position.

## Tools & Libraries
* **Language:** R
* **Packages:** `rpart`, `rpart.plot`, `randomForest`, `stargazer`, `leaps`, `MASS`, `pROC`
```[cite: 5]

---

**Quick upload tip:** Before uploading, export the Word doc as a **PDF** (e.g., `Soccer_Club_Data_Mining_Report.pdf`) and save the R code at the bottom of your doc as a separate **`.R` file** (e.g., `soccer_club_analysis.R`) so GitHub displays syntax-highlighted code alongside a readable report.
