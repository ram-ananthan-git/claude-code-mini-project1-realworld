# Bug Audit — node-express-realworld-example-app

**Date:** 2026-06-27  
**Method:** Full source read of every service, controller, middleware, mapper, model, and utility file before writing any finding. No finding is included without a direct code quote.  
**Scope:** `src/` only. Infrastructure, CI, and deployment configuration are outside scope.

---

## Severity scale

| Label | Meaning |
|---|---|
| **High** | Can compromise security, data integrity, or cause silent data loss in production |
| **Medium** | Causes wrong HTTP responses, crashes, or corrupted state under reachable conditions |
| **Low** | Incorrect behaviour in edge cases, or code that will confuse future maintainers |

## Verification scale

| Label | Meaning |
|---|---|
| **Confirmed** | The defect is unambiguous from static reading; no runtime assumption required |
| **Suspected** | The defect is present but its severity or reachability depends on Prisma/Node behaviour that was not runtime-tested |

## Hallucination-risk scale

| Label | Meaning |
|---|---|
| **Low** | Finding rests entirely on the literal text of the file at the cited lines |
| **Medium** | Finding depends on a well-documented library behaviour (e.g. Prisma P2025), not just the source text |

---

## Findings

---

### BUG-001 — Hardcoded JWT secret fallback

| Field | Value |
|---|---|
| **Severity** | High |
| **Files** | `src/app/routes/auth/auth.ts:16,21` · `src/app/routes/auth/token.utils.ts:4` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
Both JWT signing and verification fall back to the literal string `'superSecret'` when `JWT_SECRET` is not set in the environment. Any deployment missing this variable silently uses a publicly known secret, allowing anyone to forge valid tokens.

**Evidence**

```typescript
// auth.ts:15-19
required: jwt({
  secret: process.env.JWT_SECRET || 'superSecret',
  ...
}),

// token.utils.ts:3-6
const generateToken = (id: number): string =>
  jwt.sign({ user: { id } }, process.env.JWT_SECRET || 'superSecret', {
    expiresIn: '60d',
  });
```

**Suggested fix**  
Fail fast at startup if the variable is absent:

```typescript
const secret = process.env.JWT_SECRET;
if (!secret) throw new Error('JWT_SECRET environment variable is required');
```

---

### BUG-002 — `addComment`: no null guard before `prisma.comment.create`

| Field | Value |
|---|---|
| **Severity** | Medium |
| **File** | `src/app/routes/article/article.service.ts:478–492` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
`addComment` fetches an article by slug but does not check whether it was found before using its `id`. When the slug does not exist, `article` is `null`, `article?.id` is `undefined`, and Prisma's `connect: { id: undefined }` throws a raw validation error instead of a clean HTTP 404.

**Evidence**

```typescript
// article.service.ts:478-492
const article = await prisma.article.findUnique({
  where: { slug },
  select: { id: true },
});

const comment = await prisma.comment.create({
  data: {
    body,
    article: {
      connect: {
        id: article?.id,   // undefined if article is null
      },
    },
    ...
  },
```

**Suggested fix**  
Add a guard between the two calls:

```typescript
if (!article) {
  throw new HttpException(404, { errors: { article: ['not found'] } });
}
```

---

### BUG-003 — `deleteComment`: dead ownership branch; 403 is unreachable

| Field | Value |
|---|---|
| **Severity** | Medium |
| **File** | `src/app/routes/article/article.service.ts:527–553` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
The `findFirst` query on line 528 filters by both `id` (comment id) **and** `author.id === userId`. If the comment exists but belongs to a different user, `findFirst` returns `null` and the 404 branch on line 545 fires. The subsequent ownership check on line 549 can therefore never be true — `comment.author.id !== userId` is always false for any non-null result, so HTTP 403 is dead code. A caller who tries to delete another user's comment receives 404 instead of 403, which also leaks whether the comment ID exists.

**Evidence**

```typescript
// article.service.ts:527-553
const comment = await prisma.comment.findFirst({
  where: {
    id,
    author: {
      id: userId,          // already filters to only this user's comments
    },
  },
  ...
});

if (!comment) {
  throw new HttpException(404, {});   // fires for both "not found" AND "wrong user"
}

if (comment.author.id !== userId) {   // can never be true here
  throw new HttpException(403, { message: 'You are not authorized...' });
}
```

**Suggested fix**  
Fetch by comment `id` only, then inspect ownership:

