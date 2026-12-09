# EBCFO UCOA v4.0 — Rationale for Changes

_Prepared by EBCFO · April 2026 · Updated July 2026 (v4.1) · December 2026 (v4.2)_  
_Supersedes: CAN/NCCS Unified Chart of Accounts v3.0 (2002)_

---

## Why a Version 4?

The Unified Chart of Accounts for Nonprofits, originally published by the California Association of Nonprofits (CAN) and the National Center for Charitable Statistics (NCCS), has not been officially updated since version 3.0 in 2002. In the intervening 24 years, three things have happened that make the original standard materially incomplete:

1. **FASB issued significant new nonprofit accounting standards** — most importantly ASU 2016-14 (financial statement presentation) and ASU 2018-08 (grants and contributions), both of which change how nonprofit financials are structured and reported.
2. **The Form 990 was completely redesigned** by the IRS in 2008, making the original cross-reference column in the UCOA largely obsolete.
3. **Nonprofit operations have changed** — technology infrastructure is now a core operating expense, and organizations commonly run special events with real direct costs that have no natural home in the original account structure.

EBCFO's v4.0 is not a wholesale replacement of the UCOA concept. The account numbering scheme, the separation of balance sheet (1000–3999) and income statement (4000–9999) accounts, and the activity coding framework are all preserved. The goal is targeted modernization: fix what GAAP has changed, add what practice has made necessary, remove nothing that still works.

---

## Change Summary

| Section | Change Type | Driver |
|---|---|---|
| Net assets (3000s) | Major restructure | ASU 2016-14 |
| Grant/contribution liabilities | New account | ASU 2018-08 |
| Grant revenue descriptions | Updated descriptions | ASU 2018-08 |
| Technology expenses | Two new accounts | Practice gap |
| Special event direct costs | Four new accounts | Practice gap |
| Pension/retirement expense | One account added | Practice gap |
| Donated equipment use | One account added | Completeness |
| Form 990 cross-references | All updated | 2008 Form 990 redesign |
| Account descriptions | All reviewed/rewritten | Clarity & modernization |
| **v4.1** — Debt accounts (2550–2770) | Six new accounts | Practice gap — FWSC (SIAP) |
| **v4.1** — 2510 Form 990 fix | Bug fix (L20 → L22) | Correction |
| **v4.2** — Activity codes realigned | Code ranges renumbered | EBCFO practice |
| **v4.2** — 6830 Gain (loss) on sale of assets | One new account | Practice gap |

---

## Change 1 — Net Assets Restructured for ASU 2016-14

### What changed in GAAP

FASB ASU 2016-14 *(Not-for-Profit Entities — Presentation of Financial Statements)*, effective for fiscal years beginning after December 15, 2017, eliminated the three-class net asset model that had been in place since SFAS 117 (1993). The old classes — Unrestricted, Temporarily Restricted, and Permanently Restricted — were replaced with two classes:

- **Net assets without donor restrictions** — formerly "unrestricted"
- **Net assets with donor restrictions** — formerly "temporarily restricted" and "permanently restricted" combined

Board-designated net assets remain a subset of *without donor restrictions* but must be separately disclosed, either on the face of the financial statements or in the notes.

### What we changed in the UCOA

**Removed (v3.0 accounts):**

| Account | Name | Reason |
|---|---|---|
| 3010 | Unrestricted net assets | Replaced by two-class model |
| 3020 | Board-designated net assets | Now a sub-account of 3100 |
| 3030 | Board designated quasi-endowment | Merged into 3110 |
| 3040 | Fixed operating net assets | Rarely used separately; merge into 3100 |
| 3110 | Use restricted net assets | Replaced by 3200 |
| 3120 | Time restricted net assets | Replaced by 3200 |
| 3210 | Endowment net assets | Replaced by 3230 |

**Added (v4.0 accounts):**

| Account | Name | Notes |
|---|---|---|
| 3100 | Net assets without donor restrictions | Replaces "unrestricted" |
| 3110 | Board-designated net assets | Subset of 3100; per ASU 2016-14 disclosure requirement |
| 3200 | Net assets with donor restrictions | Combines former temp + perm restricted |
| 3210 | Donor-restricted net assets — purpose/program | Purpose restrictions (formerly temp restricted) |
| 3220 | Donor-restricted net assets — time | Time restrictions (formerly temp restricted) |
| 3230 | Donor-restricted net assets — endowment | Funds restricted in perpetuity (formerly perm restricted) |

