# Project OS operating model

Use this companion when a project needs a business HQ, shared agent work, or recurring operations. The repository, skills, and CI are still standalone. The structures below are templates, not a deployed scheduler, integrations, or a second tracker.

## Systems of record

| System | Owns |
| --- | --- |
| Private Business HQ (Drive or equivalent) | Strategy, positioning, pricing, contracts, customer records, decisions, and drafts prior to filing. |
| One issue tracker (such as Linear or GitHub Issues) | Tickets, priority, status, dependencies, proof, and PR links. |
| Git | Code, CI, portable skills, and an engineering-safe mirror under `docs/hq/`. |

Where configured, HQ wins business-context conflicts; fix the mirror by PR rather than editing both independently. Never export private HQ URLs, identities, customer records, account details, or secrets into a public repo. Privileged access and external outreach still need the appropriate approval.

For portfolios, configure the optional `parent_hq` block in the manifest of a private child repo (or keep sensitive routing outside Git). Read the parent front door and contract, then the child front door. Log cross-business decisions in the parent Decision Log and project decisions in the child. Assign each outcome one directly responsible owner; role pools back each other up without making responsibility ambiguous.

### Copy-ready HQ layout (unnumbered, human-first root + `Agent Context/`)

Use plain, unnumbered titles across Google Drive (agents navigate by file ID, search, and links — not alphabetical prefixes). Separate human-facing docs from machine-operational material by role without duplicating facts:

- **Root (human-first, crisp & visual):** `Start Here` (1–2 page visual overview + live links), outcome tree, and weekly scorecard where applicable.
- **Core folders (only create what applies):** `Strategy & Positioning/`, `Product & Architecture/`, `Monetization & Finance/` (if applicable), `Brand & GTM/`.
- **`Customers & Design Partners/`** where applicable: `Client Roster & Pipeline` sheet, reusable blank client folder, Active/Pipeline/Paused records. Per client keep an account brief, approved agreement, living feedback log, and case study/ROI record.
- **`Business Assets & Legal/`** and **`Archive/`** (historical snapshots, not working copies).
- **`Agent Context/`** (subfolder for machine-operational material): manifest, agent boot/routing rules, portable skills mirror (for Drive-only sessions), and bulky decision/audit logs so human folders stay uncluttered.
- Keep one living document per topic. Put countable state in sheets and narrative in docs. Log entries newest first; archive superseded snapshots instead of duplicating or deleting active records.

When needed, use one `Linear Ticket Queue (Staging -> Filed)` in `Product & Architecture/`. Stage approved drafts, check the tracker for duplicates, file them, and move the stub to Filed & Synced with the ID, URL, and date. Do not mirror the live status into Drive.

### Non-technical, voice-first & pen-and-paper operators (Drive-first mode)

Traditional and manual businesses in any industry (local services, trades, wholesale/retail, clinics, hospitality, agriculture, agencies, or asset management) do not need Git, Linear, SQL, or custom software to run this operating model:

1. **Work backward over natural voice or chat (`hq-concierge`):** On live phone/voice calls, ask one conversational question at a time without reading markdown or tables aloud. Start from the 2–3 peace-of-mind outcomes the owners want off their plate (clear cash in/out, zero missed collections or renewals, stress-free tax prep, and a home base either partner or family member can understand in two minutes), derive 3–5 weekly controllable inputs, and build only a crisp, unnumbered `Start Here` doc + one 4-tab `Master Business Tracker` sheet + a quiet `Agent Context/` subfolder.
2. **Adapt to physical habits first—optimize only when earned (Musk 5-Step rule):** Never push owners to abandon mailed checks, bank deposit runs, cash/checkbooks, paper work orders, or phone handoffs on Day 1. Wrap the tracker around how money and work physically move today (`Owed -> Received -> Deposited/Paid`) using quick post-errand voice recaps or phone photos of stubs/bills with zero typing homework. Propose optional efficiency upgrades only after current visibility is solid or a manual bottleneck hurts.
3. **Look upstream of every ask (`hq-upstream`):** Complete or stage the immediate ask first, then scan sibling accounts/records one level upstream for the same root cause (other overdue balances, `<60–90 day` agreement/license/insurance windows, reimbursable customer pass-through costs, quote-vs-invoice mismatches, missing vendor W-9/insurance before payout, or high repair-vs-replace Idiot Index).
4. **Plain-English safety firewall:** Keep machine-readable manifest state and agent rules inside `Agent Context/` so human docs stay completely jargon-free. Require explicit human confirmation (`convey-decision-door` Mode B and `convey-external-draft`, spoken or written) before sending any external message, changing prices/agreements, moving money, or deleting files.

## Actor-agnostic reliability