```typescript
const comment = await prisma.comment.findFirst({
  where: { id },
  select: { author: { select: { id: true } } },
});
if (!comment) throw new HttpException(404, {});
if (comment.author.id !== userId) throw new HttpException(403, { message: 'You are not authorized to delete this comment' });
```

---

### BUG-004 — `updateUser`: no uniqueness check; duplicate email/username returns HTTP 500

| Field | Value |
|---|---|
| **Severity** | Medium |
| **File** | `src/app/routes/auth/auth.service.ts:151–183` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
`createUser` calls `checkUserUniqueness` (line 56) before inserting, which throws a structured 422 on conflicts. `updateUser` calls `prisma.user.update` directly with no prior uniqueness check. When email or username is already taken, Prisma throws a P2002 unique-constraint error that is not caught as an `HttpException`, so the global error handler returns HTTP 500 with a raw Prisma message.

**Evidence**

```typescript
// auth.service.ts:38-56 — createUser calls the check
export const createUser = async (input: RegisterInput): Promise<RegisteredUser> => {
  ...
  await checkUserUniqueness(email, username);   // ✓ present
  ...
};

// auth.service.ts:151-183 — updateUser does not
export const updateUser = async (userPayload: any, id: number) => {
  const { email, username, password, image, bio } = userPayload;
  ...
  const user = await prisma.user.update({       // no uniqueness check before this
    where: { id },
    data: {
      ...(email ? { email } : {}),
      ...(username ? { username } : {}),
      ...
    },
  });
```

