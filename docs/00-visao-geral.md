# 00 — Visão geral
Atendimento automatizado de WhatsApp via **Evolution API** com respostas de IA e um CRM mínimo (contatos + histórico). Visão de
negócio e arquitetura detalhadas no [`README`](../README.md). Estas docs são a referência estruturada.
| Ator | O que faz |
|---|---|
| Cliente no WhatsApp | Manda mensagem; recebe resposta da IA |
| Atendente | Usa o frontend (clone do WhatsApp Web) para ver conversas em tempo real; toda a API exige login (token) |
| Evolution API | Ponte com o WhatsApp; envia webhooks ao backend |
Integrações: Evolution API, OpenAI (`AI_MODEL`, padrão `gpt-4o-mini`), Postgres, Redis (Celery + lock de idempotência), Django Channels (WebSocket).
