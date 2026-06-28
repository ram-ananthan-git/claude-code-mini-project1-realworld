# Request Sequence Diagram

Two representative flows: authenticated article creation (happy path) and a JWT failure (error path).

## POST /api/articles — Create Article (authenticated)

```mermaid
sequenceDiagram
    actor Client
    participant Main as main.ts<br/>(middleware chain)
    participant AuthMW as auth.ts<br/>auth.required
    participant Controller as article.controller.ts
    participant Service as article.service.ts
    participant Prisma as PrismaClient<br/>(prisma-client.ts)
    participant DB as PostgreSQL

    Client->>Main: POST /api/articles<br/>Authorization: Token <jwt><br/>body: { article: { title, description, body, tagList } }

    Main->>Main: cors()
    Main->>Main: bodyParser.json()
    Main->>AuthMW: auth.required middleware

    AuthMW->>AuthMW: getTokenFromHeaders()<br/>strips "Token " prefix
    AuthMW->>AuthMW: jwt.verify(token, JWT_SECRET)<br/>decodes { user: { id } }
    AuthMW->>Controller: next() — req.auth.user.id set

    Controller->>Service: createArticle(req.body.article, req.auth.user.id)

    Service->>Service: validate title, description, body present<br/>throw HttpException(422) if missing
    Service->>Service: slugify(title) + "-" + authorId

    Service->>Prisma: prisma.article.create({<br/>  data: { title, description, body, slug,<br/>    tagList: { connectOrCreate: [...] },<br/>    author: { connect: { id } }<br/>  },<br/>  include: { tagList, author, favoritedBy, _count }<br/>})
    Prisma->>DB: INSERT INTO "Article" ...<br/>UPSERT INTO "Tag" ...
    DB-->>Prisma: created Article row + relations
    Prisma-->>Service: Article with includes

    Service->>Service: articleMapper() — shape response object
    Service-->>Controller: mapped Article

    Controller-->>Client: HTTP 201<br/>{ article: { slug, title, description, body,<br/>  tagList, author, favorited, favoritesCount,<br/>  createdAt, updatedAt } }
```

## POST /api/articles — JWT failure (error path)

```mermaid
sequenceDiagram
    actor Client
    participant Main as main.ts<br/>(middleware chain)
    participant AuthMW as auth.ts<br/>auth.required
    participant EH as main.ts<br/>Global Error Handler

    Client->>Main: POST /api/articles<br/>(missing or invalid Authorization header)

    Main->>Main: cors()
    Main->>Main: bodyParser.json()
    Main->>AuthMW: auth.required middleware

    AuthMW->>AuthMW: getTokenFromHeaders() → null<br/>or jwt.verify() throws

    AuthMW->>EH: next(UnauthorizedError)

    EH->>EH: err.name === "UnauthorizedError"
    EH-->>Client: HTTP 401<br/>{ status: "error",<br/>  message: "missing authorization credentials" }
```
