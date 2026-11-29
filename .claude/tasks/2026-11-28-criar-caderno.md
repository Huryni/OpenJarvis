# 2026-11-28 — Fork do OpenJarvis e criação do caderno `.claude/`

**Pedido:** "faz um fork desse rep https://github.com/open-jarvis/openjarvis" e depois `/caderno-projeto`.
**Branch:** `main` (commit `9c03f6c9`), sem alterações de código.
**Status:** ✅ feito

## O que foi feito
- Fork `Huryni/OpenJarvis` com clone em `C:\Users\Dani_Hury\Desktop\projetos\james\OpenJarvis`.
- Leitura de README, `pyproject.toml`, `Makefile`, `REVIEW.md`, `docs/architecture/overview.md`, `frontend/package.json`, `vite.config.ts`, `App.tsx`, `server/app.py`, CI e histórico git.
- Script de varredura de rotas FastAPI (com prefixos) cruzado com as chamadas do frontend → achado P1.
- Criação de `CLAUDE.md`, `projeto/`, `backend/`, `frontend/`, `historico/`, `tasks/`.

## Decisões (respostas do usuário)
- Tudo é editável (fork próprio); não há parte só leitura.
- Tarefas só no `backlog.md`.
- Commit, push e PR só quando o usuário pedir.
- Projeto independente, sem projetos irmãos.

## Verificação
- Frontend: `npm ci`, `tsc -b` e `vitest run` → 27 arquivos, 159 testes ok.
- **Não testado:** pytest, ruff e build Rust, porque `uv` não está instalado. App não foi executado (precisaria de Ollama e mexeria em `~/.openjarvis/`).

## Em aberto
- Qual é o objetivo do fork? Recomendação: definir antes de começar a codar.
- Versionar `.claude/`? Recomendação: manter local se o fork pode virar PR para o upstream (não poluir o original); versionar se o fork for só seu.

## Próximo
Instalar `uv` e validar a suíte Python; depois corrigir o P1.
