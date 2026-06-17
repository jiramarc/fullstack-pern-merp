# Plan: Docker Compose

## Overview

Single `docker-compose.yml` orchestrates all infrastructure: 6 PostgreSQL databases, 1 Redis, 1 Nginx reverse proxy, and 6 service containers. Development adds `docker-compose.override.yml` for hot-reload volume mounts.

---

## Services Summary

| Container          | Image                 | Internal Port | Exposed to Host     |
| ------------------ | --------------------- | ------------- | ------------------- |
| `nginx`            | nginx:alpine          | 80            | **80**              |
| `web`              | node:22-alpine (Vite) | 5173          | **5173** (dev only) |
| `svc-iam`          | bun:1                 | 3001          | —                   |
| `svc-inventory`    | bun:1                 | 3005          | —                   |
| `svc-procurement`  | bun:1                 | 3002          | —                   |
| `svc-sales`        | bun:1                 | 3003          | —                   |
| `svc-finance`      | bun:1                 | 3006          | —                   |
| `svc-notification` | bun:1                 | 3004          | —                   |
| `db-iam`           | postgres:17-alpine    | 5432          | —                   |
| `db-inventory`     | postgres:17-alpine    | 5432          | —                   |
| `db-procurement`   | postgres:17-alpine    | 5432          | —                   |
| `db-sales`         | postgres:17-alpine    | 5432          | —                   |
| `db-finance`       | postgres:17-alpine    | 5432          | —                   |
| `db-notification`  | postgres:17-alpine    | 5432          | —                   |
| `redis`            | redis:7-alpine        | 6379          | —                   |

Only `nginx` (80) and `web` (5173) are exposed to the host. All service and database ports stay on the internal Docker network.

---

## `docker-compose.yml`

```yaml
name: merp

x-service-defaults: &service-defaults
  restart: unless-stopped
  networks:
    - merp-net

x-db-defaults: &db-defaults
  image: postgres:17-alpine
  restart: unless-stopped
  networks:
    - merp-net
  environment:
    POSTGRES_USER: merp
    POSTGRES_PASSWORD: merp
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U merp"]
    interval: 5s
    timeout: 3s
    retries: 5

services:
  # ── Databases ────────────────────────────────────────────────
  db-iam:
    <<: *db-defaults
    environment:
      POSTGRES_USER: merp
      POSTGRES_PASSWORD: merp
      POSTGRES_DB: merp_iam
    volumes:
      - db-iam-data:/var/lib/postgresql/data

  db-inventory:
    <<: *db-defaults
    environment:
      POSTGRES_USER: merp
      POSTGRES_PASSWORD: merp
      POSTGRES_DB: merp_inventory
    volumes:
      - db-inventory-data:/var/lib/postgresql/data

  db-procurement:
    <<: *db-defaults
    environment:
      POSTGRES_USER: merp
      POSTGRES_PASSWORD: merp
      POSTGRES_DB: merp_procurement
    volumes:
      - db-procurement-data:/var/lib/postgresql/data

  db-sales:
    <<: *db-defaults
    environment:
      POSTGRES_USER: merp
      POSTGRES_PASSWORD: merp
      POSTGRES_DB: merp_sales
    volumes:
      - db-sales-data:/var/lib/postgresql/data

  db-finance:
    <<: *db-defaults
    environment:
      POSTGRES_USER: merp
      POSTGRES_PASSWORD: merp
      POSTGRES_DB: merp_finance
    volumes:
      - db-finance-data:/var/lib/postgresql/data

  db-notification:
    <<: *db-defaults
    environment:
      POSTGRES_USER: merp
      POSTGRES_PASSWORD: merp
      POSTGRES_DB: merp_notification
    volumes:
      - db-notification-data:/var/lib/postgresql/data

  # ── Redis ────────────────────────────────────────────────────
  redis:
    image: redis:7-alpine
    restart: unless-stopped
    networks:
      - merp-net
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  # ── Services ─────────────────────────────────────────────────
  svc-iam:
    <<: *service-defaults
    build:
      context: .
      dockerfile: app/server/iam/Dockerfile
    env_file: app/server/iam/.env
    depends_on:
      db-iam:
        condition: service_healthy
      redis:
        condition: service_healthy

  svc-inventory:
    <<: *service-defaults
    build:
      context: .
      dockerfile: app/server/inventory/Dockerfile
    env_file: app/server/inventory/.env
    depends_on:
      db-inventory:
        condition: service_healthy
      redis:
        condition: service_healthy

  svc-procurement:
    <<: *service-defaults
    build:
      context: .
      dockerfile: app/server/procurement/Dockerfile
    env_file: app/server/procurement/.env
    depends_on:
      db-procurement:
        condition: service_healthy
      redis:
        condition: service_healthy

  svc-sales:
    <<: *service-defaults
    build:
      context: .
      dockerfile: app/server/sales/Dockerfile
    env_file: app/server/sales/.env
    depends_on:
      db-sales:
        condition: service_healthy
      redis:
        condition: service_healthy

  svc-finance:
    <<: *service-defaults
    build:
      context: .
      dockerfile: app/server/finance/Dockerfile
    env_file: app/server/finance/.env
    depends_on:
      db-finance:
        condition: service_healthy
      redis:
        condition: service_healthy

  svc-notification:
    <<: *service-defaults
    build:
      context: .
      dockerfile: app/server/notification/Dockerfile
    env_file: app/server/notification/.env
    depends_on:
      db-notification:
        condition: service_healthy
      redis:
        condition: service_healthy

  # ── Frontend ─────────────────────────────────────────────────
  web:
    <<: *service-defaults
    build:
      context: app/web
      dockerfile: Dockerfile
    ports:
      - "5173:5173"

  # ── Nginx ────────────────────────────────────────────────────
  nginx:
    <<: *service-defaults
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - svc-iam
      - svc-inventory
      - svc-procurement
      - svc-sales
      - svc-finance
      - svc-notification

# ── Networks & Volumes ──────────────────────────────────────────
networks:
  merp-net:
    driver: bridge

volumes:
  db-iam-data:
  db-inventory-data:
  db-procurement-data:
  db-sales-data:
  db-finance-data:
  db-notification-data:
  redis-data:
```

