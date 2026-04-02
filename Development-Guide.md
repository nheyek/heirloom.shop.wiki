# Database
## Setup (macOS)
1. Install PostgreSQL:
```
brew install postgresql@15
```
2. Start it as a daemon:
```
brew services start postgresql@15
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
