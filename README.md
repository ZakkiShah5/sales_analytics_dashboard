
# Sales Analytics Dashboard

A Python data analysis project that cleans, merges, and analyzes retail sales data across multiple stores and regions — built as practice for real-world Pandas workflows.

## What It Does

Given raw sales transaction data and store reference data, the program:
- Cleans inconsistent product name casing and handles missing values
- Merges sales transactions with store details (name, region)
- Extracts time-based features (day of week, month) from transaction dates
- Calculates total revenue by region, store, day of week, and product
- Builds a pivot table summarizing revenue by region and month
- Generates a final business summary report

## Example Output

=== Summary ===
Total revenue across the whole business: 7550.0
Best performing region: North
Best performing store: Downtown
Best performing day of the week: Monday
Best performing product: Laptop

Pivot table (revenue by region and month):

month   February  January
region                   
North     1895.0   3995.0
South     1270.0    390.0


## How to Run

This project is a Jupyter notebook. To run it:

```bash
pip install pandas numpy jupyter
jupyter notebook sales_analytics_dashboard.ipynb
```

Then run all cells from top to bottom.

## Skills Practiced

- Data cleaning (missing values, inconsistent text formatting)
- Merging multiple DataFrames
- GroupBy and multi-level aggregation
- Pivot tables
- Datetime feature engineering
- Writing results to a file

## Possible Improvements

- Load data from real CSV files instead of hardcoded DataFrames
- Add visualizations (charts for revenue trends by day/month)
- Handle multiple years of data instead of a single date range