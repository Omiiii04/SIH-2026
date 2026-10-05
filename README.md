# SIH-2026 — Distributed AI Inference Orchestrator

A distributed LLM inference system designed to classify and route queries to the most suitable available worker node. It comprises a centralized FastAPI orchestrator that manages node registration and routing, backed by PostgreSQL and ChromaDB, alongside a Next.js frontend.

## Architecture

```mermaid
graph TD
    Client[Next.js Frontend] -->|HTTP| API[FastAPI Orchestrator]
    
    API -->|Metadata & Status| DB[(PostgreSQL)]
    API -->|Vector Memory| VDB[(ChromaDB)]
    
    API -.->|Routes Query| W1[Worker Node 1]
    API -.->|Routes Query| W2[Worker Node N]
```

## Tech Stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Next JS](https://img.shields.io/badge/Next-black?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/postgresql-4169e1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white)

## Prerequisites

- **Docker & Docker Compose** (for PostgreSQL and ChromaDB)
- **Python 3** (for the orchestrator)
- **Node.js 20+** (for the frontend)

## Installation

### 1. Infrastructure Services
Start PostgreSQL and ChromaDB using Docker Compose.

```bash
docker-compose up -d
```

### 2. Orchestrator (Backend)
Navigate to the root directory, configure the environment, and start the FastAPI server.

```bash
cp .env.example .env
# Edit .env to set your specific database credentials if needed.

pip install -r orchestrator/requirements.txt
python -m uvicorn orchestrator.main:app --host 0.0.0.0 --port 8000 --reload
```

### 3. Frontend
Navigate to the frontend directory, install dependencies, and run the development server.

```bash
cd frontend
cp .env.local .env.local  # If not already present
npm install
npm run dev
```

## Configuration

### Orchestrator Variables (`.env`)

| Variable | Required | Description | Default |
|---|---|---|---|
| `APP_NAME` | No | Application name | `"SIH-2026 Orchestrator"` |
| `APP_VERSION` | No | Application version | `"0.1.0"` |
| `DEBUG` | No | Debug mode flag | `false` |
| `HOST` | No | Orchestrator server host binding | `0.0.0.0` |
| `PORT` | No | Orchestrator server port | `8000` |
| `POSTGRES_HOST` | No | PostgreSQL host | `localhost` |
| `POSTGRES_PORT` | No | PostgreSQL port | `5432` |
| `POSTGRES_DB` | No | PostgreSQL database name | `sih2026` |
| `POSTGRES_USER` | No | PostgreSQL user | `sih_user` |
| `POSTGRES_PASSWORD` | No | PostgreSQL password | `change_me_in_production` |
| `CHROMA_HOST` | No | ChromaDB host | `localhost` |
| `CHROMA_PORT` | No | ChromaDB port | `8001` |
| `CHROMA_COLLECTION` | No | ChromaDB collection name | `conversation_memory` |
| `NODE_N_URL` | No | LM Studio base URL for worker node (N) | None |
| `NODE_N_NAME` | No | Display name for worker node (N) | None |
| `NODE_N_PRIORITY` | No | Scheduling priority for node (N) | None |
| `NODE_N_ENABLED` | No | Node enabled flag | None |
| `HTTP_TIMEOUT` | No | Timeout for HTTP client | `30.0` |
| `HTTP_MAX_RETRIES` | No | Max retries for HTTP client | `3` |
| `HEALTH_CHECK_INTERVAL` | No | Health check interval in seconds | `30` |

### Frontend Variables (`frontend/.env.local`)

| Variable | Required | Description | Default |
|---|---|---|---|
| `ORCHESTRATOR_URL` | No | Base URL for the orchestrator proxy | `http://127.0.0.1:8000` |

## Project Structure

```text
database/       # PostgreSQL and ChromaDB interaction modules
frontend/       # Next.js web application
nodes/          # Internal orchestrator modules for node registry and capabilities
orchestrator/   # FastAPI main application and routing logic
scripts/        # Integration tests and load testing scripts
tests/          # Pytest suite
```

## Testing

The project uses `pytest` for the backend.

```bash
# Run the entire test suite
pytest

# Run tests filtering out the slower integration ones
pytest -m "not integration"
```

## License

Licensed under the **Apache License, Version 2.0**. See the [LICENSE](LICENSE) file for details.
