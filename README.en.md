# Ticketing Warehouse

[简体中文](README.md) | English

An event ticketing and offline analytics warehouse project. It began as a database course project and is being developed into a data engineering and data warehousing portfolio project.

## Current status

Implemented Docker and PostgreSQL, fourteen business and authentication tables, seat reservations, simulated payments, ticket issuance, refunds, a FastAPI API, and user registration and login. A lightweight ticketing website with a blue theme is also available. The transaction flow can be demonstrated through the CLI, HTTP API, or website.
The project includes tracked database migrations, repeatable demo data, a restricted application database account, and concurrency tests using two real PostgreSQL connections.
The offline warehouse is planned for a later stage. The first version does not include ticket scanning or check-in. Payments and refunds are synchronous local simulations; no real money is transferred.

## Quick start

You need Git, a running Docker Desktop installation (or Docker Engine with Compose v2), and network access for the initial image downloads.
You do not need to install Python, PostgreSQL, or psql on the host.

```bash
git clone https://github.com/xiaoyeZh/ticketing-warehouse.git
cd ticketing-warehouse
cp .env.example .env
docker compose up -d --wait --wait-timeout 120 postgres
docker compose run --rm --build db-admin
docker compose run --rm db-admin demo
docker compose --profile workers up -d --wait --wait-timeout 120 api reservation-worker
```

Cloning this private repository requires GitHub authentication. The `main` branch contains the verified API and lightweight frontend, including Simplified Chinese, Traditional Chinese, and English language switching.

Open http://127.0.0.1:8000/ to register or log in, choose a session and seats, place an order, simulate payment, view electronic tickets, and request a refund.
See the [frontend guide](docs/web/06_web.md) for website instructions. Interactive API documentation is available at http://127.0.0.1:8000/docs.

If you already have a `.env` file, keep it rather than copying over it. See `.env.example` for the application password settings; these have already been added to the current local development environment.
The `.env` file holds personal configuration and is excluded from Git and the Docker build context.
Example passwords are for local exploration. Set separate passwords for any shared deployment.

By default, PostgreSQL listens on `127.0.0.1:15432` on the host. If that port is in use, change `POSTGRES_PORT` in `.env`.
The default database name is `ticketing`. Host database clients use the initialization administrator account and its password from `.env`.
Containers connect through `postgres:5432`. The database uses UTC, while the catalog displays session start times in `Asia/Shanghai`.

## Services

| Compose service | Purpose | How it runs |
|---|---|---|
| `postgres` | PostgreSQL 17.11 | Runs by default; persists data in a named volume |
| `api` | Ticketing website, FastAPI API, registration, login, and Swagger documentation | Available at 127.0.0.1:8000 on the host |
| `db-admin` | Database migrations and demo data initialization | Runs on demand with the initialization administrator account |
| `app` | CLI for reservations, simulated payments, refunds, queries, and expiration cleanup | Runs on demand as `ticketing_app` |
| `reservation-worker` | Processes expired orders every five seconds | Optional persistent service in the `workers` profile |
| `tests` | Integration tests in separate temporary databases | Runs on demand |

The Python image is pinned to `3.12.16-slim-bookworm`, with Psycopg 3.2.13.
The application database account cannot create tables, delete transaction records, or change user roles. HTTP order endpoints identify the user from the login token and do not allow callers to supply another user's ID. The CLI remains a local teaching tool.

## Lightweight ticketing website

The home page lists available events and supports session searches and selection of actual seats. My Orders provides a payment countdown, cancellation, simulated payment, electronic tickets, and full-order refunds.
The website uses a blue theme, currently has no brand name or logo, and supports desktop and mobile screens.
A language switcher in the upper-right corner supports Simplified Chinese, Traditional Chinese, and English, including dialogs. The browser remembers the language preference. Event names and user-entered content remain in their original language.
No frontend build, Node.js runtime, or additional container is needed to serve the website. It does not rely on online fonts or icon scripts.
Login credentials are kept only in the current page's memory, so refreshing the page requires logging in again. Logging out revokes the session.

To update the frontend in an existing API deployment:

```bash
docker compose up -d --build --wait --wait-timeout 120 api
```

This frontend update adds no migration and preserves existing data and API endpoints. See the [frontend guide](docs/web/06_web.md) for details.

## HTTP API and authentication

