# Copilot / AI Agent Instructions

Purpose
- Help an AI coding assistant be productive immediately in this repository: a small Express + Prisma task-management API.

Big picture
- Entry point: `server.js` — mounts routes under `/api` and uses `authenticateToken` for protected routes.
- Routes: `routes/auth.js` (registration/login/profile) and `routes/tasks.js` (tasks + subtasks). All task routes are protected via middleware.
- Business logic: `services/taskServices.js` contains data layer + domain rules (status mapping, date handling, user scoping).
- DB layer: `lib/prisma.js` exports a Prisma client configured to reuse a global instance in development. Schema lives in `prisma/schema.prisma`.

Key conventions & patterns (do not change without CI + tests)
- JSON response shape: handlers return objects with `success` boolean, `message` or `error`, and `data` (when applicable). Follow this shape for consistency.
- Auth: JWT tokens are expected as `Authorization: Bearer <token>`. Secret variable is `JWT_SECRET` (default fallback exists in code).
- User scoping: Service functions always accept `userId` and enforce access by querying with `where: { userId }` or related checks.
- Status enum mapping: task status sometimes uses `in_progress` in Prisma but client-side uses `in-progress`. Use the same conversion logic as `services/taskServices.js`.
- Error handling: services throw Errors with human messages. Routes translate these into JSON responses and HTTP codes (many TODOs exist — preserve current structure when patching).

Developer workflows / useful commands
- Start dev server (auto-reload): `npm run dev` (uses `nodemon server.js`).
- Start production-like server: `npm start`.
- Prisma: `npm run db:generate`, `npm run db:push`, `npm run db:migrate`, `npm run db:studio`.
- Environment notes: set `JWT_SECRET` and `DATABASE_URL` before running migrations or the server.

Files to read first when changing behavior
- `server.js` — middleware ordering, global error handler, route mounts.
- `middleware/auth.js` — token parsing, JWT verify, user verification via Prisma; sets `req.user`.
- `routes/tasks.js` — current HTTP shape and status codes; many TODO comments show expected improvements.
- `services/taskServices.js` — transactional logic, validations, and Prisma usage (subtasks cascade, date parsing).
- `lib/prisma.js` & `prisma/schema.prisma` — Prisma client instantiation and DB schema.

Examples (copyable)
- Bearer header: `Authorization: Bearer <jwt>`
- Create task (POST `/api/tasks`) body example:
  {
    "title": "Write docs",
    "description": "Finish API docs",
    "status": "todo",
    "priority": "high",
    "dueDate": "2025-12-31",
    "subtasks": [{ "title": "Draft" }]
  }

Where to add features
- Add route-level validation and status codes in `routes/*` (they currently mostly return JSON objects; HTTP codes are TODOs).
- Business rules belong in `services/*` (keep controllers thin, call services, map errors to responses).

Testing & debugging tips
- Use `npm run dev` and hit endpoints with Postman or curl. Check console logs and `process.env.NODE_ENV` to enable dev behavior.
- To inspect DB during development, use `npm run db:studio`.
- Prisma client is single-instance aware (see `lib/prisma.js`) — don't reinstantiate elsewhere.

Notes for agents
- Preserve response shapes and existing TODO comments unless the change is intentionally refactoring responses across the app.
- Avoid changing global error handling without updating `server.js` and route-level handlers.
- When adding fields to Prisma models, update `prisma/schema.prisma` and run migrations (`npm run db:migrate`), then `prisma generate`.

If anything is unclear or you want this trimmed/expanded, tell me which section to adjust.
