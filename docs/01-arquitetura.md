# 01 — Arquitetura
O princípio central (do README): **nunca confiar direto no webhook**. A view só valida o token e enfileira; um worker Celery processa.
```mermaid
C4Container
    title Containers — WhatsApp CRM
    Person(cli, "Cliente", "WhatsApp")
    Person(at, "Atendente", "navegador")
    System_Ext(evo, "Evolution API", "WhatsApp")
    Container(be, "backend", "Django + DRF + Channels (Daphne)", "webhook, API /api, /ws/chat")
    Container(wk, "worker", "Celery", "processa mensagens")
    ContainerDb(pg, "PostgreSQL", "", "Contact, Message, InstanceStatus")
    ContainerDb(rd, "Redis", "", "broker Celery + lock SETNX")
    System_Ext(ai, "OpenAI", "gpt-4o-mini")
    Container(fe, "frontend", "React + Vite", "clone do WhatsApp Web")
    Rel(cli, evo, "mensagem")
    Rel(evo, be, "POST /webhook/evolution/ (X-Webhook-Token)")
    Rel(be, rd, "enfileira")
    Rel(wk, rd, "consome + lock")
    Rel(wk, ai, "gera resposta")
    Rel(wk, evo, "send_text")
    Rel(wk, pg, "upsert Contact, salva Message")
    Rel(at, fe, "HTTPS")
    Rel(fe, be, "API + WebSocket (token)")
```
```mermaid
sequenceDiagram
    participant E as Evolution
    participant V as webhook view
    participant Q as Redis/Celery
    participant W as process_message
    participant AI as OpenAI
    E->>V: POST /webhook/evolution/ (X-Webhook-Token)
    V->>Q: process_message.delay(...)
    V-->>E: 200 (rápido)
    W->>Q: lock SETNX no messageId (idempotência)
    W->>W: upsert Contact + histórico
    W->>AI: generate_reply(texto, histórico)
    AI-->>W: resposta
    W->>E: send_text
    W->>W: salva Message (user + assistant)
```
