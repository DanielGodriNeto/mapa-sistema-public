---
tipo: projeto
repo: DanielGodriNeto/ai-orchestration-playbook
visibilidade: PUBLIC
ultimo_commit: 2026-12-15 docs - simplify chart path in rationale
stack: [python]
categoria: automacao-ia
estado: ativo
apelidos: ai-orchestration-playbook, playbook, orquestracao subagentes, playbook publico
proximo_passo: divulgar o playbook e manter os exemplos genericos sincronizados com o opencode-subagent-mesh
---
# ai-orchestration-playbook

## Resumo
Playbook publico da arquitetura de orquestracao para agentes de codigo: a sessao principal so planeja, decide e valida; todo trabalho vai para subagentes baratos do OpenCode classificados por degraus de dificuldade (D1-D4), com hooks que forcam a delegacao, revisor independente, vereditos registrados, telemetria e auditoria semanal. Copia apenas o que e generico de `ai-guardrails`, `claude-skills` e `opencode-subagent-mesh` e usa caminhos neutros (`~`, `<HOME>`, `C:/repo/demo`).

## Conteudo
- `docs/`: arquitetura, hooks, tiers, verificacao, runbook, seguranca, guias por ferramenta e racional com resultados medidos.
- `examples/`: templates genericos de `opencode.json`, `fallback-chains.json`, `settings` do Claude e registros de auditoria de exemplo.
- `data/` e `scripts/make_charts.py`: snapshot agregado de telemetria e gerador do grafico SVG.
- `examples/audit/*.jsonl` versionado; telemetria e auditoria locais ficam fora do git.

## Proximo passo
Divulgar o playbook e manter os exemplos genericos sincronizados com o `opencode-subagent-mesh`.

## Relacionados
- [[projetos/opencode-subagent-mesh|opencode-subagent-mesh]]
- [[projetos/claude-skills|claude-skills]]
