# Course Submission Report
## Claude Code Mini Project 1 — node-express-realworld-example-app

---

## 1. Repository Selected and Why

**Repository:** `gothinkster/node-express-realworld-example-app`  
**URL:** https://github.com/gothinkster/realworld (Node/Express implementation)

This repository was chosen for three reasons.

First, it is a complete, realistic backend API rather than a toy example. It implements the [RealWorld](https://github.com/gothinkster/realworld) specification — a blogging platform ("Conduit") with user auth, articles, comments, favorites, and social follows — which gives it enough surface area to exercise every aspect of Claude Code: codebase exploration, documentation generation, diagram creation, visualization, bug auditing, and prompt engineering.

Second, its architecture is representative of production Node.js patterns. It uses a typed service layer (TypeScript + Prisma), JWT authentication, PostgreSQL, and an Nx monorepo build system. These are common choices in real engineering teams, so lessons learned here transfer directly.

Third, its codebase is small enough to read entirely in one session (roughly 1,500 lines across all source files) but complex enough to contain non-obvious bugs — particularly around Prisma transaction boundaries, auth middleware interaction, and error-response consistency — that reward careful static analysis rather than superficial scanning.

---

## 2. Tech Stack Overview

All versions are sourced from `package.json`.

| Layer | Technology | Version |
|---|---|---|
| Language | TypeScript | ~5.2.2 |
| Runtime | Node.js | 18.16.9 |
| Web framework | Express | ~4.18.1 |
| ORM | Prisma | ^4.16.1 |
| Database | PostgreSQL | (via Prisma driver) |
| Auth — token signing | jsonwebtoken | ^9.0.2 |
| Auth — token verification middleware | express-jwt | ^8.4.1 |
| Password hashing | bcryptjs | ^2.4.3 |
| Slug generation | slugify | ^1.6.0 |
| Test runner | Jest | ^29.4.1 |
| TypeScript transform for Jest | ts-jest | ^29.1.0 |
| Mock library | jest-mock-extended | ^3.0.5 |
| Build system | Nx | 17.2.6 |
| Bundler | esbuild | ^0.19.2 |
| HTTP client (seed only) | axios | ^1.0.0 |
| Seed data generation | @ngneat/falso | ^7.1.1 |

**Notable absence:** no `helmet`, no `express-rate-limit`, no `express-validator`, no `zod`. Input validation and security hardening are hand-rolled or absent.

---

## 3. Architecture Summary

The application follows a strict three-tier service-layer architecture:

```
HTTP request
    ↓
Middleware chain          cors · bodyParser.json · bodyParser.urlencoded
    ↓                     (src/main.ts:13–15)
Router                    /api prefix
    ↓                     (src/app/routes/routes.ts:13)
Auth middleware           auth.required | auth.optional
    ↓                     (src/app/routes/auth/auth.ts)
Controller                parses request, calls service, returns JSON
    ↓                     (src/app/routes/*/  *.controller.ts)
Service                   business logic, validation, all DB access
    ↓                     (src/app/routes/*/  *.service.ts)
PrismaClient              singleton, dev-cached on global
    ↓                     (src/prisma/prisma-client.ts)
PostgreSQL
```

**Invariants enforced by the architecture:**
- Controllers never import `prisma-client` directly — verified by reading all four controller files.
- Services throw `HttpException` for all anticipated error conditions; the global handler in `src/main.ts:26–47` maps these to HTTP status codes.
- Mappers (`article.mapper.ts`, `author.mapper.ts`, `profile.utils.ts`) are pure functions that shape Prisma rows into API response objects — they have no side effects.

**Domains and their files:**

| Domain | Controller | Service | Mapper/Util |
|---|---|---|---|
| Auth / User | `auth/auth.controller.ts` | `auth/auth.service.ts` | `auth/token.utils.ts` |
| Article | `article/article.controller.ts` | `article/article.service.ts` | `article/article.mapper.ts`, `article/author.mapper.ts` |
| Profile | `profile/profile.controller.ts` | `profile/profile.service.ts` | `profile/profile.utils.ts` |
| Tag | `tag/tag.controller.ts` | `tag/tag.service.ts` | — |

---

## 4. Entry Point and Application Startup Flow

**Entry point:** `src/main.ts`

```
1.  Import express, cors, body-parser, routes, HttpException model
2.  Instantiate Express app                         main.ts:7
3.  app.use(cors())                                 main.ts:13
4.  app.use(bodyParser.json())                      main.ts:14
5.  app.use(bodyParser.urlencoded({extended:true})) main.ts:15
6.  app.use(routes)                                 main.ts:16   ← mounts /api router
7.  app.use(express.static(...+'/assets'))          main.ts:19   ← serves static files
8.  app.get('/', ...)                               main.ts:21   ← health check
9.  app.use(four-argument error handler)            main.ts:26–47
10. app.listen(PORT, callback)                      main.ts:55–57
```

`PORT` is read from `process.env.PORT` with a default of `3000` (`main.ts:53`).

**Router mount** (`src/app/routes/routes.ts:13`):
```typescript
export default Router().use('/api', api);
```
where `api` chains all four sub-routers:
```typescript
const api = Router()
  .use(tagsController)
  .use(articlesController)
  .use(profileController)
  .use(authController);
```

**PrismaClient initialisation** (`src/prisma/prisma-client.ts:17–21`):
```typescript
const prisma = global.prisma || new PrismaClient();
if (process.env.NODE_ENV === 'development') global.prisma = prisma;
```
The singleton is created on first import; caching on `global` only occurs under `NODE_ENV=development` to prevent connection exhaustion during hot reload.

---

## 5. Key Modules and Responsibilities

### `src/main.ts`
Bootstrap only: middleware registration, static file serving, global error handler, `app.listen`. Contains no business logic. Error handler distinguishes three cases: `UnauthorizedError` from `express-jwt` → 401, `HttpException` (custom class) → `err.errorCode`, any other `Error` → 500.

### `src/app/routes/routes.ts`
Single-responsibility aggregator. Chains all sub-routers and prefixes the combined router with `/api`. No logic of its own.

### `src/app/routes/auth/auth.ts`
Exports two middleware instances — `auth.required` and `auth.optional` — both built with `expressjwt`. The `getTokenFromHeaders` helper (lines 4–12) strips either `Token ` or `Bearer ` prefix before passing the raw JWT to `expressjwt`. The `optional` variant sets `credentialsRequired: false`.

### `src/app/routes/auth/auth.service.ts`
Owns all user-lifecycle logic: `createUser` (uniqueness check → bcrypt hash → `prisma.user.create` → token), `login` (lookup → `bcrypt.compare` → token), `getCurrentUser` (lookup by id → token refresh), `updateUser` (conditional field spread → `prisma.user.update`).

### `src/app/routes/article/article.service.ts`
The largest file (653 lines). Owns article CRUD, feed, comment CRUD, and favorite/unfavorite. Notable internal functions: `buildFindAllQuery` (lines 8–67) builds dynamic `AND`/`OR` Prisma where-clauses for the article list; `disconnectArticlesTags` (lines 276–287) is called as the first step of a two-step tag replacement sequence.

### `src/app/routes/profile/profile.service.ts`
Thin wrapper around three Prisma calls: `findUnique` (get profile), `update` with `followedBy.connect` (follow), `update` with `followedBy.disconnect` (unfollow). All three delegate shape transformation to `profile.utils.ts`.

### `src/prisma/schema.prisma`
The single source of truth for the data model, generator config, and database provider. All four models defined here. Prisma generates the type-safe client from this file; any field change here must be followed by `npx prisma migrate dev` and `npx prisma generate`.

### `src/app/models/http-exception.model.ts`
A four-line class extending `Error`. Adds `errorCode: number`. Used throughout all service files to throw structured errors that the global handler in `main.ts` can serialize cleanly.

---

## 6. Request Lifecycle

Using `POST /api/articles` (create article) as the canonical example.

**Step 1 — Middleware (`main.ts:13–16`)**  
`cors()` adds CORS headers. `bodyParser.json()` parses the JSON body and populates `req.body`. `bodyParser.urlencoded()` runs (no-op for JSON requests).

**Step 2 — Router dispatch (`routes.ts:7–13`)**  
The `/api` prefix is stripped and the request reaches `articlesController`.

**Step 3 — Auth middleware (`article.controller.ts:71`)**  
```typescript
router.post('/articles', auth.required, async (req, res, next) => {
```
`auth.required` calls `getTokenFromHeaders`, extracts the JWT, verifies it with `expressjwt` using `JWT_SECRET`, and writes the decoded payload to `req.auth`. If the token is absent or invalid, `UnauthorizedError` is thrown and the global handler returns 401.

**Step 4 — Controller (`article.controller.ts:71–78`)**  
```typescript
const article = await createArticle(req.body.article, req.auth?.user?.id);
res.status(201).json({ article });
```
The controller delegates immediately; it does no validation of its own.

**Step 5 — Service (`article.service.ts:162–239`)**  
`createArticle` validates presence of `title`, `description`, `body` (each throws `HttpException(422)` if missing), constructs a slug as `slugify(title)-${authorId}`, checks uniqueness, then calls:
```typescript
await prisma.article.create({
  data: { title, description, body, slug,
    tagList: { connectOrCreate: tags.map(...) },
    author: { connect: { id } },
  },
  include: { tagList, author, favoritedBy, _count },
});
```

**Step 6 — Mapper (`article.mapper.ts:3–14`)**  
The Prisma result is passed to `articleMapper`, which calls `authorMapper` and returns a plain object matching the RealWorld API shape.

**Step 7 — Response**  
Controller returns `res.status(201).json({ article })`.

**Error path**  
Any thrown `HttpException` propagates via `next(error)` to the global handler in `main.ts:40–43`, which calls `res.status(err.errorCode).json(err.message)`.

---

## 7. Authentication and Authorization Flow

### Token issuance

`generateToken` (`src/app/routes/auth/token.utils.ts:3–6`):
```typescript
jwt.sign({ user: { id } }, process.env.JWT_SECRET || 'superSecret', {
  expiresIn: '60d',
});
```
Called at the end of `createUser`, `login`, `getCurrentUser`, and `updateUser` — every response that returns a user object includes a fresh token.

### Token transmission

Clients send: `Authorization: Token <jwt>` or `Authorization: Bearer <jwt>`.

`getTokenFromHeaders` (`auth.ts:4–12`) handles both prefixes by splitting on space and returning index 1.

### Token verification

`auth.required` and `auth.optional` are both `expressjwt` instances (`auth.ts:14–26`). On success they write `{ user: { id } }` to `req.auth`. The type is declared in `src/app/routes/auth/user-request.d.ts`, making `req.auth?.user?.id` type-safe.

### Route-level guards

| Pattern | Example routes |
|---|---|
| `auth.required` | `POST /articles`, `PUT /articles/:slug`, `DELETE /articles/:slug`, `GET /user`, `PUT /user`, `POST/DELETE /profiles/:username/follow`, `POST/DELETE /articles/:slug/favorite`, `POST/DELETE /articles/:slug/comments/:id` |
| `auth.optional` | `GET /articles`, `GET /articles/:slug`, `GET /articles/:slug/comments`, `GET /profiles/:username`, `GET /tags` |
| No auth | `POST /users`, `POST /users/login` |

### In-service authorization

Ownership checks are performed inside services, not controllers:

- `updateArticle` (`article.service.ts:310–314`): `if (existingArticle.author.id !== id) throw new HttpException(403, ...)`
- `deleteArticle` (`article.service.ts:404–408`): same pattern
- `deleteComment` (`article.service.ts:527–553`): attempts the same pattern but contains a defect (see Bug Audit, BUG-003)

### Password storage

`bcrypt.hash(password, 10)` on create/update (`auth.service.ts:58`, `auth.service.ts:156`).  
`bcrypt.compare(password, user.password)` on login (`auth.service.ts:111`).

---

## 8. Data Model and Persistence Layer

### Schema (`src/prisma/schema.prisma`)

**User** (lines 43–56)
```
id         Int      PK autoincrement
email      String   unique
username   String   unique
password   String   (bcrypt hash)
image      String?  default "https://api.realworld.io/images/smiley-cyrus.jpeg"
bio        String?
demo       Boolean  default false
```

**Article** (lines 11–24)
```
id          Int      PK autoincrement
slug        String   unique  (format: slugify(title)-authorId)
title       String
description String
body        String
createdAt   DateTime default now()
updatedAt   DateTime default now()   ← NOT @updatedAt; must be set manually
authorId    Int      FK → User (onDelete: Cascade)
```

**Comment** (lines 26–35)
```
id        Int      PK autoincrement
body      String
createdAt DateTime default now()
updatedAt DateTime default now()
articleId Int      FK → Article (onDelete: Cascade)
authorId  Int      FK → User (onDelete: Cascade)
```

**Tag** (lines 37–41)
```
id   Int    PK autoincrement
name String unique
```

**Relations**

| Relation | Type | Prisma name |
|---|---|---|
| User → Article | 1:many | `"UserArticles"` |
| User ↔ Article | many:many | `"UserFavorites"` |
| User ↔ User (self) | many:many | `"UserFollows"` |
| Article ↔ Tag | many:many | (implicit) |
| Article → Comment | 1:many | (unnamed, cascade) |
| User → Comment | 1:many | (unnamed, cascade) |

### Persistence layer

**Client:** Prisma Client 4.16.1, auto-generated from `schema.prisma`.

**Singleton** (`prisma-client.ts:17–21`): `global.prisma || new PrismaClient()`. Caching only activates under `NODE_ENV=development`.

**Connection:** read from `process.env.DATABASE_URL` by Prisma at client instantiation.

**Access pattern:** All queries live in service files. No raw SQL. No repository abstraction layer — services call `prisma.*` directly. Query complexity ranges from simple `findUnique` to multi-join `findMany` with dynamic `AND`/`OR` where-clauses built by `buildFindAllQuery` (`article.service.ts:8–67`).

**Migrations:** `src/prisma/migrations/` contains timestamped SQL migration files managed by `npx prisma migrate dev`.

**Seed:** `src/prisma/seed.ts` creates 12 demo users, 12 articles per user, and comments from every user on every article — 144 articles and 1,728 comments total. Called via `npx prisma db seed`.

---

## 9. Important Configuration and Environment Variables

| Variable | Required | Default | Source | Notes |
|---|---|---|---|---|
| `DATABASE_URL` | Yes | none | `schema.prisma:3` | PostgreSQL connection string. Prisma reads this at client instantiation. |
| `JWT_SECRET` | Yes | `'superSecret'` | `auth.ts:16,21`; `token.utils.ts:4` | **Critical.** Hardcoded fallback is a security defect (BUG-001). Must be set in production. |
| `PORT` | No | `3000` | `main.ts:53` | Express listen port. |
| `NODE_ENV` | No | none | `prisma-client.ts:19` | Set to `development` to enable PrismaClient global caching during hot reload. |

**Build configuration** (`project.json`):
- Build executor: `@nx/esbuild:esbuild`, output to `dist/api/`
- Serve executor: `@nx/js:node` with a dependency on the build target

**TypeScript** (`tsconfig.app.json`): `target: ES2015`, `module: ESNext`, `strict: true`.

**Prisma seed config** (`package.json:11–14`):
```json
"prisma": {
  "seed": "ts-node --transpile-only --compiler-options {\"module\":\"CommonJS\"} src/prisma/seed.ts",
  "schema": "src/prisma/schema.prisma"
}
```

**No `.env.example` is committed.** A developer starting fresh must infer required variables from the source files.

---

## 10. Testing and Validation Approach

### Test framework and configuration

- Runner: Jest 29.4.1 with ts-jest (`jest.config.ts`)
- Environment: `node`
- Coverage output: `./coverage/api`
- Mock library: `jest-mock-extended` — `mockDeep<PrismaClient>()` (`src/tests/prisma-mock.ts`)

Prisma is mocked at the module level and reset before each test (`prisma-mock.ts`: `beforeEach(() => mockReset(prismaMock))`). No test touches a real database.

### Test files and coverage

| File | Functions tested | Cases |
|---|---|---|
| `src/tests/services/auth.service.test.ts` | `createUser`, `login`, `getCurrentUser`, `updateUser` | 11 |
| `src/tests/services/article.service.test.ts` | `deleteComment`, `favoriteArticle`, `unfavoriteArticle` | 5 |
| `src/tests/services/profile.service.test.ts` | `getProfile`, `followUser`, `unfollowUser` | 6 |
| `src/tests/services/tag.service.test.ts` | `getTags` | 1 (TODO — not implemented) |
| `src/tests/utils/profile.utils.test.ts` | `profileMapper` | 3 |

**Total: 26 test cases across 5 files.**

### Coverage gaps

- **Controllers**: zero tests. Route handler logic (parameter parsing, `req.auth?.user?.id` extraction, `next(error)` forwarding) is untested.
- **Mappers**: `article.mapper.ts` and `author.mapper.ts` are untested. Only `profile.utils.ts` has mapper tests.
- **Middleware**: `auth.ts` is untested.
- **Integration / e2e**: none. No test exercises the full HTTP stack.
- **Article service**: `createArticle`, `getArticles`, `getFeed`, `getArticle`, `updateArticle`, `deleteArticle`, `addComment`, `getCommentsByArticle` are all untested.

### Validation commands

```bash
npm test                          # all tests via nx
npx jest --coverage               # with coverage report
npx jest src/tests/services/auth.service.test.ts   # single file
npx tsc --noEmit                  # type-check only
npx nx lint                       # ESLint
```

---

## 11. Bug Audit Summary

Full findings are in `docs/bug-audit.md`. Every finding was derived from direct source reading with a verbatim code quote. The audit is conservative: no finding is listed without code evidence.

### High severity (1)

**BUG-001 — Hardcoded JWT secret fallback**  
`auth.ts:16,21` and `token.utils.ts:4` both use `process.env.JWT_SECRET || 'superSecret'`. Any deployment where `JWT_SECRET` is unset uses a publicly known secret, allowing token forgery. Fix: fail at startup if the variable is absent.

### Medium severity (7)

**BUG-002 — `addComment`: no null guard before `prisma.comment.create`** (`article.service.ts:478–492`)  
If the article slug does not exist, `article` is `null`, `article?.id` is `undefined`, and Prisma receives `connect: { id: undefined }` — a raw error instead of a 404.

**BUG-003 — `deleteComment`: 403 branch is dead code** (`article.service.ts:527–553`)  
The `findFirst` query filters by both comment `id` and `author.id === userId`, so a non-null result always belongs to the caller. The subsequent ownership check (`comment.author.id !== userId`) can never be true. A wrong-owner request gets 404 instead of 403, leaking comment existence.

**BUG-004 — `updateUser`: no uniqueness check → HTTP 500 on duplicate** (`auth.service.ts:151–183`)  
`createUser` calls `checkUserUniqueness` before inserting; `updateUser` calls `prisma.user.update` directly. A duplicate email or username triggers a Prisma P2002 unique-constraint error that surfaces as an unhandled 500.

**BUG-005 — `getCommentsByArticle`: returns `undefined` on missing slug** (`article.service.ts:416–471`)  
`comments?.comments.map(...)` silently evaluates to `undefined` when the article is not found. The controller returns `{ comments: undefined }` rather than a 404.

**BUG-006 — `favoriteArticle` / `unfavoriteArticle`: raw Prisma error on missing slug** (`article.service.ts:562–652`) *(Suspected)*  
Neither function checks article existence before calling `prisma.article.update`. Prisma's P2025 error on a missing record is not caught as `HttpException`, so the response is an unhandled 500.

**BUG-007 — `updateArticle`: non-atomic tag replacement** (`article.service.ts:276–382`)  
Tags are cleared in one transaction (`disconnectArticlesTags`, line 343) and reconnected in a second (line 345). A failure between the two leaves the article permanently tag-less with no rollback. Fix: combine into a single `prisma.article.update` with `set: [], connectOrCreate: [...]`.

**BUG-008 — Unbounded `limit` parameter** (`article.service.ts:82–83`, `131–132`)  
`take: Number(query.limit) || 10` has no upper cap. A caller can force a full-table scan with `limit=1000000`.

### Low severity (5)

**BUG-009** — `getCurrentUser` casts `findUnique` result as `User` without a null check (`auth.service.ts:131–148`). A deleted-user token causes `TypeError` instead of 404.

**BUG-010** — `updateUser` uses truthiness check (`if (image)`) which prevents clearing `image` or `bio` by sending an empty string (`auth.service.ts:159–169`).

**BUG-011** — Double `await await` on two `findFirst` calls (`article.service.ts:292`, `386`). Harmless at runtime but indicates copy-paste error.

**BUG-012** — Whitespace-only strings pass `if (!field)` validation for `title`, `description`, `body`, and comment `body` (`article.service.ts:166–176`, `473–475`).

**BUG-013** — `seed.ts` swallows internal errors and exits 0 on partial failure (`seed.ts:39–66`). The `.catch` handler that calls `process.exit(1)` is unreachable because the `try/catch` inside `main()` prevents the Promise from rejecting.

---

## 12. Prompt Engineering Lessons Learned

Five prompt experiments are documented in full in `docs/prompt-experiments.md`. The lessons below are distilled from those experiments.

### Lesson 1: Enumerated scope prevents premature satisfaction

A vague "explore this codebase" prompt is satisfied as soon as enough material exists for a coherent paragraph. Adding a numbered checklist (ten items in this session) forces the model to work through each topic independently rather than stopping when the response "feels complete." In practice this tripled the finding count and surfaced non-obvious issues — the dead 403 branch, the non-atomic tag update, the `@default(now())` vs `@updatedAt` distinction — that a first-pass scan would have missed.

### Lesson 2: Output field requirements shift the burden from confidence to evidence

The most effective single constraint across this session was **requiring a verbatim code quote for every finding** ("cite exact files and functions", "evidence from code", "use only code-verified relationships"). This changes the implicit question from "am I confident this is true?" to "can I paste a quote right now?" — a binary check rather than a confidence estimate. It rejected several plausible-sounding issues (SQL injection risk, missing `helmet` headers) because no quote existed, and forced re-reading import headers before drawing any diagram edge.

### Lesson 3: Negative constraints suppress pattern-matching hallucinations

"Do not invent anything" and "do not list issues without code evidence" behave differently from "be accurate." The positive instruction asks the model to check its outputs. The negative instruction removes permission to produce a class of output. Without the negative constraint, a model trained on hundreds of Express codebases will fill gaps from training data — stating that `helmet` is used (it is not in `package.json`), or that `express-validator` handles input validation (also absent). The negative constraint makes this substitution unavailable.

### Lesson 4: Required uncertainty fields improve output quality more than accuracy instructions

Adding a `Hallucination risk: Low / Medium / High` field and a `Follow-up questions` section to required output schemas produced better results than asking the model to "be careful" or "be accurate." The self-rating step creates a metacognitive pause before each assertion. BUG-006 in the audit (Prisma P2025 behavior) was correctly marked `Suspected / Medium` because it depends on runtime behavior not visible in the source — a distinction that "be accurate" would not have surfaced. The `Follow-up questions` section in the exploration log similarly produced five specific, resolvable uncertainties rather than false completeness.

### Lesson 5: Structured prompt sections act as output-type contracts, not just topic labels

The difference between "Architecture summary" and "Notes for future Claude Code sessions" is not just subject matter — it is an entirely different information type. The first requests a structural description. The second requests operational gotchas a reader wouldn't know from reading the code. Naming sections precisely produces differentiated, purposeful content. A vague "write documentation" prompt produces one undifferentiated genre; a structured prompt produces a document where each section has a distinct purpose and a different intended reader action.

### Lesson 6: File path as destination changes register and genre

Specifying `Save it as CLAUDE.md` rather than `Write a README` is not cosmetic. `CLAUDE.md` is read by Claude Code at session start to orient itself; this changes the intended reader from a human developer to an AI assistant, which changes the appropriate register: commands must be runnable, variable names must be exact, conventions must be stated as rules rather than described as tendencies. The destination path communicates purpose, which the model uses to calibrate the entire document.

---

## Artefacts Produced

| Artefact | Path | Description |
|---|---|---|
| In-session documentation | `CLAUDE.md` | Project orientation for future Claude Code sessions |
| Architecture diagram | `docs/diagrams/architecture.md` | Mermaid `graph TD` of full runtime stack |
| Sequence diagram | `docs/diagrams/request-sequence.md` | Mermaid `sequenceDiagram` for `POST /api/articles` (happy + error path) |
| ER diagram | `docs/diagrams/er-or-state.md` | Mermaid `erDiagram` from `schema.prisma` |
| Interactive visualization | `docs/visualization/index.html` | D3.js force-directed graph, 22 nodes, 41 edges |
| Exploration log | `docs/exploration-log.md` | Timestamped record of every file read and finding made |
| Bug audit | `docs/bug-audit.md` | 13 findings with code quotes, severity, and suggested fixes |
| Prompt experiments | `docs/prompt-experiments.md` | 5 vague/structured prompt pairs with result comparisons |
| Course report | `REPORT.md` | This document |
