# Service Plan — IAM

**Port:** `3001` · **Prefix:** `/api/iam`
**Domain:** Users, organizations, roles, permissions (static JSON), login audit, teams

---

## Project-Level Decisions (shared across all services)

| Concern | Decision |
|---------|----------|
| Database | One PostgreSQL DB per service |
| Auth | JWT validated locally using shared `JWT_SECRET` — no IAM round-trip |
| Async events | Redis Streams (`@merp/shared` redis client) |
| Shared code | `app/server/shared/` as `@merp/shared` Bun workspace package |
| Monorepo | Bun workspaces + Docker Compose |
| API Gateway | Nginx reverse proxy |
| Timestamps | `timestamp` (without timezone) on all tables |
| Settings | Each service has a `settings` table (key TEXT, value TEXT) |

### Port Map
| Service | Port |
|---------|------|
| iam | 3001 |
| procurement | 3002 |
| sales | 3003 |
| notification | 3004 |
| inventory | 3005 |
| finance | 3006 |
| Postgres | 5432 |
| Redis | 6379 |
| Nginx | 80 |
| React (Vite) | 5173 |

---

## Database Schema

> All timestamps: `timestamp` (without timezone). UUIDs as primary keys.

```sql
CREATE TABLE settings (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  key         TEXT NOT NULL UNIQUE,
  value       TEXT NOT NULL,
  description TEXT,
  updated_by  UUID,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);
-- seed:
-- { key: 'auth:access_token_ttl_minutes', value: '15' }
-- { key: 'auth:refresh_token_ttl_days',   value: '7' }
-- { key: 'auth:password_min_length',      value: '8' }
-- { key: 'auth:max_login_attempts',       value: '5' }
-- { key: 'auth:lockout_minutes',          value: '15' }

-- users must be defined before organizations (organizations.created_by references users)
CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  first_name    TEXT,
  last_name     TEXT,
  is_active     BOOLEAN NOT NULL DEFAULT TRUE,
  deleted_at    TIMESTAMP,
  search        TEXT,   -- auto-maintained: email || ' ' || first_name || ' ' || last_name
  created_at    TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE organizations (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name        TEXT NOT NULL,
  is_active   BOOLEAN NOT NULL DEFAULT TRUE,
  created_by  UUID REFERENCES users(id),
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

-- role is a single text value referencing static role JSON files
-- (super_admin | org_admin | org_member | ...). No DB role tables.
CREATE TABLE organization_members (
  org_id      UUID NOT NULL REFERENCES organizations(id),
  user_id     UUID NOT NULL REFERENCES users(id),
  role        TEXT NOT NULL,
  created_by  UUID REFERENCES users(id),
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  PRIMARY KEY (org_id, user_id)
);

CREATE TABLE refresh_tokens (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES users(id),
  org_id      UUID NOT NULL REFERENCES organizations(id),
  token_hash  TEXT UNIQUE NOT NULL,
  expires_at  TIMESTAMP NOT NULL,
  revoked_at  TIMESTAMP,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

-- cross-functional teams; other services reference team_id UUID without a local FK
CREATE TABLE teams (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id      UUID NOT NULL REFERENCES organizations(id),
  name        TEXT NOT NULL,
  description TEXT,
  is_active   BOOLEAN NOT NULL DEFAULT TRUE,
  created_by  UUID NOT NULL REFERENCES users(id),
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE team_members (
  team_id     UUID NOT NULL REFERENCES teams(id),
  user_id     UUID NOT NULL REFERENCES users(id),
  created_by  UUID NOT NULL REFERENCES users(id),
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  PRIMARY KEY (team_id, user_id)
);

-- centralized audit log; IAM consumes events from all services via Redis Streams
-- resource format: <service>:<resource>  e.g. 'iam:users', 'sales:customers', 'procurement:purchase_orders'
-- event is free-text: login | logout | refresh | create | update | delete | submit | approve | ...
CREATE TABLE account_audits (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES users(id),
  event       TEXT NOT NULL,
  resource    TEXT,        -- '<service>:<resource>' format
  target_id   UUID,
  metadata    JSONB,
  ip_address  TEXT,
  user_agent  TEXT,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW()
);
```

