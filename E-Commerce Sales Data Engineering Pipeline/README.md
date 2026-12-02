# E-Commerce Sales Analytics – Medallion ETL Pipeline (Databricks)

## 1. Project Overview

This project is about processing and analyzing e-commerce sales data using Databricks.

The main goal is to ingest raw order data, clean and transform it, and prepare it for business analysis.

I used **Medallion Architecture**, which has three layers:

- **Bronze Layer:** Stores raw order data.
- **Silver Layer:** Cleans and transforms the data.
- **Gold Layer:** Creates summary tables for business analysis.

I used Lakeflow Spark Declarative Pipelines with PySpark to build the data pipeline.

I also created a Databricks AI/BI Dashboard to understand sales performance, revenue, product performance, and order trends.

## 2. Business Problem

E-commerce platforms collect information about orders, customers, products, prices, cities, and payment methods.

However, raw order data may contain:

- Duplicate records.
- Missing values.
- Incorrect date formats.
- Invalid quantities.
- Negative or zero prices.
- Inconsistent text values.

These problems can affect sales reports and business decisions.

**Solution:** I built a data pipeline to ingest, clean, transform, and organize raw e-commerce data into structured tables for business analysis.

The project helps answer questions such as:

- Which cities generate the highest revenue?
- Which product categories perform best?
- Which products generate the most revenue?
- Which payment methods generate the highest revenue?
- How many orders are delivered, cancelled, or returned?
- How does revenue change every month?

## 3. Project Workflow

The project follows this workflow:

**CSV File → Auto Loader → Bronze Layer → Silver Layer → Gold Layer → AI/BI Dashboard**

Each layer has a different role in preparing the data for business analysis.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Databricks Free Edition | Data processing and development |
| Lakeflow Spark Declarative Pipelines | Creating data pipelines |
| Apache Spark | Distributed data processing |
| PySpark | Data cleaning and transformation |
| Auto Loader | Incremental CSV file ingestion |
| Delta Lake | Storing data in tables |
| Unity Catalog | Organizing and managing data |
| Databricks AI/BI | Creating interactive dashboards |
| GitHub | Managing project files |

## 5. Dataset Information

| Description | Details |
|---|---|
| Dataset | E-Commerce Orders |
| File Name | ecommerce_orders.csv |
| File Format | CSV |
| Total Records | 2,000 |
| Date Range | January–December 2025 |
| Unique Customers | 491 |
| Number of Cities | 8 |
| Product Categories | 5 |
| Products | 12 |
| Payment Modes | 5 |

The dataset contains the following columns:

- `order_id`
- `order_date`
- `customer_id`
- `customer_name`
- `city`
- `product_name`
- `category`
- `quantity`
- `unit_price`
- `payment_mode`
- `order_status`

Each row represents an order record.

## 6. Unity Catalog and Data Storage

I used Unity Catalog to organize the project data.

| Component | Name |
|---|---|
| Catalog | `ecommerce_sdp` |
| Schema | `default` |
| Volume | `ecommerce_data` |
| Landing Folder | `landing` |

**CSV File Location:**

`/Volumes/ecommerce_sdp/ecommerce_data/landing/ecommerce_orders.csv`

## 7. Data Pipeline

The project follows three layers:

- Bronze Layer
- Silver Layer
- Gold Layer

The data is processed in this order:

**Bronze → Silver → Gold**

### 7.1 Bronze Layer – Raw Data Ingestion

**Table Name:** `bronze_orders_sdp`

The Bronze layer reads the original CSV file using Auto Loader and stores the raw data.

Main activities:

- Reads CSV files using Auto Loader.
- Uses `cloudFiles` for incremental file ingestion.
- Preserves the original business columns as strings.
- Adds `ingestion_timestamp` to record the ingestion time.
- Adds `source_file_name` to capture the source file path.

The Bronze table contains 2,000 records.

### 7.2 Silver Layer – Data Cleaning and Transformation

