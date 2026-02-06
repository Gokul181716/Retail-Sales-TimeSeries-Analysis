# Retail Sales Trend & Seasonality Analysis

## Project Overview
This project performs a statistical time series analysis on retail sales data to identify trend, seasonality, autocorrelation, and stationarity characteristics.

## Dataset
The dataset contains the following columns:
- data: Date of sales record
- venda: Sales quantity
- estoque: Stock level
- preco: Price of the product

## Techniques Used
- Time Series Decomposition
- Autocorrelation (ACF)
- Partial Autocorrelation (PACF)
- Augmented Dickey-Fuller Stationarity Test

## Tools & Libraries
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Statsmodels

## How to Run
```bash
pip install -r requirements.txt
python src/main.py
