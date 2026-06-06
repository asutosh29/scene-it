# SceneIt!
Your one-stop solution for event management!

## Prerequisites

- Python 3.12+
- PostgreSQL (for local dev without Docker)

## Quick Start (Local)

```bash
# Setup
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Configure
cp .env.example .env
# Edit .env with your PostgreSQL credentials

# Run
python run.py
```

App starts at `http://localhost:5000`. Tables are created automatically on first run.

## Run with Docker (Full Dev Environment)

Spins up both the app and a PostgreSQL instance locally.

```bash
docker compose -f docker-compose.dev.yml up
```

## Run with Docker (Production)

Connects the app to your hosted PostgreSQL. Requires a `.env` file with `POSTGRES_URL` and `SECRET_KEY`.

```bash
docker compose up
```

## Deployment

Push to `main` — Vercel auto-deploys the app. Set `POSTGRES_URL` and `SECRET_KEY` in your Vercel project's environment variables.