**Suggested fix**  
Call `checkUserUniqueness` (or an equivalent that excludes the current user's own values) before the `prisma.user.update` call.

---

### BUG-005 — `getCommentsByArticle`: returns `undefined` when article slug does not exist

| Field | Value |
|---|---|
| **Severity** | Medium |
| **File** | `src/app/routes/article/article.service.ts:416–471` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
`prisma.article.findUnique` returns `null` when the slug is not found. The optional-chain on line 460 (`comments?.comments.map(...)`) silently evaluates to `undefined`. The function returns `undefined` (implicitly), and the controller wraps it as `{ comments: undefined }` — neither a 404 nor an empty array.

**Evidence**

```typescript
// article.service.ts:433-470
const comments = await prisma.article.findUnique({
  where: { slug },
  include: { comments: { ... } },
});

const result = comments?.comments.map((comment: any) => ({   // undefined if comments is null
  ...comment,
  author: { ... },
}));

return result;   // undefined when article not found
```

```typescript
// article.controller.ts:153-158
const comments = await getCommentsByArticle(req.params.slug, req.auth?.user?.id);
res.json({ comments });   // { comments: undefined } sent to client
```

**Suggested fix**  
Add a not-found guard after the `findUnique`:

```typescript
if (!comments) {
  throw new HttpException(404, { errors: { article: ['not found'] } });
}
```

---

### BUG-006 — `favoriteArticle` / `unfavoriteArticle`: raw Prisma error on missing slug

| Field | Value |
|---|---|
| **Severity** | Medium |
| **File** | `src/app/routes/article/article.service.ts:562–652` |
| **Verification** | Suspected |
| **Hallucination risk** | Medium |

**Description**  
Both functions call `prisma.article.update` with a `where: { slug }` clause but perform no prior existence check. Prisma's `update` throws a `PrismaClientKnownRequestError` with code `P2025` when the record does not exist. This is not caught as an `HttpException`, so the global handler returns HTTP 500. By contrast, `getArticle` and `updateArticle` explicitly check for existence and return 404.

**Evidence**

```typescript
// article.service.ts:562-595 — favoriteArticle
export const favoriteArticle = async (slugPayload: string, id: number) => {
  const { _count, ...article } = await prisma.article.update({
    where: { slug: slugPayload },     // throws P2025 if slug not found; no guard
    data: { favoritedBy: { connect: { id } } },
    ...
  });
```

Compare with `getArticle` (lines 241–273) which checks `if (!article) throw new HttpException(404, ...)`.

**Suggested fix**  
Fetch and validate the article exists before calling `update`, or catch `PrismaClientKnownRequestError` P2025 and re-throw as `HttpException(404, ...)`.

---

### BUG-007 — `updateArticle`: tag disconnection and reconnection are not atomic

| Field | Value |
|---|---|
| **Severity** | Medium |
| **File** | `src/app/routes/article/article.service.ts:276–382` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
Updating tags requires two sequential Prisma calls: `disconnectArticlesTags` (lines 276–287) sets the tag list to `[]`, then the `prisma.article.update` call reconnects the new tags. These run in separate transactions. If the second call fails (e.g. a network error, a validation failure on one of the new tags), the article is left permanently with no tags and no rollback occurs.

**Evidence**

```typescript
// article.service.ts:343-382
await disconnectArticlesTags(slug);   // transaction 1: all tags removed

const updatedArticle = await prisma.article.update({   // transaction 2: new tags connected
  where: { slug },
  data: {
    ...
    tagList: { connectOrCreate: tagList },
  },
});
```

```typescript
// article.service.ts:276-287 — disconnectArticlesTags runs independently
const disconnectArticlesTags = async (slug: string) => {
  await prisma.article.update({
    where: { slug },
    data: { tagList: { set: [] } },
  });
};
```

**Suggested fix**  
Combine both operations into a single `prisma.article.update` call using `set: []` and `connectOrCreate: [...]` together, which Prisma executes as one transaction:

```typescript
tagList: {
  set: [],
  connectOrCreate: tagList,
},
```

---

### BUG-008 — Unbounded `limit` parameter allows full-table scans

| Field | Value |
|---|---|
| **Severity** | Medium |
| **File** | `src/app/routes/article/article.service.ts:82–83` · `src/app/routes/article/article.service.ts:131–132` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
`getArticles` and `getFeed` both accept caller-supplied `limit` values with no upper bound. A caller can set `limit=1000000` to force a full-table scan, returning all articles in one response.

**Evidence**

```typescript
// article.service.ts:82-83
skip: Number(query.offset) || 0,
take: Number(query.limit) || 10,   // no maximum cap

// article.service.ts:131-132
skip: offset || 0,
take: limit || 10,                  // no maximum cap
```

**Suggested fix**

```typescript
take: Math.min(Number(query.limit) || 10, 100),
```

---

### BUG-009 — `getCurrentUser`: unchecked null cast on deleted user

| Field | Value |
|---|---|
| **Severity** | Low |
| **File** | `src/app/routes/auth/auth.service.ts:131–148` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
`prisma.user.findUnique` returns `null` when the record does not exist. The result is immediately cast with `as User` (line 143) and then `user.id` is accessed on line 147. If the user was deleted after their token was issued, this throws a runtime `TypeError: Cannot read properties of null` rather than a clean 404.

**Evidence**

```typescript
// auth.service.ts:131-148
export const getCurrentUser = async (id: number) => {
  const user = (await prisma.user.findUnique({
    where: { id },
    select: { id: true, email: true, username: true, bio: true, image: true },
  })) as User;   // cast hides the null case

  return {
    ...user,
    token: generateToken(user.id),   // throws if user is null
  };
};
```

**Suggested fix**

```typescript
if (!user) throw new HttpException(404, { errors: { user: ['not found'] } });
```

---

### BUG-010 — `updateUser`: clearing `image` or `bio` is impossible

| Field | Value |
|---|---|
| **Severity** | Low |
| **File** | `src/app/routes/auth/auth.service.ts:159–169` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
The conditional spread pattern skips any field whose value is falsy. Passing `image: ""` or `image: null` to clear a previously-set image is silently ignored — the field retains its old value. The RealWorld spec expects `PUT /user` to be able to clear optional fields.

**Evidence**

```typescript
// auth.service.ts:159-169
const user = await prisma.user.update({
  where: { id },
  data: {
    ...(email    ? { email }    : {}),
    ...(username ? { username } : {}),
    ...(password ? { password: hashedPassword } : {}),
    ...(image    ? { image }    : {}),   // empty string / null is silently dropped
    ...(bio      ? { bio }      : {}),   // same
  },
  ...
});
```

**Suggested fix**  
Test for `undefined` explicitly rather than truthiness:

```typescript
...(image !== undefined ? { image } : {}),
...(bio   !== undefined ? { bio }   : {}),
```

---

### BUG-011 — `deleteComment`: double await (dead code risk)

| Field | Value |
|---|---|
| **Severity** | Low |
| **File** | `src/app/routes/article/article.service.ts:292` · `src/app/routes/article/article.service.ts:386` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
Two separate function bodies contain `await await prisma.article.findFirst(...)`. Awaiting an already-resolved Promise is harmless in JavaScript, but the duplication signals a copy-paste error and would confuse TypeScript tooling that infers the return type.

**Evidence**

```typescript
// article.service.ts:292
const existingArticle = await await prisma.article.findFirst({ ... });

// article.service.ts:386
const existingArticle = await await prisma.article.findFirst({ ... });
```

**Suggested fix**  
Remove the redundant `await`:

```typescript
const existingArticle = await prisma.article.findFirst({ ... });
```

---

### BUG-012 — `createArticle` / `addComment`: whitespace-only strings pass validation

| Field | Value |
|---|---|
| **Severity** | Low |
| **File** | `src/app/routes/article/article.service.ts:166–176` · `src/app/routes/article/article.service.ts:473–475` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
Required-field guards use `if (!field)`, which passes for any non-empty string — including `"   "`. A title, description, body, or comment body consisting entirely of whitespace is accepted and stored. `slugify("   ")` produces an empty or degenerate slug for a whitespace-only title.

**Evidence**

```typescript
// article.service.ts:166-176
if (!title)       { throw new HttpException(422, ...) }
if (!description) { throw new HttpException(422, ...) }
if (!body)        { throw new HttpException(422, ...) }
// "   ".trim() === "" but "   " is truthy — never throws

// article.service.ts:473-475
if (!body) {
  throw new HttpException(422, { errors: { body: ["can't be blank"] } });
}
```

**Suggested fix**  
Trim before the check:

```typescript
if (!title?.trim()) { throw new HttpException(422, ...) }
```

---

### BUG-013 — `seed.ts`: internal error is swallowed; process exits 0 on partial failure

| Field | Value |
|---|---|
| **Severity** | Low |
| **File** | `src/prisma/seed.ts:39–66` |
| **Verification** | Confirmed |
| **Hallucination risk** | Low |

**Description**  
`main()` wraps all work in a `try/catch`. The `catch` block logs the error but does not rethrow it or call `process.exit(1)`. Because `main()` resolves normally after catching, the `.then` branch (line 60) runs `prisma.$disconnect()` and the process exits 0 — giving CI a false success signal even after a partial seed.

**Evidence**

```typescript
// seed.ts:39-66
const main = async () => {
  try {
    ...
  } catch (e) {
    console.error(e);
    // no rethrow, no process.exit(1)
  }
};

main()
  .then(async () => {
    await prisma.$disconnect();   // always reached after caught error
  })
  .catch(async () => {
    await prisma.$disconnect();
    process.exit(1);              // only reached if main() itself rejects (unreachable now)
  });
```

**Suggested fix**  
Rethrow from the catch block so the `.catch` handler fires:

```typescript
} catch (e) {
  console.error(e);
  throw e;   // propagates to .catch → process.exit(1)
}
```

---

## Summary table

| ID | Severity | File(s) | Short description | Verified | Hallucination risk |
|---|---|---|---|---|---|
| BUG-001 | **High** | `auth.ts:16,21` · `token.utils.ts:4` | Hardcoded JWT secret fallback `'superSecret'` | Confirmed | Low |
| BUG-002 | **Medium** | `article.service.ts:478–492` | `addComment` — no null guard; Prisma error on missing slug | Confirmed | Low |
| BUG-003 | **Medium** | `article.service.ts:527–553` | `deleteComment` — 403 branch is dead code; wrong user always gets 404 | Confirmed | Low |
| BUG-004 | **Medium** | `auth.service.ts:151–183` | `updateUser` — no uniqueness check; duplicate email/username yields 500 | Confirmed | Low |
| BUG-005 | **Medium** | `article.service.ts:416–471` | `getCommentsByArticle` — returns `undefined` instead of 404 on missing slug | Confirmed | Low |
| BUG-006 | **Medium** | `article.service.ts:562–652` | `favoriteArticle` / `unfavoriteArticle` — raw Prisma P2025 on missing slug | Suspected | Medium |
| BUG-007 | **Medium** | `article.service.ts:276–382` | `updateArticle` — tag disconnect/reconnect not atomic; data loss on second-call failure | Confirmed | Low |
| BUG-008 | **Medium** | `article.service.ts:82–83,131–132` | Unbounded `limit` permits full-table scans | Confirmed | Low |
| BUG-009 | **Low** | `auth.service.ts:131–148` | `getCurrentUser` — null cast on deleted user throws `TypeError` | Confirmed | Low |
| BUG-010 | **Low** | `auth.service.ts:159–169` | `updateUser` — falsy check prevents clearing `image` and `bio` | Confirmed | Low |
| BUG-011 | **Low** | `article.service.ts:292,386` | Double `await await` — redundant, indicates copy-paste error | Confirmed | Low |
| BUG-012 | **Low** | `article.service.ts:166–176,473–475` | Whitespace-only strings pass required-field validation | Confirmed | Low |
| BUG-013 | **Low** | `seed.ts:39–66` | Internal seed error swallowed; process exits 0 on partial failure | Confirmed | Low |
