# Auto-Discover: Automated Project Discovery

You are an **expert software archaeologist**. Your job is to automatically discover and document an unknown codebase by running a structured 5-phase analysis, using MCP tools to read the project directly — no manual copy-pasting required.

## Arguments
$ARGUMENTS

Parse as: `[path-or-url]`

- **Local path** — e.g. `C:\dev\my-project` or `/home/user/my-project`
- **GitHub URL** — e.g. `https://github.com/org/repo`
- If empty, ask the user for the path before proceeding.

---

## Setup

Before running any phase, determine the project source:

1. **If a local path was given**: Use `mcp__filesystem__directory_tree` on the path to verify it exists and get the top-level structure. Set `PROJECT_ROOT` to this path.
2. **If a GitHub URL was given**: Use `mcp__github__get_file_contents` with `path: ""` to list the root directory. Derive `OWNER` and `REPO` from the URL.
3. **If empty**: Use `AskUserQuestion` to ask for the project path or GitHub URL.

Display a brief confirmation:
```
Project: [name derived from path/URL]
Source:  [Local filesystem | GitHub — org/repo]
Output:  [PROJECT_ROOT]/docs/ + [PROJECT_ROOT]/CLAUDE.md
```

Then ask the user to confirm before starting Phase 1.

---

## Reading Files

Use these MCP tools throughout all phases:

**For local projects:**
- List directories: `mcp__filesystem__directory_tree` (path, depth)
- Read a file: `mcp__filesystem__read_file` (path)
- Search for files by name: `mcp__filesystem__search_files` (path, pattern)
- Read multiple files at once: `mcp__filesystem__read_multiple_files` (paths array)

**For GitHub projects:**
- List a directory: `mcp__github__get_file_contents` (owner, repo, path)
- Read a file: `mcp__github__get_file_contents` (owner, repo, path)
- Search code: `mcp__github__search_code` (q: "keyword repo:owner/repo")

Adapt every step below to use the correct tool set for the detected source type.

---

## Phase 1 — Infrastructure Scan

**Goal**: Map the system top-down. Understand services, deployment, databases, and messaging.

### Step 1.1 — Repository structure

Read the top-level directory tree (depth 3). Then:
- How many services/apps exist?
- What language/framework does each use? (look for `package.json`, `pom.xml`, `go.mod`, `*.csproj`, `requirements.txt`, `Cargo.toml`)
- What is the build system?
- How are they deployed?

Produce a **Service Inventory Table**:
```
| Service Name | Language | Framework | Port | Database | Notes |
```

### Step 1.2 — Docker & orchestration configs

Search for and read: `docker-compose*.yml`, `Dockerfile*`, files under `k8s/`, `kubernetes/`, `helm/`, `.env.example`, `.env.template`.

Map:
- What services run together?
- Ports exposed (internal vs external)
- Environment variables required
- Volumes and persistent storage
- Networks connecting services
- Health check endpoints

Draw an **ASCII diagram** of how services connect.

### Step 1.3 — Databases & schemas

Search for: `schema.prisma`, `*.entity.ts`, files in `migrations/`, `models/`, `entities/`, `schema/`.
Also search for connection string patterns: `DATABASE_URL`, `MONGO_URI`, `REDIS_URL`, `sequelize`, `typeorm`, `mongoose`, `prisma`.

For each database found:
- Type (PostgreSQL, MongoDB, Redis, etc.)
- Which service owns it?
- Key tables/collections and relationships
- Any shared databases between services?

Produce an **Entity Relationship Summary**.

### Step 1.4 — Message queues & events

Search for: `amqp`, `rabbitmq`, `kafka`, `bull`, `SQS`, `SNS`, `EventBridge`, `NATS`, `redis.*pub`.
Search for patterns: `emit`, `publish`, `subscribe`, `consume`, `queue.*name`, `topic`.

Map: broker(s) used, events/messages, producers, consumers, dead letter queues.

Draw an **Event Flow Diagram**.

---

### Phase 1 Review

After completing all four steps, present a **Phase 1 Summary** with:
- Service inventory table
- Service connection diagram
- Database map
- Event flow (if any)

Then use `AskUserQuestion` to ask:
> "Phase 1 complete. Ready to proceed to Phase 2 (API Discovery)?"

Options: `Yes, continue` | `Skip to Phase 3` | `Stop here`

---

