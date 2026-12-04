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

The project follows the Medallion Architecture to process E-commerce data through Bronze, Silver, and Gold layers.

```mermaid
flowchart TD
    A["E-commerce Raw Data"] --> B["Bronze Layer<br/>01_Bronze_Ingestion"]
    B --> C["Silver Layer<br/>02_Silver_Transformation"]
    C --> D["Gold Layer<br/>03_Gold_Aggregation"]
    D --> E["SQL Analytics<br/>05_SQL_Analytics"]

    F["Data Quality Validation<br/>04_Data_Quality"] -.-> C
    F -.-> D

    style B fill:#CD7F32,color:#fff
    style C fill:#A7A9AC,color:#000
    style D fill:#FFD700,color:#000
    style E fill:#2563EB,color:#fff
    style F fill:#16A34A,color:#fff
```


## Project Screenshots

### 1. Databricks Project Structure
![Project Structure](screenshots/01_project_structure.png)

### 2. Bronze Layer - Data Ingestion
![Bronze Ingestion](screenshots/02_bronze_ingestion.png)

### 3. Silver Layer - Data Transformation
![Silver Transformation](screenshots/03_silver_transformation.png)

### 4. Gold Layer - Business Aggregation
![Gold Aggregation](screenshots/04_gold_aggregation.png)

### 5. Data Quality Validation
![Data Quality](screenshots/05_data_quality.png)

### 6. SQL Analytics
![SQL Analytics](screenshots/06_sql_analytics.png)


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


## How to Run the Project

### Prerequisites

- Databricks Workspace
- Apache Spark / PySpark
- SQL
- Unity Catalog access
- GitHub account

### Execution Steps

1. Import the project notebooks into your Databricks workspace.
2. Attach a suitable compute resource.
3. Execute the notebooks in the following order:

| Step | Notebook | Description |
|---|---|---|
| 1 | 01_Bronze_Ingestion | Ingest raw E-commerce data |
| 2 | 02_Silver_Transformation | Clean and transform data |
| 3 | 03_Gold_Aggregation | Generate business aggregations |
| 4 | 04_Data_Quality | Validate data quality |
| 5 | 05_SQL_Analytics | Perform SQL analytics |

### Expected Results

- Bronze, Silver, and Gold data layers.
- Validated and transformed datasets.
- Data quality validation results.
- Sales analytics by city.
- Business KPIs and revenue rankings.

### Repository

GitHub: https://github.com/Ronak-Gaikwad/data-engineering-projects

## Author

Ronak S. Gaikwad

Data Engineering | PySpark | SQL | Databricks | AWS
