# Customer Shopping Behavior Analysis

An end-to-end data analytics project: clean a retail customer dataset with **Python**, answer business questions with **PostgreSQL**, and present the results in a **Power BI** dashboard.

<img width="1599" height="850" alt="image" src="https://github.com/user-attachments/assets/cbb5b8d2-dd02-4344-ac49-4301510d0a69" />

## Project overview

The dataset has **3,900 customers** and 18 attributes (demographics, item purchased, purchase amount, review rating, subscription status, shipping type, discount use and purchase history). The goal is to understand who the customers are, what they buy, and which factors (subscriptions, discounts, shipping, age) relate to spending.

| Stage | Tool | What happens |
|---|---|---|
| 1. Clean and engineer features | Python (pandas, Jupyter) | Handle missing ratings, standardise column names, create new columns |
| 2. Store and query | PostgreSQL (SQLAlchemy, pgAdmin) | Load the cleaned table, answer 10 business questions in SQL |
| 3. Visualise | Power BI Desktop | KPI cards, revenue and customer breakdowns, interactive slicers |

## Repository structure

```
customer-behavior-analysis/
├── data/
│   └── customer_shopping_behavior.csv       # raw dataset (3,900 rows, 18 columns)
├── notebooks/
│   └── Customer_Shopping_Behavior_Analysis.ipynb   # cleaning + load to PostgreSQL
├── sql/
│   └── customer_analysis_queries.sql        # 10 business questions
├── powerbi/
│   └── customer_shopping_behavior.pbix      # dashboard
├── docs/                                    # screenshots
├── requirements.txt
└── README.md
```

## Data preparation (Python)

1. **Missing values:** `Review Rating` had 37 missing values. They were filled with the **median rating of the same product category**.
2. **Column names:** converted to lowercase with underscores, and `Purchase Amount (USD)` renamed to `purchase_amount`.
3. **`age_group`:** customers split into four equal-sized groups with `pd.qcut` (Young Adult, Adult, Middle-aged, Senior; cut points at ages 31, 44 and 57).
4. **`purchase_frequency_days`:** text frequencies such as "Weekly" or "Quarterly" mapped to a number of days.
5. **Redundant column dropped:** `promo_code_used` matched `discount_applied` on every row.
6. The cleaned DataFrame is written to the PostgreSQL table `customer`.

## SQL analysis

All queries are in [`sql/customer_analysis_queries.sql`](sql/customer_analysis_queries.sql). They use aggregation, subqueries, `CASE` expressions, CTEs and window functions (`ROW_NUMBER`).

| # | Question | Result |
|---|---|---|
| 1 | Revenue by gender | Male $157,890 vs Female $75,191 |
| 2 | Discount users who spent above the average | Customer list (average purchase is $59.76) |
| 3 | Top 5 products by average rating | Gloves 3.86, Sandals 3.84, Boots 3.82, Hat 3.80, Skirt 3.78 |
| 4 | Standard vs Express shipping spend | Express $60.48 vs Standard $58.46 |
| 5 | Subscribers vs non-subscribers | Average spend $59.49 vs $59.87; subscribers are 1,053 of 3,900 customers |
| 6 | Products with the highest discount rate | Hat 50.00%, Sneakers 49.66%, Coat 49.07%, Sweater 48.17%, Pants 47.37% |
| 7 | Customer segments by previous purchases | Loyal 3,116, Returning 701, New 83 |
| 8 | Top 3 products per category | e.g. Clothing: Pants, Blouse, Shirt; Footwear: Sandals, Shoes, Sneakers |
| 9 | Are repeat buyers more likely to subscribe? | 27.6% of repeat buyers subscribe vs 27.0% overall |
| 10 | Revenue by age group | Young Adult $62,143, Middle-aged $59,197, Adult $55,978, Senior $55,763 |

## Key findings

- **Total revenue is about $233,000**, from 3,900 customers with an average purchase of **$59.76** and an average review rating of **3.75**.
- **Clothing drives revenue** (about $104,000, 45% of the total), followed by Accessories ($74,200), Footwear ($36,093) and Outerwear ($18,524).
- **Men make up 68% of customers** and generate a similar share of revenue. Average spend per purchase is almost identical (Male $59.54, Female $60.25), so the gap comes from customer count, not spend.
- **Subscribers do not spend more.** Their average spend is slightly lower than non-subscribers, and repeat buyers are barely more likely to subscribe. A subscription programme is not yet translating into higher spend.
- **Express shipping buyers spend about $2 more** per purchase than Standard buyers.
- **80% of customers are "Loyal"** (more than 10 previous purchases), so the segment thresholds put most customers in one group. Different cut-offs would give a more useful split.
- Most gaps between groups (age groups, shipping types, subscription status) are small, so treat them as directional rather than conclusive.

## Dashboard (Power BI)

`powerbi/customer_shopping_behavior.pbix` contains one report page with:

- KPI cards: number of customers, average purchase amount, average review rating
- Charts: customers by subscription status, revenue and customer count by category, revenue and customer count by age group
- Slicers: subscription status, gender, category, shipping type

The report uses **Import mode**, so the data is stored inside the file and it opens without a database. Clicking **Refresh** needs a local PostgreSQL server with the `customer_behavior` database described below.

## How to run it

**Requirements:** Python 3.10+, PostgreSQL 15+ (with pgAdmin), Power BI Desktop (Windows).

1. **Install the Python packages**
   ```
   pip install -r requirements.txt
   ```
2. **Create the database.** In pgAdmin, create an empty database named `customer_behavior`.
3. **Set your PostgreSQL password** as an environment variable (never write it in the notebook).
   - PowerShell: `$env:PGPASSWORD = "your_password"`
   - macOS / Linux: `export PGPASSWORD="your_password"`
4. **Run the notebook.** Start Jupyter from the repository root, open `notebooks/Customer_Shopping_Behavior_Analysis.ipynb` and choose **Kernel > Restart & Run All**. This cleans the data and creates the `customer` table.
   ```
   jupyter notebook
   ```
5. **Run the SQL.** Open the Query Tool in pgAdmin on the `customer_behavior` database and run `sql/customer_analysis_queries.sql`.
6. **Open the dashboard.** Open `powerbi/customer_shopping_behavior.pbix` in Power BI Desktop. To refresh from your own database, use server `localhost:5432` and database `customer_behavior`.

## Tools used

Python, pandas, Jupyter Notebook, SQLAlchemy, PostgreSQL 17, pgAdmin 4, Power BI Desktop

## Acknowledgements

- Dataset: Customer Shopping Trends dataset. *(Add the original source link and its licence here.)*
- Project structure and business questions followed the tutorial **"COMPLETE Data Analytics Portfolio Project in 6 EASY Steps | Python + SQL + Power BI"** by Amlan Mohanty on YouTube. *(Edit this line to describe what you changed or added yourself.)*

## Author
Name: Tanzim Alam
Email: tanzimalam2001@gmail.com
LinkedIn:https://www.linkedin.com/in/tanzim-alam-41070723b/
