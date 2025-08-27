# Unity Trial Scheduler

## Overview
This Unity plugin schedules VR trials and logs events in BIDS format, including eye tracking data.

## Setup
Install dependencies using:

```bash
pip install -r requirements.txt
```

Run the development server with:

```bash
uvicorn app.main:app --reload
```

## Test Data
A sample dataset is provided in the `data` folder to help you get started with input formats. You can replace it with your own data.

## Endpoints
- GET `/` : Basic project info.
- GET `/api/health` : Health check, returns `{ "status": "ok" }`.
- POST `/api/process` : Process request and enrich with CSV lookup.

Example:

```bash
curl -s http://localhost:8000/api/health

curl -s -X POST http://localhost:8000/api/process \
  -H 'Content-Type: application/json' \
  -d '{"sample_id": 1, "value": 2.0}'
```

## API Quick Reference

- GET `/api/health`: Service health.
- POST `/api/process`: Log/export BIDS events (stub).
- GET `/`: Basic project info.

## Contributor Quickstart

```bash
# 1) Create and activate a virtualenv
python3 -m venv .venv && source .venv/bin/activate

# 2) Install dependencies (prefer editable + dev extras)
pip install -U pip
pip install -e .[dev] || pip install -r requirements.txt

# 3) Run the API locally
uvicorn app.main:app --reload

# 4) Run tests and checks
pytest -q
black . && isort . && flake8 app tests && mypy app

# 5) Commit using Conventional Commits
# e.g., feat: add BIDS events logging
```
