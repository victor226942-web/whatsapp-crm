# 04 — Ambiente e setup
Ver [`README` › Rodando localmente](../README.md#rodando-localmente): `docker compose up -d` (Postgres, Redis, Evolution, backend,
worker) + `migrate`. Fora do Docker, usar **Daphne** (ASGI, para o WebSocket) e o worker Celery em outro terminal. Variáveis em
`.env.example`: `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS`, `DATABASE_URL`, `REDIS_URL`, `CELERY_BROKER_URL`, `EVOLUTION_API_URL/KEY`,
`EVOLUTION_WEBHOOK_TOKEN`, `OPENAI_API_KEY`, `AI_MODEL`, `CORS_ALLOWED_ORIGINS`.
