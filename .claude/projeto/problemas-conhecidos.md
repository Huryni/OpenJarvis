# Problemas conhecidos

Severidade: 🔴 crítico · 🟠 importante · 🟡 melhoria. Ao resolver, não apagar: prefixar com `✅ AAAA-MM-DD (branch/commit)`.

| Código | Onde | Problema |
|---|---|---|
| P1 🟠 | `frontend/src/pages/AgentsPage.tsx:2409`, `frontend/src/pages/DataSourcesPage.tsx:1406` e `:1591` | O botão "registrar webhook" do Sendblue monta a URL `<base>/v1/channels/sendblue/webhook`, mas o backend recebe mensagens do Sendblue em **`POST /webhooks/sendblue`** (`src/openjarvis/server/webhook_routes.py:366`; a própria docstring em `agent_manager_routes.py:2501` diz "/webhooks/sendblue"). Não há rota `/v1/channels/sendblue/webhook` → mensagens recebidas pelo Sendblue dariam 404. Conferido em `9c03f6c9`; não verificado se já existe issue no upstream. Candidato a PR upstream. |
| ✅ 2026-11-28 P2 🟡 | ambiente | `uv` não está instalado nesta máquina; por isso a suíte Python (pytest) e o lint (ruff) ainda não foram rodados. |
| ✅ 2026-11-28 (branch `james/caderno`) P3 🟡 | `.gitignore:92` | `.claude/` é ignorado pelo git do projeto: o caderno não vai junto com commits/PRs. Decidir se fica só local. |
| P4 🟡 | `uv.lock` (setuptools 80.10.2) | `pip-audit` aponta PYSEC-2026-3447 e GHSA-xmj3-9gf7-h52w (severidade baixa: escape de caminho no Windows ao instalar wheels legadas via `namespace_packages.txt`). Correção exige setuptools >=84.1.0, mas `vllm>=0.32.0` (extra `inference-vllm`) limita `setuptools<81` no lock universal (`uv lock --dry-run --upgrade-package "setuptools>=84.1.0"` falha). Risco aceito em 2026-11-28; revisar quando o vllm liberar. |
| P5 🟠 | `frontend/src-tauri/tauri.conf.json` (updater) | O app desktop continua apontando o auto-update para `github.com/open-jarvis/OpenJarvis/releases/.../latest.json`. Um James desktop instalado seria "atualizado" para o OpenJarvis original, perdendo a personalização. Antes de gerar o instalador desktop: desligar o updater ou apontar para releases do fork (exige chave de assinatura própria). |
| P6 🟡 | testes no Windows | 76 testes falham no Windows desta máquina, com e sem as mudanças do James (`test_daemon_identity`, `test_shell_exec`, `test_subprocess_sandbox`, `test_file_permissions`, `test_model_convert`, `deployment/*`, `test_apple_calendar`…): symlinks, permissões POSIX, daemon e scripts Unix. O CI do projeto roda em Ubuntu. Usar como linha de base: falha nova fora dessa lista é regressão. |
