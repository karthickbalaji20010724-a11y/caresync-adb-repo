# CareSync Healthcare Metadata-Driven Lakehouse Platform

An end-to-end, metadata-driven data engineering platform for the fictional **CareSync Health Network**, built with **Azure Data Factory (ADF)** and **Azure Databricks**. It replaces manual, error-prone data integration across internal hospital systems, lab results, and insurance data with automated ingestion, transformation, auditing, and monitoring.

## Business Problem

A hospital group relies on separate internal systems, lab results, and insurance data. Integrating them by hand is slow and error-prone. This project automates the full pipeline so analytics-ready data is available to business users without manual effort.

## Architecture

```mermaid
flowchart LR
    A[PostgreSQL - Neon] --> B[Azure Data Factory<br/>metadata-driven pipelines]
    B --> C[(Bronze<br/>raw Delta tables)]
    C --> D[Databricks<br/>transformations]
    D --> E[(Silver<br/>cleaned and validated)]
    E --> F[(Gold<br/>analytics-ready)]
    F --> G[Databricks Dashboards]
    F --> H[Genie - natural language queries]
    B --> I[Logic Apps<br/>email notifications]
    J[Azure Key Vault] -.secrets.-> B
    K[Unity Catalog] -.governance.-> F
```

## Key Features

- **Medallion Architecture** (Bronze, Silver, Gold) on Delta Lake
- **Metadata-driven orchestration**: pipelines are controlled by configuration, so new tables can be onboarded without writing new pipelines
- **Full-load and incremental (MERGE) loading** patterns, with CDC-based incremental processing
- **Auditing and monitoring** of pipeline runs
- **Secret management** with Azure Key Vault
- **Governance** with Unity Catalog
- **Automated email notifications** using Azure Logic Apps
- **CI/CD** workflows using GitHub
- **Self-service analytics** through Databricks Dashboards and Genie (natural-language querying)

## Tech Stack

| Area | Tools |
|---|---|
| Orchestration | Azure Data Factory |
| Processing | Azure Databricks, PySpark, SQL |
| Storage | Delta Lake, Azure Data Lake Storage Gen2 |
| Source | PostgreSQL (Neon) |
| Security | Azure Key Vault, Unity Catalog |
| Automation | Azure Logic Apps |
| Consumption | Databricks Dashboards, Genie |
| DevOps | Git, GitHub |

## Data Flow

1. **Ingest**: ADF reads metadata/config tables and pulls source data from PostgreSQL (full or incremental) into the Bronze layer.
2. **Clean (Silver)**: Databricks notebooks apply cleansing, validation, and schema checks.
3. **Serve (Gold)**: Business-ready tables are built for reporting and analytics.
4. **Consume**: Users explore data through Databricks Dashboards and ask questions in plain English with Genie.
5. **Monitor**: Run status is audited, and Logic Apps send email alerts on success or failure.

## Repository Structure

> Update this section to match your repo.

```
caresync-adb-repo/
├── adf/              # ADF pipelines, datasets, linked services
├── notebooks/        # Databricks notebooks (bronze, silver, gold)
├── metadata/         # Metadata / config table definitions
├── sql/              # DDL and helper scripts
└── README.md
```

## Setup

1. Create a free Azure account and a free PostgreSQL database on [Neon](https://neon.tech).
2. Provision Azure Data Factory, Azure Databricks, ADLS Gen2, Azure Key Vault, and a Logic App.
3. Store database credentials in Key Vault and connect it to ADF and Databricks.
4. Create the Unity Catalog catalog and schemas for Bronze, Silver, and Gold.
5. Create the metadata tables and load the source tables into PostgreSQL.
6. Import the ADF pipelines and Databricks notebooks from this repo.
7. Run the pipelines, then build or open the Databricks Dashboard and Genie space on the Gold layer.

## Author

**Balaji Varadarajan**, Azure Data Engineer
[LinkedIn](https://www.linkedin.com/in/balaji-varadarajan-684762220) | vnkrbalaji@gmail.com

## Acknowledgements

Built while following a guided end-to-end tutorial on metadata-driven data engineering with ADF and Databricks.
