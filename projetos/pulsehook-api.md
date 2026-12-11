---
tipo: projeto
repo: DanielGodriNeto/pulsehook-api
visibilidade: PUBLIC
ultimo_commit: 2026-12-08 docs(release) - update README, CHANGELOG, SVGs and Swagger preview for v0.3.0
stack: [python]
categoria: ferramentas
estado: ativo
---
# pulsehook-api

## Resumo
API SaaS multi-container em FastAPI + Pydantic v2 + PostgreSQL 16 construída de forma incremental (**1 curso E1 = 1 release = 1 post no LinkedIn**; verificar `git status` / `git log` antes de cada nova etapa).
- **v0.1.0 (AWS Cloud Essentials):** App mínima (`/healthz`), Dockerfile non-root (`UID 10001`), Nginx 1.27 TLS 1.3 / HSTS, IaC AWS Free Tier (Terraform e CloudFormation) e CI via GitHub Actions + OIDC sem chaves estáticas.
- **v0.2.0 (HackerRank REST API Intermediate):** Domínio puro (`Protocol` ports em `domain/ports.py`), 12 rotas OAS 3.1, paginação dual (cursor Base64url + offset) e erros RFC 9457.
- **v0.3.0 (HackerRank SQL):** PostgreSQL 16 no Compose, SQLAlchemy 2.0 async (`asyncpg`), migrations Alembic (`upgrade/downgrade/upgrade` no CI), 2 endpoints analíticos com CTEs e Window Functions (`/api/v1/analytics/tasks` e `/api/v1/analytics/webhooks`, total **14 rotas**) e benchmark real `EXPLAIN (ANALYZE, BUFFERS)` em 50.000 linhas (`6.012 ms -> 0.053 ms`, **113.4x**, `1,180 -> 5` buffers). Cobertura `92.37%` (56/56 testes incl. Schemathesis v4 vs Postgres real), `0` erros `mypy --strict`/`ruff` e `23/23` assertions Newman sobre HTTPS (14ms médio).
- **Próximo marco (`v0.4.0`):** Auth JWT + OAuth2 + Argon2 e Stripe webhook HMAC após TAU API Testing Path.

## Relacionados
- [[projetos/Crescimento-em-Tecnologia|Crescimento-em-Tecnologia]]
- [[projetos/Resume-Portifolio-Vagas|Resume-Portifolio-Vagas]]
