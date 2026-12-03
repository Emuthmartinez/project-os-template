<!-- AGENT_PROMPT: Before proposing ANY new table, column, or migration, ask: (1) Can an existing entity or per-module typed config table absorb this? (2) Does this touch a "Never Generic" zone (money, evidence, consent, sort/billing, agent-mutated)? (3) Is this DDL (ordered migration) or logic/policy (repeatable routine / TypeScript)? -->

# Data Model, Primitives & Schema Discipline

*(If `persistence_profile: stateless-none` in `00-manifest.yaml`, mark this file `N/A` and skip. If `persistence_profile: drive-sheets-hq` for a non-technical or Drive-first business, apply Sections 1–2 to one Master Google Sheet: keep 3–5 clean tabs instead of 50 monthly files, split **What's Owed** from **What's Paid**, log money rows append-only using reversal rows rather than overwriting history, and put critical dates/amounts in dedicated columns rather than free-text notes.)*

## 1. Core Backbone & Tenancy
- **Immutable Tenant Root:** `[tenant_id / user_id / partner_id]` (composite FKs carry tenant ID where multi-tenant).
- **Core Entities (3–6 max):**
  - `[Entity 1]` → `[Child 1a]`
  - `[Entity 2]` → `[Child 2a]`
  - `[Entity 3]`
- **Multi-Org / Agency / B2B2C Hierarchy *(if applicable)*:** Place `organizations` **above** the tenant root via join tables (`organization_tenants`, `organization_memberships`). Never retrofit `organization_id` onto every child table.

## 2. Strictly Typed ("Never Generic") Zones
Never use EAV tables, polymorphic `(target_kind, target_id)` foreign keys, or unvalidated `jsonb` for:
- **Money, Billing & Accounting:** Strictly typed, append-only ledger with integer minor units, explicit currency, strict `CHECK`s, nullable typed FKs, and reversing entries (never `UPDATE`). **Always split obligations** (`money_lines`: what is owed) **from settlements** (`payout_batches` / `settlement_allocations`: QBO bills, Stripe transfers, escrow releases).
- **Ground-Truth Evidence & Legal Consent:** GPS check-ins, photos, telemetry, clickwrap agreements, and consent digests stay typed and append-only.
- **Sorting, Filtering, Metering & Billing Fields:** Always typed columns on the entity.
- **Agent-Mutated Records:** Typed columns + SQL `CHECK` constraints catch AI agent hallucinations at write time.

## 3. Approved Shared Primitives vs. Banned Patterns
- **Approved Shared Shapes:**
  - **Config / Settings:** Small set of **typed per-module config tables** (e.g., 4–8 total) keyed by `(tenant_id, effective_from)`—not 50 single-purpose settings tables and not one mega key-value EAV table.
  - **Command / Audit / Outbox Envelope:** One shared `command_receipts` + `command_audit` + `command_outbox` family for writes (no per-feature `*_commands` tables).
  - **Scope & Access:** One standardized `scope_kind` enum; coarse per-module DB roles (6–12 max).
  - **External IDs:** One `external_links` table for simple 1:1 external ID mappings (keep complex sync cursors and accounting mappings typed).
- **Banned Patterns:**
  - Polymorphic FKs for workflow state, approvals, strikes, or financial records.
  - Blanket `_revisions` / `_history` tables or trigger-based row history on ordinary CRUD tables (`command_audit` covers ordinary changes).
  - Build-ahead empty tables for unstarted or frozen epics.

## 4. Schema Delivery & Health Guardrails (CI Enforced)
- **Ordered Migrations (`migrations/`):** DDL only (tables, columns, constraints, indexes, data backfills).
- **Repeatable Routines (`routines/` or `schemas/`):** SQL functions, views, triggers, and generated grants/RLS applied idempotently via `CREATE OR REPLACE` on every release and sealed in the release manifest.
- **Generated Compliance & Security Boilerplate:** Privacy/erasure catalogs and RLS grant manifests are generated in CI from declarative annotations—never hand-written per-table migrations.
- **Human Sign-Off Gate:** Any PR containing `CREATE TABLE`, `CREATE ROLE`, or a `_v2`/`_v3` SQL function requires the `schema-approved` label.
- **Target Health Metrics:**
  - DDL migrations per shipped capability: `< 0.5`
  - Empty-table ratio in production: `< 10%`
  - Max RLS policies on any core table: `< 15`
