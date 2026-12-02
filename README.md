# E-Commerce Sales Data Engineering Pipeline – Medallion Architecture

## 1. Project Overview

This project focuses on building an e-commerce data pipeline using Databricks.

The main goal is to ingest raw order data, clean and transform it, and prepare it for business analysis.

I used Medallion Architecture, which has three layers:

- **Bronze Layer:** Stores raw order data.
- **Silver Layer:** Cleans, standardizes, and validates data.
- **Gold Layer:** Creates business-level summary tables.

The pipeline is developed using Lakeflow Spark Declarative Pipelines and Python (PySpark).

## 2. Business Problem

E-commerce companies receive order data containing customer details, products, prices, payment methods, and order statuses.

However, raw data may contain:

- Missing or blank values.
- Extra spaces and inconsistent text formats.
- Different date formats.
- Incorrect quantity and price values.
- Invalid order statuses.
- Records that do not meet business requirements.

These problems can affect sales reports and business decisions.

The business also needs answers to questions such as:

- Which cities generate the highest revenue?
- Which product categories perform best?
- Which products generate the most sales?
- How many orders are delivered, cancelled, or returned?
- Which payment methods are commonly used?

**Solution:** I developed a data pipeline to ingest, clean, transform, and prepare e-commerce order data for business analysis.

## 3. Project Workflow

The project follows this workflow:

**CSV Files → Auto Loader → Bronze → Silver → Gold → Business Analysis**

Each layer has a different role in preparing the data.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Databricks Free Edition | Data processing platform |
| Unity Catalog | Organizing and managing data |
| Lakeflow Spark Declarative Pipelines | Creating data pipelines |
| Auto Loader | Incremental file ingestion |
| Python / PySpark | Data transformations |
| Delta Lake | Storing processed data |
| GitHub | Managing project files |

## 5. Dataset Information

| Description | Details |
|---|---|
| Dataset | E-Commerce Orders |
| File Name | ecommerce_orders.csv |
| Total Records | 2,000 |
| Date Range | January–December 2025 |
| Cities | 8 Indian cities |
| Product Categories | 5 |

**Cities:** Mumbai, Delhi, Kolkata, Chennai, Bengaluru, Hyderabad, Pune, and Nanded.

**Categories:** Electronics, Fashion, Furniture, Home & Kitchen, and Stationery.

Each row represents an order record.

## 6. Unity Catalog Structure

I used Unity Catalog to organize the project data.

| Component | Name |
|---|---|
| Catalog | workspace |
| Schema | default |
| Volume | ecommerce_data |

**Source File Location:**

```text
/Volumes/ecommerce_sdp/ecommerce_data/landing
```

**Source File:** `ecommerce_orders.csv`

## 7. Data Pipeline

The project follows three layers:

### 7.1 Bronze Layer – Raw Data

**Table Name:** `bronze_orders_sdp`

The Bronze layer reads raw CSV files using Databricks Auto Loader.

Main activities:

- Reads CSV files from the landing folder.
- Supports incremental file ingestion.
- Preserves the original source data.
- Adds `ingestion_timestamp`.
- Captures `source_file_name`.

### 7.2 Silver Layer – Data Cleaning and Transformation

The Silver layer prepares raw order data for analysis.

**Table 1: `silver_orders_cleaned`**

The following transformations are performed:

- Removes leading and trailing spaces.
- Removes unnecessary multiple spaces.
- Standardizes customer names, cities, and product names.
- Converts payment modes into uppercase.
- Standardizes order status and category values.

**Table 2: `silver_orders_typed`**

The following transformations are performed:

- Converts blank strings into NULL values.
- Handles multiple date formats.
- Converts quantity into integer format.
- Converts unit price into decimal format.
- Uses safe casting for type conversion.
- Creates a new column called `order_amount`.

**Order Amount Calculation:**

```python
order_amount = quantity * unit_price
```

**Business Validation Rules**

The project defines the following validation rules:

1. Order ID must not be NULL or empty.
2. Order date must be valid.
3. Quantity must be greater than zero.
4. Unit price must be greater than zero.
5. Required customer, product, category, city, and payment fields must not be empty.
6. Order status must be Delivered, Shipped, Pending, Cancelled, or Returned.

Invalid records are intended to be stored separately in `silver_orders_rejected`, with rejection reasons. Valid records are intended for `silver_orders`.

### 7.3 Gold Layer – Business Summary Tables

The Gold layer prepares data for business analysis.

| Table Name | Purpose |
|---|---|
| `gold_delivered_orders` | Stores delivered order records |
| `gold_city_sales` | City-wise sales analysis |
| `gold_category_sales` | Category-wise sales analysis |
| `gold_product_sales` | Product-wise sales analysis |
| `gold_payment_analysis` | Payment method analysis |
| `gold_order_summary` | Order status and lifecycle analysis |
| `gold_sales_summary` | Overall sales KPIs |

Revenue-based analysis uses delivered orders only. Other order statuses are retained for order lifecycle analysis.

**Note:** The order summary and overall sales summary are planned tables and are not yet implemented.

## 8. Data Analysis

The Gold layer is designed to answer important business questions:

- Which city generates the highest delivered revenue?
- Which category contributes the most revenue?
- Which products sell the most?
- Which payment method generates the highest revenue?
- How many orders are delivered, cancelled, returned, or pending?

Revenue calculations and order counts must be validated against the source data before reporting final results.

## 9. Project Structure

```text
E-Commerce-Sales-Data-Engineering/
│
├── Data/
│   └── ecommerce_orders.csv
│
├── ETL_Pipeline/
│   └── Pipeline.png
│
└── transformations/
    ├── 01_bronze_layer.py
    ├── 02_silver_layer.py
    ├── gold_delivered_orders.py
    ├── gold_city_sales.py
    ├── gold_category_sales.py
    ├── gold_product_sales.py
    └── gold_payment_analysis.py
```

*Adjust the folder and file names above to match the final files in your GitHub repository.*

## 10. Current Project Status

- Bronze ingestion code prepared using Auto Loader.
- Initial Silver cleaning and standardization implemented.
- Blank-to-NULL handling and type conversion prepared.
- Final Silver tables `silver_orders` and `silver_orders_rejected` created.
- Gold aggregation code prepared for city, category, product, and payment analysis.
- Gold order summary and sales summary are pending.
- Final pipeline execution and revenue reconciliation still need confirmation.

## 11. Key Learnings

Through this project, I learned:

- How to build data pipelines using Databricks.
- How Medallion Architecture works.
- How to ingest files using Auto Loader.
- How to clean and transform data using PySpark.
- How to use Unity Catalog.
- How to create streaming tables and materialized views.
- How to apply business validation rules.
- How to prepare business-level analytical tables.

## 12. Future Improvements

- Complete all Silver data validation rules.
- Implement safe duplicate handling based on the actual order grain.
- Complete `gold_order_summary`.
- Complete `gold_sales_summary`.
- Correct and validate revenue calculations.
- Reconcile revenue across Gold tables.
- Add dashboard visualizations.
- Schedule automated pipeline execution.


**Project:** E-Commerce Sales Data Engineering Pipeline  
**Platform:** Databricks  
**Architecture:** Medallion Architecture (Bronze → Silver → Gold)
