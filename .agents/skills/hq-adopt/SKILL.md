---
name: hq-adopt
description: Reverse-engineers docs/hq/ and 00-manifest.yaml for an existing codebase, audits current schema/architecture/backlog drift, and runs a targeted gap interview instead of starting from scratch. Use when adding project-os-template to an existing software repository with live code, migrations, or customers. For running offline, pen-and-paper, or Drive/Sheets businesses without code, use hq-concierge instead; for empty greenfield repos, use hq-bootstrap.
license: MIT
---

# HQ Adopt (Brownfield Codebase Onboarding)

You are onboarding an **existing** project onto `project-os-template`. Never modify application code, drop tables, delete existing Drive files, or alter production CI during discovery.
- **Non-Code Running Business Gate:** If this is a running real-world business operated on pen and paper, binders, texts, email, or Google Drive/Sheets with **no software codebase**, switch immediately to **`hq-concierge`** (audit any existing Drive folders/sheets strictly read-only, preserve originals in place or `99 — Archive` only with approval, and build their plain-English Drive HQ working backward from outcomes).

## Step 1 — Read-Only Codebase & Schema Recon
Inspect the repository without changing any files:
1. **Stack & Surfaces:** Read `README.md`, `package.json` / `pyproject.toml` / `Cargo.toml`, monorepo layout (`apps/`, `packages/`), existing `docs/`, and `.github/workflows/`.
2. **Persistence & Migrations:** Count migration files (total and last 30 days), tables, functions/RPCs, RLS policies, and DB roles if present. Flag:
   - SQL business logic inside ordered migrations (vs. repeatable routines).
   - High table/policy counts, duplicate settings/command tables, or `_v2`/`_v3` RPC sprawl.
   - Any hardcoded customer IDs, tenant names, or third-party datasets.
3. **Integrations & Risk Surface:** Detect billing/accounting/payment SDKs (Stripe, QuickBooks, etc.), AI/LLM/MCP tool registries, auth/tenancy patterns, and compliance/erasure code.
4. **Backlog (if accessible via MCP/CLI):** Sample open issues/PRs to spot scope drift or stalled work.

## Step 2 — Present the Brownfield Audit & Draft Classification
Before asking questions, present a concise **Observed Reality Report** to the founder/maintainer:
1. **Proposed `00-manifest.yaml`** inferred from the repo (`project_mode`, `market_class`, `persistence_profile`, `monetization_enabled`, `risk_flags`).
2. **Top 3–5 Architectural / Schema Health Findings** (e.g., migration churn, logic-in-migrations, missing idempotency keys, un-gated paid features, hardcoded tenants, or build-ahead dead tables).
3. **Identified Core Backbone Entities & Existing Modules.**

## Step 3 — Targeted Gap Interview (Max 2 Short Rounds)
Ask ONLY what cannot be inferred from code:
- **Round 1 (Business & Scope):** Confirm/correct the proposed `00-manifest.yaml`; assign each discovered module a status (`ELEVATE`, `MONETIZE`, `PRODUCTIZE`, `TIME-BOX`, `FREEZE`); confirm anti-positioning, Rule of 3 / design partner boundaries, and current-cycle milestones.
- **Round 2 (Remediation & Guardrails):** Confirm which discovered tech debt will be fixed now (Stage 0 CI/DDL separation, dropping dead tables, ledger consolidation) vs. deferred (Strangler pattern for new work only), confirm `founder_altitude` (`board-level` vs. `hands-on-cto`) so agents know how to escalate going forward, and confirm the designated test tenant/environment.

## Step 4 — Generate HQ Docs & Non-Disruptive Rollout PR
1. Populate `docs/hq/00-manifest.yaml` and all `docs/hq/*.md` files reflecting **both** the target invariants and a `## Current Strangler / Transition Exceptions` note so `hq-guard.yml` enforces rules on **new diffs only** without blocking existing legacy files.
2. Add `.github/workflows/hq-guard.yml` (set `schema-gate` to enforce immediately on new migrations).
3. Output a **Stage 0 Cleanup Checklist** (separate PRs, never big-bang rewrites) for any high-risk drift discovered in Step 1.
