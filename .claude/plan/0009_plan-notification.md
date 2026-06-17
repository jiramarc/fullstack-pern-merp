# Service Plan — Notification

**Port:** `3004` · **Prefix:** `/api/notification`
**Domain:** In-app notifications, push notifications (FCM — web + Android + iOS), org-wide announcements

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
CREATE TABLE notifications (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL,
  org_id      UUID NOT NULL,
  type        TEXT NOT NULL,            -- free-text: 'po.approved' | 'qt.submitted' | ...
  title       TEXT NOT NULL,
  body        TEXT,
  metadata    JSONB,                    -- e.g. { poId, poNumber }
  is_read     BOOLEAN NOT NULL DEFAULT FALSE,
  read_at     TIMESTAMP,
  deleted_at  TIMESTAMP,               -- soft delete
  created_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE announcements (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id      UUID NOT NULL,
  title       TEXT NOT NULL,
  body        TEXT NOT NULL,
  metadata    JSONB,
  created_by  UUID NOT NULL,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE push_subscriptions (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL,
  fcm_token   TEXT NOT NULL UNIQUE,
  platform    TEXT NOT NULL,            -- 'web' | 'android' | 'ios'
  device_name TEXT,
  created_at  TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMP NOT NULL DEFAULT NOW()
);

-- tracks each push send attempt and result
CREATE TABLE notification_delivery_logs (
  id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  notification_id      UUID,
  push_subscription_id UUID,
  status               TEXT NOT NULL,   -- 'delivered' | 'failed' | 'token_expired'
  error_message        TEXT,
  created_at           TIMESTAMP NOT NULL DEFAULT NOW()
);
```

---

## Endpoints

| Method | Path | Auth | Permission |
|--------|------|------|------------|
| GET | /notifications | JWT | `notification:notifications:read` |
| GET | /notifications/unread-count | JWT | `notification:notifications:read` |
| PATCH | /notifications/:id/read | JWT | `notification:notifications:update` |
| POST | /notifications/read-all | JWT | `notification:notifications:update` |
| DELETE | /notifications/:id | JWT | `notification:notifications:delete` (soft delete) |
| DELETE | /notifications/read-all | JWT | `notification:notifications:delete` (bulk soft-delete all read) |
| GET | /announcements | JWT | `notification:announcements:read` |
| POST | /announcements | JWT | `notification:announcements:create` |
| GET | /announcements/:id | JWT | `notification:announcements:read` |
| PATCH | /announcements/:id | JWT | `notification:announcements:update` |
| DELETE | /announcements/:id | JWT | `notification:announcements:delete` |
| GET | /push-subscriptions | JWT | `notification:push_subscriptions:read` |
| POST | /push-subscriptions | JWT | `notification:push_subscriptions:create` |
| DELETE | /push-subscriptions/:id | JWT | `notification:push_subscriptions:delete` |

---

## List Options

| Endpoint | Allowed filter/sort columns |
|----------|-----------------------------|
| GET /notifications | `is_read`, `type`, `created_at` |
| GET /announcements | `created_at` |

Default limit: 10 · Max limit: 1000

---

## Validation Rules

**POST /announcements**
| Field | Type | Required | Rules |
|-------|------|----------|-------|
| title | string | yes | max 255 chars |
| body | string | yes | min 10 chars |
| metadata | object | no | free JSONB |

**POST /push-subscriptions**
| Field | Type | Required | Rules |
|-------|------|----------|-------|
| fcm_token | string | yes | — |
| platform | string | yes | enum: `web` \| `android` \| `ios` |
| device_name | string | no | — |

---

## Business Rules

1. Notifications are created by Redis Stream consumer only — no `POST /notifications` endpoint
2. `GET /notifications` response includes `total_unread` count in the envelope
3. Soft delete on notifications — set `deleted_at`, excluded from feed
4. Only `org_admin` / `super_admin` can create, edit, or delete announcements
5. On FCM push failure with `token_expired` or `not_registered` → auto-delete that `push_subscriptions` row
6. Every push attempt is logged to `notification_delivery_logs` (status: delivered / failed / token_expired)
7. `DELETE /notifications/read-all` must be registered before `DELETE /notifications/:id` in the Express router — otherwise Express will match `read-all` as the `:id` param

---

## Roles & Permissions

> Defined centrally in the IAM service. See `plan-iam.md` → Roles & Permissions.

---

## Environment Variables

```env
PORT=3004
DATABASE_URL=postgres://...
JWT_SECRET=...
REDIS_URL=redis://...
FIREBASE_PROJECT_ID=...
FIREBASE_CLIENT_EMAIL=...
FIREBASE_PRIVATE_KEY=...
NODE_ENV=development
```

---

## Inter-service Communication

**Consumes from Redis Streams (consumer only — publishes nothing):**
| Event | From | Action |
|-------|------|--------|
| `org_member.removed` | IAM | Notify user they have been removed from the org |
| `org_member.role_changed` | IAM | Notify user their role has changed |
| `pr.approved` | Procurement | Notify PR creator of approval |
| `pr.rejected` | Procurement | Notify PR creator of rejection |
| `pr.cancelled` | Procurement | Notify PR creator of cancellation |
| `po.approved` | Procurement | Notify PO creator of approval |
| `po.rejected` | Procurement | Notify PO creator of rejection |
| `po.ordered` | Procurement | Notify PO creator that order was placed with vendor |
| `po.cancelled` | Procurement | Notify PO creator of cancellation |
| `qt.approved` | Sales | Notify QT creator of approval |
| `qt.rejected` | Sales | Notify QT creator of rejection |
| `qt.cancelled` | Sales | Notify QT creator of cancellation |
| `qt.sent` | Sales | Notify QT creator that QT was sent to customer |
| `qt.accepted` | Sales | Notify QT creator of customer acceptance |
| `qt.rejected_by_customer` | Sales | Notify QT creator of customer rejection |
| `customer_payment_term.approved` | Sales | Notify assigned sales rep their customer's payment term is approved |
| `customer.deactivated` | Sales | Notify assigned sales rep |
| `customer.activated` | Sales | Notify assigned sales rep |
| `so.confirmed` | Sales | Notify SO creator that order is confirmed |
| `so.shipped` | Sales | Notify SO creator and customer that order has shipped |
| `so.cancelled` | Sales | Notify SO creator of cancellation |
| `invoice.paid` | Finance | Notify finance staff |
| `invoice.cancelled` | Finance | Notify finance staff of invoice cancellation |
| `expense_claim.approved` | Finance | Notify expense claim creator of approval |
| `expense_claim.paid` | Finance | Notify expense claim creator that payment was disbursed |
| `document.expiring` | Sales / Procurement / Inventory | Notify a document is nearing expiry — `assignedTo` (assigned rep) for customer docs; `uploadedBy` (the uploader) for vendor & product docs |

---

## Notes

- Soft delete on `notifications` only — `deleted_at` excludes rows from feed
- `notification_delivery_logs` is write-only internally — no read endpoint
- Push channel: FCM (Firebase Cloud Messaging) — supports web, Android, and iOS from one integration
