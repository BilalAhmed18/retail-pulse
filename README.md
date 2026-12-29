# Retail Pulse – End-to-End Data Engineering & Analytics Project Using Databricks

An End-to-End Data Engineering & Analytics Project Using **Databricks**, **PySpark**, **Delta Lake**, and **GitHub Actions**. It simulates incoming retail orders, processes them through a Medallion Architecture, applies data quality checks, and prepares business-ready datasets for reporting.

## Project Overview

Retail Pulse simulates an online retail business receiving orders from different Indian cities. Python generates order data in JSON files, including duplicate and invalid records, which are incrementally processed in Databricks.

The project demonstrates how raw data can be transformed into reliable datasets for business reporting and analysis.

## Architecture

```text
Python Order Generator
        |
        v
Unity Catalog Volume
   (JSON Files)
        |
        v
Databricks Auto Loader
        |
        v
Bronze Layer
   (Raw Orders)
        |
        v
Silver Layer
 (Cleaned and Validated)
        |
        +------> Quarantine Table
        |
        v
Gold Layer
 (Business Aggregations)
        |
        v
Databricks SQL Dashboard
```

## Technologies Used

- **Databricks:** Data engineering and pipeline development
- **PySpark:** Data transformation and processing
- **Delta Lake:** Reliable data storage
- **Auto Loader:** Incremental file ingestion
- **Unity Catalog:** Data organization and governance
- **SQL:** Data analysis and reporting
- **Python:** Order data generation
- **Git & GitHub:** Version control
- **GitHub Actions:** CI/CD automation
- **YAML:** Databricks Asset Bundles configuration

## Data Pipeline

### 1. Data Generation

- Created a Python-based order generator.
- Generated JSON files containing retail order events.
- Included invalid records and duplicate events to simulate real-world data quality challenges.
- Stored generated files in a Unity Catalog Volume.

*Note: This project simulates streaming through periodically generated files. It does not use a live Kafka connection.*

### 2. Bronze Layer

- Used Databricks Auto Loader to incrementally ingest JSON files.
- Created the `bronze_orders` streaming table.
- Captured source file names and ingestion timestamps for traceability.

### 3. Silver Layer

- Converted raw columns into appropriate data types using `try_cast`.
- Removed duplicate orders using `order_id` and a one-hour watermark.
- Applied data quality rules to validate order IDs, customers, quantities, prices, and timestamps.
- Calculated order amounts and order dates.
- Stored rejected records separately in a quarantine Delta table.

### 4. Gold Layer

Created six materialized views for business reporting:

| Materialized View | Purpose |
|---|---|
| `gold_sales_per_minute` | Sales and revenue over time |
| `gold_sales_by_category` | Sales performance by product category |
| `gold_top_products` | Top-performing products |
| `gold_sales_by_city` | Sales performance by city |
| `gold_sales_by_segment` | Customer segment analysis |
| `gold_data_quality` | Valid orders, rejected orders, and rejection rate |

## Data Quality and Validation

Implemented automated validation checks to assess:

- Data availability
- Duplicate order IDs
- Invalid records in the Silver layer
- Reconciliation between Bronze, Silver, and quarantine records
- Rejection rate
- Data freshness
- Gold and Silver revenue reconciliation
- Gold and Silver order-count reconciliation

Validation results are stored in `dq_check_results`.

## Dashboard

Created a Databricks SQL dashboard named **Retail Pulse Live Sales** to monitor sales performance and data quality.

Dashboard analysis includes:

- Revenue trends
- Top products
- Customer segment revenue
- City and category performance
- Data quality metrics
- Rejected records and validation history

## Workflow Automation and CI/CD

- Configured Databricks Jobs to run order generation, pipeline processing, and data validation in sequence.
- Added task dependencies and retry handling.
- Defined pipeline and job resources using Databricks Asset Bundles.
- Configured GitHub Actions to validate Python code and bundle configuration.
- Automated deployment to Databricks when changes are pushed to the main branch.

The final Asset Bundle job contains three tasks: order generation, pipeline execution, and validation. Dashboard refresh is performed separately.

## Repository Structure

```text
retail-pulse/
│
├── source/
│   ├── setup notebook
│   ├── order generator
│   ├── validation notebook
│   └── pipeline/
│       └── retail pipeline
│
├── resources/
│   ├── retail.yml
│   └── job.yml
│
├── databricks.yml
│
└── .github/
    └── workflows/
        └── deploy.yml
```

## Key Learning Outcomes

- Building an end-to-end data pipeline in Databricks.
- Working with Bronze, Silver, and Gold layers.
- Incremental ingestion using Auto Loader.
- Handling duplicate and invalid records.
- Implementing data quality checks and quarantine handling.
- Creating materialized views for business reporting.
- Orchestrating workflows using Databricks Jobs.
- Automating deployment with GitHub Actions and Databricks Asset Bundles.

## Project Scope

This is a learning and portfolio project built using Databricks Free Edition. File-based ingestion is used to simulate incoming events instead of connecting to Kafka. SCD Type 2 is not implemented in the current version.

