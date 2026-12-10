# Rossmann Store Sales Forecasting

## Overview
This project forecasts aggregate daily sales using Rossmann store transaction history. The original notebook contains ARIMA, Prophet, and XGBoost experiments. The focused evaluation notebook provides a chronological holdout and a Prophet-versus-seasonal-baseline comparison.

## Notebooks
- [Original forecasting experiments](Sales%20Forecasting%20Using%20Probhet.ipynb)
- [Validated Prophet workflow](Rossmann_Sales_Forecasting_Validated.ipynb) — merges store metadata, filters open stores, aggregates daily sales, uses a chronological 80/20 split, compares Prophet with a weekly seasonal-naive baseline, reports MAE/RMSE, and produces a 30-day forecast.

## Dataset
Download the Rossmann Store Sales competition files `train.csv` and `store.csv`; place both beside the notebook. The current workflow predicts total sales aggregated across open stores, not individual store sales.

## Run
Open the validated notebook in Jupyter or Colab. Install Prophet and the listed Python libraries, then run the cells in order.

## Limitations
A single aggregate series does not capture store-level differences. A stronger production approach would backtest rolling time windows and forecast by store. Metrics are calculated at runtime and are not asserted in advance.
