# Coffee Shop Daily Sales Analysis

Exploratory data analysis of one year (2025) of daily coffee shop sales using Python, Pandas, NumPy and Matplotlib.

> **Note:** The dataset is synthetic and generated inside the notebook using a fixed random seed.

## What the Project Does

- Parses and sorts dates and removes a duplicated day.
- Identifies and restores missing dates.
- Uses linear interpolation to fill missing values.
- Analyses daily and weekly sales patterns.
- Identifies the best and worst days, weekdays and months.
- Examines monthly sales totals and average daily sales.
- Visualises sales trends using charts and a 7-day rolling average.

## Key Findings

- Saturday is the strongest weekday, while Tuesday is the weakest.
- May has the highest monthly total sales, while September has the lowest.
![Average sales by weekday](coffee-sales-analysis/images/weekday_sales.png)
![Monthly sales](coffee-sales-analysis/images/monthly_sales.png)
![Daily sales and rolling average](coffee-sales-analysis/images/trend.png)


## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## How to Run the Project

Clone the repository:

```bash
git clone https://github.com/Paul-lab-code/coffee-sales-analysis.git
```

Navigate to the project folder:

```bash
cd coffee-sales-analysis/coffee-sales-analysis
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Launch the Jupyter Notebook:

```bash
jupyter notebook coffee_sales_student.ipynb
```

## Project Structure

```text
coffee-sales-analysis/
│
├── README.md
│
└── coffee-sales-analysis/
    ├── coffee_sales_student.ipynb
    ├── requirements.txt
    └── project images and other assets
```
