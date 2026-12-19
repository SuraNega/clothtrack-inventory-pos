# Technologies

Versions are the ranges in the project's `package.json` files.

## Frontend

| Technology | Version | Used for |
|---|---|---|
| React | ^19.2 | Single-page app, all screens and state |
| Vite | ^8.0 | Dev server (proxies `/api` to the backend) and production build |
| Recharts | ^3.8 | Area, bar and pie charts in Reports |
| html5-qrcode | ^2.3 | Camera QR scanning at the POS |
| lucide-react | ^1.17 | Icons |
| Web Bluetooth API | browser | Sends ESC/POS bytes to a 58 mm thermal label printer |
| Canvas API | browser | Resizes product photos before upload; draws label text for the printer |
| Google Translate widget | browser | English / Amharic toggle |
| ESLint | ^10.3 | Linting (with React Hooks rules) |

## Backend

| Technology | Version | Used for |
|---|---|---|
| Node.js | >= 18 | Runtime |
| Express | ^4.19 | REST API |
| pg (node-postgres) | ^8.12 | PostgreSQL connection pool, transactions |
| @neondatabase/serverless | ^1.1 | Postgres driver used when running on Vercel |
| jsonwebtoken | ^9.0 | JWT login sessions |
| bcryptjs | ^2.4 | Password hashing |
| express-validator | ^7.1 | Request validation on every write route |
| helmet | ^7.1 | Security HTTP headers |
| express-rate-limit | ^7.3 | 200 requests per 15 minutes per client |
| cors, morgan | ^2.8, ^1.10 | CORS, request logging |
| qrcode | ^1.5 | Server-side QR PNG generation |
| dotenv | ^16.4 | Environment configuration |
| nodemon | ^3.1 | Auto-restart in development |

## Database

| Technology | Used for |
|---|---|
| PostgreSQL | 10 tables, 7 enum types, 16 indexes, an `updated_at` trigger |
| Plain SQL files | Schema, seed data and 3 migrations (role rename, product image, discount flag), each with a small Node runner script |

## Hosting & deployment

| Option | How it works |
|---|---|
| Vercel Services | Frontend (Vite) at `/` and the Express API at `/api` from one `vercel.json`. Uses Neon / Vercel Postgres with the serverless driver. |
| Linux server | The API runs under **PM2**. A GitHub push webhook (HMAC SHA-256 checked) starts a deploy script that pulls `main`, installs packages, builds the frontend and restarts the API. |

## Why these choices

- **Plain SQL with `pg` instead of an ORM.** Checkout, refunds and product removal need explicit transactions and row locks (`FOR UPDATE`). That is easier to write and check in plain SQL.
- **Web Bluetooth instead of a native print app.** Staff print labels from the phone they already use for scanning. The printer draws the QR code itself, so only a few bytes travel over Bluetooth.
- **Postgres enum types** for roles, movement types, payment methods and return reasons. Invalid values are rejected by the database, not only by the API.