The Silver layer cleans the raw data and prepares it for analysis.

It contains two tables:

| Table Name | Records | Purpose |
|---|---:|---|
| `silver_orders_cleaned` | 2,000 | Stores cleaned and standardized records |
| `silver_orders_typed` | 2,000 | Stores records after type conversion and derived column creation |

The following transformations are performed:

- Removes leading and trailing spaces.
- Replaces repeated spaces with a single space.
- Standardizes customer names, cities, product names, and categories.
- Converts payment modes to uppercase.
- Standardizes order statuses.
- Converts blank values into NULL.
- Parses order dates in `dd/MM/yyyy` and `yyyy-MM-dd` formats.
- Converts quantity into INTEGER format.
- Converts unit price into DECIMAL(12,2).
- Calculates order amount.

**Formula:**

`order_amount = quantity × unit_price`

The Silver layer uses safe parsing and casting to handle invalid date and numeric values.

### 7.3 Gold Layer – Business Summary Tables

The Gold layer contains four tables for business analysis.

| Table Name | Records | Purpose |
|---|---:|---|
| `gold_delivered_orders` | 1,249 | Stores delivered order records |
| `gold_city_sales` | 9 | City-wise sales analysis, including a NULL-city group |
| `gold_category_sales` | 5 | Category-wise sales analysis |
| `gold_product_sales` | 12 | Product-wise sales analysis |

These tables are designed to support:

- Delivered order analysis.
- City-wise revenue analysis.
- Category-wise sales analysis.
- Product-wise sales analysis.
- Average order value.
- Total units sold.
- Revenue rankings.

Revenue analysis focuses on Delivered orders.

**Note:** The current Gold tables have some calculation limitations. The city table uses unit price instead of order amount, the category table has NULL revenue and AOV, and the product table does not currently contain a revenue column. These are documented as areas for future improvement.

## 8. Data Quality Results

I analyzed the Silver typed table to identify data quality issues.

| Check | Records / Count |
|---|---:|
| Total Records | 2,000 |
| Duplicate Order IDs | 20 IDs (20 extra rows) |
| Missing Order Dates | 27 |
| Missing Customer Names | 17 |
| Missing Cities | 15 |
| Missing Payment Modes | 12 |
| Missing Unit Prices / Order Amounts | 6 |
| Zero or Negative Quantities | 4 |
| Zero or Negative Prices | 4 |
| Auto Loader Rescued Records | 0 |

Additional observations:

- The duplicate order IDs were identified as exact duplicate records.
- Invalid dates could not be parsed using the supported date formats.
- The source file had no Auto Loader rescued records.
- Some data quality issues may affect the same records.

## 9. Data Reconciliation and Gold Validation

I compared the Gold tables with calculations from `silver_orders_typed`.

The Silver typed table is currently the source used for revenue calculations.

| Table | Validation Observation |
|---|---|
| `gold_delivered_orders` | Record count matches, but columns are still STRING |
| `gold_city_sales` | Revenue uses `SUM(unit_price)` instead of `SUM(order_amount)` |
| `gold_category_sales` | Revenue and average order value are NULL |
| `gold_product_sales` | Revenue column is missing; ranking is based on order count |

The revenue calculation used for analysis is:

`Total Revenue = SUM(order_amount)`

The delivered revenue calculated from `silver_orders_typed` is **$6,018,398.59**.

These validation observations help identify areas for improvement in the Gold layer.

## 10. Dashboard

I created a Databricks AI/BI Dashboard named:

**E-Commerce Sales Analytics | Gold Layer Dashboard**

The dashboard contains four pages with global filters and interactive visualizations.

The dashboard includes:

- Sales and revenue KPIs.
- Delivery and cancellation performance.
- Monthly sales trends.
- City-wise sales performance.
- Category-wise and product-wise performance.
- Payment method analysis.
- Top and Bottom-N charts.

The dashboard uses the Silver typed data for its revenue calculations because the current Gold revenue aggregations have calculation limitations.

