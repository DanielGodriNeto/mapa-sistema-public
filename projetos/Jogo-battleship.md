---
tipo: projeto
repo: DanielGodriNeto/Jogo-battleship
visibilidade: PUBLIC
ultimo_commit: 2026-12-14 test(verify) - add terminal game verification harness
stack: [python]
categoria: jogos
estado: ativo
apelidos: jogo battleship, jogobattleship, jogo-battleship
proximo_passo: verificar com o usuário
---
# Jogo-battleship

## Resumo
Batalha Naval em Python: versão de terminal com cores ANSI (batalha_naval.py) e um simulador tático em Pygame, com sprites e README.

## Estado
- Ativo. Último código em 2026-06-11; último commit em 2026-12-14 (docs).
- Remote GitLab público: https://gitlab.com/Mancato/Jogo-battleship (histórico varrido, sem segredos; docs enviados em 2026-12-14).

## Caminhos-chave
- `<local>` (versão terminal)
- `<local>` (simulador Pygame)
- `<local> battleship\`

## Última atividade
2026-12-14 (docs). Último código: 2026-06-11.

## Verificação
- `.claude/skills/verify-jogo-battleship/` dirige `batalha_naval.py` por stdin: `python .claude/skills/verify-jogo-battleship/drive.py` (commit c539a8e, local, sem push).
- Não cobre Pygame nem fim de partida.

## Relacionados
