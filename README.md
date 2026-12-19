# Nishpadya

Nishpadya is an AI-assisted task tracker. The repository contains a React web client and a Node.js/Express API backed by MongoDB.

## Application architecture

The browser app calls the API over HTTP. The API handles authentication and task operations, persists users and tasks with Mongoose, and delegates avatar storage and AI assistance to external services.

```mermaid
flowchart LR
    Browser["User's browser"]
    UI["React 19 + Vite client<br/>Landing · Login · Dashboard"]
    API["Express API<br/>JSON · CORS · cookies"]
    Auth["JWT authentication<br/>access + refresh tokens"]
    Users["User routes"]
    Tasks["Task routes"]
    DB[("MongoDB<br/>Mongoose models")]
    Cloudinary["Cloudinary<br/>avatar images"]
    AI["Gemini-compatible API<br/>AI task assistance"]

    Browser --> UI
    UI -->|"Axios · VITE_API_URL<br/>with credentials"| API
    API --> Auth
    Auth --> Users
    Auth --> Tasks
    Users --> DB
    Tasks --> DB
    Users -->|"optional avatar upload"| Cloudinary
    Tasks -->|"task context"| AI
```

### Data model

```mermaid
erDiagram
    USER ||--o{ TASK : owns
    TASK ||--o{ AI_ASSIST : context

    USER {
        ObjectId id
        string name
        string email
        string password
        string avatar
        string refreshToken
    }
    TASK {
        ObjectId id
        string title
        string description
        string status
        string priority
        date dueDate
        string aiAssist
        ObjectId owner
    }
    AI_ASSIST {
        ObjectId id
        string ToDo_item
        ObjectId Context
        string aiAssist
    }
```

`User` and `Task` documents are the primary application records. Tasks refer to their owner; the `AiAssist` schema also defines a task context reference. AI output can be stored on a task in its `aiAssist` field.

## Main components

- **Web client (`app/`)** — React pages and components, client-side routes, and an Axios client configured with `VITE_API_URL`.
- **API (`server/`)** — Express middleware, user and task routes/controllers, JWT authentication, and shared response/error helpers. The API listens on port `8000` by default.
- **Database** — MongoDB accessed through Mongoose. The database name is `Nishpadya`.
- **External services** — Cloudinary is used for avatar images; task assistance is sent through the configured Gemini-compatible API.

The API route groups are `/api/v1/users` and `/api/v1/task`. Protected routes require a valid access token, normally sent in an HTTP-only cookie. The landing page also checks `/api/v1/health-check`.

## Run locally

You need Node.js/npm and a MongoDB instance. Configure environment variables before starting the API:

1. In `server/`, create a `.env` file with the values required by the server: `MONGODB_URI`, `PORT`, `CORS_ORIGIN`, `ACCESS_TOKEN_SECRET`, `ACCESS_TOKEN_EXPIRY`, `REFRESH_TOKEN_SECRET`, `REFRESH_TOKEN_EXPIRY`, Cloudinary credentials (`CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`), and AI credentials (`GEMINI_API_KEY`, optionally `GEMINI_BASE_URL`).
2. In `app/`, set `VITE_API_URL` to the API origin (for example, `http://localhost:8000/`).
3. Start the API and web client in separate terminals:

   ```sh
   cd server
   npm install
   npm run dev
   ```

   ```sh
   cd app
   npm install
   npm run dev
   ```

The Vite development server prints the local URL when it starts.

## Repository layout

```text
app/
  src/
    api/          Axios API client
    components/   Reusable interface components
    pages/        Landing, auth, dashboard, and demo pages
    router.jsx    Client-side routes
server/
  src/
    controllers/  User, task, and AI request handlers
    db/           MongoDB connection
    middleware/   Authentication and upload middleware
    models/       Mongoose schemas
    routes/       Versioned API route groups
    utils/        Cloudinary, AI, and API helpers
```