- `/activities`, `/sessions`, and `/sessions/{session_id}/seats` provide public access to available events and seat inventory.
- `/auth/register` registers a regular user; `/auth/login` returns a Bearer token valid for one hour; `/auth/me` returns the current user; `/auth/logout` revokes the current token.
- `/orders` creates an order or lists the caller's orders; `/orders/{order_id}` returns order details.
- `/orders/{order_id}/cancel`, `/payments`, and `/refunds` cancel an order, simulate payment, and request a full-order refund, respectively.
- Order operations require authentication. Another user's order returns 404. Request JSON does not accept extra `user_id` or `role` fields.
- HTTP amounts are strings, such as `"220.00"`. Order creation, payment, and refund requests require UUID request IDs; reuse the original ID when retrying the same request.

Run the complete HTTP demo without installing Python on the host:

```bash
docker compose run --rm --entrypoint python app scripts/api_demo.py --base-url http://api:8000
```

The script registers two demo users with randomized identities and demonstrates payment, refund, and resale. It refunds the final order to release the seats and logs out at the end, without printing passwords or tokens.
Existing CLI users are not automatically assigned passwords, and registration cannot overwrite those accounts. The API demo uses new accounts.
The API binds only to the local host. Change `API_PORT` in `.env` to use a different host port. See the [API guide](docs/api/05_fastapi.md) for endpoints, error codes, and development notes.

To upgrade an existing stage-four environment, keep `.env` and the data volumes:

```bash
docker compose stop reservation-worker
docker compose run --rm --build db-admin
docker compose --profile workers up -d --wait --wait-timeout 120 api reservation-worker
```

## Reservations and cancellations

Run `catalog` first to obtain the actual IDs. Replace the uppercase placeholders below with the numeric IDs from its output:

```bash
docker compose run --rm app reserve --user USER_ID --session SESSION_ID --seats INVENTORY_ID_A INVENTORY_ID_B
docker compose run --rm app order --user USER_ID --order ORDER_ID
docker compose run --rm app cancel --user USER_ID --order ORDER_ID
```

Seat arguments use `session_seat_id`, not the physical `seat_id`.
Reservations last ten minutes by default. Orders can only be placed for published sessions that are on sale and have not started, with an enabled venue and enabled seats.
Every seat in an order must be available; otherwise, the entire reservation is rolled back.
When the same user retries an operation, reuse the original `--request-id` UUID. Changing the session or seat selection requires a new request ID.

For a quick expiration demo, add `--hold-seconds 2` to `reserve`, wait until the deadline has passed, and run:

```bash
docker compose run --rm app expire
```

Start, inspect, or stop automatic cleanup:

```bash
docker compose --profile workers up -d --build reservation-worker
docker compose logs --tail=20 reservation-worker
docker compose stop reservation-worker
```

## Simulated payments and refunds

Create an order first, then pay the total amount shown in the order output. Replace the uppercase placeholders with actual values. Payment and refund operations use separate UUIDs; reuse each operation's original UUID when retrying it.

```bash
docker compose run --rm app pay --user USER_ID --order ORDER_ID --amount ORDER_TOTAL --request-id PAYMENT_UUID
docker compose run --rm app order --user USER_ID --order ORDER_ID
docker compose run --rm app refund --user USER_ID --order ORDER_ID --reason "Plans changed" --request-id REFUND_UUID
```

A successful payment creates one `VALID` electronic ticket per order item and changes its inventory status to `SOLD`.
Full-order refunds are supported before the session starts. On success, tickets become `REFUNDED` and inventory returns to `AVAILABLE`, allowing the seats to be purchased again.
Add `--outcome FAILED` to payment or refund commands to simulate failure. Failed attempts are recorded without changing the order or inventory state. Use a new UUID for a subsequent attempt to succeed.
The `order` output includes payment attempts, tickets, refund attempts, and status history. Inspect the business status when simulating failure: a CLI exit code of 0 means the operation was recorded.
See the [payment and refund guide](docs/database/04_payment_refund.md) for implementation and deployment notes.

To upgrade an existing stage-three environment:

```bash
docker compose stop reservation-worker
docker compose run --rm --build db-admin
docker compose --profile workers up -d --build reservation-worker
```

Keep the existing `.env` and named volumes. Migrations extend the schema and permissions without clearing existing data.

## Migrations and demo data

`db-admin` applies migrations in order and records their checksums in `schema_migration`.
Subsequent runs skip applied versions. Add a new migration to update an existing database; do not modify an already applied migration.
For early local databases where migrations 001 and 002 were applied manually, initialization first validates the known schema, registers those versions, and then applies later migrations without recreating the existing tables.

