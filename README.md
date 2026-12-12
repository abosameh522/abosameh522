# Ahmed Sameh

Data & Software Engineer building reliable ETL/ELT pipelines, lakehouse architectures, relational warehouses, and production machine learning systems. Focused on schema contracts, idempotent transformations, temporal validation, and reproducible infrastructure.

## Focus & Domains

- **Data Pipelines & Lakehouse Engineering:** Medallion (`Bronze -> Silver -> Gold`) architectures, idempotent batch ingestion, Parquet partitioning, and automated data quality gates.
- **Data Modeling & SQL Systems:** Dimensional star schemas, PostgreSQL/DuckDB query design, window functions, CTEs, and transactional integrity.
- **Python Software Engineering:** Modular package design, typed configurations, structured logging, automated `pytest` suites, and CI/CD workflows.
- **Applied ML & Production Inference:** Leakage-resistant feature engineering, temporal and domain-grouped validation, probability calibration, cost-sensitive decision thresholds, and FastAPI model serving.
- **Cloud & Containerization Fundamentals:** Dockerized services, Docker Compose local stacks, reproducible environment management, and workflow orchestration.

## Core Stack

- **Languages:** Python, SQL, TypeScript, Bash
- **Data & Storage:** PostgreSQL, DuckDB, Apache Parquet, PyArrow, pandas, NumPy, SQLAlchemy
- **Orchestration & Quality:** Prefect, Pandera, pytest, Ruff, GitHub Actions
- **ML & Serving:** scikit-learn, XGBoost, LightGBM, FastAPI, Pydantic, Streamlit
- **Infrastructure:** Docker, Docker Compose, Linux, Git, uv

## Selected Work

- **[delta-crop-monitoring-system](https://github.com/abosameh522/delta-crop-monitoring-system)** — End-to-end Sentinel-2 & Open-Meteo satellite crop-monitoring lakehouse (`Bronze -> Silver -> Gold` Parquet, DuckDB, Pandera, Prefect, temporal/spatial XGBoost).
- **[ecommerce-data-pipeline](https://github.com/abosameh522/ecommerce-data-pipeline)** — Idempotent 100k-order Olist ETL pipeline loading a PostgreSQL star schema (`ON CONFLICT DO NOTHING`) with quality gates, SQL views, and unit/integration tests.
- **[phishing-url-detection](https://github.com/abosameh522/phishing-url-detection)** — Leakage-resistant URL-only phishing classifier using domain-grouped splits, lexical + character n-gram blending, Platt calibration, and FastAPI inference.
- **[credit-risk-analysis](https://github.com/abosameh522/credit-risk-analysis)** — 50,000-loan consumer default risk pipeline with post-origination leakage rejection, temporal vintage splits (`2020-2024`), and profit-optimal underwriting thresholds.
- **[customer-churn-prediction](https://github.com/abosameh522/customer-churn-prediction)** — 50,000-subscriber telecom churn engine evaluating classifiers by calibration, top-20% capture/lift, and net retention campaign ROI.
- **[ecommerce-whatsapp-agent](https://github.com/abosameh522/ecommerce-whatsapp-agent)** — Multi-tool WhatsApp commerce agent backed by a transactional FastAPI + SQLAlchemy store, atomic stock locking, and automatic LLM failover.
- **[multi-city-weather-pipeline](https://github.com/abosameh522/multi-city-weather-pipeline)** — Multi-city meteorological time-series ETL (`36,530` station-days, 10 cities × 10 years) on Parquet and DuckDB with z-score anomaly and heatwave streak detection.
