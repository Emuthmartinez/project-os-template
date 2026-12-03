---
name: hq-bootstrap
description: Runs a routed, phase-by-phase founder interview to populate docs/hq/ and 00-manifest.yaml for a brand-new software project or business. Use when docs/hq/00-manifest.yaml contains placeholder values in a greenfield repository with no existing application code. For non-technical or pen-and-paper / Drive-and-Sheets businesses without a codebase, use hq-concierge instead; for existing codebases, use hq-adopt.
license: MIT
---

# HQ Bootstrap (Greenfield Routed Interview)

Do NOT write application code or migrations until `docs/hq/*` is populated and approved by the user.
- **Routing Gate:** If the owners are non-technical, manage operations on pen/paper/spreadsheets, or want a Google Drive + Sheets Business OS without writing software yet, **stop and switch immediately to `hq-concierge`**.

## Interview Rules
1. Ask **one phase at a time** (3–5 crisp questions per phase). Never dump all phases in one message. Start from desired customer/founder outcomes and work backward before discussing stack choices.
2. Follow the conditional routing branches strictly—skip irrelevant market or monetization blocks.
3. Push back on vague answers: challenge "everyone" (demand a wedge), "unlimited" (demand a value metric or abuse cap), "just use JSON" (enforce typed zones), and "the AI will handle it" (demand deterministic boundaries).
4. Propose concrete defaults when the user is undecided and record assumptions explicitly.
5. If `founder_altitude: board-level` or `operator_profile: non-technical`, translate every technical question in Phases 3–4 into plain-English business/risk tradeoffs with a recommended default so the founder never has to decipher engineering jargon.

## Phase 0 — Classification & Routing Gate (Always Run)
Ask these 6 questions to populate `docs/hq/00-manifest.yaml`:
1. **Identity & License:** Project name, URL/repo, owner/entity, and license (`Proprietary`, `MIT`, `Apache-2.0`, `AGPL-3.0`, `BSL`).
2. **Project Mode:** `commercial`, `open-core`, `open-source`, or `internal`.
3. **Market Class:** `B2B`, `B2C`, `B2B2C`, `Marketplace`, `DevTool-API`, `Physical-Digital`, or `N/A`.
4. **Persistence Profile:** `relational-multi-tenant`, `relational-single-user`, `event-analytics`, or `stateless-none`.
5. **Risk Flags:** Which apply? `touches_money`, `regulated_data`, `autonomous_ai_agents`, `physical_world`, `multi_org_hierarchy`.
6. **Founder Altitude:** Should agents operate in `board-level` mode (default: agents handle Two-Way Doors autonomously and only escalate One-Way Doors as 4-line plain-English Board Memos) or `hands-on-cto` mode (technical tradeoffs discussed directly)?

## Phase 1 — Strategy & Market-Specific Routing (Always Run)
Ask: (a) Top 1–3 concrete problems solved, (b) Anti-positioning labels to avoid, (c) 2 milestones for this cycle.
Then ask ONLY the matching `market_class` branch:
- **B2B:** Economic buyer vs. daily user (ICP 1); distribution multiplier (ICP 2); design partner Rule of 3 + legal terms (IP, case study, warm intros).
- **B2C:** Core habit/retention loop + acquisition wedge; max infra/AI cost per free MAU; App Store / web checkout constraints.
- **B2B2C:** Name Platform → Partner → End User; who owns end-user data and can one end user span multiple partners safely; which side is Data Moat vs. Revenue Engine.
- **Marketplace:** Supply vs. Demand; constrained side + cold-start liquidity wedge; anti-leakage/disintermediation mechanic; trust/dispute rules.
- **DevTool-API:** 5-minute "Aha!" path; SemVer/deprecation SLA; bottom-up dev → top-down enterprise expansion path.
- **Physical-Digital:** Ground-truth capture (GPS, photos, scans, sensors) + offline-first sync; physical asset/inventory lifecycle states.
- **Open-Source / Internal:** Primary contributor/consumer persona; scope defense rule (what PRs/features we reject to keep core lean).

## Phase 2 — Product Modules & Surface Discipline (Always Run)
1. List 3–6 core modules and assign each: `ELEVATE`, `MONETIZE` *(commercial/open-core only)*, `PRODUCTIZE`, `TIME-BOX`, or `FREEZE`.
2. Confirm the Standalone Core rule (works 100% standalone without external AI or bespoke partner setup) and Zero Build-Ahead rule.
3. If `autonomous_ai_agents: true`: confirm deterministic one-click UI vs. chat and single backend path for MCP/agent tools.

## Phase 3 — Architecture, Logic Boundary & Safety (Always Run)
1. Define the 2–3 system layers (Capture/Client → Core Domain → Integrations/Extensions).
2. Confirm DB vs. App logic split: DB owns integrity, coarse module-level RLS, and atomic transactions; `packages/domain` owns workflows, Zod validation, and client backward-compatibility adapters (no `_v2`/`_v3` SQL RPCs).
3. Conditional safety branches:
   - `touches_money`: Phase 1 vs. Phase 2; zero autonomous LLM financial writes; idempotency keys + retry tests; never float customer funds.
   - `regulated_data`: Applicable regimes (GDPR/CCPA/HIPAA/PCI/SOC2); CI-generated privacy/erasure catalogs instead of hand-written migrations.
   - `physical_world`: Offline operation-ID journaling; provider/device state is evidence, server state is truth.
4. Phase 1 integrations (build now) vs. Phase 2 integrations (explicitly deferred).

## Phase 4 — Data Model & Schema Discipline (Skip if `stateless-none`)
1. 3–6 core backbone entities and immutable tenancy root (`workspace_id`, `user_id`, `partner_id`, or `buyer`/`seller`). If `multi_org_hierarchy: true`, place `organizations` *above* the tenant root via join tables.
2. Lock "Never Generic" zones: Money/accounting (**split `money_lines` obligations from `settlements`/`payout_batches`**), ground-truth evidence, legal consent, sort/filter/billing columns, and agent-mutated records.
3. Lock approved primitives (4–8 typed per-module config tables, one `command_receipts`/`audit`/`outbox` envelope, one `scope_kind` enum, coarse module DB roles) vs. banned patterns (mega EAV settings, polymorphic workflow/money FKs, blanket `_revisions` tables, build-ahead empty tables).
4. Confirm ordered DDL migrations (`migrations/`) vs. repeatable routines (`routines/`) + `schema-approved` CI gate.

## Phase 5 — Monetization (Run ONLY if `monetization_enabled: true`)
1. Natural value metric (seats, active units, API calls, GMV %, workspaces).
2. Branch by `market_class`: B2B/B2B2C/DevTool tiers & server-gated lock-in; B2C paywall/IAP & unit economics; Marketplace take rate, settlement hold & ASC 606 agent revenue recognition; Open-Core Free Forever vs. Commercial line.
3. Hard margin invariants (server-side gating, no unbilled pass-through risk).

## Phase 6 — Agent Verification & Finalize
1. Designated test environment/tenant (never production) and single-writer release lock.
2. Write `docs/hq/00-manifest.yaml` and all `docs/hq/*.md` files (marking unused sections removed and `monetization.md` `disabled` if applicable).
3. Present a concise summary for human sign-off before opening the HQ setup PR.
