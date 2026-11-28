# Agent instructions

## Work tracking

- Before changing project code or data contracts, check the repository's GitHub Issues and Project board when the remote repository is connected.
- Tie implementation work to an existing issue. If no issue exists, describe the proposed issue in the response and let the user choose whether to create it.
- Keep issue descriptions concrete: problem, acceptance criteria, source/data dependencies, and relevant limits.
- Update the issue with the result, evidence, and any blocked dependency when work is complete.
- Do not create a separate ticketing service or tracker repository. GitHub Issues and Projects are the ticket system; Markdown docs hold durable project guidance and decisions.

## Data and analysis

- Do not use synthetic or fabricated agricultural observations in the project.
- Do not commit raw third-party datasets, credentials, access tokens, or private data.
- Record source, retrieval time, license/terms, schema, spatial and temporal granularity, and transformations for every dataset.
- Preserve source snapshots and lineage locally where terms permit; commit only code, metadata, and permitted small fixtures with attribution.
- Do not make crop-specific recommendations, causal claims, or price-transmission claims until coverage, validation design, and limits are documented.
- Keep consumer prices separate from producer/mandi prices. Do not describe their difference as a retail markup or intermediary margin without an appropriate method.

## Cost and infrastructure

- Do not create paid cloud resources or require a billing account/payment card.
- Use Docker Compose and local services for the main development path.
- BigQuery Sandbox and Databricks Free Edition are optional learning environments with provider limits; do not make local development depend on them.
- MinIO is an S3-compatible local service, not Amazon S3. Describe it accurately.
- Add Kafka only after the batch path works and verified source updates justify event processing.

## Collaboration

- Keep this file and `docs/` aligned with decisions made in planning conversations.
- Before expanding scope, summarize what is complete, evidence gathered, and the proposed next milestone.
- Do not run tests or formatters that modify files unless the user asks for verification or formatting.
