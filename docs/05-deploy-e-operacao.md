# 05 — Deploy e operação
Deploy detalhado no [`README` › Deploy no Railway](../README.md#deploy-no-railway): 5 serviços (postgres, redis, evolution-api,
backend/Daphne, worker/Celery) + frontend. As variáveis `VITE_*` do frontend são embutidas **no build**. Há também uma configuração
`frontend/.vercel/` — se o frontend for para a Vercel em vez do Railway, os mesmos `VITE_*` valem, mas confirme qual alvo está ativo (D-02).
Operação: status da instância fica em `InstanceStatus` (não perguntar à Evolution direto).
