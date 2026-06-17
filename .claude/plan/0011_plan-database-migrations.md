# Plan: Database Migrations

## Overview

All 6 services use the same migration strategy: raw `.sql` files with `-- up` / `-- down` section markers, executed by a shared Bun script in `@merp/shared`. No ORM migration runner. Each service only provides its `DATABASE_URL` and migrations folder path.

---

## Migration File Format

Each migration is a **single `.sql` file** split into two labeled sections:

```sql
-- up
CREATE TABLE users (
  id           UUID        PRIMARY KEY DEFAULT gen_random_uuid(),
  email        TEXT        NOT NULL UNIQUE,
  password_hash TEXT       NOT NULL,
  full_name    TEXT        NOT NULL,
  created_at   TIMESTAMP   NOT NULL DEFAULT now(),
  updated_at   TIMESTAMP   NOT NULL DEFAULT now()
);

-- down
DROP TABLE users;
```

Rules:
- `-- up` and `-- down` are the exact section markers (no extra characters)
- Everything between `-- up` and `-- down` is the forward migration
- Everything after `-- down` is the rollback
- One logical change per file (create a table, add a column, add an index)
- Never rename or edit an applied migration — create a new file to amend

---

## Migration File Naming

```
src/db/migrations/YYYYMMDDHHMMSS_description.sql
```

Examples:
```
20250101120000_create_users.sql
20250102090000_create_organizations.sql
20250115143000_add_refresh_tokens.sql
20250120110000_add_account_audits.sql
```

Files are applied in lexicographic order — the timestamp prefix guarantees correct ordering.

---

## `_migrations` Tracking Table

Auto-created by the runner on first execution:

```sql
CREATE TABLE IF NOT EXISTS _migrations (
  filename   TEXT        PRIMARY KEY,
  applied_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

- A row is inserted after each successful `up` execution
- The row is deleted after each successful `down` execution
- `applied_at` is used to determine rollback order (most recent first)

---

## Migration Runner (`@merp/shared`)

Lives at `app/server/shared/src/db/migrate.ts`:

```ts
import { Pool } from 'pg'
import { readdir, readFile } from 'fs/promises'
import { join } from 'path'

function parseSections(sql: string): { up: string; down: string } {
  const upMatch = sql.match(/--\s*up\s*\n([\s\S]*?)(?=--\s*down|$)/i)
  const downMatch = sql.match(/--\s*down\s*\n([\s\S]*)/i)
  if (!upMatch) throw new Error('Migration file missing -- up section')
  if (!downMatch) throw new Error('Migration file missing -- down section')
  return { up: upMatch[1].trim(), down: downMatch[1].trim() }
}

async function getApplied(pool: Pool): Promise<{ filename: string; applied_at: Date }[]> {
  const { rows } = await pool.query<{ filename: string; applied_at: Date }>(
    'SELECT filename, applied_at FROM _migrations ORDER BY applied_at ASC'
  )
  return rows
}

