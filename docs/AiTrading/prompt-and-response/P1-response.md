Ran list workspace files
Analyzed AI_Trading_Platform_Master_Architecture_Blueprint_v1.1.docx pages 1–100
Ran check installed dev tools

# M0 Investigation & Architecture Plan — v1.1

> **Status:** Investigation and planning complete. **No files were created or modified, no dependencies were installed, no destructive commands were run, and no Git commits were made.** Waiting for your approval before starting implementation.

**Primary Reference Analyzed:** [AI_Trading_Platform_Master_Architecture_Blueprint_v1.1.docx](file:///c:/Users/rizwank/Documents/AI-Trading-Platform/docs/AI_Trading_Platform_Master_Architecture_Blueprint_v1.1.docx) (8 pages, dated 29 Dec 2026)

**Current Workspace & Local Environment Check (read-only):**
- Workspace contains only `docs/AI_Trading_Platform_Master_Architecture_Blueprint_v1.1.docx`.
- Git repository is **not yet initialized** (`.git` not present).
- **Detected locally:** `node v24.21.0`, `npm 11.19.0`, `python 3.12.9`, `git 2.56.1.windows.1`.
- **Not found on `PATH`:** `docker` (Docker Desktop + WSL2 backend required for Docker Compose workflow) and `pnpm`.

---

## 1. Architecture Understanding Summary

### Core Architectural Decision
A **local-first, cloud-ready Modular Monolith** with an isolated **Python/FastAPI research & quant service**, designed for **NSE/BSE cash equities** (swing and positional trading). Starts with a single owner account, **synthetic/historical market data**, and a **MOCK/PAPER broker adapter**, while enforcing multi-tenant isolation (`tenant_id`, RBAC, PostgreSQL RLS) from day one.

### Approved v1.1 Decision Register (Q1–Q5)
| ID | Decision | Architectural Implication |
|---|---|---|
| **Q1** | Multi-broker architecture | Broker-neutral adapter contract (`authenticate`, `quote`, `submit`, `status`, `cancel`, `fills`, `holdings`, `funds`, webhook verify). Initial adapter: `MOCK`/`PAPER` only. Zerodha, Upstox, Angel One are unconfirmed candidates. |
| **Q2** | Historical market data first | Start with EOD/historical datasets and point-in-time screening. Real-time feeds deferred until licensed vendor/rights/cost approved. |
| **Q3** | Multi-model AI | Provider-neutral model adapter with per-workflow selection, cost/token caps, strict JSON outputs, and versioned execution logs. No provider locked in yet. |
| **Q4** | Personal-first rollout | One owner account initially; preserve `tenant_id`, RBAC, and tenant isolation across DB/API/jobs/caches. Public signup and billing remain disabled. |
| **Q5** | Full prompt automation | Support click-to-run, scheduled runs, and connected multi-step DAG workflows. Automated runs can **only** produce research and draft trade plans — never live orders. |

### Approved ADRs (ADR-001 through ADR-007)
- **ADR-001:** Hybrid stack — Node.js/TypeScript transactional core + Python/FastAPI research/quant.
- **ADR-002:** Modular monolith initially (no unnecessary microservices, Kafka, or Kubernetes).
- **ADR-003:** PostgreSQL is the single source of truth; Redis is cache/queue only (never ledger).
- **ADR-004:** AI **never** executes orders — human approval + deterministic pre-trade risk engine mandatory.
- **ADR-005:** Published prompt, workflow, and strategy versions are immutable.
- **ADR-006:** Broker is execution truth; internal double-entry ledger reconciled daily.
- **ADR-007:** Local-first Docker Compose, AWS-ready via Terraform IaC later.

### Bounded Contexts & Strict Separation
Keep these modules logically isolated inside the modular monolith (separate module folders, DB schemas or prefixed ownership, explicit internal interfaces/events) and physically separate research from execution:

1. **Identity / Tenancy** (control plane) — tenants, users, memberships, MFA, credentials refs
2. **Market Data** (data plane) — instrument master, adjusted OHLCV bars, corporate actions, freshness/provenance
3. **Research & AI** (isolated service + Node orchestration) — prompts, workflows, runs, screening, indicators, backtesting, AI agents, chart packets
4. **Strategies** — versioned Strategy DSL, screening results, candidates, draft trade plans
5. **Risk Management** (deterministic) — policy evaluation, pre-trade checks, exposure/notional/loss caps, kill switch
6. **Order Execution / OMS** — trade intents, approval binding, state machine, transactional outbox, broker adapter, reconciliation
7. **Portfolio Accounting / Ledger** — append-only double-entry cash ledger, position lots (FIFO/policy TBD), fills, P&L, quarterly close & audit snapshots
8. **Governance & Billing** — immutable audit events (hash-chained), tenant quotas, subscriptions (disabled until commercial SaaS)

### Out of Scope (Initial Releases)
Derivatives, HFT, fully autonomous order execution, live broker integrations, real trading, custody of client funds, guaranteed returns, exchange membership, portfolio management on behalf of clients, public onboarding/billing.

### Key Guardrails
- **Browser never talks to brokers or AI providers directly.**
- **No broker tokens or secrets in browser state or AI prompts.**
- **Fail closed** on uncertain broker state, stale market data, or risk state uncertainty (preserve read-only visibility).
- **Synthetic/mock data** must carry explicit provenance flags (e.g., `source = 'SYNTHETIC_SEED'`, `is_synthetic = true`) and UI banners so it can never be mistaken for live NSE/BSE prices.

---

## 2. Proposed Folder Structure

Aligned directly with Blueprint Section 05 (monorepo layout, layer rules, and Python module boundaries):

```text
AI-Trading-Platform/
├── docs/
│   ├── AI_Trading_Platform_Master_Architecture_Blueprint_v1.1.docx  (existing)
│   └── adr/                           # ADR-001..ADR-007 + new M0 decision records
│
├── packages/
│   ├── contracts/                     # OpenAPI 3.1 specs, JSON Schemas (prompts, DAG, DSL, errors)
│   │   ├── openapi/                   # api.openapi.yaml, research.openapi.yaml
│   │   ├── schemas/                   # prompt-output, strategy-dsl-v1, workflow-dag, error-envelope
│   │   └── generated/                 # Generated TS types/clients & Pydantic models
│   └── ui/                            # Lightweight placeholder package for shared UI primitives (deferred growth)
│
├── apps/
│   ├── web/                           # React + Vite + TypeScript frontend
│   │   ├── public/
│   │   ├── src/
│   │   │   ├── app/                   # Router, providers, query client, auth guard
│   │   │   ├── api/                   # Generated typed client + error/correlation interceptor
│   │   │   ├── features/              # Feature slices: auth, dashboard, instruments, watchlists,
│   │   │   │                          # prompts, workflows, screening, strategies, plans,
│   │   │   │                          # orders, portfolio, audit, settings
│   │   │   ├── components/            # App shell, synthetic-data banner, shared layout
│   │   │   ├── lib/                   # Formatting (decimal-safe display, UTC/IST), constants
│   │   │   └── test/                  # Vitest + RTL setup
│   │   ├── Dockerfile
│   │   └── package.json
│   │
│   └── api/                           # Node.js + Express + TypeScript modular monolith + BullMQ worker
│       ├── src/
│       │   ├── config/                # Env validation (Zod), feature flags, fail-fast startup
│       │   ├── shared/                # Errors, correlation ID, logger (redacted), decimal utils,
│       │   │                          # clock, DB pool/tenant context, outbox helper, idempotency
│       │   ├── middleware/            # Auth, MFA check, tenant context, RBAC, rate limit, security headers
│       │   ├── infrastructure/        # Postgres, Redis/BullMQ, S3/object-storage adapter, research HTTP client
│       │   ├── modules/               # Each follows: routes -> controller -> service -> domain -> repository
│       │   │   ├── health/            # /health/live, /health/ready
│       │   │   ├── identity/          # Tenancy, users, memberships, sessions, MFA, api_credentials
│       │   │   ├── market-data/       # Instruments, bars read/ingest, corporate_actions, freshness
│       │   │   ├── research/          # Prompts, versions, workflows, run orchestration & persistence
│       │   │   ├── strategies/        # Strategies, versions, DSL validation, screenings, candidates, trade_plans
│       │   │   ├── risk/              # Deterministic pre-trade rules, reservations, kill switch
│       │   │   ├── orders/            # Trade intents, approval binding, OMS state machine, outbox,
│       │   │   │                      # reconciliation, broker adapters (mock/paper only in Phase 1)
│       │   │   ├── portfolio/         # Double-entry ledger, fills posting, positions_snapshot, P&L, quarterly audit
│       │   │   ├── governance/        # Hash-chained audit_events, outbox_events
│       │   │   └── billing/           # Tenant quota & subscription foundation (disabled in M1)
│       │   ├── worker/                # BullMQ worker entrypoint (research jobs, outbox relay, reconciliation)
│       │   ├── app.ts                 # Express app factory (testable without listening)
│       │   └── server.ts              # HTTP server bootstrap + graceful shutdown
│       ├── db/
│       │   ├── migrations/            # Versioned SQL migrations (run via privileged migration role)
│       │   └── seeds/                 # Clearly-labeled synthetic NSE/BSE & mock paper account seeds
│       ├── tests/                     # unit/, integration/, contract/, cross-tenant/
│       ├── Dockerfile
│       └── package.json
│
├── services/
│   └── research/                      # Python 3.12 + FastAPI (isolated research/quant service)
│       ├── app/
│       │   ├── api/                   # FastAPI routers: health, screening, indicators, backtest, agents, charts
│       │   ├── core/                  # Settings (pydantic-settings), structured logging, auth middleware, errors
│       │   ├── domain/
│       │   │   ├── screening/         # Point-in-time filters, explainable pass/fail rules
│       │   │   ├── indicators/        # Pure deterministic indicators (no LLM dependency)
│       │   │   └── backtest/          # Next-bar simulation engine, fees/slippage/corporate-action hooks
│       │   ├── agents/                # Prompt-driven agent runners (strict JSON output, NO_TRADE support)
│       │   ├── tools/                 # Allowlisted read-only tools with SSRF/data-freshness guards
│       │   ├── providers/             # Provider-neutral LLM adapter (mock provider first; configurable later)
│       │   ├── jobs/                  # Async task executors invoked by worker (idempotent, time-bounded)
│       │   └── main.py                # FastAPI app factory
│       ├── tests/                     # pytest unit, property, contract, deterministic indicator tests
│       ├── pyproject.toml             # Pinned dependencies + ruff/mypy/pytest config
│       └── Dockerfile
│
├── infra/
│   ├── docker/
│   │   ├── compose.yaml               # Local stack (postgres, redis, minio/s3-mock, api, worker, research, web)
│   │   ├── postgres/init/             # Role separation scripts (migrator vs app_user)
│   │   └── .env.example               # Template only — never real secrets
│   └── terraform/                     # Placeholder modules for future AWS migration (network, compute, db, etc.)
│
├── tests/
│   └── e2e/                           # Playwright end-to-end tests (added incrementally M1–M3)
│
├── .github/workflows/                 # CI template (lint, typecheck, unit, contract, integration, security scan)
├── .env.example                       # Root convenience template pointing to infra/docker/.env.example
├── .gitignore
├── .editorconfig
├── .gitattributes                     # Enforce LF for shell/Docker/SQL files on Windows
├── package.json                       # Workspace root scripts
└── README.md                          # Local Windows setup & synthetic-data disclaimer
```

> **Layering Rule (enforced via lint/review):** Inside `apps/api/src/modules/<mod>/`, flow is strictly `routes -> controller -> application service -> domain rules -> repository/adapter`. The `domain/` layer must **never** import Express, BullMQ, PostgreSQL drivers, or broker SDKs. In `services/research/`, deterministic `domain/indicators`, `domain/screening`, and `domain/backtest` must **never** call LLMs.

---

## 3. Technology and Dependency Selection

All dependency choices stick strictly to the approved stack. Exact versions should be pinned in lockfiles at implementation time.

### Workspace & Tooling
- **Package manager:** `npm` workspaces (already installed: `npm 11.19.0`) **OR** `pnpm` (requires installation). Recommendation: decide before scaffolding — `npm` workspaces avoids extra global tooling on Windows, while `pnpm` offers stricter dependency isolation.
- **Formatting/Linting:** ESLint + Prettier (TS/React), Ruff + Mypy (Python).
- **Git hygiene:** `.gitattributes` enforcing `eol=lf` for `.sh`, `.sql`, `.yaml`, `Dockerfile`, and Python files on Windows.

### Frontend (`apps/web`)
| Concern | Proposed Choice | Rationale |
|---|---|---|
| Core | React + TypeScript + Vite | Mandated by blueprint Section 05 |
| Routing | React Router | Standard SPA routing |
| Server State | TanStack Query | Caching, invalidation, correlation/error handling, polling run status |
| Forms & Validation | React Hook Form + Zod | Aligns with contract schemas |
| Styling | Tailwind CSS (or CSS Modules — confirm) | Fast UI prototyping for data-heavy tables/forms |
| Charts (M2+) | TradingView Lightweight Charts or ECharts | Deferred until M2 chart packets; no heavy lib needed in M0/M1 |
| Testing | Vitest + React Testing Library + Playwright (`tests/e2e`) | Fast unit/component + E2E |

### Backend Core & Worker (`apps/api`)
| Concern | Proposed Choice | Rationale |
|---|---|---|
| Runtime / HTTP | Node.js 24 LTS + Express + TypeScript | Mandated; matches installed `node v24.21.0` |
| Validation | Zod (runtime DTO + env config) + Ajv (JSON Schema v2020-12 for DSL/DAG/prompt outputs) | Strict contract enforcement |
| Decimal Math | `decimal.js` or `big.js` | **Never** JS `number`/float for money, qty, prices, fees |
| PostgreSQL Driver | `pg` + SQL migration runner (`node-pg-migrate` or `dbmate` — pick one) | Direct SQL control for RLS, partitioning, `SELECT ... FOR UPDATE`, transactional outbox, zero ORM magic hiding precision/locks |
| Queue / Cache | `ioredis` + `bullmq` | Mandated by blueprint |
| Object Storage | `@aws-sdk/client-s3` | Works identically against local S3 emulator and future AWS S3 |
| Logging / Telemetry | `pino` (JSON logs with field redaction) + OpenTelemetry-ready hooks | Fast, structured, secret-safe |
| Security | `helmet`, `cors`, `express-rate-limit`, `cookie-parser`, Node `crypto` / `argon2` (if local auth in M1 dev) | Hardening defaults |
| API Docs / Contracts | `openapi-typescript` (or `openapi-zod-client`) | Single source of truth in `packages/contracts` |
| Testing | Vitest (or Jest) + Supertest + `fast-check` (property-based for ledger balance & idempotency) + Testcontainers (optional) | Covers unit, integration, cross-tenant, property tests |

### Python Research & Quant Service (`services/research`)
| Concern | Proposed Choice | Rationale |
|---|---|---|
| Runtime / API | Python 3.12 + FastAPI + Uvicorn | Mandated; matches installed `python 3.12.9` |
| Validation / Config | Pydantic v2 + `pydantic-settings` + `jsonschema` | Contract validation & strict AI JSON outputs |
| HTTP Client | `httpx` (async, timeouts, limits) | Outbound calls to adapters/object storage |
| Numeric / Quant (M2+) | `numpy`, `pandas` (or `polars`), `decimal` stdlib for money reconciliation | Separate deterministic quant math from LLM layer |
| Chart Generation (M2+) | `matplotlib` (server-side static PNG + source hash) | Non-authoritative visual packet paired with structured OHLCV JSON |
| LLM Adapter | Provider-neutral protocol + `MockLLMProvider` first | Vendor SDKs added only as optional adapters once provider approved (Q3) |
| Testing | `pytest`, `pytest-asyncio`, `hypothesis` (property-based), `httpx` AsyncClient | Matches blueprint Section 14 |

> **Explicitly excluded (per instructions & ADR-002):** No Kafka, no RabbitMQ, no Kubernetes, no service mesh, no GraphQL, no distributed microservices beyond `apps/api` (+ BullMQ worker) and `services/research`.

---

## 4. Database Initialization Plan (PostgreSQL)

### Core Schema Rules (Blueprint Section 06)
1. **Primary keys:** `UUID` (`gen_random_uuid()` via `pgcrypto`, or app-generated UUIDv7/v4 — confirm).
2. **Timestamps:** `TIMESTAMPTZ` stored in UTC.
3. **Financial values:** `NUMERIC(20, 6)` (or domain-specific precision e.g., `NUMERIC(18, 4)` for price, `NUMERIC(18, 6)` for qty, `NUMERIC(20, 4)` for money/ledger) — **never** `FLOAT` / `DOUBLE PRECISION` / `REAL`.
4. **Multi-tenancy:** Every tenant-owned table has `tenant_id UUID NOT NULL REFERENCES identity.tenants(id)`.
5. **Immutability:** `order_events`, `fills`, `audit_events`, published `prompt_versions`/`workflow_versions`/`strategy_versions`, `audit_snapshots`, and `ledger_entries` are **append-only** (DB triggers/permissions deny `UPDATE`/`DELETE`; corrections use compensating entries).
6. **Time partitioning:** Design `market.bars` and `orders.order_events` / `governance.audit_events` for range partitioning by `ts` / `occurred_at` / `created_at` (monthly/quarterly partitions).

### Schema Organization (Logical Bounded Contexts inside one PostgreSQL DB)
Using **PostgreSQL schemas** inside a single database preserves ACID cross-context transactions (e.g., risk reservation + order + outbox + audit in one commit) while keeping module boundaries crystal clear:

| Schema | Tables (from Blueprint Section 06) | Key Constraints |
|---|---|---|
| `identity` | `tenants`, `users`, `memberships`, `api_credentials` | Unique `(tenant_id, user_id)`; unique user email; `secret_ref` only (never raw tokens) |
| `market` | `instruments`, `bars` (partitioned), `corporate_actions`, `data_snapshots` | Unique `(instrument_id, interval, ts, source)`; `is_synthetic` / `source` provenance flag |
| `research` | `prompts`, `prompt_versions`, `workflows`, `workflow_versions`, `runs`, `run_steps` | Unique `(prompt_id, version)`; published versions immutable; `runs` pins prompt/model/data snapshot IDs |
| `strategies` | `strategies`, `strategy_versions`, `screenings`, `candidates`, `trade_plans` | Unique `(strategy_id, version)`; `trade_plans` carry `expires_at` and version counter |
| `risk` | `risk_policies`, `risk_decisions`, `kill_switches` | `risk_decisions` linked to `intent_id` and `policy_version` |
| `orders` | `broker_accounts`, `trade_intents`, `orders`, `order_events` (partitioned), `fills` | Unique `client_order_id`; unique `(broker_account_id, broker_order_id)`; unique `(order_id, broker_fill_id)` |
| `accounting` | `ledger_entries`, `positions_snapshot`, `audit_snapshots` | Double-entry invariant: per `entry_group_id`, `SUM(debit) = SUM(credit)`; immutable `audit_snapshots` |
| `governance` | `audit_events` (partitioned), `outbox_events`, `subscriptions` | Hash chain (`old_hash`, `new_hash`) per tenant; outbox indexed on `(published_at NULLS FIRST, created_at)` |

*(Note: `watchlists` and `watchlist_items` are required in M1 per Section 15 and should be added under `strategies` or `market` — flagged in Section 9.)*

### Role Separation & Row-Level Security (RLS)
Initialize two PostgreSQL roles on DB creation (`infra/docker/postgres/init/`):
1. **`app_migrator` (privileged DDL role):** Used **only** during migrations/seeds. Never used by the running API or worker.
2. **`app_runtime` (least-privilege DML role):** No DDL rights, no `BYPASSRLS`. Cannot `UPDATE`/`DELETE` append-only tables.
3. **RLS Defense-in-Depth:** Enable `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` and `FORCE ROW LEVEL SECURITY` on all tenant-owned tables with policy:
   ```sql
   tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid
   ```
   Every DB transaction executed by `apps/api` runs `SET LOCAL app.tenant_id = $1` inside the transaction before querying (safe with connection pooling — clears automatically on commit/rollback).
   *(Platform-level global tables like `market.instruments` and `market.bars` remain readable across tenants once licensed, with `tenant_id` omitted or scoped separately for custom/uploaded datasets.)*

### Initialization & Seed Strategy (M0/M1 Local Dev)
1. Container startup runs `init` script creating extensions (`pgcrypto`, `citext` if desired), schemas, and `app_migrator` / `app_runtime` roles.
2. Migration runner executes numbered migrations (`0001_init_schemas.sql`, `0002_identity.sql`, ..., `0008_governance_rls.sql`).
3. Idempotent seed script (`seeds/dev_synthetic.sql` — strictly gated to `NODE_ENV=development` and `SEED_SYNTHETIC_DATA=true`) creates:
   - 1 default personal tenant + 1 owner account (credentials injected via env, **never hardcoded**)
   - Synthetic NSE/BSE sample instruments (clearly prefixed/tagged `source = 'SYNTHETIC_MOCK'`, e.g., mock tickers or explicitly flagged sample data — **never** misrepresented as live quotes)
   - 1 `MOCK`/`PAPER` broker account with synthetic opening cash balance recorded via balanced double-entry `ledger_entries`.
   - 1 sample draft prompt and risk policy template.

---

## 5. API Communication Design

```mermaid
flowchart LR
    Web["React Web (apps/web)"] -->|"REST/JSON + Session/Bearer + X-Correlation-Id"| API["Node.js API (apps/api)"]
    API -->|"SQL + SET LOCAL app.tenant_id"| PG[("PostgreSQL (Source of Truth)")]
    API -->|"Enqueue jobs / Outbox relay"| Redis[("Redis + BullMQ")]
    Worker["Node Worker (apps/api/worker)"] -->|"Consume BullMQ jobs"| Redis
    Worker -->|"Update run status / artifacts"| PG
    Worker -->|"Internal HTTP + Service Token + Deadline"| Py["Python FastAPI (services/research)"]
    API -.->|"Sync internal HTTP (health / quick validate)"| Py
    Py -->|"Read/Write chart PNG & run JSON"| Obj[("S3 Object Storage Emulator")]
    API -->|"Signed URL / artifact metadata"| Obj
    Worker -->|"Phase 1: MOCK/PAPER adapter only"| Mock["Mock Broker Adapter"]
```

### A. `React -> Node.js -> PostgreSQL`
- **Protocol:** REST/JSON over HTTP locally (`http://localhost:4000/v1/...`; TLS via ALB/CloudFront in AWS). Vite dev proxy or CORS restricted to `WEB_ORIGIN`.
- **Auth & Tenant Derivation:** Browser authenticates with Node API (OIDC-compatible flow or dev local auth in M1). Node API derives `tenant_id`, `user_id`, and `roles` strictly from the verified server session/token — **never** trusts `tenant_id` from request body or query params.
- **Standard Headers:**
  - `X-Correlation-Id` (UUID — propagated from client or generated at ingress, echoed in response and logs)
  - `Idempotency-Key` (required on mutating OMS/approval/order/workflow-run endpoints)
  - `Authorization` or `HttpOnly; SameSite=Lax; Secure` cookie (with CSRF protection when cookie-based).
- **Optimistic Concurrency & Safety:** Trade intent approvals require `expected_version`, `confirm: true`, and `idempotency_key` inside a DB transaction that checks ownership, tenant, MFA freshness, plan expiry, price freshness, and risk limits.
- **Standard Error Envelope (Blueprint Section 07):**
  ```json
  {
    "code": "STALE_MARKET_DATA",
    "message": "Quote is older than allowed threshold",
    "correlation_id": "uuid",
    "retryable": false,
    "details": {}
  }
  ```
- **Contract-First Generation:** `packages/contracts/openapi/api.openapi.yaml` (OpenAPI 3.1) generates TypeScript types/client for `apps/web` and validates API responses in contract tests.
- **DB Access Pattern:**
  1. Acquire pooled connection inside `withTenantTransaction(tenantId, async (client) => { ... })`.
  2. `BEGIN` → `SET LOCAL app.tenant_id = $tenantId` → execute domain writes + `governance.audit_events` + `governance.outbox_events` → `COMMIT` (or `ROLLBACK`).
  3. BullMQ jobs / order submissions are dispatched **only after DB commit** via transactional outbox relay.

### B. `Node.js -> Python FastAPI`
- **Design Pattern (Important BullMQ Nuance):** BullMQ is natively a Node.js library. Rather than having Python consume BullMQ's internal Redis Lua/stream format directly (which risks protocol drift and lost retry semantics), **Node.js `worker` consumes BullMQ jobs and invokes `services/research` over internal HTTP**. This keeps one clean job lifecycle owner, centralized rate limiting/dead-lettering, and strict DB write ownership inside Node.js.
- **Boundary Rules:**
  - `services/research` is **not exposed publicly** (internal Docker network only in Compose; private subnet in AWS).
  - `services/research` has **no write credentials** for `orders`, `risk`, `accounting`, or `identity` schemas.
  - All requests carry `X-Internal-Service-Token` (constant-time verified, loaded from env), `X-Correlation-Id`, and `X-Tenant-Id` (for logging/quotas/scoping).
- **Sync vs Async:**
  - **Synchronous HTTP (short timeout, e.g., 2–5 s):** `/internal/health/*`, indicator calculation preview, Strategy DSL / prompt output schema checks.
  - **Asynchronous via BullMQ → Worker → HTTP (longer bounded timeout, per-node deadline):** screening runs, backtests, chart packet generation, AI workflow DAG nodes.
- **Resilience:** Explicit `AbortController` timeouts, bounded retries **only** for idempotent/read-only research steps (never blind retries on mutations or ambiguous costs), circuit breaker per provider/endpoint, strict Pydantic/JSON Schema validation of every Python response before Node persists it.
- **Artifacts:** Large payloads (chart PNGs, full backtest trade logs, raw LLM trace JSON) are written to Object Storage (S3 emulator) and referenced by URI + SHA-256 hash in PostgreSQL.

### C. Core Initial API Endpoints (Blueprint Section 07)
| Domain | Endpoints (M1–M3 staged) |
|---|---|
| Health | `GET /health/live`, `GET /health/ready` (API + Research); `GET /internal/v1/health/ready` (Research internal) |
| Prompts & Workflows | `POST /v1/prompts`, `POST /v1/prompts/{id}/versions`, `POST /v1/workflows/{id}/runs`, `GET /v1/runs/{id}` |
| Screening & Market | `GET /v1/instruments`, `POST /v1/screenings`, `GET /v1/screenings/{id}/candidates` |
| Planning & Execution | `POST /v1/trade-plans`, `POST /v1/trade-intents`, `POST /v1/trade-intents/{id}/approve`, `POST /v1/orders/{id}/cancel`, `GET /v1/orders/{id}/events` |
| Portfolio & Audit | `GET /v1/portfolio`, `GET /v1/audits/quarters/{quarter}` |

### D. Initial Health-Check Contract
- **`GET /health/live` (Process liveness):** Returns `200 OK` `{ "status": "ok", "service": "api", "version": "...", "uptime_s": 123 }` with zero external dependency checks (fast, never cascades).
- **`GET /health/ready` (Dependency readiness):** Returns `200 OK` if all required deps pass, `503 Service Unavailable` otherwise, including per-dependency status (`up`/`down`), latency in ms, and **no secrets/connection strings**:
  - `apps/api`: checks PostgreSQL (`SELECT 1`), Redis (`PING`), Object Storage bucket reachability, and `services/research` `/health/ready` (reported as `degraded` or separate flag so a research outage does **not** take down core order/portfolio visibility — honoring Section 04!).
  - `services/research`: checks Python runtime health, optional Object Storage reachability, and configured AI provider mode (`mock`).
  - `worker`: writes periodic heartbeat key to Redis checked by `apps/api` or Docker healthcheck.

---

## 6. Docker Setup Plan

### Docker Compose Services (`infra/docker/compose.yaml`)
Aligned with Blueprint Section 13:

| Service | Image / Build | Internal Port | Host Port (Local Only) | Purpose & Notes |
|---|---|---|---|---|
| `postgres` | `postgres:16-alpine` (or `17-alpine`) | 5432 | `127.0.0.1:5432` | Source of truth; named volume; init role script; `pg_isready` healthcheck |
| `redis` | `redis:7-alpine` | 6379 | `127.0.0.1:6379` | BullMQ queues & cache (`appendonly yes`); `redis-cli ping` healthcheck |
| `object-storage` | S3-compatible emulator (e.g., MinIO pinned image or SeaweedFS — confirm) | 9000 / 9001 | `127.0.0.1:9000`, `127.0.0.1:9001` | Local S3 bucket for chart PNGs, run artifacts, quarterly audit exports |
| `research` | Build `services/research/Dockerfile` | 8000 | **Internal only** (optional `127.0.0.1:8000` debug profile) | FastAPI screening/indicators/backtest/AI agents |
| `api` | Build `apps/api/Dockerfile` | 4000 | `127.0.0.1:4000` | Node/Express modular monolith; waits on healthy `postgres`, `redis`, `object-storage` |
| `worker` | Build `apps/api/Dockerfile` (`worker` cmd) | — | None | BullMQ consumer + outbox relay + mock broker polling |
| `web` | Build `apps/web/Dockerfile` | 5173 (dev) / 8080 (prod) | `127.0.0.1:5173` | React/Vite UI (or run natively on Windows for faster HMR) |

- **Networking:** Single internal bridge network (`trading_internal`); host bindings restricted to `127.0.0.1` so local dev services are not exposed on LAN.
- **Profiles:** Add a `dev` profile for bind-mounted hot-reload and optional `tools` profile (e.g., migration one-shot runner).
- **Windows-Specific Notes:**
  - `docker` CLI is **currently missing** on this machine — installing Docker Desktop (with WSL2 backend) is a prerequisite before running the Compose stack.
  - Keep `.gitattributes` enforcing LF endings so container entrypoint scripts don't fail with `\r\n` errors.
  - For Node/Python bind mounts on Windows, avoid mounting host `node_modules` or `.venv` into Linux containers (use anonymous volumes or keep files inside WSL2 filesystem for best I/O speed).

### Environment Variables Catalog (`.env.example` — placeholders only, NO real secrets)
| Group | Variables |
|---|---|
| Core / Mode | `NODE_ENV=development`, `APP_ENV=local`, `LOG_LEVEL=debug`, `DEFAULT_TIMEZONE=UTC`, `DISPLAY_TIMEZONE=Asia/Kolkata` |
| Safety Feature Flags | `ALLOW_PUBLIC_SIGNUP=false`, `ALLOW_LIVE_ORDERS=false`, `ALLOW_LIVE_MARKET_DATA=false`, `BROKER_MODE=mock`, `MARKET_DATA_MODE=historical_synthetic`, `AI_PROVIDER_MODE=mock`, `SEED_SYNTHETIC_DATA=true` |
| Web / API | `WEB_PORT=5173`, `WEB_ORIGIN=http://localhost:5173`, `API_PORT=4000`, `API_BASE_URL=http://localhost:4000`, `VITE_API_BASE_URL=http://localhost:4000` |
| PostgreSQL | `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `DATABASE_URL_MIGRATOR` (`app_migrator`), `DATABASE_URL_APP` (`app_runtime`), `DB_POOL_MIN=2`, `DB_POOL_MAX=10`, `DB_STATEMENT_TIMEOUT_MS=10000` |
| Redis / BullMQ | `REDIS_URL`, `REDIS_PASSWORD`, `QUEUE_PREFIX=atp`, `WORKER_CONCURRENCY=4` |
| Python Research | `RESEARCH_PORT=8000`, `RESEARCH_SERVICE_URL=http://research:8000`, `RESEARCH_TIMEOUT_MS=30000`, `INTERNAL_SERVICE_TOKEN` (generated locally, min 32 bytes) |
| Object Storage | `S3_ENDPOINT=http://object-storage:9000`, `S3_REGION=ap-south-1`, `S3_BUCKET=atp-local-artifacts`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_FORCE_PATH_STYLE=true` |
| Auth / Sessions | `SESSION_SECRET`, `JWT_ISSUER`, `JWT_AUDIENCE`, `MFA_FRESHNESS_SECONDS=300`, `SEED_OWNER_EMAIL`, `SEED_OWNER_PASSWORD` (dev seed only, required when seeding) |
| AI Guardrails (Q3) | `AI_DEFAULT_MODEL=mock-model-v1`, `AI_MAX_TOKENS_PER_RUN=8000`, `AI_MONTHLY_BUDGET_USD=0`, `AI_MAX_RETRIES=2` |
| Broker / Risk (Mock) | `RISK_MAX_NOTIONAL_INR`, `RISK_MAX_DAILY_LOSS_INR`, `RISK_MAX_POSITION_PCT`, `QUOTE_STALENESS_MAX_SECONDS=300` |

> All placeholder secrets validated at startup via Zod / Pydantic; apps **fail fast** if missing, or if `ALLOW_LIVE_ORDERS=true` without approved live adapter configuration.

---

## 7. Development Execution Sequence

| Phase | Goal | Exit Gate |
|---|---|---|
| **M0 Closeout** *(Current)* | Approve this plan, resolve blocking open decisions (Section 9), verify Docker Desktop + Git init | Architecture review signoff |
| **M0 Scaffold** *(Next, after approval)* | Create monorepo skeleton, contracts, Compose stack, DB init/roles/migrations, health endpoints, CI template, baseline tests | All services start cleanly; `/health/ready` green; baseline tests pass |
| **M1 Foundation** | Tenancy, auth/MFA, owner account (signup disabled), instruments (synthetic), watchlists, dashboard shell, prompt CRUD/immutable versioning | Cross-tenant negative tests pass; demo walkthrough |
| **M2 Research** | Historical data ingestion (CSV/synthetic first), deterministic indicators, screening, Strategy DSL v1, BullMQ → FastAPI DAG runner, chart packets, multi-model adapter (`mock` first) | Reproducible E2E research run with no fabricated prices |
| **M3 Paper Trading & Audit** | Next-bar backtesting, `MOCK`/`PAPER` broker, trade planner, journal, double-entry ledger, P&L, quarterly audit close | Reconciliation passes against seeded reference statements |
| **M4 Broker Sandbox & OMS** *(gated)* | Live broker adapter behind interface, full OMS state machine, pre-trade risk, MFA approval, kill switch, failure drills | Broker sandbox + incident drills + legal/risk signoffs |
| **M5 Commercial SaaS** *(gated)* | Multi-user signup, billing, licensed data redistribution, AWS Terraform HA, pen-test, SEBI/DPDP legal clearance | Go-live gate checklist complete |

---

## 8. Testing and Verification Plan

### Initial Automated Tests (M0 Scaffold Milestone)
| Layer | Test Cases | Tooling |
|---|---|---|
| API Unit | Env config validation (rejects missing secrets / unsafe live flags), error envelope formatting, decimal helper precision (no float rounding drift), correlation ID propagation | Vitest |
| API Integration | `GET /health/live` returns `200`; `GET /health/ready` returns `200` when deps healthy and `503` when DB down; research-down marks research degraded without breaking core readiness | Vitest + Supertest |
| DB / RLS Smoke | Migrations apply cleanly via `app_migrator`; `app_runtime` cannot execute DDL or `UPDATE`/`DELETE` append-only tables; RLS blocks cross-tenant `SELECT` when `app.tenant_id` differs or is unset | Integration test against Postgres |
| Python Unit | FastAPI `/health/live` & `/health/ready`; internal token auth rejects missing/wrong token (`401`); Pydantic rejects invalid request schemas (`422`) | pytest + httpx |
| Cross-Service Contract | Node client payload validates against `packages/contracts` OpenAPI/JSON Schema; FastAPI error shape matches standard error envelope | Contract test (Ajv / jsonschema / OpenAPI) |
| Web Smoke | App shell renders synthetic-data banner; health status indicator handles `200` and error state cleanly | Vitest + RTL |
| Queue Smoke | Enqueue no-op ping job to BullMQ → `worker` consumes → calls `services/research` `/internal/v1/health/ready` → records completion | Integration test against Redis |

### Ongoing Test Pyramid (M1–M4, per Blueprint Section 14)
- **Property-based:** Ledger double-entry balance (`debits == credits`), order idempotency under duplicate keys/retries.
- **Negative security:** Cross-tenant read/write/export/cache/job isolation; prompt-injection & SSRF guardrails on agent tools; secret redaction in logs.
- **Failure drills:** Broker timeout → `UNKNOWN_RECONCILE`, stale quote halt, AI outage isolation, duplicate/out-of-order webhooks.
- **E2E (`tests/e2e`):** Register/login → save prompt → run screening → inspect candidate → create plan → approve → risk check → paper order → fill → ledger → quarter audit.
- **CI Pipeline:** `lint -> typecheck -> unit -> contract -> integration -> security scan (SAST/dependency) -> build image`.

---

## 9. Risks and Unresolved Questions

### Architectural & Technical Risks
| Risk | Severity | Mitigation |
|---|---|---|
| **Docker missing on Windows dev machine** | High (blocks M0 run) | Install Docker Desktop (WSL2 backend) or agree on interim native Postgres/Redis setup. |
| **BullMQ cross-language mismatch** | Medium | Use Node.js `worker` as sole BullMQ consumer calling FastAPI over internal HTTP (avoids fragile Python BullMQ ports). |
| **Floating-point leakage in JS/JSON/Python** | High | Transmit money/price/qty as decimal **strings** in JSON APIs (`"1234.50"`), store as PostgreSQL `NUMERIC`, compute via `decimal.js` / Python `Decimal`. |
| **RLS bypass via pooled connections or mis-scoped queries** | High | Always use `SET LOCAL app.tenant_id` inside transaction wrapper; `FORCE ROW LEVEL SECURITY`; run API as non-superuser `app_runtime`; enforce negative cross-tenant tests in CI. |
| **Research/AI failure impacting OMS availability** | Medium | Keep `services/research` isolated; treat research readiness separately from core OMS readiness; fail-safe defaults. |
| **Over-engineering / premature complexity** | Medium | Keep monolith + 1 Python service; defer `packages/ui` extraction, Terraform apply, live broker SDKs, Kafka, and K8s until triggers are met. |
| **Object-storage emulator image/licensing drift** | Low–Med | Verify chosen MinIO tag or SeaweedFS/LocalStack S3 licensing and availability before pinning Compose image. |
| **Regulatory exposure (SEBI RA/IA, retail algo rules, NSE data licenses)** | High (commercial) | Strictly personal/synthetic in M0–M3; no live feeds/brokers or public SaaS without qualified legal/compliance signoff (Section 20). |
| **Windows path / CRLF / bind-mount performance** | Low–Med | Add `.gitattributes` (`eol=lf`), bind only source dirs (not `node_modules`/`.venv`), prefer WSL2-hosted repo if I/O is slow. |

### Missing Technical & Business Decisions (Need Your Input — Not Assumed)
**Blocking before M0 Scaffold / M1:**
1. **Package manager:** `npm` workspaces (already installed) vs `pnpm` (requires install)?
2. **Docker Desktop:** Can you install Docker Desktop on this Windows machine, or should M0 scaffold support both Compose and native local Postgres/Redis?
3. **Git initialization:** Should I initialize a local Git repository (`git init`) when implementation begins?
4. **Authentication strategy for M1 (personal-first):** Local username/password + TOTP MFA in Postgres (simple local dev, swap later) vs local OIDC container (e.g., Keycloak/Authentik)?
5. **DB migration tool:** Plain SQL via `node-pg-migrate`, `dbmate`, or `golang-migrate`?
6. **Object storage emulator:** MinIO vs SeaweedFS vs skipping object storage in M0/M1 (adding in M2)?
7. **Frontend styling library:** Tailwind CSS vs CSS Modules / component library (e.g., shadcn/ui)?
8. **PostgreSQL schema check:** Confirm mapping of `accounting.ledger_entries.account_id` (is it `orders.broker_accounts.id` or a separate chart-of-accounts table?), `watchlists` table placement, and UUID v4 vs UUIDv7.
9. **Web/API contract naming:** Confirm exact prefixes (`/v1/...` public, `/internal/v1/...` internal research) and error envelope fields.
10. **Synthetic seed data style:** Purely fictitious symbols (e.g., `SYNTH_BANK`, `SYNTH_IT`) so no data can ever be confused with real NSE prices, or NSE symbols tagged `SYNTHETIC_SEED`?

**Deferred (confirm before M2–M4, per Blueprint Section 21):**
- Licensed historical/live market-data vendor & corporate-action source (M2)
- AI provider contracts, allowed model IDs & monthly budget caps (M2)
- Lot cost-basis method (e.g., FIFO vs weighted avg), Indian statutory charge model (STT, stamp duty, GST, brokerage), fiscal-quarter definition (Apr–Mar India FY vs Jan–Dec) (M3)
- Initial broker priority (Zerodha / Upstox / Angel One), risk policy thresholds (notional, daily loss, concentration), incident owner, RTO/RPO SLA targets (M4)
- Legal classification review (SEBI RA/IA, retail algo framework, NSE non-display license, India DPDP) (before commercial launch)

---

## 10. Exact Files to Create During Implementation (M0 Scaffold — Pending Approval)

> **None of these exist yet.** Once you approve this plan and answer the blocking questions above, implementation will create only the M0 scaffold files below:

**Root & Git/Editor Hygiene (5 files):**
- `.gitignore`
- `.editorconfig`
- `.gitattributes`
- `.env.example`
- `package.json`
- `README.md`

**Docs & ADRs (8 files):**
- `docs/adr/ADR-001-hybrid-stack.md` through `docs/adr/ADR-007-local-first-cloud-ready.md`
- `docs/adr/ADR-008-bullmq-node-worker-http-dispatch.md` (capturing the BullMQ-to-FastAPI dispatch pattern)

**Shared Contracts (`packages/contracts`, 6 files):**
- `packages/contracts/package.json`
- `packages/contracts/openapi/api.openapi.yaml`
- `packages/contracts/openapi/research.openapi.yaml`
- `packages/contracts/schemas/error-envelope.schema.json`
- `packages/contracts/schemas/prompt-output.schema.json`
- `packages/contracts/schemas/strategy-dsl-v1.schema.json`

**Docker & Infra (`infra/`, 6 files):**
- `infra/docker/compose.yaml`
- `infra/docker/.env.example`
- `infra/docker/postgres/init/01-roles-and-extensions.sql`
- `infra/terraform/README.md` (placeholder only; no cloud provisioning)
- `.github/workflows/ci.yml`

**Backend API & Worker (`apps/api`, ~18 files):**
- `apps/api/package.json`, `tsconfig.json`, `Dockerfile`, `vitest.config.ts`
- `apps/api/src/config/env.ts`
- `apps/api/src/shared/{errors.ts,logger.ts,decimal.ts,correlation.ts,db.ts}`
- `apps/api/src/infrastructure/{postgres.ts,redis.ts,researchClient.ts}`
- `apps/api/src/modules/health/{health.routes.ts,health.controller.ts,health.service.ts}`
- `apps/api/src/app.ts`, `src/server.ts`, `src/worker/index.ts`
- `apps/api/db/migrations/0001_initial_schemas.sql`, `0002_core_tables_stub.sql` *(or full M0 baseline schema — confirm)*
- `apps/api/db/seeds/dev_synthetic.sql`
- `apps/api/tests/unit/env.test.ts`, `decimal.test.ts`
- `apps/api/tests/integration/health.test.ts`, `rls.test.ts`

**Python Research Service (`services/research`, ~10 files):**
- `services/research/pyproject.toml`, `Dockerfile`
- `services/research/app/__init__.py`, `main.py`
- `services/research/app/core/{config.py,auth.py,errors.py,logging.py}`
- `services/research/app/api/{health.py}`
- `services/research/app/domain/{screening,indicators,backtest}/__init__.py`
- `services/research/app/{agents,tools,providers,jobs}/__init__.py`
- `services/research/tests/test_health.py`, `test_auth.py`

**Frontend Web (`apps/web`, ~10 files):**
- `apps/web/package.json`, `tsconfig.json`, `vite.config.ts`, `index.html`, `Dockerfile`
- `apps/web/src/main.tsx`, `src/App.tsx`, `src/api/client.ts`
- `apps/web/src/components/SyntheticDataBanner.tsx`, `src/features/dashboard/SystemStatusPage.tsx`
- `apps/web/src/test/App.test.tsx`

---

### Next Step
Please confirm:
1. Approval of the overall M0 architecture, folder structure, and Node-worker-to-FastAPI dispatch design.
2. Your choices for the blocking M0/M1 questions in Section 9 (items 1–10 — especially `npm` vs `pnpm`, Docker Desktop availability, M1 auth strategy, migration tool, and synthetic ticker naming).

Once approved, I will proceed strictly with the approved M0 scaffold file list and verify every check without installing unauthorized tools, configuring live brokers, or committing code.