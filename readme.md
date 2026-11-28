# StyleKart Fashion — Demand Forecasting Pipeline & Outputs

## Overview

This repository/archive contains the end-to-end demand forecasting pipeline, diagnostic tables, and analytical visualizations for **StyleKart Fashion**. The workflow processes weekly store-SKU sales data across 8 stores and 29 products (26 established SKUs and 3 cold-start new products) spanning **January 2022 to December 2025** (208 weeks).

The objective is to improve upon StyleKart's legacy forecasting system and a 4-week moving average baseline across a 13-week test window (**29 Sep 2025 – 28 Dec 2025**), including high-volatility periods such as Diwali and new product launches (`P27`–`P29`).

## Pipeline Architecture (9 Stages)

1. **Stage 1 — Data Loading & Audit:** Inspects raw Excel sheets (`Data`, `Column Guide`), checks missingness, and profiles dates, stores, SKUs, and promotional campaign labels.
2. **Stage 2 — Data Cleaning:**
   * Removes exact duplicate records (`167` rows).
   * Standardizes campaign labels (`EOSS` $\rightarrow$ `Season Sale`, `Buy 1 Get 1` $\rightarrow$ `BOGO`).
   * Recomputes erroneous selling prices using MRP and discount rules (`100` rows).
   * Restores `130` missing store-product-week grid rows, interpolates city-level weather gaps, and re-links inventory chains (`opening_stock_units` = prior week's `closing_stock_units`).
   * Imputes blank, negative, or unbalanced `units_sold` using stock accounting ($\text{Opening} + \text{Received} - \text{Closing}$).
   * Flags stockouts (`closing_stock_units == 0`) and closed-store weeks so censored demand is excluded from model training while maintaining continuous lag histories.
3. **Stage 3 — Exploratory Data Analysis (EDA):** Evaluates seasonality across categories, store/category volume mix, promotional lift, festival effects, weather sensitivity, and historical quarterly accuracy of the legacy system.
4. **Stage 4 — One-Off Spike Treatment:** Identifies non-repeating demand anomalies ($> 3\times$ surrounding 8-week median outside campaigns/festivals) and replaces `272` spikes (`101,979` anomalous units) in lag histories/training targets while preserving `53` recurring seasonal peaks.
5. **Stage 5 — Feature Engineering:**
   * **Sales History:** `lag_1`, `lag_2`, `roll_4`, `roll_8`, `roll_std_4`, `trend_ratio`, and festival-aligned `lag_52`.
   * **Calendar & Events:** Cyclical week-of-year encodings, month start/end flags, Indian wedding season (`Nov–Feb`), and pre/during/post festival indicators.
   * **Pricing & Promotions:** One-hot campaign flags, `discount_pct`, and `price_ratio`.
   * **Weather:** Actual target-week weather (`ppt` mode) vs. lagged/climatological weather (`strict` mode) to verify zero reliance on oracle forecasts.
6. **Stage 6 — Cold-Start New Products (`P27`–`P29`):** Uses $k$-Nearest Neighbors (KNN) on product attributes (`category`, `sub_category`, `gender`, `material`, `price_band`, `mrp_inr`) to map historical demand patterns from closest existing SKUs (`P03`, `P18`, `P22`). Includes an automated future-perturbation leakage test.
7. **Stage 7 — Chronological Split & Modeling:**
   * **Warm-up Dropped:** `2022-01-03` to `2022-02-28`
   * **Training Window:** `2022-03-07` to `2025-09-28` (`37,626` clean, non-censored rows; tuned on the final 13 training weeks)
   * **Test Window:** `2025-09-29` to `2025-12-28` (`2,704` rows for existing SKUs + `312` rows for new SKUs)
   * Trains global **Ridge Regression** and **XGBoost** models on $\log(1 + y)$ targets with validation-learned back-transformation calibration.
8. **Stage 8 — Evaluation:** Scores models using Weighted Absolute Percentage Error ($\text{WAPE}$), $\text{Accuracy} = 100\% - \text{WAPE}$, and $\text{Bias}$ across Store $\times$ Product, Product, Category, Store, Company Total, and Diwali sub-windows.
9. **Stage 9 — Visuals & Summary Generation:** Exports all figures, CSV tables, and `results_summary.md`.

## Key Results Summary (Test Window: 29 Sep – 28 Dec 2025)

### Headline Performance (Store $\times$ Product, 26 Established SKUs)

| Model | WAPE (%) | Accuracy (%) | Bias (%) |
| :--- | :---: | :---: | :---: |
| **4-Week Moving Avg** | 42.7% | 57.3% | -5.7% |
| **Current System** | 44.6% | 55.4% | +9.7% |
| **Ridge** | 27.1% | 72.9% | -1.9% |
| **XGBoost** | **18.8%** | **81.2%** | -8.2% |
| **XGBoost (strict weather)** | 19.3% | 80.7% | -8.7% |

### Highlights

* **Overall Lift:** **XGBoost** achieves **81.2%** accuracy at the granular Store $\times$ Product level (**+25.8 percentage points** over the Current System) and **85.7%** when aggregated to the Product level (exceeding the 85% target).
* **Festival Resilience (Diwali: 6–27 Oct):** The Current System drops to **11.2%** accuracy (+22.8% over-forecast bias), whereas **XGBoost** maintains **77.3%** accuracy (`78.5%` under strict weather).
* **New Products (`P27`–`P29`):** Where the Current System and Moving Average fail completely due to missing history, KNN-seeded **XGBoost** achieves **66.1%** overall accuracy (`73.2%` on `P28` and `74.5%` on `P29`).

## Archive Directory Structure (`archive.zip`)

```text
content/stylekart_outputs/
├── results_summary.md                      # Auto-generated executive markdown summary
├── figures/                                # 16 diagnostic & evaluation charts (.png)
│   ├── 01_data_quality_issues.png          # Breakdown of cleaned data anomalies
│   ├── 02_weekly_total_sales.png           # Company-wide sales timeline & train/test splits
│   ├── 03_seasonality_category_month.png   # Monthly demand index heatmap by category
│   ├── 04_store_category_mix.png           # Volume distribution across stores, categories & formats
│   ├── 05_promotion_lift.png               # Sales lift index by campaign type
│   ├── 06_festival_lift.png                # Sales lift index across major festivals
│   ├── 07_weather_effect.png               # Temperature (jackets) & rainfall demand impact
│   ├── 08_current_system_accuracy_by_quarter.png # Historical quarterly accuracy of legacy system
│   ├── 09_spike_example.png                # Before/after visualization of spike treatment
│   ├── 10_accuracy_by_level.png            # Model accuracy comparison across aggregation levels
│   ├── 11_test_actual_vs_forecast.png      # Weekly company total actuals vs. model predictions
│   ├── 12_bias.png                         # Forecast bias comparison (overall vs. Diwali)
│   ├── 13_accuracy_by_week.png             # Week-by-week test accuracy trajectory
│   ├── 14_accuracy_by_product.png          # SKU-level test accuracy comparison
│   ├── 15_new_products.png                 # Cold-start forecast trajectories for P27, P28, P29
│   └── 16_feature_importance.png           # Ridge coefficients & XGBoost permutation importance
└── tables/                                 # 17 detailed audit, tuning & prediction tables (.csv)
    ├── 00_column_guide.csv                 # Data dictionary from raw workbook
    ├── 01_data_quality_log.csv             # Log of all cleaning rules and affected row counts
    ├── 02_eda_promotion_lift.csv           # Summary table of promotional lift & discounts
    ├── 03_eda_system_accuracy_by_quarter.csv # Quarterly legacy system accuracy metrics
    ├── 04_spikes_replaced.csv              # Record of all 272 despiked observations
    ├── 05_knn_lookalikes.csv               # Top-3 nearest-neighbor matches for P27–P29
    ├── 06_tuning_results.csv               # Hyperparameter grid search & calibration results
    ├── 07_metrics_by_level.csv             # WAPE, Accuracy, and Bias across 6 hierarchy levels
    ├── 08_headline_metrics.csv             # Main Store x Product test scorecard
    ├── 09_metrics_by_week.csv              # Weekly test performance breakdown
    ├── 10_metrics_by_product_rows.csv      # SKU-level WAPE, Accuracy, and Bias
    ├── 11_metrics_by_category.csv          # Category-level performance metrics
    ├── 12_new_products_metrics.csv         # Evaluation scorecard for P27–P29
    ├── 13_test_predictions.csv             # Row-level test predictions (26 established SKUs)
    ├── 14_test_predictions_new_products.csv # Row-level test predictions (new SKUs P27–P29)
    ├── 15_feature_importance_trees.csv     # Permutation importance scores for XGBoost
    └── 16_absolute_error_by_product.csv    # Total unit error per SKU across models
```

## Requirements & Execution

### Dependencies

* Python 3.8+
* `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `openpyxl`, `xgboost`

### Running the Pipeline

Place `StyleKart_Case_Data_vF.xlsx` in your working directory (or `/content/` in Google Colab) and run the notebook or script:

```bash
python stylekart_forecasting.py path/to/StyleKart_Case_Data_vF.xlsx stylekart_outputs
```