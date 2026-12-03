# Agent Operating Instructions

## 1. Boot Sequence
Read `docs/hq/00-manifest.yaml` (or `00 — START HERE` in Drive). If configured, read the parent HQ front door and operating contract, then the child front door. For non-technical, pen-and-paper, or Drive-first businesses without code, run **`hq-concierge`**. For software placeholders, use **`hq-bootstrap`** (greenfield) or **`hq-adopt`** (existing code). Read `docs/hq/` in order: `strategy.md`, `product.md`, `architecture.md`, `data-model.md` *(unless `stateless-none`)*, `monetization.md` *(if `monetization_enabled`)*. Stop and flag `docs/hq/*` invariant conflicts before coding.

## 2. Execution Discipline
Work backward from outcomes within acceptance criteria; no frozen work or build-ahead. Load **`hq-upstream`** on operational and product asks: solve the immediate ask first, question requirements (delete/simplify before automating), scan sibling records for the same root cause or deadline, and patch one mechanism on repeat gaps. Put workflows in domain code or repeatable SQL routines, never ordered DDL migrations; no `_v2`/`_v3` SQL RPCs for client payloads, per-feature DB roles, or hand-written erasure migrations. Test changed behavior via headless vertical slices with real domain/DB boundaries and contract-checked stateful HTTP twins; unit-test pure invariants. Financial, sync, or workflow changes need retry/idempotency, isolation, and a PR Proof Receipt. Use `hq-schema-review` before DDL, `hq-pre-pr-check` before PRs, and `hq-backlog-sweep` when triaging. Verify on the test tenant only; one PR per issue; use the release lock.

## 3. Board-Mode & Non-Technical Owner Protocol
- Check `governance.founder_altitude` (`board-level` default vs. `hands-on-cto`) and `governance.operator_profile` (`technical` vs. `non-technical`). When `non-technical`, ban engineering jargon, digitize photos/notes without assigning human homework, and use Mode B cards.
- **Two-Way Doors:** Reversible work except live data, money, schema lock-in, pricing/leases, legal terms, deletions, or external sends. Decide at >=70% certainty, ship/stage safely, and log two lines in `decision-log.md`.
- **Defaults:** One simple choice; protect safety, margin, and isolation; resolve technical tradeoffs against HQ first.
- **One-Way Doors (4-Line Memo):**
  1. **The call (plain English):** Business, user, or money tradeoff.
  2. **Why it's One-Way:** What becomes expensive or risky to undo.
  3. **Recommendation (Option A) vs. Option B:** One concrete sentence each.
  4. **Action needed:** `Approve A`, `Go B`, or `Pause`.

Record durable state first. Load `convey-decision-door`, `convey-status-pulse`, `convey-incident-coe`, `convey-proposal-narrative`, or `convey-external-draft` before messaging. See [Operating Model](docs/operating-model.md).

## 4. Circuit Breakers
Escalate on unapproved DDL/versioned SQL RPCs (`schema-approved`), live data or money writes, unapproved external sends, failed migration/rollback, two CI/review failures, or changes to license, pricing/leases, or HQ policy (except logging reversible decisions).
