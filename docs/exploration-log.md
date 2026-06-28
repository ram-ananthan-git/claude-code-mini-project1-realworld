# Exploration Log — node-express-realworld-example-app

Chronological record of every investigation performed on this repository during the initial Claude Code session (2026-06-27). Each entry captures the prompt that triggered the work, which files were read, what was found, how confident the finding is, and what remains uncertain.

---

## Entry 1 — Full Codebase Exploration

**Timestamp:** 2026-06-27T10:00Z (session start)

**Prompt:**
> Explore this repository without changing files first. Identify: tech stack, entry points, main modules, request flow, auth flow, data model, database access pattern, testing strategy, configuration files, potential bugs or risks. Cite exact files and functions for every finding.

### Files Inspected

| File | Purpose |
|---|---|
| `package.json` | Dependencies, scripts, Prisma config |
| `src/main.ts` | Server bootstrap, middleware, error handler |
| `src/app/routes/routes.ts` | Router aggregation |
| `src/app/routes/auth/auth.ts` | JWT middleware |
| `src/app/routes/auth/auth.controller.ts` | Auth endpoints |
| `src/app/routes/auth/auth.service.ts` | Auth business logic |
| `src/app/routes/auth/token.utils.ts` | JWT signing |
| `src/app/routes/auth/user-request.d.ts` | Request type extension |
| `src/app/routes/article/article.controller.ts` | Article endpoints |
| `src/app/routes/article/article.service.ts` | Article business logic |
| `src/app/routes/profile/profile.controller.ts` | Profile endpoints |
| `src/app/routes/profile/profile.service.ts` | Profile business logic |
| `src/app/routes/tag/tag.controller.ts` | Tag endpoint |
| `src/app/routes/tag/tag.service.ts` | Tag query |
| `src/prisma/schema.prisma` | Database schema |
| `src/prisma/prisma-client.ts` | PrismaClient singleton |
| `src/prisma/seed.ts` | Database seeder |
| `src/tests/prisma-mock.ts` | Jest/Prisma mock setup |
| `src/tests/services/auth.service.test.ts` | Auth service tests |
| `src/tests/services/article.service.test.ts` | Article service tests |
| `src/tests/services/profile.service.test.ts` | Profile service tests |
| `src/tests/services/tag.service.test.ts` | Tag service test stub |
| `src/tests/utils/profile.utils.test.ts` | profileMapper tests |
| `jest.config.ts` | Jest configuration |
| `tsconfig.app.json` | TypeScript build config |
| `project.json` | Nx build/serve executors |

### Findings

**Tech Stack**
- TypeScript 5.2.2, Node.js 18.16.9, Express ~4.18.1, Prisma 4.16.1, PostgreSQL
- Auth via `jsonwebtoken` 9.0.2 + `express-jwt` 8.4.1; passwords hashed with `bcryptjs` 2.4.3
- Build toolchain: Nx 17.2.6 monorepo + esbuild; test runner Jest 29.4.1 + ts-jest
- Confidence: **High** — read directly from `package.json`

**Entry Point**
- `src/main.ts` starts the server with `app.listen(PORT, ...)` (line 55); PORT defaults to 3000
- Middleware chain: `cors()` → `bodyParser.json()` → `bodyParser.urlencoded()` → `routes`
- Global error handler at lines 26–47 covers `UnauthorizedError`, `HttpException`, and generic `Error`
- Confidence: **High**

**Architecture pattern**
- Strict service-layer pattern: controllers only call services; services own all Prisma access
- No repository abstraction between services and Prisma
- Confidence: **High**

**Auth Flow**
- `auth.ts` exports `auth.required` and `auth.optional` using `expressjwt`
- Token extraction supports both `Token <jwt>` and `Bearer <jwt>` prefix formats (lines 4–12)
- JWT secret: `process.env.JWT_SECRET || 'superSecret'` — hardcoded fallback present in both `auth.ts` (lines 16, 21) and `token.utils.ts` (line 4)
- JWT payload: `{ user: { id: number } }`; expiry 60 days
- Decoded user available as `req.auth?.user?.id`
- Confidence: **High**

