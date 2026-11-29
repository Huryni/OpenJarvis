# Frontend (web + desktop Tauri)

Conferido em 2026-11-28 no commit `9c03f6c9`.

## Stack
React 19, Vite (+ PWA), TypeScript, Tailwind 4, `@base-ui/react`, Zustand (`lib/store.ts`), react-router 8, recharts, react-markdown + KaTeX, posthog-js (telemetria opt-in), Tauri 2 (plugins de autostart, diálogo, atalhos, notificação, updater).
Exige Node >=22.22 e npm >=11.19 <12.

## Scripts (`frontend/package.json`)
`npm run dev` (Vite :5173) · `npm run build` (`tsc -b && vite build`) · `npm run build:tauri` · `npm test` (vitest) · `npm run tauri`.

## Comunicação
- Base da API: `getBase()` em `lib/api.ts:72`. No navegador, o Vite faz proxy para `OPENJARVIS_VITE_PROXY_TARGET` / `VITE_API_URL` / `http://localhost:8000` (`vite.config.ts`).
- No desktop, várias chamadas vão por `invoke()` do Tauri (`@tauri-apps/api/core`) para comandos Rust em `frontend/src-tauri/src/`.
- Também fala direto com o Ollama (`/api/tags`, `/api/generate`) e, opcionalmente, com o Supabase (leaderboard de economia).
- Rotas do backend usadas: ver [../backend/endpoints-api.md](../backend/endpoints-api.md).

## Telas (`App.tsx:197-202` + chat na raiz)
| Rota | Página |
|---|---|
| `/` | `ChatPage` |
| `/dashboard` | `DashboardPage` |
| `/settings` | `SettingsPage` |
| `/get-started` | `GetStartedPage` |
| `/data-sources` | `DataSourcesPage` |
| `/agents` | `AgentsPage` (arquivo grande, ~2.400+ linhas) |
| `/logs` | `LogsPage` |

## Pastas de `frontend/src/`
`components/` (Chat, Dashboard, Desktop, Sidebar, setup, ui, `CommandPalette`, `ApprovalBell`…), `pages/`, `lib/` (api, store, sse, tts, conectores, telemetria), `hooks/` (`useSpeech`, `useTts`), `types/`, `styles/`.

## Verificação em 2026-11-28
`npm ci` ok · `tsc -b` ok · `vitest run`: 27 arquivos, 159 testes passando.

## Marca James (2026-11-28)
- Paleta nas variáveis de `src/index.css` (componentes não usam cor fixa): escuro `--color-bg #0f1522`, `--color-surface #18202f`, `--color-accent #d4a64a`, texto `#e8e6e1`; claro com dourado `#8a6720`.
- Ícones: `public/` (favicon, PWA, apple-touch) e `src-tauri/icons/`; matriz em `assets/James_Logo.png`.
- Links para a documentação e os downloads do upstream foram mantidos de propósito (a `GetStartedPage` ainda fala de "OpenJarvis Desktop").

