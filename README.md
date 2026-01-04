# Retail Sales Forecasting

This project focuses on forecasting daily retail sales using real-world data from a French bakery.  
Multiple time series models are implemented, evaluated, and compared using consistent error metrics.

## Dataset
- Daily sales data for multiple bakery products  
- File: `daily_sales_french_bakery.csv`

## Models Implemented
- Naive baseline
- ARIMA
- SARIMA
- Prophet

## Methodology
- Time series preprocessing and train–test split
- Rolling-origin evaluation and cross-validation
- Model comparison using **Mean Absolute Error (MAE)**

## Key Outcome
Classical statistical models (ARIMA/SARIMA) and Prophet are compared under the same evaluation framework to identify the most reliable forecasting approach for retail demand.

## Files
- `Forecasting_system.ipynb` — complete analysis, modeling, and evaluation
- `daily_sales_french_bakery.csv` — dataset
