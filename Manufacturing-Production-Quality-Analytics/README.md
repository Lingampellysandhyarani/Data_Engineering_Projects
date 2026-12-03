# Manufacturing Production & Quality Analytics

### End-to-End Data Engineering Project

**Technologies:** Databricks | PySpark | Delta Lake | Auto Loader | Lakeflow Spark Declarative Pipelines | Medallion Architecture | AI/BI Dashboard

---

## 1. Project Overview

Manufacturing companies generate data related to production, machines, product quality, and machine downtime.

Analyzing this information is important to understand factory performance, production efficiency, and quality issues.

In this project, I developed an end-to-end data engineering pipeline using Databricks and PySpark to ingest, clean, validate, and transform raw manufacturing data into analytics-ready datasets.

The project follows Medallion Architecture with Bronze, Silver, and Gold layers. The final Gold datasets are used to build an interactive Databricks AI/BI Dashboard.

## 2. Business Problem

The company maintains manufacturing information in separate CSV files. The raw data may contain missing values, duplicate records, incorrect data types, and invalid values.

Analyzing this data directly can lead to inaccurate business reports.

The company needs a reliable data pipeline to understand:

- Daily production output.
- Machine performance and efficiency.
- Product quality and defect rates.
- Machine downtime and its reasons.

**Solution:** Build a structured data pipeline that transforms raw manufacturing data into clean and reliable datasets for business analysis.

## 3. Project Objectives

- Ingest manufacturing data into Databricks.
- Store raw data in the Bronze layer.
- Clean and validate data in the Silver layer.
- Identify missing, duplicate, and invalid records.
- Separate validated, clean, and rejected records.
- Create aggregated Gold tables.
- Build a pipeline using Lakeflow Spark Declarative Pipelines.
- Develop an interactive AI/BI Dashboard.

## 4. Source Datasets

The project uses four CSV files.

| Dataset | Description |
|---|---|
| `machines.csv` | Machine details, factory information, and production capacity |
| `production.csv` | Production dates, products, quantities, and machine running time |
| `quality_inspections.csv` | Inspected units, defective units, good units, and defect types |
| `machine_downtime.csv` | Machine stoppages, downtime duration, and maintenance requirements |

### Dataset Relationships

- `machine_id` connects Machines with Production and Machine Downtime.
- `production_id` connects Production with Quality Inspections and Machine Downtime.

These relationships help analyze manufacturing operations across different datasets.

## 5. Technology Stack and Architecture

| Technology | Purpose |
|---|---|
| Databricks | Cloud data engineering platform |
| PySpark | Data processing and transformation |
| Auto Loader | Automatic file ingestion |
| Delta Lake | Reliable data storage |
| Medallion Architecture | Organizes data into three layers |
| Lakeflow Spark Declarative Pipelines | Manages pipeline transformations |
| AI/BI Dashboard | Manufacturing data visualization |

### Project Architecture

**CSV Files → Auto Loader → Bronze → Silver → Gold → AI/BI Dashboard**

The project follows three processing layers:

- **Bronze:** Stores raw source data.
- **Silver:** Cleans, validates, and standardizes data.
- **Gold:** Contains aggregated, business-ready datasets.

## 6. Bronze Layer – Raw Data Ingestion

### What We Did

Ingested the four manufacturing CSV files into Databricks using Auto Loader.

### Why We Did It

To preserve original source data and maintain information about where and when records were received.

### Processing

- Used Auto Loader with `cloudFiles`.
- Read CSV files from the Databricks landing Volume.
- Preserved original values as strings.
- Added ingestion timestamps and source file information.
- Stored the data as Delta tables.

### Bronze Tables

| Table Name | Description |
|---|---|
| `bronze_machines` | Raw machine data |
| `bronze_production` | Raw production data |
| `bronze_quality_inspections` | Raw inspection data |
| `bronze_machine_downtime` | Raw downtime data |

**Output:** Four Bronze tables containing raw manufacturing data.

## 7. Silver Layer – Data Cleaning and Validation

### What We Did

Transformed raw Bronze data into clean and reliable datasets by applying data cleaning, standardization, type conversion, and validation.

### Why We Did It

Raw data may contain missing identifiers, duplicate records, invalid dates, negative quantities, and incorrect values.

These issues must be identified before performing business analysis.

### Processing Activities

- Removed unwanted spaces.
- Standardized text values.
- Converted columns into appropriate data types.
- Validated dates and timestamps.
- Identified missing and duplicate records.
- Checked production, quality, and downtime values.
- Separated validated, clean, and rejected records.

### Silver Processing Stages

**1. Validated Tables**

Contain records after applying initial validation rules.

**2. Clean Tables**

Contain cleaned and standardized records prepared for analysis.

**3. Rejected Tables**

Contain records that fail validation, along with reasons for rejection.

### Silver Tables – 12 Tables

