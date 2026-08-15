# Project Configuration

## Snowflake Environment

- **Database:** DEMO_DB
- **Schema:** TPCH_TRANSFORMED
- **Warehouse:** DEMO_WH

## Source Data

Source data comes from `SNOWFLAKE_SAMPLE_DATA.TPCH_SF1`. All raw tables must be referenced through `_sources.yml` — never reference source tables directly in models.

## dbt

- Build all models: `dbt build --project-dir dbt/`
- Build a single model: `dbt build --select <model_name> --project-dir dbt/`
- Model files use snake_case naming convention

## Git Workflow

- Feature branches follow the pattern: `feature/<description>`
- PRs are required before merging to main

## Tooling

This project uses CoCo Desktop. Do not use the `cortex` CLI command.
