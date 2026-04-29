# Database
## Setup (macOS)
1. Install PostgreSQL:
```
brew install postgresql@18
```
2. Start it as a daemon:
```
brew services start postgresql@18
```
3. Create default user:
```
psql postgres
CREATE ROLE postgres WITH LOGIN SUPERUSER;
```
4. Install dbmate for migrations:
```
brew install dbmate
```
5. Set the environment variable for `DATABASE_URL` to `postgres://postgres@127.0.0.1:5432/heirloomdb?sslmode=disable`
6. Install Beekeeper (GUI): https://www.beekeeperstudio.io/get (recommended)

## Migrations
We use [dbmate](https://github.com/amacneil/dbmate) for the database-first schema migrations.

To make a new migration, run the following from the top-level directory
```
dbmate new [migration_title]
```

This will create a migration script under `db/migrations` with a timestamp prefix that ensures migrations are applied in the order they are created. Each migration script takes the following form:
```
-- migrate:up

-- migrate:down

```
The migration SQL belongs under `-- migrate:up`, and the SQL to roll it back must always be included beneath `-- migrate:down`.

Running `dbmate up` will apply all migration scripts that have not yet been applied to the database. `dbmate rollback` will roll back the most recent migration.

## Models

This application uses MikroORM to interact with the database, primarily via generated TypeScript entities. The following should be run (from the `server` directory) after every schema migration:
```
NODE_ENV=development npx mikro-orm generate-entities --save --path=src/entities
```

## Data Seeding
* `seed_base_data.sql` provides basic required application data for all environments, such as
    * Listing categories
    * Roles/permissions
    * Regions
    * Standard fulfillment and return/exchange policy profiles
* `seed_sample_data.sql` provides realistic sample data for development purposes
* `seed_data.sh` will run both scripts in sequence

## TL;DR
* Install and configure PostgreSQL and dbmate
* Create database-first migrations with `dbmate new [migration_title]` and `dbmate up`
* Run migrations and entity generation with `./migrate.sh`
* Seed data with `./seed_data.sh`

# Application

## Setup (macOS)
1. Download and install [VS Code](https://code.visualstudio.com) and install the suggested plugins (recommended)
2. Download and install [Node](https://nodejs.org/en/download)
3. Install dependencies in both `server` and `client`:
```
npm install
```
4. Retrieve and set the following environment variables:
* GOOGLE_MAPS_API_KEY
* STRIPE_SECRET_KEY
* STRIPE_WEBHOOK_SECRET
* RESEND_API_KEY

## Development Servers
Run the development servers in `server` and `client` with:
```
npm run dev
```
The front-end is hosted at `localhost:8080` and proxies API requests to the `localhost:3000`.

### Payment Processing

In order to test any feature that involves payment processing, Stripe web hooks must be forwarded to the local server. To do this, install the [Stripe CLI](https://docs.stripe.com/stripe-cli/install) and run the following:
```
stripe listen --forward-to localhost:3000/webhooks/stripe
```

# API

The client–server API is built with [ts-rest](https://ts-rest.com), which provides end-to-end type safety by sharing a single contract between the server implementation and the client.

## Contract

The contract is defined in `common/contract.ts` using `initContract()` from `@ts-rest/core`. Each route is described with its HTTP method, path, Zod schemas for path params / query / body, and all possible response status codes and shapes. Routes are grouped into sub-routers by feature area (e.g. `categoryContract`, `listingsContract`, `shopsContract`) and composed into a single `appContract` that is shared by both sides.

TypeScript types for all API response shapes are derived from the Zod schemas via `z.infer<>` and exported from `common/contract.ts` (e.g. `ListingCardData`, `ShopCardData`). These replace any hand-written type files for API data.

## Server

Each feature area has a route file in `server/src/routes/`. Route files call `initServer()` from `@ts-rest/express` and implement each endpoint with `s.router(contract, handlers)`. Handlers return `{ status: 200 as const, body: data }`.

Endpoints that require authentication pass `middleware: [authAndSetUser]` alongside the handler function. This middleware validates the Auth0 JWT and sets `req.userClaims` for use in the handler.

Routes are registered in `server/src/app.ts` via `createExpressEndpoints(contract, router, app)`. The Stripe webhook route is the only route that remains a plain Express handler (it requires raw body parsing and is not part of the public API contract).

## Client

The API client is initialized in `client/src/hooks/useApiClient.ts` using `initClient(appContract, { baseUrl: '', api })`, where `api` is a custom fetch wrapper that:
- Attaches the Auth0 Bearer token to each request
- Silently refreshes the token and retries on a 401 response
- Redirects to the Auth0 login page if a refresh is not possible

This hook returns a typed client that mirrors the contract structure (e.g. `apiClient.listings.getAll()`, `apiClient.shops.getById({ params: { id } })`).

All API calls are wrapped with `callApi()` from `client/src/utils/apiUtils.ts`, which normalises the response into a discriminated union:
```typescript
{ data: T; error: null } | { data: null; error: string }
```
This keeps error handling consistent — callers always check `result.error` before using `result.data`.

# Error Logging

All non-2XX responses and unhandled server exceptions are automatically recorded in the `server_error_log` database table and trigger an alert email to `errors@heirloom.shop`.

## How it works

Two middleware functions in `server/src/app.ts` handle this automatically:

- **Response logger** — registered after `express.json()`, it attaches a `res.on('finish')` listener to every request. When the response is sent with a status code ≥ 400, the request details are logged.
- **Exception handler** — a 4-argument Express error handler registered last (after the SPA fallback). It catches any unhandled exception thrown by a route handler, logs it as a 500, and returns `{ error: 'Internal server error' }` to the client. Express 5 forwards async errors to this handler automatically.

To prevent a single error from producing two log entries, the exception handler sets `res.locals.errorLogged = true` before the response is sent, and the response logger skips logging if that flag is present.

## Explicit logging

The `logError()` function in `server/src/services/error-log.service.ts` can be called directly from any route or service when you need to record an error that doesn't result in a non-2XX response, or to attach richer context:

```typescript
import { logError } from '@server/services/error-log.service';

logError({
    statusCode: 422,
    method: req.method,
    path: req.path,
    message: 'Stripe tax calculation returned unexpected shape',
    requestBody: req.body,
});
```

`logError()` is synchronous from the caller's perspective (returns `void`). The database write and alert email both run in the background and will never throw back at the caller.

## What gets logged

| Field | Description |
|---|---|
| `status_code` | HTTP status code |
| `method` | HTTP method (GET, POST, …) |
| `path` | Request path |
| `message` | Error message or a short description |
| `stack` | Stack trace (populated for unhandled exceptions) |
| `request_body` | Parsed JSON request body, if present |
| `request_query` | Query string parameters |
| `created_at` | Timestamp (set automatically by the database) |

The table has no foreign keys so an insert can never fail due to referential integrity constraints.