---

## Nginx Config (`nginx/nginx.conf`)

```nginx
events {}

http {
  upstream svc_iam          { server svc-iam:3001; }
  upstream svc_inventory    { server svc-inventory:3005; }
  upstream svc_procurement  { server svc-procurement:3002; }
  upstream svc_sales        { server svc-sales:3003; }
  upstream svc_finance      { server svc-finance:3006; }
  upstream svc_notification { server svc-notification:3004; }

  server {
    listen 80;

    location /api/iam/          { proxy_pass http://svc_iam/; }
    location /api/inventory/    { proxy_pass http://svc_inventory/; }
    location /api/procurement/  { proxy_pass http://svc_procurement/; }
    location /api/sales/        { proxy_pass http://svc_sales/; }
    location /api/finance/      { proxy_pass http://svc_finance/; }
    location /api/notification/ { proxy_pass http://svc_notification/; }

    # Frontend (production — served by Vite build output)
    location / {
      proxy_pass http://web:5173;
    }

    proxy_set_header Host              $host;
    proxy_set_header X-Real-IP         $remote_addr;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
  }
}
```

All service APIs are accessed via `http://localhost/api/<service>/...`. The frontend is served at `http://localhost/`.

---

## `docker-compose.override.yml` (dev hot-reload)

```yaml
services:
  svc-iam:
    command: bun --hot src/index.ts
    volumes:
      - ./app/server/iam/src:/app/app/server/iam/src:ro
      - ./app/server/shared/src:/app/app/server/shared/src:ro

  svc-inventory:
    command: bun --hot src/index.ts
    volumes:
      - ./app/server/inventory/src:/app/app/server/inventory/src:ro
      - ./app/server/shared/src:/app/app/server/shared/src:ro

  svc-procurement:
    command: bun --hot src/index.ts
    volumes:
      - ./app/server/procurement/src:/app/app/server/procurement/src:ro
      - ./app/server/shared/src:/app/app/server/shared/src:ro

  svc-sales:
    command: bun --hot src/index.ts
    volumes:
      - ./app/server/sales/src:/app/app/server/sales/src:ro
      - ./app/server/shared/src:/app/app/server/shared/src:ro

  svc-finance:
    command: bun --hot src/index.ts
    volumes:
      - ./app/server/finance/src:/app/app/server/finance/src:ro
      - ./app/server/shared/src:/app/app/server/shared/src:ro

  svc-notification:
    command: bun --hot src/index.ts
    volumes:
      - ./app/server/notification/src:/app/app/server/notification/src:ro
      - ./app/server/shared/src:/app/app/server/shared/src:ro

  web:
    command: bun run dev --host
    volumes:
      - ./app/web/src:/app/src:ro
```

