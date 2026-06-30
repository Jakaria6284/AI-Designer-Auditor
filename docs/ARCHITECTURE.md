# SagBrain Wiki — Architecture hello jakaria

A collaborative knowledge-base platform (similar to DocBase.io) with AI-assisted document editing. Supports Markdown authoring, HTML file uploads (stored in S3), team/group-based permissions, full-text search, file uploads, and streaming AI edits.

---

## Stack

| Layer | Technology |
|---|---|
| Backend | NestJS 10 (TypeScript), Node.js 20 |
| Frontend | Next.js 14 (App Router, TypeScript) |
| Database | PostgreSQL 16 (AWS RDS) |
| Cache / Session | Redis 7 (AWS ElastiCache) |
| File Storage | AWS S3 |
| AI | Anthropic Claude (primary) / Google Gemini (fallback) |
| Auth | JWT (access + refresh) + Google OAuth 2.0 |
| i18n | English & Japanese (next-intl) |
| Containers | Docker + Docker Compose |

---

## Repository Layout

```
wiki.sagbrain.com/
├── apps/
│   ├── backend/          # NestJS API
│   └── frontend/         # Next.js app
├── docker-compose.yml    # Local dev (Postgres + Redis + both apps)
├── docker-compose.prod.yml
├── deploy.sh             # One-command production deployment
├── Makefile              # Convenience commands
├── .env                  # Active secrets (never commit)
├── .env.example          # Template
├── README.md
└── ARCHITECTURE.md
```

---

## Backend (`apps/backend`)

### Entry point

`src/main.ts` — creates the NestJS app, sets global prefix `api`, enables CORS, registers `ValidationPipe` (with `transform: true`) and `ClassSerializerInterceptor`, mounts Swagger at `/api/docs` (dev only), listens on `PORT` (default 3001).

### Response shape

All responses go through `TransformInterceptor`, which:
1. Wraps data as `{ success: true, data: <payload>, timestamp: "<iso>" }`
2. Converts all camelCase keys in the payload to `snake_case` recursively — so frontend types can use `snake_case` throughout (`content_type`, `is_published`, `html_s3_key`, etc.)

SSE responses (content-type `text/event-stream`) bypass the interceptor.

### Module map

```
src/
├── app.module.ts               # Root module
├── config/                     # ConfigModule factories
│   ├── database.config.ts      # TypeORM DataSource options
│   ├── jwt.config.ts           # JWT secrets + expiry
│   ├── redis.config.ts         # Redis connection
│   └── aws.config.ts           # S3 credentials
├── common/
│   ├── guards/
│   │   └── jwt-auth.guard.ts   # Global JWT guard (IS_PUBLIC_KEY bypass)
│   ├── decorators/
│   │   └── current-user.ts     # @CurrentUser() param decorator
│   ├── filters/                # Global HTTP exception filter
│   └── interceptors/
│       └── transform.interceptor.ts  # Wrap + snake_case all responses
├── database/
│   ├── data-source.ts          # TypeORM DataSource (used by CLI)
│   └── migrations/
│       ├── 001_initial_schema.ts
│       ├── 002_google_oauth.ts
│       ├── 003_group_email_domain.ts
│       ├── 004_document_html_s3_key.ts
│       └── 005_favorites_and_history.ts
└── modules/
    ├── auth/         users/     teams/        groups/
    ├── documents/    comments/  tags/         uploads/
    ├── search/       ai/        reactions/    mail/
    ├── favorites/    history/   translation/
    └── redis/
```

### Feature modules

| Module | Prefix | Responsibility |
|---|---|---|
| `auth` | `/api/auth` | Register, login, logout, token refresh, Google OAuth |
| `users` | `/api/users` | Profile read/update |
| `teams` | `/api/teams` | CRUD teams, manage members (owner/admin/member roles) |
| `groups` | `/api/teams/:id/groups` | Permission groups within a team; supports `emailDomain` for domain-based auto-membership |
| `documents` | `/api/teams/:id/documents` | Document CRUD, publish/archive, version history, external sharing, HTML upload to S3, pre-signed HTML URL |
| `comments` | nested under documents | Threaded comments with soft-delete |
| `tags` | `/api/teams/:id/tags` | Document tagging |
| `uploads` | `/api/teams/:id/uploads` | Multipart file → S3, returns pre-signed URL |
| `search` | `/api/teams/:id/search` | PostgreSQL full-text search (`gin` index on `tsvector`) |
| `ai` | nested under documents | SSE streaming AI edits (Anthropic or Gemini), auto-saves version |
| `reactions` | nested under documents | Emoji reactions on documents |
| `favorites` | `/api/teams/:id/favorites` | Add/remove/list favorite documents per user |
| `history` | `/api/teams/:id/history` | Browsing history tracking and retrieval |
| `translation` | `/api/translate` | AI-powered JA ↔ EN translation (Anthropic or Gemini) |
| `mail` | — | Email notifications via SMTP (Nodemailer): welcome, doc shared, doc updated, new comment |
| `redis` | — | Shared `ioredis` client (refresh tokens, TTL management) |

