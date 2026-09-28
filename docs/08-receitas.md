# 08 — Receitas
### Handoff humano (sugerido no README)
Adicionar `is_ai_paused` em `Contact`; em `process_message`, sair cedo se estiver pausado.
### Trocar o provider de IA
Reescrever `generate_reply` em `apps/ai_engine/services.py` mantendo a assinatura `(user_message, history) -> str`.
### Nova instância de WhatsApp
Já suportado por `instance_name`; parear na Evolution e usar o mesmo backend.