1. **Deterministic plumbing:** A normally scheduled process computes lease expiry, reads completion receipts, pulls raw metrics, and flags staleness. No LLM required.
2. **Role pools:** A directly responsible owner, player-coach, and swappable specialists (humans or agents) take scoped work from durable queues. Ownership is per outcome; execution capacity is replaceable.
3. **Founder or board:** Receive true one-way-door decisions, exceptions-only reviews, and urgent misses that the backup role cannot cover. Use the four-line decision skill.

### Claim, renew, finish, or yield

Check the shared claim bus first. Claim exact work only when unowned; hand off out-of-scope findings to the responsible role. A unique lease ID, or an unambiguous claim identity with owner and reference, is required to correlate updates. Example wire-text forms, to adapt to your claim bus:

```text
CLAIMED | [Topic] | Owner: [Actor] | Ref: [Stable ref]
HEARTBEAT | [Topic] | Owner: [Actor] | Ref: [Stable ref]
DONE | [Topic] | Owner: [Actor] | Ref: [Stable ref]
YIELDED | [Topic] | From: [Actor] | Reason: usage/quota | Next Step: [Concrete next step] | Ref: [Stable ref]
REASSIGNED | [Topic] | From: [Expired actor] -> @[Backup] | Reason: lease expired | Ref: [Stable ref]
```

Use a **2-hour urgent** and **24-hour standard** lease. Renew from the timestamp of the latest valid same-lease heartbeat, not the original claim. A stale or unrelated update must not keep a lease alive. DONE closes work; YIELDED can speed up reassignment but cannot be required for recovery. For engineering work, include a short checkpoint in the existing issue if possible. Restrict claims to minimum necessary, non-sensitive references.

The reclaimer returns expired work to the queue and transfers it to authorized backup capacity. Make transfer conditional and idempotent so overlapping reclaimer runs cannot assign twice. Before enabling live takeover, demonstrate a silent expiry after a prior heartbeat, a valid fresh heartbeat, a same-title unrelated update, a voluntary yield and a single backup pickup under concurrent observation.

### System Functions & Schedules

Maintain one living registry with these fields:

`Function ID | Function | Tier | Cadence | Maximum silence (SLA) | last_ok_at | Owning role | Current capacity | Backup capacity | Status | Output/system of record`

Suggested initial functions: lease reclaimer and its independent observer; client-channel monitor; production health and release checks; metrics pull; founder time check-in; weekly review; weekly pruning; monthly audit and contract-trigger sweep. Add only functions that have an owner and a real outcome.

Write an actual completion timestamp to `last_ok_at` after a successful scheduled run. A skipped, partial, or failed run is not OK. Compute alert eligibility from the last success and the function SLA, deduplicate alerts, and route to the backup before the founder unless the agreed critical escalation applies. An independent observer must detect if the primary watchdog itself misses its cadence; test this by simulating a missed sweep. Do not label a function operational based on a registry row or green CI alone.

## Outcome tree, scorecard, and capability registry

Describe outcomes without naming tools or people. In the weekly review, inspect controllable inputs and red variances, grade last week's fix against a baseline, name the single current constraint, choose one fix, and remove or simplify one thing. On repeated errors, trace the missing mechanism and patch a guard, check, or rule; verify the fix rather than relying on a reminder.

Use one private **Systems, Accounts & Capabilities Registry** with four tabs:

| Tab | Minimum fields |
| --- | --- |
| Capabilities & Accounts | Provider, composable capability, business scope, outcome/function ID, cost, access pointer, owning role, renewal/expiry. Store vault pointers only, never raw keys. |
| AI & Coding Capacity Pools | Lane, available actors/hosts, approved tenant/scope, push permission, failover order, readiness. |
| Processes & Runbooks | Repeatable function, owning role, schedule ID, one living runbook. |
| Access & Isolation Matrix | Actor role, allowed read/write scope, forbidden scopes, escalation boundary. Keep household/personal and company data isolated. |

Update the registry in the same step as provisioning or rotation. In weekly pruning, surface near-term expirations, stalled tickets and redundant work; in monthly audit, compare recurring cost and time against verified outcomes. Find who needs each requirement, delete before adding, simplify, then accelerate and automate. Compare finished cost/time against the raw floor before committing to the build.

## Verification receipt

Prefer an executable vertical slice through the public entry point, real domain logic, and real test DB/RLS where the project has one. Replace external HTTP integrations with stateful local twins tested against recorded sandbox contracts; keep those contracts fresh. Use narrow unit tests for pure domain invariants. For financial, synchronization and workflow changes, verify retries/idempotency and tenant isolation where relevant. In the PR, record the exact command, test scope, result, and what the evidence does not prove.
