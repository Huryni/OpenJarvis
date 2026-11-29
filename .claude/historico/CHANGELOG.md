# Changelog do Claude neste fork

Mais recente no topo. Registra só o que o Claude alterou (o `CHANGELOG.md` da raiz é do projeto).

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
