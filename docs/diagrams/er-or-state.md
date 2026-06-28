# Entity-Relationship Diagram

Derived directly from `src/prisma/schema.prisma`.

```mermaid
erDiagram
    User {
        Int     id         PK
        String  email      "unique"
        String  username   "unique"
        String  password
        String  image      "optional"
        String  bio        "optional"
        Boolean demo       "default false"
    }

    Article {
        Int      id          PK
        String   slug        "unique"
        String   title
        String   description
        String   body
        DateTime createdAt   "default now()"
        DateTime updatedAt   "default now()"
        Int      authorId    FK
    }

    Comment {
        Int      id        PK
        String   body
        DateTime createdAt "default now()"
        DateTime updatedAt "default now()"
        Int      articleId FK
        Int      authorId  FK
    }

    Tag {
        Int    id   PK
        String name "unique"
    }

    %% One User authors many Articles (cascade delete)
    User ||--o{ Article : "authors (UserArticles)"

    %% One User writes many Comments (cascade delete)
    User ||--o{ Comment : "writes"

    %% One Article has many Comments (cascade delete)
    Article ||--o{ Comment : "has"

    %% Many Users favorite many Articles (UserFavorites join table)
    User }o--o{ Article : "favorites (UserFavorites)"

    %% Self-referential: Users follow Users (UserFollows join table)
    User }o--o{ User : "follows (UserFollows)"

    %% Many Articles have many Tags (implicit join table)
    Article }o--o{ Tag : "tagged with"
```

## Cascade delete rules (from schema.prisma)

| Relation | `onDelete` |
|---|---|
| `Comment.article` → `Article` | `Cascade` — deleting an article removes its comments |
| `Comment.author` → `User` | `Cascade` — deleting a user removes their comments |
| `Article.author` → `User` | `Cascade` — deleting a user removes their articles |
