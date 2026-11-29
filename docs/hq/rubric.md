<!-- AGENT_PROMPT: Apply this rubric during every backlog sweep and before starting any ticket. Assign exactly one verdict: KEEP (P0/P1), RE-SCOPE, FREEZE (Icebox), or CANCEL. -->

# Backlog Audit & Triage Rubric

| Signal / Category | Verdict | Enforcement Rule |
| :--- | :--- | :--- |
| Touches a `FREEZE` module in `product.md` | **FREEZE / CANCEL** | Reject unless tied to an explicit, bounded `TIME-BOX` milestone. |
| Bespoke single-user/partner rule (fails Rule of 3) | **RE-SCOPE / CANCEL** | Make configurable/extensible or handle outside core codebase. |
| Proposes a new table where an existing primitive fits | **RE-SCOPE** | Extend an existing entity, per-module config table, or ledger before adding DDL. |
| Autonomous LLM/agent financial or destructive write | **CANCEL / RE-SCOPE** | Block immediately; require deterministic UI + human click + idempotency key. |
| Duplicate backend path (MCP-only / mobile-only logic) | **RE-SCOPE** | Consolidate into one canonical `packages/domain` service. |
| Unrequested chrome / premature optimization | **FREEZE** | Defer until current-cycle P0 milestones ship. |
| Missing server-side tier gate *(when `monetization_enabled: true`)* | **RE-SCOPE** | Add entitlement check and test to acceptance criteria before starting. |
