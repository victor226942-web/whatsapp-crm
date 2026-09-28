# 09 — Segurança
| STRIDE | Vetor | Situação |
|---|---|---|
| S | Webhook valida `X-Webhook-Token` contra `EVOLUTION_WEBHOOK_TOKEN` | 🟢 se o token estiver definido; ⚠️ se ficar vazio, um token vazio casa e o endpoint abre — definir sempre |
| — | Toda a API exige login (TokenAuthentication, `IsAuthenticated`) | 🟢 |
| I | Conteúdo das mensagens vai à OpenAI | 🟡 Consciente |
| S | `ALLOWED_HOSTS` default `*` e `SECRET_KEY` default `dev-key` | 🟠 Definir em produção (o README instrui) |
Segredos por variável de ambiente; `.env` e `frontend/.env` fora do Git.
