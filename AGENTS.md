# Agent Operating Instructions

## 1. Boot Sequence
Read `docs/hq/00-manifest.yaml`. If configured, read the parent HQ front door and operating contract, then the child front door. For placeholders, use **`hq-bootstrap`** (greenfield) or **`hq-adopt`** (existing code). Read `docs/hq/` in order: `strategy.md`, `product.md`, `architecture.md`, `data-model.md` *(unless `stateless-none`)*, `monetization.md` *(if `monetization_enabled`)*. Stop and flag `docs/hq/*` invariant conflicts before writing code.

## 2. Execution Discipline
Work only within acceptance criteria; no frozen work or build-ahead. Workflows go in domain code or repeatable SQL routines, never in ordered DDL migrations; no `_v2`/`_v3` SQL RPCs for client-payload changes, per-feature DB roles, or hand-written compliance/erasure migrations. Test changed behavior through a headless vertical slice with real domain/DB boundaries and contract-checked stateful HTTP twins for external providers. Unit-test pure invariants. Financial, sync, or workflow changes need retry/idempotency, isolation where applicable, and a repeatable PR Proof Receipt. Use `.agents/skills/`: `hq-schema-review` before DDL, `hq-pre-pr-check` before PRs, `hq-backlog-sweep` when triaging. Verify only on the designated test tenant; one branch and one PR per issue; serialize releases through the release lock.

## 3. Board-Mode Protocol
- Check `governance.founder_altitude` in `docs/hq/00-manifest.yaml` (`board-level` default vs. `hands-on-cto`).
- **Two-Way Doors:** Reversible work except live customer data, money, core schema lock-in, pricing, legal/license terms, or public API contracts. Do not ask the founder. Use the simplest HQ-compliant option, log two lines in `docs/hq/decision-log.md`, and list PR assumptions.
- **Defaults:** One simple choice; protect safety, margin, and isolation; do not ask about internal craft.
- **Technical tradeoffs:** Resolve against HQ with a reviewer if configured.
- **One-Way Doors (Mandatory 4-Line Board Memo when `founder_altitude: board-level`):** Escalate in four lines:
  1. **The call (plain English):** Business, user, or money tradeoff.
  2. **Why it's a One-Way Door:** What becomes expensive or risky to undo.
  3. **Recommendation (Option A) vs. Option B:** One concrete sentence each.
  4. **Action needed:** Single-word reply (`Approve A`, `Go B`, or `Pause`).


Record durable state first. Load `convey-decision-door`, `convey-status-pulse`, `convey-incident-coe`, `convey-proposal-narrative`, or `convey-external-draft` before the matching message. For shared leases, heartbeats and portfolio routing, see [Operating Model](docs/operating-model.md).

## 4. Circuit Breakers
Escalate on unapproved DDL/versioned SQL RPCs (human `schema-approved`), live data or money writes, failed migration/rollback, two CI/review failures, or changes to license, pricing or HQ policy (except appending reversible decisions).
