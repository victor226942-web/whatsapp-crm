# 02 — Mapa do código
```
whatsapp_crm/           settings, urls, asgi (Channels), celery
apps/accounts/          login/logout/me (TokenAuthentication)
apps/contacts/          Contact, normalização de número, upsert; /api/contacts
apps/conversations/     Message, histórico por contato; /api/contacts/<id>/messages
apps/integrations/evolution/
  views.py              webhook (valida X-Webhook-Token, enfileira)
  tasks.py              process_message (lock, upsert, IA, envio, persistência)
  client / evolution_client   cliente HTTP da Evolution (send_text)
  consumers.py, routing.py, realtime.py   WebSocket /ws/chat via Channels
  models.py             InstanceStatus (status da instância)
apps/ai_engine/services.py   generate_reply (OpenAI); troca de provider isolada aqui
frontend/               React + Vite + Tailwind (README próprio)
Dockerfile, Dockerfile.worker, frontend/Dockerfile, evolution-vps/docker-compose.yml
```
## Quero mudar… → Vá em…
| Quero mudar… | Vá em… | Cuidado |
|---|---|---|
| Prompt / provider de IA | `apps/ai_engine/services.py` | `SYSTEM_PROMPT`, `AI_MODEL` |
| Lógica de resposta | `apps/integrations/evolution/tasks.py` | Idempotência por `messageId` |
| Normalização de contato | `apps/contacts/` | É a "fonte da verdade" do CRM |
| Rotas da API | `apps/*/urls.py` | Tudo exige login |