---

## Service Dockerfile Pattern

Each service Dockerfile follows the same pattern (uses Bun workspace install). Build
context is the repo root (`context: .` in compose), so all `COPY` paths are repo-relative.

```dockerfile
FROM oven/bun:1 AS base
WORKDIR /app

# 1) Manifests + lockfile FIRST (cache-friendly). Copy ALL workspace
#    package.json files so --frozen-lockfile can validate the full graph.
COPY package.json bun.lock ./
COPY app/server/shared/package.json        ./app/server/shared/
COPY app/server/iam/package.json           ./app/server/iam/
COPY app/server/inventory/package.json     ./app/server/inventory/
COPY app/server/procurement/package.json   ./app/server/procurement/
COPY app/server/sales/package.json         ./app/server/sales/
COPY app/server/finance/package.json       ./app/server/finance/
COPY app/server/notification/package.json  ./app/server/notification/
COPY app/web/package.json                  ./app/web/
RUN bun install --frozen-lockfile

# 2) Source: shared + THIS service only
COPY tsconfig.base.json ./
COPY app/server/shared/ ./app/server/shared/
COPY app/server/iam/    ./app/server/iam/

WORKDIR /app/app/server/iam
CMD ["sh", "-c", "bun run migrate && bun run start"]
```

Per service, only the second source `COPY` and the `WORKDIR` change (swap `iam` for the
service name). The manifest block is identical across all six. Trailing slashes on the
manifest `COPY` destinations are required — without them Docker copies the file *as* a file
named after the folder instead of *into* the folder.

### `.dockerignore` (repo root) — required

```dockerignore
node_modules
**/node_modules
.env
**/.env
dist
**/dist
.git
*.log
.DS_Store
```

Keeps host `node_modules` (wrong platform), real `.env` secrets, and `.git` out of the build
context. Without it, `COPY app/server/<svc>/` would drag those into the image.

### Corrections vs original draft

- **`bun.lock`, not `bun.lockb`** — Bun 1.3 emits a text lockfile (`bun.lock`).
- **Copy all 8 workspace manifests** before `bun install --frozen-lockfile` — a frozen install
  validates the whole workspace graph and aborts if members are missing.

---

## Key Decisions

- **One Postgres per service** — no cross-service DB access; enforces service boundary
- **Shared Redis** — Streams (inter-service events) + `SET key NX EX` locks (cron deduplication) on the same instance; separate key namespaces per service
- **Internal-only service ports** — services never expose ports to host; all traffic goes through Nginx
- **`depends_on` with `service_healthy`** — services only start after their DB and Redis pass health checks, avoiding connection errors on boot
- **`env_file:` per service** — each service owns its own `.env`; no shared env file to avoid accidental leakage
- **`web` service deferred to 0010** — its Dockerfile doesn't exist yet, so the `web:` service (compose + override) and nginx's `location /` are commented out until the frontend plan. nginx resolves upstream hostnames at startup and won't boot if `web` is referenced but absent.
- **Plan 0002 is not fully runnable** — the 6 service containers run `bun run migrate && bun run start` but have no `src/index.ts` until their service plans. Verification here = `docker compose config` (syntax) + booting Postgres & Redis (no custom code). App containers come online in 0004+.
