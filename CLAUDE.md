# Todo2

## What This Is

Testing Devflow

## Stack

- **Runtime:** Node.js 20+
- **Frontend:** React 19 + Vite + TypeScript
- **Backend:** Express + TypeScript
- **Database:** PostgreSQL managed via Drizzle ORM
- **CSS:** Tailwind CSS + Shadcn/ui components
- **Auth:** Session-based with express-session + connect-pg-simple
- **Package manager:** npm

## Project Structure
src/
├── client/              # React frontend (Vite)
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   ├── lib/
│   └── main.tsx
├── server/              # Express backend
│   ├── routes/
│   ├── services/
│   ├── middleware/
│   ├── db/
│   │   ├── schema.ts
│   │   └── seed.ts
│   └── index.ts
└── shared/              # Shared types between client and server

## Development Rules

### Database
- Use Drizzle ORM for all database operations
- Schema in `src/server/db/schema.ts`
- UUID primary keys with `defaultRandom()`
- All timestamp columns use `timestamptz` (`withTimezone: true`)
- Connection via `DATABASE_URL` env variable

### API Design
- Routes under `/api/`
- JSON responses: `{ data: ... }` on success, `{ error: { message, code } }` on error
- Standard status codes (200, 201, 400, 401, 403, 404, 500)
- Validate bodies with zod
- Session-based auth middleware on protected routes

### Frontend
- React Router for routing
- Shadcn/ui for form controls and layout primitives
- Tailwind v3 + PostCSS (not v4)
- TanStack Query for server state
- Typed API client in `src/client/lib/api.ts`

### Spec Adherence
- Column names, enum values, and API paths must match the spec exactly
- Flag proposed deviations in sprint summaries, do not implement them silently
- Follow branch-per-sprint workflow

## Environment Variables
DATABASE_URL=postgresql://postgres:JkY-7dMRAxqvnvwRyccP2L34WvfKSuCj@postgres.railway.internal:5432/railway
NODE_ENV=development
SESSION_SECRET=generate-a-random-string
PORT=3001

## Running Locally
```bash
npm install
npm run db:push
npm run db:seed
npm run dev
```
