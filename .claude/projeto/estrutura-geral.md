# Estrutura geral

Conferido em 2026-11-28 no commit `9c03f6c9` (`main`).

## Peças do sistema
```
 usuário ──► CLI `jarvis` (Python, click)          ──┐
         ──► Frontend web (Vite :5173)  ──proxy──►  │  Servidor FastAPI (:8000)
         ──► App desktop Tauri (mesmo frontend) ───►│  src/openjarvis/server/
         ──► Canais (Telegram, Slack, WhatsApp…) ──►┘        │
                                                             ▼
             Agentes ─► Ferramentas / Memória / Conectores ─► Motores de inferência
                                                             (Ollama local por padrão; nuvem opcional)
             Traces ─► Learning (roteamento, otimização)    Rust (PyO3) acelera core/segurança/etc.
```

## Pastas da raiz
| Pasta | O quê |
|---|---|
| `src/openjarvis/` | Pacote Python: `agents`, `engine`, `tools`, `memory`, `connectors`, `channels`, `server`, `cli`, `learning`, `traces`, `evals`, `security`, `sandbox`, `scheduler`, `speech`, `mcp`, `a2a`, `skills`, `mining`… |
| `rust/crates/` | 17 crates (`openjarvis-core`, `-engine`, `-agents`, `-tools`, `-security`, `-python` = extensão PyO3…) |
| `frontend/` | UI React; `frontend/src-tauri/` = app desktop Tauri 2 |
| `desktop/src-tauri/` | Só binários auxiliares do desktop |
| `tests/` | ~676 arquivos `test_*.py` espelhando `src/` |
| `docs/` | Site MkDocs (`mkdocs.yml`) — arquitetura em `docs/architecture/` |
| `deploy/` | docker, systemd, launchd, windows, posthog |
| `configs/openjarvis/`, `examples/` | Presets e exemplos de configuração |
| `scripts/` | Instaladores, utilitários, `quickstart.sh` |

## Git e remotes
- `origin` = https://github.com/Huryni/OpenJarvis (fork do usuário)
- `upstream` = https://github.com/open-jarvis/openjarvis (original)
- Branch de trabalho base: `main`.

## CI (`.github/workflows/`)
`ci.yml` (lint + pytest, em push/PR para `main`), `frontend.yml`, `desktop.yml`, `docs.yml`, `security-sast.yml`, `docker-validation.yml`, `installer-integration.yml`, `bash-tests.yml`, `pypi-publish.yml`, `autotag.yml`, `claude-review.yml`/`claude-issues.yml` (revisão com Claude no original), `track-clones.yml` (commits "chore: update clone traffic data"), `take-assign.yml`. Num fork, workflows agendados ficam desativados até alguém habilitar Actions.

## URLs
- Docs: https://open-jarvis.github.io/OpenJarvis/
- Site: https://openjarvis.stanford.edu/
- Paper: https://arxiv.org/abs/2605.17172
