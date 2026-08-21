# Task Management App

A full-stack task management application with per-user auth, file attachments, live weather
context, and email notifications.

- **Backend:** NestJS 10 + MongoDB (Mongoose) + JWT auth
- **Frontend:** Next.js 14 (App Router) + TypeScript + Tailwind CSS + React Query + Zustand
- **Integrations:** Nodemailer (email), Cloudinary (file storage), OpenWeatherMap (weather)

---

## 1. Features

- Register / log in with hashed passwords (`bcryptjs`) and JWT bearer auth
- Tasks are private per user — every query and mutation is scoped to `req.user._id`
- Full CRUD on tasks: title, description, status, priority, due date, location, file attachment
- Filtering by status, priority, due-date range, and free-text search
- Server-side pagination and sorting
- **Email:** confirmation email on task creation, notification email when a task is marked `DONE`
  (fails silently and logs to console in dev if no SMTP creds are set — it never blocks the request)
- **File upload:** attach an image/document to a task, stored on Cloudinary, URL saved on the task
- **Weather:** each task has a `location`; the backend fetches and caches (10 min) the current
  weather for that city from OpenWeatherMap and returns it alongside the task
- Centralized exception filter → consistent JSON error shape
- DTO validation with `class-validator` on every route
- Guarded routes via a global `JwtAuthGuard` + Passport JWT strategy
- Frontend: protected routes, loading/empty/error states, toast notifications, responsive UI

---

## 2. Project Structure

```
task-management-app/
├── backend/                     # NestJS API
│   └── src/
│       ├── auth/                # register/login, JWT strategy & guard
│       ├── users/                # User schema + service
│       ├── tasks/                # Task schema, DTOs, service, controller
│       ├── email/                # Nodemailer wrapper (task created / done)
│       ├── upload/               # Cloudinary file upload
│       ├── weather/              # OpenWeatherMap client + in-memory cache
│       ├── common/               # exception filter, @CurrentUser decorator
│       ├── config/               # typed env configuration
│       ├── app.module.ts
│       └── main.ts
└── frontend/                    # Next.js app
    └── src/
        ├── app/                  # login, register, dashboard routes
        ├── components/           # TaskCard, TaskFormModal, FilterBar, Navbar, ...
        ├── store/authStore.ts    # Zustand store (JWT + user, persisted)
        ├── hooks/useTasks.ts     # React Query hooks (list/create/update/delete)
        └── lib/                  # axios instance + interceptors, shared types
```

---

## 3. Local Setup

### Prerequisites
- Node.js 18+ or 20+
- A MongoDB connection string (MongoDB Atlas free tier works fine)
- Free API keys for OpenWeatherMap and Cloudinary; SMTP creds for email (optional in dev)

### Backend

```bash
cd backend
cp .env.example .env      # fill in the values (see table below)
npm install
npm run start:dev         # http://localhost:5000/api
```

### Frontend

```bash
cd frontend
cp .env.example .env.local
npm install
npm run dev                # http://localhost:3000
```

Both `npm run build` commands (`nest build` for the backend, `next build` for the frontend) have
been verified to compile cleanly with no type errors.

---

## 4. Environment Variables

### `backend/.env`

| Variable | Required | Notes |
|---|---|---|
| `PORT` | no | defaults to 5000 |
| `MONGO_URI` | **yes** | MongoDB Atlas or local connection string |
| `JWT_SECRET` | **yes** | long random string |
| `JWT_EXPIRES_IN` | no | defaults to `7d` |
| `FRONTEND_URL` | no | used for CORS, e.g. `http://localhost:3000` |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` | no | Gmail App Password or any SMTP provider. If omitted, emails are logged to the console instead of sent — the app still works. |
| `EMAIL_FROM` | no | display name/address for outgoing mail |
| `CLOUDINARY_CLOUD_NAME` / `CLOUDINARY_API_KEY` / `CLOUDINARY_API_SECRET` | **yes, for uploads** | from cloudinary.com dashboard |
| `OPENWEATHER_API_KEY` | **yes, for weather** | free tier key from openweathermap.org |

See `backend/.env.example` for the full template.

### `frontend/.env.local`

| Variable | Notes |
|---|---|
| `NEXT_PUBLIC_API_URL` | Base URL of the backend API, e.g. `http://localhost:5000/api` in dev, your Render/Railway URL in production |

