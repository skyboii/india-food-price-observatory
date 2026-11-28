# Architecture and skill suite

## Guardrail

No production-style pipeline is implemented until `DATA_FEASIBILITY.md` passes. After that, implement one layer at a time and review the next layer in planning before expanding scope.

## Local batch path

```text
Public source APIs/files
        ↓
Python ingestion + Airflow
        ↓
MinIO object storage (S3-compatible API) + immutable Parquet snapshots
        ↓
PySpark / Spark SQL transformations
        ↓
dbt models + Great Expectations checks
        ↓
Curated tables → analysis and Streamlit observatory
```

Docker Compose provides local services. Use Terraform with a MinIO provider to declare local buckets and policies. GitHub Actions runs linting, unit/integration checks, and data-contract checks on permitted fixtures.

## Recognizable engineering skills

- **Foundations:** Python, advanced SQL, Bash, Linux, Git, and data modeling.
- **Ingestion/orchestration:** API and file ingestion, incremental checkpoints, idempotency, retries/backfills, and Airflow DAGs.
- **Storage/compute:** object storage patterns, S3-compatible MinIO, Parquet/Delta Lake, Spark/PySpark, and partitioning.
- **Warehouse transforms:** dbt, tested models, documentation, and BigQuery Sandbox practice.
- **Quality/operations:** Great Expectations, freshness/volume/schema checks, structured logs, Docker, Terraform, and GitHub Actions.
- **Platform extension:** port one Spark/Delta workflow to Databricks Free Edition to learn its managed lakehouse environment. Keep it an adapter/lab, not a hard dependency for local runs.
- **Streaming extension:** use Kafka to carry newly observed daily price updates only after the source's update cadence is verified and the batch flow is stable.

BigQuery Sandbox and Databricks Free Edition are separate practice environments, not a cross-cloud production design. MinIO is S3-compatible but is not Amazon S3. Do not claim AWS-specific S3/IAM/Glue experience from local emulation.

## Later product layers

1. Streamlit views for source coverage, market/consumer price signals, and weather context.
2. Backtested risk indicators only after the source history supports the selected commodity and horizon.
3. FastAPI and a grounded GenAI assistant over trusted agricultural guidance only after the data platform and user need are established.
