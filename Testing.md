# Testing

## Overview

There are two test suites, each with its own Jest config:

| Suite | Config | Command |
|---|---|---|
| Unit | `jest.unit.config.js` | `npm run test:unit` |
| Integration | `jest.integration.config.js` | `npm run test:integration` |

Both are run from the repository root. All test dependencies live in the root `package.json`. A shared `tsconfig.test.json` covers `common/`, `client/src/`, `server/src/`, and `tests/`, so any test file can import from any of those directories. The `@common/*` path alias is supported.

---

## Unit tests

Unit tests cover pure functions in `common/` and `server/src/`. They have no external dependencies and require no running services.

Test files are co-located with the source they test:

```
common/domain/shoppingCart.ts
common/domain/shoppingCart.test.ts

server/src/domain/checkout.domain.ts
server/src/domain/checkout.domain.test.ts
```

---

## Integration tests

Integration tests live in `tests/integration/` and exercise the full Express application against a real PostgreSQL database.

Each test run does the following:

1. **Creates a fresh database** — drops `heirloomdb_test` if it exists and recreates it
2. **Applies the schema** — runs `db/schema.sql` directly against the test database
3. **Runs the tests**
4. **Drops the database** — `heirloomdb_test` is removed after the suite completes

`db/schema.sql` is the authoritative schema maintained by dbmate. Run `./migrate.sh` against your dev database to keep it up to date before running integration tests.

### Authentication

Protected endpoints use Auth0 in production. When `NODE_ENV=testing` (set automatically by the integration test setup), the auth middleware bypasses JWT validation:

- Requests **with** an `Authorization` header are treated as the test user (`test@heirloom.shop`)
- Requests **without** an `Authorization` header receive a `401` from protected endpoints

This means integration tests can cover both authenticated and unauthenticated scenarios without real tokens.

### Writing integration tests

Add test files to `tests/integration/`. Use the `useApp()` helper from `tests/integration/helpers/setupApp.ts` — it registers `beforeAll`/`afterAll` for app startup and ORM teardown and returns a getter for the app instance:

```typescript
import request from 'supertest';
import { useApp } from './helpers/setupApp';

const getApp = useApp();

it('returns 401 without auth', async () => {
    const res = await request(getApp()).get('/api/me');
    expect(res.status).toBe(401);
});

it('returns user info with auth', async () => {
    const res = await request(getApp())
        .get('/api/me')
        .set('Authorization', 'Bearer test');
    expect(res.status).toBe(200);
});
```

The getter pattern (`getApp()` rather than a bare `app` variable) is necessary because `useApp()` is called at module scope, before `beforeAll` has run and populated the value.

### Seeding test data

Shared seed helpers live in `tests/integration/helpers/seedData.ts`. `seedCategories()` upserts a common category hierarchy used across test files. Call it from a `beforeAll` in any test file that needs categories — it is safe to call from multiple test files because it uses upserts.

For entity data that is specific to a single test file, create entities directly in a `beforeAll` using `getEm()`. **Never hardcode integer primary keys** (e.g. `em.create(Shop, { id: 200, ... })`) — every integer-PK table has a `nextval()`-backed default, so `em.create()` without an explicit `id` is always collision-free. All test files share one database (`heirloomdb_test`) and run serially within a single worker (`maxWorkers: 1` in `jest.integration.config.js`), so hardcoded IDs from different files can and do collide with each other depending on execution order. If a downstream assertion needs the generated value, capture it from the entity after `flush()` (e.g. `const shopId = shop.id;`).

### Schema notes

`globalSetup.ts` strips dbmate psql meta-commands (lines beginning with `\`) from `schema.sql` before applying it via the `pg` client, because those commands are only understood by the `psql` CLI. If the schema fails to apply, check for any new meta-commands that may need to be filtered.
