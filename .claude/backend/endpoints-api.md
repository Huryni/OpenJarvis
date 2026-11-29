# Rotas expostas pelo servidor

Levantado em 2026-11-28 (`9c03f6c9`) por varredura dos decoradores FastAPI, com prefixos dos `APIRouter`. Auth: se houver `api_key` configurada, `/v1/*` e `/api/*` exigem `Authorization: Bearer <key>`; webhooks e `/health` ficam isentos (`server/auth_middleware.py`).

| Grupo | Rotas principais | Arquivo |
|---|---|---|
| Saúde/info | `GET /health`, `GET /v1/info`, `GET /metrics` | `routes.py`, `api_routes.py` |
| Chat (OpenAI-compatível) | `POST /v1/chat/completions`, `WS /v1/chat/stream` | `routes.py`, `api_routes.py` |
| Modelos | `GET /v1/models`, `POST /v1/models/pull`, `DELETE /v1/models/{name}`, `GET /v1/recommended-model` | `routes.py`, `agent_manager_routes.py` |
| Agentes simples | `GET/POST /v1/agents`, `DELETE /v1/agents/{id}`, `POST /v1/agents/{id}/message`, `WS /v1/agents/events`, `GET /v1/agents/health`, `GET /v1/agents/errors` | `api_routes.py`, `ws_bridge.py` |
| Agentes gerenciados | `/v1/managed-agents` CRUD + `pause/resume/run/recover/state/messages/tasks/channels/traces/learning` | `agent_manager_routes.py` |
| Templates | `GET /v1/templates`, `POST /v1/templates/{id}/instantiate` | `agent_manager_routes.py` |
| Ferramentas | `GET /v1/tools`, credenciais `POST/GET/DELETE /v1/tools/{tool}/credentials…` | `agent_manager_routes.py` |
| Aprovações | `GET /v1/approvals/pending`, `POST /v1/approvals/{id}/approve|deny` | `approval_routes.py` |
| Memória | `/v1/memory/config|index|search|stats|store` | `api_routes.py` |
| Conectores | `GET /v1/connectors`, `/v1/connectors/{id}` + `connect/disconnect/sync/oauth/start/oauth/callback`, upload `/v1/connectors/upload/ingest[/files]` | `connectors_router.py`, `upload_router.py` |
| Canais | `GET /v1/channels`, `/v1/channels/status`, `POST /v1/channels/send`, Sendblue `/v1/channels/sendblue/health|test|verify|register-webhook` | `routes.py`, `agent_manager_routes.py` |
| Webhooks (entrada) | `POST /webhooks/sendblue|twilio|bluebubbles|whatsapp`, `GET /webhooks/whatsapp` | `webhook_routes.py` (só monta se houver config de webhook) |
| Digest | `/api/digest`, `/api/digest/audio|generate|history|schedule` | `digest_routes.py` |
| Pesquisa | `POST /api/research` | `research_router.py` |
| Fala | `/v1/speech/health|synthesize|transcribe|tts/health` | `api_routes.py` |
| Sessões/traces | `/v1/sessions[/{id}]`, `/v1/traces[/{id}]` | `api_routes.py` |
| Aprendizado/otimização | `/v1/learning/policy|stats`, `/v1/optimize/runs[/{id}]`, `/v1/feedback[/stats]` | `api_routes.py` |
| Skills | `GET/POST /v1/skills`, `DELETE /v1/skills/{name}` | `api_routes.py` |
| Telemetria/custos | `/v1/telemetry/energy|stats|reset`, `/v1/budget[/limits]`, `/v1/savings`, `/v1/analytics/identity|preference` | vários |
| Outros | `GET /v1/security/scan`, `POST /v1/cloud/reload`, `GET /dashboard`, `GET /comparison`, `GET /{path}` (SPA estática) | vários |

Os shims `engine/apple_fm_shim.py` e `engine/nexa_shim.py` sobem servidores próprios com `/health`, `/v1/models` e `/v1/chat/completions`.

## Cruzamento com o frontend
Todas as rotas chamadas pelo frontend existem aqui, **exceto** `/v1/channels/sendblue/webhook` (ver P1). `/api/tags` e `/api/generate` são do Ollama; `/rest/v1/savings_entries` é do Supabase (leaderboard opcional).
