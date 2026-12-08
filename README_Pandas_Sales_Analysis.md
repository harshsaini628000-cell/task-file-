# Pandas Sales Data Analysis Practice

## Project Overview
This Google Colab notebook contains beginner-level Pandas practice using a sales/orders dataset. It focuses on loading data, exploring its structure, checking data quality, working with dates, creating calculated columns, filtering products, and exporting the analyzed dataset.

## Tools & Technologies
- Python
- Pandas
- Google Colab

## Dataset
The notebook prompts the user to upload a CSV file and loads it into a Pandas DataFrame.

Columns referenced in the notebook include:
- `order_id`
- `order_date`
- `payment_method`
- `category`
- `quantity`
- `discount_pct`
- `unit_price_x`
- `unit_price_y`
- `product_name`

Note: The notebook expects these column names to exist in the uploaded CSV. The original dataset file is not included.

## Topics Covered
1. Uploading a CSV file in Google Colab
2. Viewing records with `head()`
3. Checking dataset dimensions with `shape`
4. Inspecting column names and data types
5. Finding missing values
6. Detecting duplicate rows and duplicate order IDs
7. Calculating average, maximum, and minimum product prices
8. Finding unique product categories
9. Counting orders by payment method
10. Converting dates to datetime format
11. Extracting year, month, and day from dates
12. Creating a `total_discount` column
13. Calculating `revenue_per_item`
14. Filtering products with prices greater than 5,000
15. Exporting the analyzed DataFrame to CSV

## Example Calculations

### Total discount
```python
df['total_discount'] = (
    df['unit_price_x'] * df['quantity'] * df['discount_pct'] / 100
)
```

### Revenue per item
```python
df['revenue_per_item'] = (
    df['unit_price_x'] * df['quantity'] - df['total_discount']
)
```

### Export analyzed data
```python
df.to_csv('cleaned_sales_data.csv', index=False)
```

## How to Run
1. Open the notebook in Google Colab.
2. Upload a CSV dataset containing the required columns.
3. Run the cells from top to bottom.
4. Review the outputs.
5. The final cell exports the DataFrame as `cleaned_sales_data.csv`.

## Learning Outcome
This practice helped build familiarity with essential Pandas operations used in exploratory data analysis, data quality checks, date-time processing, feature creation, filtering, and data export.

## Important Note
This is a learning/practice notebook. The notebook includes a CSV export step; it does not by itself establish that every missing value or duplicate has been cleaned or handled.
