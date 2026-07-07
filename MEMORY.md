# MEMORY.md — Task & Project Management App (Capstone)

> **Source of truth.** Read this at the start of every session. Update after every meaningful change.
> Do NOT store passwords, JWT secrets, DB credentials, API keys, or tokens here.

---

## 1. Project Identity

- **Name:** TaskFlow (working title — can be changed)
- **Type:** Full-Stack Capstone Web Application
- **Purpose:** Task and project management platform for students and small teams
- **Root directory:** `/Volumes/Yadav/React/TASK ` (note trailing space in folder name)

---

## 2. Assignment Requirements

- Demonstrate full-stack capability: React frontend + Node/Express backend + MongoDB
- Authentication: JWT access token + refresh token
- CRUD operations for projects and tasks
- Protected routes (frontend + backend)
- Responsive UI
- Deployed to cloud (Vercel + Render + MongoDB Atlas)
- CI/CD pipeline (GitHub Actions)
- Docker containerisation
- API documentation (Swagger/OpenAPI)
- Tests: unit + integration + e2e

---

## 3. Locked Tech Stack

### Frontend
- React 18 + Vite + TypeScript
- Tailwind CSS v3
- React Router v6
- TanStack Query v5 (server state)
- Zustand (client-only state, used sparingly)
- Axios (HTTP client)

### Backend
- Node.js + Express + TypeScript
- MongoDB + Mongoose
- JWT (jsonwebtoken) — access + refresh tokens
- bcrypt (password hashing)
- Zod (validation)
- Helmet (security headers)
- cors (restricted)
- express-rate-limit
- Pino (logging)
- swagger-jsdoc + swagger-ui-express (API docs)

### Testing
- Vitest (frontend unit tests)
- Supertest (backend integration tests)
- Playwright (e2e tests)

### DevOps
- Docker + Docker Compose
- GitHub Actions (CI/CD)
- Vercel (frontend deployment)
- Render (backend deployment)
- MongoDB Atlas (production DB)

---

## 4. Architecture Decisions

- **Monorepo-style** with two top-level directories: `client/` and `server/`
- Shared `docker-compose.yml` at root
- Backend is a REST API (not GraphQL)
- JWT stored in httpOnly cookie (refresh token) + memory/short-lived (access token)
- No SSR — purely SPA frontend
- Mongoose ODM — no raw MongoDB driver
- Zod schemas are the single source of validation truth on the backend
- React Query handles all server state; Zustand only for auth state (current user) and UI state (modals, sidebar)
- No ORM other than Mongoose
- Pagination is cursor/offset-based (offset for simplicity at capstone scale)

---

## 5. Folder Structure (Planned)

```
TASK /
├── client/                    # React + Vite frontend
│   ├── src/
│   │   ├── api/               # Axios instances + query functions
│   │   ├── components/        # Reusable UI components
│   │   ├── features/          # Feature-level components (auth, projects, tasks)
│   │   ├── hooks/             # Custom React hooks
│   │   ├── pages/             # Route-level page components
│   │   ├── store/             # Zustand stores
│   │   ├── types/             # TypeScript types/interfaces
│   │   └── utils/             # Utility functions
│   ├── public/
│   ├── index.html
│   ├── vite.config.ts
│   ├── tsconfig.json
│   ├── tailwind.config.ts
│   └── package.json
│
├── server/                    # Express backend
│   ├── src/
│   │   ├── config/            # DB connection, env, logger config
│   │   ├── controllers/       # Route handler functions
│   │   ├── middleware/        # Auth, error handler, rate limiter, validator
│   │   ├── models/            # Mongoose models
│   │   ├── routes/            # Express routers
│   │   ├── schemas/           # Zod validation schemas
│   │   ├── services/          # Business logic (optional layer)
│   │   ├── utils/             # Helpers (token generation, etc.)
│   │   └── index.ts           # App entry point
│   ├── tsconfig.json
│   └── package.json
│
├── docker-compose.yml
├── .github/
│   └── workflows/
│       └── ci.yml
├── .gitignore
├── README.md
└── MEMORY.md
```

---

## 6. Database Models

### User
```
_id, name, email (unique), passwordHash, createdAt, updatedAt
```
- Has many Projects (via `owner` field on Project)
- Refresh tokens stored separately or embedded (TBD — lean toward a separate `refreshTokens` array on User, capped)

### Project
```
_id, title, description, owner (ref: User), status (active|archived), 
color, createdAt, updatedAt
```
- Has many Tasks

### Task
```
_id, title, description, project (ref: Project), assignee (ref: User, optional),
status (todo|in-progress|completed), priority (low|medium|high),
dueDate, tags[], createdAt, updatedAt
```

---

## 7. API Endpoints (Planned)

