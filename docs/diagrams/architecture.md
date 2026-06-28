# High-Level Architecture

```mermaid
graph TD
    Client["HTTP Client"]

    subgraph Express["Express App (src/main.ts)"]
        CORS["cors()"]
        BP["bodyParser.json / urlencoded"]
        Router["Router — /api (routes.ts)"]

        subgraph Controllers["Controllers"]
            AC["auth.controller\nPOST /users\nPOST /users/login\nGET  /user\nPUT  /user"]
            ARC["article.controller\nGET  /articles\nGET  /articles/feed\nPOST /articles\nGET  /articles/:slug\nPUT  /articles/:slug\nDELETE /articles/:slug\nGET  /articles/:slug/comments\nPOST /articles/:slug/comments\nDELETE /articles/:slug/comments/:id\nPOST /articles/:slug/favorite\nDELETE /articles/:slug/favorite"]
            PC["profile.controller\nGET    /profiles/:username\nPOST   /profiles/:username/follow\nDELETE /profiles/:username/follow"]
            TC["tag.controller\nGET /tags"]
        end

        AuthMW["auth middleware (auth.ts)\nauth.required / auth.optional\nexpress-jwt HS256"]

        subgraph Services["Services"]
            AS["auth.service\ncreateUser, login\ngetCurrentUser, updateUser"]
            ARS["article.service\ncreateArticle, getArticles, getFeed\ngetArticle, updateArticle, deleteArticle\naddComment, getCommentsByArticle, deleteComment\nfavoriteArticle, unfavoriteArticle"]
            PS["profile.service\ngetProfile, followUser, unfollowUser"]
            TS["tag.service\ngetTags"]
        end

        EH["Global Error Handler (main.ts:26-47)\nUnauthorizedError → 401\nHttpException  → errorCode\ngeneric Error  → 500"]
    end

    subgraph Data["Data Layer"]
        PC2["PrismaClient singleton\n(prisma-client.ts)"]
        PG[("PostgreSQL")]
    end

    Client -->|"HTTP request"| CORS
    CORS --> BP --> Router
    Router --> AuthMW
    AuthMW -->|"valid / skipped"| Controllers
    AuthMW -->|"invalid"| EH
    AC --> AS
    ARC --> ARS
    PC --> PS
    TC --> TS
    AS & ARS & PS & TS --> PC2
    PC2 --> PG
    Controllers -->|"JSON response"| Client
    Controllers -->|"thrown HttpException"| EH
    EH -->|"JSON error response"| Client
```
