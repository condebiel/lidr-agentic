---
name: backend-endpoint
description: End-to-end recipe for adding or changing a FlowSync API endpoint (migration, model, validator, transformer, controller, route, test). Use when a task adds or changes a backend route.
---

# Add a backend endpoint

Run `node ace` from `backend/` and pnpm scripts from the root. Read `.claude/rules/backend.md` first. Scaffold with `node ace make:*` instead of creating files by hand.

## 1. Data (if needed)

- `node ace make:migration <name>`; write `up()`/`down()` following `database/migrations/*_create_users_table.ts`.
- `node ace migration:run` regenerates `database/schema.ts`.
- `node ace make:model <Name>`, extending the generated `<Name>Schema` from `#database/schema`.

## 2. Input contract

- Validator in `app/validators/<resource>.ts`, reusing existing field builders.

## 3. Output contract

- Transformer in `app/transformers/<resource>_transformer.ts`. Decide what must **not** leave the server (passwords, other users' emails, internal ids).

## 4. Controller

- `node ace make:controller <resource>` with REST methods (`index`, `store`, `show`, `update`, `destroy`).
- Pattern: `const payload = await request.validateUsing(validator)` → logic → `return serialize(XTransformer.transform(...))`.
- Current user: `auth.getUserOrFail()`. If the resource has an owner, check ownership before returning or mutating it.

## 5. Route

- In `start/routes.ts`, inside the `/api/v1` group, with `[controllers.<Name>, '<method>']` and `.use(middleware.auth())` if it needs a session.
- Regenerate `.adonisjs/` (`pnpm dev:backend` or `pnpm --filter backend test`) and check with `node ace list:routes`.

## 6. Test

- `node ace make:test <resource> --suite=functional`, with DB isolation in the group.
- Cover at least: happy path (status and `{ data }` shape), validation (`422`), unauthenticated (`401`) if protected, and access to another user's resource when relevant. Auth: `client.get('/api/v1/...').loginAs(user)`.

## 7. Wrap up

- Run the `check` skill on the backend.
