# Service Plan — Finance

**Port:** `3006` · **Prefix:** `/api/finance`
**Domain:** Invoices (AR), payments received, credit notes, expense claims (AP), vendor payments.
Triggered by events from Sales (`so.delivered`) and Procurement (`po.received`).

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
-- { key: 'running_number:invoice:format',       value: 'INV-YYYY-#####' }
-- { key: 'running_number:credit_note:format',   value: 'CN-YYYY-#####' }
-- { key: 'running_number:expense_claim:format', value: 'EXP-YYYY-#####' }
-- { key: 'finance:vat_pct',                     value: '7' }
-- { key: 'finance:default_currency',            value: 'THB' }
-- { key: 'finance:invoice_due_days',            value: '30' }

CREATE TABLE invoices (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id          UUID NOT NULL,
  sales_order_id  UUID,                      -- ref: sales service (no local FK); null for manual invoices
  customer_id     UUID NOT NULL,             -- ref: sales service (no local FK)
  status          TEXT NOT NULL DEFAULT 'draft',
                  -- draft|sent|partially_paid|paid|overdue|cancelled
  source          TEXT NOT NULL DEFAULT 'manual',  -- 'auto' (from so.delivered) | 'manual'
  invoice_number  TEXT NOT NULL UNIQUE,      -- internal no., from running_number:invoice:format (e.g. INV-2026-00001)
  issue_date      TIMESTAMP NOT NULL,
  due_date        TIMESTAMP NOT NULL,
  subtotal        NUMERIC(15,2) NOT NULL,
  discount_pct    NUMERIC(5,2) NOT NULL DEFAULT 0,
  tax_amount      NUMERIC(15,2) NOT NULL DEFAULT 0,
  total_amount    NUMERIC(15,2) NOT NULL,
  paid_amount     NUMERIC(15,2) NOT NULL DEFAULT 0,
  notes              TEXT,
  sent_at            TIMESTAMP,
  external_ref       TEXT,        -- third-party accounting system's invoice id/number (system of record)
  external_status    TEXT,        -- status synced/entered from the third-party system
  external_synced_at TIMESTAMP,
  created_by         UUID NOT NULL,
  created_at         TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at         TIMESTAMP NOT NULL DEFAULT NOW()
);

-- immutable after invoice creation — copied from SO items
CREATE TABLE invoice_items (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  invoice_id   UUID NOT NULL REFERENCES invoices(id),
  product_id   UUID NOT NULL,               -- ref: inventory service (no local FK)
  description  TEXT,
  quantity     NUMERIC(12,4) NOT NULL,
  unit_price   NUMERIC(15,2) NOT NULL,
  discount_pct NUMERIC(5,2) NOT NULL DEFAULT 0,
  created_at   TIMESTAMP NOT NULL DEFAULT NOW()
);