### Practical note

The two-class model does not eliminate the need to track *why* net assets are restricted — organizations still need to know which restrictions have been met and released. That tracking happens via program/activity coding and supporting schedules, not by adding more net asset accounts. The UCOA accounts above represent the balance sheet presentation only.

---

## Change 2 — Conditional Contributions Liability for ASU 2018-08

### What changed in GAAP

FASB ASU 2018-08 *(Clarifying the Scope and the Accounting Guidance for Contributions Received and Contributions Made)*, effective for fiscal years beginning after December 15, 2018 (public entities) and December 15, 2019 (all others), clarified when a grant or contribution is **conditional** versus **unconditional**.

A conditional contribution is one that has both a **barrier** (something the organization must do or achieve) and a **right of return/release** (the grantor can take the money back if the barrier is not met). Until the barrier is overcome, the organization must hold the funds as a **refundable advance** (liability), not recognize them as revenue.

The original UCOA had account 2410 *Refundable advances* but its description pre-dated this standard. We have updated account 2410 with a description that explicitly addresses ASU 2018-08 conditional contributions and renamed it to be clearer.

### Revenue account descriptions updated

The descriptions for all government and foundation grant revenue accounts (4510–4540, 4210–4250) have been updated to note the conditional/unconditional distinction and direct users to 2410 when conditions have not yet been met.

---

## Change 3 — Technology Expense Accounts Added

### The gap

The original UCOA was published in 2002, before cloud computing, SaaS subscriptions, managed IT services, and widespread mobile device use became standard operating expenses. The 2002 standard has no dedicated technology accounts. In practice, technology costs were being scattered across *Supplies* (8110), *Equipment rental & maintenance* (8260), *Outside computer services* (8560), and *Other expenses* (8590) — making it impossible to report technology spending consistently across clients or benchmark against peers.

EBCFO's implementation template had accounts 8160 and 8161 created but excluded. We are including them as standard in v4.

### New accounts

| Account | Name | What belongs here |
|---|---|---|
| 8160 | Information technology — hardware | Computers, servers, printers, phones, networking equipment, peripherals |
| 8161 | Information technology — software & subscriptions | Software licenses, SaaS subscriptions (accounting, HRIS, CRM, project management, cloud storage, cybersecurity), app stores |

**Note on capitalization threshold:** Hardware purchases above the organization's capitalization threshold should be capitalized to account 1640 *(Furniture, fixtures, & equip)* rather than expensed to 8160. Expensing to 8160 is appropriate for items below the threshold.

**Note on functional allocation:** Technology costs shared across program, management & general, and fundraising functions should be allocated using the organization's standard allocation methodology.

---

## Change 4 — Special Event Direct Cost Accounts Added

### The gap

The original UCOA included revenue accounts for special events (5810 non-gift revenue, 5820 gift revenue) but no corresponding expense accounts. Special event direct costs — venue, catering, entertainment, prizes — were historically either netted against event revenue off-ledger or scattered across general expense accounts. This makes gross-vs-net event reporting on the Form 990 (Part VIII, Lines 8a–8c) difficult to support from the GL without manual adjustments.

### New accounts

| Account | Name | What belongs here |
|---|---|---|
| 5910 | Special events — venue & catering | Venue rental, catering, food and beverage, decorations |
| 5911 | Special events — entertainment | Performers, A/V production, lighting, music |
| 5912 | Special events — prizes & awards | Cash prizes, noncash prizes, auction items purchased |
| 5919 | Special events — other direct costs | Ticketing fees, event software, event insurance, other costs directly attributable to the event |

These accounts sit in the 5000s (near special event revenue) to make the gross/net event calculation visible on a single report. They are **direct costs** only — staff time and indirect overhead allocated to events belongs in functional expense allocation, not these accounts.

---

## Change 5 — Pension/Retirement Expense Added

### The gap

Account 7230 *(Pension plan contributions)* exists in the v3.0 standard and was cross-referenced to Form 990 Part IX, Line 8. It was present in EBCFO's UCOA Setup sheet but excluded from the standard build. Given that retirement plan contributions (401(k) match, SIMPLE IRA, 403(b)) are a standard benefit for any organization with employees, this exclusion was an oversight. Account 7230 is included in v4 as standard.

---

