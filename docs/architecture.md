# ECOM_OPPO Architecture

Backend architecture for the ECOM_OPPO FastAPI REST API:

- Authentication (`specs/user-authentication/`)
- Product catalog & admin inventory (`specs/002-product-catalog/plan.md`)
- Orders & checkout (`specs/003-orders-checkout/plan.md`)

**Stack**: FastAPI, SQLAlchemy (async), PostgreSQL (production via asyncpg), SQLite
(dev/tests), Alembic, JWT (python-jose), bcrypt (passlib), structlog.

## Request Flow Diagram

### Auth flows (`/auth/*`)

```mermaid
flowchart TD
    C[Client] -->|HTTP| AR[Auth Router<br/>app/routers/auth.py]
    AR --> RL[Rate limit deps<br/>app/dependencies/rate_limit.py]
    AR --> AS[AuthService<br/>app/services/auth_service.py]
    AS --> UR[UserRepository<br/>app/repositories/user_repository.py]
    UR --> DB[(PostgreSQL / SQLite<br/>SQLAlchemy AsyncSession)]
    AS --> SEC[Security<br/>app/core/security.py]
    SEC --> JWT[JWT issue/verify]
    SEC --> BC[bcrypt hash/verify]
    AR --> LOG[structlog events]
    DB --> UR --> AS --> AR --> C
```

### Product flows (`/products`)

Public read paths do not require a token. Admin writes require `Authorization: Bearer`
and `role === "admin"` resolved from the database (not JWT claims alone).

```mermaid
flowchart TD
    C[Client] -->|HTTP| PR[Products Router<br/>app/routers/products.py]

    PR -->|GET list/detail| PS[ProductService<br/>app/services/product_service.py]
    PR -->|POST PUT DELETE| AD[require_admin<br/>app/dependencies/auth.py]
    AD --> CU[get_current_user<br/>JWT + DB role]
    CU --> ASvc[AuthService]
    AD --> PS

    PS --> PREPO[ProductRepository<br/>app/repositories/product_repository.py]
    PREPO --> DB[(PostgreSQL / SQLite<br/>SQLAlchemy AsyncSession)]

    PR --> LOG[structlog<br/>product_list / create / update / delete]

    DB --> PREPO --> PS --> PR --> C
```

### Order flows (`/orders*`)

All order routes require `Authorization: Bearer`. Checkout is **customer-only**
(`role === "customer"`). Admin list, filter, and status updates require `role === "admin"`.
Order detail is available to the order owner or an admin.

Checkout runs in a **single transaction**: validate stock, snapshot line prices/names,
persist order + line items, decrement `products.quantity`. Cancel restock (admin PATCH to
`cancelled`) restores stock once per order via internal `stock_restored` flag.

```mermaid
flowchart TD
    C[Client] -->|HTTP| OR[Orders Router<br/>app/routers/orders.py]

    OR -->|POST /orders| RC[require_customer<br/>app/dependencies/auth.py]
    OR -->|GET /orders/me<br/>GET /orders/id| CU[get_current_user]
    OR -->|GET /orders<br/>PATCH status| RA[require_admin]

    RC --> CU
    RA --> CU
    CU --> ASvc[AuthService]

    OR --> OS[OrderService<br/>app/services/order_service.py]
    OS --> OREPO[OrderRepository<br/>app/repositories/order_repository.py]
    OS -->|checkout / restock| PREPO[ProductRepository<br/>get_by_ids / adjust_quantity]
    OREPO --> DB[(PostgreSQL / SQLite<br/>SQLAlchemy AsyncSession)]
    PREPO --> DB

    OR --> LOG[structlog<br/>order_checkout / order_list / order_get / order_status_update]

    DB --> OREPO --> OS --> OR --> C
    DB --> PREPO --> OS
```

### End-to-end path (single request)

```mermaid
flowchart LR
    subgraph HTTP
        R[Routers]
        D[Dependencies]
    end
    subgraph Domain
        S[Services]
        REPO[Repositories]
    end
    subgraph Infra
        M[Models / ORM]
        DB[(Database)]
        CFG[config.py + database.py]
    end

    Client --> R
    R --> D
    D --> S
    S --> REPO
    REPO --> M
    M --> DB
    CFG --> DB
```

## Folder Structure

Reflects the implemented layout plus orders modules from
`specs/003-orders-checkout/plan.md`. Items marked **(planned)** are specified but not
yet in the repo.

