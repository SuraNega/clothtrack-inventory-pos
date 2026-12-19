# Architecture

![System architecture](../assets/architecture/system-architecture.svg)

ClothTrack has three parts: a React single-page app in the browser, a Node.js/Express REST API, and a PostgreSQL database. The browser also talks to two devices directly: the camera (for QR scanning) and a Bluetooth thermal printer (for labels).

## 1. Frontend (React SPA)

- Built with Vite. In development, Vite forwards `/api` and `/health` to the backend.
- One app shell with a sidebar. The screens shown depend on the logged-in user's role.
- The JWT and user profile are kept in `localStorage`. Any `401` response logs the user out everywhere in the app.
- Components send an `inventory-changed` browser event after a sale, refund or stock edit. The dashboard, alerts and reports listen for it and reload.
- Printing and scanning run fully in the browser:
  - **Scanning:** `html5-qrcode` reads the SKU from the camera, then the app calls `GET /api/products/sku/:sku`.
  - **Printing:** a utility turns a label into ESC/POS bytes and sends them in small chunks over Web Bluetooth. Chunk size and timing differ for iPhone and Android/PC.

## 2. Backend (Express REST API)

Each request passes through:

```
helmet → cors → morgan → JSON body (6 MB limit for photos)
      → rate limit → JWT authenticate → authorize(role…) → validator → controller → service → PostgreSQL
                                                                                → error handler
```

- **Public routes:** `/api/auth/*` (login), `/api/deploy/*` (webhook, checked with a shared secret), and `/health`.
- **Protected routes:** everything else needs a valid JWT. The token is checked and the user is loaded from the database on each request, so a deactivated account loses access at once.
- **Modules:** each of the 12 feature modules has its own `routes`, `controller` and `service` files.

| Module | Endpoints | Purpose |
|---|---:|---|
| auth | 3 | login, logout, current user |
| users | 6 | staff accounts, roles, password reset |
| categories | 5 | product categories |
| suppliers | 5 | suppliers |
| products | 7 | catalog, SKU lookup, stock adjust, safe removal |
| stock | 2 | stock movement log |
| sales | 4 | checkout, sale lookup, open sales for refund |
| returns | 3 | refunds |
| alerts | 3 | low-stock alerts |
| qr | 2 | QR generation, print log |
| reports | 9 | sales, staff, stock and return reports |
| deploy | 2 | deploy webhook and status |
| health | 1 | API and database status |
| **Total** | **52** | |

### Transactions

The operations that change stock run in one SQL transaction. They lock the product rows with `SELECT … FOR UPDATE` and roll everything back on error:

| Operation | Writes |
|---|---|
| Checkout | `sales`, `sale_items`, `products.quantity`, `stock_movements` |
| Refund | `returns`, `products.quantity` (resellable only), `stock_movements` |
| Stock adjust | `products.quantity`, `stock_movements` |
| Product removal | write-off or transfer to a new product, alert closing, soft or hard delete |

After stock goes down, a shared helper checks the product's threshold. It opens a low-stock alert, or closes the open one if stock is back above the threshold.

## 3. Database (PostgreSQL)

```
users ─┬─< sales ─< sale_items >─ products >─ categories
       │                              │  └──> suppliers
       ├─< returns >──────────────────┤
       ├─< stock_movements >──────────┤
       └─< qr_print_log >─────────────┤
                    low_stock_alerts >┘
```

- **10 tables:** `users`, `categories`, `suppliers`, `products`, `sales`, `sale_items`, `returns`, `stock_movements`, `low_stock_alerts`, `qr_print_log`.
- **7 enum types:** user role, movement type, payment method, return reason, return condition, refund type, print method.
- **16 indexes** on SKUs, foreign keys, dates and status flags used by reports.
- `stock_movements` stores `quantity_before`, `quantity_change` and `quantity_after` for every change, so stock history can always be traced.
- Foreign keys use `ON DELETE RESTRICT` for products that appear in sales or returns. That is why such products are hidden, not deleted.

## 4. Deployment

The same code runs in two setups:

- **Vercel Services.** `vercel.json` serves the frontend at `/` and the Express app at `/api`. The app detects Vercel, removes its own `/api` prefix, and uses the Neon serverless Postgres driver with a pool of one connection.
- **Linux server.** The API runs under PM2 behind a reverse proxy. A GitHub push to `main` calls the deploy webhook. The webhook checks the HMAC signature and starts a background script that pulls, installs, builds the frontend and restarts PM2.

The database connection reads a `DATABASE_URL`/`POSTGRES_URL` string or separate host settings. It turns on SSL for hosted databases.
