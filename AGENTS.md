# Agent Operating Instructions

## 1. Boot Sequence (Run Before Planning or Coding)
1. Inspect `docs/hq/00-manifest.yaml`:
   - If it still contains `[placeholder]` values AND the repo has no app code yet → invoke the **`hq-bootstrap`** skill and do NOT write app code.
   - If it contains `[placeholder]` values AND the repo already has existing code/schema → invoke the **`hq-adopt`** skill first.
2. Read the active HQ files in order:
   - `docs/hq/00-manifest.yaml`
   - `docs/hq/strategy.md`
   - `docs/hq/product.md`
   - `docs/hq/architecture.md`
   - `docs/hq/data-model.md` *(if `persistence_profile != stateless-none`)*
   - `docs/hq/monetization.md` *(if `monetization_enabled: true`)*
3. If the requested task conflicts with any invariant in `docs/hq/*`, stop and flag it before writing code.

## 2. Execution Discipline
- **Scope:** Implement only the target issue's acceptance criteria. Never build ahead or add tables/endpoints for frozen or unstarted phases.
- **Schema & Logic Split:** Business workflows live in application domain code or repeatable SQL routines—never inside ordered DDL migrations. Never add `_v2`/`_v3` SQL RPCs for client payload changes, per-feature DB roles, or hand-written compliance/erasure migrations.
- **Tests:** Test changed behavior. Financial, external-sync, or bulk-write PRs must include an idempotency retry test and an authorization/entitlement test.
- **Skills:** Use `.agents/skills/` procedures when relevant (`hq-schema-review` before DDL changes, `hq-pre-pr-check` before opening a PR, `hq-backlog-sweep` when triaging issues).
- **Verification & Merge:** Verify on the designated test environment/tenant only. One branch and one PR per issue; serialize releases through the repo's release lock.

## 3. Circuit Breakers (Stop and Ask Human)
Stop immediately and escalate if you hit any of:
- Any PR containing `CREATE TABLE`, `CREATE ROLE`, or a `_v2`/`_v3` SQL RPC (requires human `schema-approved` label).
- Any write to live production user data or real money movement.
- A database migration failure or release rollback.
- The same PR failing CI or review twice.
- Any change to license, pricing, `00-manifest.yaml`, or `docs/hq/*`.
