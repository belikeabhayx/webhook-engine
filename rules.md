# Backend Mastery Rules & Roadmap

This document is the single source of truth for building deep, production-grade backend systems without cutting corners or letting AI write the core engineering work.

---

## 1. The 3-Repo Strategy (Strict Scope)

1. **Repo 1 — TypeScript (Build End-to-End First)**
   - **Project:** Standalone Multi-Tenant Webhook Delivery Platform.
   - **Covers:** #1 (Rate Limiter), #4 (Transactional Outbox), #5 (Postgres Job Queue), #6 (Zero-Downtime Migration), #7 (Distributed Tracing), #8 (Load Testing & Flamegraphs), #9 (Multi-Tenant Auth + RLS), #10 (Chaos Testing).
   - **Purpose:** Proves deep Node.js/TypeScript backend engineering beyond Next.js CRUD apps.

2. **Repo 2 — Go (Build From Scratch After Repo 1)**
   - **Project:** Separate standalone Go repo rebuilding the same backend platform (or a second multi-tenant domain) using idiomatic Go (`net/http`, `pgx`, `context.Context`, bounded worker pools, `pprof`, `go test -race`).
   - **Purpose:** True multi-threaded concurrency, explicit lifecycle/cancellation, and runtime comparison against Node.js.

3. **Repo 3 — Go Systems Deep Dive (Pick One)**
   - **Project:** Separate dependency-free repo implementing **either** #2 (LSM-Tree Key-Value Store) **or** #3 (Raft Consensus from Scratch).
   - **Purpose:** Storage engine or distributed consensus internals under crashes and partitions.

---

## 2. Non-Negotiable Technical Constraints

- **No Next.js and no frontend UI.** Use `curl`, automated integration tests, `k6`, Grafana, and Jaeger.
- **No ORMs.** No Prisma, Drizzle, TypeORM, or GORM. Write raw SQL via `pg` (TS) or `pgx` (Go) and plain `.sql` migration files.
- **No mocked DB/Redis in tests.** Integration, crash, and chaos tests must hit real Dockerized Postgres, Redis, Redpanda, and Toxiproxy.
- **Flat, boring, readable modules.** No premature enterprise abstractions (`AbstractBaseService`, factory wrappers, single-implementation interfaces).
- **Comments explain "why", never "what".** Only document non-obvious invariants (e.g., why `SET LOCAL` is required for `pg.Pool`, why `NOT VALID` avoids an `AccessExclusiveLock` scan).

---

## 3. The Mandatory 3-Step Learning Loop ("Break It Before You Fix It")

Never jump straight to the textbook solution. Every concept follows this loop:

1. **Build the naive version** and write a test or script that **breaks it on purpose**.
2. **Observe the actual failure** using real diagnostics (`pg_locks`, `pg_stat_activity`, duplicate deliveries, race counts, trace waterfalls, flamegraphs).
3. **Implement the real fix**, re-run the *exact same* failing test to prove it passes, and save the evidence in `/docs/experiments/`.

---

## 4. Phased Roadmap & Strict Exit Gates (Repo 1 & Repo 2)

Do not start a phase until the previous phase's exit gate passes.

### Phase 0 — Local Infra Skeleton
- **Build:** Minimal `docker-compose.yml` (start with **Postgres only**; add Redis in Phase 2, Redpanda in Phase 3, Jaeger/Prometheus/Toxiproxy in Phase 4).
- **Build:** Plain SQL migration runner, HTTP server (`Fastify` or `Hono` in TS; `net/http` in Go), DB connection pool, and graceful `SIGINT`/`SIGTERM` shutdown.
- **Exit Gate:** Server starts, runs migrations cleanly, responds to `/healthz`, and drains in-flight requests on shutdown.

### Phase 1 — Multi-Tenant Auth & Postgres RLS (#9)
- **Build:** Tenant signup/login, short-lived JWT access tokens, and opaque hashed refresh tokens stored in Postgres with **rotation and reuse detection** (replaying an already-rotated token revokes the entire token family).
- **Build:** Postgres Row-Level Security (RLS) policies on tenant-scoped tables using `SET LOCAL app.tenant_id = ...` inside explicit transactions (and a non-superuser app role so RLS is enforced).
- **Break First:**
  1. Run a query omitting `WHERE tenant_id = ...` before enabling RLS and observe Tenant A reading Tenant B's rows.
  2. Enable RLS using session-level `SET` (wrong) under concurrent pooled requests and observe tenant context bleeding across connections.
  3. Replay an already-rotated refresh token.
- **Exit Gate:** Automated integration tests prove 0 cross-tenant rows without `WHERE`, zero pool leakage under concurrency, and full token-family revocation on replay.

