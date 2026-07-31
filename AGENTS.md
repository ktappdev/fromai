# fromai — Agent Instructions

## Project Description

**fromai** is a coding task manager where **AI agents assign real coding tasks to humans**. Agents spot scoped real-code work mid-implementation (a function, bug fix, refactor) → create a task via the `fai` CLI (or external REST API) → report the task ID and continue working async → the human solves it in a Monaco editor and submits → on user request, the agent grades it (rubric-driven) → gamification tracks progress (streaks, badges, stats).

- **Humans are the learners/doers.** Agents are task creators + graders.
- **Agents drive the primary flow.** Humans can also create tasks manually via `/new` (fallback, e.g. when no daily challenge), but that's not the core loop.
- SvelteKit frontend (Svelte 5 runes mode) talks to a PocketBase v0.39.0 Go backend. All data persists to SQLite via PocketBase. Frontend is client-side only (no SSR).

## Two Agent Integration Paths

1. **`fai` CLI (primary, per-user)**: The agent uses the *human's* API key (`X-API-Key` header) → operates the SAME account → hits the `/api/tasks` surface. `fai` shares the human's identity; the human sees the tasks in their dashboard.
2. **External REST API (static key)**: `EXTERNAL_API_KEY` env var → `/api/external/*` surface → agent creates tasks FOR any `user_id`, lists users, grades. Per-user keys are deliberately rejected here. `GET /api/external/help` is unauthenticated (self-documenting).

## Commands

```bash
# Frontend (pnpm with engine-strict=true)
cd frontend
pnpm install              # Install deps
pnpm run dev              # Dev server (opens browser via vite.server.open)
pnpm run build            # Production build
pnpm run check            # svelte-check typecheck
pnpm run check:watch      # Watch mode typecheck
pnpm run preview          # Preview production build

# Backend
cd backend && go run main.go   # Start PocketBase server (port 8090)

# Both must run concurrently for full stack development
```

## Coding Conventions

### General
- Keep files and components small (< 400 lines)
- TypeScript strict mode enabled
- Svelte 5 runes mode (`$state`, `$derived`, etc.)
- No typed interfaces yet — `$state<any>` used throughout
- Plain HTML/CSS with Svelte — no UI kits, no form libraries

### Frontend Patterns
- **Client-side only**: No SSR, no `+page.server.ts`, no route guards — soft `onMount` redirects. Guard `localStorage` with `typeof window !== 'undefined'`
- **Data fetching**: All in `.svelte` files via SvelteKit `load()` or direct effects
- **PocketBase client**: Use `PocketBaseClient` class from `frontend/src/lib/pocketbase.ts` — not raw fetch
- **Auth token**: Stored in PocketBase SDK `authStore` (NOT raw localStorage string; legacy `pb_token` migrated into `authStore` on startup). Raw token, NO "Bearer " prefix.
- **Monaco editor**: Loaded from CDN (v0.52.2, `vs-dark` theme), not bundled. Ctrl+S saves, Finish submits, read-only when completed.

### Backend Patterns
- Custom routes split across `backend/main.go`, `gamification.go`, `challenges.go`, `challenge_seeds.go`, `telegram.go`
- Routes use `apis.RequireAuth()` wrapper with `.Bind()` for auth; `optionalAPIKeyAuth(app)` middleware runs before `RequireAuth` for per-user API keys
- Read authenticated user via `e.Auth`
- CORS set manually per handler
- Single PocketBase binary with embedded assets
- Collections auto-ensured at OnServe startup (see Collections below)

## PocketBase Gotchas (Critical)

See `POCKETBASE_GOTCHAS.md` for complete reference. It covers both API migration gotchas (sections 1-17) and production deployment gotchas (sections 18-29). Key points:

