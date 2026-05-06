# EnviroSignal

--- 



## Problem Statement

Commodity price movements are heavily influenced by environmental conditions, but these signals are underutilized or poorly integrated into forecasting systems. This project builds a systematic pipeline to extract predictive environmental features (e.g., soil moisture, vegetation health, weather anomalies) and evaluate their contribution to forecasting agricultural and energy commodity prices in a rigorous, backtested framework.

## Why This Matters

Weather-driven supply shocks can move commodity markets by tens of percent within a season. Identifying leading environmental indicators provides a measurable edge in forecasting and trading. Firms that systematically incorporate these signals can improve risk-adjusted returns and reduce exposure to unexpected volatility.

## Approach

- **Data (planned):**
  - Commodity prices (e.g., corn, wheat, natural gas) via APIs (e.g., Quandl, yfinance)
  - Environmental signals: NDVI, soil moisture, precipitation, temperature anomalies
- **Feature engineering (planned):**
  - Lagged and rolling-window features
  - Spatial aggregation of satellite-derived variables
- **Modeling (planned):**
  - Baselines: ARIMA / linear models
  - Machine learning: random forest, gradient boosting
  - Deep learning: LSTM / temporal CNN
- **Evaluation (planned):**
  - Strict train/test splits (no leakage)
  - Backtesting framework with rolling windows
  - Metrics: RMSE, directional accuracy, Sharpe ratio, information ratio
- **Outputs (planned):**
  - Forecast time series
  - Signal attribution analysis
  - Performance reports and backtest summaries

## Current Status

Phase 1 — repository initialization and data pipeline design

## Reproducibility

```
# Create environmentconda create -n envirosignal python=3.10conda activate envirosignal# Core dependenciespip install numpy pandas scikit-learn statsmodels torch yfinance quantstats# (Planned) Pull price and environmental data# (Planned) Run feature engineering and modeling scripts# (Planned) Execute backtesting pipeline 
```
