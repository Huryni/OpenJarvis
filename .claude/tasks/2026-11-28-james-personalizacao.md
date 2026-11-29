# 2026-11-28 — James: dependências, versionamento e personalização

**Pedido:** "Peronsalizar pra mim e o nome dele vai mudar para James. Versiona. Pode instalar essa e todas as dependencias, verifique a veracidade, segurança e as fontes."
**Branches:** `james/caderno` (versionamento do caderno, push feito) → `james/personalizacao` (a partir de `james/caderno`).
**Status:** ✅ feito (parte que não depende de login do usuário)

## Decisões do usuário
- Renomear **marca + comando**: nome visível vira James e há um comando `james` ao lado de `jarvis`. O pacote interno `openjarvis`, os crates, `~/.openjarvis` e os links para a documentação do upstream ficam iguais, para continuar puxando o upstream sem conflitos enormes.
- Personalização: pt-BR por padrão, perfil (chamar de **Daniel**), persona de **mordomo elegante**, paleta **azul-noite e dourado** com logo novo.
- Fontes de dados desejadas: Gmail + Google Agenda, notas (Obsidian/Notion), mensageiro (Telegram/WhatsApp). Ficam no backlog porque cada uma exige o login do usuário.
- Ollama instalado; modelo `qwen3.5:2b` (o recomendado pelo próprio projeto para a RTX 3050 6 GB).
- Commit e push no fork; nada vai para o upstream.

## O que foi feito
- **Dependências:** uv, Ollama, `uv sync --locked` (dev, framework-comparison, server, desktop), extensão Rust, frontend `npm ci`, modelo `qwen3.5:2b`. Auditoria em `projeto/ambiente-local.md`.
- **Segurança:** `cargo update -p quinn-proto -p quinn-udp` nos dois `Cargo.lock` (15 alertas RUSTSEC de negação de serviço → 0). setuptools fica como P4.
- **Marca James no frontend:** título, PWA, Tauri (`productName`/janela), telas de setup, placeholder do chat, mensagens de erro, instruções de Slack/Notion/Google/Azure/Dropbox ("James"), `James.app`.
- **Tema:** `frontend/src/index.css` com paleta azul-noite `#0f1522` e dourado `#d4a64a` (no tema claro o dourado é escurecido para `#8a6720`, para manter o contraste); `theme-color` e manifest do PWA.
- **Logo:** monograma "J" geométrico (sem fonte de terceiros) em `assets/James_Logo.png` e todos os ícones (`frontend/public/*`, `frontend/src-tauri/icons/*`), gerados com Pillow (script em scratchpad, não versionado).
- **CLI:** comando `james` (`pyproject.toml`), banner "James" + slogan em pt-BR (`cli/_banner.py`).
- **Persona:** `default_system_prompt` (`core/config.py`) em pt-BR, como James mordomo; `SOUL.md` padrão (`cli/_bootstrap.py`, reaproveitado em `cli/init_cmd.py`); `deep_research.py` "You are James"; persona do digest `configs/openjarvis/prompts/personas/james.md` passa a ser o padrão (config, init, agente, exemplos).
- **Config local (fora do git):** `~/.openjarvis/` criado com `james init --engine ollama --no-download --no-analytics --digest`; digest com fuso `America/Sao_Paulo`, persona `james`, tratamento "Daniel"; `USER.md` com o perfil; cópia de `james.md` em `~/.openjarvis/prompts/personas/`. Telemetria externa recusada.

## Verificação
- `james ask "Quem é você e como devo te chamar?"` → respondeu em pt-BR, como James, chamando de Daniel (modelo local).
- Frontend: `tsc -b` ok, vitest 159/159, `vite build` ok.
- Python: ruff check e format ok; testes das áreas tocadas 908 passados. Suíte completa: 76 falhas, **as mesmas 76 com e sem as mudanças** (problemas do ambiente Windows, ver P6).
- **Não testado:** app desktop Tauri (não foi compilado), digest com áudio (TTS `cartesia` precisa de chave; ver backlog), conectores (precisam do login do usuário), visual no navegador (só o build).

## Próximo
Ver backlog: conectar Google, notas e mensageiro; voz local em pt-BR; P1 (webhook Sendblue); P5 (updater do desktop).

## Continuação (2026-11-28): Google, modelo 4B e voz local
- **Pedido:** "funcionou, roda o digest" → "sim, faz os dois" (modelo maior + voz local pt-BR).
- Google conectado pelo usuário com um app OAuth próprio (modo teste). Foi preciso incluir o Gmail dele como usuário de teste.
- Modelo `qwen3.5:4b` baixado (3,6 GB, roda 100% na GPU) e definido como `default_model` em `~/.openjarvis/config.toml`.
- eSpeak NG 1.52.0 via winget. O hash confere com o arquivo do release oficial `espeak-ng/espeak-ng`; o MSI **não tem assinatura digital** (o projeto não assina).
- Extra `voice` instalado (`uv sync --locked --inexact … --extra voice`: kokoro 0.9.4, torch 2.13.0, spacy). Pesos do Kokoro vêm de `hexgrad/Kokoro-82M` (Hugging Face). pip-audit: nada novo além do P4.
- Digest: `tts_backend = "kokoro"`, `voice_id = "pm_alex"`, `voice_speed = 1.0`. Amostras das vozes `pm_alex`, `pm_santa` e `pf_dora` em `C:\Users\Dani_Hury\Desktop\projetos\james\amostras-voz-james\` (fora do repositório).
- **Verificação:** `james digest --fresh` gerou texto melhor que o do 2B, já com a Agenda, e o áudio WAV tocou. Ressalvas: o modelo usa o tratamento "Daniel" além do pedido (4 vezes) e listou repetições de aniversários até 2033 (ver P7). Nenhum código alterado nesta etapa; só a configuração local.
