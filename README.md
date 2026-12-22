# Modern Data Warehouse

**Status: in development · Target architecture and repository structure prepared.** No working deployment or benchmark results are claimed yet.

Build an ELT analytics warehouse for synthetic online retail orders, customers, products and payments. The goal is reproducible dimensional models and reliable revenue reporting.

## Target architecture

![Target architecture](docs/architecture.png)

[Architecture in French](docs/architecture-fr.png) · [Technical design and acceptance criteria](docs/architecture.md) · [Portfolio](https://massambagueye.github.io/projects/modern-data-warehouse/)

## Repository structure

```text
docs/
data/
ingestion/
orchestration/dags/
warehouse/sql/
transform/models/staging/
transform/models/intermediate/
transform/models/marts/
transform/tests/
transform/snapshots/
bi/
tests/
config/
```

Folder READMEs describe planned responsibilities. Runtime code, dependencies, configuration and execution instructions will be added progressively.

## Implementation roadmap

- [x] Define target architecture and initial folder structure
- [ ] Generate sample source data and define data contracts
- [ ] Set up Snowflake and least-privilege roles
- [ ] Implement incremental ELT and Airflow DAG
- [ ] Create dbt staging, intermediate and dimensional marts
- [ ] Add freshness, uniqueness, referential integrity and revenue reconciliation tests
- [ ] Build Power BI semantic model and validate incremental reruns
- [ ] Implement CI and document reproducible local/demo runs

## Intended validation

Repeated ingestion of the same batch does not duplicate facts; referential integrity tests pass; source and mart revenue reconcile; reruns are documented.

## Running locally

This is an initial design scaffold, not yet a runnable application. Follow the roadmap before running services. Do not commit real credentials or private data.

Author: Massamba GUEYE
