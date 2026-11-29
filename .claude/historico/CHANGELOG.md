# Changelog do Claude neste fork

Mais recente no topo. Registra só o que o Claude alterou (o `CHANGELOG.md` da raiz é do projeto).

## 2026-11-28 — Modelo 4B e voz local pt-BR (só configuração)
- **Por quê:** usuário: "sim, faz os dois". Tarefa: [2026-11-28-james-personalizacao](../tasks/2026-11-28-james-personalizacao.md) (seção Continuação).
- **O que foi feito:** `qwen3.5:4b`, eSpeak NG, extra `voice`, digest com Kokoro `pm_alex`. Nenhum arquivo de código alterado; só `~/.openjarvis/config.toml` (fora do git) e o caderno.
- **Verificação:** digest gerado com áudio; ver ressalvas (P7, tratamento repetido).

## 2026-11-28 — Personalização James
- **Por quê:** usuário: "Peronsalizar pra mim e o nome dele vai mudar para James." Tarefa: [2026-11-28-james-personalizacao](../tasks/2026-11-28-james-personalizacao.md).
- **O que foi feito:** marca James no frontend e no Tauri, comando `james`, banner, persona pt-BR de mordomo (prompt padrão, SOUL, digest), tema azul-noite e dourado, logo e ícones novos, correção dos alertas de segurança do quinn nos `Cargo.lock`.
- **Arquivos:** `pyproject.toml`, `src/openjarvis/{core/config.py,cli/_banner.py,cli/_bootstrap.py,cli/init_cmd.py,agents/deep_research.py,agents/morning_digest.py}`, `tests/core/test_config.py`, `configs/openjarvis/prompts/personas/james.md`, `configs/openjarvis/examples/morning-digest-*.toml`, `frontend/**` (textos, `index.css`, ícones, `tauri.conf.json`), `assets/James_Logo.png`, `rust/Cargo.lock`, `frontend/src-tauri/Cargo.lock`.
- **Verificação:** ver a tarefa. Teste real com `james ask` ok; mesmas 76 falhas Windows antes e depois (P6).

## 2026-11-28 — Dependências instaladas e auditadas; caderno versionado
- **Por quê:** usuário: "Versiona. Pode instalar essa e todas as dependencias, verifique a veracidade, segurança e as fontes." Tarefa: [2026-11-28-james-personalizacao](../tasks/2026-11-28-james-personalizacao.md).
- **O que foi feito:** uv 0.13.10 e Ollama 0.40.19 via winget (hash conferido com os releases do GitHub); `uv sync --locked` com os extras dev, framework-comparison, server e desktop; extensão Rust compilada (`maturin develop --release`); auditorias pip-audit, npm audit e cargo audit. `.gitignore` deixa de ignorar `.claude/`.
- **Arquivos:** `.gitignore`, `.claude/**`.
- **Verificação:** `RUST_AVAILABLE True`; ver `projeto/ambiente-local.md` (seção de verificação) e P4.

## 2026-11-28 — Fork e criação do caderno `.claude/`
- **Por quê:** usuário: "faz um fork desse rep https://github.com/open-jarvis/openjarvis" e depois `/caderno-projeto`. Tarefa: [2026-11-28-criar-caderno](../tasks/2026-11-28-criar-caderno.md).
- **O que foi feito:** fork `Huryni/OpenJarvis` criado com `gh repo fork --clone` (remotes `origin` = fork e `upstream` = original). Caderno `.claude/` criado com o levantamento do projeto.
- **Arquivos:** só `.claude/**` (ignorado pelo git). Nenhum código do projeto foi alterado. `frontend/node_modules/` foi criado pelo `npm ci` (também ignorado).
- **Verificação:** frontend `npm ci`, `tsc -b` e `vitest run` (159/159) ok. Python/Rust não verificados (falta `uv`).
