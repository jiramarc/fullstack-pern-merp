# Plan: Frontend Web (`app/web`)

## Overview

React + Vite SPA at `app/web/`. Communicates exclusively through the Nginx API gateway (`/api/<service>/...`). Auth is cookie-based (httpOnly JWT). Module layout mirrors the backend service domains.

---

## Tech Stack

| Concern | Library | Reason |
|---------|---------|--------|
| Bundler | Vite 6 | First-class Bun support, fast HMR |
| UI framework | React 19 | — |
| Routing | TanStack Router | File-based, type-safe, loader pattern |
| Server state | TanStack Query | Per-resource cache, optimistic updates |
| Client state | Zustand | Auth context + org-switching state |
| UI components | shadcn/ui | Headless + accessible, Tailwind-compatible |
| Styling | Tailwind CSS v4 | — |
| Forms | React Hook Form + Zod | Matches backend Zod validation schemas |
| HTTP client | native `fetch` wrapper | No Axios; typed per-domain API modules |
| Icons | Lucide React | Used by shadcn |

---

## Directory Layout

```
app/web/
├── package.json            # @merp/web
├── vite.config.ts
├── tsconfig.json
├── index.html
├── tailwind.config.ts
├── components.json         # shadcn config
└── src/
    ├── main.tsx
    ├── router.tsx           # TanStack Router root + auth guard
    ├── api/                 # typed fetch wrappers per service
    │   ├── client.ts        # base fetch wrapper (attaches cookies, handles 401)
    │   ├── iam.ts
    │   ├── inventory.ts
    │   ├── procurement.ts
    │   ├── sales.ts
    │   ├── finance.ts
    │   └── notification.ts
    ├── stores/
    │   └── auth.ts          # Zustand: currentUser, currentOrg, permissions
    ├── hooks/
    │   ├── usePermissions.ts
    │   └── useCurrentOrg.ts
    ├── components/
    │   ├── ui/              # shadcn generated components (Button, Table, etc.)
    │   ├── layout/          # AppShell, Sidebar, TopBar, OrgSwitcher
    │   └── Can.tsx          # permission guard component
    ├── modules/
    │   ├── iam/             # login, user management, org settings, roles
    │   ├── inventory/       # products, warehouses, stock levels
    │   ├── procurement/     # vendors, purchase requests, purchase orders
    │   ├── sales/           # customers, quotations, sales orders
    │   ├── finance/         # invoices, payments, expense claims
    │   └── notification/    # notification inbox, announcement banner
    └── routes/              # TanStack Router file-based routes
        ├── __root.tsx       # root layout + auth loader
        ├── _auth/           # unauthenticated routes (login, register)
        │   ├── login.tsx
        │   └── register.tsx
        └── _app/            # authenticated routes (inside AppShell)
            ├── dashboard.tsx
            ├── inventory/
            ├── procurement/
            ├── sales/
            ├── finance/
            └── settings/
```

Each module under `src/modules/<domain>/` follows:

```
<domain>/
├── pages/          # route-level page components
├── components/     # domain-specific UI pieces
├── hooks/          # TanStack Query hooks (e.g. useOrders, useCreateOrder)
└── schemas.ts      # Zod schemas for forms (mirrors backend validation)
```

---

## Authentication & Org Switching

### Login flow
1. `POST /api/iam/auth/login` → sets `access_token` + `refresh_token` httpOnly cookies
2. `GET /api/iam/auth/me` → fetches `{ user, orgs }` → stored in Zustand `auth` store
3. TanStack Router root loader calls `/api/iam/auth/me`; if 401 → redirect to `/login`

### Org switching
- `OrgSwitcher` component calls `POST /api/iam/auth/refresh` with `{ orgId }` body
- Response sets new scoped access token cookie
- Zustand `auth.currentOrg` updated → TanStack Query cache invalidated → UI re-renders with new org context

### Token refresh
- `src/api/client.ts` intercepts 401 responses, calls `POST /api/iam/auth/refresh` once, retries the original request
- If refresh also fails → clears auth store → redirects to `/login`

---

## Permission-Based Rendering

**Zustand auth store** holds `permissions: string[]` (array of permission strings from JWT, e.g. `"sales:orders:read.*"`).

**`usePermissions()` hook** — returns `{ can: (permission: string) => boolean }`

```ts
const { can } = usePermissions()
if (can('sales:orders:create.*')) { /* show button */ }
```

**`<Can>` component**

```tsx
<Can permission="sales:orders:create.*">
  <Button>New Order</Button>
</Can>
```

Renders children only if the user holds the permission. Accepts optional `fallback` prop.

**Route-level guards** — TanStack Router loaders check permissions before rendering the page:

```ts
export const Route = createRoute({
  loader: ({ context }) => {
    if (!context.can('finance:invoices:read.*')) throw redirect({ to: '/dashboard' })
  }
})
```

---

## API Client Pattern

`src/api/client.ts` — base typed fetch wrapper:

```ts
async function apiFetch<T>(path: string, init?: RequestInit): Promise<T> {
  const res = await fetch(path, { credentials: 'include', ...init })
  if (res.status === 401) { /* refresh + retry logic */ }
  if (!res.ok) throw new ApiError(await res.json())
  return res.json() as T
}
```

Per-domain modules re-export typed functions:

```ts
// src/api/sales.ts
export const getSalesOrders = (params: SalesOrderQuery) =>
  apiFetch<PaginatedResponse<SalesOrder>>(`/api/sales/orders?${toQueryString(params)}`)

export const createSalesOrder = (body: CreateSalesOrderBody) =>
  apiFetch<SalesOrder>('/api/sales/orders', { method: 'POST', body: JSON.stringify(body) })
```

TanStack Query hooks wrap these:

```ts
// src/modules/sales/hooks/useSalesOrders.ts
export const useSalesOrders = (params: SalesOrderQuery) =>
  useQuery({ queryKey: ['sales', 'orders', params], queryFn: () => getSalesOrders(params) })
```

---

## Vite Config

```ts
// vite.config.ts
export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    proxy: {
      '/api': 'http://nginx:80',  // in Docker
    },
  },
})
```

In local dev outside Docker, proxy `/api` to `http://localhost:80` (Nginx running in Docker).

---

## Key Decisions

- **TanStack Router over React Router** — built-in type-safe search params, loader-based data fetching, and nested layouts make it more suitable for a multi-domain ERP than React Router v6
- **No global state for server data** — TanStack Query handles all server state (no Redux/Zustand for lists, orders, etc.); Zustand is only for client-side auth/org state
- **`credentials: 'include'` on all fetches** — cookies are httpOnly and SameSite; the frontend never touches JWT values directly
- **Org-scoped cache invalidation** — on org switch, call `queryClient.invalidateQueries()` to force refetch of all data under the new org context
- **shadcn/ui over a full component library** — components are copied into the repo (not a runtime dependency), fully customizable, and already built on Radix primitives for accessibility
