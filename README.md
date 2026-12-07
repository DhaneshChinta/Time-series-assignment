# Electricity Forecasting: Compact vs Extended Lag Features

## Project Overview
This study investigates whether additional historical demand features improve 24-hour household electricity forecasting. Statistical methods, XGBoost and TimesFM 2.5 are compared.

## Dataset
https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption

Minute-level observations are converted into hourly averages, using `Global_active_power` (kW) as the forecasting target.

## Forecasting Approach
- Data cleaning, seasonal decomposition and stationarity analysis
- Five benchmark forecasting methods
- ARIMA, SARIMA and SARIMAX modelling
- Compact versus extended lag-feature experiments
- XGBoost hyperparameter tuning and feature importance
- TimesFM 2.5 foundation model forecasting

## Performance Evaluation
The final 14 days are reserved for testing, with rolling 24-hour forecasts. Ten models are compared using MAE, RMSE, bias, prediction intervals, residual diagnostics and peak-demand accuracy.

## Running the Notebook
1. Open `24148688.ipynb` in Google Colab.
2. Run all cells sequentially.
3. Allow the required dataset, package and model downloads.
4. Review the generated forecasts and evaluation results.

## Research Objective
To determine whether extended historical lag features provide meaningful accuracy improvements over compact feature sets and traditional forecasting methods.
