# Contribuindo
Setup em [`README`](README.md#rodando-localmente) / [`docs/04-ambiente-e-setup.md`](docs/04-ambiente-e-setup.md). Rode o backend com
Daphne (ASGI) e um worker Celery à parte. Não versione `.env`, `frontend/.env` nem `*.code-workspace`. Mudanças no fluxo do webhook
devem preservar a idempotência por `messageId`.
