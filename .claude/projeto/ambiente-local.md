# Ambiente local (Windows 11 desta máquina)

Conferido em 2026-11-28.

## O que já existe na máquina
| Ferramenta | Versão | Observação |
|---|---|---|
| Python | 3.13.15 | dentro do intervalo exigido (>=3.11,<3.14) |
| Node / npm | 24.20.0 / 11.19.0 | frontend exige Node >=22.22 e npm >=11.19 <12 |
| cargo | instalado | necessário para compilar a extensão Rust |
| gh | 2.102.0 | logado como `Huryni` |
| uv | 0.13.10 | instalado em 2026-11-28 via winget (`astral-sh.uv`); se o terminal não achar, abrir um novo (PATH) |
| Ollama | 0.40.19 | instalado em 2026-11-28 via winget (`Ollama.Ollama`), serviço em `http://localhost:11434` |
| Docker | presente no PATH | usado por sandbox e `code_interpreter_docker` |

## Como rodar (fluxo do projeto)
```bash
uv sync --locked --extra dev --extra framework-comparison --extra server --extra desktop   # o que foi instalado aqui
uv run maturin develop --manifest-path rust/crates/openjarvis-python/Cargo.toml   # extensão Rust
uv run jarvis doctor                       # diagnóstico
uv run jarvis                              # chat no terminal
uv run jarvis gui                          # API :8000 + Vite :5173 e abre o navegador
uv run pytest tests/ -n auto -q -m "not live and not cloud and not hub"   # = make test
uv run ruff check src/ tests/              # = make lint
cd frontend && npm ci && npm run build && npm test
```

## Estado desta máquina (2026-11-28)
- Modelos locais: `qwen3.5:4b` (padrão, 3,6 GB, 100% GPU) e `qwen3.5:2b`. GPU RTX 3050 6 GB, 23,7 GB de RAM.
- Voz: extra `voice` (Kokoro + torch) e eSpeak NG 1.52.0 em `C:\Program Files\eSpeak NG\` (MSI sem assinatura digital; hash conferido). Voz do digest `pm_alex`. Áudios ficam em `~/.openjarvis/digests/`.
- `uv sync` sem `--inexact` e sem `--extra voice` **remove** o Kokoro/torch: use sempre `uv sync --locked --extra dev --extra framework-comparison --extra server --extra desktop --extra voice`.
- `~/.openjarvis/` criado (config, `SOUL.md`, `USER.md` com o perfil do Daniel, persona `james.md`); telemetria externa desligada.
- Comando: `uv run james` (ou `jarvis`). Em terminal novo, o PATH já inclui o uv; neste shell do Claude foi preciso apontar para `%LOCALAPPDATA%\Microsoft\WinGet\Packages\astral-sh.uv_…`.
- Frontend compilado em `src/openjarvis/server/static/` (ignorado pelo git) pelo `vite build`.

## Armadilhas e cuidados
- Config e dados do usuário ficam em `~/.openjarvis/` (`config.toml`, tokens OAuth, `scheduler.db`, memória). **Não ler nem exibir credenciais**; não apagar a pasta.
- Motor padrão é Ollama em `http://localhost:11434`; sem ele, o chat local não responde (o frontend também chama `/api/tags` e `/api/generate` do Ollama direto).
- `make` não vem no Windows: rodar os comandos do Makefile à mão.
- Testes marcados `live`, `cloud` e `hub` chamam serviços externos/pagos: ficam fora por padrão.
- Ferramentas como `shell_exec` e `code_interpreter` executam código de verdade; testar agentes com cuidado.
- Arquivos lidos/escritos como UTF-8 explícito (vários fixes recentes no upstream foram por encoding no Windows).

## Verificação de dependências (2026-11-28)
- **Origem:** `uv.lock` → 475 pacotes de `pypi.org` (arquivos em `files.pythonhosted.org`), 0 artefatos sem hash. `frontend/package-lock.json` → 654 pacotes de `registry.npmjs.org`, todos com `integrity`. `Cargo.lock` → só crates.io.
- **Instaladores:** os SHA256 do winget para uv e Ollama batem com o `digest` dos releases oficiais no GitHub (`astral-sh/uv` 0.13.10, `ollama/ollama` v0.40.19).
- **Vulnerabilidades:** `npm audit --omit=dev` → 0; `npm audit signatures` → 573 assinaturas e 182 atestações verificadas; `pip-audit` → só setuptools (P4, baixa).
- Para repetir: `uv sync --locked …` (falha se o lock não bater), `uvx pip-audit -r <export>`, `npm audit`.