```text
app/
├── main.py                          # App factory, router wiring, exception handlers
├── config.py                        # pydantic-settings (DB URL, JWT, bcrypt)
├── database.py                      # Async engine, session factory, lifecycle hooks
├── core/
│   └── security.py                  # JWT + password hashing
├── models/
│   ├── user.py                      # User ORM
│   ├── product.py                   # Product ORM
│   └── order.py                     # Order, OrderLineItem ORM (planned)
├── schemas/
│   ├── auth.py                      # Auth request/response models
│   ├── product.py                   # ProductWrite, ProductResponse
│   └── order.py                     # OrderCreate, OrderResponse, OrderStatusUpdate (planned)
├── repositories/
│   ├── user_repository.py           # Async user data access
│   ├── product_repository.py        # Product CRUD + search + stock helpers (planned: adjust_quantity)
│   └── order_repository.py          # Order CRUD + list filters (planned)
├── services/
│   ├── auth_service.py              # Register, login, get_current_user
│   ├── product_service.py           # Catalog business logic
│   └── order_service.py             # Checkout, status, list/get (planned)
├── routers/
│   ├── auth.py                      # /auth/register, /login, /me, versioned aliases
│   ├── products.py                  # /products CRUD
│   └── orders.py                    # /orders checkout & management (planned)
└── dependencies/
    ├── rate_limit.py                # Register/login rate limits
    └── auth.py                      # get_current_user, require_admin, require_customer (planned)

alembic/
├── env.py                           # Async migration env (when wired)
└── versions/
    ├── *_create_users_table.py      # (when wired)
    ├── *_create_products_table.py   # (when wired)
    └── *_create_orders_tables.py    # orders + order_line_items (planned)

tests/
├── conftest.py                      # AsyncClient, DB fixtures, JWT helpers
├── unit/                            # Security, product/order service unit tests
├── integration/                     # Endpoint flows (auth, products, orders)
└── contract/                        # OpenAPI + public allowlist policy

specs/
├── user-authentication/             # Auth spec, plan, contracts
├── 002-product-catalog/             # Product spec, plan, contracts, tasks
└── 003-orders-checkout/             # Orders spec, plan, contracts, tasks
    ├── spec.md
    ├── plan.md
    ├── data-model.md
    ├── contracts/orders-api.yaml
    └── tasks.md

docs/
├── architecture.md                  # This file
├── design/api-contract-draft.md     # Cross-feature API summary
└── superpowers/specs/2026-05-28-orders-checkout-design.md
```

## Database ERD

Implemented tables: `users`, `products`. Orders tables are defined in
`specs/003-orders-checkout/data-model.md` and marked **(planned)** until migration lands.

```mermaid
erDiagram
    USERS {
        int id PK
        string email UK
        string password_hash
        string full_name
        string role
        timestamptz created_at
    }

    PRODUCTS {
        int id PK
        string name
        text description
        string sku UK
        numeric price
        int quantity
        string category
        string image_url
        timestamptz created_at
        timestamptz updated_at
    }

    ORDERS {
        int id PK
        int user_id FK
        string status
        numeric total_amount
        text shipping_address
        bool stock_restored
        timestamptz created_at
        timestamptz updated_at
    }

    ORDER_LINE_ITEMS {
        int id PK
        int order_id FK
        int product_id
        string product_name
        int quantity
        numeric unit_price
    }

    USERS ||--o{ ORDERS : places
    ORDERS ||--o{ ORDER_LINE_ITEMS : contains
```

**Notes**

- `order_line_items.product_id` has **no FK** to `products` in v1 (hard product delete allowed; history via snapshots).
- `orders.stock_restored` is **internal only** — not exposed in API JSON.
- Line items snapshot `product_name` and `unit_price` at checkout; `total_amount` is server-computed.
- `products` has no FK to orders; checkout decrements `products.quantity` in the same transaction as order insert.
- `sku` is unique; `image_url` is NOT NULL with default `''`.
- Production target: PostgreSQL + Alembic migrations; dev/tests may use SQLite via
  `ECOM_OPPO_DATABASE_URL` or default `sqlite+aiosqlite` paths in `app/config.py`.

## Layer Responsibilities

### Routers (`app/routers/`)

- Expose HTTP endpoints; declare `response_model` on every route.
- Keep handlers thin: validate input via Pydantic, call services, map domain errors to
  HTTP status (`401`, `403`, `404`, `409`, `422`).
- **Auth router**: `POST /auth/register`, `POST /auth/login`, `GET /auth/me` (and
  `/api/v1/auth/*` aliases where registered).
- **Products router**: `GET /products` (public), `GET /products/{id}` (public),
  `POST` / `PUT` / `DELETE` (admin only, full PUT body, hard delete → `204`).
- **Orders router (planned)**:
  - `POST /orders` — customer checkout → `201` + full `Order` (nested `items`)
  - `GET /orders/me` — authenticated user's orders (`Order[]`, newest first)
  - `GET /orders/{order_id}` — owner or admin
  - `GET /orders` — admin list; optional `?status=` and `?limit=` (cap 100)
  - `PATCH /orders/{order_id}/status` — admin; free status transitions; cancel restocks once
- Emit structlog per request: `request_id`, `path`, `method`, `status_code`, `latency_ms`,
  `outcome`, and domain ids (`user_id`, `product_id`, `order_id`) where applicable.

### Dependencies (`app/dependencies/`)

- **`rate_limit.py`**: Throttle register/login by client identity.
- **`auth.py`**: Parse `Authorization: Bearer`, validate JWT, load user from DB,
  expose `get_current_user`, `require_admin` (`role == "admin"` → else `403`), and
  **`require_customer`** (planned; `role == "customer"` for checkout → else `403`).
