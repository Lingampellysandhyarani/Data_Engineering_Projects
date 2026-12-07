# 🏥 Hospital Patient Flow & Billing Analytics
### End-to-End Data Engineering Project

**Databricks | PySpark | Delta Lake | Lakeflow Spark Declarative Pipelines | Medallion Architecture | Databricks Workflows | AI/BI Dashboard**

## 📌 Project Overview

This project focuses on building an end-to-end data engineering solution for a multi-branch hospital group operating across Pune, Mumbai and Bengaluru.

The hospital stores patient information, appointments, admissions and billing records in separate CSV files. Managing these datasets independently makes it difficult to monitor patient flow, hospital bed utilization, doctor workloads and billing collections.

To address these challenges, this project implements an automated data pipeline using Databricks, PySpark and Delta Lake. The pipeline processes raw data through Bronze, Silver and Gold layers and delivers business insights through an interactive Databricks AI/BI Dashboard.

## 🎯 Business Objectives

- Analyze patient appointments, waiting times and no-show rates.
- Monitor doctor workloads and consultation performance.
- Track hospital admissions, bed utilization and length of stay.
- Analyze billing, insurance coverage and outstanding payments.
- Identify and handle duplicate, missing and invalid records.
- Build reliable analytics tables for business reporting.

## 📂 Source Data

The project uses four synthetic CSV datasets covering January to June 2026.

| Dataset | Records | Description |
|---|---:|---|
| patients.csv | 606 | Patient master information |
| appointments.csv | 3,008 | Outpatient appointments |
| admissions.csv | 704 | Inpatient admissions |
| billing.csv | 2,800 | Hospital billing records |

**Total Source Records: 7,118**

## 🏗️ Solution Architecture

The project follows the Medallion Architecture with three data processing layers.

![Hospital Patient Flow Pipeline Architecture](Pipeline.png)

### 1. Bronze Layer – Raw Data Ingestion

- Ingested four CSV files using Databricks Auto Loader.
- Preserved original source records without applying transformations.
- Added ingestion timestamp and source file name.
- Stored raw data as Delta streaming tables.

### 2. Silver Layer – Data Cleaning & Validation

- Removed leading and trailing spaces.
- Standardized text values and date formats.
- Converted timestamps and numerical fields.
- Identified duplicate records and invalid values.
- Applied data quality validation rules.
- Separated valid and rejected records with rejection reasons.

### 3. Gold Layer – Business Analytics

Created four analytical tables:

| Gold Table | Business Purpose |
|---|---|
| gold_appointment_performance | Appointment trends, waiting times and no-shows |
| gold_doctor_workload | Doctor performance and consultation analysis |
| gold_bed_utilization | Hospital admissions and bed utilization |
| gold_billing_summary | Billing, insurance and payment collections |

## 📊 Dashboard – Hospital Analytics

Developed a three-page interactive dashboard using Databricks AI/BI Dashboard.

### Page 1: Appointment Experience
- Total Appointments
- Completed Appointments
- No-show Rate
- Average Waiting Time
- Daily Appointment Trends
- No-show Rate by Department
- Average Waiting Time by Branch

### Page 2: Doctors and Bed Utilization
- Total Doctors
- Average Consultation Minutes
- Total Admissions
- Average Length of Stay
- Doctor Workload
- Admissions by Ward Type
- Length of Stay by Ward Type

### Page 3: Billing and Collections
- Total Billed Amount
- Insurance Covered
- Patient Paid
- Outstanding Amount
- Collection Rate
- Billing Trends
- Outstanding Amount by Branch
- Collection Rate by Insurance Type

## 💡 Key Business Insights

Based on the supplied dataset's expected validation results:

- 2,958 valid appointments were identified.
- The overall no-show rate was 10.31%.
- Mumbai recorded the highest no-show rate at 12.58%.
- Average patient waiting time was 18.45 minutes.
- A total of 676 valid admissions were identified.
- Average hospital stay was 84.9 hours.
- Total billing amount was 42,389,839.91.
- Outstanding payment amount was 4,512,295.31.
- Overall collection rate was 89.36%.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Databricks | Data engineering platform |
| Python | Pipeline development |
| PySpark | Data processing and transformation |
| Delta Lake | Reliable data storage |
| Auto Loader | Automated CSV ingestion |
| Lakeflow Spark Declarative Pipelines | Pipeline development |
| Medallion Architecture | Layered data processing |
| Databricks Workflows | Pipeline orchestration |
| Databricks AI/BI Dashboard | Business reporting |

## 🚀 Project Outcome

This project demonstrates an end-to-end data engineering workflow, starting from raw healthcare datasets and progressing through ingestion, data cleaning, validation, transformation and business analytics.

It provides a structured approach to improving data quality, monitoring hospital operations and supporting data-driven business decisions.

**Project Domain:** Healthcare Analytics  
**Project Type:** End-to-End Data Engineering  
**Platform:** Databricks
