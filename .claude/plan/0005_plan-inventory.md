# Service Plan — Inventory

**Port:** `3005` · **Prefix:** `/api/inventory`
**Domain:** Single source of truth for products. Owns product categories, specifications, documents, batches, warehouses, stock levels, and stock movements. Referenced by Procurement and Sales via cross-service `product_id` UUID.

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

### Port Map
| Service | Port |
|---------|------|
| iam | 3001 |
| procurement | 3002 |
| sales | 3003 |
| notification | 3004 |
| inventory | 3005 |
| finance | 3006 |

---

## Database Schema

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
-- { key: 'document:expiry_notify_days', value: '30' }

CREATE TABLE product_categories (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id      UUID NOT NULL,
  name        TEXT NOT NULL,
  parent_id   UUID REFERENCES product_categories(id),  -- null = top-level
  description TEXT,
  is_active   BOOLEAN NOT NULL DEFAULT TRUE,
  created_by  UUID NOT NULL,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE products (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id        UUID NOT NULL,
  category_id   UUID REFERENCES product_categories(id),  -- nullable
  name          TEXT NOT NULL,
  sku           TEXT NOT NULL,
  unit          TEXT NOT NULL,         -- 'pcs' | 'kg' | 'box' | ...
  description   TEXT,
  packing_type  TEXT,                  -- nullable: 'box' | 'bag' | 'pallet'
  weighing_unit TEXT,                  -- nullable: 'kg' | 'g' | 'lb'
  net_weight    NUMERIC(10,4),         -- nullable
  is_active     BOOLEAN NOT NULL DEFAULT TRUE,
  created_by    UUID NOT NULL,
  created_at    TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE (org_id, sku)
);

CREATE TABLE product_specifications (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id  UUID NOT NULL REFERENCES products(id),
  key         TEXT NOT NULL,
  value       TEXT NOT NULL,
  unit        TEXT,                    -- nullable: 'V' | 'kg' | 'cm'
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE (product_id, key)
);

CREATE TABLE product_documents (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id      UUID NOT NULL REFERENCES products(id),
  type            TEXT NOT NULL,         -- free-text: 'ISO 9001' | 'FDA' | 'CE' | 'GMP' | 'HACCP' | ...
  name            TEXT NOT NULL,         -- display title
  document_number TEXT,                  -- certificate / reference number
  issuer          TEXT,                  -- issuing authority
  issued_at       TIMESTAMP,
  expires_at      TIMESTAMP,             -- nullable; drives expiry tracking
  file_url        TEXT NOT NULL,         -- stored file
  notes           TEXT,
  is_active       BOOLEAN NOT NULL DEFAULT TRUE,
  verified_by     UUID,                  -- internal reviewer; nullable
  verified_at     TIMESTAMP,             -- nullable
  uploaded_by     UUID NOT NULL,         -- who uploaded
  created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE product_batches (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id      UUID NOT NULL REFERENCES products(id),
  batch_number    TEXT NOT NULL,
  manufactured_at TIMESTAMP,
  expires_at      TIMESTAMP,           -- nullable
  notes           TEXT,
  created_by      UUID NOT NULL,
  created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE (product_id, batch_number)
);

CREATE TABLE warehouses (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id      UUID NOT NULL,
  name        TEXT NOT NULL,
  address     TEXT,
  is_active   BOOLEAN NOT NULL DEFAULT TRUE,
  created_by  UUID NOT NULL,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE stock_levels (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id        UUID NOT NULL REFERENCES products(id),
  warehouse_id      UUID NOT NULL REFERENCES warehouses(id),
  quantity          NUMERIC(12,4) NOT NULL DEFAULT 0,   -- on-hand
  reserved_quantity NUMERIC(12,4) NOT NULL DEFAULT 0,   -- held by confirmed (undelivered) SOs
  reorder_point     NUMERIC(12,4),                      -- nullable; NULL = low-stock tracking disabled
  updated_at        TIMESTAMP NOT NULL DEFAULT NOW(),
  UNIQUE (product_id, warehouse_id)
);
-- available = quantity - reserved_quantity (may go negative under backorder)

-- immutable — no UPDATE or DELETE ever
CREATE TABLE stock_movements (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id     UUID NOT NULL REFERENCES products(id),
  warehouse_id   UUID NOT NULL REFERENCES warehouses(id),
  batch_id       UUID REFERENCES product_batches(id),   -- nullable
  type           TEXT NOT NULL,  -- 'inbound' | 'outbound' | 'adjustment'
  quantity       NUMERIC(12,4) NOT NULL,  -- positive = in, negative = out
  reference_type TEXT,           -- 'purchase_order' | 'sales_order' | 'manual'
  reference_id   UUID,           -- cross-service ID (PO or SO)
  notes          TEXT,
  created_by     UUID NOT NULL,
  created_at     TIMESTAMP NOT NULL DEFAULT NOW()
);

-- soft holds against available stock; created on so.confirmed, resolved on so.delivered/so.cancelled
CREATE TABLE stock_reservations (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id     UUID NOT NULL REFERENCES products(id),
  warehouse_id   UUID NOT NULL REFERENCES warehouses(id),
  quantity       NUMERIC(12,4) NOT NULL,
  reference_type TEXT NOT NULL,        -- 'sales_order'
  reference_id   UUID NOT NULL,        -- SO id (cross-service)
  status         TEXT NOT NULL DEFAULT 'active',  -- active | fulfilled | released
  created_at     TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at     TIMESTAMP NOT NULL DEFAULT NOW()
);
```

---

## Endpoints

| Method | Path | Auth | Permission |
|--------|------|------|------------|
| GET | /product-categories | JWT | `inventory:product_categories:read` |
| POST | /product-categories | JWT | `inventory:product_categories:create` |
| GET | /product-categories/:id | JWT | `inventory:product_categories:read` |
| PATCH | /product-categories/:id | JWT | `inventory:product_categories:update` |
| DELETE | /product-categories/:id | JWT | `inventory:product_categories:delete` |
| GET | /products | JWT | `inventory:products:read` |
| POST | /products | JWT | `inventory:products:create` |
| GET | /products/:id | JWT | `inventory:products:read` |
| PATCH | /products/:id | JWT | `inventory:products:update` |
| POST | /products/:id/activate | JWT | `inventory:products:update` |
| POST | /products/:id/deactivate | JWT | `inventory:products:update` |
| GET | /products/:id/specifications | JWT | `inventory:product_specifications:read` |
| POST | /products/:id/specifications | JWT | `inventory:product_specifications:create` |
| PATCH | /products/:id/specifications/:specId | JWT | `inventory:product_specifications:update` |
| DELETE | /products/:id/specifications/:specId | JWT | `inventory:product_specifications:delete` |
| GET | /products/:id/documents | JWT | `inventory:product_documents:read` |
| POST | /products/:id/documents | JWT | `inventory:product_documents:create` |
| GET | /products/:id/documents/:docId | JWT | `inventory:product_documents:read` |
| PATCH | /products/:id/documents/:docId | JWT | `inventory:product_documents:update` |
| DELETE | /products/:id/documents/:docId | JWT | `inventory:product_documents:delete` |
| GET | /products/:id/batches | JWT | `inventory:product_batches:read` |
| POST | /products/:id/batches | JWT | `inventory:product_batches:create` |
| GET | /products/:id/batches/:batchId | JWT | `inventory:product_batches:read` |
| GET | /warehouses | JWT | `inventory:warehouses:read` |
| POST | /warehouses | JWT | `inventory:warehouses:create` |
| GET | /warehouses/:id | JWT | `inventory:warehouses:read` |
| PATCH | /warehouses/:id | JWT | `inventory:warehouses:update` |
| POST | /warehouses/:id/activate | JWT | `inventory:warehouses:update` |
| POST | /warehouses/:id/deactivate | JWT | `inventory:warehouses:update` |
| GET | /stock-levels | JWT | `inventory:stock_levels:read` |
| GET | /stock-levels/:productId | JWT | `inventory:stock_levels:read` |
| GET | /stock-movements | JWT | `inventory:stock_movements:read` |
| POST | /stock-movements | JWT | `inventory:stock_movements:create` (manual adjustment only) |
| GET | /stock-reservations | JWT | `inventory:stock_reservations:read` |
| PATCH | /stock-levels/:productId/:warehouseId/reorder-point | JWT | `inventory:stock_levels:update` |

---

## List Options

| Endpoint | Allowed filter/sort columns |
|----------|-----------------------------|
| GET /product-categories | `name`, `parent_id`, `is_active` |
| GET /products | `name`, `sku`, `category_id`, `is_active`, `created_at` |
| GET /products/:id/documents | `type`, `is_active`, `expires_at` |
| GET /products/:id/batches | `batch_number`, `expires_at`, `manufactured_at` |
| GET /warehouses | `name`, `is_active` |
| GET /stock-levels | `product_id`, `warehouse_id`, `below_reorder` |
| GET /stock-movements | `product_id`, `warehouse_id`, `type`, `reference_type`, `created_at` |
| GET /stock-reservations | `product_id`, `warehouse_id`, `reference_id`, `status` |

Default limit: 10 · Max limit: 1000

---

## Business Rules

1. On-hand `quantity` never goes below zero — an outbound `stock_movement` is rejected if it would make `quantity < 0` (cannot ship stock not physically present). **Available** stock (`quantity − reserved_quantity`) may go negative under backorder
2. `stock_movements` are immutable — no UPDATE or DELETE endpoint; corrections via new `adjustment` movement
3. Cannot delete a product with existing stock movements or stock > 0 — deactivate only
4. Consumes `po.received` from Procurement → auto-creates `inbound` stock movement + increments `stock_levels.quantity`
5. **Reserve on confirm** — consumes `so.confirmed` → creates `stock_reservations` (status `active`) at the SO's `warehouse_id` and increments `reserved_quantity`. Backorder allowed: the reservation succeeds even if available goes negative
6. **Deduct on deliver** — consumes `so.delivered` → for each reserved line creates an `outbound` stock movement, decrements `quantity` and `reserved_quantity`, and marks the reservation `fulfilled`
7. **Release on cancel** — consumes `so.cancelled` → releases the SO's `active` reservations, decrements `reserved_quantity`, marks them `released`
8. **Low-stock is pull-based** — items where `reorder_point IS NOT NULL` and `available < reorder_point` are surfaced via `GET /stock-levels?below_reorder=true`; no push is emitted (notification has no role data to target the inventory team)
9. `packing_type`, `weighing_unit`, and `net_weight` are all nullable — not all products have packing
10. `product_documents` hold product compliance/spec files (ISO, FDA, CE, GMP, HACCP, etc.) — `type` is free-text, `file_url` required, `uploaded_by` tracked; `verified_by`/`verified_at` capture optional internal sign-off
11. A daily `croner` job scans `product_documents` where `is_active` and `expires_at` falls within `document:expiry_notify_days`, publishing `document.expiring` per row — guarded by a Redis `SET NX EX` lock so it fires once across replicas

---

## Roles & Permissions

> Defined centrally in the IAM service. See `plan-iam.md` → Roles & Permissions.

---

## Environment Variables

```env
PORT=3005
DATABASE_URL=postgres://...
JWT_SECRET=...
REDIS_URL=redis://...
NODE_ENV=development
```

---

## Inter-service Communication

**Consumes from Redis Streams:**
| Event | From | Action |
|-------|------|--------|
| `po.received` | Procurement | Create `inbound` stock_movement, increment `quantity` |
| `so.confirmed` | Sales | Create `stock_reservations`, increment `reserved_quantity` (backorder allowed) |
| `so.delivered` | Sales | Convert reservation → `outbound` stock_movement; decrement `quantity` + `reserved_quantity` |
| `so.cancelled` | Sales | Release the SO's active reservations; decrement `reserved_quantity` |

**Publishes to Redis Streams:**
| Event | Payload | Consumers |
|-------|---------|-----------|
| `document.expiring` | `{ documentId, entity: 'product', productId, orgId, uploadedBy, type, name, expiresAt }` | notification |

---

## Notes

- `sku` is unique per org (not globally)
- `stock_movements` are write-once / immutable — no DELETE endpoint
- Products are deactivated, never deleted if they have stock history
- `product_id` referenced by Procurement and Sales — cross-service UUID, no FK on their side
- **Deferred: warehouse-to-warehouse transfers.** Future feature to move stock between warehouses — likely a paired `outbound` (source) + `inbound` (destination) movement under a shared transfer record (e.g. `stock_transfers` with `from_warehouse_id`, `to_warehouse_id`, status `pending|in_transit|received`), with `reference_type = 'transfer'` on the movements. Not in current scope.
