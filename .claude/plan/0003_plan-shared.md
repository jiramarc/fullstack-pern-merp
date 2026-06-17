# Plan: Shared Package (`@merp/shared`)

## Overview

`@merp/shared` is the single Bun workspace package every service imports. It owns
all **cross-cutting contracts and logic** — the things that must behave identically
across the 6 services: JWT handling, the permission matcher, the Express middleware
stack, the error hierarchy, the Redis Streams publisher/consumer base, the Redis lock,
running-number rendering, pagination, and every inter-service event payload type.

> **Build order:** project-structure (0001) → docker-compose (0002) → **shared (0003)** → iam (0004) → …
> The shared package can only be implemented once the workspace skeleton exists, but
> it must exist before any service, because every service imports stable contracts from it.

### Ownership boundary (what shared does NOT own)

| Concern | Lives in | Why |
|---------|----------|-----|
| `pg` Pool / DB client | each service `src/db/client.ts` | one Postgres per service; no shared DB access |
| Role definitions + `resolvePermissions()` | IAM `src/roles/` (0004) | IAM is the source of truth for roles; resolved set is baked into the JWT |
| Running-number **sequence storage / atomic increment** | each service (DB) | sequence is per-org, per-service, transactional |
| Migration runner | each service `src/db/migrate.ts` | per-service migrations (see 0011) |

> shared owns the **permission *matcher*** (runtime `granted ⊇ required?` check) used by every
> service's auth middleware. IAM owns the **resolver** (`extends`-chain → flat permission list).
> shared owns the running-number **renderer** (pure format → string); the service owns the
> atomic counter that feeds it.

---

## Package Layout

```
app/server/shared/
├── package.json
├── tsconfig.json
└── src/
    ├── index.ts                  # barrel: re-exports public API
    ├── types/
    │   ├── jwt.ts
    │   ├── events.ts
    │   ├── pagination.ts
    │   └── api.ts
    ├── constants/
    │   ├── permissions.ts
    │   ├── events.ts
    │   └── roles.ts
    ├── errors/
    │   ├── AppError.ts
    │   ├── NotFoundError.ts
    │   ├── ForbiddenError.ts
    │   ├── ValidationError.ts
    │   └── ConflictError.ts
    ├── middleware/
    │   ├── auth.ts               # verify access_token cookie → req.user
    │   ├── requirePermission.ts  # uses the permission matcher
    │   ├── error.ts              # central error handler
    │   └── validate.ts           # zod body/query/params validation
    ├── auth/
    │   └── matchPermission.ts    # the wildcard matcher
    ├── redis/
    │   ├── client.ts             # ioredis singleton
    │   ├── publisher.ts          # XADD helper
    │   ├── consumer.ts           # consumer-group base loop
    │   └── lock.ts               # SET NX EX cron lock
    └── utils/
        ├── jwt.ts                # jose sign/verify
        ├── runningNumber.ts      # format parser + renderer
        ├── pagination.ts         # parse + build helpers
        └── asyncHandler.ts
```

**`package.json`**

```json
{
  "name": "@merp/shared",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "exports": { ".": "./src/index.ts" },
  "dependencies": {
    "express": "^4",
    "ioredis": "^5",
    "jose": "^5",
    "zod": "^3"
  }
}
```

> No build step — services import `@merp/shared` source directly via Bun. `exports` points
> at `./src/index.ts`. `tsconfig.json` extends `../../../tsconfig.base.json`.

---

## Types (`types/`)

**`jwt.ts`**
```ts
export interface JwtPayload {
  userId: string;
  orgId: string;
  role: string;
  permissions: string[];   // resolved flat list, baked at login/refresh
}
```

**`api.ts`**
```ts
export interface ApiResponse<T>  { data: T; }
export interface ApiError        { error: { code: string; message: string; details?: unknown }; }
```

