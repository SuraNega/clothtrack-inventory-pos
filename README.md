# ClothTrack: Inventory & POS System for a Clothing Shop

> **Showcase repository.** This repo shows the project's features, architecture and my part in it.
> The source code is private and is **not** included here.

ClothTrack is a full-stack web app that runs the day-to-day work of a clothing shop. It covers the product catalog and stock, a POS checkout that scans QR labels with the phone camera, refunds, low-stock warnings, staff accounts with three roles, and sales and stock reports. Product QR labels print straight from the browser to a 58 mm Bluetooth thermal printer.

| | |
|---|---|
| **My role** | Full-stack developer (backend API, database, frontend, deployment) |
| **Team** | 2 developers |
| **Timeline** | June 2026 to December 2026 |
| **Stack** | React 19 · Vite · Node.js · Express 4 · PostgreSQL · JWT · Web Bluetooth |

![POS checkout](assets/screenshots/pos-checkout.png)

## Highlights

- **POS checkout with camera scanning.** Staff scan a product's QR label with the phone camera, or type the SKU. Each checkout runs as one database transaction that locks product rows (`SELECT … FOR UPDATE`), so stock cannot be oversold.
- **Bluetooth label printing from the browser.** The browser builds ESC/POS commands and sends them to a 58 mm thermal printer over Web Bluetooth. No driver or native app is needed.
- **Full stock audit trail.** Every stock change (stock-in, sale, adjustment, return, damaged) is written to a `stock_movements` log with the quantity before and after.
- **Role-based access.** Three roles (owner, cashier, sales) are enforced on every API route and in the navigation.
- **Refunds tied to the original sale.** A return must reference the sale, cannot exceed what is left to refund, and restocks only items in resellable condition.
- **Reports.** Sales summary, revenue trend, top products, sales per employee, daily staff activity, stock valuation and returns, with date-range filters and charts.
- **Amharic toggle.** The interface can switch between English and Amharic.

## By the numbers

| Item | Count |
|---|---|
| REST API endpoints | 52 (51 across feature routes, plus a health check) |
| Backend feature modules | 12 |
| Database tables | 10 (with 7 enum types and 16 indexes) |
| Frontend screens | 7 (shown or hidden by role) |
| User roles | 3 |
| Commits (whole project / mine) | 91 / 37 |

## Screenshots

| Owner dashboard | Reports & analytics |
|---|---|
| ![Dashboard](assets/screenshots/owner-dashboard.png) | ![Reports](assets/screenshots/reports-analytics.png) |

## Architecture

![System architecture](assets/architecture/system-architecture.svg)

## Documentation

- [Features](docs/features.md): what the system does, screen by screen
- [Technologies](docs/technologies.md): the stack and why each piece is used
- [Architecture](docs/architecture.md): how the frontend, API and database fit together
- [My contributions](docs/my-contributions.md): what I built, grouped by area

## License

All rights reserved. This repository is a showcase only. See [LICENSE](LICENSE).
