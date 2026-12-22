# Hi, I'm Nissar F 👋

### Senior BI Developer · SQL Server · Power BI · Enterprise Data Governance

I design and deliver **end-to-end corporate Business Intelligence & Analytics platforms** that eliminate reporting blind spots, protect revenue, and give leadership trusted real-time visibility.

![SQL Server](https://img.shields.io/badge/SQL%20Server-T--SQL-0F4C81?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20%7C%20Power%20Query-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Azure SQL](https://img.shields.io/badge/Azure%20SQL-Medallion%20DW-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Power Automate](https://img.shields.io/badge/Power%20Platform-Dataverse%20%7C%20Automate-0EA5A4?style=flat-square)
![Data Governance](https://img.shields.io/badge/Governance-DQ%20Gates%20%7C%20RLS-059669?style=flat-square)

---

## Featured End-to-End Projects

### 1. [Enterprise Order-to-Cash (O2C), Revenue Leakage & AR Aging](https://github.com/nissar6878/enterprise-o2c-revenue-leakage-sql-powerbi)
> **Real-time SQL Server + Power BI Control Tower** solving the 2–5% silent revenue leakage problem caused by unbilled shipments, unauthorized discounts, duplicate invoices, and SLA breach penalties.

- **Verified Impact on `$35.09M` B2B Dataset:** Surfaced **`$1,234,318` (`3.52%`)** in direct revenue leakage + **`$367,952`** duplicate-invoice exposure (isolated via `ROW_NUMBER()` so Open AR stays accurate) + **`$9.49M`** Open AR aging analysis.
- **Tech Stack:** T-SQL Star Schema, Medallion ETL (`MERGE`, `TRY...CATCH`), Change Tracking / CDC Watermarks, Hybrid DirectQuery, DAX Time Intelligence, Dynamic RLS (`USERPRINCIPALNAME()`), JSON Theme, Pre-Refresh DQ Gate, GitHub Actions CI.

[![Executive O2C Control Tower Preview](https://raw.githubusercontent.com/nissar6878/enterprise-o2c-revenue-leakage-sql-powerbi/main/docs/images/executive_dashboard_preview.svg)](https://github.com/nissar6878/enterprise-o2c-revenue-leakage-sql-powerbi)

### 2. [Power Platform Data Quality & Governance Pipeline](https://github.com/nissar6878/power-platform-data-quality-governance)
- **Objective:** Automated end-to-end data validation and anomaly detection before executive reports refresh.
- **Tech Stack:** SQL, Dataverse, Power Automate, Power BI Service.
- **Impact:** Prevented corrupt staging data from entering executive reporting models, ensuring **100% reporting consistency**.

### 3. [Interactive Developer Resume](https://github.com/nissar6878/Resume)
- Clean HTML resume highlighting Senior BI Developer experience, impact metrics, and technical leadership.

---

## Core Capabilities

| Domain | Skills & Patterns |
| :--- | :--- |
| **SQL & Data Warehousing** | T-SQL, Azure SQL, Medallion Architecture (`stg` / `dw` / `rpt`), Star Schema, SCD Type 2, CTEs, Window Functions, Covering Indexes, `MERGE` ETL, Change Tracking |
| **Power BI & Semantic Modeling** | DAX, Time Intelligence, Calculation/Measure Libraries, Power Query (M), Query Folding, Incremental Refresh, Hybrid Tables (Import + DirectQuery), Dynamic RLS, JSON Themes |
| **Governance & Automation** | Pre-Refresh Data Quality Gates, Audit Logging, Anomaly Detection, Power Automate Alerting, Dataverse, GitHub Actions Data Integrity CI |
