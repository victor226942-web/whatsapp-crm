# Integração Evolution
> Você está em: `apps/integrations/evolution/` · Depende de: Redis, Celery, Evolution API, ai_engine · É usado por: webhook e frontend (WebSocket)

## Propósito
Receber eventos do WhatsApp e responder.
## Onde fica
`apps/integrations/evolution/`.
## Responsabilidades
Validar webhook, enfileirar, processar (idempotência, upsert, IA, envio), status da instância, WebSocket.
## Fora de responsabilidade
Geração de texto (`ai_engine`).
## Modelos e dados
`InstanceStatus`; grava `Contact`/`Message` de outros apps.
## Interfaces
`POST /webhook/evolution/`, `/ws/chat/`, `/api/evolution/...`.
## Regras de negócio
| Regra | Onde vive |
|---|---|
| Idempotência por messageId | `tasks.py` (lock Redis) |
| Token do webhook | `views.py` |
## Dependências
`EVOLUTION_*`, `REDIS_URL`, `OPENAI_API_KEY`.
## Como testar
Reenviar o mesmo webhook e verificar resposta única.
## Armadilhas conhecidas
D-03 (token vazio abre o endpoint).
## Como modificar com segurança
Manter a resposta do webhook rápida; lógica pesada só no worker.
