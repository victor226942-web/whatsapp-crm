# 10 — Débitos e pendências
| ID | Débito | Onde | Impacto | Como sabemos |
|---|---|---|---|---|
| D-01 | Sem testes automatizados | repo | 🟡 | Lido |
| D-02 | README descreve o frontend no Railway, mas há `frontend/.vercel/` | `frontend/` | 🟡 Qual alvo está ativo? | Lido |
| D-03 | Webhook fica aberto se `EVOLUTION_WEBHOOK_TOKEN` não for definido (token vazio casa com header vazio) | `apps/integrations/evolution/views.py` | 🟠 | Lido |
| D-04 | Módulos de "CRM de verdade" (pipeline, handoff, dashboard) ainda não existem | — | 🟡 Roadmap no README | Lido |
| D-05 | Branch padrão `master` (os demais usam `main`) | — | 🟡 | Verificado |
