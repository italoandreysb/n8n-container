# N8N with PostgreSQL — Docker Compose

A Docker Compose setup to run [n8n](https://n8n.io) (fair-code workflow automation) with PostgreSQL as the database backend.

## Services

- **postgres** — PostgreSQL 16 database
- **n8n** — n8n workflow automation server

## Prerequisites

- Docker and Docker Compose
- A `.env` file with your configuration (see `.env_example`)

## Quick Start

1. Copy the environment template and fill in your values:

```bash
cp .env_example .env
```

2. Start the services:

```bash
docker compose up -d
```

3. Access n8n at `http://localhost:5678`

## Environment Variables

| Variable          | Description                     |
|-------------------|---------------------------------|
| `POSTGRES_USER`   | PostgreSQL user                 |
| `POSTGRES_PASSWORD` | PostgreSQL password           |
| `POSTGRES_DB`     | PostgreSQL database name        |
| `SMTP_HOST`       | SMTP server host                |
| `SMTP_PORT`       | SMTP server port                |
| `SMTP_USER`       | SMTP username                   |
| `SMTP_PASS`       | SMTP password                   |
| `SMTP_SENDER`     | SMTP sender address             |
| `SMTP_SSL`        | SMTP SSL flag                   |
| `N8N_HOST`        | n8n public hostname             |
| `N8N_WEBHOOK_URL` | n8n public webhook URL          |

## Volumes

- `n8n_storage` — n8n data
- `db_storage` — PostgreSQL data
