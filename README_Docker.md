# EcoSmartX - Docker Setup

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## Project Structure

```
Projet/
├── Backend/
│   ├── Dockerfile
│   └── .dockerignore
├── ecosmartfrontend/
│   ├── Dockerfile
│   ├── .dockerignore
│   └── nginx.conf
├── docker-compose.yml
├── .env
└── README_Docker.md
```

## Services

| Service  | Technology      | Internal Port | External Port |
| -------- | --------------- | ------------- | ------------- |
| backend  | FastAPI + Uvicorn | 8000          | 8000          |
| frontend | Nginx + React   | 80            | 5173          |

## Usage

### Build images

```bash
docker-compose build
```

### Start all services

```bash
docker-compose up -d
```

### View logs

```bash
docker-compose logs -f
```

### Stop services

```bash
docker-compose down
```

### Stop and remove volumes

```bash
docker-compose down -v
```

### Full cleanup

```bash
docker system prune -a
```

## Access the application

- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8000
- **API Docs** (Swagger): http://localhost:8000/docs

## Environment Variables

| Variable        | Default | Description        |
| --------------- | ------- | ------------------ |
| `BACKEND_PORT`  | `8000`  | Backend host port  |
| `FRONTEND_PORT` | `5173`  | Frontend host port |

## Health Checks

Both services include Docker health checks:

- **Backend**: checks `GET /` every 30s
- **Frontend**: checks Nginx port 80 every 30s

The frontend waits for the backend to be healthy before starting.

## Notes

- The frontend is built as a static SPA served by Nginx (multi-stage build).
- Backend uses a lightweight `python:3.12-slim` image.
- The frontend `VITE_BACK_URL` points to `http://localhost:8000` (the mapped host port).
- Data and ML models are included in the backend image.