---

## Cookie / Token Spec

### Access Token (JWT)
- **Storage:** httpOnly cookie (not Authorization header)
- **Cookie name:** `access_token`
- **Payload:**
  ```json
  {
    "userId": "<uuid>",
    "orgId": "<uuid>",
    "role": "org_admin",
    "permissions": ["iam:users:read.*", "iam:organizations:read.own", "..."]
  }
  ```
- **TTL:** 15 minutes (`JWT_ACCESS_EXPIRES_IN=15m`)
- **Cookie attributes:** `httpOnly=true`, `Secure=true` (prod), `SameSite=Strict`, `Path=/`

### Refresh Token
- **Storage:** httpOnly cookie
- **Cookie name:** `refresh_token`
- **DB:** `refresh_tokens` table stores `token_hash` (bcrypt hash of the raw token)
- **TTL:** 7 days (`JWT_REFRESH_EXPIRES_IN=7d`)
- **Cookie attributes:** same as access token + `Path=/api/iam/auth/refresh` (scope-locked)
- **Rotation:** old token revoked (`revoked_at`) on every refresh, new token issued

### Org Switching
- Login scopes the access token to the user's first org (earliest `created_at` in `organization_members`)
- Client can switch org by calling `POST /auth/refresh` with `{ orgId }` in body — issues a new access token scoped to the requested org (validated that user is a member of that org)

---

## Endpoints

| Method | Path | Auth | Permission |
|--------|------|------|------------|
| POST | /auth/register | public | — (disabled once any user exists) |
| POST | /auth/login | public | — |
| POST | /auth/refresh | refresh cookie only | — |
| POST | /auth/logout | JWT | — |
| GET | /auth/me | JWT | — |
| GET | /users | JWT | `iam:users:read` |
| POST | /users | JWT | `iam:users:create` |
| GET | /users/:id | JWT | `iam:users:read` |
| PATCH | /users/:id | JWT | `iam:users:update` |
| DELETE | /users/:id | JWT | `iam:users:delete` (soft delete) |
| POST | /users/:id/activate | JWT | `iam:users:update` |
| POST | /users/:id/deactivate | JWT | `iam:users:update` |
| GET | /organizations | JWT | `iam:organizations:read` |
| POST | /organizations | JWT | `iam:organizations:create` |
| GET | /organizations/:id | JWT | `iam:organizations:read` |
| PATCH | /organizations/:id | JWT | `iam:organizations:update` |
| DELETE | /organizations/:id | JWT | `iam:organizations:delete` (blocked if active members exist) |
| GET | /organizations/:orgId/members | JWT | `iam:organization_members:read` |
| POST | /organizations/:orgId/members | JWT | `iam:organization_members:create` (body includes `role`) |
| PATCH | /organizations/:orgId/members/:userId | JWT | `iam:organization_members:update` (change `role`) |
| DELETE | /organizations/:orgId/members/:userId | JWT | `iam:organization_members:delete` |
| GET | /teams | JWT | `iam:teams:read` |
| POST | /teams | JWT | `iam:teams:create` |
| GET | /teams/:id | JWT | `iam:teams:read` |
| PATCH | /teams/:id | JWT | `iam:teams:update` |
| DELETE | /teams/:id | JWT | `iam:teams:delete` |
| POST | /teams/:id/activate | JWT | `iam:teams:update` |
| POST | /teams/:id/deactivate | JWT | `iam:teams:update` |
| GET | /teams/:id/members | JWT | `iam:team_members:read` |
| POST | /teams/:id/members | JWT | `iam:team_members:create` |
| DELETE | /teams/:id/members/:userId | JWT | `iam:team_members:delete` |
| GET | /audits | JWT | `iam:account_audits:read` |

---

## List Options

