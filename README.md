# GCP Data Pipeline

A daily data pipeline on Google Cloud that tracks how clean Great Britain's electricity is, by region and time of day. It ingests data with Python, loads it into BigQuery, transforms and tests it with dbt, runs on a schedule, and shows the results on a dashboard.

## Status

Work in progress. Started December 2026.

## Problem description

Which Great Britain regions have the cleanest electricity at which times of day, and how much does that depend on wind?

The pipeline pulls half-hourly carbon intensity and generation mix for the 14 GB regions. It shows when and where power is cleanest. For Great Britain as a whole, it also shows how often the forecast matched what actually happened; the regional data has forecasts only.

It is for households and small businesses that can shift flexible loads, such as EV charging, heat pumps or dishwashers. For example, someone in London could see whether overnight charging is cleaner, and someone in South Wales might find a different pattern.

## Architecture

```mermaid
flowchart LR
    API["<b>Carbon Intensity API</b><br/>Public source of half-hourly GB carbon intensity and generation mix as JSON, no login needed"]
    ING["<b>Python ingestion job</b><br/>Calls the API for the day's national, generation and regional data, and saves each response unchanged"]
    GCS[("<b>Cloud Storage: raw JSON</b><br/>Cheap permanent store of every raw file, so history can be reloaded without the API")]
    LOAD["<b>Load job</b><br/>Loads each day's raw files into BigQuery, replacing that day if re-run"]
    BQ[("<b>BigQuery: raw tables</b><br/>The JSON loaded as tables you can query, still nested and uncleaned")]
    DBT["<b>dbt: cleaned tables</b><br/>SQL models that flatten regions and generation mix, convert UTC to UK time, drop the region totals, and test the results"]
    DASH["<b>Looker Studio dashboard</b><br/>Charts showing when and where electricity is cleanest"]
    AF["<b>Airflow: daily schedule</b><br/>Runs ingestion, the load and dbt once a day, in order, retrying failed steps"]
    TF["<b>Terraform</b><br/>Creates the bucket and dataset from code, so the setup can be rebuilt or torn down in one command"]
    MON["<b>Monitoring and cost control</b><br/>Alerts on failed runs and stale data, a query cost limit and a budget alert"]

    API --> ING
    ING --> GCS
    GCS --> LOAD
    LOAD --> BQ
    BQ --> DBT
    DBT --> DASH
    AF -.runs.-> ING
    AF -.runs.-> LOAD
    AF -.runs.-> DBT
    TF -.creates.-> GCS
    TF -.creates.-> BQ
    AF -.alerts.-> MON
    BQ -.alerts.-> MON
```

Solid arrows show the data moving from left to right. Dotted arrows show what runs, creates or watches each part.

## Plan

1. Ingest data with Python
2. Load into BigQuery
3. Transform with dbt or Dataform
4. Add data quality tests
5. Schedule with Airflow in Docker
6. Automate testing with CI/CD (GitHub Actions)
7. Define infrastructure with Terraform
8. Monitoring and cost control
9. Dashboard with two charts (Looker Studio)

## Data

[UK Carbon Intensity API](https://carbonintensity.org.uk) from the National Energy System Operator: half-hourly carbon intensity of Great Britain's electricity. Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

What each endpoint returns, and what to watch out for: [data exploration notes](docs/data-exploration.md).

## How to run it

To be added as each stage is finished.
