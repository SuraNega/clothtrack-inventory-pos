# My Contributions

**Role:** Full-stack developer · **Team:** 2 developers · **GitHub:** [SuraNega](https://github.com/SuraNega)

This page is based on `git log --author=SuraNega`: **37 of the project's 91 commits** (June to December 2026), about 13,900 lines added outside dependencies and lock files. My teammate led the refund screen, the deploy webhook and most of the printer calibration. The rest of this page covers my own work.

## Backend foundation

- Built the **first complete backend**: Express app setup, the PostgreSQL schema (10 tables, enums, indexes, trigger), seed data, JWT auth, the role guard, the error handler, and the API modules for products, sales, returns, stock, alerts, QR and reports.
- Wrote the backend API guide for the frontend developers.
- **Reworked the roles** to owner / cashier / sales. Wrote a SQL migration and a runner script, and updated the access rules on every route.

## Inventory & products

- Built **safe product removal**: write off stock, or transfer it to a new product, then soft or hard delete depending on the product's history. All of it runs in one transaction. Also added supplier handling and the removal screens in the catalog UI.
- Built the product management screen: catalog filtering, stock adjustment and QR label generation.
- Changed the SKU generator to the short `CLT-N` format, which reuses freed numbers.
- Added product photos: a database migration, plus resizing and compression in the browser before upload.

## Sales, discounts & reports

- Added **line discounts** at checkout: a migration for the discount flag, saving discounted prices in the sale, and showing them in the cart.
- Built the **personal sales report** ("My Sales") for the sales role, with its API endpoint.
- Built the **daily staff activity report** (API and UI): each staff member's sales and refunds for a chosen day.
- Built the date-picker component used for report date ranges.
- Improved the reporting and product modules in the final release.

## Frontend & UX

- Redesigned the dashboard and shared UI: dashboard cards and styles, Birr price formatting, and updates to the alerts, users, reports and POS screens.
- Rebuilt the mobile navigation and header for phone use at the counter.
- Added the `inventory-changed` event so the dashboard, alerts and reports refresh after any stock change.
- Extended the main app shell: login, cart and dashboard state, and moving between screens.

## QR labels & Bluetooth printing

- Improved QR label generation and printing, including the product category on labels (frontend and QR service).
- Worked on the Web Bluetooth ESC/POS printing utility. My part was label building and print handling. My teammate did the hardware calibration (density, gap feed, iPhone chunk timing).

## Deployment & infrastructure

- Set up **Vercel deployment**: frontend and API in one `vercel.json`, API routing under Vercel's path prefix, and a health check that reports database status.
- Added **Neon serverless Postgres** support and more flexible database configuration (connection string or separate settings, automatic SSL).
- Improved error handling for deployment (clear messages when the database is missing or unreachable).
- Made the server refuse to start without a JWT secret, cleaned up local environment configuration, and fixed sales reporting logic.

## Commit list by area

| Area | Commits |
|---|---|
| Backend foundation & roles | `451cead`, `82cb675`, `71d2a01` |
| Products & inventory | `f89c4cb`, `a957d2e`, `f2674de`, `a6852ba`, `ffa9b50`, `5d783bc` |
| Sales, discounts & reports | `e499f28`, `c9e1ccc`, `a5e165b`, `5f6ef2d` |
| Frontend & UX | `698d6a7`, `b392e62`, `9b2bf59`, `dbc6606`, `90127de`, `c4c7127` |
| QR & printing | `39942a5`, `6e53019`, `46a3846`, `57a0ab4`, `3ea36c3`, `95d4450`, `8b78850`, `a6c7223` |
| Deployment & config | `af79fd1`, `2567b82`, `c0a6df2`, `c1799b0`, `4c5d894`, `fe56048` |
| Merges | `44e0abe`, `c7cc0eb`, `3d24368`, `d00c7cb` |

Commit hashes refer to the private source repository.
