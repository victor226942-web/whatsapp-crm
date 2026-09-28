# 06 — Padrões
Webhook fino + worker; idempotência por `messageId` (Redis `SETNX`); upsert de contato como fonte única; camada de IA isolada
(`ai_engine`) para trocar de provider sem tocar no resto; status desacoplado no banco.
