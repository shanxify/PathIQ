# PathIQ

**Repository Owner & Maintainer: Sudharshan K (shanxify)**

A full-stack peer technical interview and real-time collaborative coding platform powered by Next.js, Fastify, PostgreSQL, Redis, Socket.IO, Yjs CRDTs, Monaco Editor, and Google Gemini AI.

---

## Project Overview

PathIQ is a monorepo web application designed for realistic, structured technical interview practice. It combines two core experiences in a single platform:

1. **Multi-Peer Mock Interview Rooms** — Candidates and peer interviewers rotate through structured rounds (`role_selection` → `voting` → `answering` → `evaluating` → `reveal` → `completed`) with server-enforced BullMQ timers, peer question voting, scored evaluations, awards, and AI-generated performance analysis.
2. **1v1 Live Coding Arena** — An interviewer and candidate collaborate in a shared workspace featuring real-time CRDT-synced code editing (Monaco Editor + Yjs), question proposal and selection, test-case execution, WebRTC video communication, and structured post-session feedback.

---

## Key Features

- **JWT Authentication & Rate Limiting:** Secure registration, login, and token refresh (`15m` access / `7d` refresh) using `bcryptjs` password hashing, Fastify auth middleware, Socket.IO token verification, and `@fastify/rate-limit`.
- **Multi-Role Interview Support:** Supports `software_engineer`, `ai_engineer`, `data_analyst`, `web_developer`, `cybersecurity_engineer`, and `devops_engineer` interview tracks.
- **Deterministic Phase Engine:** Redis-backed room/session state and BullMQ (`interview-timers`) worker jobs keep voting, answering, and evaluation timers synchronized across all connected clients, including reconnects.
- **Peer Awards & Leaderboards:** Post-session rankings (`SessionResult`) and peer-voted awards (`best_technical`, `best_communicator`, `best_critical_thinker`, `best_interviewer`).
- **Dockerized Full-Stack Deployment:** Production and development Docker Compose setups with PostgreSQL, Redis, Fastify API/WebSocket server, Next.js frontend, and an optional Nginx reverse proxy profile.

---

## AI-Assisted Mock Interviews

PathIQ integrates the **Google Gemini API** (`@google/generative-ai`) across three stages of the interview lifecycle, with graceful score-based fallbacks when `GEMINI_API_KEY` is not configured:

- **Adaptive Question Selection (`selectNextQuestion` & `selectAdaptiveSecondQuestion`):** Evaluates the candidate's first-round answer and human score to dynamically choose either a deeper follow-up or an alternative question for Question 2.
- **Post-Session Performance Analysis (`analyzeInterviewPerformance`):** Synthesizes evaluator scores and written feedback into structured `summary`, `strengths`, `weaknesses`, and `studyTopics` persisted in PostgreSQL (`AiAnalysis`).
- **Post-Session Solutions & Visual Diagrams:** Generates ideal answers, core concepts, and **Mermaid** diagrams rendered directly in the frontend (`MermaidDiagram.tsx`).

---

## Real-Time Collaborative Coding

The 1v1 Coding Arena (`apps/web/src/components/coding/`) provides a low-latency collaborative environment:

- **CRDT Code Synchronization:** Built on **Yjs** (`yjs`, `y-websocket`, `y-monaco`) mounted on the backend's `/yjs` WebSocket upgrade path (`ws`), enabling conflict-free concurrent editing and live cursor/user awareness in **Monaco Editor**.
- **Structured Arena Phases:** Interviewers propose coding problems (`proposing` → `selecting` → `coding` → `finished`), candidates solve them with visible test cases, and interviewers submit multi-criteria evaluations (`technicalScore`, `problemSolving`, `communication`, `codeQuality`, and written feedback).
- **Live Communication:** Integrated Socket.IO room signaling (`codingSocket.ts`) and WebRTC video overlay components (`WebRTCProvider.tsx`, `VideoOverlay.tsx`).

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Monorepo & Build** | Turborepo (`turbo`), npm workspaces (`npm@10.8.2`), TypeScript |
| **Frontend** | Next.js `16.2.10`, React `19.2.4`, Tailwind CSS v4, Zustand, Framer Motion, Mermaid |
| **Code Editor & CRDT** | Monaco Editor (`@monaco-editor/react`), Yjs, `y-monaco`, `y-websocket` |
| **Backend** | Node.js (`>=20`), Fastify, Socket.IO, `ws` (Yjs WebSocket server) |
| **Database & Cache** | PostgreSQL 16, Prisma ORM, Redis 7 (`ioredis`), BullMQ |
| **AI Integration** | Google Gemini API (`@google/generative-ai`) |
| **Infrastructure & Testing** | Docker, Docker Compose, Nginx, Vitest, Playwright |

---

## System Architecture

```mermaid
flowchart LR
    Client["Next.js + React Client<br/>(Monaco Editor, Yjs, Socket.IO Client)"]
    Nginx["Nginx Reverse Proxy<br/>(Optional Profile)"]
    API["Fastify Server<br/>(REST API, Auth, Rate Limit)"]
    SIO["Socket.IO Server<br/>(Rooms, Interview, Coding)"]
    YJS["Yjs WebSocket Server<br/>(/yjs CRDT Sync)"]
    PG[("PostgreSQL<br/>(Prisma ORM)")]
    Redis[("Redis<br/>(State & BullMQ Timers)")]
    Gemini["Google Gemini API<br/>(Adaptive Qs & Analysis)"]

    Client -->|HTTP / REST| Nginx
    Client -->|WebSocket| Nginx
    Nginx --> API
    Nginx --> SIO
    Nginx --> YJS
    Client -.->|Direct in Dev| API
    Client -.->|Direct in Dev| SIO
    Client -.->|Direct in Dev| YJS

    API --> PG
    SIO --> PG
    SIO --> Redis
    API --> Gemini
    SIO --> Gemini
```

