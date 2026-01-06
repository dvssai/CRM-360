# CRM-360 — Power BI Dashboard & Data Ecosystem

CRM-360 is an executive Power BI dashboard built on a scalable data ecosystem using Azure Blob Storage, Snowflake, and Python-driven transformations executed in Jupyter notebooks. Raw data is landed to Azure Blob Storage, ingested into Snowflake (schema: CRM_raw), processed and cleaned in Jupyter/Python, then written back to Snowflake (schema: CRM_cleaned) where final datatypes and schema are enforced. Power BI consumes CRM_cleaned for star-schema modeling and interactive visualizations; PBIX files are published to Power BI Service with a scheduled weekly refresh at 2:00 PM IST.

## Project overview

Goals
- Centralize raw datasets in Azure Blob Storage for availability and secure storage.
- Use Python + Jupyter for flexible cleaning and Snowflake for high-performance analytical storage.
- Maintain separate raw and curated zones (CRM_raw → CRM_cleaned) for reproducibility.
- Deliver an interactive executive dashboard in Power BI with a weekly automated refresh.

Tech stack
- Storage: Azure Blob Storage (landing/raw + curated)
- Database / Analytics: Snowflake (CRM_raw, CRM_cleaned)
- ETL / Analysis: Python in Jupyter notebooks (consider Snowpark / Databricks for scale)
- BI: Power BI Desktop + Power BI Service (scheduled refresh)
- Secrets: Azure Key Vault recommended
- CI/CD / automation: GitHub Actions, ADF / Synapse / Prefect optional for orchestration

## Repository layout (recommended)
- /docs — architecture diagrams, runbooks, data dictionary
- /etl — Jupyter notebooks, Python modules and utilities for cleaning/analysis
- /sql — Snowflake DDL, staging & transformation SQL
- /powerbi — PBIX files, templates, measure documentation
- /.github — CI/CD workflows and templates
- /tests — unit/integration tests for ETL and SQL

## Operational runbook (high-level)
1. New raw files arrive in Azure Blob Storage (landing/raw container).
2. COPY INTO Snowflake -> CRM_raw (or use Snowpipe for near-real-time).
3. Trigger Jupyter notebook job (or scheduled job) to:
   - read from CRM_raw,
   - run cleaning, deduplication, enrichment in Python,
   - write final datasets into Snowflake staging or CRM_cleaned.
4. Apply SQL datatype changes and final schema adjustments in Snowflake (versioned SQL).
5. Power BI dataset refresh picks up CRM_cleaned changes (scheduled weekly at 2:00 PM IST).
6. Monitor ETL and refresh logs; alert on failures and anomalies.

## Best practices & immediate recommendations
- Orchestration: Run notebooks via an orchestrator (Azure Data Factory, Synapse Pipelines, Prefect, or GitHub Actions) so jobs are scheduled, retried, and audited.
- Reduce data movement: For heavy transforms, run close to data (Snowpark or Databricks) rather than pulling large extracts locally.
- Version control: Keep notebooks, SQL DDL, and transformation scripts under source control. Convert long-running notebooks to parameterized scripts/modules where possible.
- Incremental refresh: Configure Power BI Incremental Refresh for large fact tables to avoid full dataset refreshes.
- Observability: Log ETL runs to an audit table (run_id, start/end, rows_in, rows_out, errors). Add alerts for failures and row-count drift.
- Security: Use Azure Key Vault for secrets and managed identities for service authentication. Implement least privilege for Snowflake roles.
- Cost control: Use separate Snowflake warehouses for ELT vs BI, enable auto-suspend, and monitor usage/costs.
- Data quality: Add automated checks (null ratios, unique key checks, range validations) and fail pipelines on critical errors.

## Snowflake & Power BI notes
- Ingest Parquet or compressed files into Snowflake via COPY INTO from Azure Blob Storage for efficiency.
- Maintain CRM_raw (immutable landing) and CRM_cleaned (curated) schemas for reproducibility.
- Use surrogate numeric keys in Snowflake for joins to reduce cardinality issues in Power BI modeling.
- Consider materialized views or aggregate tables for expensive repeated aggregations consumed by the PBIX.
- Verify Power BI Service timezone settings and scheduled refresh configuration to ensure weekly refresh runs at 2:00 PM IST.

## Onboarding & documentation
- docs/DATA_DICTIONARY.md — describe each field in CRM_raw and CRM_cleaned.
- docs/ARCHITECTURE.md — simple diagram and component descriptions.
- etl/README.md — how to run notebooks locally and parameters (.env.example).
- sql/schema.sql — versioned DDL for main tables.

## Next steps I can help with
- Create README + docs scaffold in a branch and open a PR.
- Convert key notebook steps into parameterized Python scripts or a scheduled pipeline (ADF / Prefect / GitHub Actions).
- Generate Snowflake DDL for CRM_cleaned tables from a sample schema you provide.
- Draft a GitHub Actions CI workflow to run tests and validate notebooks.

Maintainer: dvssai
