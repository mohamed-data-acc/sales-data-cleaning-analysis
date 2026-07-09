# Sales Data Cleaning & Analysis

A complete data analysis project that takes a messy, real-world-style e-commerce
sales dataset and turns it into clean, analysis-ready data — then visualizes it
with Matplotlib.

## Project Overview

This project simulates a common data analyst task: receiving raw sales data full
of real-world data quality issues, and producing a reliable, decision-ready
dataset and a set of visual insights from it.

**Dataset:** `sales_data.csv` — 535 rows, 7 columns (order_id, product_name,
category, price, quantity, order_date, customer_city)

**Intentional data quality issues handled:**
- Fully duplicated rows (35 rows)
- Missing values in `category`, `price`, `quantity`
- Logically invalid values (negative prices, zero quantities)
- Inconsistent text formatting (`Cairo`, `cairo`, `CAIRO`)
- Extra whitespace in text fields (`" Laptop "`)
- Mixed date formats in the same column (`YYYY-MM-DD`, `DD/MM/YYYY`, ...)
- Incorrect column data types caused by the above

## Tools & Libraries

- Python 3
- pandas
- numpy
- matplotlib

## Data Cleaning Workflow

1. **Exploration** — `info()`, `isnull().sum()`, `duplicated().sum()` to size up
   every issue before touching anything.
2. **Duplicates** — removed with `drop_duplicates(inplace=True)`.
3. **Text cleaning** — `str.strip()` and `str.title()` to unify product names
   and city names.
4. **Invalid numeric values** — negative prices corrected with `abs()` (proven
   to be a sign-entry error, not corrupt data); zero-quantity rows dropped
   (no valid business meaning).
5. **Missing value imputation** — different strategy per column, matched to
   its nature:
   - `category` → most frequent value per product (`mode()`)
   - `price` → mean per product (continuous, slightly variable)
   - `quantity` → median per product (must stay a whole, realistic number)
6. **Date standardization** — `pd.to_datetime(..., format='mixed', dayfirst=True)`
   to unify every date format into a real `datetime64` column.

The full decision logic (why correct vs. why drop a row) is documented in
`docs/data_cleaning_guide.pdf` (Arabic).

## Visualizations

Built with Matplotlib, covering:
- Bar chart — total sales by city
- Pie chart — sales distribution by category
- Line chart — total sales by month
- Scatter plot — price vs. quantity relationship
- A combined 2×2 dashboard (`plt.subplots`) exported as a high-resolution PNG

## Repository Structure

```
sales-data-cleaning-analysis/
├── README.md
├── requirements.txt
├── fonts/
│   └── Amiri-Regular.ttf         (bundled so Arabic labels render correctly everywhere)
├── data/
│   ├── raw/sales_data.csv
│   └── cleaned/sales_data_cleaned.csv
├── notebooks/sales_analysis.ipynb
├── docs/data_cleaning_guide.pdf
└── outputs/sales_dashboard.png
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/sales_analysis.ipynb
```

## Author

**Mohamed Ahmed Said Hilal**
Faculty of Commerce (English Section), Zagazig University — 2026
[GitHub](https://github.com/mohamed-data-acc) · [LinkedIn](https://linkedin.com/in/mohamed-hilal-739288328)
