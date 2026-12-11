# FlowSync

Team task management app. **pnpm workspaces** monorepo (pnpm 12+, Node 26), single root `pnpm-lock.yaml`. Never use `npm` or `yarn`.

- `backend/` — AdonisJS 7 + Lucid 22 + VineJS 4 + SQLite (better-sqlite3), `http://localhost:3333`. See `.claude/rules/backend.md`.
- `frontend/` — React 19.3 + Vite 8 + TypeScript 6, `http://localhost:5173`. Still the bare Vite template. See `.claude/rules/frontend.md`.

## Commands

From the root:

| Task | Command |
|---|---|
| Install | `pnpm install` |
| Dev | `pnpm dev` (both), `pnpm dev:backend`, `pnpm dev:frontend` |
| Lint | `pnpm lint` (backend: eslint, frontend: oxlint) |
| Typecheck | `pnpm typecheck` |
| Test | `pnpm test` (Japa, backend only) |
| Build | `pnpm build` |
| Format | `pnpm format` (prettier, backend only) |

- One package: `pnpm --filter <backend|frontend> <script>`. Add a dependency: `pnpm --filter <pkg> add <dep>`.
- Run `node ace` only from `backend/`. First-time setup: `cp .env.example .env && node ace generate:key && node ace migration:run`.
- `ERR_PNPM_IGNORED_BUILDS` on install: `pnpm approve-builds <pkg>`.
- The frontend imports backend types via `backend` (`workspace:*`): `backend/registry`, `backend/data`.

## Rules

1. **Don't edit generated code:** `backend/database/schema.ts` (from migrations) and `backend/.adonisjs/` (regenerated on boot). A hook blocks it.
2. **The stack is newer than your training data** (AdonisJS 7, Lucid 22, VineJS 4, Auth 10, TypeScript 6, React 19.3, Vite 8). Check signatures in `node_modules` `.d.ts` files instead of relying on memory.
3. **Verify before saying "done".** Run the `check` skill on touched packages and show the real output.
4. **Keep changes small, one package when possible.** If both are touched, finish and verify the backend (the contract) first.
5. **No secrets in the repo.** Add env vars with `node ace env:add`.
6. **Write in English.** All repo content (code, comments, docs, commits, PRs) goes in English, regardless of the conversation language.

## Workflow

1. **Branch before touching code:** `git checkout -b feat/<slug>`. Commit only there, never on `main`.
2. **Close with a PR:** commit with the `/commit` skill, then `gh pr create` with a full description of the changes and the `check` output in the body.
3. **Review the PR** with the `code-reviewer` subagent before calling the task done.
4. **Reply with only the PR URL.** The session gets lost, the PR doesn't.

## Comments and added context

- Comment only the non-obvious WHY: hidden constraints, decisions that look wrong but aren't, workarounds. Never restate the code.
- Same outside code (tickets, PRs, Slack): only what was asked or what affects my decisions. No internal details (files, symbols, backend internals) for non-engineers.
- Don't flag confirmed upcoming work as a risk. Don't volunteer unrequested caveats or edge cases.

## Harness

- `.claude/rules/` — per-area context, loaded by touched files.
- `.claude/skills/check` — lint + typecheck + tests.
- `.claude/skills/backend-endpoint` — end-to-end endpoint recipe.
- `.claude/agents/code-reviewer.md` — read-only review subagent.
- `.claude/hooks/` — generated-file guard and backend auto-format.
