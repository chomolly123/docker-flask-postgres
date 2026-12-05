# Flask & PostgreSQL Tasks API (Docker Compose)

A lightweight REST API built with **Python (Flask)** and **PostgreSQL**, containerized and orchestrated using **Docker Compose**. This project demonstrates multi-container networking, database healthchecks, environment-based configuration, and persistent storage using named Docker volumes.

## Architecture

- **`api` (`flask-api`)**: Python 3.12 Flask application serving `/tasks` endpoints on host port `8080` (mapped to container port `5000`).
- **`db` (`postgres-db`)**: PostgreSQL 16 Alpine database storing task records in a persistent `pgdata` volume.

## Prerequisites

- [Docker](https://docker.com)
- [Docker Compose](https://docker.com)

## Project Structure

```text
docker-flask-postgres/
├── app.py               # Flask REST API and database connection logic
├── requirements.txt     # Python dependencies (Flask, psycopg2-binary)
├── Dockerfile           # Image definition for the Flask API
├── docker-compose.yml   # Multi-container orchestration, healthchecks, and volumes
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
Copy the example environment file and update the credentials if desired:
```bash
cp .env.example .env
```

Default `.env` configuration:
```env
DB_NAME=appdb
DB_USER=postgres
DB_PASSWORD=your_password_here
```

### 3. Build and Start the Containers
```bash
docker compose up -d --build
```

Verify both containers are running and healthy:
```bash
docker compose ps
```

## API Usage

### Create a Task
```bash
curl -X POST http://localhost:8080/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Master Docker Compose"}'
```

**Example Response:**
```json
{
  "id": 1,
  "title": "Master Docker Compose"
}
```

### Get All Tasks
```bash
curl http://localhost:8080/tasks
```

## Data Persistence & Cleanup

- **Stop containers while keeping database records:**
  ```bash
  docker compose down
  ```
- **Stop containers and delete all stored database data (reset volume):**
  ```bash
  docker compose down -v
  ```

