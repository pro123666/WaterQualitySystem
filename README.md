# Water Quality System · 水质监测记录管理

A Flask and SQLAlchemy prototype for managing water-quality monitoring records.

## Features / 功能

- Create, query, edit and delete monitoring records in the database-backed mode.
- Organize records by monitoring point and date.
- View threshold-based alerts in the browser.
- Preview the interface without a database.

## Local UI preview

The repository includes a database-free mode intended for interface inspection. Clone the repository, install the Python dependencies in a virtual environment, and run:

```sh
python -m venv .venv
# Activate the virtual environment for your OS
python -m pip install -r requirements.txt
# macOS / Linux
DISABLE_DB=true python app.py
```

On Windows PowerShell, after installing the dependencies:

```powershell
$env:DISABLE_DB = "true"
python app.py
```

Open the local address printed by Flask. This mode displays the interface with empty records; it does not demonstrate persisted writes or live water monitoring.

## Database-backed mode

Use your own local MySQL database and environment configuration. The application uses SQLAlchemy and PyMySQL. See [schema migration notes](sql/README.md) for the documented migration workflow. Do not commit database passwords, mail credentials, or application secrets. Browser threshold flags are not a persistent notification service.

## Structure

- [app.py](app.py) — Flask routes and configuration
- [models.py](models.py) — SQLAlchemy models
- [templates/](templates/) — page templates
- [static/](static/) — frontend assets
- [sql/](sql/) — migration documentation

This is a prototype; the local instructions describe the source configuration rather than a verified public deployment.
