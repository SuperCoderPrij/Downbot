# Downbot Architecture

## 1. Overview

Downbot is a full-stack, authenticated AI chat application organized as an npm workspaces monorepo.

- **Frontend:** React 19, React Router, Redux Toolkit, Axios/fetch, Tailwind CSS 4, Vite 7
- **Backend:** Node.js 22 ES modules, Express 5, Mongoose 8, MongoDB
- **AI:** LangChain agents, Groq for conversation-title generation, Cohere via OpenAI-compatible API for chat, and a Tavily MCP server for tools
- **Authentication:** bcrypt password hashing plus short-lived access JWTs and rotating refresh JWT cookies
- **Communication:** JSON REST endpoints for auth and conversation metadata, and Server-Sent Events (SSE) for streamed AI responses

The repository has two application workspaces:

```text
Downbot/
├── backend/                Express API, MongoDB models, auth, and AI agent
├── frontend/               React SPA
├── package.json            npm workspaces and shared developer scripts
├── package-lock.json       Reproducible dependency lockfile
├── eslint.config.js        Shared lint configuration
├── README.md               Setup and usage
└── backend/README.md       Auth API contract
```

Dependencies under `node_modules/` are generated and are not application source.

## 2. System Context

```mermaid
flowchart LR
    U[Browser user] --> F[React SPA\nVite]
    F -->|HTTPS or Vite proxy| A[Express API]
    A -->|Mongoose| M[(MongoDB)]
    A -->|Chat model| C[Cohere-compatible API]
    A -->|Title model| G[Groq API]
    A -->|MCP tools| T[Tavily MCP server]
    A -->|Agent tools| X[User context store]
    X --> M
```

The browser normally calls relative `/api/...` URLs. In development, Vite proxies `/api` to the backend. In production, the frontend and API are intended to be served from the same origin through a reverse proxy.

## 3. Repository Structure

```text
backend/
  src/
    app.js                 Express middleware and route mounting
    server.js              Startup, database connection, listening, shutdown
    config/
      env.js               Environment validation
      db.js                Mongoose connection lifecycle
    routes/
      index.routes.js      Mounts auth and conversation routers
      auth.routes.js       Auth HTTP routes and credential limiter
      conversation.routes.js
                           Conversation HTTP routes
    controller/
      auth.controller.js   Auth decisions and session/JWT/cookie behavior
      conversation.controller.js
                           Conversation orchestration and SSE streaming
    DAO/
      user.dao.js          User and refresh-session persistence
      conversation.dao.js  Conversation persistence
      message.dao.js       Message persistence
      context.dao.js       Per-user long-term agent context persistence
    models/
      user.model.js
      conversation.model.js
      message.model.js
      context.model.js
    middleware/
      auth.middleware.js   Bearer access-token validation
      validate.middleware.js
                           express-validator result handling
      error.middleware.js  Centralized API error envelope
      notFound.middleware.js
    validators/
      auth.validator.js
      conversation.validator.js
    services/ai/
      main.service.js      Chat model construction
      ai-tittle.service.js
                           Groq structured title generation
      memory.tool.js       LangChain context get/set tools
    utils/
      jwt.js               JWT issuance and verification
      apiResponse.js       Success envelopes
      AppError.js          Typed HTTP errors
      asyncHandler.js      Express async error forwarding
    types/
      api.js
      user.js
      conversation.js      JSDoc contracts
  test/
    auth.test.js
    conversation.dao.test.js
    message.dao.test.js

frontend/
  src/
    app/
      routes.jsx           Route and route-group definitions
      store.js             Redux store
    features/
      auth/
        API/               Axios auth client and refresh/interceptor logic
        Hooks/             Session initialization and auth use-cases
        State/             Auth Redux slice
        UI/                Auth pages and shared components
      conversation/
        API/               Fetch-based REST/SSE client
        Hooks/             Redux orchestration, loading, and stream lifecycle
        State/             Conversation and message state
        UI/                Chat pages and presentational components
    test/setup.js
    main.jsx               React entry point
    styles.css             Semantic Tailwind theme and dark-mode tokens
  public/favicon.svg
  vite.config.js
```

## 4. Build and Execution Model

The root `package.json` is the main command surface.

| Command | Effect |
|---|---|
| `npm run dev` | Runs backend watch mode and Vite concurrently |
| `npm run build` | Builds `frontend/dist` |
| `npm start` | Starts the backend without frontend serving |
| `npm run lint` | Runs ESLint across the workspace |
| `npm test` | Runs backend tests, then frontend tests |

The backend is an ES-module package. `src/server.js` connects to MongoDB before calling `app.listen()`. On `SIGINT` or `SIGTERM`, it closes the HTTP server and Mongoose connection.

The frontend is served by Vite in development and built as static assets for an external HTTPS reverse proxy in production. The backend does not serve `frontend/dist`.

