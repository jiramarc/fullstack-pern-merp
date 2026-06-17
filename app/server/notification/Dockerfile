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
COPY app/server/shared/       ./app/server/shared/
COPY app/server/notification/ ./app/server/notification/

WORKDIR /app/app/server/notification
CMD ["sh", "-c", "bun run migrate && bun run start"]
