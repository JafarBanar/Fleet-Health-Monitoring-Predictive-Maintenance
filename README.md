# Fleet Health Monitoring Dashboard

A Streamlit dashboard for vehicle telemetry stored in Azure SQL, with a separate script for fault classification and engine temperature forecasting.

## What it does

- **Dashboard** (`app/streamlit_app.py`): reads the `vehicle_telemetry` table, shows the number of vehicles, records and critical faults (`fault_code` 2), plots speed and engine temperature for a selected vehicle, and lists readings with engine temperature above 110 °C.
- **Analysis** (`etl/ml_analysis.py`): trains an XGBoost classifier that predicts `fault_code` from speed, engine temperature and battery voltage, prints a classification report, and fits a Prophet forecast of engine temperature for vehicle `V001`. It runs on its own and is not part of the dashboard.
- **Loading** (`etl/etl_upload_data.py`, `etl/etl_blob_to_sql.py`): upload telemetry to Azure SQL from a local CSV or from Azure Blob Storage.

Sample data is in `data/telemetry_data.csv`.

![Dashboard Screenshot](screenshots/1.png)

## Prerequisites

- Python 3
- An Azure SQL database
- ODBC Driver 17 for SQL Server

## Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/JafarBanar/Fleet-Health-Monitoring-Predictive-Maintenance.git
   cd Fleet-Health-Monitoring-Predictive-Maintenance
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt python-dotenv
   ```
   The scripts in `etl/` also need packages that are not in `requirements.txt`, such as `sqlalchemy`, `xgboost`, `scikit-learn`, `prophet` and `azure-storage-blob`.

4. **Configure environment variables**
   Copy `.env.example` to `.env` and fill in your values. The dashboard reads `SQL_SERVER`, `SQL_USER` and `SQL_PASSWORD` from it; the database name `fleettelemetrydb` is set in the code. The `etl/` scripts do not load `.env`, so export the variables in your shell before running them.

5. **Run the dashboard**
   ```bash
   streamlit run app/streamlit_app.py
   ```
   It is served at `http://localhost:8502` (set in `.streamlit/config.toml`).

## Project structure

```
app/streamlit_app.py    Streamlit dashboard
etl/                    Upload, analysis and Azure token login scripts
data/                   Sample telemetry CSV
tests/                  SQL login connection check
screenshots/            Dashboard screenshot
requirements.txt        Dashboard dependencies
```

## License

MIT, see [LICENSE](LICENSE).
