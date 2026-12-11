# FlowSync

> **An Agentic Engineering learning repository.** This project exists to practice and apply what is taught in the Agentic Engineering course: working with AI agents (Claude Code) as a real part of the development cycle, not as autocomplete.

FlowSync, a team task management app, is the hands-on project where the course concepts are applied. The product matters less than how it is built: every feature is an excuse to design, test and improve the *harness* that lets an agent work reliably on the codebase.

## What is practiced here

- **Agent context**: project instructions (`CLAUDE.md`) and per-area rules loaded based on the files being touched.
- **Skills**: reusable recipes for repetitive tasks (verifying changes, adding an endpoint end to end).
- **Subagents**: specialized agents with scoped permissions, such as a read-only code reviewer.
- **Permissions and guardrails**: what the agent can do without asking, what requires confirmation and what is forbidden.
- **Agentic workflow**: branch → implementation → real verification (lint, typecheck, tests) → PR → subagent review.

## Stack

Monorepo using **pnpm workspaces** (pnpm 12+, Node 26).

| Package | Technology | Local URL |
|---|---|---|
| `backend/` | AdonisJS 7, Lucid 22, VineJS 4, SQLite (better-sqlite3) | http://localhost:3333 |
| `frontend/` | React 19.3, Vite 8, TypeScript 6 | http://localhost:5173 |

The frontend imports backend types through the `backend` package (`workspace:*`).

## Getting started

```bash
pnpm install

cd backend
cp .env.example .env
node ace generate:key
node ace migration:run
cd ..

pnpm dev
```

> Always use `pnpm`, never `npm` or `yarn`. If `pnpm install` fails with `ERR_PNPM_IGNORED_BUILDS`, run `pnpm approve-builds <package>`.

## Commands

From the root:

| Task | Command |
|---|---|
| Dev | `pnpm dev` (both), `pnpm dev:backend`, `pnpm dev:frontend` |
| Lint | `pnpm lint` |
| Typecheck | `pnpm typecheck` |
| Test | `pnpm test` (Japa, backend only) |
| Build | `pnpm build` |
| Format | `pnpm format` (prettier, backend only) |
| All checks | `pnpm verify` |

For a single package: `pnpm --filter <backend|frontend> <script>`.

## The harness (`.claude/`)

| Piece | Location | Purpose |
|---|---|---|
| Project instructions | `.claude/CLAUDE.md` | Stack, commands, rules and workflow the agent must follow |
| Per-area rules | `.claude/rules/` | Backend- and frontend-specific context |
| `check` skill | `.claude/skills/check/` | Lint + typecheck + tests, reporting the real result |
| `backend-endpoint` skill | `.claude/skills/backend-endpoint/` | Recipe for adding or changing an endpoint (migration, model, validator, controller, route, test) |
| `code-reviewer` subagent | `.claude/agents/code-reviewer.md` | Read-only review before closing a task |
| Permissions | `.claude/settings.json` | Allowed, confirmation-required and denied commands |
