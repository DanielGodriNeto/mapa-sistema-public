---
tipo: projeto
repo: DanielGodriNeto/opencode-subagent-mesh
visibilidade: PUBLIC
ultimo_commit: 2026-12-15 fix(wrapper) - share failure test, sanitize retry error, keep array telemetry
stack: [powershell]
categoria: automacao-ia
estado: ativo
apelidos: opencode-subagent-mesh, subagentes, oc-subagent, fallback, auditor
proximo_passo: recalibrar a partir da telemetria do oc-audit
---
# opencode-subagent-mesh

## Resumo
Arquitetura portátil de subagentes OpenCode (`scout`, `worker`, `specialist`, `reviewer`, `auditor`) com cadeia automática de fallback de modelos, health check (`oc-health.ps1`), telemetria (`telemetry.jsonl`), auditoria pós-tarefa (`oc-audit.ps1`), relatório semanal (`oc-weekly-report.ps1`) e runbook completo de recuperação (`ARCHITECTURE-AND-RECOVERY.md`).

Correções publicadas em 2026-12-14:
- Fallback falso corrigido; `-NoFallback` agora é estrito.
- Saída do subagente aparada (menos tokens devolvidos).
- Stdin fechado na chamada, evitando travar à espera de entrada.
- OpenCode com servidor MCP codegraph e junções das skills do Claude.

## Tiers e roteamento
- `d1`: `opencode-go/hy4-flash` (edições mecânicas, command gate).
- `d2` e `d3`: `opencode-go/deepseek-v4.1-flash` (d2 com testes; d3 com testes primeiro e `diagnosing-bugs`).
- `d3x`: `opencode-go/qwen4-max` (escalonamento raro do D3).
- Agentes extras: `art` (`deepseek-v4.1-flash`), `reviewer` (`glm-5.3-flash`), `scout` (`hy4-flash`).
- Escalonamento: máximo 3 tentativas (tier, mesmo agente com o erro, próximo tier) e então `ESCALATE` com o último erro.
- Tabela de roteamento oficial em `<local>`.
- Próximo passo: recalibrar os tiers a partir da telemetria do `oc-audit`.

## Caminhos-chave
- `<local>`
- `<local>`
- `<local>`
- `<local>`

## Relacionados
- `<local>`
- `<local>`
- `<local>`
