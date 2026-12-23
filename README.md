<div align="center">

# Finance Empire

**Personal finance tracking, budgeting and insights in a unified dashboard.**

`React` · `Vite` · `Zustand` · `Express` · `PostgreSQL` · `Prisma`

</div>

## Overview

Finance Empire is a full-stack personal finance application for recording transactions, understanding balances, organizing debts and goals, and exploring spending patterns. It combines structured financial records with optional AI-assisted analysis.

## Features

| Module | Capabilities |
| --- | --- |
| Dashboard | Account balances, recent transactions and trends |
| Transactions | Income, expense and transfers; categories and counterparties |
| Planning | Budgets, savings goals, recurring items and calendar |
| Debts | Debt tracking, linked requests and activity history |
| Insights | Reporting, charts and optional AI suggestions |
| User experience | Responsive PWA, multilingual UI, notifications and export |

The application provides tracking and informational analysis, not financial advice or banking integration.

## Repository map

~~~text
finance-front/
  src/pages/          Dashboard, analytics, budgets and account views
  src/store/          State and feature slices
  src/components/     Reusable finance and UI components
finance-back/
  src/controllers/    REST API operations
  src/services/       Balance, debt, AI and notification logic
  src/middleware/     Auth, validation and rate limiting
  prisma/             PostgreSQL schema and migrations
~~~

Frontend technologies include React, Vite, Tailwind CSS, Zustand, TanStack Query, Recharts, Framer Motion and i18next. The API uses Express, Prisma, PostgreSQL, JWT-based authentication, Zod and optional Redis, email and Web Push.

## Development setup

Use a supported Node.js release, npm and a **separate local PostgreSQL database**. Copy each `.env.example` and configure your own development values. The backend uses `DATABASE_URL`, `JWT_SECRET`, `CLIENT_URL` and optional provider-specific settings for email, AI, Redis and Web Push. Do not commit real credentials.

~~~bash
cd finance-back
npm ci
cp .env.example .env
npx prisma generate
npx prisma migrate dev
npm run dev
~~~

In a second terminal, from the repository root:

~~~bash
cd finance-front
npm ci
cp .env.example .env
# Set VITE_API_URL to the local API
npm run dev
~~~

## Verification

~~~bash
# finance-back/
npm test

# finance-front/
npm run lint
npm run build
~~~

Use synthetic accounts and transactions for demos and validation. Before real financial data or production deployment, independently verify access control, data consistency, backups, provider costs and secret management.
