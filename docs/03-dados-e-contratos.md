# 03 — Dados e contratos
```mermaid
erDiagram
    Contact ||--o{ Message : "tem histórico"
    InstanceStatus }o..|| Contact : "instance_name"
```
`Contact` (número normalizado, push_name, instance_name), `Message` (role user/assistant, content, timestamps),
`InstanceStatus` (estado `open`/`connecting`/`close` por instância). Banco: PostgreSQL (`dj_database_url`, `DATABASE_URL`).
API sob `/api/` (token); webhook em `/webhook/evolution/`; WebSocket em `/ws/chat/`.
