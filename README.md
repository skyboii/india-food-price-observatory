# India Food-Price Early Warning Observatory

An open, reproducible project for public planners to examine how weather and crop-production signals relate to mandi activity and consumer food prices. The project will report data coverage, freshness, and uncertainty alongside its analysis.

## Current status

**Data feasibility gate: in progress.** We have profiled the full UPAg APY file, the state-level retail-price CSV, and five years of NASA POWER weather at a Hooghly district-headquarters point. West Bengal Rice is a plausible probe commodity: UPAg contains Rice rows across 2013-2014–2024-2025, and the retail file has 3,121 nonmissing daily Rice prices from 2015-01-02 through 2023-11-03. APY season coverage changes in the latest years, the retail mirror's reuse terms remain unresolved, and the CEDA Agmarknet markets endpoint has timed out. Mandi units, a reliable historical price extract, and compatible cross-source grains are still open. No ingestion pipeline or model has been started. See [the feasibility report](docs/DATA_FEASIBILITY.md).

## Project principles

- Use real, attributable public data only. Do not substitute synthetic records for missing sources.
- Do not present mandi-to-retail price differences as a middleman margin or make causal claims without a suitable study design.
- Keep farmer-side market signals and consumer affordability distinct.
- Keep raw datasets and credentials out of Git.
- Use local services and no-billing cloud sandboxes only.

## Planned engineering stack

The staged skill suite is Python, SQL, Bash, Git/GitHub, Airflow, PySpark/Spark SQL, dbt, Great Expectations, Docker Compose, MinIO, Parquet/Delta Lake, Terraform for local MinIO setup, and GitHub Actions. BigQuery Sandbox and Databricks Free Edition are separate learning targets; neither is required to run the local project.

Kafka is a later option for newly observed daily source updates. It will only be added if the verified source cadence and use case justify it.

## Start here

- [Project brief](docs/PROJECT_BRIEF.md)
- [Candidate sources and known limits](docs/DATA_SOURCES.md)
- [Data feasibility gate](docs/DATA_FEASIBILITY.md)
- [Architecture and skill suite](docs/ARCHITECTURE.md)
- [Roadmap](docs/ROADMAP.md)
- [GitHub workflow](docs/GITHUB_WORKFLOW.md)

The next milestone is to close the feasibility gate: settle reuse terms, obtain a reliable historical mandi slice with units and geography, and document a defensible time/geography alignment for the Rice candidate. Only then will we create the implementation issue and begin the batch pipeline.
