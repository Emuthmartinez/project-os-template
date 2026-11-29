# Project HQ Bootstrap Interview (Routed)

> **Instructions for the AI Agent:**
> If `docs/hq/00-manifest.yaml` or any file in `docs/hq/` still contains `[placeholder]` brackets, **STOP—do NOT write application code.**
> Run this routed interview with the founder/maintainer first.
>
> **Interview Rules:**
> 1. Ask **one phase at a time** (3–5 crisp questions per phase). Never dump all questions at once.
> 2. **Follow the routing branches strictly.** Skip phases or branches that do not match the Phase 0 routing flags.
> 3. **Push back on vague answers.** Challenge "everyone" (demand a concrete wedge), "unlimited" (demand a value metric or abuse cap), "we'll just use JSON" (enforce typed zones), and "the AI will handle it" (demand deterministic boundaries).
> 4. Propose concrete defaults when the user is undecided, and record explicit assumptions.
> 5. When finished, generate `docs/hq/*` and update `AGENTS.md`, present a concise summary for approval, and delete `BOOTSTRAP.md` once the HQ PR merges.

---

### Phase 0 — Classification & Routing Gate (ALWAYS RUN)
Ask these 5 questions first to populate `00-manifest.yaml`:
1. **Identity & License:** What is the project name, URL/repo, owner/entity, and license?
2. **Project Mode:** Is this `commercial`, `open-core`, `open-source`, or `internal`?
3. **Market Class:** Which best describes how value flows?
   - `B2B` (businesses buy for their own teams/operations)
   - `B2C` (individual consumers sign up and use directly)
   - `B2B2C` (you sell to businesses/partners who serve end consumers or workers through your platform)
   - `Marketplace` (two-sided supply + demand matching, bookings, or transactions)
   - `DevTool-API` (developers/engineers integrate via SDK, CLI, or API)
   - `Physical-Digital` (software tied to hardware, IoT, inventory, or field operations)
   - `N/A` (pure library, internal utility, or research)
4. **Persistence Profile:** Will this use a multi-tenant relational DB (`relational-multi-tenant`), single-user/consumer DB (`relational-single-user`), analytics/event store (`event-analytics`), or no database (`stateless-none`)?
5. **Risk Flags:** Which of these apply? `touches_money`, `regulated_data`, `autonomous_ai_agents`, `physical_world`, `multi_org_hierarchy`.

*(Lock `00-manifest.yaml` before proceeding to Phase 1.)*

---

### Phase 1 — Strategy, Audience & Market-Specific Routing (ALWAYS RUN)
**Core questions (all projects):**
1. What are the **top 1–3 concrete, expensive problems** this solves?
2. What **anti-positioning labels** must we never use (categories that anchor us to low value or wrong expectations)?
3. What are the **2 milestones** for this cycle/quarter?

**Conditional Branch — Ask ONLY the matching `market_class` block:**
- **If `B2B`:**
  - Who is the economic buyer vs. the daily user (ICP 1), and what duct-taped workflow are we replacing?
  - Is there a distribution multiplier (ICP 2 — agencies, brokers, consultants, resellers)?
  - Do we have a design partner? Confirm the **Rule of 3** (no bespoke core features unless 3+ target buyers would pay for them) and required legal terms (IP ownership, case study rights, warm intros).
- **If `B2C`:**
  - What is the **core habit/retention loop** (trigger → action → reward → return) and the **acquisition wedge** (viral, SEO, content, paid, app store)?
  - What is our **cost-to-serve ceiling per free MAU** so free users never bankrupt infrastructure?
  - What platform/distribution constraints apply (iOS/Android App Store 15–30% fee, web-first checkout, privacy tracking rules)?
- **If `B2B2C`:**
  - Name all three actors: **Platform (us) → Partner/Business → End User/Consumer/Worker**.
  - Who owns the **end-user relationship and data**, and can one end user belong to multiple partners without cross-tenant leakage?
  - Which side is the **data moat** (e.g., end-user mobile app) vs. the **revenue engine** (e.g., partner web console)?
- **If `Marketplace`:**
  - Who is **Supply** and who is **Demand**? Which side is harder to acquire (the constrained side), and how do we solve cold-start liquidity?
  - How do we prevent **disintermediation / platform leakage** (users taking repeat transactions off-platform)?
  - What trust, safety, dispute, and quality-verification mechanics are required at launch?
- **If `DevTool-API`:**
  - What is the **5-minute "Aha!" path** (install → first successful call/deploy)?
  - What is our **backward-compatibility / deprecation SLA** (SemVer, API versioning policy)?
  - Is adoption bottom-up (individual devs) expanding to top-down (enterprise security/SSO/audit)?
- **If `Physical-Digital`:**
  - What physical-world ground truth must be captured (GPS, photos, scans, sensor telemetry), and how do we handle **offline-first sync**?
  - What physical asset or inventory lifecycle states must be tracked (e.g., shipped → active → at_risk → returned)?
- **If `open-source` or `internal`:**
  - Who is the primary contributor/consumer persona, and what is our **scope defense rule** (what PRs/feature requests will we politely reject to keep core lean)?

---

### Phase 2 — Product Modules & Surface Discipline (ALWAYS RUN)
1. List the **3–6 core modules** and assign each one status: `ELEVATE` (core value/lock-in), `MONETIZE` *(commercial/open-core only)*, `PRODUCTIZE` (growth/adoption), `TIME-BOX` (bounded partner/launch deliverable), or `FREEZE` (no new features or tables).
2. What is the **Standalone Core rule** (must work 100% standalone without external AI, plugins, or partner-specific hacks)?
3. **If `autonomous_ai_agents = true`:** Confirm where deterministic one-click UI is required vs. open-ended chat (default: prefer deterministic actions; gate MCP/external connectors as premium or opt-in; never build separate agent-only business logic).

