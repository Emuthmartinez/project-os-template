# Agent Operating Instructions

## 1. Mandatory Boot Sequence
Before planning or writing code:
1. Check if `BOOTSTRAP.md` exists or if `docs/hq/00-manifest.yaml` has `[placeholder]` values. If yes, **run the routed interview in `BOOTSTRAP.md` and do NOT write application code.**
2. Read in order:
   - `docs/hq/00-manifest.yaml`
   - `docs/hq/strategy.md`
   - `docs/hq/product.md`
   - `docs/hq/architecture.md`
   - `docs/hq/data-model.md` *(if persistence != stateless-none)*
   - `docs/hq/monetization.md` *(if `monetization_enabled: true`)*
   - The target issue, comments, and `blocked-by` relations.
3. If the issue conflicts with any invariant in `docs/hq/*`, stop and flag it before coding.

## 2. Per-Issue Execution Loop
- **Scope:** Implement only the issue's acceptance criteria. Never build ahead or create empty tables for future phases.
- **Schema & Logic Discipline:** Put business logic in `packages/domain` or repeatable SQL routines—never inside ordered DDL migrations. Never add `_v2`/`_v3` SQL RPCs for client payload changes, and never create per-feature DB roles or hand-written compliance/erasure migrations.
- **Tests:** Test changed behavior. Financial, external-sync, or bulk-write PRs MUST include an idempotency retry test and an authorization/entitlement test.
- **Review & Merge:** One branch and one PR per issue. Serialize merges/deploys through the repo's release lock—never overlap a promote and a merge.
- **Verification:** Verify end-to-end on the designated test environment/tenant only. Never touch live production user data.

## 3. Escalation & Circuit Breakers (Stop and Ask Human)
Stop immediately and escalate if you hit any of:
- Any PR containing `CREATE TABLE`, `CREATE ROLE`, or a `_v2`/`_v3` SQL RPC (requires human `schema-approved` label).
- Any write to live production user data or real money movement.
- A database migration failure or release rollback.
- The same PR failing CI or review twice.
- Any required change to license, pricing, `00-manifest.yaml`, or `docs/hq/*`.

## 4. Friction Capture
If you hit a repeatable tooling or rule gap during execution, fix it at the root and open a small PR updating `AGENTS.md` or `.github/workflows/hq-guard.yml` so future sessions do not repeat it.
