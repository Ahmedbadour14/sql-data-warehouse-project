# SQL Data Warehouse

A SQL Server portfolio project that prepares ERP and CRM CSV data for analysis using Bronze, Silver, and Gold layers.

**Tools:** Microsoft SQL Server, T-SQL, SQL Server Management Studio, Git.

## Architecture

![Data warehouse architecture](docs/images/medallion-architecture.jpg)

Sources (ERP and CRM CSV files) flow through the Bronze, Silver, and Gold layers. The Gold views serve BI & reporting, ad-hoc SQL queries, and machine learning.

## What is included

- **Bronze:** source-shaped tables and a stored procedure for CSV ingestion.
- **Silver:** cleaned tables and a stored procedure for transformation and loading.
- **Gold:** reporting views that form a sales-oriented star schema.
- **Validation:** SQL scripts for checking Silver and Gold data quality.

```text
ERP and CRM CSV files -> Bronze tables -> Silver tables -> Gold views
```

The load procedures are run manually in this repository. No scheduled orchestration is included.

## Repository contents

```text
datasets/
  source_crm/       # cust_info.csv, prd_info.csv, sales_details.csv
  source_erp/       # CUST_AZ12.csv, LOC_A101.csv, PX_CAT_G1V2.csv
scripts/
  init_database.sql
  bronze/
    ddl_bronze.sql
    proc_load_bronze.sql
  silver/
    ddl_silver.sql
    proc_load_silver.sql
  gold/
    ddl_gold.sql
tests/
  quality_checks_silver.sql
  quality_checks_gold.sql
docs/              # images/medallion-architecture.jpg; no data catalog is supplied yet
README.md
LICENSE
```

## Before running

> **Destructive setup:** `scripts/init_database.sql` drops and recreates a database named `DataWarehouse` if it already exists. This permanently removes its contents. Use a disposable development instance and back up anything important first. The load procedures also truncate their target tables.

You need SQL Server, SSMS or an equivalent SQL client, permission to create the database and schemas, and permission to use `BULK INSERT`. The SQL Server service must be able to read the CSV paths. On a remote server, a path on your laptop is not automatically available to SQL Server.

## Setup and execution order

```bash
git clone https://github.com/Ahmedbadour14/sql-data-warehouse-project.git
cd sql-data-warehouse-project
```

1. Review the warning above, then run `scripts/init_database.sql` only in the intended development instance.
2. In `scripts/bronze/proc_load_bronze.sql`, replace every local `BULK INSERT` path with the correct server-readable path to its matching CSV under `datasets/source_crm/` or `datasets/source_erp/`.
3. In the `DataWarehouse` database, run `scripts/bronze/ddl_bronze.sql`, then `scripts/bronze/proc_load_bronze.sql` to create the tables and procedure.
4. Execute the Bronze load:

```sql
USE DataWarehouse;
GO
EXEC bronze.load_bronze;
GO
```

5. Run `scripts/silver/ddl_silver.sql`, then `scripts/silver/proc_load_silver.sql`.
6. Execute the Silver load:

```sql
USE DataWarehouse;
GO
EXEC silver.load_silver;
GO
```

7. Run `tests/quality_checks_silver.sql` and inspect the results against the comments in each check. Investigate issues before using downstream outputs.
8. Run `scripts/gold/ddl_gold.sql` to create the reporting views.
9. Run `tests/quality_checks_gold.sql` and review the results.

Creating a stored procedure does not execute it. Check load messages, row counts, and quality-check outputs after each stage. The scripts include error handling, but a completion message alone is not a substitute for validating the loaded data.

## Scope and documentation limits

This repository demonstrates CSV ingestion, data cleaning, stored procedures, and dimensional reporting structures. It does not include a scheduler, deployment configuration, or a completed data catalog. Runtime and refresh behavior depend on the local SQL Server configuration. Dataset/course attribution and a description of my own additions still need to be documented.

## License and author

Code is provided under the [MIT License](LICENSE). This does not by itself establish rights to the source data.

[Ahmed Badour](https://github.com/Ahmedbadour14) · [LinkedIn](https://www.linkedin.com/in/ahmed-badour-/)
