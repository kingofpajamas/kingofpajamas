# Hi, I'm Ahmad

I'm a **Software & Data Engineer** based in Indonesia with 4+ years of experience building data-intensive systems across the full stack — from backend APIs to ETL pipelines to data warehouses.

My background spans **core banking** and **multi-finance systems**, where data accuracy and pipeline reliability aren't optional. I'm now actively building toward the modern cloud data stack.

---

## 🛠️ What I Work With

**Data Engineering**
- ETL/ELT: SSIS · Pentaho · Apache Airflow · dbt Core · Azure Data Factory
- Processing: PySpark (Structured Streaming) · Apache Spark · DuckDB
- Storage & Warehousing: Google BigQuery · Oracle · PostgreSQL · MS SQL · Google Cloud Storage (GCS) · MinIO · ADLS Gen2
- Formats: Parquet · Delta Lake · JSONL · CSV
- Patterns & Governance: Medallion Architecture · Star Schema · Incremental Loading · PII Masking & Hashing · Idempotent Ingestion · Watermark-based CDC

**Backend Engineering**
- Java (Spring Boot · Javalin) · REST API Design · Apache Kafka
- PHP CodeIgniter · Python · FastAPI

**Cloud, BI & Infra**
- GCP (GCS · Pub/Sub · Cloud Run · BigQuery · Looker Studio)
- Azure (ADF · ADLS Gen2 · Databricks)
- Podman · Podman Compose · Docker · Docker Compose · Linux · WSL

**Tooling**
- Git · GitHub · GitLab · Bitbucket
- Jira · Confluence · Agile & Waterfall SDLC

---

## 📂 Featured Projects

### 🗞️ [Indonesian News Data Pipeline](https://github.com/kingofpajamas/data-pipeline-stuff)
End-to-end medallion data pipeline scraping 15+ Indonesian news portals (2020–2026) using **Apache Airflow + Go Colly + Crawlee + PySpark + MinIO**.
Raw articles land as JSONL in an S3-compatible data lake, get deduplicated and transformed to partitioned Parquet via Spark, enriched with LLM actor-stance extraction, and served through **FastAPI + DuckDB** for SNA modeling.

`Airflow` `PySpark` `MinIO` `FastAPI` `DuckDB` `LLM` `Go` `Podman` `Parquet`

---

### 💱 [Finance Data Ingestion Service](https://github.com/kingofpajamas/finance-data-ingestion)
Spring Boot service that ingests IDR exchange rate data from external financial sources on startup and on a configurable schedule. Results are served via REST API and published to **Apache Kafka** for downstream consumption.

`Java` `Spring Boot` `Apache Kafka` `REST API` `Docker`

---

### ⚡ [CERAH Power Decarbonization & SNA Dashboard](https://github.com/kingofpajamas/cerah-dashboard-sna-mapping)
Interactive static web dashboard for exploring **2020–2026 Indonesian power-decarbonization actor & stance mapping** and **Social Network Analysis (SNA)**.
Visualizes discourse coalitions (`Mendukung` vs. `Menolak` vs. `Netral`), centrality metrics (Degree, Betweenness/Brokers, Eigenvector, Signed Modularity), and exports portable **CSV** and **Gephi (`.gexf`)** datasets with client-side filtering and search.

`React` `Vite` `Recharts` `SNA` `Gephi` `Data Visualization`

---

### 🏦 [FinBridge — Multifinance Lakehouse on GCP](https://github.com/kingofpajamas/multifinance-lakehouse-gcp)
End-to-end multifinance data platform modernizing legacy on-prem loan & installment ETL into a real-time, PII-compliant cloud lakehouse using **Java + Apache Kafka + PySpark + GCP (GCS, Pub/Sub, Cloud Run, BigQuery) + dbt**.
Captures installment payments with idempotency and double-payment guards, hashes/masks PII before cloud landing, transforms a partitioned BigQuery Star Schema with automated `dbt test` quality gates, and visualizes Portfolio-at-Risk (PAR / DPD 30/60/90+) in **Looker Studio**.

`Java` `Apache Kafka` `PySpark` `GCP` `BigQuery` `Cloud Run` `dbt` `Looker Studio` `Podman`

---

## 🏦 Production Experience Highlights

**Core Banking ETL — SSIS + Oracle**
Built and maintained production ETL pipelines for a core banking system handling customer data, payments, repossessions, disbursements, and regulatory reports. Managed live SSIS jobs as IT Production Support.

**Multi-Finance Data Warehouse — Oracle**
Designed end-to-end data flows across staging, transaction, and reporting layers. Integrated with external bank/vendor APIs for transaction processing and feedback ingestion. Generated financial transaction reports via scheduled SSIS jobs.

**Data Migration — Oracle → MS SQL**
Built schema migration pipelines migrating customer and contract data between Oracle and external vendor MS SQL systems using SSIS.

---

## 📈 Currently Learning
- Advanced dbt & Analytics Engineering patterns
- Apache Iceberg / Delta Lakehouse formats
- Azure Synapse Analytics · Microsoft Fabric · Power BI

---

## 📫 Let's Connect
- 💼 Open to Data Engineer opportunities
- 📍 Based in Indonesia
