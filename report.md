
# Predictive Paradox — Model Summary Report

## 1. Problem Statement
Forecast the next hour's electricity demand (demand_mw) on Bangladesh's national grid
using classical ML (XGBoost), historical demand, weather, and economic data.

## 2. Data Preparation & Anomaly Handling

### Demand Data (PGCB_date_power_demand.xlsx)
- **Irregular timestamps**: The raw data contained mixed 30-minute and hourly entries.
  Resolved by resampling to a strict hourly frequency using `.resample('h').mean()`.
- **Extreme spikes**: Raw demand ranged from 6 MW to 156,050 MW (clearly erroneous).
  Applied two-stage filtering:
  1. Hard bounds: removed values outside [1000 MW, 18000 MW] based on domain knowledge
     of Bangladesh's real grid capacity.
  2. IQR method: removed statistical outliers beyond Q1 - 3×IQR and Q3 + 3×IQR.
- **Missing hours**: After resampling, gaps were filled using linear interpolation
  to preserve continuity of the time series.

### Weather Data (weather_data.xlsx)
- File contained 3 rows of metadata before the actual data.
  Fixed by reading with `skiprows=3` and manually renaming columns.
- Resampled to hourly and interpolated 0 missing values after cleaning.

### Economic Data (economic_full_1.csv)
- World Bank data was in wide format (years as columns).
  Melted to long format, then pivoted so each indicator became a column indexed by year.
- Selected 6 relevant indicators: GDP, GDP per capita, population, urban population,
  electricity access %, and industry value added %.
- Joined to the hourly dataset by calendar year (annual values broadcast to all hours).
- Missing years filled via forward/backward fill.

## 3. Feature Engineering

### Calendar & Time Features
| Feature | Rationale |
|---|---|
| hour, day_of_week, month | Capture daily/weekly/seasonal demand cycles |
| is_weekend | Weekends have systematically lower industrial demand |
| quarter, day_of_year | Capture seasonal patterns |
| hour_sin/cos, month_sin/cos, dow_sin/cos | Cyclical encoding so model knows hour 23 ≈ hour 0 |

### Lag Features (Historical Demand)
Since XGBoost treats rows independently, we manually inject temporal memory via lags:
| Feature | Rationale |
|---|---|
| lag_1h | Most recent demand — strongest single predictor |
| lag_2h, lag_3h, lag_6h | Short-term momentum |
| lag_12h | Half-day pattern |
| lag_24h | Same hour yesterday — captures daily seasonality |
| lag_48h | Two days ago for robustness |
| lag_168h | Same hour last week — captures weekly seasonality |

### Rolling Aggregate Features
| Feature | Rationale |
|---|---|
| rolling_mean_3h, 6h | Recent short-term trend |
| rolling_mean_24h, 168h | Daily and weekly average levels |
| rolling_std_24h, 168h | Volatility/variability signal |
| rolling_max_24h, rolling_min_24h | Daily demand range |

## 4. Train/Test Strategy
- **Training set**: 2015-04-26 to 2022-12-31 (67,368 hourly rows)
- **Test set**: Full year 2023 (8,760 hourly rows) — strict chronological holdout
- Zero data leakage: all lag/rolling features use `.shift(1)` before rolling,
  ensuring no future information contaminates any row.

## 5. Model
- **Algorithm**: XGBoost Regressor
- **Hyperparameters**: n_estimators=500, learning_rate=0.05, max_depth=6,
  subsample=0.8, colsample_bytree=0.8

## 6. Evaluation Results
| Metric | Value |
|---|---|
| **MAPE** | **4.71%** |
| MAE | 361.89 MW |
| RMSE | 725.99 MW |

A MAPE of 4.71% is considered excellent for short-term energy forecasting.
Industry benchmark for national grid forecasting is typically 3-7% MAPE.

## 7. Key Feature Importance Insights
| Rank | Feature | Importance | Insight |
|---|---|---|---|
| 1 | lag_1h | 48.8% | Last hour is overwhelmingly predictive |
| 2 | rolling_mean_3h | 16.1% | Recent 3-hour trend matters greatly |
| 3 | lag_24h | 12.5% | Daily seasonality is strong |
| 4 | rolling_mean_24h | 4.9% | Daily average level provides context |
| 5 | hour_cos | 2.8% | Time of day drives demand cycles |
| 6 | lag_48h | 2.2% | Two-day history adds robustness |
| 7 | hour_sin | 1.6% | Cyclical hour encoding |
| 8 | lag_168h | 1.0% | Weekly seasonality captured |
| 9 | gdp_current_us$ | 1.0% | Economic growth level influences baseline |
| 10 | hour | 0.8% | Raw hour value as backup signal |

**Key Insight**: Temporal lag features dominate (>85% combined importance),
confirming that recent demand history is the most powerful predictor of
future grid demand. Weather features provide secondary signals, while
economic indicators establish the long-term demand baseline.