| Endpoint | Allowed filter/sort columns |
|----------|-----------------------------|
| GET /users | `email`, `is_active`, `first_name`, `last_name`, `created_at`, `search` |
| GET /organizations | `name`, `is_active`, `created_at` |
| GET /organizations/:orgId/members | `role`, `created_at` |
| GET /teams | `name`, `is_active`, `org_id`, `created_at` |
| GET /audits | `user_id`, `event`, `resource`, `target_id`, `created_at` |

Default limit: **10** · Max limit: **1000**

---

## Validation Rules

**POST /auth/register** (first-user bootstrap only)
| Field | Type | Required | Rules |
|-------|------|----------|-------|
| email | string | yes | valid email, normalized to lowercase |
| password | string | yes | min 8 chars, 1 uppercase, 1 number |
| first_name | string | no | — |
| last_name | string | no | — |
| org_name | string | yes | name of the first organization to create |

**POST /auth/login**
| Field | Type | Rules |
|-------|------|-------|
| email | string | valid email, normalized to lowercase |
| password | string | min 8 chars |

**POST /auth/refresh** (optional body)
| Field | Type | Rules |
|-------|------|-------|
| orgId | UUID | optional; must be an org the user belongs to |

**POST /users**
| Field | Type | Required | Rules |
|-------|------|----------|-------|
| email | string | yes | valid email, lowercase, unique |
| password | string | yes | min 8 chars, 1 uppercase, 1 number |
| first_name | string | no | — |
| last_name | string | no | — |
| org_id | UUID | yes | org the user is immediately added to |
| role | string | yes | valid role name for that org |

---

## Business Rules

1. Deactivated users (`is_active = false`) cannot log in → 401
2. Email is unique across the entire system (not per-org)
3. Cannot delete an org that still has active members → 400
4. A user must belong to at least one org with a role to receive a valid JWT with permissions
5. Access token TTL: `15m` · Refresh token TTL: `7d`
6. Refresh token rotation — old token revoked (`revoked_at`) on every refresh, new token issued
7. Soft deletes on users — set `deleted_at` + `is_active = false`, never hard delete
8. `search` column auto-updated on every user write: `email || ' ' || first_name || ' ' || last_name`
9. `POST /auth/register` is disabled (returns 409) once any user exists in the DB
10. Login scopes the access token to the user's first org (earliest `created_at`); org switching via `POST /auth/refresh` with `orgId`
11. `POST /users` creates the user and adds them to `org_id` with the given `role` in a single transaction; publishes `user.created` event after commit

---

## Roles & Permissions

> **Source of truth for the entire system.** Permissions are resolved at runtime by walking the
> `extends` chain — each role declares only its own delta. The resolved full set is embedded in
> the JWT access token at login/refresh. Individual service plans do not define roles.

Role files: `app/server/iam/src/roles/<role-name>.ts` (TypeScript, imported directly by Bun).

### Hierarchy

```
super_admin          ← flat, no extends (devs/IT only)

org_member           ← universal base (no parent)
  ├── org_admin
  ├── sales_viewer
  │     └── sales_representative
  │           └── sales_coordinator
  │                 └── sales_supervisor
  │                       └── sales_manager
  ├── procurement_viewer
  │     └── procurement_officer
  │           └── procurement_supervisor
  │                 └── procurement_manager
  ├── inventory_viewer
  │     └── inventory_officer
  │           └── inventory_supervisor
  │                 └── inventory_manager
  └── finance_viewer
        └── finance_officer
              └── finance_supervisor
                    └── finance_manager
```

### Permission Resolver

```ts
// roles/types.ts
export interface RoleDefinition {
  extends?: string | string[];  // parent role(s)
  permissions: string[];        // own permissions only (the delta)
}

// roles/index.ts
export function resolvePermissions(roleName: string, visited = new Set<string>()): string[] {
  if (visited.has(roleName)) throw new Error(`Circular role dependency: ${roleName}`);
  visited.add(roleName);
  const role = ROLES[roleName];
  if (!role) throw new Error(`Unknown role: ${roleName}`);
  const parents = role.extends
    ? (Array.isArray(role.extends) ? role.extends : [role.extends])
    : [];
  const inherited = parents.flatMap(p => resolvePermissions(p, new Set(visited)));
  return [...new Set([...inherited, ...role.permissions])];
}
```

