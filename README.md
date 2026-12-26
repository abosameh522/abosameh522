# Ahmed Sameh

Data Engineer focused on building reliable batch and streaming pipelines, CDC lakehouses, and dimensional warehouses with Python, SQL, and Docker.

[LinkedIn](https://www.linkedin.com/in/ahmed-sameh-283927414) · [Portfolio](https://abobakr-1812.vercel.app) · [abosameh1342005@gmail.com](mailto:abosameh1342005@gmail.com)

## Selected Projects

- **[fintech-cdc-lakehouse](https://github.com/abosameh522/fintech-cdc-lakehouse)** — Real-time FinTech CDC lakehouse (`PostgreSQL WAL -> Debezium -> Kafka KRaft -> PySpark -> Apache Iceberg -> dbt-duckdb`) with exact `Decimal(18,4)` reconciliation (`0.0000` variance) and live `SIGKILL` crash-recovery tests.
- **[delta-crop-monitoring-system](https://github.com/abosameh522/delta-crop-monitoring-system)** — Medallion lakehouse (`Bronze -> Silver -> Gold`) over 84.2M+ Sentinel-2 and Open-Meteo rows using Parquet, DuckDB, Pandera, and Prefect, with automated schema/aggregate quality gates and 235 tests.
- **[ecommerce-data-pipeline](https://github.com/abosameh522/ecommerce-data-pipeline)** — Batch ELT warehouse (`Airflow -> PostgreSQL 16 -> dbt Core`) over 450K+ Olist rows with monthly range partitioning (`1/25` pruning, up to `143.5x` speedup), SCD Type 2, `203` dbt tests (`0.00` variance), and live E2E backfill CI.

## Technical Skills

- **Languages:** Python, SQL, Bash
- **Streaming & Processing:** PySpark (Structured Streaming), Apache Kafka, Debezium, DuckDB
- **Storage & Modeling:** Apache Iceberg, PostgreSQL, Apache Parquet, dbt (Star Schema / SCD Type 2 / Medallion)
- **Orchestration & Quality:** Apache Airflow, Prefect, Pandera, pytest, SQLFluff, Financial & Data Reconciliation
- **Infrastructure & CI/CD:** Docker, Docker Compose, Linux, Git, GitHub Actions

## Engineering Focus

- Idempotent ingestion, schema contracts, and deterministic backfills/replays.
- Exact financial precision, double-entry reconciliation gates, and automated E2E testing in CI.
- Reproducible containerized data stacks with tight memory budgets and explicit failure handling.
