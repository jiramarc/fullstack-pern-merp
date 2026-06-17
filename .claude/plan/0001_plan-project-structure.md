# Plan: Project Structure

## Overview

Bun monorepo hosting 6 Express microservices and a React/Vite frontend. All services share a common code package (`@merp/shared`). No code is shared via HTTP at dev-time — only through the workspace package.

---

## Directory Layout

```
fullstack-pern-merp/
├── package.json                  # root workspace config
├── tsconfig.base.json            # shared TS compiler options
├── biome.json                    # linting + formatting (project-wide)
├── docker-compose.yml
├── docker-compose.override.yml   # dev hot-reload mounts
├── .env.example                  # documents all env vars (committed)
├── app/
│   ├── server/
│   │   ├── shared/               # @merp/shared workspace package
│   │   │   ├── package.json
│   │   │   ├── tsconfig.json
│   │   │   └── src/
│   │   │       ├── types/        # shared TypeScript types
│   │   │       ├── constants/    # permission keys, event names, etc.
│   │   │       ├── errors/       # AppError base + typed subclasses
│   │   │       └── utils/        # runningNumber, jwt, pagination helpers
│   │   ├── iam/                  # @merp/iam  (port 3001)
│   │   ├── inventory/            # @merp/inventory  (port 3005)
│   │   ├── procurement/          # @merp/procurement  (port 3002)
│   │   ├── sales/                # @merp/sales  (port 3003)
│   │   ├── finance/              # @merp/finance  (port 3006)
│   │   └── notification/         # @merp/notification  (port 3004)
│   └── web/                      # @merp/web  (port 5173)
│       ├── package.json
│       └── src/
└── .claude/
    └── plan/
```

Each service under `app/server/<service>/` follows this internal layout:

```
<service>/
├── package.json
├── tsconfig.json
├── Dockerfile
├── .env.example
├── src/
│   ├── index.ts          # Bun entry: starts Express + Redis consumers
│   ├── app.ts            # Express app factory (no listen here)
│   ├── config.ts         # reads process.env, exports typed config object
│   ├── db/
│   │   ├── client.ts     # pg Pool singleton
│   │   ├── migrations/   # YYYYMMDDHHMMSS_description.sql files
│   │   └── seed.ts       # dev seed data
│   ├── routes/           # one file per resource (vendors.ts, po.ts, etc.)
│   ├── middleware/        # auth.ts, error.ts, validate.ts
│   ├── services/          # business logic (no Express types here)
│   ├── events/
│   │   ├── publishers/   # Redis Streams publish helpers
│   │   └── consumers/    # Redis Streams consumer group handlers
│   └── jobs/             # croner scheduled jobs
└── tests/
```

---

## Bun Workspace Config

**`package.json` (root)**

```json
{
  "name": "merp",
  "private": true,
  "workspaces": [
    "app/server/shared",
    "app/server/iam",
    "app/server/inventory",
    "app/server/procurement",
    "app/server/sales",
    "app/server/finance",
    "app/server/notification",
    "app/web"
  ],
  "scripts": {
    "dev": "docker compose up --build",
    "lint": "biome check .",
    "format": "biome format --write ."
  }
}
```

Each service `package.json`:

```json
{
  "name": "@merp/iam",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "bun --hot src/index.ts",
    "start": "bun src/index.ts",
    "migrate": "bun src/db/migrate.ts"
  },
  "dependencies": {
    "@merp/shared": "workspace:*",
    "express": "^4",
    "pg": "^8",
    "ioredis": "^5",
    "zod": "^3"
  }
}
```

---

## `@merp/shared` Package

**`app/server/shared/src/types/`**
- `jwt.ts` — `JwtPayload` interface (`userId`, `orgId`, `role`, `permissions`)
- `events.ts` — Redis Stream event payload types for every event (e.g., `SoDeliveredPayload`, `InvoicePaidPayload`)
- `pagination.ts` — `PaginatedResponse<T>`, `PaginationQuery`
- `api.ts` — `ApiResponse<T>`, `ApiError` response shape

**`app/server/shared/src/constants/`**
- `permissions.ts` — all permission strings as `const` (e.g., `SALES_ORDERS_READ = 'sales:orders:read.*'`)
- `events.ts` — all Redis Stream event name strings (e.g., `SO_DELIVERED = 'so.delivered'`)
- `roles.ts` — role name constants

**`app/server/shared/src/errors/`**
- `AppError.ts` — base class with `statusCode`, `code`, `message`
- `NotFoundError.ts`, `ForbiddenError.ts`, `ValidationError.ts`, `ConflictError.ts`

**`app/server/shared/src/utils/`**
- `runningNumber.ts` — format string parser and sequence renderer
- `jwt.ts` — `signAccessToken()`, `signRefreshToken()`, `verifyToken()` (wraps `jose`)
- `pagination.ts` — `parsePaginationQuery()`, `buildPaginatedResponse()`
- `asyncHandler.ts` — Express async route wrapper

---

## TypeScript Config

**`tsconfig.base.json` (root)**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "skipLibCheck": true
  }
}
```

Each service `tsconfig.json`:

```json
{
  "extends": "../../../tsconfig.base.json",
  "compilerOptions": {
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src"]
}
```

---

## Environment Variables

- One `.env` file per service at `app/server/<service>/.env` (gitignored)
- One `.env.example` per service committed with all keys documented (values blank or non-secret defaults)
- Docker Compose injects via `env_file:` (see `0002_plan-docker-compose.md`)

Minimum env vars every service needs:

```
NODE_ENV=development
PORT=300X
DATABASE_URL=postgres://merp:merp@db-<service>:5432/merp_<service>
REDIS_URL=redis://redis:6379
JWT_SECRET=<shared secret>
```

Additional service-specific vars documented in each service's `.env.example`.

---

## Linting & Formatting

Use **Biome** (replaces ESLint + Prettier, Bun-friendly, zero-config for most rules):

**`biome.json` (root)**

```json
{
  "$schema": "https://biomejs.dev/schemas/1.9.0/schema.json",
  "organizeImports": { "enabled": true },
  "linter": {
    "enabled": true,
    "rules": { "recommended": true }
  },
  "formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2
  }
}
```

---

## Database Migrations

Use **raw SQL files** executed by a lightweight Bun script — no ORM migration runner dependency.

- Migration files: `src/db/migrations/YYYYMMDDHHMMSS_description.sql`
- Migration runner: `src/db/migrate.ts` — reads all `.sql` files in order, tracks applied migrations in a `_migrations` table
- Run via `bun run migrate` before starting the service (or on container startup in a Docker `CMD` chain)
- No down migrations — forward-only; rollbacks via a new migration

`_migrations` table (auto-created on first run):

```sql
CREATE TABLE IF NOT EXISTS _migrations (
  filename TEXT PRIMARY KEY,
  applied_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```
