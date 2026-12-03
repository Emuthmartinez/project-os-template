---
name: hq-pre-pr-check
description: Runs a fast local pre-flight check of the current git diff against docs/hq/ invariants and the deterministic schema gate before opening a pull request. Use right before creating or updating a PR so violations are caught locally instead of failing CI.
license: MIT
---

# HQ Pre-PR Local Check

## Procedure
1. Run `git diff main...HEAD` (or against the repo's default branch).
2. Read `docs/hq/00-manifest.yaml`, `docs/hq/architecture.md`, `docs/hq/product.md`, `docs/hq/data-model.md` *(if applicable)*, and `docs/hq/monetization.md` *(if enabled)*.
3. Check the diff against every CI rule:
   - **Deterministic Schema Gate:** Any `CREATE TABLE`, `CREATE ROLE`, `CREATE FUNCTION` in ordered migrations, or `_v2`/`_v3` SQL RPC? If yes, either refactor out or run `hq-schema-review` to prepare the human `schema-approved` brief.
   - **Financial & Bulk Safety:** Any autonomous LLM/MCP financial or bulk write? Missing idempotency key or retry test?
   - **Multi-Tenant Purity:** Any hardcoded customer IDs, tenant names, or single-client rules?
   - **Scope & Surface:** Any unauthorized edits to `FREEZE` modules or duplicated Web vs. MCP/Mobile business logic?
   - **Monetization *(if enabled)*:** Any paid/Growth/Scale feature missing a server-side entitlement check + test?
   - **Verification & Digital Twin Hygiene:** Exercise changed behavior through a headless vertical slice where relevant. For external HTTP dependencies, prefer stateful local twins backed by recorded sandbox contracts. Record the exact test command, environment, results, and unverified boundaries as a repeatable PR Proof Receipt.
4. Fix any findings before opening the PR, and include a 3-line **HQ Guard Self-Check** summary in the PR description.
