# Ahmed Sameh

Data Engineer focused on building reliable batch and streaming pipelines, CDC lakehouses, and dimensional warehouses with Python, SQL, and Docker.

[LinkedIn](https://www.linkedin.com/in/ahmed-sameh-283927414) · [Portfolio](https://abobakr-1812.vercel.app) · [abosameh1342005@gmail.com](mailto:abosameh1342005@gmail.com)

## Selected Projects

- **[fintech-cdc-lakehouse](https://github.com/abosameh522/fintech-cdc-lakehouse)** — Real-time FinTech CDC lakehouse (`PostgreSQL WAL -> Debezium -> Kafka KRaft -> PySpark -> Apache Iceberg -> dbt-duckdb`) with exact `Decimal(18,4)` reconciliation (`0.0000` variance) and live `SIGKILL` crash-recovery tests.
- **[delta-crop-monitoring-system](https://github.com/abosameh522/delta-crop-monitoring-system)** — Medallion lakehouse (`Bronze -> Silver -> Gold`) over 84.2M+ Sentinel-2 and Open-Meteo rows using Parquet, DuckDB, Pandera, and Prefect, with automated schema/aggregate quality gates and 235 tests.
- **[ecommerce-data-pipeline](https://github.com/abosameh522/ecommerce-data-pipeline)** — Idempotent PostgreSQL 16 star-schema ETL using `COPY` staging upserts (`34.5K rows/s`), Parquet quarantine handling, and `EXPLAIN ANALYZE` query-plan indexing (up to `535x` lookup speedup).
- **[gdg-cic-data-science-track](https://github.com/abosameh522/gdg-cic-data-science-track)** — Multi-city 30-year climate lakehouse (`273,950` ERA5/MERRA-2 rows across 25 cities) using Hive-partitioned Parquet and DuckDB SQL, running `2.11x` faster with `28.9%` lower peak memory than Pandas.

## Technical Skills

- **Languages:** Python, SQL, Bash
- **Streaming & Processing:** PySpark (Structured Streaming), Apache Kafka, Debezium, DuckDB
- **Storage & Modeling:** Apache Iceberg, PostgreSQL, Apache Parquet, dbt (Star Schema / Medallion)
- **Orchestration & Quality:** Prefect, Pandera, pytest, Financial & Data Reconciliation
- **Infrastructure & CI/CD:** Docker, Docker Compose, Linux, Git, GitHub Actions

## Engineering Focus

- Idempotent ingestion, schema contracts, and deterministic backfills/replays.
- Exact financial precision, double-entry reconciliation gates, and automated E2E testing in CI.
- Reproducible containerized data stacks with tight memory budgets and explicit failure handling.
