# Master Business Tracker & Analog-First Upstream Playbook (Any Industry)

Use this universal blueprint when `hq-concierge` and `hq-upstream` support non-technical owners across **any** traditional or manual business (services, trades, wholesale/retail, clinics, hospitality, agriculture, agencies, or asset/property management).

## 1. Adapt First, Optimize Later (The Analog & Voice Protocol)

1. **Live Phone / Voice First:** Owners often send a quick message and hop on a live voice call with their assistant. Ask **one** natural question at a time, confirm numbers conversationally without reading punctuation or column headers out loud, and write the clean summary to Drive/chat as a receipt.
2. **Wrap Around Physical Habits (Zero Forced Change):** If owners receive checks in the mail, physically cash/deposit checks at the bank, write on clipboards, or mail printed invoices, **adapt the tracker to match that exact reality first**. Never push online portals or new payment processors during onboarding.
3. **Earned Efficiency Proposals:** Only after current physical flows are tracked cleanly—or when owners express frustration with a recurring bottleneck (lost mail, wasted trips, slow collections)—offer **one optional, low-disruption alternative** via `convey-proposal-narrative`, keeping their existing method open for longstanding customers/partners.

## 2. Working Backwards: Outcomes -> Weekly Controllable Inputs

| Owner Outcome | Weekly / Monthly Controllable Input | Where It Lives |
| :--- | :--- | :--- |
| **Know exact cash in, mail checks on hand & bank deposits** | Reconcile `Owed -> Received in Mail -> Deposited/Paid` weekly from voice recaps or deposit-slip photos | Tab 2 (`Money In & Out Ledger`) |
| **Zero missed renewals, price reviews, or compliance expirations** | Review agreements, scheduled rate/price updates, licenses, insurance, and tax dates `< 60–90 days` out | Tab 4 (`Critical Dates & Renewals`) |
| **Stress-free April CPA & 1099 packet** | Tag every bill/receipt by Account/Location + Tax Category on arrival; verify vendor W-9 before paying `>= $600/yr` | Tab 2 + Tab 3 (`Open Work & Vendors`) |
| **Stop money-pit equipment & unbilled pass-through leaks** | Compare vendor invoices to quotes, flag customer-reimbursable costs, and track 12-month repeat fix spend | Tab 3 (`Open Work & Vendors`) |

## 3. Universal 4-Tab Master Google Sheet (`01 — Master Business Tracker`)
*(Rename column labels gently to match the owners' everyday words—e.g., Customers, Clients, Jobs, Locations, Routes, or Accounts. Never create 12 separate monthly files.)*

1. **Tab 1 — `Accounts, Customers & Agreements`:**
   `Account / Customer | Location / Job / Scope | Contact & Preferred Channel (Phone / Mail / Text / Email) | Start Date | Renewal / End Date | Notice Cutoff | Standard Rate / Billing Amount ($) | Price Adjustment Rule | Billable Pass-Throughs / Reimbursements | Deposit / Retainer Held ($) | Status`
2. **Tab 2 — `Money In & Out Ledger` *(Append-Only; Tracks Physical Check Lifecycle)*:**
   `Entry ID | Date | Period (YYYY-MM) | Account / Location | Direction (Money In / Money Out) | Tax Category | Amount Owed ($) | Amount Received / Paid ($) | Open Balance ($) | Stage (Owed / Check in Hand / Deposited / Cleared) | Method / Check # | Receipt or Stub Link | Notes`
   *(Rule: Never overwrite historical cells when a check is returned, split, or credited—append an adjustment row so CPA audit trails stay exact.)*
3. **Tab 3 — `Open Work, Orders & Vendors`:**
   `Item ID | Date Opened | Account / Location | Asset / Equipment / Scope | Description | Vendor / Assignee | Quoted ($) | Invoiced ($) | Billable to Customer? (Yes/No) | Vendor W-9 on File? | Insurance / License Active? | Co-Owner Assigned | Status`
4. **Tab 4 — `Critical Dates & 90-Day Renewals`:**
   `Due Date | Heads-Up Date (60/90d) | Account / Asset | Category (Agreement Renewal, Rate Review, Insurance, License/Permit, Tax/1099 Deadline, Maintenance/Inspection) | Plain-English Next Action | Co-Owner Assigned | Status`

## 4. Universal Upstream Catches (`hq-upstream` Across Any Business)
- **"Got checks in the mail today from [A] and [B]; heading to the bank"** -> Mark both `Deposited` (or `Check in Hand` until deposited), confirm remaining open balances for the month across all other accounts, and flag if `[A]` or `[B]` was short/over vs. amount owed.
- **"Help me follow up with [Customer] on an overdue payment"** -> Draft a warm text, email, or printable note (`convey-external-draft`) -> Check Tab 2 for any other overdue accounts this cycle and check Tab 4 to see if `[Customer]`'s agreement/pricing renewal window is `< 60–90 days` away.
- **"Log this $1,150 vendor / supplier / utility bill"** -> Compare invoice vs. quote in Tab 3, check Tab 1 to see if any portion is a reimbursable customer pass-through or under warranty, check cumulative 12-month spend on that equipment (**Idiot Index** repair-vs-replace check), and check `Vendor W-9 on File?` before year-end 1099s.
- **"Renew our agreement / quote for [Customer]"** -> Check Tab 1 & Tab 4 for notice deadlines, scheduled price/cost-of-living adjustments so margins don't erode silently, and any expired certificates or deposits to update alongside renewal.
