<!-- AGENT_PROMPT: Before changing system boundaries or adding an integration, ask: (1) Does this violate the DB vs. App logic split? (2) Does it introduce a duplicate backend path for web vs. mobile/MCP/API? (3) If it touches money or bulk writes, where are the idempotency key and human confirmation step? -->

# Technical & Integration Architecture

## 1. System Layers
1. **Layer 1 — Capture / Client / Edge:** [Mobile app, Web UI, CLI, SDK, or device layer capturing ground truth]
2. **Layer 2 — Core Domain & State Machine:** [Authoritative business logic, verification, approvals, idempotent writes]
3. **Layer 3 — Integrations / Extensions / MCP:** [External APIs, webhooks, plugins, or sandboxed interactive UI views reusing Layer 2]

## 2. Business Logic Boundary
- **Database Layer Owns:**
  1. Schema integrity (`CHECK`, `UNIQUE`, composite tenant FKs, immutability triggers on ledgers/evidence).
  2. Tenant and role authorization (RLS using coarse **per-module** DB roles—6–12 max—never per-feature role explosion).
  3. Atomic multi-record state transitions (e.g., ledger entry + command receipt + outbox in one transaction).
- **Application Domain Layer (`packages/domain`) Owns:**
  1. Workflow orchestration, policy evaluation, pricing/threshold logic, and reporting aggregations.
  2. Payload and `jsonb` schema validation (e.g., Zod at the domain boundary).
  3. **Client Backward Compatibility:** Never create `_v2`/`_v3` SQL RPCs just because a mobile/web client changed payload shape. Adapt request/response shapes at the API edge and call one canonical domain function underneath.

## 3. Hard Architectural Invariants (CI Enforced)
1. **No Autonomous High-Risk Writes:** LLMs, MCP tools, and background agents must NEVER autonomously execute accounting writes, payouts, billing mutations, or destructive bulk writes. Require an explicit human confirmation click hitting an idempotent backend endpoint.
2. **Idempotency Required:** Every financial, external-sync, or bulk-write endpoint must enforce an idempotency key and include an automated retry test.
3. **Multi-Tenant / Consumer Purity:** Zero hardcoded customer IDs, tenant names, single-client rules, or third-party benchmark datasets in application code.
4. **Single Backend Path:** Web, Mobile, API, CLI, and MCP call the exact same domain service; zero duplicated business logic.
5. **No Raw CRUD Exposure:** External agent/plugin interfaces expose high-level domain actions, never raw table writes.
6. **Provider State Is Evidence; System State Is Truth:** External webhooks, device offline queues, and third-party APIs are reconciled into authoritative domain state—never blindly trusted.

## 4. Active Integrations
- **Phase 1 (Build Now):** [Direct API scope, entities, auth/token hygiene, sync cadence]
- **Phase 2 (Explicitly Deferred):** [Deferred until Phase 1 milestone is live]
