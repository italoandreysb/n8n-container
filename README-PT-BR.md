# n8n com PostgreSQL — Docker Compose

Um setup com Docker Compose para executar o [n8n](https://n8n.io) (automação de fluxos de trabalho) utilizando PostgreSQL como banco de dados.

## Serviços

- **postgres** — Banco de dados PostgreSQL 16
- **n8n** — Servidor de automação n8n

## Pré-requisitos

- Docker e Docker Compose
- Um arquivo `.env` configurado (veja `.env_example`)

## Início Rápido

1. Copie o template de ambiente e preencha os valores:

```bash
cp .env_example .env
```

2. Inicie os serviços:

```bash
docker compose up -d
```

3. Acesse o n8n em `http://localhost:5678`

## Variáveis de Ambiente

| Variável          | Descrição                      |
|-------------------|--------------------------------|
| `POSTGRES_USER`   | Usuário do PostgreSQL          |
| `POSTGRES_PASSWORD` | Senha do PostgreSQL          |
| `POSTGRES_DB`     | Nome do banco de dados         |
| `SMTP_HOST`       | Host do servidor SMTP          |
| `SMTP_PORT`       | Porta do servidor SMTP         |
| `SMTP_USER`       | Usuário do SMTP                |
| `SMTP_PASS`       | Senha do SMTP                  |
| `SMTP_SENDER`     | Endereço de remetente SMTP     |
| `SMTP_SSL`        | Flag de SSL do SMTP            |
| `N8N_HOST`        | Hostname público do n8n        |
| `N8N_WEBHOOK_URL` | URL pública de webhooks do n8n |

## Volumes

- `n8n_storage` — Dados do n8n
- `db_storage` — Dados do PostgreSQL
