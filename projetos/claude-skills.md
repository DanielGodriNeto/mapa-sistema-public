---
tipo: projeto
repo: DanielGodriNeto/claude-skills
visibilidade: PUBLIC
ultimo_commit: 2026-12-15 docs - refresh README and link third-party agents and skills
stack: [python, powershell, javascript]
categoria: ferramentas
estado: ativo
apelidos: claude skills, claudeskills
proximo_passo: manter docs/ROUTING.md em sincronia com o opencode-subagent-mesh e revisar os novos agentes publicados
---
# claude-skills

## Resumo
Configuracao pessoal do Claude Code, publicada sem caminhos pessoais. Traz roteamento de tarefas R0 a R4, skills, hooks e agentes. Repo publico com README e licenca MIT.

## Estado atual (2026-12-15)
- Branch master sincronizada com origin no commit 1cfdb0f (`docs: refresh README and link third-party agents and skills`), 12 commits publicados neste push.
- Inclui roteamento por tiers D1-D4 em `docs/ROUTING.md`, hooks de seguranca (orchestrator gate, OpenCode-first, config lock, hidden-window, codegraph-first), gate de instalacao de skills/plugins e scripts de auditoria sem custo de tokens.
- 7 skills proprias e 7 subagentes fixos, incluindo o novo `haiku-worker`; settings de exemplo ja registram hooks de guardrail e deny rules.

## Proximo passo
Manter `docs/ROUTING.md` em sincronia com o opencode-subagent-mesh e revisar os agentes recem-publicados.

## Relacionados
- [[projetos/opencode-subagent-mesh|opencode-subagent-mesh]]
