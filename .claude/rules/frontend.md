---
paths:
  - "frontend/**"
---

# Frontend (React 19 + Vite 8)

## Current state

Still the Vite template: `src/main.tsx` mounts `App.tsx`; no router, HTTP client, state management or UI library. Propose any new dependency (router, component library, CSS framework…) and wait for confirmation: these are architecture decisions, not implementation details.

## Tooling

- **Lint**: `pnpm --filter frontend lint` runs **oxlint** (`.oxlintrc.json`), not eslint. Active rules: `react/rules-of-hooks` (error) and `react/only-export-components` (warn). Because of the latter, a `.tsx` file exports only components; contexts, hooks and constants go in their own files.
- **Typecheck**: `pnpm --filter frontend typecheck` (`tsc -b`).
- **TypeScript**: `verbatimModuleSyntax` (use `import type` for types), `erasableSyntaxOnly` (no `enum` or `namespace`; use literal unions and `as const` objects), `noUnusedLocals`, `noUnusedParameters`.
- **Style**: no Prettier. Match existing style: no semicolons, single quotes, trailing commas, 2 spaces.
- **Tests**: no runner installed.

## Talking to the backend

- Import API types from the `backend` workspace package (`backend/registry`, `backend/data`); never copy them by hand.
- API base: `http://localhost:3333/api/v1`. Every response is wrapped in `{ data: ... }`.
- Opaque access-token auth: `POST /auth/signup` and `POST /auth/login` return `{ data: { user, token } }`; protected routes expect `Authorization: Bearer <token>`.
- VineJS validation errors arrive as `422` with `{ errors: [{ field, message, rule }] }`.
- Centralize API calls in one module (no raw `fetch` in components) that unwraps `data`, attaches the token and normalizes errors.
- The base URL comes from a `VITE_*` variable (`import.meta.env`), never hardcoded.
