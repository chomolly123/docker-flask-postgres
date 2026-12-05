# 3-Tier Flask, PostgreSQL & Nginx Stack (Docker Compose)

A production-style 3-tier web application built with **Nginx**, **Python (Flask)**, and **PostgreSQL**, orchestrated with **Docker Compose**. This project demonstrates reverse proxy routing, internal network isolation, healthchecks, environment-based configuration, and persistent volume storage.

## Architecture

```text
Client (Port 8080) ──▶ Nginx Reverse Proxy (Port 80) ──▶ Flask API (Internal Port 5000) ──▶ PostgreSQL (Port 5432)
```

- **`nginx` (`nginx-proxy`)**: Public entry point listening on host port `8080` and forwarding traffic to `api:5000`.
- **`api` (`flask-api`)**: Python 3.12 Flask REST API isolated on the internal Docker network (`expose: 5000`).
- **`db` (`postgres-db`)**: PostgreSQL 16 Alpine database storing task records in a persistent `pgdata` volume.

## Project Structure

```text
docker-flask-postgres/
├── app.py               # Flask REST API and database logic
├── requirements.txt     # Python dependencies (Flask, psycopg2-binary)
├── Dockerfile           # Image definition for the Flask API
├── docker-compose.yml   # Multi-container orchestration, healthchecks, and volumes
├── nginx/
│   └── default.conf     # Nginx reverse proxy configuration
├── .env.example         # Template for required environment variables
└── .gitignore           # Excludes .env and Python cache files
```

## Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com
cd docker-flask-postgres
```

### 2. Configure Environment Variables
Create a `.env` file in the project root:
```bash
cp .env.example .env
```

Or generate it directly:
```env
DB_NAME=appdb
DB_USER=postgres
DB_PASSWORD=secretpassword
```

### 3. Build and Start the Stack
```bash
docker compose up -d --build
```

Verify all three containers are running:
```bash
docker compose ps
```

## API Usage

All requests go through Nginx on port `8080`:

### Create a Task
```bash
curl -X POST http://localhost:8080/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Deploy 3-Tier Docker Stack"}'
```

### Get All Tasks
```bash
curl -i http://localhost:8080/tasks
```

### Health Check
```bash
curl http://localhost:8080/health
```

## Cleanup

- **Stop containers while preserving database records:**
  ```bash
  docker compose down
  ```
- **Stop containers and remove stored database data:**
  ```bash
  docker compose down -v
  ```