### Authentication flow

```
POST /api/auth/register  →  creates user + personal team + default group
                         →  returns { access_token, refresh_token, user }

POST /api/auth/login     →  validates email/password (bcrypt)
                         →  returns { access_token, refresh_token, user }

POST /api/auth/refresh   →  body: { refreshToken }
                         →  verifies JWT, checks Redis key
                         →  rotates token, returns { access_token, refresh_token }

POST /api/auth/logout    →  deletes all refresh tokens for user from Redis

GET  /api/auth/google         →  redirect to Google (passport-google-oauth20)
GET  /api/auth/google/callback →  restricted to @sagbrain.com; redirects to
                                   frontend /ja/google-callback?access_token=…&refresh_token=…
```

**JWT Guard** (`jwt-auth.guard.ts`) is applied globally. Individual endpoints opt out with `@SetMetadata(IS_PUBLIC_KEY, true)` (wrapped as `@Public()`).

**Refresh tokens** are stored in Redis as:
```
key:   refresh_token:{userId}:{tokenId}
value: <signed JWT>
TTL:   7 days
```

### Access control

- **Team roles** — `owner`, `admin`, `member`. Admins and owners can access all documents; members only see documents in their groups.
- **Group membership** — Explicit (added by admin) or automatic via `emailDomain`. If a group has `emailDomain = 'sagbrain.com'`, any user whose email ends with `@sagbrain.com` is treated as a member of that group for document access checks.
- **Document access check** (`canAccessDocument`) — merges explicit group memberships with domain-matched groups, then checks if the document is shared with any of those groups.

### Database schema

```
users            — id, email, name, avatar_url, password_hash (nullable),
                   google_id, auth_provider, preferred_language, timestamps

teams            — id, name, slug (unique), description, settings (jsonb), timestamps

team_members     — id, team_id, user_id, role (owner|admin|member), joined_at

groups           — id, team_id, name, description, is_default,
                   email_domain (nullable — auto-grants access to matching email users),
                   timestamps

group_members    — id, group_id, user_id, role, joined_at

documents        — id, team_id, title, content (markdown text), html_content (legacy),
                   html_s3_key (S3 key for HTML uploads), content_type (markdown|html),
                   author_id, is_published, is_archived,
                   external_share_token, external_share_password_hash,
                   view_count, timestamps, deleted_at

document_groups  — document_id, group_id  (which groups can see a document)

document_versions— id, document_id, content, html_content, title,
                   version_number, author_id, created_at

document_tags    — document_id, tag_id

tags             — id, team_id, name, color, created_at

comments         — id, document_id, author_id, content, parent_id (threading),
                   is_edited, timestamps, deleted_at

reactions        — id, document_id, user_id, type, created_at

uploads          — id, team_id, document_id, filename, original_name,
                   mime_type, size, s3_key, s3_bucket, url, created_at

favorites        — id, user_id, document_id, created_at
                   UNIQUE(user_id, document_id), CASCADE deletes

browsing_history — id, user_id, document_id, team_id, viewed_at
                   INDEX(user_id, viewed_at DESC) for efficient recent queries
```

Migrations are run with:
```bash
cd apps/backend
npm run migration:run    # applies pending migrations
npm run migration:revert # rolls back last migration
```

With `synchronize: true` (development only), TypeORM also auto-syncs schema from entities.

### HTML document flow

HTML files are NOT stored as database text. Instead:

1. `POST /api/teams/:teamId/documents/upload-html` — receives multipart file, uploads raw buffer to S3 at `teams/{teamId}/html/{uuid}.html` with `Content-Type: text/html; charset=utf-8`, stores the S3 key in `documents.html_s3_key`.
2. `GET /api/teams/:teamId/documents/:docId/html-url` (authenticated) — generates a 1-hour pre-signed S3 `GetObject` URL with `ResponseContentType: text/html`.
3. `GET /api/documents/shared/:token/html-url` (public) — same, using a share token instead of auth.
4. Frontend renders the HTML in an `<iframe src={presignedUrl}>` so the browser opens it natively.

