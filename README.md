# Ahmed Sameh

**Data & ML Engineer** · Cairo, Egypt · [LinkedIn](https://www.linkedin.com/in/ahmed-sameh-283927414) · [GitHub](https://github.com/abosameh522)

Building reliable ETL/ELT pipelines, Parquet/DuckDB lakehouses, PostgreSQL star-schema warehouses, and production machine learning systems. Focused on schema contracts, idempotent loading, leakage-free temporal/grouped validation, probability calibration, and reproducible Dockerized infrastructure.

---

## Data Engineering & Lakehouse Systems

| Project | Architecture & Stack | Verified Scale & Proof |
| :--- | :--- | :--- |
| **[delta-crop-monitoring-system](https://github.com/abosameh522/delta-crop-monitoring-system)** | Sentinel-2 L2A & Open-Meteo Nile Delta lakehouse (`Bronze → Silver → Gold` Parquet, DuckDB, Pandera, Prefect 3, XGBoost, Streamlit, Docker) | **84.2M** real Silver satellite rows (2019–2024); **0.8236** PR-AUC / **0.9240** ROC-AUC; **9/9** quality gates; **235** pytest checks |
| **[ecommerce-data-pipeline](https://github.com/abosameh522/ecommerce-data-pipeline)** | Idempotent Olist star-schema ETL into PostgreSQL 16 (`COPY` TEMP staging upserts, `load_batch_id` lineage, Parquet quarantine, SQL views, Docker) | **344K** real Olist + **827K** scaled rows; **34.5K rows/s** `COPY` (**1.31×** vs `executemany`); **535×** `EXPLAIN ANALYZE` index speedup; **47** tests (**98% cov**) |
| **[gdg-cic-data-science-track](https://github.com/abosameh522/gdg-cic-data-science-track)** | Multi-city 30-year climate reanalysis lakehouse (Open-Meteo ERA5 + NASA POWER failover, Hive-partitioned Parquet, DuckDB SQL, LOYO climatology, ETCCDI indices) | **273,950** real daily rows (25 cities × 30 yrs); DuckDB **2.11×** faster & **28.9%** less RAM vs Pandas; **35** tests (**94% cov**) |

## Applied ML & Production AI Systems

| Project | Architecture & Stack | Verified Scale & Proof |
| :--- | :--- | :--- |
| **[phishing-url-detection](https://github.com/abosameh522/phishing-url-detection)** | Leakage-resistant URL classifier (domain-disjoint splits, 60 lexical/TLD/brand features, multi-view TF-IDF + LightGBM/HGB calibrated stack, TreeSHAP, FastAPI, Streamlit) | **1.61M** real public URLs; **0.9851** sealed ROC-AUC (**0.9215** R@1%FPR); **0.75%** Tranco FPR; **all quality gates pass**; **20** tests |
| **[credit-risk-analysis](https://github.com/abosameh522/credit-risk-analysis)** | Multi-vintage consumer credit underwriting engine (WoE/IV scorecard, monotonic LightGBM/XGBoost + CatBoost calibrated stack, `PD×LGD×EAD` profit frontier, ECOA SHAP reason codes, PSI/CSI drift, FastAPI) | **300,000** real LendingClub loans (`2013–2018` vintages); **0.7152** ROC-AUC / **0.4303** Gini / **0.3200** KS; **+$11.0M** profit lift; **27** tests (**87% cov**) |
| **[customer-churn-prediction](https://github.com/abosameh522/customer-churn-prediction)** | Telecom churn & retention ROI engine (LightGBM/XGBoost/CatBoost isotonic-calibrated stack, customer-level LTV expected-value policy, TreeSHAP drivers, PSI drift, FastAPI) | **51,047** real Cell2Cell subscribers (113 features); **0.6950** OOF / **0.6899** test ROC-AUC (**0.0077** ECE); **+$162.5K** net ROI lift; **24** tests (**89% cov**) |
| **[ecommerce-whatsapp-agent](https://github.com/abosameh522/ecommerce-whatsapp-agent)** | Bilingual multi-tool commerce agent backed by FastAPI + SQLAlchemy 2.0 + SQLite WAL (atomic stock locks, `Idempotency-Key` checkout, customer-scoped auth, LRU/TTL sessions, LLM failover, Docker) | 1,200-SKU catalog; concurrent checkout/cancel race safety; `/metrics` telemetry; **64** tests (**86% cov**) |

---

## Core Engineering Focus

- **Data Pipelines & Warehousing:** Medallion (`Bronze → Silver → Gold`) architectures, PostgreSQL `COPY` staging upserts, dimensional star schemas, `EXPLAIN ANALYZE` indexing, Hive-partitioned Parquet, and quarantine sinks.
- **Applied ML & Decision Systems:** Domain-grouped and out-of-time vintage validation, monotonic GBDT ensembles, Platt/Isotonic calibration, cost-sensitive ROI optimization, SHAP explainability, and PSI/CSI drift monitoring.
- **Production Software & Infrastructure:** Modular typed Python packages, FastAPI inference services, structured logging, `pytest` coverage gates (450+ automated tests across repositories), Ruff linting, Docker, and GitHub Actions CI.

## Core Stack

- **Languages:** Python, SQL, Bash
- **Data & Storage:** PostgreSQL, DuckDB, Apache Parquet, PyArrow, pandas, NumPy, SQLAlchemy
- **Orchestration & Quality:** Prefect, Pandera, pytest, Ruff, GitHub Actions
- **ML & Serving:** LightGBM, XGBoost, CatBoost, scikit-learn, SHAP, FastAPI, Pydantic, Streamlit
- **Infrastructure:** Docker, Docker Compose, Linux, Git, uv
