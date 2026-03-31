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

Add test files to `tests/integration/`. The app is initialised once in `beforeAll` and torn down in `afterAll`:

```typescript
import request from 'supertest';
import { createApp } from '../../server/src/app';
import { getORM } from '../../server/src/db';

let app: Awaited<ReturnType<typeof createApp>>;

beforeAll(async () => {
    app = await createApp();
});

afterAll(async () => {
    await getORM().close();
});

it('returns 401 without auth', async () => {
    const res = await request(app).get('/api/me');
    expect(res.status).toBe(401);
});

it('returns user info with auth', async () => {
    const res = await request(app)
        .get('/api/me')
        .set('Authorization', 'Bearer test');
    expect(res.status).toBe(200);
});
```
