# Predictive Paradox - Electricity Demand Forecasting

> Recruitment task for IITG.ai | 'Unravel the Predictive Paradox'

## Final Result
| Metric | Score |
|--------|-------|
| MAPE   | 4.71% |
| MAE    | 361.89 MW |
| RMSE   | 725.99 MW |

## Repository Structure
- predictive_paradox.ipynb  — Main notebook
- report.md                 — Summary report
- feature_importance.png    — Feature importance chart
- predictions_vs_actual.png — Forecast vs actual plot

## Datasets
| File | Description |
|------|-------------|
| PGCB_date_power_demand.xlsx | Hourly demand and generation data |
| weather_data.xlsx           | Hourly weather data |
| economic_full_1.csv         | Annual macroeconomic indicators |

## Pipeline Overview

### 1. Data Cleaning
- Demand: Resampled mixed timestamps to strict hourly frequency.
  Removed extreme spikes (raw max 156050 MW) using hard bounds and IQR filtering.
  Linear interpolation for remaining gaps.
- Weather: Skipped 3 metadata rows, renamed columns, resampled to hourly.
- Economic: Melted wide format to long format, joined to hourly data by year.

### 2. Feature Engineering
- Calendar features: hour, day of week, month, quarter, weekend flag
- Cyclical encoding: sin/cos transforms for hour, month, day-of-week
- Lag features: 1h, 2h, 3h, 6h, 12h, 24h, 48h, 168h lookbacks
- Rolling features: mean/std/max/min over 3h, 6h, 24h, 168h windows

### 3. Train/Test Split
- Train: 2015-04-26 to 2022-12-31 (67368 rows)
- Test:  Full year 2023 (8760 rows) — strict chronological holdout
- Zero data leakage via shift(1) before all rolling computations

### 4. Model
- Algorithm: XGBoost Regressor
- n_estimators=500, learning_rate=0.05, max_depth=6
- subsample=0.8, colsample_bytree=0.8

## Top Feature Importances
| Rank | Feature          | Importance |
|------|------------------|------------|
| 1    | lag_1h           | 48.8%      |
| 2    | rolling_mean_3h  | 16.1%      |
| 3    | lag_24h          | 12.5%      |
| 4    | rolling_mean_24h |  4.9%      |
| 5    | hour_cos         |  2.8%      |

Lag features account for more than 85% of total importance.

## How to Run

### 1. Clone the repository
    git clone https://github.com/YOUR_USERNAME/predictive-paradox.git
    cd predictive-paradox

### 2. Install dependencies
    pip install pandas numpy matplotlib seaborn scikit-learn xgboost openpyxl jupyter

### 3. Launch Jupyter
    python -m notebook

### 4. Open and run
Open predictive_paradox.ipynb and run all cells top to bottom.

## Requirements
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost
- openpyxl
- jupyter

## Author
- Name:  Abhinav Kumar
- Email: abhinavk3003@iitg.ac.in
- Task:  IITG.ai Recruitment — Predictive Paradox
