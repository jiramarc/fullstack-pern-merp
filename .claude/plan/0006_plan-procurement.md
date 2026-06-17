# Service Plan — Procurement

**Port:** `3002` · **Prefix:** `/api/procurement`
**Domain:** Vendors (addresses, contacts, payment terms), Purchase Requests, Purchase Orders.
No products table — references `product_id` UUID from Inventory service.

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
-- { key: 'running_number:purchase_request:format', value: 'PR-YYYY-#####' }
-- { key: 'running_number:purchase_order:format',   value: 'PO-YYYY-#####' }
-- { key: 'procurement:default_currency',           value: 'THB' }
-- { key: 'document:expiry_notify_days',            value: '30' }

CREATE TABLE vendors (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id      UUID NOT NULL,
  name        TEXT NOT NULL,
  tax_id      TEXT,
  website     TEXT,
  is_active   BOOLEAN NOT NULL DEFAULT TRUE,
  notes       TEXT,
  created_by  UUID NOT NULL,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE vendor_addresses (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  vendor_id   UUID NOT NULL REFERENCES vendors(id),
  type        TEXT NOT NULL,        -- 'billing' | 'shipping' | 'head_office' | ...
  address_1   TEXT NOT NULL,
  address_2   TEXT,
  city        TEXT,
  state       TEXT,
  postal_code TEXT,
  country     TEXT NOT NULL,
  latitude    NUMERIC(10,7),
  longitude   NUMERIC(10,7),
  is_default  BOOLEAN NOT NULL DEFAULT FALSE,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE vendor_contacts (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  vendor_id   UUID NOT NULL REFERENCES vendors(id),
  name        TEXT NOT NULL,
  role        TEXT,                 -- 'sales_rep' | 'accounts_payable' | ...
  email       TEXT,
  phone       TEXT,
  is_primary  BOOLEAN NOT NULL DEFAULT FALSE,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE vendor_payment_terms (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  vendor_id      UUID NOT NULL REFERENCES vendors(id),
  name           TEXT NOT NULL,
  payment_type   TEXT NOT NULL,     -- 'cash' | 'credit' | 'cod' | 'cbd'
  net_days       INT,               -- credit only
  discount_pct   NUMERIC(5,2),      -- credit only: early pay discount %
  discount_days  INT,               -- credit only: discount if paid in N days
  currency       TEXT NOT NULL DEFAULT 'THB',
  is_default     BOOLEAN NOT NULL DEFAULT FALSE,
  status         TEXT NOT NULL DEFAULT 'draft',  -- 'draft' | 'approved'
  approved_by    UUID,
  approved_at    TIMESTAMP,
  created_by     UUID NOT NULL,
  created_at     TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at     TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE vendor_documents (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  vendor_id       UUID NOT NULL REFERENCES vendors(id),
  type            TEXT NOT NULL,         -- free-text: 'GMP' | 'HACCP' | 'ISO 9001' | 'map' | 'license' | ...
  name            TEXT NOT NULL,         -- display title
  document_number TEXT,                  -- certificate / reference number
  issuer          TEXT,                  -- issuing authority (e.g. 'FDA', 'BSI')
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

CREATE TABLE purchase_requests (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id         UUID NOT NULL,
  running_number TEXT NOT NULL UNIQUE,        -- from running_number:purchase_request:format (e.g. PR-2026-00001)
  vendor_id      UUID REFERENCES vendors(id), -- optional at draft stage
  status         TEXT NOT NULL DEFAULT 'draft', -- draft|submitted|approved|converted|rejected|cancelled
  notes          TEXT,
  created_by     UUID NOT NULL,
  approved_by    UUID,
  approved_at    TIMESTAMP,
  created_at     TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at     TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE purchase_request_items (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  purchase_request_id UUID NOT NULL REFERENCES purchase_requests(id),
  product_id          UUID NOT NULL,        -- ref: inventory service (no local FK)
  quantity            NUMERIC(12,4) NOT NULL,
  unit                TEXT NOT NULL,        -- e.g. 'pcs' | 'kg' | 'box'
  unit_price          NUMERIC(15,2),        -- estimated, optional
  notes               TEXT,
  created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at          TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE purchase_orders (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id              UUID NOT NULL,
  running_number      TEXT NOT NULL UNIQUE,           -- from running_number:purchase_order:format (e.g. PO-2026-00001)
  vendor_id           UUID NOT NULL REFERENCES vendors(id),
  purchase_request_id UUID REFERENCES purchase_requests(id),
  payment_term_id     UUID REFERENCES vendor_payment_terms(id),
  billing_address_id  UUID REFERENCES vendor_addresses(id),
  shipping_address_id UUID REFERENCES vendor_addresses(id),
  contact_person_id   UUID REFERENCES vendor_contacts(id),
  status              TEXT NOT NULL DEFAULT 'draft',
                      -- draft|submitted|approved|ordered|partially_received|received|cancelled|rejected
  notes               TEXT,
  ordered_at          TIMESTAMP,
  created_by          UUID NOT NULL,
  approved_by         UUID,
  approved_at         TIMESTAMP,
  created_at          TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at          TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE purchase_order_items (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  purchase_order_id UUID NOT NULL REFERENCES purchase_orders(id),
  product_id        UUID NOT NULL,          -- ref: inventory service (no local FK)
  quantity_ordered  NUMERIC(12,4) NOT NULL,
  quantity_received NUMERIC(12,4) NOT NULL DEFAULT 0,
  unit              TEXT NOT NULL,          -- e.g. 'pcs' | 'kg' | 'box'
  unit_price        NUMERIC(15,2) NOT NULL,
  notes             TEXT,
  created_at        TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at        TIMESTAMP NOT NULL DEFAULT NOW()
);
```

---

## Endpoints

| Method | Path | Auth | Permission |
|--------|------|------|------------|
| GET | /vendors | JWT | `procurement:vendors:read` |
| POST | /vendors | JWT | `procurement:vendors:create` |
| GET | /vendors/:id | JWT | `procurement:vendors:read` |
| PATCH | /vendors/:id | JWT | `procurement:vendors:update` |
| POST | /vendors/:id/activate | JWT | `procurement:vendors:update` |
| POST | /vendors/:id/deactivate | JWT | `procurement:vendors:update` |
| GET | /vendors/:id/addresses | JWT | `procurement:vendor_addresses:read` |
| POST | /vendors/:id/addresses | JWT | `procurement:vendor_addresses:create` |
| GET | /vendors/:id/addresses/:addressId | JWT | `procurement:vendor_addresses:read` |
| PATCH | /vendors/:id/addresses/:addressId | JWT | `procurement:vendor_addresses:update` |
| DELETE | /vendors/:id/addresses/:addressId | JWT | `procurement:vendor_addresses:delete` |
| GET | /vendors/:id/contacts | JWT | `procurement:vendor_contacts:read` |
| POST | /vendors/:id/contacts | JWT | `procurement:vendor_contacts:create` |
| GET | /vendors/:id/contacts/:contactId | JWT | `procurement:vendor_contacts:read` |
| PATCH | /vendors/:id/contacts/:contactId | JWT | `procurement:vendor_contacts:update` |
| DELETE | /vendors/:id/contacts/:contactId | JWT | `procurement:vendor_contacts:delete` |
| GET | /vendors/:id/documents | JWT | `procurement:vendor_documents:read` |
| POST | /vendors/:id/documents | JWT | `procurement:vendor_documents:create` |
| GET | /vendors/:id/documents/:docId | JWT | `procurement:vendor_documents:read` |
| PATCH | /vendors/:id/documents/:docId | JWT | `procurement:vendor_documents:update` |
| DELETE | /vendors/:id/documents/:docId | JWT | `procurement:vendor_documents:delete` |
| GET | /vendors/:id/payment-terms | JWT | `procurement:vendor_payment_terms:read` |
| POST | /vendors/:id/payment-terms | JWT | `procurement:vendor_payment_terms:create` |
| GET | /vendors/:id/payment-terms/:termId | JWT | `procurement:vendor_payment_terms:read` |
| PATCH | /vendors/:id/payment-terms/:termId | JWT | `procurement:vendor_payment_terms:update` |
| DELETE | /vendors/:id/payment-terms/:termId | JWT | `procurement:vendor_payment_terms:delete` |
| POST | /vendors/:id/payment-terms/:termId/approve | JWT | `procurement:vendor_payment_terms:update` |
| GET | /purchase-requests | JWT | `procurement:purchase_requests:read` |
| POST | /purchase-requests | JWT | `procurement:purchase_requests:create` |
| GET | /purchase-requests/:id | JWT | `procurement:purchase_requests:read` |
| PATCH | /purchase-requests/:id | JWT | `procurement:purchase_requests:update` |
| DELETE | /purchase-requests/:id | JWT | `procurement:purchase_requests:delete` |
| POST | /purchase-requests/:id/submit | JWT | `procurement:purchase_requests:update` |
| POST | /purchase-requests/:id/approve | JWT | `procurement:purchase_requests:update` |
| POST | /purchase-requests/:id/reject | JWT | `procurement:purchase_requests:update` |
| POST | /purchase-requests/:id/cancel | JWT | `procurement:purchase_requests:update` |
| POST | /purchase-requests/:id/convert-to-po | JWT | `procurement:purchase_requests:update` |
| POST | /purchase-requests/:id/items | JWT | `procurement:purchase_request_items:create` |
| PATCH | /purchase-requests/:id/items/:itemId | JWT | `procurement:purchase_request_items:update` |
| DELETE | /purchase-requests/:id/items/:itemId | JWT | `procurement:purchase_request_items:delete` |
| GET | /purchase-orders | JWT | `procurement:purchase_orders:read` |
| POST | /purchase-orders | JWT | `procurement:purchase_orders:create` |
| GET | /purchase-orders/:id | JWT | `procurement:purchase_orders:read` |
| PATCH | /purchase-orders/:id | JWT | `procurement:purchase_orders:update` |
| DELETE | /purchase-orders/:id | JWT | `procurement:purchase_orders:delete` |
| POST | /purchase-orders/:id/submit | JWT | `procurement:purchase_orders:update` |
| POST | /purchase-orders/:id/approve | JWT | `procurement:purchase_orders:update` |
| POST | /purchase-orders/:id/reject | JWT | `procurement:purchase_orders:update` |
| POST | /purchase-orders/:id/cancel | JWT | `procurement:purchase_orders:update` |
| POST | /purchase-orders/:id/mark-ordered | JWT | `procurement:purchase_orders:update` |
| POST | /purchase-orders/:id/receive | JWT | `procurement:purchase_orders:update` |
| POST | /purchase-orders/:id/items | JWT | `procurement:purchase_order_items:create` |
| PATCH | /purchase-orders/:id/items/:itemId | JWT | `procurement:purchase_order_items:update` |
| DELETE | /purchase-orders/:id/items/:itemId | JWT | `procurement:purchase_order_items:delete` |

---

## List Options

| Endpoint | Allowed filter/sort columns |
|----------|-----------------------------|
| GET /vendors | `name`, `is_active`, `created_at` |
| GET /vendors/:id/addresses | `type`, `city`, `country` |
| GET /vendors/:id/contacts | `name`, `role`, `is_primary` |
| GET /vendors/:id/documents | `type`, `is_active`, `expires_at` |
| GET /vendors/:id/payment-terms | `payment_type`, `status`, `is_default` |
| GET /purchase-requests | `status`, `vendor_id`, `created_by`, `approved_by`, `created_at` |
| GET /purchase-orders | `status`, `vendor_id`, `created_by`, `approved_by`, `ordered_at`, `created_at` |

Default limit: 10 · Max limit: 1000

---

## Validation Rules

**POST /vendors** — `name` required

**POST /vendors/:id/addresses**
| Field | Rules |
|-------|-------|
| type | required |
| address_1 | required |
| country | required |
| latitude | optional, numeric −90..90 |
| longitude | optional, numeric −180..180 |

**POST /vendors/:id/payment-terms**
| Field | Rules |
|-------|-------|
| name | required |
| payment_type | required, enum: `cash\|credit\|cod\|cbd` |
| net_days | required if `payment_type = credit` |
| currency | optional, default `THB` |

**POST /purchase-requests** — `vendor_id` optional; no items required on create

**POST /purchase-orders** — `vendor_id` required; `payment_term_id` required; no items required on create

**POST /:id/items (PR and PO)**
| Field | Rules |
|-------|-------|
| product_id | required, UUID |
| quantity | required, > 0 |
| unit_price | required for PO items, optional for PR items |

---

## Business Rules

1. PR/PO items can only be added, edited, or deleted while status is `draft`
2. Only one `is_default = true` payment term per vendor — setting a new default unsets the previous
3. Vendors are **never hard-deleted** — deactivated only via `POST /vendors/:id/deactivate`
4. `POST /purchase-orders/:id/receive` updates `quantity_received` on items; status auto-updates to `partially_received` when any item is partially received, `received` when all fully received
5. `POST /purchase-requests/:id/convert-to-po` creates a new PO and copies all PR items (including `unit`) into PO items; PR status becomes `converted`
6. `running_number` is auto-generated on creation from the `running_number:<type>:format` setting (e.g. `PR-YYYY-#####`, `PO-YYYY-#####`); sequence is per-org and resets per the date token (yearly for `YYYY`/`YY`, monthly if `MM` present)
7. `unit` on items defaults to the product's `unit` from Inventory — caller may override
8. Approvals are pull-based — approving supervisors/managers find pending PRs/POs via `GET /purchase-requests?status=submitted` (and `/purchase-orders`) rather than receiving a push; no `pr.submitted` / `po.submitted` events are emitted
9. `vendor_documents` hold compliance files (GMP, HACCP, ISO, maps, licenses, contracts) — `type` is free-text, `file_url` required, `uploaded_by` tracked; `verified_by`/`verified_at` capture optional internal sign-off
10. A daily `croner` job scans `vendor_documents` where `is_active` and `expires_at` falls within `document:expiry_notify_days`, publishing `document.expiring` per row — guarded by a Redis `SET NX EX` lock so it fires once across replicas
11. All status transitions logged via `account_audits`

---

## Roles & Permissions

> Defined centrally in the IAM service. See `plan-iam.md` → Roles & Permissions.

---

## Environment Variables

```env
PORT=3002
DATABASE_URL=postgres://...
JWT_SECRET=...
REDIS_URL=redis://...
NODE_ENV=development
```

---

## Inter-service Communication

**Publishes to Redis Streams:**
| Event | Payload | Consumers |
|-------|---------|-----------|
| `pr.approved` | `{ prId, runningNumber, orgId, approvedBy, createdBy }` | notification |
| `pr.rejected` | `{ prId, runningNumber, orgId, approvedBy, createdBy }` | notification |
| `pr.cancelled` | `{ prId, runningNumber, orgId, cancelledBy, createdBy }` | notification |
| `po.approved` | `{ poId, runningNumber, orgId, approvedBy, createdBy }` | notification |
| `po.rejected` | `{ poId, runningNumber, orgId, approvedBy, createdBy }` | notification |
| `po.ordered` | `{ poId, runningNumber, orgId, orderedBy, createdBy }` | notification |
| `po.cancelled` | `{ poId, runningNumber, orgId, cancelledBy, createdBy }` | notification |
| `po.received` | `{ poId, runningNumber, orgId, items: [{ productId, quantityReceived, unit }] }` | inventory, finance |
| `document.expiring` | `{ documentId, entity: 'vendor', vendorId, orgId, uploadedBy, type, name, expiresAt }` | notification |

---

## Notes

- Vendors are never hard-deleted — `is_active` toggled via activate/deactivate; only `procurement_manager` can deactivate
- `product_id` on items is a UUID referencing Inventory service — no local FK constraint (cross-service reference)
- `procurement_officer` can create and update vendor payment terms; only `procurement_manager` can delete them