## 11. Key Business Insights

The following insights were calculated using `silver_orders_typed`.

### Overall Sales Performance

| KPI | Value |
|---|---:|
| Total Order Records | 2,000 |
| Delivered Orders | 1,249 |
| Delivery Rate | 62.45% |
| Delivered Revenue | $6,018,398.59 |
| Average Order Value | $4,830.18 |
| Units Sold | 3,772 |

### Important Business Insights

**1. Furniture – Highest Revenue**

Furniture generated approximately $1.74M in delivered revenue from 105 order records. It had the highest revenue among the five categories.

**2. Office Chair – Top-performing Product**

Office Chair generated approximately $1.74M, representing around 29% of delivered revenue.

**3. Electronics – Highest Order Volume**

Electronics recorded 414 delivered orders and approximately $1.15M in revenue.

**4. City-wise Revenue**

Mumbai generated the highest delivered revenue at approximately $833K, followed by Nanded at approximately $832K.

Chennai recorded the lowest delivered revenue at approximately $654K.

**5. Monthly Revenue Trend**

August recorded the highest delivered revenue at approximately $670K, while June recorded the lowest at approximately $390K.

**6. Payment Method Analysis**

| Payment Mode | Delivered Orders | Revenue |
|---|---:|---:|
| Net Banking | 256 | $1,388,829 |
| Cash on Delivery | 260 | $1,256,502 |
| UPI | 248 | $1,206,855 |
| Credit Card | 263 | $1,153,629 |
| Debit Card | 215 | $977,928 |

Net Banking generated the highest revenue and had the highest average order value.

**7. Cancellation and Return Analysis**

Cancelled orders represented approximately $741K, while returned orders represented approximately $492K in order value.

Together, they account for approximately $1.23M in order value.

**8. City Revenue Distribution**

Revenue was distributed across all eight cities, ranging from approximately $654K to $833K. No single city dominated the overall revenue.

**9. Product Performance**

The top five products by delivered revenue were:

- Office Chair – $1,738,511
- Coffee Maker – $1,144,351
- Running Shoes – $986,766
- Bluetooth Headphones – $533,028
- Backpack – $399,426

**10. Data Quality Impact**

The dataset contains 20 duplicate order IDs, 27 missing order dates, and invalid quantity and price values. These issues should be addressed to improve reporting accuracy.

## 12. How to Run the Project

1. Open your Databricks workspace.
2. Open Unity Catalog.
3. Select the `ecommerce_sdp` catalog.
4. Open the `default` schema.
5. Place the source CSV file inside the landing folder.
6. Open the Lakeflow Spark Declarative Pipeline.
7. Run the pipeline.
8. Verify the Bronze, Silver, and Gold tables.
9. Open the AI/BI Dashboard to view the analysis.

New CSV files placed in the landing folder can be discovered by Auto Loader during subsequent pipeline updates.

## 13. Key Learnings

Through this project, I learned:

- How to work with Databricks.
- How to use Unity Catalog and Volumes.
- How Medallion Architecture works.
- How to ingest CSV files using Auto Loader.
- How to create pipelines using Lakeflow Spark Declarative Pipelines.
- How to clean and transform data using PySpark.
- How to handle missing values and convert data types.
- How to calculate derived columns.
- How to create business summary tables.
- How to validate Gold tables against Silver data.
- How to analyze sales data using dashboards.

## 14. Future Improvements

- Implement duplicate handling.
- Add complete data validation rules.
- Improve Gold city-wise revenue calculations.
- Improve Gold category-wise revenue and AOV calculations.
- Add revenue and revenue-based ranking to the Gold product table.
- Build a Gold payment analysis table.
- Add order summary and overall sales summary tables.
- Perform complete data reconciliation.
- Verify dashboard KPIs against improved Gold tables.
- Explore automated pipeline scheduling.

## Author

**Sandhyarani Lingampelly**

Data Engineering and Analytics Project using Databricks.
