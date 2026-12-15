---
tipo: projeto
repo: DanielGodriNeto/opencode-subagent-mesh
visibilidade: PUBLIC
ultimo_commit: 2026-12-14 docs - document session id reuse and strict -NoFallback
stack: [powershell]
categoria: automacao-ia
estado: ativo
apelidos: opencode-subagent-mesh, subagentes, oc-subagent, fallback, auditor
proximo_passo: revisar weekly-*.md semanalmente via oc-weekly-report.ps1
---
# opencode-subagent-mesh

## Resumo
Arquitetura portátil de subagentes OpenCode (`scout`, `worker`, `specialist`, `reviewer`, `auditor`) com cadeia automática de fallback de modelos, health check (`oc-health.ps1`), telemetria (`telemetry.jsonl`), auditoria pós-tarefa (`oc-audit.ps1`), relatório semanal (`oc-weekly-report.ps1`) e runbook completo de recuperação (`ARCHITECTURE-AND-RECOVERY.md`).

Correções publicadas em 2026-12-14:
- Fallback falso corrigido; `-NoFallback` agora é estrito.
- Saída do subagente aparada (menos tokens devolvidos).
- Stdin fechado na chamada, evitando travar à espera de entrada.
- OpenCode com servidor MCP codegraph e junções das skills do Claude.

## Caminhos-chave
- `<local>`
- `<local>`
- `<local>`
- `<local>`

## Relacionados
- `<local>`
- `<local>`
- `<local>`
