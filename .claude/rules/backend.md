---
paths:
  - "backend/**"
---

# Backend (AdonisJS 7)

## Request flow

`start/routes.ts` → middleware (`start/kernel.ts`) → controller (`app/controllers/`) → validator (`app/validators/`) → model (`app/models/`) → transformer (`app/transformers/`) → `serialize()`.

- **Routes**: all under `/api/v1`. Reference controllers through the generated map: `import { controllers } from '#generated/controllers'` and `[controllers.Profile, 'show']`. No lazy controller imports.
- **Auth**: default guard is `api` (opaque access tokens via `DbAccessTokensProvider`). `silent_auth_middleware` runs on every route; actual protection is `.use(middleware.auth())` on the group. `force_json_response_middleware` always forces JSON.
- **Responses**: `providers/api_provider.ts` adds `ctx.serialize()`, which wraps the payload in `{ data: ... }`. Always return `serialize(XTransformer.transform(model))`, never a raw model. Unwrapped: `serialize.withoutWrapping(...)`.
- **Transformers**: `BaseTransformer<Model>` classes with `toObject()` and `this.pick(this.resource, [...])`. Anything outside the `pick` never leaves the server: it is the data-exposure boundary.
- **Validation**: VineJS 4 with `vine.create({...})` (not `vine.compile`), consumed via `request.validateUsing(validator)`. Reuse field builders (`email()`, `password()` in `app/validators/user.ts`) instead of repeating rules. `start/validator.ts` turns every validated date into a Luxon `DateTime`, not a JS `Date`.
- **CORS** (`config/cors.ts`): every origin is allowed in dev; the production allowlist is empty, so a deployed frontend is blocked until origins are added there. The `CORS_ORIGIN` in `.env.example` is read by nothing yet.

## Data model

`database/schema.ts` is **generated** from migrations (`schemaGeneration.enabled` in `config/database.ts`). Models don't declare columns; they extend the generated class:

```ts
export default class User extends compose(UserSchema, withAuthFinder(hash)) { ... }
```

To change the data model: `node ace make:migration <name>` → edit the migration → `node ace migration:run` (regenerates `schema.ts`) → in the model add only relations, mixins, getters and logic. Custom generation rules live in `database/schema_rules.ts`.

## Generated code in `.adonisjs/`

The `indexEntities()` and `generateRegistry()` hooks in `adonisrc.ts` regenerate these when the dev server, tests or build start:

- `server/controllers.ts`: the controller map routes use.
- `client/data.d.ts`: `Data.*` types inferred from transformers, exported to the frontend as `backend/data`.
- `client/registry/`: the Tuyau typed-route registry, exported as `backend/registry`.

Plain `tsc` regenerates nothing, so after adding a controller, route or transformer `pnpm typecheck` reports type errors until you run `pnpm dev:backend` or `pnpm --filter backend test`.

## Imports

Always use the `package.json` subpath imports (`#controllers/*`, `#models/*`, `#validators/*`, `#transformers/*`, `#middleware/*`, `#database/*`, `#generated/*`, `#start/*`, `#config/*`, `#tests/*`…), never relative paths. The map adds the `.js` extension; don't write it.

## Tests (Japa)

- Two suites in `adonisrc.ts`: `unit` (`tests/unit/**/*.spec.ts`, 2s timeout) and `functional` (`tests/functional/**/*.spec.ts`, 30s timeout).
- `tests/bootstrap.ts` registers `apiClient`, `authApiClient` (`.loginAs(user)`), `sessionApiClient` and `dbAssertions`, and types routes with the Tuyau registry.
- Scaffold: `node ace make:test <name> --suite=functional`. Filter: `node ace test --files=<file>`, `--tests="<title>"`, `--failed`, `--watch`.
- **Gotcha**: `config/database.ts` has a single SQLite connection at `tmp/db.sqlite3` with no test override, so functional tests write to **the same DB as the dev server**. Isolate every writing group with `group.each.setup(() => testUtils.db().withGlobalTransaction())` or `testUtils.db().truncate()`.

## Commands

`node ace list:routes`, `node ace make:controller|model|migration|validator|transformer|service <name>`, `node ace migration:run|rollback|fresh`, `node ace env:add`, `node ace repl`.

Check signatures in `node_modules/@adonisjs/*/build/**/*.d.ts` or `node_modules/@vinejs/vine/build/**/*.d.ts`.