**Data Model — all four Prisma models confirmed:**
- `User`: id, email (unique), username (unique), password, image?, bio?, demo (bool)
- `Article`: id, slug (unique), title, description, body, createdAt, updatedAt, authorId (FK)
- `Comment`: id, body, createdAt, updatedAt, articleId (FK, cascade), authorId (FK, cascade)
- `Tag`: id, name (unique)
- Self-referential M:M on User for follows (`"UserFollows"`)
- M:M between User and Article for favorites (`"UserFavorites"`)
- M:M between Article and Tag
- Confidence: **High** — read directly from `schema.prisma`

**Testing**
- 22 unit tests across 5 test files; all mock Prisma via `jest-mock-extended`
- No controller tests, no integration tests, no e2e tests
- `tag.service.test.ts` contains one test marked TODO — not implemented
- Confidence: **High**

**Bugs and Risks Identified**

| # | Severity | Location | Finding |
|---|---|---|---|
| 1 | Critical | `auth.ts:16,21`; `token.utils.ts:4` | JWT secret falls back to `'superSecret'` when `JWT_SECRET` env var unset |
| 2 | Medium | `article.controller.ts:32` | `offset`/`limit` cast to `Number` without bounds validation |
| 3 | Medium | `article.service.ts:473–476` | Comment body checked for falsy only; whitespace-only strings accepted |
| 4 | Medium | `article.service.ts:492` | `article?.id` used without prior null guard before `Comment.create()` |
| 5 | Medium | `auth.service.ts:151–169` | `updateUser` spreads payload without email/username format validation |
| 6 | Low | `article.service.ts:546` | Auth failure in `deleteComment` returns HTTP 404 instead of 403 |
| 7 | Low | `article.service.ts:292,386` | `await await prisma…` — redundant double-await |
| 8 | Low | `seed.ts:10` | `RegisteredUser` imported but never used |
| 9 | Info | `main.ts:14–15` | `body-parser` dependency is redundant in Express 4.16+ (`express.json()` built-in) |
| 10 | Info | No rate limiting | `/users/login` open to brute force |
| 11 | Info | No CSRF protection | State-changing endpoints have no CSRF guard |
| 12 | Info | `schema.prisma:48` | Default user image points to external `api.realworld.io` URL |

Confidence: **High for code-visible issues; Medium for security risk severity** — production exposure depends on deployment configuration not present in the repo.

### Follow-up Questions / Uncertainties

1. Is `JWT_SECRET` reliably set in the deployment environment, or does the hardcoded fallback actually reach production?
2. Is there a reverse-proxy (nginx, Caddy) in front that already handles rate limiting and CSRF?
3. The `demo` flag on User (`schema.prisma:55`) gates some article-feed queries in `article.service.ts`. What is the intended seeding/demo-user workflow? The `seed.ts` script was read but the exact demo-user creation flow was not fully traced.
4. `prisma-client.ts` caches the client on `global` only in `development`. What happens in staging environments where `NODE_ENV` is not set?
5. The `updatedAt` field on both `Article` and `Comment` uses `@default(now())` rather than `@updatedAt`. This means Prisma will NOT automatically update it on writes — is this intentional?

---

## Entry 2 — CLAUDE.md Authoring

**Timestamp:** 2026-06-27T10:25Z

**Prompt:**
> Create a CLAUDE.md for this repository. Include: project overview, tech stack, key folders and files, architecture summary, important commands, environment variables, request flow, auth/data flow, testing and validation commands, coding conventions, notes for future Claude Code sessions.

### Files Inspected

| File | Purpose |
|---|---|
| `package.json` | Verified script names (`start`, `build`, `test`) and Prisma seed command |
| `src/main.ts` | Confirmed middleware order and PORT default |
| `src/app/routes/auth/auth.ts` | Confirmed JWT secret fallback and middleware export names |

These files were re-read directly (not relying solely on Entry 1 findings) to ensure accuracy of command names and literal code details before writing authoritative documentation.

### Findings

