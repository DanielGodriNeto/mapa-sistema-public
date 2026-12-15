---
tipo: projeto
repo: DanielGodriNeto/opencode-subagent-mesh
visibilidade: PUBLIC
ultimo_commit: 2026-12-15 chore(config) - refresh opencode template with live agents and safe defaults
stack: [powershell]
categoria: automacao-ia
estado: ativo
apelidos: opencode-subagent-mesh, subagentes, oc-subagent, fallback, auditor
proximo_passo: recalibrar os tiers a partir da telemetria do oc-audit e dos vereditos registrados
---
# opencode-subagent-mesh

## Resumo
Arquitetura portatil de subagentes OpenCode (`scout`, `worker`, `specialist`, `reviewer`, `auditor`) com cadeia automatica de fallback de modelos, health check (`oc-health.ps1`), telemetria (`telemetry.jsonl`), auditoria pos-tarefa (`oc-audit.ps1`), relatorio semanal (`oc-weekly-report.ps1`) e runbook completo de recuperacao (`ARCHITECTURE-AND-RECOVERY.md`).

## Tiers e roteamento
- `d1`: `opencode-go/hy4-flash` (edicoes mecanicas, command gate).
- `d2` e `d3`: `opencode-go/deepseek-v4.1-flash` (d2 com testes; d3 com testes primeiro e `diagnosing-bugs`).
- `d3x`: `opencode-go/qwen4-max` (escalonamento raro do D3).
- Agentes extras: `art` (`deepseek-v4.1-flash`), `reviewer` (`glm-5.3-flash`), `scout` (`hy4-flash`).
- Escalonamento: maximo 3 tentativas (tier, mesmo agente com o erro, proximo tier) e entao `ESCALATE` com o ultimo erro.
- Tabela de roteamento oficial em `<local>`.

## Estado atual (2026-12-15)
- Branch main sincronizada com origin no commit cc9706d (`chore(config): refresh opencode template with live agents and safe defaults`).
- Vereditos registrados via `oc-subagent.ps1 -Verdict` e exibidos com taxa de acerto no relatorio semanal; correcoes de audit dir, `rowTs` bruto, linha pendente e criacao do diretorio.
- Template `opencode.json` atualizado com agentes ativos e defaults seguros.

## Proximo passo
Recalibrar os tiers a partir da telemetria do `oc-audit` e dos vereditos registrados.

## Caminhos-chave
- `<local>`
- `<local>`
- `<local>`
- `<local>`

## Relacionados
- [[projetos/claude-skills|claude-skills]]
- `<local>`
- `<local>`
- `<local>`
