# CLAUDE.md — node-express-realworld-example-app

## Project Overview

A [RealWorld](https://github.com/gothinkster/realworld) spec-compliant REST API (the "Conduit" blogging platform). Implements user auth, articles, comments, favorites, follows, and tags. Intended as a reference implementation, not a production app.

---

## Tech Stack

| Layer | Technology | Version |
|---|---|---|
| Language | TypeScript | ~5.2.2 |
| Runtime | Node.js | 18.16.9 |
| Framework | Express | ~4.18.1 |
| ORM | Prisma | ^4.16.1 |
| Database | PostgreSQL | (via Prisma) |
| Auth | jsonwebtoken + express-jwt | 9.0.2 / 8.4.1 |
| Password hashing | bcryptjs | ^2.4.3 |
| Test runner | Jest + ts-jest | ^29.4.1 |
| Build/monorepo | Nx + esbuild | 17.2.6 |

---

## Key Folders and Files

```
src/
├── main.ts                                   # HTTP server entry point
├── app/
│   ├── models/
│   │   └── http-exception.model.ts           # Custom error class (errorCode + message)
│   └── routes/
│       ├── routes.ts                         # Aggregates all sub-routers under /api
│       ├── auth/
│       │   ├── auth.ts                       # auth.required / auth.optional middleware
│       │   ├── auth.controller.ts            # POST /users, POST /users/login, GET/PUT /user
│       │   ├── auth.service.ts               # createUser, login, getCurrentUser, updateUser
│       │   ├── token.utils.ts                # JWT signing helper
│       │   └── user-request.d.ts             # Express Request type extension (req.auth)
│       ├── article/
│       │   ├── article.controller.ts         # Article + comment + favorite routes
│       │   └── article.service.ts            # All article/comment/favorite business logic
│       ├── profile/
│       │   ├── profile.controller.ts         # GET /profiles/:username, follow/unfollow
│       │   └── profile.service.ts            # getProfile, followUser, unfollowUser
│       └── tag/
│           ├── tag.controller.ts             # GET /tags
│           └── tag.service.ts               # getTags
└── prisma/
    ├── schema.prisma                         # Canonical DB schema (PostgreSQL)
    ├── prisma-client.ts                      # Singleton PrismaClient (dev-cached on global)
    ├── seed.ts                               # Database seeder
    └── migrations/                           # Prisma SQL migration history
```

Config files in the root:

```
package.json          # Scripts: start / build / test (all via nx)
project.json          # Nx build (esbuild) and serve (@nx/js:node) executors
tsconfig.json         # Root TS config with project references
tsconfig.app.json     # App build — target ES2015, module ESNext, strict
tsconfig.spec.json    # Test build
jest.config.ts        # Jest config — ts-jest, node env, coverage → ./coverage/api
.eslintrc.json        # TypeScript ESLint rules
```

---

## Architecture Summary

```
HTTP request
  → cors()                       main.ts:13
  → bodyParser.json()            main.ts:14
  → routes (Router)              main.ts:16  →  src/app/routes/routes.ts
      mounted at /api
      ├── auth.controller
      ├── article.controller
      ├── profile.controller
      └── tag.controller
          ↓
      auth.required / auth.optional middleware  (auth.ts)
          ↓
      controller function         *.controller.ts
          ↓
      service function            *.service.ts
          ↓
      prisma.<model>.*()          prisma-client.ts (singleton)
          ↓
      PostgreSQL
  ← JSON response
  ← global error handler         main.ts:26–47
```

All database access lives in service files. Controllers never call Prisma directly. There is no repository layer between services and Prisma.

---

## Important Commands

```bash
# Install dependencies
npm install

# Generate Prisma client (required after schema changes)
npx prisma generate

# Run database migrations
npx prisma migrate dev

# Seed the database
npx prisma db seed

# Start dev server (tsx watch via Nx)
npm start          # → nx serve → dist/api/main.js on PORT (default 3000)

# Build for production
npm run build      # → nx build → dist/api/

# Run tests
npm test           # → nx test → jest

# Run tests with coverage
npx jest --coverage

# Lint
npx nx lint

# Open Prisma Studio (DB browser)
npx prisma studio
```

---

## Environment Variables

| Variable | Required | Default | Notes |
|---|---|---|---|
| `DATABASE_URL` | Yes | — | PostgreSQL connection string, e.g. `postgresql://user:pass@localhost:5432/conduit` |
| `JWT_SECRET` | Yes | `'superSecret'` | **Must be set in production.** Fallback is a known, insecure value. |
| `PORT` | No | `3000` | Port the Express server listens on |
| `NODE_ENV` | No | — | `development` enables Prisma client caching on `global` (`prisma-client.ts:6–14`) |

Create a `.env` file in the project root (it is git-ignored):

```
DATABASE_URL=postgresql://postgres:password@localhost:5432/conduit
JWT_SECRET=replace-with-a-strong-random-secret
PORT=3000
NODE_ENV=development
```

---

## Request Flow

1. **Middleware chain** — `cors` → `bodyParser.json` → `bodyParser.urlencoded` → router
2. **Router** — `src/app/routes/routes.ts` mounts everything at `/api`
3. **Controller** — parses request params/body, calls one or more service functions, returns JSON
4. **Service** — contains all business logic and Prisma queries; throws `HttpException` on errors
5. **Error handler** — `main.ts:26–47` maps `UnauthorizedError` → 401, `HttpException` → `errorCode`, anything else → 500

---

## Auth Flow

- **Token format**: `Authorization: Token <jwt>` or `Authorization: Bearer <jwt>`
- **Token payload**: `{ user: { id: number } }`
- **Signing**: `src/app/routes/auth/token.utils.ts` — `jwt.sign({ user: { id } }, secret, { expiresIn: '60d' })`
- **Middleware**:
  - `auth.required` — rejects requests with no or invalid token (HTTP 401)
  - `auth.optional` — validates token if present; allows anonymous requests through
- **User ID in handlers**: `req.auth?.user?.id` (typed via `user-request.d.ts`)
- **Password storage**: bcrypt hash via `bcryptjs`; compared with `bcrypt.compare()` in `auth.service.ts`

---

## Data Model

Defined in `src/prisma/schema.prisma`:

```
User          — id, email (unique), username (unique), password, image?, bio?, demo
Article       — id, slug (unique), title, description, body, createdAt, updatedAt, authorId
Comment       — id, body, createdAt, updatedAt, articleId, authorId  (cascade delete)
Tag           — id, name (unique)

Relations:
  User      → Article    (1:many  "UserArticles")
  User      ↔ Article    (m:many  "UserFavorites" — favorites)
  User      ↔ User       (m:many  "UserFollows"   — self-referential)
  Article   ↔ Tag        (m:many)
  Article   → Comment    (1:many, cascade delete)
  User      → Comment    (1:many, cascade delete)
```

---

## Testing and Validation Commands

```bash
# Run all tests
npm test

# Run a single test file
npx jest src/tests/services/auth.service.test.ts

# Run with coverage report
npx jest --coverage

# Type-check without emitting
npx tsc --noEmit

# Lint check
npx nx lint
```

**Test layout:**

| File | Covers |
|---|---|
| `src/tests/services/auth.service.test.ts` | createUser, login, getCurrentUser, updateUser |
| `src/tests/services/article.service.test.ts` | deleteComment, favoriteArticle, unfavoriteArticle |
| `src/tests/services/profile.service.test.ts` | getProfile, followUser, unfollowUser |
| `src/tests/services/tag.service.test.ts` | getTags (stub — TODO) |
| `src/tests/utils/profile.utils.test.ts` | profileMapper |

Prisma is fully mocked via `jest-mock-extended` (`src/tests/prisma-mock.ts`). There are no integration tests or controller tests.

---

## Coding Conventions

- **TypeScript strict mode** — `tsconfig.app.json` enables `strict`; keep it that way
- **Service layer owns DB access** — controllers must not import `prisma-client` directly
- **Errors via HttpException** — throw `new HttpException(statusCode, message)` from services; the global handler in `main.ts` serialises it
- **Auth middleware on routes** — apply `auth.required` or `auth.optional` directly in the controller router, not inside service functions
- **`req.auth?.user?.id`** — always use optional chaining; `auth.optional` routes can have an unauthenticated caller
- **Slug format** — `{slugified-title}-{authorId}` (see `article.service.ts`)
- **No comments unless non-obvious** — well-named identifiers are preferred over explanatory comments

---

## Known Issues and Risks

These are real bugs confirmed in the code — fix before any production use:

1. **Hardcoded JWT secret** (`auth.ts:16,21`, `token.utils.ts:4`) — falls back to `'superSecret'` when `JWT_SECRET` is unset. Any attacker who knows this value can forge tokens.
2. **Unbounded pagination** (`article.controller.ts:32`) — `offset` and `limit` are cast to `Number` with no min/max validation; negative or very large values are accepted.
3. **No rate limiting** — `/users/login` is open to brute-force; add `express-rate-limit`.
4. **Wrong HTTP status on auth failure** (`article.service.ts:546`) — `deleteComment` returns 404 instead of 403 when the caller is not the comment author.
5. **Double await** (`article.service.ts:292, 386`) — `await await prisma…` is harmless but signals a copy-paste defect.
6. **Whitespace comments allowed** (`article.service.ts:473–476`) — comment body is only checked for falsy, not blank.
7. **No null guard before comment create** (`article.service.ts:492`) — `article?.id` is used without an explicit not-found check.

---

## Notes for Future Claude Code Sessions

- The monorepo uses **Nx**; run all commands through `nx` or the `npm` script aliases, not raw `ts-node` (except for the Prisma seed which calls `ts-node` directly via the `prisma.seed` config in `package.json`).
- After editing `schema.prisma`, always run `npx prisma generate` before running tests or the server.
- The Prisma singleton (`prisma-client.ts`) caches on `global` only when `NODE_ENV === 'development'` to avoid connection exhaustion during hot reload.
- There is no `.env` committed to the repo; you must create one locally before `npm start` will connect to the database.
- All RealWorld API spec endpoints are listed at <https://realworld-docs.netlify.app/docs/specs/backend-specs/endpoints>.
- Controller tests and integration/e2e tests do not exist yet — the test suite only covers services and one utility.