**`pagination.ts`**
```ts
export interface PaginationQuery {
  limit: number;           // default 10, max 1000
  offset: number;
  sort?: string;           // column name (validated against an allowlist per endpoint)
  order?: 'asc' | 'desc';
}
export interface PaginatedResponse<T> {
  data: T[];
  pagination: { total: number; limit: number; offset: number };
}
```

**`events.ts`** — one exported interface per inter-service event payload. These are the
contracts producers and consumers agree on. Mirror the event tables in the service plans
(0005–0009). Examples:

```ts
// IAM (0004)
export interface OrgMemberRemovedPayload     { userId: string; orgId: string; removedBy: string; }
export interface OrgMemberRoleChangedPayload { userId: string; orgId: string; oldRole: string; newRole: string; changedBy: string; }
export interface UserCreatedPayload          { userId: string; orgId: string; role: string; createdBy: string; }

// Procurement (0006)
export interface PoReceivedPayload {
  poId: string; runningNumber: string; orgId: string;
  items: { productId: string; quantityReceived: number; unit: string }[];
}

// Sales (0007)
export interface SoConfirmedPayload {
  soId: string; runningNumber: string; orgId: string; warehouseId: string;
  confirmedBy: string; createdBy: string;
  items: { productId: string; quantity: number }[];
}
export interface SoDeliveredPayload {
  soId: string; runningNumber: string; orgId: string; customerId: string; warehouseId: string;
  currency: string; discountPct: number; includedVat: boolean;
  items: { productId: string; quantity: number; unit: string; unitPrice: number; discountPct: number }[];
}
export interface SoCancelledPayload { soId: string; runningNumber: string; orgId: string; cancelledBy: string; createdBy: string; }

// Documents (procurement/sales/inventory daily job)
export interface DocumentExpiringPayload {
  service: string; resource: string; documentId: string;
  orgId: string; expiresAt: string; ownerUserId?: string;
}
```

> Keep the payloads self-contained (no `*.submitted`-style events; consumers act on the
> payload, they don't call back). Add the remaining `qt.*`, `pr.*`, `po.*`, `invoice.*`,
> `payment.*` payload types as their services are built — the file grows over plans 0006–0008.

---

## Constants (`constants/`)

**`events.ts`** — event-name string constants (the Redis Stream keys / message `type`):
```ts
export const EVENTS = {
  ORG_MEMBER_REMOVED: 'org_member.removed',
  USER_CREATED: 'user.created',
  PO_RECEIVED: 'po.received',
  SO_CONFIRMED: 'so.confirmed',
  SO_DELIVERED: 'so.delivered',
  SO_CANCELLED: 'so.cancelled',
  DOCUMENT_EXPIRING: 'document.expiring',
  // … extend per service plan
} as const;
export type EventName = (typeof EVENTS)[keyof typeof EVENTS];
```

**`permissions.ts`** — canonical permission **strings**, imported by IAM role files and by
each service's `requirePermission()` call sites. (IAM owns how roles *compose* them; shared
owns the string constants so producers and checkers never drift.) Grammar:
`<service>:<resource>:<action>.<scope>`.

**`roles.ts`** — role-name constants (`SUPER_ADMIN = 'super_admin'`, …) used for validation.

---

## Permission Matcher (`auth/matchPermission.ts`)

The piece referenced but never specified in the IAM plan. A user's JWT carries a resolved
flat `permissions[]`. A route requires a single permission like `sales:customers:update.by_org`.
The matcher answers: **does any granted permission satisfy the required one?**