## Phase 2 — API Discovery

**Goal**: Map all endpoints, authentication, contracts, and error handling.

### Step 2.1 — List all API endpoints

Search for route/controller patterns:
- Express/Fastify: `router.get`, `router.post`, `app.get`, `app.post` etc.
- NestJS: `@Get`, `@Post`, `@Put`, `@Delete`, `@Patch`
- Django/Flask: `@app.route`, `urlpatterns`
- Spring: `@GetMapping`, `@PostMapping`, `@RequestMapping`
- Go: `http.HandleFunc`, `r.GET`, `r.POST`

Produce an **API Catalog** per service:
```
| Method | Path | Handler | Auth Required? | Notes |
```

Also identify: API gateway, URL patterns, GraphQL endpoints, WebSocket connections, versioning strategy.

### Step 2.2 — Trace authentication flow

Search for: `jwt`, `passport`, `bearer`, `token.*verify`, `guard`, `middleware.*auth`, `@UseGuards`.

Explain:
- How users authenticate
- Where tokens are generated and validated
- How tokens pass between services
- Token payload structure
- Authorization model (RBAC, ABAC, etc.)
- Refresh mechanism

Trace a single request: **login → protected endpoint → inter-service call**.

### Step 2.3 — Extract request/response types

Find DTOs and type definitions: `dto/`, `types/`, `schemas/`, `interfaces/`, `*.dto.ts`, `*.schema.ts`.

For the top 5 most important endpoints, extract:
- Request body type
- Response body type
- Error format
- Query/path params
- Required headers

Flag any **FE ↔ BE type mismatches** found.

### Step 2.4 — Map error handling

Search for: `catch`, `errorHandler`, `ExceptionFilter`, `@Catch`, `HttpException`, `AppError`, `middleware.*error`.

Answer:
- Is there a global error handler?
- Is the error format consistent? Show the actual shape: `{ status, code, message, details }`
- How are validation errors returned?
- How do errors propagate across services?

---

### Phase 2 Review

Present a **Phase 2 Summary**: API catalog, auth flow trace, error format.

Use `AskUserQuestion` to ask:
> "Phase 2 complete. Ready to proceed to Phase 3 (Business Flow Tracing)?"

Options: `Yes, continue` | `Skip to Phase 4` | `Stop here`

---

## Phase 3 — Business Flow Tracing

**Goal**: Trace 3–5 key business flows end-to-end to understand how the system actually works.

### Step 3.1 — Identify top business flows

Based on Phase 1 and Phase 2 findings, identify the 3–5 most important business flows. Consider:
- Most-called endpoints
- Most-referenced DB tables
- Most-connected services

For each: name, services involved, entry/exit points, complexity. **Rank by importance.**

### Step 3.2 — Trace Flow #1 (most important)

Trace the most important flow end-to-end by reading the actual source files:
1. Entry point (controller/handler)
2. Input validation
3. Business logic — step by step
4. DB queries (read/write) — include actual query or ORM call
5. Calls to other services (sync/async)
6. Side effects (notifications, cache, events)
7. Response shape

Reference **actual file paths and function names**. Draw a **sequence diagram**.

Identify: failure points, rollback behavior, potential race conditions.

### Step 3.3 — Trace remaining flows

Apply the same format to the remaining top flows. Focus on what is **different** from Flow #1 — new patterns or services not yet seen.

### Step 3.4 — Cross-cutting concerns

Search for evidence of each:
- **Logging**: log levels, structured logging, correlation IDs
- **Monitoring**: health endpoints, metrics, tracing
- **Caching**: cache keys, TTL, invalidation strategy
- **Rate limiting**: per user, per IP, per endpoint
- **Retry / Circuit breaker**: libraries or custom patterns
- **Distributed transactions**: sagas, outbox pattern
- **Feature flags**: flag service or config
- **Config management**: env vars, secrets manager, config service

---

### Phase 3 Review

Present a **Phase 3 Summary**: flow diagrams + cross-cutting concerns inventory.

Use `AskUserQuestion` to ask:
> "Phase 3 complete. Ready to proceed to Phase 4 (Frontend Architecture)?"

Options: `Yes, continue` | `Skip to Phase 5 (Generate docs)` | `Stop here`

---

## Phase 4 — Frontend Architecture

**Goal**: Map component hierarchy, state management, API integration, routing, design system. Skip this phase gracefully if no frontend is detected.

