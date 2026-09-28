# ADR 0001 — Webhook fino + worker assíncrono
**Status:** em vigor. **Decisão:** o webhook só valida e enfileira; o Celery processa com lock de idempotência e upsert de contato.
**Consequências:** resiliente a reenvios e quedas da Evolution; exige Redis e um worker sempre de pé.
