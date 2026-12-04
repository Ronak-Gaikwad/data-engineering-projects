# Databricks E-commerce Lakehouse Project

## Project Overview

This project demonstrates an end-to-end E-commerce Data Engineering pipeline using Databricks, PySpark, and SQL.

The project follows the Medallion Architecture (Bronze, Silver, and Gold) to organize data processing, transformation, data quality validation, and business analytics.

## Technologies Used

- Databricks
- Apache Spark
- PySpark
- SQL
- Delta Lake
- Unity Catalog
- Medallion Architecture

## Project Architecture

The project follows three layers:

### 1. Bronze Layer
- Raw data ingestion.
- Initial data storage.

### 2. Silver Layer
- Data cleaning and transformation.
- Data quality validation.
- Handling invalid and duplicate records.

### 3. Gold Layer
- Business-level aggregations.
- Sales analytics by city.
- Preparation of analytical datasets.

## Project Notebooks

| Notebook | Description |
|---|---|
| 01_Data_Ingestion | Raw data ingestion |
| 02_Data_Transformation | Data transformation |
| 03_Silver_Layer | Silver layer processing |
| 04_Gold_Layer | Gold layer aggregations |
| 05_SQL_Analytics | SQL-based business analytics |

## Data Quality Checks

The project includes checks for:

- Duplicate orders
- NULL Order IDs
- NULL Cities
- Invalid Quantity
- Invalid Price
- Invalid Revenue

## SQL Analytics

Business analytics performed using SQL include:

- Sales analysis by city
- Top 3 revenue-generating cities
- Total orders and revenue
- Average Order Value (AOV)
- Average Selling Price
- City revenue ranking using window functions
- GROUP BY and HAVING operations

## Key Learning Outcomes

- Building a Lakehouse data pipeline.
- Working with PySpark and Spark SQL.
- Implementing Medallion Architecture.
- Performing data quality checks.
- Creating business-focused analytical datasets.
- Writing SQL queries for business insights.

## Author

Ronak Gaikwad

Data Engineering | PySpark | SQL | Databricks | AWS
