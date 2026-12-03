# Master Property Tracker & Upstream Playbook (Reference Blueprint)

Use this blueprint when `hq-concierge` and `hq-upstream` support non-technical owners managing residential, commercial, or mixed real estate portfolios on Google Drive and Sheets.

## 1. Working Backwards: Outcomes -> Weekly Controllable Inputs

| Owner Outcome | Weekly / Monthly Controllable Input | Where It Lives |
| :--- | :--- | :--- |
| **100% collected rent & commercial recoveries** | Reconcile rent + NNN/CAM/utility pass-throughs by the 5th; flag grace-period expirations on day 6 | Tab 2 (`Rent Roll & Expense Ledger`) |
| **Zero missed rent step-ups or rollover traps** | Review all leases, CPI escalations, option windows, and tenant COIs expiring in `< 90 days` | Tab 4 (`Critical Dates & Renewals`) |
| **Stress-free April CPA / Schedule E / 1099 packet** | Tag every expense with Property + Tax Category on intake; collect vendor W-9 before first check `>= $600/yr` | Tab 2 + Tab 3 (`Repairs, Vendors & 1099s`) |
| **Protect capital & stop repeat band-aid repairs** | Track cumulative 12-month repair spend per appliance/roof/HVAC system against replacement cost | Tab 3 (`Repairs, Vendors & 1099s`) |

## 2. The 4-Tab Master Google Sheet (`01 — Master Property Tracker`)
*(Replaces scattered legal pads and monthly spreadsheets. Never create 12 separate monthly files.)*

1. **Tab 1 — `Properties, Units & Leases`:**
   `Property | Unit / Suite | Type (Res / Comm) | Tenant Name & Contact | Lease Start | Lease End | Notice Deadline | Base Monthly Rent | Annual Step-Up / CPI Rule | Pass-Throughs (NNN / CAM / Utilities) | Security Deposit Held | Status`
2. **Tab 2 — `Rent Roll & Expense Ledger` *(Append-Only; Splits Owed vs. Paid)*:**
   `Entry ID | Date | Period (YYYY-MM) | Property | Unit | Direction (Income / Expense) | Category (Base Rent, CAM Recovery, Late Fee, Repairs, Capital Improvement, Tax, Insurance, Utility) | Amount Owed ($) | Amount Paid/Received ($) | Balance ($) | Payment Method / Check # | Receipt Link | Notes`
   *(Rule: Never overwrite historical amounts when a check bounces or a credit is given—append a clean adjustment row so totals and CPA audit trails stay exact.)*
3. **Tab 3 — `Repairs, Vendors & 1099 Prep`:**
   `Item ID | Date Reported | Property / Unit | Asset (HVAC, Roof, Plumbing, Appliance) | Issue | Vendor | Quote ($) | Final Invoice ($) | Tenant-Caused / Recoverable? | W-9 on File? | COI Active? | Owner Assigned | Status`
4. **Tab 4 — `Critical Dates & 90-Day Renewals`:**
   `Deadline Date | 90-Day Alert Date | Property / Unit | Category (Lease Renewal, Rent Step-Up, Option Window, Insurance Renewal, Tenant COI, Property Tax, Inspection) | Action Needed | Owner Assigned | Status`

## 3. Zero-Homework Paper-to-Sheet Intake (`hq-concierge`)
When an owner uploads a phone photo of a handwritten rent page, paper lease, tax bill, or repair receipt:
1. Extract every clear field directly into the matching tab rows and file the image under `02 — Active Leases` or `03 — Bills & Receipts` with a clean date-and-property filename (`2026-12-03_OakPlaza-SuiteB_HVAC-Invoice_$850.jpg`).
2. Never ask the owner to type missing fields into the sheet. Show a 3-line summary inline (*"Logged $850 HVAC repair for Oak Plaza Suite B under Repairs. One quick check: was this unit-specific or shared rooftop?"*).

## 4. High-Leverage Real Estate Upstream Catches (`hq-upstream`)
Whenever an owner makes a routine request, solve it first and run these upstream checks:
- **"Help me remind [Tenant] about late rent"** -> Draft polite `convey-external-draft` text -> Check Tab 2 for *all other* unpaid units this month, check lease grace period/late-fee terms in Tab 1, and check if their lease renewal window is `< 90 days` away.
- **"Log this utility / property tax / insurance bill"** -> Log in Tab 2 -> Check Tab 1 to see if any commercial unit is **NNN / CAM / utility pass-through** so the owners don't accidentally eat a recoverable tenant expense.
- **"Pay / log this plumber or HVAC invoice"** -> Compare invoice against original quote in Tab 3 -> Check 12-month repair total on that exact system (**Idiot Index**: flag if cumulative fixes exceed ~40% of a new unit) -> Check if `W-9 on File?` is `No` before year-end 1099s.
- **"Type up a lease renewal for Unit X"** -> Check Tab 1 & Tab 4 for required statutory/contractual notice days, scheduled CPI or % rent step-up, security deposit top-up, and whether commercial tenant's Certificate of Insurance (COI) is expired.
