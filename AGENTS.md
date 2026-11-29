# Agent Operating Instructions

## 1. Boot Sequence
If `docs/hq/00-manifest.yaml` still has `[placeholder]` values, run **`hq-bootstrap`** (no app code) if empty, or **`hq-adopt`** first if code/schema exists. Read `docs/hq/` in order: `00-manifest.yaml`, `strategy.md`, `product.md`, `architecture.md`, `data-model.md` *(unless `stateless-none`)*, `monetization.md` *(if `monetization_enabled`)*. Stop and flag `docs/hq/*` invariant conflicts before writing code.

## 2. Execution Discipline
Only the issue's acceptance criteria; no build-ahead or tables/endpoints for frozen/unstarted phases. Workflows go in domain code or repeatable SQL routines, never in ordered DDL migrations; no `_v2`/`_v3` SQL RPCs for client-payload changes, per-feature DB roles, or hand-written compliance/erasure migrations. Test changed behavior; financial, external-sync, or bulk-write PRs need idempotency-retry and authorization/entitlement tests. Use `.agents/skills/`: `hq-schema-review` before DDL, `hq-pre-pr-check` before PRs, `hq-backlog-sweep` when triaging. Verify only on the designated test tenant; one branch and one PR per issue; serialize releases through the release lock.

## 3. Board-Mode Protocol
- Check `governance.founder_altitude` in `docs/hq/00-manifest.yaml` (`board-level` default vs. `hands-on-cto`).
- **Two-Way Doors:** Reversible work except live customer data, money, core schema lock-in, pricing, legal/license terms, or public API contracts. Do not ask the founder. Pick the simplest boring option matching `docs/hq/`, ship on the test tenant, log a 2-line `docs/hq/decision-log.md` entry and "Assumptions Made" at the top of the PR.
- **Tie-Breaker Defaults:** Boring over clever; minimal UI, one sensible default over toggles/settings; protect margin, safety, and tenant isolation over speed; never ask about internal craft (naming, folder layout, helper structure, test style).
- **Escalation Ladder:** If a Reviewer/Advisor is configured, resolve purely technical tradeoffs against `architecture.md` and `data-model.md` before asking the founder.
- **One-Way Doors (Mandatory 4-Line Board Memo when `founder_altitude: board-level`):** Ban raw technical questions. Escalate only in this exact format:
  1. **The call (plain English):** Business, user, or money tradeoff (zero implementation jargon unless asked).
  2. **Why it's a One-Way Door:** What becomes expensive or risky to undo.
  3. **Recommendation (Option A) vs. Option B:** One concrete sentence each.
  4. **Action needed:** Single-word reply (`Approve A`, `Go B`, or `Pause`).
  *(If one sentence cannot say why it matters to the business, decide it as a Two-Way Door.)*

## 4. Circuit Breakers
Stop and escalate on `CREATE TABLE`, `CREATE ROLE`, or `_v2`/`_v3` SQL RPC PRs (need human `schema-approved` label); writes to live production user data or real money movement; database migration failure or release rollback; same PR failing CI or review twice. Changes to license, pricing, `00-manifest.yaml`, or `docs/hq/*` (except appending Two-Way Doors to `docs/hq/decision-log.md`).
