# Financial Data Warehouse

A PostgreSQL star-schema data warehouse for market data, with a Python ETL pipeline that loads it from the Financial Modeling Prep API and a Flask web application for loading and charting the data.

The warehouse was built to feed machine-learning models for algorithmic trading research.

**Scope.** This public repository contains the warehouse schema, the ETL pipeline and the web application, loaded with a small demo dataset. The full research system, including the multi-year historical data, the forecasting models and their evaluation, is kept in a private repository maintained with the research supervisor. The modelling work and results are described in the publications listed at the end of this README.

## Architecture

```mermaid
flowchart LR
    API[Financial Modeling Prep API] --> E[Extract]
    E --> T[Transform]
    T --> L[Load with SQLAlchemy]
    L --> DW[(PostgreSQL star schema)]
    DW --> APP[Flask app with Plotly charts]
```

The application runs as a set of Docker containers: the Flask app (served with gunicorn), PostgreSQL, pgAdmin for database inspection, and Redis.

## Data model

The warehouse is a star schema with surrogate keys. `fact_market_metrics` is the central fact table for stocks, commodities and indices; bond yields sit in their own fact table because their shape is different (one yield curve per date, with a column for each maturity).

| Table | Type | Contents |
|---|---|---|
| `fact_market_metrics` | Fact | Price, volume, market cap, EPS, P/E and VWAP per symbol and timestamp |
| `bond_market_metrics` | Fact | US Treasury yields from 1 month to 30 years, per date |
| `dim_date` | Dimension | Timestamp with hour, day, week, month, quarter, year, fiscal year and weekend flag |
| `dim_stock` | Dimension | Company profile and ratios: sector, industry, country, beta, return on equity, dividend yield, debt/equity |
| `dim_exchange` | Dimension | Exchange name, symbol, opening and closing hours, timezone |
| `dim_commodity` | Dimension | Commodity symbol, name, currency |
| `dim_index` | Dimension | Index symbol, name, currency |
| `dim_bond` | Dimension | Treasury series |

The DDL is in [`app/dw_creation.sql`](app/dw_creation.sql).

## Coverage

The symbols to load are set in [`app/controllers/config.yaml`](app/controllers/config.yaml). The current configuration covers three stocks (AAPL, MSFT, GOOG), five commodities, three US indices (Dow Jones, S&P 500, Nasdaq Composite), fourteen exchanges and US Treasury yields. Adding a symbol is a one-line change to the config file.

## ETL pipeline

The pipeline lives in [`app/etl`](app/etl) and has three stages:

- **Extract:** an API client with one module per endpoint (quotes, company profiles, financial ratios, exchanges, symbol lists, historical prices and Treasury yields).
- **Transform:** cleans and normalises each response, for example standardising symbols, parsing exchange hours and timezones, and deriving the calendar attributes for `dim_date`.
- **Load:** writes dimensions first, then resolves their surrogate keys when inserting fact rows.

[`app/controllers/main_controller.py`](app/controllers/main_controller.py) orchestrates each load, and the Data Settings page in the web app triggers them.

## Web application

After registering and logging in, users can:

- run each data load (stocks, exchanges, commodities, indices, bonds, quote snapshots, bond metrics) from the Data Settings page;
- chart any loaded symbol on the Visualization page, with optional overlays for volume, market cap, EPS, P/E and VWAP, using Plotly.

Passwords are stored as hashes (Werkzeug), and the API key and database credentials are read from environment variables.

## Screenshots

Taken from a local run loaded with about a week of quote snapshots (April 2025).

| | |
|---|---|
| ![Login page](docs/screenshots/01-login.png) | ![Dashboard with record counts and date range](docs/screenshots/02-dashboard.png) |
| **Login.** Flask-Login authentication. | **Dashboard.** Record counts per dimension, fact row count and the date range loaded. |
| ![Visualization form](docs/screenshots/03-visualization-form.png) | ![Commodity price chart](docs/screenshots/04-visualization-chart.png) |
| **Visualization.** Choose asset type, symbol, date range and overlays. | **Chart.** Interactive Plotly line chart, here silver (SIUSD) prices. |
| ![Data settings page](docs/screenshots/05-data-settings.png) | |
| **Data Settings.** One button per load: stocks, exchanges, commodities, indices, bonds, quote snapshots and bond metrics. | |

## Run it locally

You need Docker and a Financial Modeling Prep API key.

```bash
git clone https://github.com/DolcySareen/Financial-Data-Warehouse-ML-Forecasting-System.git
cd Financial-Data-Warehouse-ML-Forecasting-System
cp .env.example .env        # then fill in your own values
docker compose up --build
```

The app is served at http://localhost:5000 and pgAdmin at http://localhost:8888.

## Project structure

```
app/
├── controllers/        # load orchestration and symbol configuration
├── etl/
│   ├── extract/        # API client and endpoint modules
│   ├── transform/      # cleaning and reshaping
│   └── loading/
├── models/             # SQLAlchemy models for dimensions and facts
├── views/              # Flask routes and forms
├── templates/, static/
├── dw_creation.sql     # warehouse DDL
└── db_connection.py
docker-entrypoint-initdb.d/   # database initialisation
tests/
Dockerfile, docker-compose.yml, azure-pipelines.yml, deploy.sh, gunicorn_config.py
```

## Tests and deployment

Unit tests for the web application's routes are in [`tests`](tests) (run with `python -m unittest tests.test_app`). The Azure Pipelines definition in [`azure-pipelines.yml`](azure-pipelines.yml) runs on pushes to the `development` branch and deploys with [`deploy.sh`](deploy.sh).

## Limitations and next steps

- The sample data is small: the screenshots show 64 fact rows spanning about a week. Stock facts are loaded as quote snapshots, and the historical backfill function (`execute_fact_historical`) is a stub, so only Treasury yields are loaded over a multi-year window (five years).
- Running a load twice inserts duplicate snapshot rows, because `fact_market_metrics` has no unique constraint on symbol and date. A unique key with an upsert is the next fix.
- `beta` and `vwap` on the fact table are not populated yet, and fact rows do not link to the exchange dimension.
- Loads run on demand from the web interface. Redis and Celery are provisioned for scheduling, but a scheduled refresh is not wired in yet.
- Loaders insert and commit one row at a time. Batching inserts would speed up large loads.
- Test coverage is limited to the landing and portal routes, and the pipeline deploys without a test stage.

## Publications

- *ETL process automation and data warehouse implementation for algorithmic trading ML modeling.* IEEE SysCon 2025.
- *Algorithmic trading using machine learning for forecasting and data warehouse automation.* IEEE SysCon 2025.

Developed as a research project at Okanagan College. See the papers for the full author list.
