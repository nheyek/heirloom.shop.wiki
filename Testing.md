# Testing

## Setup

Unit tests are configured at the root of the repository using [Jest](https://jestjs.io/) and [ts-jest](https://kulshekhar.github.io/ts-jest/).

The root `package.json` owns the test dependencies. A dedicated `tsconfig.test.json` extends `tsconfig.base.json` and covers `common/`, `client/src/`, and `server/src/`, so tests can import code from any of these directories. The `@common/*` path alias is supported.

## Writing tests

Test files live co-located with the source they test, named `*.test.ts`. For example:

```
common/domain/ShoppingCart.ts
common/domain/ShoppingCart.test.ts
```

## Running tests

From the repository root:

```bash
npm test
```
