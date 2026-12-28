# Coffee Shop Daily Sales Analysis

Cleaning and exploring one year (2025) of daily coffee shop sales with NumPy, pandas and Matplotlib.

> The data is **synthetic**, generated inside the notebook with a fixed random seed.

## What it does
- Parses and sorts dates, and removes a duplicated day
- Restores 5 missing days and fills gaps by linear interpolation
- Finds the best and worst days, weekdays and months
- Plots the trend with a 7-day rolling average

## Key findings
- Saturday is the strongest weekday, Tuesday the weakest
- May has the highest monthly total, September the lowest

![Average sales by weekday](coffee-sales-analysis/images/weekday_sales.png)
![Monthly sales](coffee-sales-analysis/images/monthly_sales.png)
![Daily sales and rolling average](coffee-sales-analysis/images/trend.png)

## Run it
```bash
pip install -r requirements.txt
jupyter notebook coffee_sales_analysis..ipynb
```