| Migration | Contents |
|---|---|
| 001 | Users, venues, physical seats, events, and sessions |
| 002 | Session-specific inventory and independent pricing |
| 003 | Orders, order items, status history, and inventory reservation links |
| 004 | Simulated payments, electronic tickets, refunds, and sold inventory ownership |
| 005 | Argon2id login credentials and expiring, revocable sessions |

`db-admin demo` preserves historical sessions and creates or reuses future demo sessions and two regular users.
Repeated runs do not reset existing prices or reservation states. If no future demo session exists, a new one is created.
`seeds/001_ticketing_demo.sql` is an early example with fixed dates, retained for learning. Current reservation demos use dynamically generated future sessions.

## Tests

```bash
docker compose run --rm --build tests
```

Tests create separate `ticketing_test_*` databases and use real database connections to verify transactions, permissions, concurrency, and idempotency. Only those test databases are removed afterward.
Concurrency evidence includes database backend IDs, lock waits, and blocking backend IDs.
Verification logs and local demo results are stored in [docs/verification](docs/verification/).

Frontend development checks require Node.js 22 or later; running the website does not:

```bash
node --check ticketing/web/app.js
node --test tests/js/web.test.mjs tests/js/i18n.test.mjs
```

GitHub Actions runs frontend checks and Docker/PostgreSQL deployment verification on pushes and pull requests.
To reproduce deployment verification locally with fresh configuration and data volumes, run the following command. It additionally requires Python 3.10 or later and uses only the standard library:

```bash
python3 scripts/verify_deployment.py
```

Verification uses a separate Compose project, random ports, and temporary data volumes. It cleans up its own resources afterward and writes reports to `artifacts/deployment/`.
See [automated testing and deployment verification](docs/development/07_ci_deployment.md) for scope, logs, and CI usage.

The early SQL constraint tests can also be run in a development environment through administrator psql. Each test rolls its sample data back at the end:

```bash
docker compose exec -T postgres psql -X -U ticketing_admin -d ticketing -v ON_ERROR_STOP=1 < tests/sql/001_core_tables.sql
docker compose exec -T postgres psql -X -U ticketing_admin -d ticketing -v ON_ERROR_STOP=1 < tests/sql/002_session_seat.sql
```

The input redirection above works on macOS and Linux. On Windows, use `docker compose cp` to copy the SQL file into the container, then run it with `psql -f`.
If you customized the database or administrator name, replace the corresponding psql arguments.

## Persistence and common operations

```bash
docker compose ps
docker compose logs --tail=50 postgres
docker compose exec postgres psql -U ticketing_admin -d ticketing
```

In psql, use `\dt` to list tables, `\d booking_order` to inspect a table, and `\q` to quit.
There are fourteen business and authentication tables, plus the technical table `schema_migration`.
Database files are stored in the `ticketing-warehouse_pg_data` named volume. Recreating containers preserves this data; backups must still be managed separately.
Use `docker compose stop` for routine shutdown. `docker compose down` keeps named volumes, while `down -v` deletes them.
The `POSTGRES_*` initialization account and database settings take effect only when the data volume is first created. Changing `.env` later does not automatically change an existing administrator password.

## Project guides

Each guide starts with an English version, followed by the original Chinese text.

- [Five core tables](docs/database/01_core_tables.md)
- [Session inventory and composite foreign keys](docs/database/02_session_seat.md)
- [Order transactions, two-connection concurrency, and deployment](docs/database/03_booking_transactions.md)
- [Simulated payments, electronic tickets, full-order refunds, and upgrade demos](docs/database/04_payment_refund.md)
- [FastAPI endpoints, login, permissions, and the HTTP demo](docs/api/05_fastapi.md)
- [Lightweight frontend, online ticket purchases, and responsive layouts](docs/web/06_web.md)
- [GitHub Actions, fresh deployment verification, and development stages](docs/development/07_ci_deployment.md)

Verified on macOS with Apple Silicon ARM64 and GitHub Actions Ubuntu 24.04 with AMD64. Other host systems have not been tested.
If the initial download of an official image is interrupted, check the Docker Desktop network or proxy settings and retry the build.

## Local development with Anaconda

The project provides [environment.yml](environment.yml) to create an isolated `ticketing-warehouse` environment with Python 3.12.16 and pinned project dependencies.
The environment has already been created on the current development machine; activate it with `conda activate ticketing-warehouse`.
On another machine, run `conda env create --file environment.yml` from the repository root.
See the [Conda development guide](docs/development/conda.md) for VS Code interpreter selection and local database connection settings.