- Role is always read from the database on protected requests, not trusted from token
  claims alone.

### Services (`app/services/`)

- Business workflows only; no direct SQL in routers.
- **`auth_service.py`**: Register (default role `customer`), login, issue/verify tokens,
  resolve current user.
- **`product_service.py`**: List with optional `search` and conditional `limit`,
  get by id, create/update/delete; normalize `image_url` to `""`; raise
  `ProductNotFound`, `DuplicateSku` for the router to map to HTTP errors.
- **`order_service.py` (planned)**:
  - `checkout()` — merge duplicate `product_id` lines, validate stock, snapshot names/prices,
    compute `total_amount`, insert order + lines, decrement inventory (one transaction)
  - `list_mine()`, `get_order()` — owner-or-admin access rules
  - `list_admin()` — optional status filter and `limit` cap
  - `update_status()` — free transitions; one-time restock on first `cancelled`
  - Domain errors: `InsufficientStockError` → 409, `ProductNotFoundForOrderError` → 404,
    `OrderNotFoundError` → 404, `ForbiddenOrderAccessError` → 403

### Repositories (`app/repositories/`)

- Async SQLAlchemy access only; return ORM instances or domain-friendly results.
- **`user_repository.py`**: Find by email/id, create user.
- **`product_repository.py`**: `list_products(search, limit)`, CRUD by id; unique `sku` at DB level;
  **planned** `get_by_ids`, `adjust_quantity` (flush only, no commit — used inside order transaction).
- **`order_repository.py` (planned)**: `create_with_line_items`, `get_by_id` (with lines),
  `list_for_user`, `list_all(status, limit)`, `update_status` + `stock_restored`.

### Models (`app/models/`)

- SQLAlchemy 2.x declarative models on shared `Base`.
- **`user.py`**: `users` table for authentication and role-based authorization.
- **`product.py`**: `products` table per `specs/002-product-catalog/data-model.md`.
- **`order.py` (planned)**: `orders` and `order_line_items` per `specs/003-orders-checkout/data-model.md`.

### Schemas (`app/schemas/`)

- Pydantic v2 models for request bodies and API responses.
- Separate persistence (ORM) from wire format where needed.
- Product list returns a plain `Product[]` JSON array (no pagination envelope).
- Order responses use nested **`items`** (not `line_items`); `stock_restored` is never serialized.

### Core & configuration

- **`app/config.py`**: Environment-driven settings (`ECOM_OPPO_*`), resolved database URL,
  JWT and bcrypt parameters.
- **`app/core/security.py`**: Password hashing and JWT create/decode helpers.
- **`app/database.py`**: Async engine, `async_sessionmaker`, `get_db_session` dependency,
  app startup/shutdown table bootstrap (`create_all`).

### Migrations (`alembic/`)

- Versioned schema changes for PostgreSQL deployments.
- Revisions: `users`, `products`, **`orders` + `order_line_items` (planned)**.
- Tests may rely on in-memory SQLite + `create_all` until Alembic is fully wired.

### Tests (`tests/`)

- **Unit**: Security helpers, service error mapping, `merge_line_items` / restock idempotency.
- **Integration**: Full HTTP flows with `httpx.AsyncClient` and test DB fixtures.
- **Contract**: OpenAPI alignment (`specs/*/contracts/*.yaml`) and route access policy
  (public product GETs; **all `/orders*` require token**).

## Public route allowlist

Endpoints callable without authentication (explicit allowlist; all others default protected):

| Method | Path |
|--------|------|
| `GET` | `/` |
| `POST` | `/auth/register`, `/auth/login`, `/auth/login-form` |
| `GET` | `/products` |
| `GET` | `/products/{product_id}` |

**Not public:** all `/orders` and `/orders/*` routes require a valid Bearer token.

Admin product writes and all admin order routes require `role === "admin"`.
Checkout (`POST /orders`) requires `role === "customer"`.

## Related documents

| Document | Purpose |
|----------|---------|
| [specs/002-product-catalog/plan.md](../specs/002-product-catalog/plan.md) | Product feature implementation plan |
| [specs/002-product-catalog/data-model.md](../specs/002-product-catalog/data-model.md) | `products` table detail |
| [specs/002-product-catalog/contracts/products-api.yaml](../specs/002-product-catalog/contracts/products-api.yaml) | Products OpenAPI contract |
| [specs/003-orders-checkout/plan.md](../specs/003-orders-checkout/plan.md) | Orders & checkout implementation plan |
| [specs/003-orders-checkout/data-model.md](../specs/003-orders-checkout/data-model.md) | `orders` / `order_line_items` detail |
| [specs/003-orders-checkout/contracts/orders-api.yaml](../specs/003-orders-checkout/contracts/orders-api.yaml) | Orders OpenAPI contract |
| [docs/design/api-contract-draft.md](./design/api-contract-draft.md) | Cross-feature route summary |
| [docs/superpowers/specs/2026-05-28-orders-checkout-design.md](./superpowers/specs/2026-05-28-orders-checkout-design.md) | Approved orders design (brainstorm) |
