# Pasta de gestão do projeto James (fork do OpenJarvis)

Esta pasta é o caderno de bordo do Claude para este projeto. Antes de mexer no código, consulte os arquivos abaixo; ao terminar uma tarefa, atualize o histórico e o backlog.

## Projeto
- **OpenJarvis**: framework *local-first* de IA pessoal (Stanford), com agentes, ferramentas, memória, motores de inferência locais (Ollama, vLLM, llama.cpp…) e nuvem, e um laço de aprendizado por *traces*. Este é o fork **Huryni/OpenJarvis** do original `open-jarvis/openjarvis`, personalizado como **James**: assistente do Daniel, em pt-BR, persona de mordomo elegante, tema azul-noite e dourado. O nome mudou só na marca e no comando (`james`, ao lado de `jarvis`); o pacote interno continua `openjarvis`.
- `src/openjarvis/` — backend Python 3.11–3.13 (CLI `jarvis`, servidor FastAPI). Editável.
- `rust/` — crates Rust expostas ao Python via PyO3/maturin (`openjarvis-python`). Editável.
- `frontend/` — React 19 + Vite + Tailwind 4 + Zustand; também é a UI do app desktop Tauri (`frontend/src-tauri/`). Editável.
- `docs/` (MkDocs), `tests/`, `deploy/`, `scripts/`, `examples/`, `configs/` — Editáveis.

## Índice
| Arquivo | Conteúdo |
|---|---|
| [projeto/estrutura-geral.md](projeto/estrutura-geral.md) | Peças do sistema, pastas, remotes, CI, URLs |
| [projeto/ambiente-local.md](projeto/ambiente-local.md) | Como rodar no Windows desta máquina, armadilhas |
| [projeto/problemas-conhecidos.md](projeto/problemas-conhecidos.md) | Bugs e dívidas encontrados (código P1, P2…) |
| [backend/visao-geral.md](backend/visao-geral.md) | Stack Python/Rust, CLI, config, registries, testes |
| [backend/endpoints-api.md](backend/endpoints-api.md) | Mapa das rotas HTTP/WebSocket que o servidor expõe |
| [frontend/visao-geral.md](frontend/visao-geral.md) | Stack, scripts, telas, comunicação com o backend e o Tauri |
| [historico/CHANGELOG.md](historico/CHANGELOG.md) | O que o Claude mudou, por sessão |
| [historico/git-openjarvis.md](historico/git-openjarvis.md) | Resumo do histórico git antes do fork |
| [tasks/backlog.md](tasks/backlog.md) | Tarefas priorizadas |

## Regras de trabalho nesta pasta
0. **Tudo é editável** (o fork é do usuário). Ao mudar algo que valha devolver ao original, anotar na tarefa: "candidato a PR upstream".
1. **Uma tarefa = um arquivo** em `tasks/` (`AAAA-MM-DD-slug.md`) com objetivo, arquivos tocados, decisões e status.
2. Toda alteração de código feita pelo Claude entra em `historico/CHANGELOG.md` (data, o quê, por quê, arquivos, verificação). Não confundir com o `CHANGELOG.md` da raiz, que é do projeto.
3. Bug ou dívida nova vai para `projeto/problemas-conhecidos.md` e, se for acionável, para o `tasks/backlog.md`. Não há rastreador externo: o backlog é a fonte.
4. Mudou a estrutura (rota, comando da CLI, agente, ferramenta, tela)? Atualize o `.md` correspondente.
5. Datas sempre absolutas (AAAA-MM-DD), nunca "ontem" ou "semana que vem".
6. Commit, push e PR só quando o usuário pedir; uma branch por tarefa a partir de `main`. PR por padrão no fork (`origin`), nunca no original sem pedido explícito. Nunca exibir nem gravar segredos (`~/.openjarvis/` guarda credenciais e tokens OAuth).
7. Regras do próprio projeto valem: componentes novos se registram no registry certo (`src/openjarvis/core/registry.py`), eventos via `EventBus`, testes espelhando `src/` em `tests/`, Ruff para estilo (ver `REVIEW.md` e `CONTRIBUTING.md`).
8. **Ao puxar o upstream**, conferir se os pontos de marca James continuam (lista em `tasks/2026-11-28-james-personalizacao.md`, seção "O que foi feito"); conflitos esperados em `core/config.py`, `cli/_banner.py`, `frontend/src/index.css` e nos ícones.
9. Para trazer novidades do original: `git fetch upstream && git merge upstream/main` (só sob pedido).

> O caderno é versionado no fork desde 2026-11-28 (o `.gitignore` só exclui `/CLAUDE.md` da raiz, `.claude/settings.local.json` e `.claude/worktrees/`). Ao preparar PR para o upstream, não incluir `.claude/` nem o `.gitignore` alterado.
