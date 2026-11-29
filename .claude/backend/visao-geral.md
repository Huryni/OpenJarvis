# Backend (Python + Rust)

Conferido em 2026-11-28 no commit `9c03f6c9`.

## Stack
- Python 3.11–3.13, build `hatchling` + `hatch-vcs` (versão vem das tags git). Pacote `OpenJarvis`, entradas `jarvis` e `james` (mesmo `openjarvis.cli:main`; click + rich).
- Persona James: `AgentConfig.default_system_prompt` (`core/config.py`), `_DEFAULT_SOUL` (`cli/_bootstrap.py`), persona do digest `configs/openjarvis/prompts/personas/james.md` (procurada em `./configs/...` e depois em `~/.openjarvis/prompts/personas/`).
- Servidor: FastAPI + uvicorn (extra `server`), porta padrão **8000** (`core/config.py:1166`).
- Rust: workspace em `rust/` (`rust-toolchain.toml`), extensão PyO3 em `rust/crates/openjarvis-python`, ponte em `src/openjarvis/_rust_bridge.py`. Compilar com `maturin develop`.
- Extras opcionais relevantes (`pyproject.toml`): `inference-cloud`, `inference-vllm`, `inference-mlx`, `inference-litellm`, `memory-faiss`, `memory-colbert`, `server`, `desktop`, `voice`, `dev`.

## Conceitos (detalhes em `docs/architecture/`)
- **Cinco primitivas:** Intelligence (catálogo de modelos), Engine (inferência), Agentic Logic (agentes), Memory, Learning/Traces.
- **Registries** (`src/openjarvis/core/registry.py`): `EngineRegistry`, `AgentRegistry`, `ToolRegistry`, `MemoryRegistry`, `ChannelRegistry`, `RouterPolicyRegistry`, `BenchmarkRegistry`, `MinerRegistry`… Componente novo = classe + `@XRegistry.register("nome")`.
- **EventBus** (`core/events.py`) para eventos de ciclo de vida.
- **Config:** `~/.openjarvis/config.toml`, carregado por `load_config()` (`core/config.py:2080`); presets em `jarvis init --preset …`.

## Pastas de `src/openjarvis/`
| Pasta | Papel |
|---|---|
| `cli/` | Um arquivo por comando (`chat_cmd`, `ask`, `serve`, `gui_cmd`, `doctor_cmd`, `digest_cmd`, `skill_cmd`, `connect_cmd`, `bench_cmd`…) |
| `server/` | `app.py` monta o FastAPI; rotas em `routes.py`, `api_routes.py`, `agent_manager_routes.py`, `connectors_router.py`, `digest_routes.py`, `webhook_routes.py`, `approval_routes.py`… Auth Bearer opcional em `auth_middleware.py` |
| `agents/` | `simple`, `orchestrator`, `native_react`, `native_openhands`, `operative`, `monitor_operative`, `morning_digest`, `deep_research`, `rlm`, `claude_code`… |
| `engine/` | `ollama`, `cloud`, `litellm`, `nim`, `apple_fm`, `openai_compat_engines` (vLLM, SGLang, llama.cpp, LM Studio…) |
| `tools/` | ~50 ferramentas (shell, arquivos, web, memória, git, código, TTS…) com allowlists de sistema de arquivos |
| `connectors/` | Fontes de dados (Gmail, Drive, Calendar, Notion, Obsidian, Apple Health, Oura, Strava…) |
| `channels/` | Mensageria (Telegram, Slack, Discord, WhatsApp, Sendblue, Signal, e-mail…) |
| `memory/`, `learning/`, `traces/`, `evals/`, `bench/` | Memória, aprendizado, rastros, avaliação |
| `security/`, `sandbox/` | Varredura de segredos, sandbox Docker/Podman |
| `speech/` | STT (faster-whisper) e TTS (Kokoro, ElevenLabs…) |

## Testes e lint
- `tests/` espelha `src/`; marcadores `live`, `cloud`, `hub` são excluídos por padrão.
- `uv run pytest tests/ -n auto -q -m "not live and not cloud and not hub"`; `uv run ruff check src/ tests/`.
- Rodados em 2026-11-28: ver P6 (76 falhas próprias do Windows, linha de base).
