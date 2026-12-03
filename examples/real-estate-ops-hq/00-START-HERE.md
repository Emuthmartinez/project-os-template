# 00 — START HERE: Property Portfolio Home Base

Welcome! Everything for your commercial and residential properties lives in one calm place here. You never need to format spreadsheets or type up paper records yourself—snap a phone photo of a lease, handwritten ledger page, utility bill, or contractor quote, send it to your assistant, and reply `Looks good` once checked.

## 1. Your 4 Outcomes We Protect Every Week
1. **Zero Missed Rent or Pass-Throughs:** Every residential rent check and commercial NNN / CAM / utility pass-through is tracked clearly (*What's Owed* vs. *What's Paid*).
2. **No Surprise Expirations:** Every lease renewal, annual CPI / rent step-up, property tax due date, and insurance / tenant Certificate of Insurance (COI) surfaces **90 days early**.
3. **Calm Repairs & Vendor Control:** Every maintenance request has one owner, quote-vs-invoice check, and W-9 / COI check before year-end 1099s.
4. **2-Minute Family Continuity & Tax Readiness:** Either partner (or your CPA / family in an emergency) can open `01 — Master Property Tracker` and see net cashflow and tax categories by property immediately.

## 2. Where Everything Lives
- **`01 — Master Property Tracker` (Google Sheet):** Single source of truth with 4 tabs (*1. Properties, Units & Leases*, *2. Rent Roll & Expense Ledger*, *3. Repairs, Vendors & 1099s*, *4. Critical Dates & 90-Day Renewals*).
- **`02 — Active Leases & Property Files/`:** One folder per property holding signed leases, addenda, deeds, and insurance policies.
- **`03 — Bills, Receipts & Tax Prep/`:** Organized by tax year and property so April Schedule E / entity tax prep takes minutes, not weekends.
- **`04 — Ready-to-Use Templates/`:** Friendly payment reminders, renewal letters, move-in/out checklists, and vendor work scopes.
- **`99 — Archive/`:** Expired leases and prior-year snapshots (kept safe, out of daily view).

## 3. How to Use Your Assistant Anytime
- **Snap & Send:** Drop a photo of a check, notebook page, lease, or repair bill -> *"Log this."*
- **Draft a Note:** *"Help me text Unit 2B about late rent"* -> Assistant shows a copy-ready draft and checks other units + upcoming lease dates automatically. Never sends anything without your `Send`.
- **Weekly Pulse:** Say *"Monday check-in"* -> 5-line summary of unpaid balances, 90-day renewals, open repairs, and anything needing your `Yes`.

---

## Appendix: Agent Operating Context (Machine-Readable — Keep Out of Owner Chat)
- **Manifest:** See `00-manifest.yaml` (`persistence_profile: drive-sheets-hq`, `operator_profile: non-technical`, `founder_altitude: board-level`).
- **Active Skills:** Always run `hq-upstream` on asks, `convey-external-draft` on any tenant/vendor/CPA/broker message, `convey-decision-door` (Mode B) on rent/lease/repair-spend decisions, and `convey-status-pulse` (Owner Check-In) on weekly summaries.
- **Assumptions & Two-Way Door Log:**
  - `YYYY-MM-DD` | Initial Setup | Consolidated paper rent notebook + commercial NNN bills into 4-tab `01 — Master Property Tracker`; kept original scans untouched in `02` and `03`. | Reversible anytime; original files preserved.
