---
name: fromai
description: How to use the fai CLI to offload coding tasks to humans — task creation, context requirements, grading rubrics, async workflow, and sub-agent deployment.
---

# fromai/fai — AI Agent Skill

**fromai** is a coding task manager where AI agents assign coding/practice tasks to humans. The `fai` CLI is the agent's interface to create tasks, track progress, and grade submissions.

## What This Is

**fromai** is an agent→human task offload system: the agent assigns real coding tasks from the project to the human, who solves them; the agent grades on request. Task size spans the full spectrum — from "name this variable" (seconds) to "implement this module" (longer). The kinds of work it handles: naming a variable, function, or file; choosing an approach or pattern; making a design decision (library choice, API shape, data structure); writing a validation block or parsing routine; a bug fix; a refactor; implementing a function or module.

Size and difficulty don't disqualify a task — the value of offloading is human involvement: practice, oversight, awareness, buy-in. These are real decisions and real code from the project, not abstract puzzles.

The human isn't always writing from scratch — sometimes they're making a decision, choosing a name, picking an approach, or reviewing a choice. The task is the vehicle for involvement, not always a coding challenge. Context explains WHY the work matters and WHAT it's for, so even tiny tasks land (e.g. "name this variable — it holds X, used by Y, needs to convey Z").

Example of the work it carries: an agent editing a QR code generator encounters a loop function for bitmap colors — it sends that function for the human to write. Later it needs a name for a helper — it sends a naming task with the surrounding usage. Small or large, always real code.

**Deciding WHEN to offload is not this skill's job** — the trigger lives in the base prompt rules and explicit user direction. This document covers only HOW: creating tasks, scoping them, and grading submissions.

**Never offload** (hard safety exclusions):
- Secrets, credentials, or sensitive data
- Destructive production actions

Large or open-ended work (multi-file features, "improve performance") is not forbidden, but it needs extra context and scoping before it becomes a task — break it into concrete, bounded decisions the human can act on.

**Do not construct frontend URLs. Use `fai` commands as source of truth.**

## Async Default Behavior

**Default workflow is async.** Create the task, report the task ID and summary to the user, then continue your original work.

```bash
# Create task and continue (requires jq for JSON parsing)
TASK_ID=$(fai task create --title "Sort Array" --starter-code "// TODO" --language typescript --json | jq -r '.id')
echo "Created task: $TASK_ID - Sort Array in TypeScript"
echo "View details: fai task get $TASK_ID"
# Continue with other work...
```

**Without jq** (manual ID extraction):
```bash
fai task create --title "Sort Array" --starter-code "// TODO" --language typescript
# Note the ID from output and report it to user
```

**Only wait/poll if the user explicitly asks you to.** Use `fai task poll <id>` for blocking waits:
```bash
fai task poll <id> --interval 10s --timeout 5m
```

## Deployment in Agent Harnesses

When the coding harness supports sub-agents (parallel workers, spawned agents), prefer delegating task CREATION to a sub-agent rather than interrupting the main agent's current work.

- **Main agent's job**: spot the opportunity, hand it off with enough pointer info (what, where, why), keep going. Task creation should not break its flow.
- **Sub-agent's job**: read the relevant files, craft the rich context + starter code (see below), run `fai task create`, report the task ID back.
- **Rationale**: crafting a high-quality task (gathering context, reading files, writing a rich description, pulling starter code) is itself real work. Done inline, it consumes the main agent's context budget and interrupts its primary work.

When sub-agents are NOT available (single-agent harness), inline is fine: `fai task create` is one fast HTTP call. The real cost is context-gathering, which the main agent does inline. Acceptable for small tasks; for tasks needing heavy context-gathering, the main agent accepts the brief interruption.

Grading remains user-triggered and can also be delegated to a sub-agent when the user asks to grade — it gathers submissions, diffs, applies the rubric, and submits grades while the main agent continues its own work. When delegating, the main agent must pass the applicable rubric (code vs pseudo-code) and the task's context so the sub-agent grades against intent, not just the diff.

## Creating High-Quality Tasks

