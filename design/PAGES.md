# fromai Page Treatments — Overview

## Page Inventory

| Page | Route | File | Status | Priority |
|------|-------|------|--------|----------|
| Dashboard | `/` | `+page.svelte` | Auth split: hero (unauthed) / dashboard (authed) | P0 |
| Task Detail | `/[id]` | `+page.svelte` | Monaco editor + info panel | P0 |
| New Task | `/new` | `+page.svelte` | Form page | P1 |
| Stats | `/stats` | `+page.svelte` | Data dashboard with heatmap | P1 |
| Badges | `/badges` | `+page.svelte` | Badge catalog grid | P1 |
| Settings | `/settings` | `+page.svelte` | Multi-section settings | P1 |
| Login | `/login` | `+page.svelte` | Auth form | P2 |
| Install | `/install` | `+page.svelte` | CLI install docs | P2 |
| How It Works | `/how-it-works` | `+page.svelte` | Onboarding docs | P2 |
| Onboarding | `/onboarding` | `+page.svelte` | Skill level selection | P2 |

## Shared Shell

The `+layout.svelte` provides the terminal chrome shell for all pages:
- Sidebar (260px) with task list navigation
- Terminal titlebar with traffic-light dots
- Mobile hamburger + bottom nav
- Toast notifications (badge earn, level up)

## Treatment Files

- `pages/01-dashboard.md` — Hero landing + authenticated dashboard
- `pages/02-task-detail.md` — Monaco editor + task info panel
- `pages/03-new-task.md` — Task creation form
- `pages/04-stats.md` — Activity heatmap, grades, languages
- `pages/05-badges.md` — Badge catalog with progress
- `pages/06-settings.md` — API key, Telegram, skill level
- `pages/07-auth-pages.md` — Login, install, how-it-works, onboarding
- `pages/08-shared-components.md` — Sidebar, titlebar, buttons, cards, toasts

## New Components Needed

| Component | Used By | Description |
|-----------|---------|-------------|
| `TerminalHeader` | All pages | Titlebar with dots + path display |
| `Sidebar` | Layout | Navigation sidebar with task list |
| `CodeBlock` | Install, How-it-works | Syntax-highlighted command blocks |
| `StatCard` | Dashboard, Stats, Badges | Reusable stat display card |
| `ProgressBar` | Badges, Stats | Terminal-style progress bar |
| `BadgeCard` | Badges | Individual badge display |
| `EmptyState` | Multiple | Standardized empty state |
| `StatusBadge` | Task detail | Status indicator pill |
