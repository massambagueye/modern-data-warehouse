# Target architecture — Modern Data Warehouse

Design status: in development. All runtime components described here are targets, not verified implementations.

![Architecture](architecture.png)

## Intended data flow

1. Generate synthetic commerce data in PostgreSQL or CSV.
2. Python extraction writes timestamped batches; Airflow manages retries and watermarks. Load Snowflake RAW through an internal stage / COPY INTO.
3. dbt transforms RAW into STAGING (typing and deduplication), INTERMEDIATE (business rules) and MARTS (fact_orders, dim_customers, dim_products, dim_date). Model the fact grain at order-item level; plan SCD Type 2 for customer attributes.
4. Power BI consumes curated marts. Reconcile revenue with the source; document lineage, freshness and model ownership.
5. GitHub Actions will validate SQL/dbt changes; isolate Snowflake roles and limit warehouse spend.

## Acceptance criteria

Repeated ingestion of the same batch does not duplicate facts; referential integrity tests pass; source and mart revenue reconcile; reruns are documented.

## Development milestones

- [ ] Generate sample source data and define data contracts
- [ ] Set up Snowflake and least-privilege roles
- [ ] Implement incremental ELT and Airflow DAG
- [ ] Create dbt staging, intermediate and dimensional marts
- [ ] Add freshness, uniqueness, referential integrity and revenue reconciliation tests
- [ ] Build Power BI semantic model and validate incremental reruns
- [ ] Implement CI and document reproducible local/demo runs