> **Permission grammar:** `<service>:<resource>:<action>.<scope>`
>
> Action values:
> - `read` — fetch/list records
> - `create` — create new records
> - `update` — edit existing records (excludes special state transitions)
> - `delete` — remove records
> - `approve` — approve a record (distinct state transition)
> - `reject` — reject a record (distinct state transition)
> - `cancel` — cancel a record (distinct state transition)
> - `send` — send a document to an external party (e.g. quotation to customer)
> - `convert` — convert a record into another type (e.g. quotation → sales order)
> - `confirm` — confirm a record (distinct state transition, e.g. sales order confirmation)
> - `ship` — mark a record as shipped
> - `deliver` — mark a record as delivered
> - `deactivate` — deactivate a record (record remains but is inactive)
> - `activate` — re-activate a previously deactivated record
> - `assign` — change the `assigned_to` field on a record (distinct from general `update`)
>
> Scope values:
> - `*` — all records, no restriction
> - `own` — records where `created_by = $user.userId` (or `user_id = $user.userId`)
> - `by_org` — records where `org_id = $user.orgId`
> - `assigned` — records where `assigned_to = $user.userId`, or child records whose parent has `assigned_to = $user.userId` (e.g. customer_addresses scoped by `customers.assigned_to`)
>
> **Scope override note:** when a parent declares `read.own` and a child adds `read.*`, both
> appear in the resolved array. The permission matcher must treat `read.*` as a superset —
> `read.own` is redundant but harmless. Same applies to `by_org` vs `*`.

---

### Role Definitions (own permissions — the delta only)

**`super_admin`** — no `extends` (devs/IT only)
```ts
permissions: [
  'iam:users:*.*',
  'iam:organizations:*.*',
  'iam:organization_members:*.*',
  'iam:teams:*.*',
  'iam:team_members:*.*',
  'iam:account_audits:read.*',
  'notification:notifications:*.*',
  'notification:announcements:*.*',
  'notification:push_subscriptions:*.*',
  'procurement:vendors:*.*',
  'procurement:vendor_addresses:*.*',
  'procurement:vendor_contacts:*.*',
  'procurement:vendor_documents:*.*',
  'procurement:vendor_payment_terms:*.*',
  'procurement:purchase_requests:*.*',
  'procurement:purchase_request_items:*.*',
  'procurement:purchase_orders:*.*',
  'procurement:purchase_order_items:*.*',
  'sales:customers:*.*',
  'sales:customer_addresses:*.*',
  'sales:customer_contacts:*.*',
  'sales:customer_documents:*.*',
  'sales:customer_payment_terms:*.*',
  'sales:quotations:*.*',
  'sales:quotation_items:*.*',
  'sales:sales_orders:*.*',
  'sales:sales_order_items:*.*',
  'inventory:product_categories:*.*',
  'inventory:products:*.*',
  'inventory:product_specifications:*.*',
  'inventory:product_documents:*.*',
  'inventory:product_batches:*.*',
  'inventory:warehouses:*.*',
  'inventory:stock_levels:*.*',
  'inventory:stock_movements:*.*',
  'inventory:stock_reservations:*.*',
  'finance:invoices:*.*',
  'finance:invoice_items:*.*',
  'finance:payments:*.*',
  'finance:credit_notes:*.*',
  'finance:expense_claims:*.*',
  'finance:expense_payments:*.*',
]
```