## Change 6 — Donated Equipment Use Added

### The gap

Account 4130 *(Donated use of facilities)* was included in the standard build, but 4135 *(Donated use of equipment)* — its natural companion — was excluded. Organizations that receive donated use of copiers, vehicles, or technology equipment need a distinct account to properly record and disclose in-kind contributions. Account 4135 is included in v4.

---

## Change 7 — Form 990 Cross-References Updated

The IRS redesigned the Form 990 in 2008. The line numbers in the original UCOA v3.0 cross-reference columns are from the pre-2008 form and are no longer valid. All Form 990 cross-references in v4.0 use the **current Form 990 (2024)** line numbers:

- **Part X** — Balance Sheet (replaces old line references for assets/liabilities)
- **Part VIII** — Statement of Revenue (replaces old revenue line references)
- **Part IX** — Statement of Functional Expenses (replaces old expense line references)

The simplified cross-reference approach in v4 uses **Part / Line** format (e.g., `VIII-1f`, `IX-12`) rather than the bare line numbers used in v3.0.

---

## What We Did Not Change

- **Account numbering scheme** — 4-digit accounts, 1000–9999, same block assignments as v3.0
- **The asset, liability, and most income statement accounts** — the 2002 structure holds up well for these; we retained all 94 accounts from the EBCFO standard build
- **The activity coding framework** — program/M&G/fundraising/cost pool structure is unchanged (code ranges renumbered in v4.2 — see Change 10)
- **The Intacct category mappings** — carried forward and extended to new accounts

---

## Accounts Deliberately Kept Excluded

These accounts exist in the v3.0 standard but remain outside the EBCFO standard build. Organizations with specific needs can add them via the COA Customization sheet:

| Account | Name | Reason not included |
|---|---|---|
| 1020 | Cash in bank - payroll | Most clients use operating account for payroll; add if client maintains separate payroll bank account |
| 1215/1225 | Pledge discount accounts | Only needed for organizations with material long-term pledge portfolios |
| 1320/1325 | Notes/loans receivable | Add when clients have employee or program loans |
| 2020 | Grants & allocations payable | Add when client makes pass-through grants |
| ~~2550/2560~~ | ~~Line of credit / current LTD~~ | **Promoted to standard in v4.1** |
| ~~2710–2770~~ | ~~Long-term notes, mortgages, capital leases~~ | **Promoted to standard in v4.1** |
| 5330–5360 | Rental income accounts | Add for clients with significant rental revenue |
| 9810–9840 | Capital purchases (non-GAAP) | Capitalization is handled via GL entry to 1600s, not these accounts |

---

## Change 8 — Account 7210 Deprecated; All Salaries Consolidated into 7220

### What changed

Account 7210 *(Officers & directors salaries)* has been deprecated from the EBCFO standard build. Account 7220 has been renamed from *Salaries & wages — other* to *Salaries & wages* and now covers **all** employee compensation, including officers, directors, trustees, and key employees.

Account 7210 is retained in the documentation (marked **DEPRECATED — DO NOT USE**) so that users who encounter it in older builds, source materials, or client files know to redirect posting to account 7220. It should not be built into any new client COA.

### Why

Having a separate GL account for officer and director compensation creates a material confidentiality risk. At most small and mid-size nonprofits, only one or two people hold officer or director roles with compensation. Anyone with access to the P&L — board members, auditors, funders reviewing financial statements — can back into exactly what the Executive Director or other officers are being paid by looking at the 7210 balance. This is information many organizations reasonably want to manage carefully.

Consolidating all compensation into a single account eliminates that risk without any loss of GAAP compliance or 990 accuracy.

### Form 990 impact

Form 990 Part IX requires separate reporting of:
- **Line 5** — Compensation of current officers, directors, trustees, and key employees
- **Line 6** — Compensation of all other employees

Both lines are now sourced from account 7220. The Line 5 figure is derived at year-end from payroll records and the organization's compensation schedule (which should document individual compensation for Part VII and Schedule J purposes), not from a GL account. This is a reporting step at 990 preparation time, not an accounting step during the year.

This approach is consistent with how most nonprofit accountants actually prepare the 990 — the GL account balance provides the total, and payroll records provide the officer/director breakout.

### What to do if a client has 7210 in their existing COA

