# SQL-Data-Warehouse-ETL-Pipeline-
Designed a modern data warehouse using layered (Bronze-Silver-Gold) architecture, integrating and cleaning multi-source data. Built SQL-based ETL pipelines to transform raw data into analysis-ready tables, following industry data-modeling practices.## 🏗️ Data Architecture

##  Data Architecture

The project follows a **Medallion Architecture** consisting of three layers:
<img width="1495" height="771" alt="arch" src="https://github.com/user-attachments/assets/a8ebd6d6-f2a3-48a4-9226-1086ee64ac8a" />

###  Bronze Layer

* Stores raw data as-is from source systems.
* Data is imported from CSV files into SQL Server.
* Minimal transformations are applied.

###  Silver Layer

* Cleans and standardizes raw data.
* Handles data quality issues.
* Performs transformations and normalization.
* Prepares data for analytical modeling.

###  Gold Layer

* Contains business-ready data.
* Implements a **Star Schema**.
* Provides optimized fact and dimension tables for reporting and analytics.

---

##  Project Overview

This project covers the complete data warehousing lifecycle:

*  **Data Architecture** — Designing a modern data warehouse using Bronze, Silver, and Gold layers.
*  **ETL Pipelines** — Extracting, transforming, and loading data from source systems.
*  **Data Modeling** — Developing fact and dimension tables optimized for analytical queries.
*  **Analytics & Reporting** — Creating SQL-based reports to generate actionable business insights.
*  **Data Quality** — Identifying and resolving data quality issues before analysis.
*  **Documentation** — Documenting the architecture, data models, datasets, and naming conventions.


##  Tools & Technologies

| Tool                                    | Purpose                                               |
| --------------------------------------- | ----------------------------------------------------- |
| **SQL Server Express**                  | Database and data warehouse                           |
| **SQL Server Management Studio (SSMS)** | Database management and SQL development               |
| **Draw.io**                             | Architecture, data flow, ETL, and data model diagrams |
| **Git & GitHub**                        | Version control and project management                |
| **CSV**                                 | Source datasets                                       |

## Data Flow

<img width="1087" height="530" alt="data_flow" src="https://github.com/user-attachments/assets/1ce8fb85-f669-4113-9206-fd3df0c18dab" />

