# Data Warehouse and Analytics Project

Welcome to my **Data Warehouse and Analytics Project** repository! 🚀
This project demonstrates an end-to-end data warehousing and analytics solution — from ingesting raw source data to building a clean, analytics-ready data model and generating business insights. It is built as a portfolio project to showcase hands-on skills in data engineering, SQL development, data modeling, and analytics.

---

## 🏗️ Data Architecture

The warehouse follows the **Medallion Architecture** with three layers:

| Layer | Purpose | Object Type | Load Method |
|-------|---------|-------------|-------------|
| **Bronze** | Raw data ingested as-is from source CSV files | Tables | Full load (truncate & insert) |
| **Silver** | Cleaned, standardized, and normalized data | Tables | Full load (truncate & insert) |
| **Gold** | Business-ready data modeled as a star schema | Views | No load (logic only) |

```
Sources (CSV)  ──►  Bronze  ──►  Silver  ──►  Gold  ──►  Reporting / Analytics
 ERP + CRM          raw          cleansed     star schema   SQL queries, BI tools
```

---

## 📖 Project Overview

This project covers:

1. **Data Architecture** – Designing a modern data warehouse using the Medallion Architecture (Bronze, Silver, Gold).
2. **ETL Pipelines** – Extracting, transforming, and loading data from source systems into the warehouse using stored procedures.
3. **Data Modeling** – Building fact and dimension tables optimized for analytical queries.
4. **Analytics & Reporting** – Writing SQL reports to answer business questions on customers, products, and sales.

🎯 **Skills demonstrated:** SQL Development · Data Engineering · ETL Pipeline Design · Data Modeling · Data Quality Testing · Data Analytics

---

## 🛠️ Tools & Technologies

- **[SQL Server Express](https://www.microsoft.com/en-us/sql-server/sql-server-downloads)** – Database engine hosting the warehouse
- **[SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms)** – GUI for managing and querying the database
- **[Draw.io](https://www.drawio.com/)** – Architecture, data flow, and data model diagrams
- **[Git & GitHub](https://github.com/)** – Version control and project hosting
- **Notion** – Project planning and task tracking

---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)

#### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision-making.

#### Specifications
- **Data Sources**: Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality**: Cleanse and resolve data quality issues (duplicates, nulls, invalid dates, inconsistent codes) before analysis.
- **Integration**: Combine both sources into a single, user-friendly data model designed for analytical queries.
- **Scope**: Focus on the latest dataset only; historization of data is not required.
- **Documentation**: Provide clear documentation of the data model for both business stakeholders and analytics teams.

---

### BI: Analytics & Reporting (Data Analysis)

#### Objective
Develop SQL-based analytics to deliver insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

These insights give stakeholders key business metrics to support strategic decision-making.

---

## 📂 Repository Structure

```
sql-data-warehouse-project/
│
├── datasets/                           # Raw source data (ERP and CRM CSV files)
│   ├── source_crm/
│   └── source_erp/
│
├── docs/                               # Project documentation and diagrams
│   ├── data_architecture.drawio        # Overall warehouse architecture
│   ├── data_flow.drawio                # Data flow / lineage diagram
│   ├── data_integration.drawio         # How ERP and CRM tables relate
│   ├── data_model.drawio               # Star schema (Gold layer)
│   ├── data_catalog.md                 # Field descriptions for Gold layer objects
│   └── naming_conventions.md           # Naming rules for tables, columns, and files
│
├── scripts/                            # SQL scripts for ETL and transformations
│   ├── init_database.sql               # Creates the database and schemas
│   ├── bronze/                         # DDL + load procedure for Bronze layer
│   ├── silver/                         # DDL + cleansing/load procedure for Silver layer
│   └── gold/                           # Views for the star schema
│
├── tests/                              # Data quality checks for Silver and Gold layers
│
├── README.md                           # Project overview (this file)
└── LICENSE                             # License information
```

---

## ▶️ How to Run

1. Install **SQL Server Express** and **SSMS**.
2. Clone this repository:
   ```bash
   git clone https://github.com/<anushree-github-username>/sql-data-warehouse-project.git
   ```
3. In SSMS, run `scripts/init_database.sql` to create the `DataWarehouse` database and the `bronze`, `silver`, and `gold` schemas.
4. Run the DDL scripts in `scripts/bronze/`, then execute the load procedure:
   ```sql
   EXEC bronze.load_bronze;
   ```
   > Update the CSV file paths in the procedure to match where you cloned the repo.
5. Run the DDL scripts in `scripts/silver/`, then:
   ```sql
   EXEC silver.load_silver;
   ```
6. Run the scripts in `scripts/gold/` to create the star schema views.
7. Run the checks in `tests/` to validate data quality.

---

## 📊 Data Model (Gold Layer)

| Object | Type | Description |
|--------|------|-------------|
| `gold.dim_customers` | Dimension | Customer details enriched with demographic and location data |
| `gold.dim_products` | Dimension | Product details with category and cost information |
| `gold.fact_sales` | Fact | Transactional sales data linked to customers and products |

See [`docs/data_catalog.md`](docs/data_catalog.md) for full column-level documentation.

---

## 🙏 Acknowledgements

This project was built by following the excellent **SQL Data Warehouse** course by [Data With Baraa](https://github.com/DataWithBaraa/sql-data-warehouse-project). The implementation, documentation, and any extensions in this repository are my own work as part of my learning journey.

---

## 🛡️ License

This project is licensed under the [MIT License](LICENSE). You are free to use, modify, and share this project with proper attribution.

---

## 🌟 About Me

Hi, I'm **Anushree Thandaga Mallikarjuna** 👋 — a Data Analyst based in Dublin, Ireland, with 3+ years of industry experience at Tata Consultancy Services (TCS) and an MSc in Data Analytics (First Class Honours) from Dublin Business School.

I work with **SQL, Power BI, and Python** to turn raw data into clear, actionable insights. This project extends my analytics background into data engineering — designing and building a data warehouse from the ground up.

Let's connect:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/<anushree-linkedin-id>)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/<anushree-github-username>)
