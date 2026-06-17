# Service Plan — Sales

**Port:** `3003` · **Prefix:** `/api/sales`
**Domain:** Customers (addresses, contacts, payment terms), Quotations, Sales Orders.
No products table — references `product_id` UUID from Inventory. Teams reference `team_id` from IAM.
Price lists: deferred.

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
| Settings | `settings` table for configurable business rules |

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
-- { key: 'running_number:quotation:format',    value: 'QT-YYYY-#####' }
-- { key: 'running_number:sales_order:format',  value: 'SO-YYYY-#####' }
-- { key: 'customers:inactive_when_gt_years',   value: '1' }
-- { key: 'quotation:default_valid_until_days', value: '15' }
-- { key: 'sales:default_currency',             value: 'THB' }
-- { key: 'document:expiry_notify_days',        value: '30' }

CREATE TABLE customers (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id      UUID NOT NULL,
  name        TEXT NOT NULL,
  tax_id      TEXT,
  website     TEXT,
  is_active   BOOLEAN NOT NULL DEFAULT TRUE,
  notes       TEXT,
  assigned_to UUID,              -- current owner (sales rep); nullable, reassignable
  created_by  UUID NOT NULL,     -- original creator; never changes
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE customer_addresses (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  customer_id UUID NOT NULL REFERENCES customers(id),
  type        TEXT NOT NULL,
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

CREATE TABLE customer_contacts (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  customer_id UUID NOT NULL REFERENCES customers(id),
  name        TEXT NOT NULL,
  role        TEXT,
  email       TEXT,
  phone       TEXT,
  is_primary  BOOLEAN NOT NULL DEFAULT FALSE,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE customer_payment_terms (
  id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  customer_id    UUID NOT NULL REFERENCES customers(id),
  name           TEXT NOT NULL,
  payment_type   TEXT NOT NULL,     -- 'cash' | 'credit' | 'cod' | 'cbd'
  net_days       INT,
  discount_pct   NUMERIC(5,2),
  discount_days  INT,
  currency       TEXT NOT NULL DEFAULT 'THB',
  is_default     BOOLEAN NOT NULL DEFAULT FALSE,
  status         TEXT NOT NULL DEFAULT 'draft',  -- 'draft' | 'approved'
  approved_by    UUID,
  approved_at    TIMESTAMP,
  created_by     UUID NOT NULL,
  created_at     TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at     TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE customer_documents (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  customer_id     UUID NOT NULL REFERENCES customers(id),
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

CREATE TABLE quotations (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id               UUID NOT NULL,
  running_number       TEXT NOT NULL UNIQUE,        -- from running_number:quotation:format (e.g. QT-2026-00001)
  customer_id          UUID NOT NULL REFERENCES customers(id),
  team_id              UUID,                        -- ref: iam.teams (no local FK)
  billing_address_id   UUID REFERENCES customer_addresses(id),
  shipping_address_id  UUID REFERENCES customer_addresses(id),
  contact_person_id    UUID REFERENCES customer_contacts(id),
  payment_term_id      UUID REFERENCES customer_payment_terms(id),
  status               TEXT NOT NULL DEFAULT 'draft',
                       -- draft|submitted|approved|sent|accepted|rejected|expired|converted|cancelled
  currency             TEXT NOT NULL DEFAULT 'THB',
  moq                  NUMERIC(12,4),               -- minimum order quantity; nullable
  discount_pct         NUMERIC(5,2) NOT NULL DEFAULT 0,
  included_vat         BOOLEAN NOT NULL DEFAULT FALSE,
  valid_until          TIMESTAMP,
  notes                TEXT,
  cancellation_reason  TEXT,
  cancelled_by         UUID,
  created_by           UUID NOT NULL,
  approved_by          UUID,
  approved_at          TIMESTAMP,
  sent_at              TIMESTAMP,
  created_at           TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at           TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE quotation_items (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  quotation_id  UUID NOT NULL REFERENCES quotations(id),
  product_id    UUID NOT NULL,               -- ref: inventory service (no local FK)
  quantity      NUMERIC(12,4) NOT NULL,
  unit          TEXT NOT NULL,               -- e.g. 'pcs' | 'kg' | 'box'
  unit_price    NUMERIC(15,2) NOT NULL,
  discount_pct  NUMERIC(5,2) NOT NULL DEFAULT 0,
  notes         TEXT,
  created_at    TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE sales_orders (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id               UUID NOT NULL,
  running_number       TEXT NOT NULL UNIQUE,             -- from running_number:sales_order:format (e.g. SO-2026-00001)
  customer_id          UUID NOT NULL REFERENCES customers(id),
  quotation_id         UUID REFERENCES quotations(id),  -- nullable if created directly
  team_id              UUID,                             -- ref: iam.teams (no local FK)
  warehouse_id         UUID,                             -- ref: inventory (no local FK); source warehouse for fulfillment
  billing_address_id   UUID REFERENCES customer_addresses(id),
  shipping_address_id  UUID REFERENCES customer_addresses(id),
  contact_person_id    UUID REFERENCES customer_contacts(id),
  payment_term_id      UUID REFERENCES customer_payment_terms(id),
  status               TEXT NOT NULL DEFAULT 'draft',
                       -- draft|confirmed|processing|shipped|delivered|cancelled
  currency             TEXT NOT NULL DEFAULT 'THB',
  moq                  NUMERIC(12,4),                   -- minimum order quantity; nullable
  discount_pct         NUMERIC(5,2) NOT NULL DEFAULT 0,
  included_vat         BOOLEAN NOT NULL DEFAULT FALSE,
  notes                TEXT,
  cancellation_reason  TEXT,
  cancelled_by         UUID,
  confirmed_by         UUID,
  confirmed_at         TIMESTAMP,
  shipped_at           TIMESTAMP,
  delivered_at         TIMESTAMP,
  created_by           UUID NOT NULL,
  created_at           TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at           TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE sales_order_items (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  sales_order_id  UUID NOT NULL REFERENCES sales_orders(id),
  product_id      UUID NOT NULL,             -- ref: inventory service (no local FK)
  quantity        NUMERIC(12,4) NOT NULL,
  unit            TEXT NOT NULL,             -- e.g. 'pcs' | 'kg' | 'box'
  unit_price      NUMERIC(15,2) NOT NULL,
  discount_pct    NUMERIC(5,2) NOT NULL DEFAULT 0,
  notes           TEXT,
  created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMP NOT NULL DEFAULT NOW()
);
```

---

## Endpoints

| Method | Path | Auth | Permission |
|--------|------|------|------------|
| GET | /customers | JWT | `sales:customers:read` |
| POST | /customers | JWT | `sales:customers:create` |
| GET | /customers/:id | JWT | `sales:customers:read` |
| PATCH | /customers/:id | JWT | `sales:customers:update` |
| POST | /customers/:id/activate | JWT | `sales:customers:activate` |
| POST | /customers/:id/deactivate | JWT | `sales:customers:deactivate` |
| POST | /customers/:id/assign | JWT | `sales:customers:assign` |
| GET | /customers/:id/addresses | JWT | `sales:customer_addresses:read` |
| POST | /customers/:id/addresses | JWT | `sales:customer_addresses:create` |
| GET | /customers/:id/addresses/:addressId | JWT | `sales:customer_addresses:read` |
| PATCH | /customers/:id/addresses/:addressId | JWT | `sales:customer_addresses:update` |
| DELETE | /customers/:id/addresses/:addressId | JWT | `sales:customer_addresses:delete` |
| GET | /customers/:id/contacts | JWT | `sales:customer_contacts:read` |
| POST | /customers/:id/contacts | JWT | `sales:customer_contacts:create` |
| GET | /customers/:id/contacts/:contactId | JWT | `sales:customer_contacts:read` |
| PATCH | /customers/:id/contacts/:contactId | JWT | `sales:customer_contacts:update` |
| DELETE | /customers/:id/contacts/:contactId | JWT | `sales:customer_contacts:delete` |
| GET | /customers/:id/documents | JWT | `sales:customer_documents:read` |
| POST | /customers/:id/documents | JWT | `sales:customer_documents:create` |
| GET | /customers/:id/documents/:docId | JWT | `sales:customer_documents:read` |
| PATCH | /customers/:id/documents/:docId | JWT | `sales:customer_documents:update` |
| DELETE | /customers/:id/documents/:docId | JWT | `sales:customer_documents:delete` |
| GET | /customers/:id/payment-terms | JWT | `sales:customer_payment_terms:read` |
| POST | /customers/:id/payment-terms | JWT | `sales:customer_payment_terms:create` |
| GET | /customers/:id/payment-terms/:termId | JWT | `sales:customer_payment_terms:read` |
| PATCH | /customers/:id/payment-terms/:termId | JWT | `sales:customer_payment_terms:update` |
| DELETE | /customers/:id/payment-terms/:termId | JWT | `sales:customer_payment_terms:delete` |
| POST | /customers/:id/payment-terms/:termId/approve | JWT | `sales:customer_payment_terms:update` |
| GET | /quotations | JWT | `sales:quotations:read` |
| POST | /quotations | JWT | `sales:quotations:create` |
| GET | /quotations/:id | JWT | `sales:quotations:read` |
| PATCH | /quotations/:id | JWT | `sales:quotations:update` |
| POST | /quotations/:id/submit | JWT | `sales:quotations:update` |
| POST | /quotations/:id/approve | JWT | `sales:quotations:update` |
| POST | /quotations/:id/reject | JWT | `sales:quotations:update` |
| POST | /quotations/:id/send | JWT | `sales:quotations:update` |
| POST | /quotations/:id/accept | JWT | `sales:quotations:update` |
| POST | /quotations/:id/reject-by-customer | JWT | `sales:quotations:update` |
| POST | /quotations/:id/cancel | JWT | `sales:quotations:update` |
| POST | /quotations/:id/convert-to-so | JWT | `sales:quotations:update` |
| GET | /quotations/:id/items | JWT | `sales:quotation_items:read` |
| POST | /quotations/:id/items | JWT | `sales:quotation_items:create` |
| PATCH | /quotations/:id/items/:itemId | JWT | `sales:quotation_items:update` |
| DELETE | /quotations/:id/items/:itemId | JWT | `sales:quotation_items:delete` |
| GET | /sales-orders | JWT | `sales:sales_orders:read` |
| POST | /sales-orders | JWT | `sales:sales_orders:create` |
| GET | /sales-orders/:id | JWT | `sales:sales_orders:read` |
| PATCH | /sales-orders/:id | JWT | `sales:sales_orders:update` |
| POST | /sales-orders/:id/confirm | JWT | `sales:sales_orders:update` |
| POST | /sales-orders/:id/process | JWT | `sales:sales_orders:update` |
| POST | /sales-orders/:id/ship | JWT | `sales:sales_orders:update` |
| POST | /sales-orders/:id/deliver | JWT | `sales:sales_orders:update` |
| POST | /sales-orders/:id/cancel | JWT | `sales:sales_orders:update` |
| GET | /sales-orders/:id/items | JWT | `sales:sales_order_items:read` |
| POST | /sales-orders/:id/items | JWT | `sales:sales_order_items:create` |
| PATCH | /sales-orders/:id/items/:itemId | JWT | `sales:sales_order_items:update` |
| DELETE | /sales-orders/:id/items/:itemId | JWT | `sales:sales_order_items:delete` |

---

## List Options

| Endpoint | Allowed filter/sort columns |
|----------|-----------------------------|
| GET /customers | `name`, `is_active`, `created_at` |
| GET /customers/:id/payment-terms | `payment_type`, `status`, `is_default` |
| GET /customers/:id/documents | `type`, `is_active`, `expires_at` |
| GET /quotations | `status`, `customer_id`, `team_id`, `created_by`, `approved_by`, `valid_until`, `created_at` |
| GET /sales-orders | `status`, `customer_id`, `team_id`, `warehouse_id`, `created_by`, `confirmed_by`, `shipped_at`, `delivered_at`, `created_at` |

Default limit: 10 · Max limit: 1000

---

## Business Rules

1. Quotations and Sales Orders are **never hard-deleted** — cancelled only via POST /:id/cancel with `cancellation_reason`
2. Customers are **never deleted** — deactivated only via POST /:id/deactivate
3. QT and SO items can only be added/edited/deleted while status is `draft`
4. `POST /quotations/:id/convert-to-so` copies all items (including `unit`), unit prices, discounts, `currency`, and `moq` into a new SO; QT status becomes `converted`
5. Only one `is_default = true` payment term per customer — setting a new default unsets the previous
6. Auto-deactivate customers inactive beyond `customers:inactive_when_gt_years` setting
7. Default `valid_until` on quotations set from `quotation:default_valid_until_days` setting
8. `running_number` is auto-generated on creation from the `running_number:<type>:format` setting (e.g. `QT-YYYY-#####`, `SO-YYYY-#####`); sequence is per-org and resets per the date token (yearly for `YYYY`/`YY`, monthly if `MM` present)
9. `moq` on quotations and sales orders is informational only — no enforcement at the item or submission level
10. `unit` on items defaults to the product's `unit` from Inventory — caller may override
11. `warehouse_id` on sales orders is the source warehouse for fulfillment — nullable at draft, **required at** `POST /sales-orders/:id/confirm` (Inventory reserves stock against it on `so.confirmed`); carried through the `so.confirmed` and `so.delivered` payloads
12. Approvals are pull-based — approving supervisors find pending quotations via `GET /quotations?status=submitted` rather than receiving a push; no `qt.submitted` event is emitted
13. `customer_documents` hold compliance files (GMP, HACCP, ISO, maps, licenses, contracts) — `type` is free-text, `file_url` required, `uploaded_by` tracked; `verified_by`/`verified_at` capture optional internal sign-off
14. A daily `croner` job scans `customer_documents` where `is_active` and `expires_at` falls within `document:expiry_notify_days`, publishing `document.expiring` per row — guarded by a Redis `SET NX EX` lock so it fires once across replicas

---

## Roles & Permissions

> Defined centrally in the IAM service. See `plan-iam.md` → Roles & Permissions.

---

## Environment Variables

```env
PORT=3003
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
| `qt.approved` | `{ qtId, runningNumber, orgId, approvedBy, createdBy }` | notification |
| `qt.rejected` | `{ qtId, runningNumber, orgId, approvedBy, createdBy }` | notification |
| `qt.cancelled` | `{ qtId, runningNumber, orgId, cancelledBy, createdBy }` | notification |
| `qt.sent` | `{ qtId, runningNumber, orgId, customerId, createdBy }` | notification |
| `qt.accepted` | `{ qtId, runningNumber, orgId, customerId, createdBy }` | notification |
| `qt.rejected_by_customer` | `{ qtId, runningNumber, orgId, customerId, createdBy }` | notification |
| `customer_payment_term.approved` | `{ termId, customerId, orgId, assignedTo }` | notification |
| `customer.deactivated` | `{ customerId, orgId, assignedTo }` | notification |
| `customer.activated` | `{ customerId, orgId, assignedTo }` | notification |
| `so.confirmed` | `{ soId, runningNumber, orgId, warehouseId, confirmedBy, createdBy, items: [{ productId, quantity }] }` | notification, inventory |
| `so.shipped` | `{ soId, runningNumber, orgId, customerId, createdBy }` | notification |
| `so.cancelled` | `{ soId, runningNumber, orgId, cancelledBy, createdBy }` | notification, inventory |
| `so.delivered` | `{ soId, runningNumber, orgId, customerId, warehouseId, currency, discountPct, includedVat, items: [{ productId, quantity, unit, unitPrice, discountPct }] }` | finance, inventory, notification |
| `document.expiring` | `{ documentId, entity: 'customer', customerId, orgId, assignedTo, uploadedBy, type, name, expiresAt }` | notification |

---

## Notes

- Customers, QT, and SO are never hard-deleted
- QT/SO items locked once status moves past `draft`
- `product_id` on items is a cross-service UUID reference to Inventory — no local FK
- `team_id` on quotations and sales_orders is a cross-service UUID reference to IAM teams — no local FK
- Price lists deferred — will be designed separately
- Settings table seeded with `customers:inactive_when_gt_years` and `quotation:default_valid_until_days`