### AI editing (SSE)

`POST /api/teams/:teamId/documents/:docId/ai/edit` — accepts `{ prompt }`.
Streams back an SSE response (`text/event-stream`). The service picks Anthropic if `ANTHROPIC_API_KEY` is set, otherwise Gemini. After the stream completes it auto-saves a new `document_version`.

---

## Frontend (`apps/frontend`)

### App Router structure

```
src/app/
├── layout.tsx                          # Root HTML shell
├── page.tsx                            # Root redirect
├── shared/
│   └── [token]/page.tsx                # Public share link (no auth, no locale)
└── [locale]/                           # en | ja
    ├── layout.tsx                      # next-intl LocaleProvider
    ├── providers.tsx                   # React Query + Zustand hydration
    ├── page.tsx                        # Locale redirect
    ├── (auth)/
    │   ├── login/page.tsx
    │   ├── register/page.tsx
    │   └── google-callback/page.tsx    # Receives tokens from OAuth redirect
    └── (app)/
        ├── layout.tsx                  # Auth guard + sidebar shell (mounted pattern)
        ├── dashboard/page.tsx
        └── teams/[teamId]/
            ├── docs/page.tsx           # Document list
            ├── docs/new/page.tsx       # Create document
            ├── docs/[docId]/page.tsx   # View document + comments
            ├── docs/[docId]/edit/page.tsx  # AI-assisted edit
            ├── groups/page.tsx         # Group list + create
            ├── groups/[groupId]/page.tsx   # Group detail + members
            ├── search/page.tsx
            └── settings/page.tsx       # Team settings + members
```

### Auth flow (client-side)

1. Login/register → backend returns `{ access_token, refresh_token, user }`.
2. `useAuthStore.login()` calls `setToken()` + `setRefreshToken()` + `setStoredUser()`.
3. `setToken()` writes to **both** `localStorage` and a `document.cookie` (`auth-token`).
4. `middleware.ts` reads the cookie server-side to protect routes before hydration.
5. The `(app)/layout.tsx` uses a `mounted` state pattern — returns `<LoadingScreen />` until `useEffect` fires, preventing SSR/client hydration mismatches caused by `localStorage` reads.
6. On 401, `apiClient` interceptor reads the refresh token from localStorage, calls `/api/auth/refresh`, rotates tokens, retries the original request.
7. Logout calls `clearAuth()` which removes both localStorage keys and the cookie.

### State management

| Store | Library | Contents |
|---|---|---|
| `auth.store.ts` | Zustand + `persist` | `user`, `isAuthenticated`, `isLoading` |
| `team.store.ts` | Zustand + `persist` | `teams[]`, `currentTeamId` |

Server state (lists, documents, etc.) is managed entirely through **React Query** hooks in `src/hooks/`.

### API client (`src/lib/api.ts`)

Single `axios` instance pointed at `NEXT_PUBLIC_API_URL` (default `http://localhost:3001`).

- **Request interceptor** — injects `Authorization: Bearer <token>` from localStorage.
- **Response interceptor** — unwraps `{ success, data, timestamp }` envelope; on 401, silently refreshes token via `/api/auth/refresh` and retries; on failure clears auth and redirects to login.