### Auth
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
POST   /api/auth/refresh
GET    /api/auth/me
```

### Projects
```
GET    /api/projects              list (paginated, search, filter)
POST   /api/projects              create
GET    /api/projects/:id          get one
PUT    /api/projects/:id          update
DELETE /api/projects/:id          delete
GET    /api/projects/:id/tasks    tasks for a project
```

### Tasks
```
GET    /api/tasks                 list (paginated, search, filter, sort)
POST   /api/tasks                 create
GET    /api/tasks/:id             get one
PUT    /api/tasks/:id             update
DELETE /api/tasks/:id             delete
```

### Dashboard
```
GET    /api/dashboard/stats       summary stats for current user
```

---

## 8. Authentication Design

- `POST /api/auth/login` returns:
  - `accessToken` (short-lived, e.g. 15 min) in JSON response body
  - `refreshToken` (long-lived, e.g. 7 days) in httpOnly cookie
- `POST /api/auth/refresh` reads cookie, validates, issues new access token
- `POST /api/auth/logout` clears the httpOnly cookie server-side
- Access token stored in memory (Zustand store), NOT localStorage
- Protected backend routes use `Authorization: Bearer <accessToken>` header
- Auth middleware decodes and attaches `req.user` to request

---

## 9. Environment Variables

### Server (`server/.env`)
- `PORT`
- `MONGODB_URI`
- `JWT_ACCESS_SECRET`
- `JWT_REFRESH_SECRET`
- `JWT_ACCESS_EXPIRES_IN`
- `JWT_REFRESH_EXPIRES_IN`
- `CLIENT_ORIGIN`
- `NODE_ENV`

### Client (`client/.env`)
- `VITE_API_BASE_URL`

---

## 10. Completed Work

- [x] Initial scaffolding: client (Vite + React + TS + Tailwind) and server (Express + TS)
- [x] Git repository initialization and connection to GitHub remote
- [x] MEMORY.md created

---

## 11. Current Work

- [ ] MongoDB connection setup
- [ ] User model creation
- [ ] Auth routes + JWT logic

---

## 12. Pending Work

- [ ] Project CRUD
- [ ] Task CRUD
- [ ] Frontend: routing, layout, auth pages
- [ ] Frontend: Dashboard, Projects, Tasks pages
- [ ] Seed script with demo data
- [ ] Docker + Docker Compose
- [ ] GitHub Actions CI
- [ ] Swagger docs
- [ ] Tests (unit, integration, e2e)
- [ ] Deployment config (Vercel + Render + Atlas)
- [ ] README

---

## 13. Known Bugs

*None yet.*

---

## 14. Important Commands

```bash
# Root — will be updated as scripts are added

# Client
cd client
npm install
npm run dev           # dev server on :5173
npm run build
npm run test          # vitest

# Server
cd server
npm install
npm run dev           # ts-node-dev / nodemon on :5000
npm run build
npm run test          # vitest/jest

# Docker (from root)
docker compose up --build
docker compose down

# e2e (from root, after both servers running)
npx playwright test
```

---

## 15. Testing Status

| Layer | Framework | Status |
|-------|-----------|--------|
| Frontend unit | Vitest | Not started |
| Backend integration | Supertest + Vitest | Not started |
| E2E | Playwright | Not started |

---

## 16. Docker Status

- `docker-compose.yml` — Not created yet
- Planned services: `client`, `server`, `mongo` (dev only)

---

## 17. CI/CD Status

- `.github/workflows/ci.yml` — Not created yet
- Planned: lint + type-check + test on push/PR to main

---

## 18. Deployment Status

| Target | Service | Status |
|--------|---------|--------|
| Frontend | Vercel | Not configured |
| Backend | Render | Not configured |
| Database | MongoDB Atlas | Not configured |

---

## 19. Important Decisions and Reasons

| Decision | Reason |
|----------|--------|
| Monorepo (client + server in one repo) | Simpler for a capstone, single GitHub repo, shared tooling |
| Offset pagination (not cursor) | Simpler to implement; dataset size is small |
| httpOnly cookie for refresh token | Prevents XSS access to long-lived token |
| Access token in memory (Zustand) | Not persisted across hard refresh — trade-off accepted for capstone |
| Pino for logging | Lightweight, structured JSON logs, good Render compatibility |
| Tailwind CSS v3 (not v4) | Stable, widely documented, easier for capstone timeline |
| Zod on backend only (initially) | Keep scope manageable; can add client-side Zod later |

---

## 20. Change Log

| Date | Change |
|------|--------|
| 2026-07-07 | Project directory inspected — empty. MEMORY.md created. |

---

## 21. Next Recommended Step

**Scaffold the client:**
```bash
cd "/Volumes/Yadav/React/TASK "
npm create vite@latest client -- --template react-ts
cd client
npm install
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
npm install react-router-dom @tanstack/react-query zustand axios
```
Then scaffold the server:
```bash
cd "/Volumes/Yadav/React/TASK "
mkdir server && cd server
npm init -y
npm install express mongoose cors helmet express-rate-limit pino jsonwebtoken bcrypt zod swagger-jsdoc swagger-ui-express
npm install -D typescript @types/express @types/node @types/cors @types/bcrypt @types/jsonwebtoken ts-node-dev
npx tsc --init
```
