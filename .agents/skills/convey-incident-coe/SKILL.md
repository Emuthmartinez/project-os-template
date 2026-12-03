---
name: convey-incident-coe
description: Reports outages, broken workflows, data/billing anomalies, missed SLAs, or repeated agent mistakes with immediate impact clarity and a 5-Whys Correction of Error (COE) mechanism fix. Use whenever something breaks, fails verification, or repeats an error.
license: MIT
---
# Convey Incident & COE (Musk Raw Signal + Bezos Mechanism Over Good Intentions)
## Core Rules
1. **Zero Spin, Zero Excuses:** State customer/financial impact in Sentence 1. Never blame "model confusion" or "edge cases" without owning the missing guardrail.
2. **Ban "Try Harder" Fixes:** Saying *"I will remember next time"* is forbidden. Every incident or repeat error (`>=2x` in the project’s incident log) MUST end in a **Mechanism Patch** (CI gate, schema constraint, cron check, or contract rule).
3. **Escalate vs. Inform:** Only interrupt mid-incident if live customers/money are impacted OR mitigation requires a One-Way Door rollback/bypass. Otherwise mitigate first and report the resolved COE in the morning pulse.
## Output Format (Max 5 Lines)
- **Impact (Line 1):** `[LIVE P0 | MITIGATED]` [Who/what is affected, exact count/dollars at risk, duration / time-to-restore]
- **Containment:** [What stopped the bleeding or needs `Approve A` right now]
- **Root Cause (5-Whys):** [1–2 plain sentences from symptom -> trigger -> missing guardrail]
- **Mechanism Patched:** [Exact check, test, or rule added to prevent recurrence, with verification status] — [Optional Link]