---

### Phase 3 — Architecture, Logic Boundary & Safety Invariants (ALWAYS RUN)
1. Define the **2–3 system layers** (e.g., Capture/Client → Core Domain/State Machine → Integrations/Extensions).
2. **DB vs. App Logic Split:** Confirm our default boundary:
   - Database owns: schema invariants (`CHECK`, `UNIQUE`, composite FKs, immutability), tenant/role authorization (coarse module-level RLS), and atomic transactions.
   - App Domain (`packages/domain`) owns: workflows, policy evaluation, schema/JSON validation (Zod), and backward-compatible client adapters (never `_v2`/`_v3` SQL RPCs for UI payload changes).
3. **Conditional Safety Branches (ask all that match `risk_flags`):**
   - **If `touches_money = true`:**
     - What is Phase 1 (e.g., direct accounting/billing sync) vs. Phase 2 (e.g., embedded payouts/fintech)?
     - Confirm: **zero autonomous LLM financial writes**, strict **idempotency keys + retry tests**, and **no floating customer funds from operating accounts**.
   - **If `regulated_data = true`:**
     - Which compliance regimes apply (GDPR/CCPA erasure, HIPAA, PCI, SOC2)?
     - Confirm that privacy/erasure catalogs and access policies are **generated in CI from declarative annotations**, never hand-written as per-table migrations.
   - **If `physical_world = true`:**
     - Confirm offline operation-ID journaling and reconciliation rules (provider/device state is evidence; server state is truth).
4. List **Phase 1 integrations (build now)** vs. **Phase 2 integrations (explicitly deferred)**.

---

### Phase 4 — Data Model & Schema Discipline (SKIP ONLY IF `persistence_profile = stateless-none`)
1. What are the **3–6 core backbone entities** that anchor the domain?
2. What is the **immutable tenancy boundary**?
   - `B2B`: `workspace_id` or `org_id`
   - `B2C`: `user_id`
   - `B2B2C`: `partner_id` / `brand_id` with `memberships(partner_id, user_id)` so one end user can span partners without privilege bleed
   - `Marketplace`: separate `buyer_account_id` and `seller_account_id` linked via `orders`/`bookings`
   - **If `multi_org_hierarchy = true`:** Confirm placing `organizations` **above** the tenant root via join tables (`organization_tenants`, `organization_memberships`) rather than adding `organization_id` to every child table.
3. **Lock the "Never Generic" Zones:** Confirm which tables must remain strictly typed (never EAV, never polymorphic FKs, never unvalidated `jsonb`):
   - Money/accounting (**split obligations `money_lines` from external `settlements`/`payout_batches`**)
   - Ground-truth evidence & legal consent (append-only)
   - Sorting, filtering, metering, and billing fields
   - Any record mutated by AI agents
4. **Lock Approved Primitives vs. Banned Patterns:**
   - Approved: 6–8 typed per-module config tables, one shared `command_receipts`/`command_audit`/`command_outbox` envelope, one `scope_kind` enum, coarse module-level DB roles (6–12 max).
   - Banned: mega EAV settings tables, polymorphic workflow/approval FKs, blanket `_revisions` tables on CRUD entities, build-ahead empty tables.
5. **Schema Delivery & CI Gate:** Confirm separating ordered DDL migrations (`migrations/`) from repeatable routines (`routines/`), and requiring human `schema-approved` label on `CREATE TABLE`, `CREATE ROLE`, or `_v2`/`_v3` RPCs.

---

### Phase 5 — Monetization & Economics (RUN ONLY IF `monetization_enabled = true`)
1. What is the **natural value metric** (seats, active units, API calls, GMV/take rate, locations, workspaces)?
2. **Conditional Branch by `market_class`:**
   - **If `B2B` / `B2B2C` / `DevTool-API`:** Define tiers (Starter / Growth / Scale or Free / Pro / Enterprise), usage overages, and which lock-in features are strictly server-gated to paid tiers.
   - **If `B2C`:** Define Free vs. Paid conversion trigger, subscription/IAP pricing, trial/paywall rules, and unit-economics guardrails (LTV vs. CAC, AI/API token budget per user).
   - **If `Marketplace`:** Define take rate (buyer fee vs. seller fee), payout timing/settlement hold (eliminating chargeback/NSF risk), and net vs. gross revenue recognition (ASC 606 agent model).
   - **If `open-core`:** Draw the **Free Forever (OSS) vs. Paid (Commercial/Cloud)** line explicitly so agents never accidentally paywall OSS core or open-source paid features.
3. Confirm hard margin invariants (server-side entitlement checks, never absorb unbilled pass-through costs or float payroll/escrow).

---

### Phase 6 — Agent Autonomy, Verification & Release Hygiene (ALWAYS RUN)
1. What is the designated **test environment/tenant** where agents verify changes end-to-end (never production)?
2. Confirm the **human circuit breakers** (live production data writes, money movement, `CREATE TABLE`/`CREATE ROLE`, migration failures/rollbacks, 2x CI failure, changes to `docs/hq/*` or license/pricing).
3. If parallel agents are used, confirm the **single-writer release lock** so merges and promotes cannot overlap.