**`org_member`** — no `extends` (universal base)
```ts
permissions: [
  'iam:users:read.own',
  'iam:users:update.own',
  'iam:teams:read.by_org',
  'iam:team_members:read.by_org',
  'notification:notifications:read.own',
  'notification:notifications:update.own',
  'notification:notifications:delete.own',
  'notification:announcements:read.by_org',
  'notification:push_subscriptions:create.own',
  'notification:push_subscriptions:read.own',
  'notification:push_subscriptions:delete.own',
]
```

**`org_admin`** — extends `org_member`
```ts
permissions: [
  'iam:users:read.*',
  'iam:organizations:read.own',
  'iam:organizations:update.own',
  'iam:organization_members:*.by_org',
  'notification:notifications:read.by_org',
  'notification:announcements:create.by_org',
  'notification:announcements:update.by_org',
  'notification:announcements:delete.by_org',
  'notification:push_subscriptions:read.by_org',
]
```

---

**`sales_viewer`** — extends `org_member`
```ts
permissions: [
  'sales:customers:read.by_org',
  'sales:customer_addresses:read.by_org',
  'sales:customer_contacts:read.by_org',
  'sales:customer_documents:read.by_org',
  // no customer_payment_terms read — sensitive; reps see assigned, coordinators+ see by_org
  'sales:quotations:read.*',
  'sales:quotation_items:read.*',
  'sales:sales_orders:read.*',
  'sales:sales_order_items:read.*',
  'inventory:products:read.*',
  'inventory:product_specifications:read.*',
  'inventory:product_batches:read.*',
  'inventory:product_documents:read.*',
]
```

**`sales_representative`** — extends `sales_viewer`
```ts
permissions: [
  // Customers — create new, update/manage only assigned
  'sales:customers:create.*',
  'sales:customers:update.assigned',
  'sales:customer_addresses:create.assigned',
  'sales:customer_addresses:update.assigned',
  'sales:customer_addresses:delete.assigned',
  'sales:customer_contacts:create.assigned',
  'sales:customer_contacts:update.assigned',
  'sales:customer_contacts:delete.assigned',
  'sales:customer_documents:create.assigned',
  'sales:customer_documents:update.assigned',
  'sales:customer_documents:delete.assigned',
  'sales:customer_payment_terms:read.assigned',
  // Quotations — create, update own, send own
  'sales:quotations:create.*',
  'sales:quotations:update.own',
  'sales:quotations:send.own',
  'sales:quotation_items:create.*',
  'sales:quotation_items:update.*',
  'sales:quotation_items:delete.*',
  // Sales orders — create, update own
  'sales:sales_orders:create.*',
  'sales:sales_orders:update.own',
  'sales:sales_order_items:create.*',
  'sales:sales_order_items:update.*',
  'sales:sales_order_items:delete.*',
]
```

**`sales_coordinator`** — extends `sales_representative`
```ts
permissions: [
  // Customers — wider than rep's .assigned
  'sales:customers:update.by_org',
  'sales:customer_addresses:create.by_org',
  'sales:customer_addresses:update.by_org',
  'sales:customer_addresses:delete.by_org',
  'sales:customer_contacts:create.by_org',
  'sales:customer_contacts:update.by_org',
  'sales:customer_contacts:delete.by_org',
  'sales:customer_documents:create.by_org',
  'sales:customer_documents:update.by_org',
  'sales:customer_documents:delete.by_org',
  'sales:customer_payment_terms:read.by_org',
  // Quotations — wider scope + additional state transitions
  'sales:quotations:update.by_org',
  'sales:quotations:send.by_org',
  'sales:quotations:convert.by_org',
  // Sales orders — wider scope + process/ship/deliver
  'sales:sales_orders:update.by_org',
  'sales:sales_orders:process.by_org',
  'sales:sales_orders:ship.by_org',
  'sales:sales_orders:deliver.by_org',
]
```

**`sales_supervisor`** — extends `sales_coordinator`
```ts
permissions: [
  'sales:quotations:approve.by_org',  // supervisors+ can approve quotations
  'sales:quotations:reject.by_org',   // supervisors+ can reject quotations
  'sales:quotations:cancel.by_org',   // supervisors+ can cancel quotations
  'sales:customers:assign.by_org',    // supervisors+ can reassign customers between reps
]
```

