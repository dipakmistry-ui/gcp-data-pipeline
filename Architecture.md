```mermaid
flowchart LR
    API[Carbon Intensity API] --> ING[Python ingestion job]
    ING --> GCS[(Cloud Storage: raw JSON)]
    GCS --> BQ[(BigQuery: raw tables)]
    BQ --> DBT[dbt: cleaned tables]
    DBT --> DASH[Looker Studio dashboard]
    AF[Airflow: daily schedule] -.runs.-> ING
    AF -.runs.-> DBT
    TF[Terraform] -.creates.-> GCS
    TF -.creates.-> BQ
```
