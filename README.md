# Product & Category Performance Analysis (PostgreSQL)

## 📌 Project Overview
This project analyzes retail sales data across four core relational tables (`customers`, `categories`, `products`, and `orders`) using **PostgreSQL** and **pgAdmin 4**. The goal is to evaluate product revenue drivers, track month-over-month category growth, identify cross-selling opportunities, and build production-ready reporting views for business intelligence dashboards.

## 🎯 Business Questions Answered
1. **Top Revenue Drivers:** Which products generate the top 20% of revenue within each category (Pareto analysis)?
2. **Growth & Seasonality:** How does monthly revenue trend across categories, and what is the Month-over-Month (MoM) growth rate?
3. **Underperforming Inventory:** Which products have high order volume but low profit margins, or zero sales in the last 90 days?
4. **Market Basket Affinity:** Which products are most frequently purchased together in the same order?

## 🗂️ Database Schema & Architecture
The relational model consists of four normalized tables:
* **`customers`**: Customer demographics and registration details (`customer_id` PK).
* **`categories`**: Product category classifications (`category_id` PK).
* **`products`**: SKU-level details, pricing, and category mapping (`product_id` PK, `category_id` FK).
* **`orders`**: Transaction records linking customers and products (`order_id` PK, `customer_id` FK, `product_id` FK).

*(Optional: Insert a screenshot of your pgAdmin 4 ERD diagram here)*

## 🛠️ Technical Skills Demonstrated
* **Data Cleaning & Validation:** Handled missing values, standardized text formatting, and enforced primary/foreign key constraints.
* **Advanced SQL Queries:** Leveraged Common Table Expressions (CTEs), Window Functions (`RANK()`, `DENSE_RANK()`, `LAG()`, `SUM() OVER()`), and self-joins.
* **Reporting Layer:** Built reusable `VIEW` and `MATERIALIZED VIEW` objects to serve clean data directly to BI tools.
* **Performance Optimization:** Used `EXPLAIN ANALYZE` and created B-tree indexes on foreign keys and order dates to reduce query execution time.

## 📂 Repository Structure
```text
├── sql/
│   ├── 01_schema_and_cleaning.sql       # Table constraints, data type casting, null handling
│   ├── 02_category_growth_trends.sql    # MoM growth rates and 3-month moving averages
│   ├── 03_product_ranking_pareto.sql    # Top products per category & cumulative revenue share
│   ├── 04_market_basket_analysis.sql    # Product pairing frequency via self-joins
│   └── 05_reporting_views.sql           # Production views and indexing for BI consumption
├── assets/
│   └── erd_diagram.png                  # Database entity-relationship diagram
└── README.md
