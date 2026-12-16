---
tipo: projeto
repo: DanielGodriNeto/godri
visibilidade: PUBLIC
ultimo_commit: 2026-12-12 Merge docs/research-2 - research for issues 10, 48 and 53
stack: [rust, javascript, html]
categoria: outros
estado: ativo
apelidos: godri, tandem, navegador
proximo_passo: retomar 3 agentes, fila de issues (SSRF #1-#4, abas privadas #25, ai-guard #97-#101), Onda 5 (#82-#96)
---
# Godri

## Resumo
Godri é um navegador híbrido para Windows: a interface roda em WebView2, as páginas rodam no Servo (motor em Rust) quando ele aguenta e no Chromium (WebView2) quando o site precisa. "Tandem" foi o nome antigo; o repo (DanielGodriNeto/godri) e a pasta local (`Documents\Github\godri`, worktrees em `godri-worktrees`) foram renomeados em 2026-12-11. O Modo IA agora pede o sim do usuário em todo `eval`, com o código na caixa (`docs/AI-MODE.md`).
Navegador Windows em Rust: Chromium/WebView2 + Servo, IA, agentes, painéis. Repo público (DanielGodriNeto/godri).
Estado em 2026-12-15: feito abertura rápida, hibernação, Ondas 2 e 3, IA BYOM, guarda de IA, painel assistente, Obscura (binário não fixado; usuário roda `scripts\obscura-pin.ps1`), `ipc_gate`; ~813 testes. Backlog ~108 issues (`docs/issues/README.md`). Abas privadas vazam para disco (#25): não confiar. Nunca abrir o app sem isolar APPDATA/LOCALAPPDATA/WEBVIEW2_USER_DATA_FOLDER. Nomes antigos mantidos de propósito: origem `tandem.localhost`, prefixo `tandem.`.
Guia (fora do git do repo): `godri/guia/`; cópia versionada em `global/guia/godri/`. Também: `HANDOFF-godri.md` no repo. Migração de dados do nome antigo: `app/src/migrate.rs`.

## Relacionados