1. Reclassify any existing 7210 transactions to 7220.
2. Inactivate account 7210 in their accounting system so it cannot be posted to going forward.
3. Ensure their payroll system or a compensation schedule tracks officer/director gross compensation separately for 990 prep purposes.

---

## v4.1 Changes (July 2026)

---

## Change 9 — Debt Accounts Added to Standard Build

### The gap

The v4.0 standard build included only account 2510 *(Trustee & employee loans payable)* for liabilities beyond trade payables, accruals, and deferred revenue. The accounts for bank debt, mortgages, lines of credit, and long-term loans were explicitly excluded with the note "add when client carries debt." The FWSC implementation (July 2026) surfaced the practical problem: a SIAP client with a bank mortgage on land has no natural home in the standard COA, forcing an immediate deviation on day one.

Because bank and institutional debt is not unusual even for small nonprofits — particularly organizations that own real property, carry a line of credit for seasonal cash flow, or have financed equipment — these accounts are promoted to the standard build in v4.1.

### New accounts

| Account | Name | Form 990 | Notes |
|---|---|---|---|
| 2550 | Line of credit | Pt X, L25 | Short-term revolving credit facility |
| 2560 | Current portion — long-term debt | Pt X, L23/L24 | Reclassify from 2710 or 2730 at each balance sheet date |
| 2710 | Notes payable — long-term | Pt X, L24 | Unsecured notes to unrelated third parties |
| 2730 | Mortgages payable | Pt X, L23 | Secured mortgages on real property |
| 2750 | Finance lease liabilities | Pt X, L25 | ASC 842 finance leases (equipment, vehicles) |
| 2770 | Long-term liabilities — other | Pt X, L25 | Any long-term obligation not covered above |

Account numbering is consistent with UCOA v3.0 (2002) to preserve cross-version comparability.

### Bug fix: 2510 Form 990 cross-reference corrected

Account 2510 *(Trustee & employee loans payable)* was incorrectly cross-referenced to Form 990 Part X, Line 20 *(Tax-exempt bond liabilities)*. The correct line is **Part X, Line 22** *(Loans and other payables to current and former officers, directors, trustees, key employees, highest compensated employees, and disqualified persons)*. Corrected in v4.1.

### Form 990 note on current vs. long-term split

The Form 990 balance sheet does not require a current/long-term split for debt — the totals for lines 23 and 24 include both current and long-term portions. Account 2560 is primarily a GAAP balance sheet presentation account (for audited financials) and does not change 990 reporting. For 990 preparation, add 2560 to the underlying line (L23 for secured/2730, L24 for unsecured/2710).

---

## v4.2 Changes (December 2026)

---

## Change 10 — Activity Code Ranges Realigned

### The gap

The v4.0 activity codes carried over the v3.0 ranges (programs 100–499, management & general 510, fundraising 710, cost pools 900–930). EBCFO does not code client books that way: management & general sits in the 800s and fundraising/development in the 900s, and the published standard should match what we actually build.

### New ranges

| Code Range | Function | Form 990 |
|---|---|---|
| 100–799 | Programs — one block of 100 per program (Program 1 = 100–199, Program 2 = 200–299, and so on) | Part IX, Col. (B) |
| 800–899 | Admin / management & general | Part IX, Col. (C) |
| 900–999 | Fundraising & development | Part IX, Col. (D) |
| 1000–1099 | Cost pools (allocate and zero out before close) | Allocated |

Revenue accounts can carry any code, not just program codes.

### Mapping from v4.1

| v4.1 code | v4.2 code |
|---|---|
| 100–449 (Programs A–D) | 100–499 (Programs 1–4) |
| 450–499 (Other program services) | Next free program block |
| 510 (Management & general) | 800–899 |
| 710 (Fundraising) | 900–999 |
| 900–930 (Cost pools) | 1000–1099 |

Organizations already using the v4.1 codes do not need to recode history. Map old codes to new ones at the start of a fiscal year.

---

## Change 11 — 6830 Gain (Loss) on Sale of Assets Added

### The gap

The standard build had no account for a gain or loss on selling a fixed asset — the only gain/loss account was 6820 *(Unrealized gain (loss) — investments)*. A client sale of property surfaced the gap.

### New account

| Account | Name | Form 990 | Notes |
|---|---|---|---|
| 6830 | Gain (loss) on sale of assets | Pt VIII, L7a–7d, col. (ii) | Proceeds less net book value; sales of securities go in col. (i) |