**Context carries the task.** Every task includes context in `--description` so the human understands where the work happens, why it matters, what needs to change, and how to verify success. Context scales with task size: a "name this variable" task needs light context (what it holds, where it's used, what it must convey); an "implement this module" task needs the full checklist below. Use the fields as a checklist, not a rigid gate. Even the smallest task needs at least one line of context explaining what the thing is and why it matters — the checklist scales down, but never to zero.

**Context checklist (scale to task size):**
- **File path** — which file contains the issue / where work should happen
- **File purpose** — what the file does, why it matters in the project
- **Problem statement** — what's broken, missing, or needs change
- **Property** — the specific property/behavior to fix/add
- **Constraints** — any technical constraints or edge cases
- **Success criteria** — how to know the fix works
- **Available tools** — list functions, APIs, or methods the human can use (with signatures and return values)

```bash
fai task create \
  --title "Fix JWT token parsing in auth middleware" \
  --description "File: backend/middleware/auth.go
Purpose: Validates JWT tokens on protected routes
Problem: Token parsing fails when token lacks 'Bearer ' prefix
Property: Should accept raw token (no prefix) per PocketBase v0.39 spec
Constraints: Must maintain backward compatibility, no breaking changes
Success: Requests with raw token in Authorization header pass validation

Available tools:
- pb.getAuthToken(): string — Returns raw JWT token from localStorage (no 'Bearer ' prefix)
- pb.getMe(): Promise<Record> — Fetches current authenticated user from PocketBase" \
  --starter-code "// Middleware code to fix" \
  --language go
```

Good tasks are also:
- **Specific**: Clear objective — a decision to make or a concrete change to land
- **Scoped**: Bounded; sized to the human's engagement level (see Task Scope below)
- **Self-contained**: No external dependencies beyond standard libraries
- **Well-started**: Useful starter code when there is code to write, or a clear description when there isn't

## Task Scope (matched to the human)

**The agent matches task scope to the human's engagement level and history — not to a challenge ladder.** No CLI flag needed. Adjust scope through description detail, starter code scope, and problem constraints. A naming task is "small" scope; an architectural decision is "large" scope. The ramp still makes sense: start small, expand as the human shows engagement.

### Checking User Level

Before creating a task, check the user's history:

```bash
fai task list --json
```

Count completed tasks and scan recent grades.

### Scope Scale

**Start small. Expand only when the user proves ready.**

| Completed Tasks | Scope |
|-----------------|-------|
| 0-2 | small (naming, tiny fix, single decision) |
| 3-9, no recent fails | medium (small function, bounded refactor) |
| 10+, strong history | large (module, architectural decision) |

**Drop on failure:** If last 2 tasks graded D or F, drop one level. If already at small, keep small but reduce scope (smaller decision, clearer signature, more hints in starter code).

### Task Design by Scope

**Small (easy scope):**
- Single function with clear signature, OR a single decision/name with clear context
- Well-defined input/output
- Under 30 lines expected
- No external dependencies
- Starter code provides function shell or clear template (or description carries the decision)

**Medium:**
- Multiple functions or a small class
- Some design decisions required
- Error handling expected
- 30-80 lines expected
- Starter code gives entry point but leaves design open

**Large (hard scope):**
- Multi-file or architectural scope
- Multiple edge cases to handle
- Performance or memory considerations
- 80+ lines expected
- Starter code is minimal — describes interface but leaves implementation entirely open

## Starter Code Scope Rule

**Applies when the task has starter code.** Some tasks (decisions, naming, approach choices) have minimal or no starter code — that's fine; the description carries the weight. For decision-only tasks, pass an empty `--starter-code ""` and use `--language` matching the file's language for context.

**Send the entire relevant block, not a cherry-picked snippet.** The human can only see what you give them. If you send one link and the task says "all links," they'll do one link.

Rules:
- **Template/HTML area**: Send the full template block (all sibling elements, the whole `<div>` or section). In Svelte, send the entire `{#if}`/`{#each}` block or the full template section between `<script>` and `<style>`.
- **Function scope**: Send the full function, not just the line that needs changing. Include surrounding functions if they provide context.
- **Multiple items**: If the task touches multiple similar elements (all sidebar links, all error messages, all button variants), send ALL of them. Don't send one and expect the human to guess the rest.
- **Whole file if needed**: If the file is under 300 lines, just send the whole thing. The human needs to understand structure to make good changes.

**Test your starter code**: Before submitting, ask: "If I only saw this starter code, would I know every line that needs to change?" If no, expand it.

Use `--language` for syntax highlighting (typescript, javascript, python, go, etc.).

## Accepted Submission Types

All are valid submissions:

1. **Executable code**: Full implementation that runs
2. **Pseudo-code/plain-English**: Algorithmic description without syntax — or, for decision/naming tasks, the chosen name/approach and the reasoning

Pseudo-code is acceptable when the goal is understanding approach, not implementation details. Grade accordingly (see rubrics below).

## User-Triggered Grading Workflow

Grading is user-triggered. When the user says something like "grade my fromai tasks" or "grade task <id>":

1. List tasks to find completed/ungraded ones:
   ```bash
   fai task list --json
   ```
   (Optional: pipe to `jq` to filter for ungraded tasks)
2. For each task with status `completed` and empty grade (`grade == ""`):
   ```bash
   fai task get <id> --json
   ```
3. Review the submission (code or pseudo-code). Always run a diff first:
   ```bash
   diff <(fai task get <id> --json | jq -r '.starter_code') <(fai task get <id> --json | jq -r '.code')
   ```
   This shows exactly what changed. Never rely on equality checks alone — even a single comment is a meaningful change. For decision/naming tasks where starter_code is empty, the diff will be empty or trivial — grade the human's submitted reasoning/choice against the context provided in the description, not the code delta.
4. Grade using the appropriate rubric (below)
5. Submit grade:
   ```bash
   fai task grade <id> --grade "A" --feedback "Correct approach, clean code"
   ```

## Grading Rubrics

### Code Submissions

| Grade | Criteria |
|-------|----------|
| A | Correct, efficient, idiomatic, well-structured |
| B | Correct but minor issues (style, minor inefficiency) |
| C | Works but significant issues (inefficient, unclear) |
| D | Partially correct or major bugs |
| F | Incorrect or does not compile/run |

### Pseudo-Code Submissions

Since pseudo-code lacks syntax, grade on **algorithmic understanding**. Do not penalize for syntax errors unless the task explicitly required executable code:

| Grade | Criteria |
|-------|----------|
| A | Correct algorithm, clear logic, handles edge cases |
| B | Correct approach but minor logical gaps or unclear steps |
| C | Generally correct but misses key cases or has logical flaws |
| D | Partially correct or shows misunderstanding |
| F | Incorrect approach or missing core concept |

### Feedback Requirements

**For D or F grades:** Include the solution or correct approach in the feedback. Explain why the solution is correct so the human can learn what they missed.

**For A/B/C grades:** Focus on strengths and improvements only — no need to provide the solution.

Example (D/F grade feedback):
```
Your approach has a critical bug: you're modifying the array while iterating,
which causes skipped elements. Here's the correct approach:

function sort(arr) {
  return arr.slice().sort((a, b) => a - b);
}

This creates a copy first, avoiding the mutation issue. The built-in sort
is O(n log n) and handles all edge cases.
```

**Always provide specific feedback** on what was done well and what to improve.

## Archiving and Cleanup

Archive completed/inactive tasks:
```bash
fai task delete <id>  # archives by default
```

Hard delete only for mistakes or sensitive content:
```bash
fai task delete <id> --hard
```

## Command Reference

```bash
fai task create --title "<title>" --starter-code "<code>" --language <lang> [--description "<desc>"]
fai task list                          # list all tasks
fai task get <id>                      # get task details
fai task update <id> --code "<code>"   # update the task's working code field (human's code, NOT starter_code)
fai task submit <id>                   # mark as completed (human action; DO NOT use unless explicitly instructed or simulating human)
fai task grade <id> --grade "<A-F>" --feedback "<text>"
fai task delete <id>                   # archive
fai task delete <id> --hard            # permanent delete
fai task poll <id>                     # block until status changes (only if user explicitly asks to wait)
fai task poll <id> --interval 10s --timeout 5m
```

All commands accept `--json` for machine-readable output.

## Auth

Two mechanisms:
- **API key** (recommended): Stored via `fai init --key`, sent as `X-API-Key` header
- **JWT token**: `--token` flag or `FROMAI_TOKEN` env var, sent as `Authorization` header

API keys don't expire. JWT tokens expire after 120h. Get/regenerate keys from the settings page.