**`sales_manager`** — extends `sales_supervisor`
```ts
permissions: [
  // Customers — deactivate only (hard delete not allowed per business rules)
  'sales:customers:deactivate.by_org',
  // Sales orders — confirm and cancel (ship/deliver inherited from coordinator)
  'sales:sales_orders:confirm.by_org',
  'sales:sales_orders:cancel.by_org',
]
```

---

**`procurement_viewer`** — extends `org_member`
```ts
permissions: [
  'procurement:vendors:read.by_org',
  'procurement:vendor_addresses:read.by_org',
  'procurement:vendor_contacts:read.by_org',
  'procurement:vendor_documents:read.by_org',
  'procurement:vendor_payment_terms:read.by_org',
  'procurement:purchase_requests:read.by_org',
  'procurement:purchase_request_items:read.by_org',
  'procurement:purchase_orders:read.by_org',
  'procurement:purchase_order_items:read.by_org',
  'inventory:products:read.by_org',
]
```

**`procurement_officer`** — extends `procurement_viewer`
```ts
permissions: [
  'procurement:vendors:create.by_org',
  'procurement:vendors:update.by_org',
  'procurement:vendor_addresses:create.by_org',
  'procurement:vendor_addresses:update.by_org',
  'procurement:vendor_contacts:create.by_org',
  'procurement:vendor_contacts:update.by_org',
  'procurement:vendor_documents:create.by_org',
  'procurement:vendor_documents:update.by_org',
  'procurement:vendor_payment_terms:create.by_org',
  'procurement:vendor_payment_terms:update.by_org',
  'procurement:purchase_requests:create.by_org',
  'procurement:purchase_requests:update.by_org',
  'procurement:purchase_request_items:*.by_org',
  'procurement:purchase_orders:create.by_org',
  'procurement:purchase_orders:update.by_org',
  'procurement:purchase_order_items:*.by_org',
]
```

**`procurement_supervisor`** — extends `procurement_officer`
```ts
permissions: [
  'procurement:purchase_requests:approve.by_org',
  'procurement:purchase_requests:reject.by_org',
  'procurement:purchase_requests:cancel.by_org',
  'procurement:purchase_orders:approve.by_org',
  'procurement:purchase_orders:reject.by_org',
  'procurement:purchase_orders:cancel.by_org',
]
```

**`procurement_manager`** — extends `procurement_supervisor`
```ts
permissions: [
  'procurement:vendors:deactivate.by_org',
  'procurement:vendor_addresses:delete.by_org',
  'procurement:vendor_contacts:delete.by_org',
  'procurement:vendor_documents:delete.by_org',
  'procurement:vendor_payment_terms:delete.by_org',
  'procurement:purchase_orders:mark-ordered.by_org',
]
```

---

**`inventory_viewer`** — extends `org_member`
```ts
permissions: [
  'inventory:product_categories:read.*',
  'inventory:products:read.*',
  'inventory:product_specifications:read.*',
  'inventory:product_documents:read.*',
  'inventory:product_batches:read.*',
  'inventory:warehouses:read.*',
  'inventory:stock_levels:read.*',
  'inventory:stock_movements:read.*',
  'inventory:stock_reservations:read.*',
]
```

**`inventory_officer`** — extends `inventory_viewer`
```ts
permissions: [
  'inventory:product_categories:create.*',
  'inventory:product_categories:update.*',
  'inventory:products:create.*',
  'inventory:products:update.*',
  'inventory:product_specifications:create.*',
  'inventory:product_specifications:update.*',
  'inventory:product_specifications:delete.*',
  'inventory:product_documents:create.*',
  'inventory:product_documents:update.*',
  'inventory:product_batches:create.*',
  'inventory:stock_movements:create.*',
  'inventory:stock_levels:update.*',     // set/adjust reorder_point
]
```

