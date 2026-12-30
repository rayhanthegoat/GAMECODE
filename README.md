# REQUNEX Trading Simulator

A full-stack virtual trading game demo by **REQUNEXLABS**. All prices and trades are fictional simulations; this app does not connect to brokers or execute real-money transactions.

## Stack
- React + TypeScript + Vite, responsive custom CSS, Recharts, Framer Motion, Lucide icons
- Node.js + Express + TypeScript, JWT authentication, bcrypt password hashing
- PostgreSQL + Prisma ORM

## Requirements
Node.js 20+ and PostgreSQL 15+.

## Local setup
1. Copy `.env.example` to `apps/server/.env` and set `DATABASE_URL` and a unique `JWT_SECRET`. Set `VITE_API_URL` in `apps/web/.env` if the API is not at the default URL.
2. From the repository root run `npm install`.
3. Run `npm run db:generate`, `npm run db:migrate`, then `npm run db:seed`.
4. Run `npm run dev`. Web: http://localhost:5173, API: http://localhost:4000.

Seeded demo account (only created by the local seed script): `demo@requnexlabs.com` / `DemoTrader2026!`. Seeded admin: `admin@requnexlabs.com` / `AdminDemo2026!`. Change/remove these before any public deployment. The seed script will not run automatically in production.

## Production / free-tier deployment
- Database: Neon or Supabase PostgreSQL (check current free-tier limits).
- API: Render or Railway (free availability/limits may change). Set `DATABASE_URL`, `JWT_SECRET`, `CLIENT_ORIGIN`; run Prisma migrations during release.
- Frontend: Vercel or Netlify. Set `VITE_API_URL` to the deployed API URL.
- Use HTTPS, a strong random JWT secret, restricted CORS, database backups, and remove demo credentials before public launch.

## Database and backups
Prisma schema is in `apps/server/prisma/schema.prisma`; migrations are generated with `npx prisma migrate dev` after configuring the database. Admin-only `GET /api/admin/backup` returns a JSON export of application records. Store exports securely; never serve the backups folder publicly. Restore is intentionally a documented operator/database procedure rather than an unauthenticated HTTP endpoint. Use provider snapshots or `pg_dump` for full disaster recovery.

## Functional scope
Registration/login, authenticated profile, simulated asset prices, server-side buy/sell calculations, portfolio positions, trade history, XP/levels, daily reward claim, missions, achievements, leaderboard, and admin overview are implemented. Price simulation is deterministic/demo-grade and is not a market feed. Forgot-password is an interface placeholder; production email delivery and reset-token workflow require an email provider. Profile image upload and external OAuth are not configured.

## Verification
The source includes TypeScript build scripts. Dependency installation, live PostgreSQL migrations, and end-to-end browser tests must be run in an environment with network access and a configured PostgreSQL database. Do not treat this README as evidence those environment-dependent tests passed.