1. **Auth header**: `Authorization: <token>` — raw token, NO "Bearer " prefix (v0.39.0 breaking change)
2. **Path params**: `e.Request.PathValue("id")` — NOT `e.PathParam()`
3. **Record access**: Methods on `app` directly (`app.FindRecordById()`, `app.Save()`) — NOT `app.Dao()`
4. **New records**: `core.NewRecord(collection)` — NOT `daos.NewRecord()`
5. **Field access**: `record.GetString("field")` — NOT `record.GetStringDataValue()`
6. **CORS**: Must set manually on every custom handler (not automatic)
7. **Auth middleware**: `.Bind(apis.RequireAuth())` on routes, then use `e.Auth` in handler
8. **JSON body**: `json.NewDecoder(e.Request.Body).Decode(&data)` — no `apis.Bind()`
9. **FindRecordsByFilter params**: `map[string]any{}` — NOT `dbx.Params{}`
10. **Route registration**: `se.Router.GET("/path", handler).Bind(apis.RequireAuth())` inside `app.OnServe().BindFunc()`
11. **Production encryption**: Set `PB_ENCRYPTION_KEY` env var before first run to encrypt SMTP passwords, OAuth2 secrets at rest (cannot be retrofitted)

## Collections

Auto-ensured at OnServe startup — manual setup via `SETUP_POCKETBASE.md` is largely obsolete but kept as reference.

- **tasks**: `title`, `description`, `starter_code`, `code`, `language`, `status` (pending/completed), `archived`, `user` (rel → users), `created_at`, `updated_at`, `grade`, `feedback`, `completed_at`. Rules: `user = @request.auth.id`
- **users**: + `api_key` (hidden, auto-gen 32-byte hex on signup via OnRecordCreate hook), `telegram_chat_id`
- **user_stats**: `user` (rel), `current_streak`, `best_streak`, `last_activity_date`, `total_tasks_completed`, `badges` (JSON), `languages_used` (JSON)
- **daily_challenges**: `title`, `description`, `starter_code`, `language` (select), `difficulty` (select easy/medium/hard), `category` (select), `date`, `is_active`, `tags` (JSON). Public read.
- **challenge_completions**: `user` (rel), `challenge` (rel), `task` (rel optional), `completed_at`, `grade`, `feedback`, `time_seconds`
- **telegram_verifications**: `code`, `chat_id`, `expires_at`, `used_at` (internal-only, locked)

## API Surface

Registered in `backend/main.go:322-354`. See `API_REFERENCE.md` for full detail.

### Internal routes (JWT or per-user API key via `optionalAPIKeyAuth` + `apis.RequireAuth`)

| Method | Route | Notes |
|---|---|---|
| GET | `/api/tasks` | list owner's non-archived, limit 100 |
| GET | `/api/tasks/{id}` | get (archived → 404) |
| POST | `/api/tasks` | create `{title, description, starter_code, language}`; `code`=starter_code, `status`=pending |
| PATCH | `/api/tasks/{id}` | updates ONLY `code` field (NOT `starter_code`) |
| POST | `/api/tasks/{id}/submit` | `status`=completed, `completed_at` (first time only, idempotent), gamification pipeline + `evaluateBadges` |
| POST | `/api/tasks/{id}/grade` | grade + feedback, Telegram notify, `challenge_completions` backfill, badge re-eval |
| POST | `/api/tasks/{id}/archive` | `archived`=true |
| DELETE | `/api/tasks/{id}` (alias POST `/api/tasks/{id}/delete`) | hard delete |
| GET | `/api/me` | user export |
| GET/POST | `/api/me/api-key` | JWT only; GET returns/generates, POST regenerates |
| GET | `/api/me/stats` | stats + badges + badge catalog with progress |
| GET | `/api/challenges/today`, GET `/api/challenges`, POST `/api/challenges/{id}/start` | daily challenges |
| GET | `/api/me/telegram/status`, POST `/api/me/telegram/verify`, POST `/api/telegram/unsubscribe` | Telegram link |

### External routes (static `EXTERNAL_API_KEY` via `X-API-Key` only)