---

## 5. API Reference

All routes are prefixed with `/api`. Protected routes require `Authorization: Bearer <token>`.

| Method | Route | Description |
|---|---|---|
| POST | `/auth/register` | `{ name, email, password }` → `{ token, user }` |
| POST | `/auth/login` | `{ email, password }` → `{ token, user }` |
| GET | `/tasks` | Query: `page, limit, status, priority, search, startDate, endDate, sortBy, sortOrder` |
| POST | `/tasks` | multipart/form-data: task fields + optional `file` |
| GET | `/tasks/:id` | Single task (weather attached) |
| PATCH | `/tasks/:id` | Partial update, optional new `file` |
| DELETE | `/tasks/:id` | Deletes the task (must be owned by caller) |

Every task response includes a `weather` field (or `null` if no location / lookup failed) computed
live from OpenWeatherMap.

---

## 6. Architecture Notes

- **Auth:** Passwords are hashed with bcrypt (cost factor 10) before save; the JWT payload only
  carries `sub` (user id) and `email` — the strategy re-fetches the user on every request so a
  deleted/disabled account is rejected immediately rather than trusting a stale token payload.
- **Data isolation:** every Task document stores a `user` ObjectId reference. The service layer
  never trusts a task id alone — `findOwnedTaskOrThrow` verifies ownership and throws `403` on
  mismatch, `404` if it doesn't exist, before any read/update/delete proceeds.
- **Resilience of integrations:** email and weather calls are wrapped so a third-party outage
  never breaks the primary request — email sends are fire-and-forget with a `.catch()`, and
  weather lookups return `null` on failure instead of throwing. Weather results are cached
  in-memory per city for 10 minutes to reduce API calls.
- **Validation:** `class-validator` DTOs + a global `ValidationPipe` (whitelist + forbid unknown
  properties) sanitize every incoming payload before it reaches a controller.
- **Error handling:** a single `HttpExceptionFilter` normalizes every thrown error (validation,
  auth, not-found, unexpected) into one consistent JSON shape for the frontend to parse.
- **Frontend state:** Zustand (persisted to localStorage) holds the JWT/user for simplicity and
  fast rehydration; React Query owns all server state (tasks list/mutations) so cache
  invalidation, loading/error states, and refetching are handled declaratively instead of by hand.

---

## 7. Deployment

1. **Database:** create a free MongoDB Atlas cluster, allow network access from your backend host,
   and copy the connection string into `MONGO_URI`.
2. **Backend:** deploy `backend/` to Render, Railway, or Fly.io. Set the build command to
   `npm install && npm run build`, start command `npm run start:prod`, and add all the env vars
   from the table above (including `FRONTEND_URL` pointing at your Vercel domain for CORS).
3. **Frontend:** deploy `frontend/` to Vercel. Set `NEXT_PUBLIC_API_URL` to your live backend's
   `/api` URL in the Vercel project's environment variables.
4. **Third-party keys:** create free-tier accounts at cloudinary.com, openweathermap.org, and
   either use a Gmail App Password or a provider like Resend/SendGrid for SMTP.

---

## 8. Trade-offs / What I'd Improve With More Time

- **Refresh tokens:** currently a single long-lived JWT (7 days) is used; a refresh-token flow
  with short-lived access tokens would be more secure for production.
- **File deletion:** attachments are uploaded to Cloudinary but not deleted from Cloudinary when a
  task is deleted or an attachment is replaced — worth adding a cleanup call to avoid orphaned files.
- **Weather cache:** the in-memory cache is per-process and resets on restart/scale-out; a shared
  cache (Redis) would be better once running more than one backend instance.
- **Testing:** given the 2–3 day scope, I prioritized a working, type-safe, end-to-end system over
  writing unit/e2e tests. Next step would be Jest tests for the auth/tasks services and Playwright
  tests for the login → create task → filter flow.
- **Optimistic UI:** task mutations currently wait for the server response before updating the
  list; optimistic updates via React Query would make the dashboard feel snappier.
- **Multiple attachments:** the schema supports an array of attachments, but the UI only lets you
  attach one file at a time — multi-file upload with a small gallery view would be a nice add.
- **Search:** current search is a MongoDB regex scan; for a larger dataset this should move to a
  proper text index (`$text`) or an external search service.
