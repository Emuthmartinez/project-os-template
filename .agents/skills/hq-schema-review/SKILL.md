---
name: hq-schema-review
description: Reviews proposed database schema changes, migrations, RLS policies, or RPCs against docs/hq/data-model.md before opening a PR. Use whenever a task requires adding or modifying database tables, columns, roles, policies, or SQL functions.
license: MIT
---

# HQ Schema & Migration Review

## Procedure
1. Read `docs/hq/data-model.md` and `docs/hq/architecture.md`. If `persistence_profile: stateless-none`, stop (no DB).
2. Inspect the proposed SQL changes and answer these 6 gates:
   - **Gate 1 (Necessity):** Can an existing entity, per-module typed config table, or existing ledger absorb this without `CREATE TABLE`?
   - **Gate 2 (DDL vs. Logic):** Are SQL functions, views, triggers, or grants mistakenly placed in ordered `migrations/` instead of repeatable `routines/`?
   - **Gate 3 (Never-Generic Zones):** Does any money, accounting, evidence, legal consent, sort/filter/billing, or agent-mutated field use EAV, polymorphic FKs, or unvalidated `jsonb`? If yes, reject and make strictly typed.
   - **Gate 4 (Money Split):** If touching money, are obligations (`money_lines`) cleanly separated from external `settlements`/`payout_batches`, append-only with integer minor units and idempotency constraints?
   - **Gate 5 (Security & Erasure Hygiene):** Are we reusing coarse per-module DB roles (no per-feature role sprawl) and declarative privacy/erasure annotations (no hand-written erasure catalog migrations)?
   - **Gate 6 (Client Compatibility):** Are we avoiding `_v2`/`_v3` SQL RPCs by adapting payloads in the API layer?
3. If the change legitimately requires `CREATE TABLE`, `CREATE ROLE`, or a breaking DDL change, draft a concise **Schema Approval Brief** (Problem, Why Existing Primitives Don't Fit, Rollback Plan, Impact on Live Tenants) for the PR description so a human can apply the `schema-approved` label.
