[README.md](https://github.com/user-attachments/files/35699457/README.md)
# YouTube API ELT Pipeline

An end-to-end Data Engineering project that extracts data from the YouTube Data API, loads it into PostgreSQL and transforms it into structured data for analysis.

The pipeline uses Apache Airflow for workflow orchestration, Docker for containerization, Soda for data quality validation, and GitHub Actions for automated testing.

## Project Objectives

- Extract YouTube data through a REST API using Python.
- Build a reliable Extract, Load, Transform (ELT) pipeline.
- Store and transform data in PostgreSQL.
- Automate workflows using Apache Airflow DAGs.
- Implement automated testing and data quality checks.
- Create a reproducible, containerized development environment.

## Pipeline Architecture

```mermaid
flowchart TD
    A[YouTube Data API v3] --> B[Python Data Extraction]
    B --> C[Raw JSON Data]
    C --> D[Load into PostgreSQL]
    D --> E[SQL Data Transformation]
    E --> F[Soda Data Quality Checks]
    G[Apache Airflow] -. Orchestration .-> B
    G -. Orchestration .-> D
    G -. Orchestration .-> E
    G -. Orchestration .-> F
    H[GitHub Actions] --> I[Automated Tests]
```

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python 3.10 | API integration and pipeline logic |
| PostgreSQL | Data storage and SQL transformations |
| Apache Airflow 2.9.2 | Workflow orchestration and scheduling |
| Docker / Docker Compose | Containerized development environment |
| YouTube Data API v3 | External data source |
| Postman | API exploration and testing |
| DBeaver / psql | Database management and SQL queries |
| pytest | Unit and integration testing |
| Soda Core | Data quality validation |
| GitHub Actions | Continuous integration and automated testing |

## How the Pipeline Works

1. **Extract:** Retrieve YouTube data through API requests and store the response as raw JSON.
2. **Load:** Load the extracted data into a PostgreSQL database.
3. **Transform:** Process and structure the loaded data using SQL and Python.
4. **Validate:** Run data quality checks to identify missing values and duplicate records.
5. **Orchestrate:** Use Airflow DAGs to manage task dependencies and workflow execution.

## Testing and Data Quality

The project incorporates several layers of validation:

| Test type | Purpose |
| --- | --- |
| Unit tests | Validate individual components and configuration |
| Integration tests | Verify YouTube API and PostgreSQL connectivity |
| DAG tests | Validate workflow integrity and execution |
| Data quality checks | Detect null and duplicate video IDs |
| CI | Automate test execution using GitHub Actions |

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Git
- A YouTube Data API v3 key from [Google Cloud Console](https://console.cloud.google.com/)

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd yt_api_elt
```

### 2. Start the Docker environment

From the directory containing the Docker Compose configuration:

```bash
docker compose up --build -d
```

### 3. Configure Airflow

Open the Airflow web interface using the port configured in Docker Compose.

Configure the following Airflow variables:

| Variable | Description |
| --- | --- |
| `api_key` | YouTube Data API key |
| `channel_handle` | Target YouTube channel handle |

Configure the PostgreSQL connection `postgres_db_yt_elt` with the appropriate database credentials and database name `elt_db`.

Never commit API keys, passwords or other secrets to GitHub.

### 4. Run the pipeline

Enable the relevant DAG in Airflow, trigger a run and monitor the task logs. Inspect the resulting data using DBeaver or psql.

### 5. Run tests

From the configured Airflow environment:

```bash
pytest tests/ -v
```

Run Soda data quality checks after the target table has been created and populated:

```bash
soda scan -d pg_datasource \
  -c /opt/airflow/include/soda/configuration.yml \
  /opt/airflow/include/soda/checks.yml
```

## Skills Demonstrated

- Data pipeline development and ELT architecture
- REST API integration with Python
- Relational databases and SQL
- Workflow automation and orchestration
- Docker containerization
- Data quality and automated testing
- Continuous integration with GitHub Actions

## Future Improvements

- Incremental data loading and historical tracking
- Retry strategies and improved error handling
- Cloud deployment
- Analytics dashboards and reporting

## Acknowledgements

This project was developed as part of a hands-on Data Engineering course on Udemy to gain practical experience with modern data engineering tools and workflows.