## 5. Backend Architecture

### 5.1 Middleware pipeline

`backend/src/app.js` assembles the Express pipeline in this order:

1. Disable `X-Powered-By`
2. Parse JSON and URL-encoded bodies, limited to 16 KB
3. Parse cookies
4. Log HTTP requests
5. Mount `/api/v1`
6. Return a 404 envelope
7. Convert failures to a centralized error envelope

The API root is assembled in `routes/index.routes.js`:

```text
/api/v1
  /auth
  /conversation
```

Auth responses set `Cache-Control: no-store`. MongoDB request/response bodies use Mongoose models and plain JavaScript JSDoc types rather than TypeScript.

### 5.2 Layer responsibilities

```text
Route -> Middleware/Validator -> Controller -> DAO -> Mongoose Model -> MongoDB
                                      |
                                      +-> JWT utility / AI service / LangChain
```

- **Routes** attach HTTP methods and middleware.
- **Validators** describe and validate request fields.
- **Controllers** own application decisions and response creation.
- **DAOs** isolate Mongoose queries from controllers.
- **Models** define schemas, indexes, hooks, and document methods.
- **Middleware** handles authentication and centralized failures.
- **Services** contain AI model and tool integrations.
- **Utils** contain cross-cutting response, error, JWT, and async helpers.

### 5.3 Authentication

The auth implementation uses two asymmetric-in-purpose but symmetric-signed JWT types:

| Token | Lifetime | Storage | Purpose |
|---|---|---|---|
| Access token | 15 minutes | Redux memory only | Authorizes protected API calls |
| Refresh token | 7 days | HTTP-only cookie and one stored token in MongoDB | Re-establishes sessions |

The refresh cookie is configured as HTTP-only, `SameSite=Strict`, and `Secure` in production. Its path is `/api/v1/auth`.

Registration:

1. Validate name, email, and password.
2. Create a user through the DAO; the Mongoose save hook hashes the password with bcrypt.
3. Issue access and refresh JWTs.
4. Atomically replace the user's stored refresh token.
5. Set the refresh cookie and return only public user fields.

Login:

1. Look up the email while explicitly selecting the password field.
2. Compare bcrypt hashes; unknown users are compared against a precomputed dummy hash to reduce timing differences.
3. Replace the account's previous refresh session and issue a new token pair.

Refresh:

1. Verify the refresh cookie and its JWT audience/issuer/claims.
2. Load the user and compare the cookie against the stored refresh token.
3. Issue a new pair.
4. Atomically update only when the old stored token still matches, preventing replay.

Logout clears the browser cookie and revokes only the refresh token represented by that cookie.

Protected routes expect `Authorization: Bearer <access-jwt>`. The middleware verifies the issuer, audience, algorithm, and user ID format and attaches claims to `req.user`. Access JWT expiry is stateless, so already-issued access tokens remain usable until expiry.

### 5.4 Auth API

Base path: `/api/v1/auth`

| Method | Route | Authentication | Purpose |
|---|---|---|---|
| POST | `/register` | None | Create account and establish session |
| POST | `/login` | None | Replace session and establish login |
| POST | `/refresh` | Refresh cookie | Rotate session |
| POST | `/logout` | Refresh cookie | Clear and revoke session |
| GET | `/me` | Bearer access token | Retrieve current public profile |

Successful responses use a success envelope; failures use a shared error envelope containing `success`, `message`, and `errors`. Generic credential failures deliberately avoid distinguishing unknown email from incorrect password.

### 5.5 Conversation API

Base path: `/api/v1/conversation`

| Method | Route | Purpose |
|---|---|---|
| POST | `/` | Create or continue a conversation and stream the AI response |
| GET | `/` | List conversations owned by the authenticated user |
| GET | `/messages/:conversationId` | Fetch messages for an owned conversation |

Every conversation route requires a valid access token. The controller verifies conversation ownership before continuing or loading messages.

### 5.6 AI conversation flow

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as Conversation Controller
    participant D as DAOs
    participant A as LangChain Agent
    participant M as Chat Model
    participant K as MCP/Tavily
    participant X as Context Tool

    B->>C: POST /conversation content + optional conversation ID
    C->>D: Validate/resolve owned conversation
    alt New conversation
        C->>C: Generate title with Groq
        C->>D: Create conversation
    end
    C->>D: Load chronological history
    C->>D: Save user message
    C->>A: Stream with history, system message, and tools
    A->>M: Generate response
    opt Tool use
        A->>K: Search or external tool call
        A->>X: Read/write long-term user context
    end
    A-->>C: AIMessageChunk stream
    C-->>B: SSE conversation metadata
    C-->>B: SSE content chunks
    C->>D: Save completed assistant message
