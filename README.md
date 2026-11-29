# SQL Data Warehouse Analytics (PostgreSQL)

Exploratory data analysis (EDA) and reusable reporting views built in **PostgreSQL** on top of a Gold-layer star schema (`gold.fact_sales`, `gold.dim_customers`, and `gold.dim_products`).

---

## Data Model & Schema
All queries operate against the `gold` schema using a star-schema architecture:
* **Fact Table:** `gold.fact_sales` (`order_number`, `product_key`, `customer_key`, `order_date`, `sales_amount`, `quantity`, `price`)
* **Dimension Tables:**
  * `gold.dim_customers` (`customer_key`, `customer_number`, `first_name`, `last_name`, `birthdate`)
  * `gold.dim_products` (`product_key`, `product_name`, `category`, `subcategory`, `cost`)

---

## Script Breakdown (`data_with_baraa_portfolio_project.sql`)

### 1. Monthly Sales Overview
Aggregates monthly performance across valid order dates (`order_date IS NOT NULL`) using `DATE_TRUNC('month', order_date)`:
* **Metrics:** `total_sales`, `total_customers` (distinct count), and `total_quantity`.

### 2. Cumulative & Moving Metrics Over Time
Uses a monthly subquery combined with SQL window functions to track long-term revenue growth and pricing trends:
* **`running_total_sales`:** Cumulative revenue calculated via `SUM(total_sales) OVER (ORDER BY order_date)`.
* **`moving_average_price`:** Running average of monthly unit prices via `ROUND(AVG(avg_price) OVER (ORDER BY order_date)::numeric, 2)`.

### 3. Yearly Product Performance Analysis
Uses a CTE (`yearly_product_sales`) and partitioned window functions (`PARTITION BY product_name`) to benchmark each product's annual revenue:
* **Historical Benchmark:** Compares `current_sales` against the product's all-time annual average (`average_sales`), computing variance (`diff_avg`) and classifying performance (`Above Avg`, `Below Avg`, `Avg`).
* **Year-over-Year (YoY) Comparison:** Uses `LAG(current_sales) OVER (PARTITION BY product_name ORDER BY order_year)` to compute prior-year sales (`py_sales`), YoY variance (`diff_py`), and directional trend (`Increase`, `Decrease`, `No Change`).

### 4. Customer Report View (`gold.report_customer`)
A multi-CTE reporting view (`base_query` $\rightarrow$ `customer_aggregations`) consolidating customer behavior and lifetime KPIs:
* **Demographic & Behavioral Segmentation:**
  * `age_groups`: `Under 20`, `20-29`, `30-39`, `40-49`, `50 and above` (derived via `AGE(CURRENT_DATE, birthdate)`).
  * `customer_segment`:
    * **VIP:** `lifespan >= 12` months and `total_sales > 5000`
    * **Regular:** `lifespan >= 12` months and `total_sales <= 5000`
    * **New:** `lifespan < 12` months
* **Aggregated Metrics & KPIs:** `total_orders`, `total_sales`, `total_quantity`, `total_products`, `lifespan` (months between first and last order), `recency` (months since `last_order_date`), `avg_order_value` (AOV), and `avg_monthly_spend` (with zero-division protection).

### 5. Product Report View (`gold.report_products`)
A multi-CTE reporting view (`base_query` $\rightarrow$ `product_aggregations`) evaluating product-level revenue and velocity:
* **Revenue Tier Segmentation (`product_segment`):**
  * **High-Performer:** `total_sales > 50000`
  * **Mid-Range:** `total_sales` between `10000` and `50000`
  * **Low-Performers:** `total_sales < 10000`
* **Aggregated Metrics & KPIs:** `lifespan` (months), `last_sale_date`, `recency_in_months`, `total_orders`, `total_sales`, `total_quantity`, `total_customers`, `avg_selling_price` (`AVG(sales_amount / NULLIF(quantity, 0))`), `avg_order_revenue` (AOR), and `avg_monthly_revenue` (with zero-division protection).

---

## Key PostgreSQL Techniques Demonstrated
* **Multi-Stage CTEs & Views:** Modularizing data preparation, aggregation, and KPI derivation into `CREATE OR REPLACE VIEW` objects.
* **Window Functions:** Cumulative sums, moving averages, partitioned averages, and `LAG()` for YoY comparisons.
* **PostgreSQL Date & Type Handling:** `DATE_TRUNC()`, `AGE()` + `EXTRACT()` for exact month-interval math, `NULLIF()` for safe division, and explicit `::numeric` / `::int` casting to prevent integer truncation.
