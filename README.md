# Procurement Spend Platform

End-to-end analytics engineering project on real US federal procurement data (USAspending.gov).
It covers the full data lifecycle: ingest, process, store, orchestrate, consume, with tests, CI and benchmarks.

Status: work in progress (4-week build). This README is updated as each stage lands.

## Data

- Source: USAspending.gov Award Data Archive (https://www.usaspending.gov/download_center/award_data_archive)
- Scope: contract transactions, [X] fiscal year(s), [X] million rows
- Raw files are not committed. The download script recreates them.

## Lifecycle

| Stage | What happens | Tools |
|---|---|---|
| Ingest | Download files, convert to Parquet | Python, DuckDB |
| Process | Staging, dimensions, facts, marts, tests | dbt |
| Store | Bronze Delta tables, gold marts | Microsoft Fabric, Delta Lake |
| Orchestrate | Scheduled DAG with retries and alerts, CI on every PR | Airflow, GitHub Actions |
| Consume | Power BI report | Power BI |
| Quality and AI | Tests, contracts, LLM-drafted docs, duplicate vendor detection | dbt tests, embeddings |

## Repo structure

- ai/ : LLM client, doc drafting, vendor deduplication
- airflow/ : DAGs and Airflow Docker setup
- data/ : local data (git-ignored)
- dbt/ : dbt project (staging, intermediate, marts, snapshots, tests)
- docs/ : benchmarks, design decisions, failure handling
- ingestion/ : download and Parquet conversion scripts
- notebooks/ : Fabric notebooks

## How to run

Added once the Docker setup is working (Week 1).

## Results

Row counts, runtimes and benchmarks are added as they are measured.