- All three `npm` scripts delegate to `nx` (`nx serve`, `nx build`, `nx test`)
- Prisma seed uses `ts-node --transpile-only` via the `prisma.seed` config key in `package.json:12`
- `auth.required` and `auth.optional` are the exact exported property names (not named exports)
- Singleton caching condition in `prisma-client.ts` is `process.env.NODE_ENV === 'development'`
- Confidence: **High** — all facts read from source before writing

### Follow-up Questions / Uncertainties

1. There is no `.env.example` file committed to the repo. Future contributors have no template showing required variable names — worth adding.
2. The `nx serve` executor uses `@nx/js:node` which in turn calls the `build` target. The exact watch/reload behaviour under `NODE_ENV=development` was not tested; the hot-reload + Prisma global cache interaction should be verified empirically.

---

## Entry 3 — Mermaid Diagram Generation

**Timestamp:** 2026-06-27T10:50Z

**Prompt:**
> Create three Mermaid diagrams and save them under docs/diagrams: (1) high-level architecture, (2) sequence diagram for a typical API request, (3) ER diagram based on the Prisma schema. Use only code-verified relationships.

### Files Inspected

| File | Purpose |
|---|---|
| `src/app/routes/article/article.controller.ts` | Verified all route definitions, auth guards, and service calls for the sequence diagram |
| `src/app/routes/auth/auth.controller.ts` | Verified auth endpoint definitions |
| `src/app/routes/profile/profile.controller.ts` | Verified profile endpoint definitions |
| `src/app/routes/tag/tag.controller.ts` | Verified tag endpoint definition |
| `src/prisma/schema.prisma` | Source of truth for all ER diagram entities and relations |
| `src/app/routes/auth/auth.ts` | Verified `getTokenFromHeaders` logic and `expressjwt` config for sequence diagram |

### Findings

**Architecture diagram (`docs/diagrams/architecture.md`)**
- Every node and edge corresponds to a real file or function call verified in code
- The global error handler branch (HttpException / UnauthorizedError paths) confirmed from `main.ts:26–47`

**Sequence diagram (`docs/diagrams/request-sequence.md`)**
- Happy path: `POST /api/articles` traced through all five layers to `prisma.article.create` with `connectOrCreate` for tags, then `articleMapper()` before response
- Error path: `UnauthorizedError` from `express-jwt` caught by `main.ts:34`, returning HTTP 401 with `{ status: "error", message: "missing authorization credentials" }`
- `createArticle` input validation (throws `HttpException(422)` on missing fields) was read from `article.service.ts` and included in the diagram

**ER diagram (`docs/diagrams/er-or-state.md`)**
- All four models, all fields with types and constraints, all six relationships (3 one-to-many, 2 many-to-many, 1 self-referential) — all read verbatim from `schema.prisma`
- Cascade delete rules for Comment→Article, Comment→User, Article→User explicitly documented in the table beneath the diagram

- Confidence: **High** — every arrow in every diagram was verified against an actual import or Prisma relation before inclusion

### Follow-up Questions / Uncertainties

1. `schema.prisma` uses `@default(now())` on `updatedAt` for both `Article` and `Comment` (first noted in Entry 1). This is worth calling out separately: without `@updatedAt`, Prisma will never auto-update these timestamps on `update` calls — the application code must set them manually, or they will be stale. This was not verified in `article.service.ts` update paths.
2. The Article slug format (`{slugified-title}-{authorId}`) was read from a code comment and the slug-generation line in `article.service.ts`. If two authors write articles with identical titles, their slugs will differ by authorId — but if a single author writes two articles with the same title, the second `create` will fail on the unique constraint. No de-duplication logic was found. Not confirmed whether this is a known limitation.

---

## Entry 4 — Interactive HTML Visualization

**Timestamp:** 2026-06-27T11:15Z

**Prompt:**
> Create an interactive HTML visualization of this repository's modules and relationships. Save as docs/visualization/index.html. Use D3.js from CDN or plain HTML/JavaScript. Show major folders/modules as nodes. Show dependencies or request/data flow as edges. Include a short legend.

