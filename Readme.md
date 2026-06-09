# Finance Domain End-to-End Data Engineering Project

A production-style data engineering solution built on Databricks implementing Medallion Architecture (Bronze, Silver, Gold) for processing and analyzing financial transaction data.

----
## Project Overview

This project demonstrates the design and implementation of a scalable finance data platform using Databricks.

The solution ingests data from multiple sources including SQL Server and Blob Storage, processes it through Delta Lake-based Medallion Architecture, and serves analytical datasets through Databricks Dashboards and Genie.

----

## Architecture

![Architecture](05_Screenshots/Architecture.png)

----

## Project Screenshots

![Databricks Job](05_Screenshots/Databricks_Job.png)

![Unity Catalog](05_Screenshots/Unity_Catalog.png)

![Databricks Dashboard](05_Screenshots/Databrick_Dashboard.png)

![Databricks Dashboard- Customer Insights](05_Screenshots/Customer_insights.png)

![Databricks Dashboard- Gateway Insights](05_Screenshots/Gateway_Insights.png)

![Genie](05_Screenshots/Genie.png)

![Email](05_Screenshots/Email.png)

----


## Data Sources

The project integrates transactional and reference data from:

- SQL Server
- Blob Storage

### Source Schema

![Schema](05_Screenshots/Data_Source_Schema.png)

----

## Medallion Architecture

### Bronze Layer

Raw ingestion using:
- Auto Loader
- JDBC
- Delta Lake

### Silver Layer

Data cleansing:
- Null handling
- Deduplication
- Data quality checks

### Gold Layer

Business-ready analytics:
- Customer Analytics
- Account Analytics
- Transaction Analytics

----

## Metadata Driven Framework

The ETL pipeline is metadata-driven.

Metadata tables store:

- Source information
- Watermark values
- Pipeline parameters
- Audit information

This enables onboarding new tables without code changes.
![Metadata](05_Screenshots/Metadata_Tables.png)

----

## Technology Stack

- Databricks
- PySpark
- Spark SQL
- Delta Lake
- Unity Catalog
- Databricks Workflows
- Databricks Dashboards
- Databricks Genie
- SQL Server
- Blob Storage

----

## Results

- Automated ingestion from multiple sources
- Reduced manual processing effort
- Improved data quality using validation checks
- Created curated analytical datasets
- Enabled self-service reporting