# SDD: WhatsApp CRM
**Autor:** Victor Emanuel · retrofit · **Data:** 28/09/2026 · **Status:** esqueleto funcional (automação) · **PRD:** N/A
## 1. Visão Geral
Automação de atendimento no WhatsApp com IA e base de CRM.
## 2. Objetivos
Responder sem duplicar; manter contato e histórico confiáveis; status de instância desacoplado.
## 3. Fora de Escopo
Pipeline, handoff e dashboard (roadmap).
## 4. HLD
[`01-arquitetura.md`](01-arquitetura.md)
## 5. LLD
[`03-dados-e-contratos.md`](03-dados-e-contratos.md)
## 6. NFR
Idempotência (Redis); processamento assíncrono (Celery); resposta rápida do webhook.
## 7. Observabilidade
Logs de Celery e Django; `InstanceStatus` no banco.
## 8. Trade-offs
[`adr/0001`](adr/0001-webhook-fino-worker.md)
## 9. Rollout
Railway (5 serviços) — ver README.
## 10. DoD
| Critério | Verificação |
|---|---|
| Webhook duplicado não gera resposta dupla | Reenviar mesmo messageId |
| API sem token responde 401 | Requisição sem login |
## 11. Questões em Aberto
Frontend: Railway ou Vercel? Adotar handoff humano quando?

## Débitos Técnicos Identificados
Ver [`10-debitos-e-pendencias.md`](10-debitos-e-pendencias.md).
