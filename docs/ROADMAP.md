# Roadmap

## 0. Data gate and repo workflow

- [ ] Connect the repository to GitHub and create a GitHub Project board using the workflow documented in `GITHUB_WORKFLOW.md` (no remote is currently configured).
- [x] Retrieve source samples for APY, Agmarknet, consumer prices, and weather; profile the full UPAg, state retail-price CSV, and five-year NASA POWER point series.
- [ ] Reconcile reuse terms for the consumer-price mirror; record NASA POWER attribution in any published outputs; verify mandi price units and obtain a reliable historical mandi slice (CEDA markets calls currently time out).
- [ ] Document geography, season, and temporal alignment for a pilot commodity. Rice in West Bengal is a candidate, not a final selection: latest UPAg years lack Rabi rows and mandi compatibility remains unverified.
- [ ] Record a feasibility decision in `DATA_FEASIBILITY.md` before starting the production ingestion pipeline.
- [ ] Tie the first implementation to a GitHub Issue after the remote is connected; see `AGENTS.md` and `GITHUB_WORKFLOW.md`.

If the feasibility gate fails, return to planning before changing sources or project scope.

## 1. Reliable batch foundation

- Build Python source adapters with retries, incremental checkpoints, and idempotent writes.
- Store permitted snapshots in local MinIO/Parquet and document schemas and lineage.
- Orchestrate ingestion with Airflow; transform with Spark and dbt; validate with Great Expectations.
- Add Docker Compose, Terraform for local MinIO setup, and GitHub Actions.

## 2. Public observatory

- Publish source freshness, missingness, and coverage views.
- Analyze crop production, mandi arrivals/prices, consumer prices, and weather at defensible shared grains.
- Keep consumer and producer-side signals distinct and avoid causal claims.

## 3. Scalable and streaming practice

- Load a permitted curated dataset into BigQuery Sandbox for warehouse SQL practice.
- Port a Spark/Delta workflow to Databricks Free Edition.
- Add Kafka only if actual daily source updates support a meaningful incremental event use case.

## 4. Predictive and GenAI extensions

- Select a pilot commodity, target, and warning horizon in a separate planning review after feasibility results.
- Compare risk indicators/forecasts against a simple baseline with time-based backtests and uncertainty reporting.
- Later add FastAPI and retrieval over vetted agricultural guidance with citations; keep it separate from unsupported farm-specific advice.