---

## Repository Structure

```text
PathIQ/
├── apps/
│   ├── server/                 # Fastify API, Socket.IO, Yjs WS, Prisma, BullMQ & Gemini services
│   │   ├── prisma/             # Prisma schema (schema.prisma) and database seed script (seed.ts)
│   │   ├── src/
│   │   │   ├── config/         # PostgreSQL (database.ts) and Redis (redis.ts) clients
│   │   │   ├── middleware/     # JWT authentication middleware (auth.ts)
│   │   │   ├── routes/         # REST routes: auth, rooms, ai, codingRoutes
│   │   │   ├── services/       # aiService, aiInterviewerService, questionService, prismService
│   │   │   └── sockets/        # roomSocket, interviewSocket, codingSocket, sessionHelpers
│   │   └── test/               # Vitest unit & integration tests
│   └── web/                    # Next.js 16 App Router frontend
│       ├── src/
│       │   ├── app/            # Pages: home, login, register, dashboard, room/[code], arena/[id]
│       │   ├── components/     # Coding arena, interview room, and common UI (Mermaid, timers)
│       │   ├── services/       # Axios API client and Socket.IO client
│       │   ├── store/          # Zustand stores (authStore, roomStore)
│       │   └── utils/          # y-monaco CRDT binding helper
│       └── tests/              # Playwright E2E test specs
├── packages/
│   └── shared-types/           # Shared TypeScript interfaces & Socket.IO event contracts
├── nginx/                      # Nginx reverse proxy configuration
├── docker-compose.yml          # Production stack (postgres, redis, server, web, nginx)
├── docker-compose.dev.yml      # Development Docker Compose configuration
├── turbo.json                  # Turborepo pipeline configuration
└── package.json                # Root workspace scripts
```

---

## Installation and Setup Instructions

### Prerequisites

- **Node.js** `>= 20` and **npm** `10.x`
- **PostgreSQL** `16+` and **Redis** `7+` (or **Docker** & **Docker Compose**)

### Option A: Local Development

1. **Clone the repository:**
   ```bash
   git clone https://github.com/shanxify/PathIQ.git
   cd PathIQ
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables** (see [Environment Configuration](#environment-configuration)).

4. **Push the Prisma schema and seed the database:**
   ```bash
   npm run db:push
   npm --workspace=@peerprep/server run db:seed
   ```

5. **Start the development servers (via Turborepo):**
   ```bash
   npm run dev
   ```
   - Frontend: `http://localhost:3000`
   - Backend API & WebSockets: `http://localhost:3001`

### Option B: Docker Compose

```bash
docker compose up --build
```

To include the Nginx reverse proxy on port `80`:

```bash
docker compose --profile nginx up --build
```

### Running Tests

```bash
# Server unit/integration tests (Vitest)
npm --workspace=@peerprep/server run test

# Frontend E2E tests (Playwright)
npx --workspace=web playwright test
```

---

## Environment Configuration

Create `apps/server/.env` from `apps/server/.env.example`:

| Variable | Description | Example / Default |
| --- | --- | --- |
| `PORT` | Backend server port | `3001` |
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://postgres:password@localhost:5432/peerprep` |
| `REDIS_URL` | Redis connection string | `redis://localhost:6379` |
| `JWT_SECRET` | Secret for signing access tokens | Long random string |
| `JWT_REFRESH_SECRET` | Secret for signing refresh tokens | Long random string |
| `JWT_EXPIRES_IN` | Access token TTL | `15m` |
| `JWT_REFRESH_EXPIRES_IN` | Refresh token TTL | `7d` |
| `GEMINI_API_KEY` | Google Gemini API key (optional; enables AI features) | `your-gemini-api-key-here` |
| `GEMINI_MODEL` | Optional Gemini model override | `gemini-3.8-flash` / `gemini-3.5-flash-lite` |
| `CLIENT_URL` | Allowed frontend origin | `http://localhost:3000` |
| `NODE_ENV` | Runtime environment | `development` |

Optional root `.env` variables (`.env.example`) for observability (`prismService.ts`):

- `PRISMTRACE_API_KEY`
- `PRISMTRACE_PROJECT_ID`
- `PRISMTRACE_HOST`

Frontend public environment variables (`apps/web/.env.production` / Docker build args):

- `NEXT_PUBLIC_API_URL` (default `http://localhost:3001`)
- `NEXT_PUBLIC_SOCKET_URL` (default `http://localhost:3001`)
- `NEXT_PUBLIC_WEBSOCKET_URL` (optional override for `/yjs` WebSocket endpoint)

---

## Repository Maintenance

- **Repository:** [https://github.com/shanxify/PathIQ](https://github.com/shanxify/PathIQ)
- **Active Branches:** `main` (production baseline), `pathiq` (development branch)
- **Maintainer:** Sudharshan K (`shanxify`)
- **Provenance:** Authorized codebase import maintained by Sudharshan K. Original project created by [Dineshh-007](https://github.com/Dineshh-007/PathIQ).