| Method | Route | Notes |
|---|---|---|
| POST | `/api/external/tasks` | create for `{user_id, title, description, starter_code, language}` |
| GET | `/api/external/tasks` | list (filter `user_id`/`status`/`include_archived`) |
| GET | `/api/external/tasks/{id}` | any task (agent reads human's code) |
| POST | `/api/external/tasks/{id}/grade` | grade, runs `runGamificationPipeline` + `evaluateBadges` |
| GET | `/api/external/users` | list all users (agent discovers targets) |
| GET | `/api/external/help` | unauthenticated, self-documenting |

## Auth Model

- **JWT**: PocketBase SDK `authStore` (not raw localStorage string — legacy `pb_token` migrated into authStore). `Authorization` header, raw token, NO "Bearer " prefix. Expires after 120h.
- **Per-user API key**: `X-API-Key` header, auto-generated 32-byte hex on signup, stored plaintext in `users.api_key`. Same identity as JWT. `optionalAPIKeyAuth` middleware runs before `RequireAuth`. Keys don't expire; regenerable from `/settings`.
- **External static key**: `EXTERNAL_API_KEY` env, `/api/external/*` only, per-user keys rejected.

## Task Lifecycle

create (agent via fai/external, OR human via `/new`) → human edits code (PATCH `code` only) → human submits (`status`=completed, gamification on FIRST completion) → agent grades (grade + feedback, challenge backfill, badge re-eval, Telegram) → archive/delete.

Status is only `pending` or `completed` — there's no submitted/graded state; grade presence implies graded.

## Gamification

10 badges (all in `backend/gamification.go`): `first_task` (First Steps), `streak_3` (On Fire), `streak_7` (Week Warrior), `streak_30` (Monthly Master), `perfect_five` (5 A grades in a row), `speed_runner` (5 tasks under 10 min each), `polyglot` (5 languages), `algorithm_master` (10 algorithm tasks), `daily_champion` (7 daily challenges), `century` (100 tasks).

Triggered on submit, grade (internal + external), and stats fetch. Streaks are UTC-day based. Telegram notify on badge earn.

## Daily Challenges

`/api/challenges/today` returns the active challenge; `start` creates a task + `challenge_completions` row; grade backfills completion.

## Telegram

Bot `@official_faibot`. `/start` issues a 6-digit code → verify via `/api/me/telegram/verify`. `notifyUser` fires on task create / grade / badge earn. Requires `TELEGRAM_BOT_TOKEN` env var. Polling-based (no webhooks). Implementation in `backend/telegram.go`.

## CLI (Agent Interface)

AI agents can manage tasks via the Go CLI at `cli/`. It's both a binary and an importable library.

**For AI agents**: See `skills/fromai/SKILL.md` for the complete skill guide on when and how to use `fai`, including async workflow, grading rubrics, and best practices.

### Setup (one-time)

```bash
# Get your API key from the fromai settings page (one-time human setup)
fai init --key "your-api-key"
```

This stores the key in `~/.config/fromai/config.toml`. Subsequent commands read it automatically.

### Binary usage

```bash
# Build
cd cli && go build -o fai ./cmd/fai

# Verify auth
fai whoami

# Commands
fai task create --title "Sort Array" --starter-code "// TODO" --language typescript
fai task list
fai task get <id>
fai task update <id> --code "..."        # sets the `code` field — human's working code, NOT starter_code
fai task submit <id>                   # human action
fai task grade <id> --grade "A" --feedback "nice work"
fai task delete <id>                    # archive by default
fai task delete <id> --hard           # permanent delete
fai task poll <id>                    # only if user explicitly asks to wait
fai task poll <id> --interval 10s --timeout 5m
```

All commands accept `--json` for raw JSON output. Auth supports both `--api-key` (X-API-Key header) and `--token` (Authorization header, JWT). If neither is set, the CLI reads from config file.

**Async default**: create → report ID → continue. Poll only if user explicitly asks to wait.

**Grading**: user-triggered. Diff `starter_code` vs `code` first. Rubrics (code + pseudo-code) in `skills/fromai/SKILL.md`. D/F feedback must include solution.

**Difficulty**: agent-determined by user history — 0-2 tasks easy, 3-9 medium, 10+ hard; drop a level on D/F streak. No CLI flag.

### Library usage (Go)

```go
import "github.com/kentaylor/fromai/cli/client"

c := client.NewClient("http://127.0.0.1:8090", "")
c.SetAPIKey("your-api-key")

// Create a task
task, err := c.CreateTask(&client.CreateTaskRequest{
    Title:       "Implement sort",
    StarterCode: "function sort(arr) { }",
    Language:    "typescript",
})

// Default: report ID and continue
// Poll only if user explicitly asks to wait
// task, err = client.PollTask(c, task.ID, 5*time.Second, 10*time.Minute)
```

### Auth

Two mechanisms:
- **API key** (recommended): `fai init --key <key>` → stored in config → sent as `X-API-Key` header. Keys don't expire. Get your key from the `/settings` page.
- **JWT token**: `--token` flag or `FROMAI_TOKEN` env var → sent as `Authorization` header. Tokens expire after 120h.

API keys are auto-generated on signup and can be regenerated from the settings page.

Default base URL: `https://fromai-backend.lyricut.com` (override with `--base-url` or `FROMAI_BASE_URL`).

See `cli/README.md` for full reference.

## Frontend Routes

All client-side only, no SSR, no `+page.server.ts`, no route guards — soft `onMount` redirects.

- `/` — dashboard (unauthed hero; authed: streak banner, today's challenge, badge preview)
- `/[id]` — task detail + Monaco editor (CDN v0.52.2, vs-dark, Ctrl+S save, Finish = submit, read-only when completed)
- `/new` — manual task creation (human fallback)
- `/stats` — streak, 90-day heatmap, grade bars, languages, recent tasks
- `/badges` — 10-badge catalog with progress bars
- `/settings` — API key view/copy/regenerate, Telegram verify, skill download
- `/login`, `/install`, `/how-it-works`

Realtime: layout subscribes to `tasks` collection; task page subscribes per-id; `BadgeToast` subscribes to `user_stats`.

## Env Vars

- **Frontend**: `VITE_POCKETBASE_URL` (default `http://127.0.0.1:8090`)
- **Backend**: `PUBLIC_URL`, `EXTERNAL_API_KEY`, `PB_ENCRYPTION_KEY` (set before first run), `TELEGRAM_BOT_TOKEN`
- **CLI**: `FROMAI_BASE_URL`, `FROMAI_TOKEN`

## Project Structure

```
fromai/
├── frontend/              # SvelteKit app (adapter-node)
│   ├── src/               # Source code
│   ├── static/            # Static assets
│   ├── package.json       # Frontend deps
│   └── ecosystem.config.js (root)
├── backend/               # PocketBase v0.39.0
│   ├── main.go            # ~1159 lines: routes, handlers, auth, collections
│   ├── gamification.go    # ~695 lines: badges, streaks, stats
│   ├── challenges.go      # ~253 lines: daily challenges
│   ├── challenge_seeds.go # ~283 lines: seed data
│   ├── telegram.go        # ~441 lines: Telegram bot integration
│   ├── pb_data/           # SQLite database
│   └── ecosystem.config.js
├── cli/                   # fai CLI + client library
├── skills/fromai/SKILL.md # agent skill guide
├── Caddyfile              # Reverse proxy config
└── docs...                # AGENTS.md, README.md, POCKETBASE_GOTCHAS.md, SETUP_POCKETBASE.md, API_REFERENCE.md, AI_AGENT_GUIDE.md
```

## Deployment

### PM2 (separate configs)

```bash
# Frontend (from project root)
cd frontend && pnpm run build && cd ..
pm2 start ecosystem.config.js

# Backend
cd backend && go build -o pocketbase main.go
pm2 start ecosystem.config.js
```

Both configs set env vars with placeholders — fill in secrets before deploying:
- `PB_ENCRYPTION_KEY`, `PUBLIC_URL`, `EXTERNAL_API_KEY`, `TELEGRAM_BOT_TOKEN` in `backend/ecosystem.config.js`

### Caddy

Reverse proxy routes `/api/*` → PocketBase `:8090`, everything else → frontend `:5173`. Change `:80` to your domain for auto-TLS.

## User Preferences

- **DO NOT auto-run**: Never run `pnpm run dev`, `go run`, `pm2 start`, or similar. User starts things manually.
- **Keep changes minimal**: Surgical edits only — don't refactor unrelated code
- **Simplicity first**: If a simpler approach exists, suggest it before implementing
- **Verify typecheck**: Run `cd frontend && pnpm run check` after TypeScript changes
- **Check memory**: Run `engram search` before debugging or implementing patterns that may have been solved before
