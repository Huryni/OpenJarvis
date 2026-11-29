# Backlog

Status: ⬜ a fazer · 🟡 em andamento · ✅ feito · ⏸ aguardando decisão. Tamanho: P/M/G. Sem rastreador externo; este arquivo é a fonte.

## Alta
| Status | Tarefa | Ref. | Issue | Tamanho |
|---|---|---|---|---|
| ⏸ | Corrigir a URL do webhook do Sendblue no frontend (`/webhooks/sendblue`) e cobrir com teste; avaliar PR upstream | P1 | — | P |

## Média
| Status | Tarefa | Ref. | Issue | Tamanho |
|---|---|---|---|---|
| ⬜ | Conectar notas: Obsidian (caminho do vault) e/ou Notion (integração "James") | — | — | P |
| ⬜ | Conectar mensageiro: Telegram (bot token) e/ou WhatsApp | — | — | M |
| ⬜ | Voz local em pt-BR para o digest: instalar extra `voice` (Kokoro; traz torch, vários GB) + espeak-ng e usar voz `pm_alex`/`pf_dora`; hoje `tts_backend = "cartesia"` exige chave paga | — | — | M |
| ⬜ | Desktop James: resolver o updater (P5) antes de gerar instalador | P5 | — | M |

## Baixa
| Status | Tarefa | Ref. | Issue | Tamanho |
|---|---|---|---|---|
| ⬜ | Traduzir a interface (textos das telas) para pt-BR, se desejado — hoje só o assistente fala pt-BR | — | — | G |
| ⬜ | Avaliar um modelo maior (ex.: 4B) para respostas melhores em pt-BR; a GPU tem 6 GB. O primeiro digest com `qwen3.5:2b` saiu com frases estranhas ("boas tardes nesta noite") e itens de interpretação duvidosa | — | — | P |

## Feito
| Status | Tarefa | Ref. | Issue | Tamanho |
|---|---|---|---|---|
| ✅ 2026-11-28 | Fork + caderno `.claude/` | — | — | M |
| ✅ 2026-11-28 | Instalar e auditar dependências (uv, Ollama, Python, Rust, npm) | P2 | — | M |
| ✅ 2026-11-28 | Versionar o caderno (`james/caderno`) | P3 | — | P |
| ✅ 2026-11-28 | Personalização James: nome, comando, persona pt-BR, perfil, tema e logo (`james/personalizacao`) | — | — | G |
| ✅ 2026-11-28 | Google conectado (app OAuth próprio do usuário, modo teste; o token expira em 7 dias enquanto o app não for publicado) e primeiro digest gerado em texto | — | — | P |
