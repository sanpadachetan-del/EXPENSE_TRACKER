# Pennywise — Expense Tracker

A responsive React expense tracker built as an internship-ready web development project. Pennywise lets users add, review, search, total, and delete expenses through a typed mock REST API backed by JSON Server.

## Features

- Add expenses with a name, amount, and category
- Review recent activity sorted by date
- See total spend, today's spend, average entry, and transaction count
- Filter by category and search by name
- Delete expenses with a confirmation step
- Responsive desktop sidebar and mobile navigation
- Loading, error, empty, and no-match states
- React hooks in active use: `useState`, `useEffect`, `useRef`, `useMemo`, and `useCallback`

## Stack

- React + TypeScript
- Vite
- Tailwind CSS
- TanStack Query
- JSON Server
- OpenAPI-generated React Query hooks

## Run locally

From the repository root:

```bash
pnpm install
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/expense-tracker run dev
```

The app runs through the Vite dev server. `artifacts/expense-tracker/db.json` is the local data source, and the app's development script starts JSON Server on port `3001`. The API server forwards `/api/expenses` requests to JSON Server so the same routes work through the Replit preview and through a regular local Vite session.

## Project map

- `src/App.tsx` — dashboard UI, form state, filtering, totals, and CRUD hooks
- `src/index.css` — visual theme, responsive styles, and motion utilities
- `db.json` — sample expense data for the mock API
- `scripts/dev.mjs` — starts Vite and JSON Server together
- `vite.config.ts` — Vite setup and local `/api` proxy
- `../../lib/api-spec/openapi.yaml` — API contract source of truth
- `../../artifacts/api-server/src/routes/expenses.ts` — preview proxy to JSON Server