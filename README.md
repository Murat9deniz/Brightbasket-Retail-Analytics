# BrightBasket Retail Analytics

An end-to-end retail analytics workflow built in Python (Pandas) that audits, cleans, and analyzes multi-channel transactional logs across **In-Store, Web, and Mobile App** channels to evaluate channel performance, discount effectiveness, and regional product-category revenue.[cite: 2, 3, 4]

## Repository Contents
- `BrightBasket_Retail_Analytics_Report.pdf` — Full midterm report (audit log, statistical analysis, EDA visuals, and recommendations).
- `data/retail_sales.csv` — Raw transactional dataset.
- `data/retail_sales_clean.csv` — Cleaned and standardized dataset after the Pandas pipeline.
- `notebooks/` — Analysis / cleaning notebook.

## Research Questions
1. **Channel Comparison:** Which sales channels (In-Store, Web, App) produce the largest average basket value and total revenue?[cite: 3]
2. **Discount Effectiveness:** Do deeper discounts increase order values and profits, or erode margins without expanding basket size?[cite: 3]
3. **Regional Category Performance:** Which product categories (Electronics, Furniture, Clothing, Office Supplies) drive revenue in each region?[cite: 3, 7]

## Data Cleaning & Feature Engineering Highlights
- Removed duplicate transaction records (`drop_duplicates`) and filled missing loyalty statuses with `'unknown'`.[cite: 4]
- Imputed missing/invalid `customer_age` and financial order values using median imputation (`to_numeric` + `fillna`).[cite: 4]
- Standardized category spelling/capitalization via case-insensitive regex matching and whitespace trimming.[cite: 5]
- Enforced memory-efficient data types (`datetime`, `string`, `Int64`, `float`, `category`, boolean flags).[cite: 5]
- Filtered anomalous discount percentages outside `0%–100%`.[cite: 5]
- Engineered temporal features (`order_date`, `weekday`, `month`), `total_basket_revenue`, basket density, and spending tiers.[cite: 6]

## Key Findings & Recommendations
- **Channel & Segment Mix:** Corporate buyers generate the highest average order values across channels (peaking at **1,679.87** on Web with **419,968.39** total revenue), while Web drives the highest total revenue for Consumer (**307,248.44**) and Home Office (**87,596.27**) segments.[cite: 7]
- **Discount Cap:** Discounts above **30%** do not proportionally increase basket size and erode margins; routine promotions should be capped at **15–20%** with tiered thresholds.[cite: 5, 9]
- **Category & Regional Focus:** Electronics and Furniture generate the highest mean order values across all regions, with Electronics leading in every region (**467.04–533.32**).[cite: 7, 9]
