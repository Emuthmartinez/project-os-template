---
name: hq-backlog-sweep
description: Audits open GitHub Issues or Linear tickets against docs/hq/rubric.md, product.md, architecture.md, and monetization.md, assigning each ticket a verdict (KEEP, RE-SCOPE, FREEZE, or CANCEL). Use when triaging a backlog, planning a cycle/sprint, or checking for scope drift.
license: MIT
---

# HQ Backlog Sweep

## Procedure
1. Read `docs/hq/00-manifest.yaml`, `docs/hq/product.md`, `docs/hq/architecture.md`, `docs/hq/data-model.md`, `docs/hq/rubric.md`, and `docs/hq/monetization.md` *(if enabled)*.
2. Fetch all open issues (`Backlog`, `Todo`, `In Progress`, `In Review`). Never assume an `In Progress` ticket should continue.
3. Evaluate every issue against `rubric.md` and assign exactly one verdict:
   - **KEEP (P0/P1):** Directly advances an `ELEVATE`, `MONETIZE`, or `PRODUCTIZE` module and satisfies all invariants.
   - **RE-SCOPE:** Valuable goal, but violates a rule (e.g., hardcodes one partner, proposes a new table where a primitive fits, missing server-side tier gate, or duplicates backend logic for MCP/mobile). State the exact scope edit required.
   - **FREEZE (Icebox):** Touches a `FREEZE` module, unrequested chrome, or premature Phase 2 work.
   - **CANCEL:** Violates a hard invariant (autonomous LLM financial write, fails Rule of 3 with no general value).
4. Output a Markdown summary table grouped by verdict, explicitly highlighting any **currently `In Progress` tickets that must be paused or stopped immediately**.
5. Do NOT mutate issue trackers automatically unless the user explicitly approves the triage list.