**`inventory_supervisor`** — extends `inventory_officer`
```ts
permissions: [
  'inventory:products:deactivate.*',
  'inventory:products:activate.*',
  'inventory:warehouses:create.*',
  'inventory:warehouses:update.*',
  'inventory:warehouses:deactivate.*',
  'inventory:warehouses:activate.*',
]
```

**`inventory_manager`** — extends `inventory_supervisor`
```ts
permissions: [
  'inventory:product_categories:delete.*',
  'inventory:products:delete.*',
  'inventory:product_documents:delete.*',
  'inventory:warehouses:delete.*',
]
```

---

**`finance_viewer`** — extends `org_member`
```ts
permissions: [
  'finance:invoices:read.*',
  'finance:invoice_items:read.*',
  'finance:payments:read.*',
  'finance:credit_notes:read.*',
  'finance:expense_claims:read.*',
  'finance:expense_payments:read.*',
]
```

**`finance_officer`** — extends `finance_viewer`
```ts
permissions: [
  'finance:invoices:create.*',
  'finance:invoices:update.*',
  'finance:payments:create.*',
  'finance:credit_notes:create.*',
  'finance:credit_notes:update.*',
  'finance:expense_claims:create.*',
  'finance:expense_claims:update.*',
  'finance:expense_payments:create.*',
  // Cross-service: manage customer payment terms + re-activate customers on behalf of sales
  'sales:customer_payment_terms:create.by_org',
  'sales:customer_payment_terms:update.by_org',
  'sales:customer_payment_terms:delete.by_org',
  'sales:customers:activate.by_org',
]
```

**`finance_supervisor`** — extends `finance_officer`
```ts
permissions: [
  'finance:invoices:cancel.*',
  'finance:expense_claims:approve.by_org',
  'finance:credit_notes:issue.*',
  // Cross-service: can also deactivate customers (per business rules)
  'sales:customers:deactivate.by_org',
]
```

**`finance_manager`** — extends `finance_supervisor`
```ts
permissions: [
  'finance:invoices:delete.*',
  'finance:credit_notes:delete.*',
  'finance:expense_claims:delete.*',
]
```

---

## Environment Variables

```env
PORT=3001
DATABASE_URL=postgres://...
JWT_SECRET=...
JWT_ACCESS_EXPIRES_IN=15m
JWT_REFRESH_EXPIRES_IN=7d
REDIS_URL=redis://...
NODE_ENV=development
```

---

## Inter-service Communication

**Publishes to Redis Streams:**
| Event | Payload | Consumers |
|-------|---------|-----------|
| `org_member.removed` | `{ userId, orgId, removedBy }` | notification |
| `org_member.role_changed` | `{ userId, orgId, oldRole, newRole, changedBy }` | notification |

**Consumes from Redis Streams (for account_audits):**

IAM runs a Redis consumer that listens to action events from all services and writes to `account_audits`. Each event payload includes `{ userId, event, resource, targetId, metadata, ipAddress, userAgent }`.

| Event pattern | Source |
|---------------|--------|
| `iam.*` | IAM (own events: login, logout, refresh, user create/update/delete, org events) |
| `procurement.*` | Procurement (PR/PO status transitions) |
| `sales.*` | Sales (QT/SO status transitions) |
| `inventory.*` | Inventory (stock movements, product changes) |
| `finance.*` | Finance (invoice/payment/credit note events) |
| `notification.*` | Notification (announcement events) |

---

## Notes

- Soft deletes only on `users` (`deleted_at`) — orgs are blocked from deletion if active members exist; no org soft-delete
- No `slug` column on organizations
- `teams` and `team_members` are cross-functional — other services reference `team_id` UUID without a local FK
- `account_audits` is the centralized audit log for the entire system; populated by IAM's Redis consumer
- `account_audits.resource` format: `<service>:<resource>` (e.g. `iam:users`, `procurement:purchase_orders`)
- `account_audits.event` is free-text (not enum) to support custom events from any service