| Dataset | Validated Table | Clean Table | Rejected Table |
|---|---|---|---|
| Machines | `silver_machines_validated` | `silver_machines` | `silver_machines_rejected` |
| Production | `silver_production_validated` | `silver_production` | `silver_production_rejected` |
| Quality | `silver_quality_inspections_validated` | `silver_quality_inspections` | `silver_quality_inspections_rejected` |
| Downtime | `silver_machine_downtime_validated` | `silver_machine_downtime` | `silver_machine_downtime_rejected` |

**Output:** Twelve Silver tables containing validated, cleaned, and rejected manufacturing records.

## 8. Gold Layer – Business-Level Transformations

### What We Did

Used the clean Silver datasets to create aggregated tables containing important manufacturing metrics.

### Why We Did It

Business users need summarized information rather than individual raw records. Gold tables make it easier to understand manufacturing performance and identify areas for improvement.

### Gold Tables – 4 Tables

**1. `gold_daily_production`**

- Daily production output.
- Factory-wise and product-wise production.
- Actual versus ideal production.
- Running time and downtime.

**2. `gold_machine_performance`**

- Machine-wise production.
- Machine performance percentage.
- Total running time.
- Total downtime.

**3. `gold_quality_analysis`**

- Total inspected units.
- Defective and good units.
- Defect rate percentage.
- Defect type analysis.

**4. `gold_downtime_analysis`**

- Machine-wise downtime.
- Total downtime minutes.
- Downtime reasons.
- Maintenance requirements.

**Output:** Four aggregated Gold tables ready for business reporting.

## 9. Lakeflow Spark Declarative Pipelines

### What Is It?

Lakeflow Spark Declarative Pipelines is a Databricks feature used to define and manage data pipelines.

### Why We Used It

It helps organize data transformations and manage dependencies between Bronze, Silver, and Gold datasets.

### Implementation

- Created a Lakeflow Spark Declarative Pipeline.
- Configured the manufacturing catalog and target schema.
- Added the Python pipeline source file.
- Defined Bronze, Silver, and Gold datasets.
- Ran the pipeline and monitored execution.
- Verified the resulting tables.

**Pipeline Flow:** Bronze → Silver → Gold.

## 10. Databricks AI/BI Dashboard

Created an interactive dashboard using the Gold tables to understand manufacturing performance.

### Dashboard Pages

**Page 1 – Production Overview**

- Total units produced.
- Total ideal units.
- Production trends.
- Factory-wise and product-wise production.

**Page 2 – Machine Performance**

- Machine-wise production.
- Machine performance comparison.
- Running time.
- Downtime analysis.

**Page 3 – Quality and Downtime**

- Total inspected units.
- Defective and good units.
- Defect rate.
- Defect type distribution.
- Downtime reasons.

### Dashboard Filters

Production date, factory, product category, machine, production line, defect type, and downtime reason.

## 11. Data Validation

Performed validation checks to improve data reliability.

| Validation | Purpose |
|---|---|
| Missing Value Checks | Identify incomplete records |
| Duplicate Checks | Identify repeated identifiers |
| Data Type Validation | Verify appropriate data types |
| Business Rule Validation | Check production, quality, and downtime values |
| Record Count Validation | Verify records across layers |
| Reconciliation | Compare source records with processed records |
| Gold Validation | Verify aggregated metrics against Silver data |

## 12. Final Project Deliverables

| Layer | Tables | Description |
|---|---:|---|
| Bronze | 4 | Raw manufacturing data |
| Silver | 12 | Validated, clean, and rejected data |
| Gold | 4 | Business-ready aggregated data |
| **Total** | **20** | **Manufacturing data tables** |

Additional deliverables:

- One Lakeflow Spark Declarative Pipeline.
- One Python pipeline source file.
- One Databricks AI/BI Dashboard.
- Three dashboard pages.
- Data validation and reconciliation checks.

## 13. Business Questions Answered

1. How many units were produced?
2. Which factory produced the most units?
3. Which product category has the highest production?
4. Which machines have better performance?
5. Which machines experience higher downtime?
6. What is the overall product defect rate?
7. Which defect types occur most frequently?
8. What are the major reasons for machine downtime?
9. How many records passed validation?
10. How many records were rejected?

## 14. Project Outcome

Developed an end-to-end manufacturing data engineering pipeline using Databricks, PySpark, and Delta Lake.

Transformed raw manufacturing data into clean, structured, and analytics-ready datasets using Medallion Architecture.

Created 20 data tables across Bronze, Silver, and Gold layers and developed an AI/BI Dashboard to understand production, machine performance, product quality, and downtime.

### Key Skills Demonstrated

- Databricks and PySpark.
- Auto Loader and Delta Lake.
- Medallion Architecture.
- Data cleaning and validation.
- Handling rejected records.
- Lakeflow Spark Declarative Pipelines.
- Data aggregation and transformation.
- Databricks AI/BI Dashboard development.

---

**Project Workflow**

Manufacturing CSV Files → Auto Loader → Bronze (4 Tables) → Silver (12 Tables) → Gold (4 Tables) → AI/BI Dashboard → Business Insights
