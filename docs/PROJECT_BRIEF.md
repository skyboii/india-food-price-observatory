# Project brief

## Purpose

Create a reproducible public-data observatory for food planners. The initial question is whether weather and crop-production signals can help describe emerging mandi supply and consumer food-price pressure across India.

## Audience

Public and food planners, researchers, and public-interest organizations. The first release is an evidence and monitoring tool, not a farm-specific recommendation service.

## Why this project

India already has broad agricultural and price-monitoring systems. The project will not claim to replace those systems. Its contribution is a transparent, versioned analysis across separately published sources, with explicit data-quality, coverage, and uncertainty reporting.

## Outcomes

1. Make the public data sources and their limitations inspectable.
2. Build reliable batch ingestion and transformation workflows if the data gate passes.
3. Explore production, mandi arrivals/prices, consumer prices, and weather together without treating association as causation.
4. Add backtested price-risk indicators only when historical coverage supports them.

## Non-goals for the first release

- Personalized farm or crop-selection advice.
- Claims that crop choice or mandi prices cause consumer price movements.
- Paid cloud infrastructure.
- A custom JIRA-like application.

## Data principles

Use real public data with documented terms. Do not commit raw datasets or credentials. Report the source, retrieval time, schema, spatial/temporal granularity, freshness, missingness, and transformations.
