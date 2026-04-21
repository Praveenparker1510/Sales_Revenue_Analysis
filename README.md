# 📊 Sales Revenue Analytics

> End-to-end sales data analysis pipeline — from raw CSV to interactive Power BI dashboard — using Python, PostgreSQL, and SQL.

---

## 🗂️ Table of Contents

- [Project Overview](#project-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Dataset Summary](#dataset-summary)
- [Exploratory Data Analysis](#exploratory-data-analysis)
- [SQL Analytics](#sql-analytics)
- [Power BI Dashboard](#power-bi-dashboard)
- [Business Recommendations](#business-recommendations)
- [Getting Started](#getting-started)

---

## Project Overview

This project delivers a **complete, end-to-end sales revenue analysis** covering:

1. **Data Ingestion & Cleaning** — Python + pandas
2. **Feature Engineering** — Age group segmentation via quartile binning
3. **Database Integration** — SQLAlchemy → PostgreSQL
4. **SQL Analytics** — 8 business-driven queries
5. **Visualisation** — Interactive Power BI dashboard

The goal is to extract actionable business intelligence from transactional retail sales data across products, customers, channels, and sales representatives.

---

## Tech Stack

| Layer | Tool |
|---|---|
| Data Processing | Python 3, pandas |
| Database | PostgreSQL |
| ORM / Connector | SQLAlchemy, psycopg2 |
| Analytics | SQL (PostgreSQL dialect) |
| Visualisation | Power BI Desktop |
| Notebook | Jupyter Notebook |

---

## Project Structure

```
sales-revenue-analytics/
│
├── sales_revenue.ipynb          # Full EDA + DB integration notebook
├── sales_revenue_sql.sql        # All 8 SQL analytical queries
├── Sales_Dashboard.pbix         # Power BI dashboard file
├── sales_revenue.csv            # Raw dataset (not tracked in git)
└── README.md
```

---

## Dataset Summary

The dataset `sales_revenue.csv` contains transactional retail sales records. Each row represents a single customer order.

| Column | Type | Description |
|---|---|---|
| `order_id` | Integer | Unique transaction identifier |
| `order_date` | Date | Date the order was placed |
| `customer_id` | Integer | Unique customer identifier |
| `gender` | Categorical | Male / Female / Non-binary |
| `age` | Integer | Customer age |
| `product` | String | Product name |
| `category` | String | Product category |
| `sales_channel` | Categorical | Online or Offline |
| `sales_rep` | String | Name of the sales representative |
| `quantity` | Integer | Units purchased |
| `unit_price` | Float | Price per unit |
| `discount` | Float | Discount applied (0 if none) |
| `revenue` | Float | Total order revenue |
| `profit` | Float | Profit on the order |

**Engineered Feature:** `age_group` — customers bucketed into four quartile-based cohorts: `Young Adults`, `Adults`, `Middle-aged`, `Seniors`.

---

## Exploratory Data Analysis

All EDA steps are documented in [`sales_revenue.ipynb`](./sales_revenue.ipynb).

### Steps Covered

#### 1. Data Loading
```python
import pandas as pd
df = pd.read_csv('sales_revenue.csv')
df.head()
```

#### 2. Initial Exploration
```python
df.info()
df.describe(include='all')
```

#### 3. Missing Data Handling
```python
df.isnull().sum()
```

#### 4. Column Standardisation
```python
df.columns = df.columns.str.lower()
```

#### 5. Feature Engineering
```python
labels = ["Young Adults", "Adults", "Middle-aged", "Seniors"]
df['age_group'] = pd.qcut(df['age'], q=4, labels=labels)
```

#### 6. Data Consistency Check
```python
df.drop_duplicates(inplace=True)
df = df[df["quantity"] > 0]
df["order_date"] = pd.to_datetime(df["order_date"])
```

#### 7. Database Integration
```python
from sqlalchemy import create_engine

engine = create_engine("postgresql+psycopg2://postgres:root@localhost:5432/sales_revenue")
df.to_sql("sales", engine, if_exists="replace", index=False)
```

---

## SQL Analytics

All queries are in [`sales_revenue_sql.sql`](./sales_revenue_sql.sql).

| # | Question |
|---|---|
| Q1 | Total revenue by gender |
| Q2 | Customers who spend above average |
| Q3 | Top 5 products by highest profit |
| Q4 | Average purchase amount — Online vs Offline |
| Q5 | Revenue and average spend by sales representative |
| Q6 | Top 5 products with highest discount purchase % |
| Q7 | Top 3 most purchased products within each category |
| Q8 | Revenue contribution by age group |

### Sample Queries

**Q3 — Top 5 Products by Profit**
```sql
SELECT   product, ROUND(SUM(profit::NUMERIC), 2) AS profit
FROM     sales
GROUP BY product
ORDER BY SUM(profit) DESC
LIMIT    5;
```

**Q7 — Top 3 Products per Category (Window Function)**
```sql
WITH item_counts AS (
    SELECT category, product,
           COUNT(order_id) AS total_orders,
           ROW_NUMBER() OVER (
               PARTITION BY category
               ORDER BY COUNT(order_id) DESC
           ) AS item_rank
    FROM   sales
    GROUP  BY category, product
)
SELECT item_rank, category, product, total_orders
FROM   item_counts
WHERE  item_rank <= 3;
```

---

## Power BI Dashboard

The dashboard file [`Sales_Dashboard.pbix`](./Sales_Dashboard.pbix) connects directly to the PostgreSQL `sales` table.

![Sales Revenue Dashboard](./dashboard_preview.png)

### Visuals Included

- **KPI Cards** — Total Customers (5K), Average Revenue ($119.67K), Average Profit (41.94K)
- **Donut Chart** — % of Customers by Sales Channel (Online 50.4% vs Offline 49.6%)
- **Bar Charts** — Revenue by Category, Sales by Product, Revenue by Age Group
- **Slicers** — Category, Gender, Age Group, Product

### Connection Setup

```
Server:   localhost
Port:     5432
Database: sales_revenue
Table:    sales
Mode:     Import / DirectQuery
```

---

## Business Recommendations

| # | Recommendation |
|---|---|
| 1 | **Prioritise high-profit SKUs** — Electronics (Laptops, Headsets, Smartwatches) drive the highest margins |
| 2 | **Invest in Online channel** — Higher average order value ($287) vs Offline ($264) |
| 3 | **Review accessory discounting** — Discount rates of 76–85% may be eroding margins |
| 4 | **Retain Adults & Middle-aged cohorts** — They contribute 58%+ of total revenue |
| 5 | **Scale top sales rep techniques** — Document and share best practices team-wide |
| 6 | **Launch a VIP loyalty programme** — High-value customers deserve exclusive rewards |
| 7 | **Gender-segmented campaigns** — Female customers show slightly higher revenue contribution |
| 8 | **Automate dashboard refresh** — Set weekly KPI threshold alerts in Power BI |

---

## Getting Started

### Prerequisites

- Python 3.8+
- PostgreSQL 13+
- Power BI Desktop
- Jupyter Notebook

### Setup

**1. Clone the repository**
```bash
git clone https://github.com/your-username/sales-revenue-analytics.git
cd sales-revenue-analytics
```

**2. Install Python dependencies**
```bash
pip install pandas sqlalchemy psycopg2-binary jupyter
```

**3. Set up PostgreSQL**
```bash
# Create database
psql -U postgres -c "CREATE DATABASE sales_revenue;"
```

**4. Run the notebook**
```bash
jupyter notebook sales_revenue.ipynb
```
Execute all cells — this loads and cleans the data, then pushes it to PostgreSQL.

**5. Run SQL queries**

Open `sales_revenue_sql.sql` in pgAdmin, DBeaver, or psql and execute the queries against the `sales_revenue` database.

**6. Open the dashboard**

Open `Sales_Dashboard.pbix` in Power BI Desktop. Update the PostgreSQL connection credentials if needed under **Home → Transform Data → Data Source Settings**.

---

> Built with Python, PostgreSQL & Power BI
