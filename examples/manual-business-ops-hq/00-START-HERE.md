# 00 — START HERE: [Business Name] Home Base

Welcome! Everything for your business lives in one calm place here, built around how you already like to work. You never need to build spreadsheets, stop using paper checks or mail, or learn tech terms—hop on a voice call with your assistant, dictate a quick update after a bank run, or snap a phone photo of a check stub, notebook page, agreement, or bill, and your assistant handles the filing for you.

## 1. Your 4 Outcomes We Protect Every Week
1. **Clear Money In & Out (Including Mail & Bank Runs):** Every payment owed, check received in the mail, bank deposit, and bill is tracked clearly (*What's Owed* -> *What's Received* -> *What's Deposited/Paid*).
2. **No Surprise Deadlines or Renewals:** Every customer agreement, rate/price review, license, insurance policy, and tax deadline surfaces **60–90 days early**.
3. **Smooth Open Work & Vendor Control:** Every active job, order, repair, or vendor quote has one clear owner, quote-vs-invoice check, and tax paperwork check (W-9 / insurance) before year-end 1099s.
4. **2-Minute Continuity & Tax Readiness:** Either partner (or a trusted family member / CPA) can open `01 — Master Business Tracker` and understand cashflow, open items, and tax categories in two minutes.

## 2. Where Everything Lives
- **`01 — Master Business Tracker` (Google Sheet):** Single source of truth with 4 clean tabs (*1. Accounts & Agreements*, *2. Money In & Out Ledger*, *3. Open Work, Orders & Vendors*, *4. Critical Dates & 90-Day Renewals*).
- **`02 — Active Agreements & Account Files/`:** Signed agreements, customer/account records, permits, and active insurance policies.
- **`03 — Check Stubs, Bills & Tax Prep/`:** Organized by tax year so handing your CPA a clean year-end packet takes minutes instead of weekends.
- **`04 — Ready-to-Use Templates/`:** Friendly payment reminders, renewal letters, work scopes, and customer notes (for text, email, or printed mail).
- **`99 — Archive/`:** Completed prior-year records and expired agreements kept safe and out of daily clutter.

## 3. How to Use Your Assistant (By Phone Call, Photo, or Text)
- **Talk on the Phone:** Call your assistant after checking the mail or running errands—*"Got checks from Miller and Acme today, and picked up a $240 supply receipt"*—and it logs everything, syncs what your partner already handled, and leaves a short written receipt.
- **Before You Drive Out or Make a Call:** Say *"Heading to the bank/post office"* for a quick list of checks in hand and mail due, or *"About to call Miller"* for a 3-bullet cheat sheet (last payment, balance, agreement terms).
- **Snap & Check Any Bill or Letter:** Drop a photo of a check stub, bill, or official-looking mailer -> your assistant logs it, checks for duplicate invoices or scam/junk solicitations, and flags quote mismatches.
- **Draft Any Note or Printable Letter:** *"Help me follow up with Davis politely"* -> Assistant reads or shows a warm, neighborly draft (ready for text, email, or 1-page print). Nothing is ever sent without your say-so.

## 4. "If We're on Vacation" — 2-Minute Continuity Guide *(Pointers Only, Never Passwords)*
*(So either partner or a trusted family member can step in smoothly anytime.)*
- **Business Bank & Branch:** `[Bank Name, Local Branch & Banker Name/Phone]`
- **CPA / Bookkeeper:** `[Name, Phone & Email — Tax folder lives in 03 — Check Stubs, Bills & Tax Prep]`
- **Insurance Agent & Key Policies:** `[Agent Name/Phone — Policy PDFs live in 02 — Active Agreements]`
- **Primary Attorney / Emergency Vendors:** `[Key Contacts]`
- **Where Physical Originals Live:** `[e.g., Top drawer of office file cabinet + bank deposit bag]`

---

## Appendix: Agent Operating Context (Machine-Readable — Keep Out of Owner Conversation)
- **Manifest:** See `00-manifest.yaml` (`persistence_profile: drive-sheets-hq`, `operator_profile: non-technical`, `founder_altitude: board-level`).
- **Voice, Analog & Joy Rules:** Reassure owners nothing gets erased or sent unapproved. On live voice/phone calls, ask **one** conversational question at a time and never read markdown or tables aloud. Adapt to physical habits (mailed checks, bank runs, paper logs, printed letters) first; remember nicknames/quirks once; bridge co-owners; shield against scam mailers & duplicate bills; run approved scheduled rhythms (Monday Check-In, Mid-Month Checks Sweep, Monthly 90/60/30d Horizon Watch, Quarterly CPA Tidy-Up) silently when all green.
- **Active Skills:** Always run `hq-upstream` on asks, `convey-external-draft` on any outbound message/letter, `convey-decision-door` (Mode B) on money/pricing/agreement choices, and `convey-status-pulse` (Owner Check-In) on weekly summaries.
- **Assumptions & Two-Way Door Log:**
  - `YYYY-MM-DD` | Initial Setup | Wrapped 4-tab `01 — Master Business Tracker` around existing mailed-check + weekly bank-deposit routine (`Owed -> Check in Hand -> Deposited`); kept all original scans untouched in `02` and `03`. | Reversible anytime; original files preserved.