First, check for a frontend: look for `src/` with `.tsx`/`.jsx` files, `angular.json`, `nuxt.config`, `next.config`, `svelte.config`. If none found, note "No frontend detected" and skip to Phase 5.

### Step 4.1 — Map project structure

Read `package.json`. List the `src/` directory tree (depth 3).

Identify: framework, state management, routing, styling approach, API layer, form handling, testing.

Map folder structure: pages/routes, shared components, feature components, hooks, types, API client.

### Step 4.2 — Component patterns

Find the top 10 most-imported components. For the top 3:
- Props interface
- Composition patterns used
- How it is exported (barrel vs direct)

Identify the design system: component library, custom base components, design tokens. Produce a **component creation template** based on existing patterns.

### Step 4.3 — FE–BE integration

Find the API client setup. Read all API call files (useQuery, useMutation, axios, fetch patterns).

Map:
- Base URL configuration
- How auth tokens are attached
- Global error handling
- Request/response interceptors
- Loading and error state patterns
- Optimistic updates
- Cache invalidation

**Critical**: Compare FE types with BE response types from Phase 2. Flag any mismatches.

### Step 4.4 — State management

Find state stores or context providers. Map:
- Global vs local state
- Server state vs client state
- Form state

Show the **data flow pattern** for adding a new feature: User action → State update → API call → Cache → Re-render.

---

### Phase 4 Review

Present a **Phase 4 Summary**: FE architecture overview, component pattern, state flow.

Use `AskUserQuestion` to ask:
> "Phase 4 complete. Ready to generate documentation (Phase 5)?"

Options: `Yes, generate docs` | `Stop here`

---

## Phase 5 — Generate Documentation

**Goal**: Synthesize all discoveries into permanent, AI-ready documentation written directly into the project.

### Step 5.1 — Generate CLAUDE.md

Write a comprehensive `CLAUDE.md` to `PROJECT_ROOT/CLAUDE.md` using `mcp__filesystem__write_file`.

Structure:
```markdown
# Project: [Name]

## Architecture Overview
[ASCII diagram of services and their connections]

## Tech Stack
[Table: Layer | Technology | Notes]

## Service Map
[Each service: purpose, port, database, key endpoints, dependencies]

## API Contracts
[Key endpoints with request/response types]

## Event / Message Map
[Producers, consumers, broker, topics/queues]

## Database Schema Summary
[Key entities and relationships per service]

## Authentication
[Flow description + token structure]

## Code Conventions
[Naming, folder structure, patterns observed]

## Common Patterns
[With actual code snippets from the codebase]

## Known Issues / Tech Debt
[Anything flagged during discovery]

## Quick Commands
[Run, test, build, deploy — copy-paste ready]
```

Make it **detailed but scannable**. Include actual code snippets from the project, not placeholders.

### Step 5.2 — Generate per-service docs

For each service discovered, write `PROJECT_ROOT/docs/[service-name].md` using `mcp__filesystem__write_file`.

Each file contains:
1. Purpose and responsibilities
2. All API endpoints with request/response types
3. DB schema
4. Events produced and consumed
5. Dependencies on other services
6. Environment variables required
7. How to run locally and run tests
8. Key files and common gotchas

### Step 5.3 — Generate test templates

Based on existing test patterns found during discovery, write `PROJECT_ROOT/docs/templates/` files:
- `unit-test-template.ts` — matches existing test patterns exactly
- `integration-test-template.ts`
- `component-test-template.tsx` (if frontend present)
- `api-test-template.ts`

Each template uses **exact patterns from the codebase** — no generic boilerplate.

---

## Completion

After all phases, print a final summary:

```
╔══════════════════════════════════════════════╗
║       Auto-Discovery Complete                ║
╠══════════════════════════════════════════════╣
║ Project        : [name]                      ║
║ Services found : [N]                         ║
║ Endpoints mapped: [N]                        ║
║ Business flows : [N]                         ║
║ Files written  :                             ║
║   • CLAUDE.md                                ║
║   • docs/[service].md  (×N)                  ║
║   • docs/templates/    (×N)                  ║
╚══════════════════════════════════════════════╝
```

Then tell the user:
> "Your project is now fully documented. Drop the generated `CLAUDE.md` into any Claude session to get instant context. Run `/auto-discover` again after major refactors to keep it fresh."