### Files Inspected

| File | Purpose |
|---|---|
| `src/app/routes/article/article.service.ts` (top 6 lines) | Confirmed imports: `prisma-client`, `HttpException`, `profile.utils`, `article.mapper`, `tag.model` |
| `src/app/routes/auth/auth.service.ts` (top 7 lines) | Confirmed imports: `bcryptjs`, `prisma-client`, `HttpException`, `token.utils`, `user.model` |
| `src/app/routes/profile/profile.service.ts` (top 3 lines) | Confirmed imports: `prisma-client`, `profile.utils`, `HttpException` |
| `src/app/routes/tag/tag.service.ts` (top 2 lines) | Confirmed imports: `prisma-client`, `tag.model` |
| `src/prisma/prisma-client.ts` (top 2 lines) | Confirmed import: `@prisma/client` |
| `src/app/routes/auth/token.utils.ts` (full file) | Confirmed import: `jsonwebtoken` |
| `src/app/routes/article/article.mapper.ts` (top 2 lines) | Confirmed import: `author.mapper` |
| `src/app/routes/profile/profile.utils.ts` (top 2 lines) | Confirmed imports: `user.model`, `profile.model` |
| `src/app/routes/article/author.mapper.ts` (top 2 lines) | Confirmed import: `user.model` |
| `docs/visualization/` (directory listing) | Confirmed directory existed and was empty before writing |

All imports were re-verified by reading actual file headers immediately before writing the visualization — no edges were drawn from memory alone.

### Findings

- 22 nodes representing every significant module (entry, middleware, 4 controllers, 4 services, 4 util/mappers, 2 data-layer nodes, 5 model/type files)
- 41 directed edges across three semantic types:
  - **Import** (indigo, solid): static TypeScript `import` statements
  - **Data flow** (cyan, dashed): controller→service→prisma call chains
  - **Error flow** (red, solid): `HttpException` throw paths from services
- D3.js 7.8.5 loaded from cdnjs CDN; no other external dependencies
- Node radius scales with in-degree; `prisma-client` and `HttpException` are the most-depended-upon nodes
- Confidence: **High** — every edge backed by a file read

### Follow-up Questions / Uncertainties

1. `token.utils.ts` imports `jsonwebtoken` directly, and `auth.ts` uses `express-jwt`. Both ultimately use the same secret. This dual-library approach is not unusual but means token generation and token verification are done by different libraries — worth confirming that both libraries handle edge cases (e.g. expired tokens) identically.
2. The visualization does not currently show the test files or the seed script. A future iteration could add a "test" node group showing which services have test coverage and which do not (notably: controllers have zero coverage).
3. External npm dependencies (`bcryptjs`, `slugify`, `jsonwebtoken`, `express-jwt`) were not included as nodes — the visualization focuses on internal modules only. Adding them would make the graph significantly busier without adding much architectural insight.

---

## Summary of Open Questions (cross-entry)

These uncertainties were raised across multiple entries and were not resolvable from static code reading alone:

| # | Question | Entries | How to resolve |
|---|---|---|---|
| 1 | Does `JWT_SECRET` reliably reach the runtime environment? | 1, 2 | Check deployment config / CI secrets |
| 2 | Is `updatedAt` on `Article` and `Comment` ever explicitly set in update service calls? | 1, 3 | Read `updateArticle` and `addComment` in `article.service.ts` in detail |
| 3 | Can a single author create two articles with the same title without hitting the unique-slug constraint? | 3 | Test empirically or read full slug-generation logic in `article.service.ts` |
| 4 | What is the intended lifecycle of `demo` users? | 1 | Read `seed.ts` in full and trace the `demo` filter in `article.service.ts` feed query |
| 5 | Does a reverse proxy already handle rate limiting / CSRF, making findings #10 and #11 from Entry 1 moot? | 1 | Check infrastructure / deployment config |
| 6 | Does `prisma-client.ts` global caching cause issues in non-development environments where `NODE_ENV` is not `'development'`? | 2 | Test with `NODE_ENV=staging` or similar |
