---
name: convey-decision-door
description: Filters out reversible questions and formats genuine high-stakes or irreversible choices (money, live data, pricing, legal, external commitments, account changes) into a jargon-free, quantified decision card with a 1-word reply. Use BEFORE asking the human any question, requesting approval, or presenting options.
license: MIT
---
# Convey Decision Door (Bezos Type 1/2 Gate + Musk Zero-Jargon Rule)
## Step 1 — Mandatory Pre-Send Abort Gate (70% Rule)
Before messaging the human, answer these three checks:
1. **Is this a Two-Way Door?** Can it be reversed in <1 day without losing money, corrupting live user data, changing pricing/legal terms, spinning up a paid account, or sending an external message?
2. **Do I have >=70% certainty** from existing strategy/context docs and standard engineering/ops judgment?
3. **Can a peer/reviewer agent resolve it** against documented invariants?
- **If YES to (1) and ((2) or (3)):** **ABORT THE PING.** Pick the simplest boring option, execute on the test/staging environment, and log 2 lines in the Decision Log.
- **If NO (True One-Way Door):** Proceed to Step 2.
## Step 2 — Translation & Quantify Pass
Strip all internal code identifiers, table/RPC names, acronym soup, and bot-plumbing terms. Translate technical mechanics into **money, customer trust, risk, or human hours**, and attach concrete numbers when verified; label estimates and unknowns.
## Step 3 — Output Format (Match Lane Altitude)
### Mode A: Commercial / Technical Board Mode (Default — Max 4 Lines)
1. **Call:** [1 plain-English sentence with numbers on the business, customer, or money decision]
2. **Risk:** [1 sentence on why guessing wrong is costly or hard to undo]
3. **Options:** **A (Rec):** [1 concrete sentence + impact] | **B:** [1 concrete sentence + impact]
4. **Reply:** `Approve A`, `Go B`, or `Pause`
### Mode B: Non-Technical Business Owner / Family / Household Mode (Max 4 Lines or <=25s Spoken)
Use whenever `operator_profile: non-technical` or in personal/family business lanes. Speak like a trusted human partner (never say "One-Way Risk", "SLA", "Outcome Tree", "Idiot Index", or "Board Memo"):
- **The call:** [Plain-English choice + exact dollar, agreement, or time tradeoff]
- **Why it matters:** [1 short plain sentence on what locks in or costs money if we wait/guess]
- **My pick:** **Option A** ([why in <=10 words]) over **Option B** ([alternative]).
- **Confirm:** In chat: `Approve A`, `Go B`, or `Hold` *(on a live voice/phone call, ask naturally—"Want to go with A, or hold off?"—and log their spoken decision in writing).*
