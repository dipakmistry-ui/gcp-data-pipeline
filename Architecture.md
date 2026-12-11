```mermaid
flowchart LR
    API["<b>Carbon Intensity API</b><br/>Public source of half-hourly UK<br/>carbon intensity and generation<br/>mix as JSON, no login needed"]
    ING["<b>Python ingestion job</b><br/>Calls the API for the day's data<br/>and saves the response unchanged"]
    GCS[("<b>Cloud Storage: raw JSON</b><br/>Cheap permanent store of every<br/>raw file, so history can be<br/>reloaded without the API")]
    BQ[("<b>BigQuery: raw tables</b><br/>The JSON loaded as tables you<br/>can query, still nested and uncleaned")]
    DBT["<b>dbt: cleaned tables</b><br/>SQL models that flatten regions and<br/>generation mix, fix timestamps,<br/>drop aggregate regions, and test"]
    DASH["<b>Looker Studio dashboard</b><br/>Charts showing when and where<br/>electricity is cleanest"]
    AF["<b>Airflow: daily schedule</b><br/>Runs ingestion then dbt once a day,<br/>in order, retrying failed steps"]
    TF["<b>Terraform</b><br/>Creates the bucket and dataset<br/>from code, so the setup can be<br/>rebuilt or torn down in one command"]

    API --> ING
    ING --> GCS
    GCS -- load --> BQ
    BQ --> DBT
    DBT --> DASH
    AF -.runs.-> ING
    AF -.runs.-> DBT
    TF -.creates.-> GCS
    TF -.creates.-> BQ
```