-- immutable — no UPDATE or DELETE; corrections via new payment record
CREATE TABLE payments (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  invoice_id      UUID NOT NULL REFERENCES invoices(id),
  amount          NUMERIC(15,2) NOT NULL,
  payment_method  TEXT NOT NULL,  -- 'bank_transfer'|'cash'|'cheque'|'credit_card'
  payment_date    TIMESTAMP NOT NULL,
  reference       TEXT,
  notes           TEXT,
  created_by      UUID NOT NULL,
  created_at      TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE credit_notes (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id        UUID NOT NULL,
  invoice_id    UUID NOT NULL REFERENCES invoices(id),
  customer_id   UUID NOT NULL,             -- ref: sales service (no local FK)
  credit_number TEXT NOT NULL UNIQUE,      -- internal no., from running_number:credit_note:format (e.g. CN-2026-00001)
  status        TEXT NOT NULL DEFAULT 'draft',
                -- draft|issued|applied|cancelled
  reason        TEXT NOT NULL,
  amount        NUMERIC(15,2) NOT NULL,
  issue_date    TIMESTAMP,
  notes         TEXT,
  external_ref       TEXT,        -- third-party system's credit note id/number
  external_status    TEXT,
  external_synced_at TIMESTAMP,
  created_by    UUID NOT NULL,
  created_at    TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at    TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE expense_claims (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id            UUID NOT NULL,
  purchase_order_id UUID NOT NULL,         -- ref: procurement service (no local FK)
  vendor_id         UUID NOT NULL,         -- ref: procurement service (no local FK)
  status            TEXT NOT NULL DEFAULT 'pending',
                    -- pending|approved|paid|cancelled
  claim_number      TEXT NOT NULL UNIQUE,  -- internal no., from running_number:expense_claim:format (e.g. EXP-2026-00001)
  amount            NUMERIC(15,2) NOT NULL,
  due_date          TIMESTAMP NOT NULL,
  paid_amount       NUMERIC(15,2) NOT NULL DEFAULT 0,
  notes             TEXT,
  approved_by        UUID,
  approved_at        TIMESTAMP,
  external_ref       TEXT,        -- third-party system's expense/bill id/number
  external_status    TEXT,
  external_synced_at TIMESTAMP,
  created_by        UUID NOT NULL,
  created_at        TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at        TIMESTAMP NOT NULL DEFAULT NOW()
);

-- immutable — no UPDATE or DELETE
CREATE TABLE expense_payments (
  id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  expense_claim_id  UUID NOT NULL REFERENCES expense_claims(id),
  amount            NUMERIC(15,2) NOT NULL,
  payment_method    TEXT NOT NULL,
  payment_date      TIMESTAMP NOT NULL,
  reference         TEXT,
  notes             TEXT,
  created_by        UUID NOT NULL,
  created_at        TIMESTAMP NOT NULL DEFAULT NOW()
);
```

---

## Endpoints

| Method | Path | Auth | Permission |
|--------|------|------|------------|
| GET | /invoices | JWT | `finance:invoices:read` |
| POST | /invoices | JWT | `finance:invoices:create` |
| GET | /invoices/:id | JWT | `finance:invoices:read` |
| PATCH | /invoices/:id | JWT | `finance:invoices:update` |
| POST | /invoices/:id/send | JWT | `finance:invoices:update` |
| POST | /invoices/:id/cancel | JWT | `finance:invoices:update` |
| POST | /invoices/:id/link-external | JWT | `finance:invoices:update` (record third-party ref/status) |
| GET | /invoices/:id/payments | JWT | `finance:payments:read` |
| POST | /invoices/:id/payments | JWT | `finance:payments:create` |
| GET | /credit-notes | JWT | `finance:credit_notes:read` |
| POST | /credit-notes | JWT | `finance:credit_notes:create` |
| GET | /credit-notes/:id | JWT | `finance:credit_notes:read` |
| PATCH | /credit-notes/:id | JWT | `finance:credit_notes:update` |
| POST | /credit-notes/:id/issue | JWT | `finance:credit_notes:update` |
| POST | /credit-notes/:id/apply | JWT | `finance:credit_notes:update` |
| POST | /credit-notes/:id/cancel | JWT | `finance:credit_notes:update` |
| POST | /credit-notes/:id/link-external | JWT | `finance:credit_notes:update` (record third-party ref/status) |
| GET | /expense-claims | JWT | `finance:expense_claims:read` |
| POST | /expense-claims | JWT | `finance:expense_claims:create` |
| GET | /expense-claims/:id | JWT | `finance:expense_claims:read` |
| PATCH | /expense-claims/:id | JWT | `finance:expense_claims:update` |
| POST | /expense-claims/:id/approve | JWT | `finance:expense_claims:update` |
| POST | /expense-claims/:id/cancel | JWT | `finance:expense_claims:update` |
| POST | /expense-claims/:id/link-external | JWT | `finance:expense_claims:update` (record third-party ref/status) |
| GET | /expense-claims/:id/payments | JWT | `finance:expense_payments:read` |
| POST | /expense-claims/:id/payments | JWT | `finance:expense_payments:create` |

---

## List Options

| Endpoint | Allowed filter/sort columns |
|----------|-----------------------------|
| GET /invoices | `status`, `source`, `customer_id`, `issue_date`, `due_date`, `created_at` |
| GET /credit-notes | `status`, `customer_id`, `invoice_id`, `issue_date` |
| GET /expense-claims | `status`, `vendor_id`, `purchase_order_id`, `due_date`, `created_at` |

Default limit: 10 · Max limit: 1000

---

## Business Rules

1. Invoices have two creation paths — **auto** (`source = 'auto'`): created in `draft` when Finance consumes `so.delivered`, with items/subtotal/discount/VAT computed from the SO payload; and **manual** (`source = 'manual'`) via `POST /invoices`
2. **Mirror model** — the finance dept's third-party accounting system is the system of record for official tax invoices and payments. Our service produces drafts and references the external document: `POST /:id/link-external` records `external_ref` / `external_status` (manual field entry). The same applies to credit notes and expense claims
3. `payments` and `expense_payments` are **mirror records** kept for visibility, not the source of truth; `invoice.paid_amount` and status (`partially_paid` / `paid` / `overdue`) reflect payment info entered or synced from the third-party system
4. Credit note `applied` amount also reduces outstanding balance on the linked invoice
5. Expense claim auto-created in `pending` status when Finance consumes `po.received`
6. Invoices and credit notes are never deleted — cancelled only
7. `invoice_number` / `credit_number` / `claim_number` are generated from the matching `running_number:<type>:format` setting (e.g. `INV-YYYY-#####`); sequence is per-org and resets per the date token
8. Invoice totals: `subtotal` = Σ line (qty × unit_price − line discount), then order `discount_pct`, then `tax_amount` = `finance:vat_pct`% of the discounted subtotal → `total_amount`. If the SO is `included_vat`, prices are VAT-inclusive and tax is backed out instead of added
9. `invoice_items` are set at creation — copied from SO items (auto) or supplied in the `POST /invoices` body (manual) — and immutable thereafter
10. `payments` and `expense_payments` are immutable — corrections via new payment record

---

## Roles & Permissions

> Defined centrally in the IAM service. See `plan-iam.md` → Roles & Permissions.

---

## Environment Variables

```env
PORT=3006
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
| `so.delivered` | Sales | Auto-create invoice in `draft` from SO data |
| `po.received` | Procurement | Auto-create expense claim in `pending` from PO data |

**Publishes to Redis Streams:**
| Event | Payload | Consumers |
|-------|---------|-----------|
| `invoice.paid` | `{ invoiceId, orgId, customerId, amount }` | notification |
| `invoice.cancelled` | `{ invoiceId, orgId, customerId }` | notification |
| `expense_claim.approved` | `{ claimId, orgId, vendorId }` | notification |
| `expense_claim.paid` | `{ claimId, orgId, vendorId }` | notification |

---

## Notes

- `sales_order_id`, `customer_id`, `purchase_order_id`, `vendor_id` are cross-service UUIDs — no local FK constraints; `sales_order_id` is null for manual invoices
- `invoice_items` have no UPDATE/DELETE endpoints — set at creation (from SO items for auto, or the create body for manual)
- `payments` and `expense_payments` are write-once — no UPDATE/DELETE; they mirror the third-party system, which is the system of record
- Third-party accounting system is the system of record; `external_ref`/`external_status` link our drafts to it via `POST /:id/link-external` (manual entry)