export async function runMigrations(
  databaseUrl: string,
  migrationsDir: string,
  direction: 'up' | 'down' = 'up',
  steps = 1
) {
  const pool = new Pool({ connectionString: databaseUrl })

  await pool.query(`
    CREATE TABLE IF NOT EXISTS _migrations (
      filename   TEXT        PRIMARY KEY,
      applied_at TIMESTAMPTZ NOT NULL DEFAULT now()
    )
  `)

  if (direction === 'up') {
    const applied = new Set((await getApplied(pool)).map(r => r.filename))
    const files = (await readdir(migrationsDir)).filter(f => f.endsWith('.sql')).sort()
    const pending = files.filter(f => !applied.has(f))

    if (pending.length === 0) {
      console.log('[migrate] No pending migrations.')
      await pool.end()
      return
    }

    for (const file of pending) {
      const sql = await readFile(join(migrationsDir, file), 'utf8')
      const { up } = parseSections(sql)
      const client = await pool.connect()
      try {
        await client.query('BEGIN')
        await client.query(up)
        await client.query('INSERT INTO _migrations (filename) VALUES ($1)', [file])
        await client.query('COMMIT')
        console.log(`[migrate] Applied: ${file}`)
      } catch (err) {
        await client.query('ROLLBACK')
        console.error(`[migrate] Failed on up: ${file}`, err)
        throw err
      } finally {
        client.release()
      }
    }
  }

  if (direction === 'down') {
    const applied = await getApplied(pool)
    const toRevert = applied.slice(-steps).reverse()  // most recent first

    if (toRevert.length === 0) {
      console.log('[migrate] Nothing to revert.')
      await pool.end()
      return
    }

    for (const { filename } of toRevert) {
      const sql = await readFile(join(migrationsDir, filename), 'utf8')
      const { down } = parseSections(sql)
      const client = await pool.connect()
      try {
        await client.query('BEGIN')
        await client.query(down)
        await client.query('DELETE FROM _migrations WHERE filename = $1', [filename])
        await client.query('COMMIT')
        console.log(`[migrate] Reverted: ${filename}`)
      } catch (err) {
        await client.query('ROLLBACK')
        console.error(`[migrate] Failed on down: ${filename}`, err)
        throw err
      } finally {
        client.release()
      }
    }
  }

  await pool.end()
}
```

Each migration runs inside a transaction. On failure the runner rolls back and throws — the process exits non-zero.

---

## Per-Service Entry Point

Each service has `src/db/migrate.ts`:

```ts
// app/server/iam/src/db/migrate.ts
import { runMigrations } from '@merp/shared/db/migrate'
import { join } from 'path'

const direction = (process.argv[2] as 'up' | 'down') ?? 'up'
const steps = parseInt(process.argv[3] ?? '1', 10)

await runMigrations(
  process.env.DATABASE_URL!,
  join(import.meta.dir, 'migrations'),
  direction,
  steps
)
```

`package.json` scripts:

```json
{
  "scripts": {
    "migrate":      "bun src/db/migrate.ts up",
    "migrate:down": "bun src/db/migrate.ts down"
  }
}
```

---

## CLI Usage

```bash
# Apply all pending migrations (used in Docker startup)
bun run migrate

# Revert the last 1 migration (default)
bun run migrate:down

# Revert the last 3 migrations
bun src/db/migrate.ts down 3

# Check what's been applied (psql shortcut)
psql $DATABASE_URL -c "SELECT filename, applied_at FROM _migrations ORDER BY applied_at;"
```

---

## Docker Startup

The Dockerfile `CMD` only runs `up` — down is a manual developer operation:

```dockerfile
CMD ["sh", "-c", "bun run migrate && bun run start"]
```

If migrations fail, the container exits immediately (non-zero). Docker Compose will not start dependent services.

---

## Seeding (Dev Only)

Each service has `src/db/seed.ts` for local development data. Seeds are:
- **Never run automatically** — invoke explicitly: `bun run src/db/seed.ts`
- **Idempotent** — use `INSERT ... ON CONFLICT DO NOTHING`
- **Not tracked** in `_migrations`

Root-level convenience scripts in `package.json`:

```json
{
  "scripts": {
    "seed:iam":          "bun app/server/iam/src/db/seed.ts",
    "seed:inventory":    "bun app/server/inventory/src/db/seed.ts",
    "seed:procurement":  "bun app/server/procurement/src/db/seed.ts",
    "seed:sales":        "bun app/server/sales/src/db/seed.ts",
    "seed:finance":      "bun app/server/finance/src/db/seed.ts",
    "seed:notification": "bun app/server/notification/src/db/seed.ts"
  }
}
```

---

## Destructive Change Pattern

For breaking changes (dropping a column, renaming a table), use a multi-step approach across separate deploys:

1. **Migration A** — add new column / table
2. Deploy + update application code to use new column
3. **Migration B** — backfill / copy data if needed
4. **Migration C** (next release) — drop old column / table

This avoids a single migration that both changes schema and requires the new code simultaneously.

---

## Migrations Per Service

| Service | Migrations path |
|---------|----------------|
| iam | `app/server/iam/src/db/migrations/` |
| inventory | `app/server/inventory/src/db/migrations/` |
| procurement | `app/server/procurement/src/db/migrations/` |
| sales | `app/server/sales/src/db/migrations/` |
| finance | `app/server/finance/src/db/migrations/` |
| notification | `app/server/notification/src/db/migrations/` |

No cross-service migration dependencies — each database is fully independent.
