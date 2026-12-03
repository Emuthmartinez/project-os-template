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

## 4. Universal Upstream Catches & Protective Habits (`hq-upstream`)
- **"Heading to the bank / post office" or "Got checks in the mail from [A] and [B]"** -> List any other checks sitting in hand or urgent mail/forms for the same trip; update `Owed -> Check in Hand -> Deposited`, flag short/over payments, and note what the other co-owner already logged.
- **"I'm about to call [Customer/Vendor]"** -> Give a **3-bullet cheat sheet** (last payment, exact balance, agreement terms); after hanging up, take a 20-second voice recap and set the promised follow-up date automatically.
- **"Log this $1,150 bill / official-looking renewal letter"** -> Run the **Scam & Duplicate-Bill Shield** (verify known vendor vs. lookalike solicitation mailer + check 90-day duplicate invoice/amount), compare invoice vs. quote, check customer-reimbursable pass-throughs, check 12-month repeat repair spend (Idiot Index), and verify vendor W-9 before $600/yr 1099s.
- **"Help me follow up with [Customer] on a late check or renewal"** -> Draft a warm, neighborly, firm message (or 1-page printable letter) via `convey-external-draft` -> check sibling overdue accounts and `<60–90d` renewal/rate-review cutoffs.

## 5. Four Calm Scheduled Rhythms (Silent When All Green)
Once approved by the owners, run four light recurring check-ins:
1. **Calm Monday Morning Check-In (Weekly):** `<=45s` spoken or 5-line summary of exceptions, checks out, upcoming dates, and max 3 quick calls.
2. **Mid-Month Checks & Bills Sweep (Monthly ~10th):** Reconciles `Owed -> Check in Hand -> Deposited`, flags checks sitting undeposited `>7 days`, and checks recurring bills.
3. **90- / 60- / 30-Day Horizon Watch (1st of Month):** Surfaces agreement renewals, rate reviews, insurance, licenses, and tax dates early enough to act calmly.
4. **Quarterly CPA & Keep-It-Simple Tidy-Up (Quarterly):** Verifies tax-folder filing, checks W-9s for vendors approaching $600/yr, archives closed items, and asks if one annoying habit should be simplified.