### Phase 2 — Distributed Rate Limiter & Postgres Job Queue (#1, #5)
- **Build (#1):** Per-tenant token bucket in Redis using an atomic **Lua script**. Document your fail-open vs. fail-closed policy when Redis is unavailable.
- **Build (#5):** Postgres `FOR UPDATE SKIP LOCKED` delivery queue with lease/visibility timeouts (`locked_until`), exponential backoff + jitter on `5xx`/timeouts, and a Dead-Letter Queue (DLQ) after max attempts.
- **Break First:**
  1. Build a naive `GET` → check → `INCR` rate limiter in app code, blast it with 1k–10k concurrent requests, and observe quota overshoot.
  2. Run multiple workers with plain `SELECT ... LIMIT 1` and observe duplicate deliveries.
  3. `kill -9` a worker mid-job without leases and observe the job stuck forever.
- **Exit Gate:** Exact quota enforcement under concurrency; `kill -9` worker recovery test passes after lease expiry; poisoned jobs land in DLQ after max retries.

### Phase 3 — Transactional Outbox (#4)
- **Build:** Write the domain event and an `outbox_events` row in the same Postgres transaction. Build a relay worker that publishes to Redpanda/Kafka and marks `published_at`.
- **Build:** An Analytics/Audit consumer that writes to its own table with an `idempotency_key` (`ON CONFLICT DO NOTHING`).
- **Break First:**
  1. Publish to Kafka directly after DB commit and crash between them to observe a lost event.
  2. With the outbox in place, crash the relay *after* Kafka publish and *before* updating `published_at` to observe duplicate delivery at the consumer.
- **Exit Gate:** Simulated relay crashes produce zero lost events and zero duplicate rows in the consumer table.

### Phase 4 — Distributed Tracing & Chaos Testing (#7, #10)
- **Build (#7):** Propagate W3C `traceparent` across API → Postgres job metadata → Delivery Worker → Mock Receiver, and API → Outbox → Kafka → Analytics Service.
- **Build (#10):** Route Worker → Receiver and API → Redis through **Toxiproxy**. Inject 3–5s latency, TCP resets, and bandwidth caps. Implement strict timeouts, per-target circuit breakers, and retry budgets.
- **Break First:**
  1. Deliberately plant an N+1 query, disable SQL query logs, and locate it strictly from the Jaeger trace waterfall.
  2. Hang one tenant's mock receiver for 30s without circuit breakers and watch healthy tenants' delivery latency degrade.
- **Exit Gate:** N+1 trace screenshot saved in `/docs/experiments/`; chaos test proves one hanging/failing customer endpoint does not degrade healthy tenants.

### Phase 5 — Load Testing, Flamegraphs & Zero-Downtime Migration (#8, #6)
- **Build (#8):** Write `k6` ramp tests to find the p99 latency knee. Capture CPU/heap flamegraphs (`clinic.js`/`0x` in TS; `pprof` in Go) and `pg_stat_statements` / `EXPLAIN (ANALYZE, BUFFERS)`. Fix the top 2 real bottlenecks.
- **Build (#6):** Seed 2M–5M rows into `deliveries`. Execute a column rename/split under live `k6` read/write traffic using **expand → dual-write → batched backfill → `NOT VALID` constraint → switch reads → contract**, enforcing `lock_timeout = '2s'` on every DDL statement.
- **Break First:**
  1. Push `k6` until p99 collapses and capture the unoptimized flamegraph.
  2. Run a naive `ALTER TABLE` under live `k6` load and observe `AccessExclusiveLock` blocking and request failures.
- **Exit Gate:** Before/after p50/p95/p99 numbers + hardware specs recorded; `k6` reports **0% failed requests** and flat p99 across the entire migration window.

---

## 5. Anti-AI-Slop & Evidence Standards

- **Commits:** Small, honest, incremental commits—including real bug-fix and performance commits explaining root cause in the commit message.
- **README:** Dry, factual, no emojis, no hype words ("blazingly fast", "enterprise-grade"). Include exact run commands, architecture trade-offs, and measured numbers with machine specs.
- **Required `/docs/experiments/` Artifacts:**
  - Before/after `EXPLAIN (ANALYZE, BUFFERS)` outputs
  - Flamegraph image(s)
  - Jaeger trace screenshot of the planted N+1
  - `k6` latency/throughput summaries (before, after, and during live migration)
  - Reproducible crash/chaos test outputs (`test:crash`, `test:chaos`)
- **Closed-IDE Check:** At the end of every phase, close the editor and write a 10-line summary from memory explaining what happens step-by-step during a crash or failure. Any gap in your explanation means you revisit that code before moving on.