Frontend types use `snake_case` throughout (matching the backend's `TransformInterceptor` output).

### Key React Query hooks

| Hook | Endpoint |
|---|---|
| `useDocuments` | `GET /teams/:id/documents` |
| `useDocument` | `GET /teams/:id/documents/:docId` |
| `useCreateDocument` | `POST /teams/:id/documents` |
| `useUpdateDocument` | `PATCH /teams/:id/documents/:docId` |
| `useTeams` / `useTeam` | `GET /teams` / `GET /teams/:id` |
| `useGroups` / `useGroup` | `GET /teams/:id/groups` |
| `useSearch` | `GET /teams/:id/search?q=…` |
| `useDocumentVersions` | `GET /teams/:id/documents/:docId/versions` |
| `useComments` | `GET /teams/:id/documents/:docId/comments` |
| `useFavorites` / `useFavoriteStatus` | `GET /teams/:id/favorites` / `GET .../status` |
| `useToggleFavorite` | `POST/DELETE /teams/:id/favorites/:docId` |
| `useBrowsingHistory` | `GET /teams/:id/history` |
| `useClearHistory` | `DELETE /teams/:id/history` |
| `useTranslation` | `POST /translate` |
| `useAiEdit` | SSE via `EventSource` |

### DocumentViewer

Handles both content types:
- **Markdown** — rendered with `marked` + sanitized with `DOMPurify`.
- **HTML (S3)** — fetches a pre-signed URL from `/teams/:id/documents/:docId/html-url` (or `/documents/shared/:token/html-url` for public links), renders in `<iframe src={url}>`. Includes an "Open in browser" button that opens the URL in a new tab.
- **HTML (legacy text)** — falls back to `<iframe srcdoc={html_content}>` for documents uploaded before the S3 migration.

### Middleware (`middleware.ts`)

Runs on every non-static request.

- Reads `auth-token` cookie (set by `setToken()`) or `Authorization` header.
- **Protected routes** (`/dashboard`, `/teams/**`) — redirect to `/{locale}/login` if no token.
- **Auth routes** (`/login`, `/register`) — redirect to `/{locale}/dashboard` if token present.
- Falls through to `next-intl` middleware for locale detection/redirect.

### Styling

Tailwind CSS v3 + Radix UI primitives + Lucide icons. Theming via CSS custom properties (HSL). Dark-mode class strategy configured but not yet wired to a toggle.

---

## Docker

### Local development

```bash
docker compose up        # starts postgres:16, redis:7, migrate, backend, frontend
```

| Service | Port | Notes |
|---|---|---|
| postgres | 5432 | volume `postgres_data` |
| redis | 6380 (host) → 6379 (container) | volume `redis_data` |
| migrate | — | runs `migration:run` then exits |
| backend | 3001 | hot-reload via `nest start --watch` |
| frontend | 3000 | hot-reload via `next dev` with file polling (Windows Docker) |

Backend `.env` is overridden by `docker-compose.yml` to point `DB_HOST=postgres` and `REDIS_HOST=redis`.

### Production

`docker-compose.prod.yml` runs only the two app containers — database and Redis are external (AWS RDS + ElastiCache). Backend image: Node 20 Alpine, runs compiled `dist/main`. Frontend image: multi-stage build, Next.js standalone output.

---

## Environment Variables

### Backend

```
NODE_ENV=development
PORT=3001
API_PREFIX=api
FRONTEND_URL=http://localhost:3000

DB_HOST=           DB_PORT=5432      DB_NAME=sagbrain_wiki
DB_USER=           DB_PASSWORD=      DB_SSL=false

JWT_ACCESS_SECRET=        JWT_REFRESH_SECRET=
JWT_ACCESS_EXPIRES_IN=15m JWT_REFRESH_EXPIRES_IN=7d

REDIS_HOST=localhost  REDIS_PORT=6379  REDIS_PASSWORD=  REDIS_DB=0

AWS_REGION=ap-northeast-1  AWS_ACCESS_KEY_ID=  AWS_SECRET_ACCESS_KEY=
AWS_S3_BUCKET=sagbrain-wiki-uploads

ANTHROPIC_API_KEY=   # takes priority over Gemini if both are set
GEMINI_API_KEY=

GOOGLE_CLIENT_ID=    GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=http://localhost:3001/api/auth/google/callback

MAIL_HOST=  MAIL_PORT=  MAIL_USER=  MAIL_PASS=  MAIL_FROM=noreply@sagbrain.com

CORS_ORIGINS=http://localhost:3000
```

### Frontend

```
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXTAUTH_SECRET=
NEXTAUTH_URL=http://localhost:3000
```

---

## Known limitations / future work

- **Test suite** — 39 unit tests cover mail, translation, favorites, and history. No frontend unit tests yet.
- **Google OAuth restricted** to `@sagbrain.com` domain (`google.strategy.ts`).
- **Real-time collaboration** not implemented (no WebSockets).
- **Rate limiting** is global (100 req/60 s) — not per-endpoint.
- **Full-text search** uses PostgreSQL `tsvector`; phrase search and ranking are limited.
- **`document.groups` not populated** in list responses — the API returns `document_groups` (join table), but the frontend `Document.groups` field maps directly. Document cards show groups only on the detail view.
- **Dark mode** — class strategy is configured in Tailwind but no UI toggle is wired up yet.