```

The stream starts with an SSE event containing `conversationId` and `title`, allowing the frontend to move a newly created conversation into state before the answer finishes. Subsequent events contain `chunk` text. The backend saves the user message before agent execution and saves the merged assistant message after stream completion.

The agent receives:

- Conversation history as `HumanMessage`/`AIMessage` objects
- A system message containing Downbot's name and the current ISO date
- LangChain user-context get/set tools
- Tools discovered from the Tavily MCP server

### 5.7 MongoDB data model

```mermaid
erDiagram
    USER ||--o{ CONVERSATION : owns
    USER ||--o| CONTEXT : has
    CONVERSATION ||--o{ MESSAGE : contains

    USER {
        ObjectId _id PK
        string name
        string email UK
        string password
        string refreshToken
        date createdAt
        date updatedAt
    }
    CONTEXT {
        ObjectId _id PK
        ObjectId user FK
        string context
        date createdAt
        date updatedAt
    }
    CONVERSATION {
        ObjectId _id PK
        ObjectId user FK
        string title
        date lastMessage
        date createdAt
        date lastUpdate
    }
    MESSAGE {
        ObjectId _id PK
        enum role
        string content
        ObjectId conversation FK
        date createdAt
    }
```

Indexes include a unique email index, `{ user, lastMessage }` for conversation listing, `{ conversation, createdAt }` for ordered messages, and the Mongoose-generated references.

## 6. Frontend Architecture

### 6.1 Application bootstrap

`frontend/src/main.jsx`:

1. Imports fonts and global semantic styles.
2. Creates the Redux store.
3. Starts session refresh before normal route rendering.
4. Creates a browser router.
5. Mounts Redux `Provider` and `RouterProvider`.

The session has four states: `checking`, `authenticated`, `anonymous`, and `error`.

### 6.2 Routing and route guards

```text
SessionGate
├── GuestRoute
│   ├── /login
│   └── /register
├── ProtectedRoute
│   ├── /chat
│   └── /account
├── /
│   └── redirects to /chat
└── *
    └── NotFoundPage
```

The guest guard redirects authenticated users away from login/registration. The protected guard redirects signed-out users to login.

### 6.3 Feature-layer pattern

The frontend follows a feature-oriented structure:

- **API:** network and transport details
- **State:** Redux slice and selectors
- **Hooks:** orchestration between API, Redux, routing, and component lifecycle
- **UI:** presentational components and pages

UI components do not directly make Axios/fetch calls or dispatch Redux actions. Hooks and API adapters bridge those concerns.

### 6.4 Auth state and refresh

The auth Redux slice contains the public user, access token, session status, and session error. Access tokens intentionally remain in memory and are not persisted to local storage or session storage.

On startup, `initializeSession()` calls refresh. A 401 is treated as an expected anonymous state; network/server failures produce an retryable session error.

The auth API uses Axios single-flight refresh:

- Protected requests attach the current access token.
- A 401 triggers one shared refresh promise.
- The original request is retried once.
- Only the first refresh 401 in the retry flow clears the session.
- Logout waits for any active refresh before revoking the cookie.

The conversation fetch client implements the same access-token retry pattern but has separate expired-session handling.

### 6.5 Conversation state

The conversation slice separates server conversations from local streaming state:

- `conversation`: conversation list
- `currentConversation`: selected conversation ID
- `messages`: caches per conversation
- `aiLatestMessage`: active pending/streaming/error assistant placeholder

`__new__` is an internal key for a conversation that has not received its backend ID yet. The first SSE metadata event moves local messages and the streaming placeholder to the real conversation ID.

Conversation requests are deduplicated in module-level maps:

- One active list request
- One in-flight request per conversation ID for message loading
- One active stream

Leaving the chat aborts the active stream and prevents late SSE callbacks from updating Redux. Late responses from a signed-out session are also ignored using the user ID captured when the request began.

### 6.6 Streaming parsing

The fetch-based conversation API reads `response.body` incrementally:

1. Decode UTF-8 chunks.
2. Split on blank lines, which delimit SSE blocks.
3. Parse lines beginning with `data:`.
4. Yield JSON events.
5. The first event initializes conversation metadata.
6. Subsequent events append chunk text.

The UI renderer supports Markdown and GitHub-Flavored Markdown for assistant messages.

### 6.7 UI theme

`frontend/src/styles.css` defines semantic color tokens for the off-white/sage/forest-green visual system. The dark palette overrides the same tokens inside a `prefers-color-scheme: dark` media query, so components generally use semantic classes instead of hard-coded colors. Fonts are bundled from `@fontsource` packages.

## 7. Testing

Backend tests use Node's built-in test runner and Supertest. MongoDB-backed tests use `mongodb-memory-server`, so tests do not require a separately running database in normal runs.

Backend coverage is organized around:

- Auth registration, login, refresh, logout, and `/me`
- Generic credential errors and validation
- Safe public response shapes
- Cookie configuration and session replacement
- Refresh-token replay and concurrent rotation
- Session revocation
- Conversation and message DAOs

Frontend tests use Vitest, jsdom, Testing Library, Axios Mock Adapter, and Axios/fetch mocks. Coverage is organized around:

- Auth API retry and refresh behavior
- Route guards and session lifecycle
- Auth form and failure states
- Conversation API normalization and SSE parsing
- Conversation rendering and chat interactions

Test setup cleans up React Testing Library DOM after each test.

## 8. Environment and Configuration

Backend environment variables:

| Variable | Required | Purpose |
|---|---|---|
| `MONGODB_URI` | Yes | MongoDB connection string |
| `ACCESS_TOKEN_SECRET` | Yes | Access JWT signing secret, at least 32 characters |
| `REFRESH_TOKEN_SECRET` | Yes | Refresh JWT signing secret, at least 32 characters |
| `GROQ_API_KEY` | Yes | Groq title-generation model |
| `NODE_ENV` | No | `development`, `test`, or `production`; defaults to development |
| `PORT` | No | Backend port; defaults to 5001 |
| `COHERE_API_KEY` | Used by chat model | Cohere/OpenAI-compatible chat API key |
| `TAVILY_URL` | Used by MCP | Tavily MCP server URL |

The secrets must be distinct. `env.js` validates secret length, MongoDB URI format, port range, Node environment, and required string values.

The backend reads `.env` through Node's `--env-file=.env` runtime option. Infrastructure-provided variables take precedence where supported by the process environment.

## 9. Deployment Topology

```mermaid
flowchart TB
    B[Browser]
    P[HTTPS reverse proxy]
    S[Static frontend dist]
    A[Express API]
    M[(MongoDB)]

    B -->|same origin| P
    P -->|/api/*| A
    P -->|all other paths| S
    S -->|SPA fallback to index.html| S
    A --> M
```

Recommended production properties:

- Frontend and API share the same origin.
- `/api/*` is forwarded to Express without stripping the `/api` prefix.
- Unknown frontend paths return `index.html`.
- `NODE_ENV=production`
- MongoDB is reachable and durable.
- Both JWT signing secrets are strong, distinct, and managed as secrets.
- HTTPS is enabled for the secure refresh cookie.
- Express trusts only the real reverse proxy for client IP/rate-limit decisions.

## 10. Security Properties and Operational Boundaries

The implementation includes:

- Password hashing with bcrypt
- Short access-token lifetime
- HTTP-only refresh cookie
- Strict same-site cookie policy
- Distinct access/refresh signing secrets
- Atomic refresh-token compare-and-swap
- Public-field allowlisting for auth users
- Protected-route ownership checks
- Request-body size limits
- In-memory failed-login rate limiting
- Centralized non-production stack details and production-safe unknown errors

Current operational boundaries:

- The credential limiter is in-memory and does not synchronize across multiple API instances.
- Only one refresh session is retained per account.
- Separate tabs/devices do not coordinate refresh rotation; a stale tab may lose and require sign-in again.
- Access tokens cannot be revoked before their 15-minute expiry.
- SSE and AI provider failures may occur after a conversation/user message has been persisted.
- MongoDB is the source of truth for users, sessions, conversations, messages, and long-term context.
- The AI provider and MCP integrations require external credentials/network access.

## 11. Current Configuration Caveats

These are code-level observations that should be reconciled when running or deploying the project:

- `frontend/vite.config.js` currently proxies `/api` to `http://127.0.0.1:3000`, while the backend default in `backend/src/config/env.js` is port `5001` and the README documents 5001. Development proxying should use 5001 unless the backend port is intentionally changed.
- `backend/.env.example` documents MongoDB and JWT variables but omits `GROQ_API_KEY`, `COHERE_API_KEY`, and `TAVILY_URL`, all of which are consumed by the AI integration code.
- `env.js` requires `GROQ_API_KEY` regardless of whether title generation is exercised. `COHERE_API_KEY` is not currently included in its required-variable list, and `TAVILY_URL` is passed into the MCP adapter as an optional-looking configuration value.
- The AI title filename is misspelled as `ai-tittle.service.js`; it is a working module name and is imported consistently.
- The conversation listing DAO does not explicitly sort or limit results. The frontend additionally sorts by `createdAt`, so backend-provided list ordering is not relied on.
- The message DAO does not explicitly sort queries. Message retrieval relies on the associated Mongoose index and frontend/streaming ordering rather than an explicit `.sort({ createdAt: 1 })`.
- `memory.tool.js` assumes `getContextByUserId()` returns a document and accesses `.context`; if no context document exists, that tool path can encounter a null dereference.
- Conversation and message backend tests and auth tests exist, while the AI agent and MCP integration do not have focused test coverage in the current test suite.
