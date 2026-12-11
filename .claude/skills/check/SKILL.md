---
name: check
description: Runs lint, typecheck and tests for backend and/or frontend and reports the real result. Use before calling any code-changing task done.
---

# Check

1. Pick the packages to verify from the changed files (`git status`): `backend/`, `frontend/` or both.
2. For each package, in order: `pnpm --filter <pkg> lint`, `typecheck`, `test` (backend only), and `build` (frontend only). If both are touched, run the root scripts instead (`pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm build`).
3. Report a package × check table with ✅/❌. For each ❌, paste the relevant output lines, not a summary.
4. If anything fails, it isn't done: fix it and rerun. If the failure predates your change, say so explicitly.

Notes:

- If `pnpm test` finds no tests, report "no tests", not ✅.
- Missing `node_modules`: run `pnpm install` at the root.
- Backend fails on `APP_KEY`: `.env` is missing; `cd backend && cp .env.example .env && node ace generate:key`.