Rules:
- Segments: `service:resource:action.scope`. `service` and `resource` must match exactly.
- `action`: granted `*` matches any required action.
- `scope`: granted `*` matches any scope; otherwise scopes must be equal.
- **Scope superset**: `*` ⊃ `by_org` ⊃ (`own` | `assigned`). A granted `read.*` satisfies a
  required `read.own` (the IAM plan's "redundant but harmless" note). The matcher returns the
  **effective scope** so the service can apply the right row filter.

```ts
type Scope = '*' | 'by_org' | 'own' | 'assigned';

export interface MatchResult { allowed: boolean; scope?: Scope; }

// required: e.g. 'sales:customers:update' (NO scope — caller asks "can they update at all,
// and at what scope?"). granted: the user's permission array.
export function matchPermission(granted: string[], required: string): MatchResult {
  const [rService, rResource, rAction] = required.split(/[:.]/); // action only, no scope
  let best: Scope | undefined;
  const rank: Record<Scope, number> = { own: 1, assigned: 1, by_org: 2, '*': 3 };
  for (const g of granted) {
    const [gService, gResource, gAction, gScope] = g.split(/[:.]/) as [string,string,string,Scope];
    if (gService !== rService || gResource !== rResource) continue;
    if (gAction !== '*' && gAction !== rAction) continue;
    if (best === undefined || rank[gScope] > rank[best]) best = gScope;
  }
  return best === undefined ? { allowed: false } : { allowed: true, scope: best };
}
```

> The route handler then translates `scope` into a SQL `WHERE` fragment: `*` → no filter,
> `by_org` → `org_id = $orgId`, `own` → `created_by = $userId`, `assigned` →
> `assigned_to = $userId` (or the parent-assigned variant per the IAM scope note).

---

## Middleware (`middleware/`)

**`auth.ts`** — reads the `access_token` httpOnly cookie, verifies it with `verifyToken()`,
attaches `req.user: JwtPayload`. 401 on missing/invalid/expired. (Augments
`Express.Request` with `user` via a `declare global` block in shared.)

**`requirePermission.ts`** — factory `requirePermission('sales:customers:update')` →
middleware that runs `matchPermission(req.user.permissions, perm)`, 403 if not allowed,
otherwise stashes the effective `scope` on `req` (e.g. `req.permissionScope`) for the handler.

**`validate.ts`** — `validate({ body?, query?, params? }: ZodSchemas)` → parses & coerces,
throws `ValidationError` (caught by the error middleware) on failure, replaces `req.*` with
the parsed result.

**`error.ts`** — terminal error handler. `AppError` → its `statusCode`/`code`/`message` as
`ApiError`. Unknown errors → 500 `{ code: 'internal_error' }` (message hidden in prod, logged).

---

## Errors (`errors/`)

```ts
export class AppError extends Error {
  constructor(
    public readonly statusCode: number,
    public readonly code: string,    // machine-readable, snake_case
    message: string,
    public readonly details?: unknown,
  ) { super(message); }
}
```
Subclasses set status + code: `NotFoundError` (404 `not_found`), `ForbiddenError`
(403 `forbidden`), `ValidationError` (422 `validation_error`, carries field `details`),
`ConflictError` (409 `conflict`).

---

## Redis (`redis/`)

**`client.ts`** — single `ioredis` instance from `REDIS_URL`. Note: a consumer that blocks
on `XREADGROUP` needs its **own** connection (ioredis blocks the whole connection), so expose
a `duplicate()` helper for consumers; publishers reuse the shared client.

**`publisher.ts`**
```ts
// Publish AFTER the DB transaction commits. payload is JSON-stringified into a single field.
export async function publish<T>(stream: string, type: EventName, payload: T): Promise<string>;
// impl: redis.xadd(stream, '*', 'type', type, 'data', JSON.stringify(payload))
```
> Convention: one stream per producing service (e.g. `stream:sales`), `type` field
> discriminates the event. IAM's audit consumer and others subscribe to the streams they care about.

**`consumer.ts`** — consumer-group base. Handles group creation (`XGROUP CREATE … MKSTREAM`,
ignore `BUSYGROUP`), the `XREADGROUP` loop, JSON parse, dispatch by `type`, `XACK` on success,
and leaves un-acked on throw (retry/▶ pending). Graceful shutdown on SIGTERM.

```ts
export interface ConsumerOptions {
  streams: string[];                 // streams to read
  group: string;                     // e.g. 'iam-audit'
  consumer: string;                  // e.g. `${hostname}-${pid}`
  handlers: Partial<Record<EventName, (payload: any) => Promise<void>>>;
}
export function startConsumer(opts: ConsumerOptions): { stop(): Promise<void> };
```

**`lock.ts`** — `withLock(key, ttlMs, fn)` using `SET key val NX PX ttl`; runs `fn` only if
the lock is acquired, releases via a value-checked DEL. Used by the daily `document.expiring`
cron so it fires once across replicas (referenced in 0005/0006/0007).

---

## Utils (`utils/`)

**`jwt.ts`** — wraps `jose`:
```ts
export function signAccessToken(payload: JwtPayload): Promise<string>;   // exp from JWT_ACCESS_EXPIRES_IN
export function signRefreshToken(claims: { userId: string }): Promise<string>;
export function verifyToken<T = JwtPayload>(token: string): Promise<T>;  // throws on invalid/expired
```
Signing key = `JWT_SECRET` (HS256). Access/refresh TTLs from env (`15m` / `7d`).

**`runningNumber.ts`** — pure renderer. Parses a format like `PR-YYYY-#####` and renders it
with a date and a sequence number. The service supplies the next sequence (atomic, per-org,
reset per the date token — yearly for `YYYY`/`YY`, monthly when `MM` is present).
```ts
export interface RunningNumberFormat { prefix: string; dateToken: 'YYYY'|'YY'|'YYYYMM'|'YYMM'|null; pad: number; }
export function parseFormat(fmt: string): RunningNumberFormat;
// renderRunningNumber('PR-YYYY-#####', new Date('2026-..'), 1) => 'PR-2026-00001'
export function renderRunningNumber(fmt: string, now: Date, seq: number): string;
// helper the service uses to key its sequence counter by reset-period:
export function resetKey(fmt: string, now: Date): string;  // e.g. 'PR:2026' or 'PR:202606'
```

**`pagination.ts`**
```ts
export function parsePaginationQuery(q: unknown, sortAllowlist: string[]): PaginationQuery; // clamps limit 1..1000, default 10
export function buildPaginatedResponse<T>(data: T[], total: number, q: PaginationQuery): PaginatedResponse<T>;
```

**`asyncHandler.ts`** — `asyncHandler(fn)` wraps an async route so rejections hit `next(err)`.

---

## `index.ts` (barrel)

Re-export the public API so services do `import { asyncHandler, requirePermission, AppError, publish, EVENTS } from '@merp/shared'`. Keep internal-only helpers unexported.

---

## Implementation Order (within this plan)

1. `package.json` + `tsconfig.json` + empty `index.ts` (so other packages resolve it)
2. `errors/` (no deps) → `types/` → `constants/`
3. `utils/`: `asyncHandler`, `pagination`, `runningNumber`, `jwt`
4. `auth/matchPermission`
5. `redis/`: `client` → `publisher` → `lock` → `consumer`
6. `middleware/`: `error` → `auth` → `requirePermission` → `validate`
7. `index.ts` barrel + a couple of unit tests for `matchPermission` and `runningNumber`
   (the two with real logic worth pinning down)

---

## Resolved Decisions

- **Permission string source of truth**: shared `constants/permissions.ts` is the single source,
  grouped by service. IAM `roles/` composes full strings from them; route handlers reference them.
  Services and IAM both import from shared — no duplicated vocabulary, typos fail at compile time.
- **Stream naming**: **one stream per producer** (`stream:<service>`) with a `type` field on each
  message discriminating the event (6 streams total). A consumer reads a producer's stream and
  dispatches by `type` via its handlers map; un-handled types are acked/skipped.
- **`matchPermission` signature**: caller passes the action **without** scope
  (`'sales:customers:update'`); returns `{ allowed, scope }`. The route applies `scope` as a SQL
  row filter. Auto-handles scope supersets (`read.*` satisfies `read.own`) in one call.
