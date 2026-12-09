# EBCFO Unified Chart of Accounts for Nonprofits
## Version 4.2

_Published by EBCFO · April 2026 (v4.0) · Updated July 2026 (v4.1) · December 2026 (v4.2)_  
_Based on CAN/NCCS UCOA v3.0 (2002), updated for current GAAP and practice_  
_See `CHANGES.md` for rationale behind all changes from v3.0, including the v4.1 debt accounts and v4.2 activity codes_

---

## How to Use This Document

Each account entry includes:
- **Account number and name**
- **Category** — the Intacct reporting category this account maps to
- **Normal balance** — DB (debit) or CR (credit)
- **Form 990 reference** — current Part/Line on the 2024 Form 990
- **Status** — Retained (unchanged from v3.0), Modified (description or category updated), **NEW** (added in v4.0), **NEW (v4.1)** (added in v4.1), or **NEW (v4.2)** (added in v4.2)
- **Description** — plain-language guidance on what transactions belong here

**Activity coding:** Revenue and expense accounts use a suffix to indicate functional classification (e.g., `7220-100` = salaries for Program 1). See the Activity Coding section at the end of this document.

**Customization:** This is the EBCFO standard build. Accounts marked as deliberately excluded are available in the COA Customization sheet for clients with specific needs. Do not add accounts to the standard build without updating this document.

---

## Balance Sheet Accounts (1000–3999)

---

### 1 · Assets

---

#### Cash (1000)

---

##### 1010 · Cash in bank — operating
| | |
|---|---|
| **Category** | Cash and Cash Equivalents |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 1 |
| **Status** | Retained |

Used to record all cash available for day-to-day operations, such as checking accounts. This is the primary account for recording deposits, payments, and normal operating cash activity.

---

##### 1040 · Petty cash
| | |
|---|---|
| **Category** | Cash and Cash Equivalents |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 1 |
| **Status** | Retained |

Used for small, infrequent cash expenditures where using checks or cards is impractical. The balance should be kept small and reconciled regularly.

---

##### 1070 · Savings & short-term investments
| | |
|---|---|
| **Category** | Cash and Cash Equivalents |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 2 |
| **Status** | Retained |

Used for cash set aside in savings accounts or short-term investment vehicles that are easily converted to cash and intended for near-term use. Includes money market accounts and certificates of deposit with maturities under 90 days.

---

#### Accounts Receivable (1100)

---

##### 1110 · Accounts receivable
| | |
|---|---|
| **Category** | Accounts Receivable |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 3 |
| **Status** | Retained |

Used to record amounts owed to the organization for earned revenue — such as program service fees or invoices issued — before cash is received. Does not include pledges or grant receivables (see 1210, 1240).

---

#### Contributions Receivable (1200)

---

##### 1210 · Pledges receivable
| | |
|---|---|
| **Category** | Pledges Receivable |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 4 |
| **Status** | Retained |

Used to record legally enforceable donor promises to give that have not yet been collected. Measured at fair value (or present value for long-term pledges) per ASC 958-310. Unconditional pledges are recognized as revenue when the promise is made; conditional pledges are not recorded until conditions are substantially met.

---

##### 1240 · Grants receivable
| | |
|---|---|
| **Category** | Grants Receivable |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 4 |
| **Status** | Retained |

Used to record amounts due from grantors for awarded grants where eligibility or performance requirements have been met but cash has not yet been received. Per ASU 2018-08, only recognized when the conditional barriers (if any) have been substantially overcome. If conditions remain outstanding, use account 2410.

---

#### Other Receivables (1300)

---

##### 1310 · Employee & trustee receivables
| | |
|---|---|
| **Category** | Other Current Assets |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 4 |
| **Status** | Retained |

Used to track amounts owed to the organization by employees or trustees, such as travel advances or reimbursable expenses not yet settled.

---

#### Other Current Assets (1400)

---

##### 1410 · Inventories for sale
| | |
|---|---|
| **Category** | Inventory |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 8 |
| **Status** | Retained |

Used to record the cost of goods held for sale as part of a program or revenue-generating activity (e.g., publications, merchandise, food products). Reduce when sold; pair with account 5440/5445 for gross sales and cost of inventory sold.

---

##### 1450 · Prepaid expenses
| | |
|---|---|
| **Category** | Prepaid Expenses |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 8 |
| **Status** | Retained |

Used for cash paid in advance for goods or services not yet received or consumed — such as insurance premiums, annual software license fees, or prepaid rent. Expense is recognized as the benefit is received over time.

---

#### Investments (1500)

---

##### 1510 · Marketable securities
| | |
|---|---|
| **Category** | Investments |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 11 |
| **Status** | Retained |

Used to record publicly traded stocks, bonds, and mutual funds held as investments. Carried at fair value with unrealized gains/losses recorded through account 6820.

---

#### Fixed Operating Assets (1600)

---

##### 1610 · Land — operating
| | |
|---|---|
| **Category** | Fixed Assets |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 10a |
| **Status** | Retained |

Used to record land owned and used in the organization's operations. Land is not depreciated.

---

##### 1620 · Buildings — operating
| | |
|---|---|
| **Category** | Fixed Assets |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 10a |
| **Status** | Retained |

Used to record the cost of buildings owned and used in operations. Depreciate over estimated useful life; accumulated depreciation tracked in account 1725.

---

##### 1630 · Leasehold improvements
| | |
|---|---|
| **Category** | Fixed Assets |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 10a |
| **Status** | Retained |

Used to record the cost of improvements made to leased facilities. Amortize over the shorter of the improvement's useful life or the remaining lease term.

---

##### 1640 · Furniture, fixtures, & equipment
| | |
|---|---|
| **Category** | Fixed Assets |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 10a |
| **Status** | Retained |

Used to record the capitalized cost of office furniture, fixtures, computers, servers, and other equipment meeting the organization's capitalization threshold. Hardware below the threshold should be expensed to account 8160. Accumulated depreciation tracked in account 1745.

---

##### 1650 · Vehicles
| | |
|---|---|
| **Category** | Fixed Assets |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 10a |
| **Status** | Retained |

Used to record the cost of vehicles owned by the organization and used in operations or programs.

---

##### 1660 · Construction in progress
| | |
|---|---|
| **Category** | Fixed Assets |
| **Normal Balance** | Debit |
| **Form 990** | Part X, Line 10a |
| **Status** | Retained |

Used to accumulate construction costs for a building or major improvement project not yet placed in service. Transfer to the appropriate fixed asset account when the asset is complete and in use.

---

#### Accumulated Depreciation (1700)

---

##### 1725 · Accumulated depreciation — building
| | |
|---|---|
| **Category** | Fixed Assets |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 10b |
| **Status** | Retained |

Contra-asset account recording cumulative depreciation on owned buildings. Offset against account 1620.

---

##### 1745 · Accumulated depreciation — furniture, fixtures, & equipment
| | |
|---|---|
| **Category** | Fixed Assets |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 10b |
| **Status** | Retained |

Contra-asset account recording cumulative depreciation on furniture, fixtures, and equipment. Offset against account 1640.

---

### 2 · Liabilities

---

#### Payables (2000)

---

##### 2010 · Accounts payable
| | |
|---|---|
| **Category** | Accounts Payable |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 17 |
| **Status** | Retained |

Used to record amounts owed to vendors and suppliers for goods and services received but not yet paid. The primary trade payables account.

---

#### Accrued Liabilities (2100)

---

##### 2110 · Accrued payroll
| | |
|---|---|
| **Category** | Accrued Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 17 |
| **Status** | Retained |

Used to record wages and salaries earned by employees but not yet paid at period end. Reversed or paid in the subsequent pay cycle.

---

##### 2120 · Accrued paid leave
| | |
|---|---|
| **Category** | Accrued Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 17 |
| **Status** | Retained |

Used to record the liability for earned but unused vacation, PTO, and other paid leave that employees are entitled to receive upon use or departure. Accrue monthly based on the leave policy.

---

##### 2130 · Accrued payroll taxes
| | |
|---|---|
| **Category** | Accrued Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 17 |
| **Status** | Retained |

Used to record employer payroll taxes (FICA, FUTA, SUTA) that have been incurred but not yet remitted. Also used for employee-withheld amounts pending remittance.

---

##### 2150 · Accrued expenses — other
| | |
|---|---|
| **Category** | Accrued Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 17 |
| **Status** | Retained |

Used for expenses incurred but not yet invoiced or paid at period end — such as professional fees, utilities, or audit fees. Use when no more specific accrual account exists.

---

#### Deferred & Conditional Revenue (2300)

---

##### 2310 · Deferred contract revenue
| | |
|---|---|
| **Category** | Deferred Revenue |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 19 |
| **Status** | Retained |

Used to record cash received under service contracts or government contracts in advance of earning the revenue by delivering services. Revenue is recognized as performance obligations are met.

---

##### 2410 · Conditional contributions — refundable advances
| | |
|---|---|
| **Category** | Deferred Revenue |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 19 |
| **Status** | Modified |

Used to record cash received from donors or grantors for contributions that are **conditional** under ASU 2018-08 — i.e., the organization has not yet overcome the barrier required to earn the funds (such as meeting a performance measure, completing a service milestone, or incurring qualifying costs). These funds must be held as a liability until the condition is substantially met, at which point the balance is released to the appropriate grant revenue account. Do not recognize as revenue until conditions are overcome.

---

#### Notes & Loans Payable (2500)

---

##### 2510 · Trustee & employee loans payable
| | |
|---|---|
| **Category** | Other Short-Term Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 22 |
| **Status** | Retained |

Used to record amounts borrowed from trustees, officers, or employees. These loans should be documented with formal loan agreements and disclosed as related-party transactions.

---

##### 2550 · Line of credit
| | |
|---|---|
| **Category** | Other Short-Term Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 25 |
| **Status** | **NEW (v4.1)** |

Used to record draws on a short-term revolving credit facility. Report the full outstanding balance; disclose unused capacity in the notes to the financial statements. If any portion will not be repaid within 12 months, reclassify to account 2770.

---

##### 2560 · Current portion — long-term debt
| | |
|---|---|
| **Category** | Other Short-Term Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 23/24 |
| **Status** | **NEW (v4.1)** |

Used to record principal payments on long-term debt (mortgages, notes) due within 12 months of the balance sheet date. Reclassify from the underlying long-term account (2730 or 2710) at each balance sheet date. This is primarily a GAAP presentation account — for Form 990 preparation, include it with the underlying obligation's line (Line 23 for secured, Line 24 for unsecured).

---

#### Long-Term Debt (2700)

---

##### 2710 · Notes payable — long-term
| | |
|---|---|
| **Category** | Long-Term Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 24 |
| **Status** | **NEW (v4.1)** |

Used to record unsecured long-term notes and bonds payable to unrelated third parties (banks, lenders, bondholders). Record the full principal balance; reclassify the 12-month portion to account 2560. Disclose interest rate, maturity, and any covenants in the notes to the financial statements.

---

##### 2730 · Mortgages payable
| | |
|---|---|
| **Category** | Long-Term Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 23 |
| **Status** | **NEW (v4.1)** |

Used to record secured long-term mortgage or deed-of-trust loans on real property. Record the outstanding principal net of the current portion (see account 2560). Interest expense on this obligation records to account 8510. Disclose collateral, interest rate, maturity schedule, and any covenants.

---

##### 2750 · Finance lease liabilities
| | |
|---|---|
| **Category** | Long-Term Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 25 |
| **Status** | **NEW (v4.1)** |

Used to record the right-of-use liability for finance leases under ASC 842 (effective 2022 for most nonprofits) — leases that transfer substantially all risks and rewards of ownership (typically equipment, vehicles). Measure at the present value of remaining lease payments and reclassify the 12-month portion as current. Operating leases are not recorded here — they use a separate ROU asset and liability presentation.

---

##### 2770 · Long-term liabilities — other
| | |
|---|---|
| **Category** | Long-Term Liabilities |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 25 |
| **Status** | **NEW (v4.1)** |

Used to record long-term obligations not covered by the specific accounts above — deferred rent (pre-ASC 842), performance bonds, long-term deferred compensation, and other non-current liabilities. If a balance grows material, consider adding a specific account.

---

### 3 · Net Assets

> **Note — ASU 2016-14:** The three-class net asset structure (Unrestricted / Temporarily Restricted / Permanently Restricted) was replaced effective fiscal years beginning after December 15, 2017 by a two-class model. These accounts reflect current GAAP. See `CHANGES.md` for full explanation.

---

##### 3100 · Net assets without donor restrictions
| | |
|---|---|
| **Category** | Net Assets |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 27 |
| **Status** | **NEW** (replaces 3010 Unrestricted net assets) |

The residual interest in the organization's assets after deducting liabilities, representing resources that are not subject to donor-imposed restrictions. Includes all accumulated surpluses/deficits available for general operations and board-designated amounts. The closing entry from the income statement posts here unless the board has designated a portion to account 3110.

---

##### 3110 · Board-designated net assets
| | |
|---|---|
| **Category** | Net Assets |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 27 (disclosed separately per ASU 2016-14) |
| **Status** | **NEW** (replaces 3020 Board-designated net assets, 3030 Quasi-endowment) |

A subset of net assets without donor restrictions (account 3100) that the governing board has set aside for a specific purpose by formal resolution — such as an operating reserve, a capital replacement fund, or a quasi-endowment. These remain legally available for general operations but should not be spent without board approval. Must be disclosed on the financial statements or in notes per ASU 2016-14. Transfers to/from this account require a board resolution.

---

##### 3200 · Net assets with donor restrictions
| | |
|---|---|
| **Category** | Net Assets |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 28 |
| **Status** | **NEW** (replaces 3110 Use-restricted + 3120 Time-restricted + 3210 Endowment) |

Net assets subject to donor-imposed restrictions — either purpose/program restrictions, time restrictions, or restrictions in perpetuity (endowment). When restrictions are satisfied, amounts are released to revenue via accounts 6910 or 6930 and transferred to account 3100. Subdivided into 3210, 3220, and 3230 for reporting detail.

---

##### 3210 · Donor-restricted net assets — purpose/program
| | |
|---|---|
| **Category** | Net Assets |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 28 |
| **Status** | **NEW** (replaces 3110 Use-restricted net assets) |

Net assets restricted by the donor for use in a specific program or activity. Recognized when the donor-imposed purpose restriction is satisfied. Release to account 6910 *(Release of donor restrictions — purpose)* when the restricted purpose has been fulfilled.

---

##### 3220 · Donor-restricted net assets — time
| | |
|---|---|
| **Category** | Net Assets |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 28 |
| **Status** | **NEW** (replaces 3120 Time-restricted net assets) |

Net assets restricted by the donor for use in a future period. Release to account 6930 *(Release of donor restrictions — time)* when the stipulated time period arrives or when the restricted amount is appropriated for expenditure.

---

##### 3230 · Donor-restricted net assets — endowment
| | |
|---|---|
| **Category** | Net Assets |
| **Normal Balance** | Credit |
| **Form 990** | Part X, Line 28 |
| **Status** | **NEW** (replaces 3210 Endowment net assets) |

Net assets subject to donor stipulations that the principal be maintained permanently (true endowments). Investment income and appreciation may be available for spending depending on the endowment agreement and applicable state law (typically UPMIFA). Appropriated endowment income is released to account 6910 when spent for the restricted purpose.

---

## Income Statement Accounts (4000–8999)

---

### 4 · Contributions & Support

---

#### Direct Contributions (4000)

---

##### 4010 · Individual / small business contributions
| | |
|---|---|
| **Category** | Contributions |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1f |
| **Status** | Retained |

Used to record cash and noncash donations from individuals and small businesses without an exchange of goods or services. Includes one-time gifts, recurring gifts, and online donations. Unconditional contributions are recognized when received; conditional contributions (with barriers per ASU 2018-08) are deferred to account 2410 until conditions are met.

---

##### 4020 · Corporate contributions
| | |
|---|---|
| **Category** | Contributions |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1f |
| **Status** | Retained |

Used to record corporate charitable gifts that are not in exchange for sponsorship, advertising, or other benefits. If a corporate payment involves a significant exchange element (e.g., naming rights, advertising), evaluate whether it is partly a contribution and partly earned revenue.

---

##### 4070 · Legacies & bequests
| | |
|---|---|
| **Category** | Contributions |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1f |
| **Status** | Retained |

Used to record gifts received through wills or estate distributions. Recognize when the bequest is received or when the amount is reasonably estimable and enforceable (unconditional). Bequest expectancies that remain revocable by the donor are not recognized until received.

---

##### 4075 · Uncollectible pledges — estimated (contra)
| | |
|---|---|
| **Category** | Contributions |
| **Normal Balance** | Debit |
| **Form 990** | Part VIII, Line 1f (offset) |
| **Status** | Retained |

Contra-revenue account for the estimated portion of pledges receivable that will not be collected. Establish an allowance at year-end based on historical collection rates. Reduces the net pledge revenue recognized.

---

#### In-Kind Contributions (4100)

---

##### 4110 · Donated professional services — GAAP
| | |
|---|---|
| **Category** | In-Kind Revenues |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1g |
| **Status** | Retained |

Used to record the fair value of donated professional services that meet GAAP recognition criteria under ASC 958-605: services that (a) create or enhance a nonfinancial asset, or (b) require specialized skills, are provided by someone with those skills, and would otherwise need to be purchased. Common examples: donated legal services, accounting, IT consulting, architecture. Must be offset by a corresponding expense in account 7580.

---

##### 4120 · Donated other services — non-GAAP
| | |
|---|---|
| **Category** | In-Kind Revenues |
| **Normal Balance** | Credit |
| **Form 990** | Not reported as revenue (informational only) |
| **Status** | Retained |

Used to track the estimated value of volunteer services that do not meet GAAP recognition criteria (general volunteer labor). This account is used for internal tracking and program reporting purposes only and should not appear in audited financial statements as recognized revenue. The offsetting entry is to account 7590.

---

##### 4130 · Donated use of facilities
| | |
|---|---|
| **Category** | In-Kind Revenues |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1g |
| **Status** | Retained |

Used to record the fair value of rent-free or below-market facility space provided to the organization by a donor or landlord. Recognize at fair rental value of the space; offset by a corresponding occupancy expense in account 8290.

---

##### 4135 · Donated use of equipment
| | |
|---|---|
| **Category** | In-Kind Revenues |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1g |
| **Status** | **NEW** |

Used to record the fair value of equipment provided to the organization at no cost or below market rate — such as donated vehicles, computers, or office equipment. Recognize at fair rental value; offset by account 8295 *(Donated equipment rental & maintenance)*.

---

##### 4140 · Gifts in kind — goods
| | |
|---|---|
| **Category** | In-Kind Revenues |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1g |
| **Status** | Retained |

Used to record the fair value of donated tangible goods — food, clothing, supplies, or other materials — used directly in programs. Recognize at fair value on the date of receipt; offset by the corresponding expense account when the goods are used.

---

#### Non-Government Grants (4200)

---

##### 4210 · Corporate / business grants
| | |
|---|---|
| **Category** | Grant Revenue — Other |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1f |
| **Status** | Retained |

Used to record grants from corporations or businesses that are charitable in nature (not an exchange for services). Per ASU 2018-08, recognize only when conditions are substantially met. Conditional grants must be held in account 2410 until conditions are overcome.

---

##### 4230 · Foundation / trust grants
| | |
|---|---|
| **Category** | Grant Revenue — Other |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1f |
| **Status** | Retained |

Used to record grants from private foundations, community foundations, and charitable trusts. Apply ASU 2018-08 conditional contribution analysis. If the grant has performance barriers (e.g., must serve X beneficiaries, must incur qualifying costs), hold in account 2410 until conditions are met.

---

##### 4250 · Nonprofit organization grants
| | |
|---|---|
| **Category** | Grant Revenue — Other |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1d |
| **Status** | Retained |

Used to record grants and allocations received from other nonprofit organizations, including federated campaign allocations (e.g., United Way) and grants from affiliated entities.

---

#### Government Grants (4500)

---

##### 4510 · Agency (government) grants — general
| | |
|---|---|
| **Category** | Grant Revenue — Governmental |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1e |
| **Status** | Retained |

Used for government grants that do not fit more specific federal/state/local categories. Apply ASU 2018-08 conditional analysis: most government grants have performance barriers and rights of return, and must be deferred in account 2410 until conditions are met.

---

##### 4520 · Federal grants
| | |
|---|---|
| **Category** | Grant Revenue — Governmental |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1e |
| **Status** | Retained |

Used for grants received directly from federal agencies (e.g., HHS, DOJ, NEA, FEMA). Federal grants almost always have conditional barriers (reporting requirements, cost principles, performance measures). Hold in account 2410 until conditions are substantially met. Single Audit (Uniform Guidance) may apply if federal expenditures exceed $750,000.

---

##### 4530 · State grants
| | |
|---|---|
| **Category** | Grant Revenue — Governmental |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1e |
| **Status** | Retained |

Used for grants received from state government agencies.

---

##### 4540 · Local government grants
| | |
|---|---|
| **Category** | Grant Revenue — Governmental |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1e |
| **Status** | Retained |

Used for grants received from city, county, or other local government entities.

---

### 5 · Earned Revenue & Special Events

---

#### Government Contracts / Fees (5000)

---

##### 5180 · Program service fees
| | |
|---|---|
| **Category** | Program Revenue |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 2 |
| **Status** | Retained |

Used to record fees charged for the delivery of program services — such as client fees, participant fees, sliding-scale payments, or admission fees. This is exchange revenue (an exchange transaction), recognized as services are delivered.

---

##### 5185 · Bad debts — estimated program fees (contra)
| | |
|---|---|
| **Category** | Program Revenue |
| **Normal Balance** | Debit |
| **Form 990** | Part VIII, Line 2 (offset) |
| **Status** | Modified |

Contra-revenue account for the estimated portion of program service fee receivables that will not be collected. Establish an allowance at year-end based on historical collection rates. Reduces net program service revenue.

---

#### Membership Revenue (5200)

---

##### 5210 · Membership dues — individuals
| | |
|---|---|
| **Category** | Member Fees Revenue |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 2 |
| **Status** | Retained |

Used to record membership dues paid by individual members where a benefit of similar value is exchanged (exchange transaction). If dues are primarily charitable contributions with only nominal member benefits, record as contributions (account 4010 or 4020) instead.

---

##### 5220 · Assessments and dues — organizations
| | |
|---|---|
| **Category** | Member Fees Revenue |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 2 |
| **Status** | Retained |

Used to record dues, assessments, or affiliation fees paid by member organizations. Same contribution vs. exchange analysis applies as for 5210.

---

#### Investment Income (5300)

---

##### 5310 · Interest — savings & short-term investments
| | |
|---|---|
| **Category** | Interest Income |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 3 |
| **Status** | Retained |

Used to record interest earned on savings accounts, money market funds, and short-term deposits. Includes interest earned on operating and reserve accounts.

---

#### Inventory / Sales Revenue (5400)

---

##### 5440 · Gross sales — inventory
| | |
|---|---|
| **Category** | Revenue — Sales |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 10a |
| **Status** | Retained |

Used to record gross proceeds from the sale of inventory items. Pair with account 5445 to report gross revenue and cost separately.

---

##### 5445 · Cost of inventory sold
| | |
|---|---|
| **Category** | Revenue — Sales |
| **Normal Balance** | Debit |
| **Form 990** | Part VIII, Line 10b |
| **Status** | Retained |

Used to record the direct cost of inventory items sold. Offset against 5440 to derive net inventory sales margin.

---

#### Other Earned Revenue (5490)

---

##### 5490 · Miscellaneous revenue
| | |
|---|---|
| **Category** | Revenue — Other |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 11e |
| **Status** | Retained |

Used for earned revenue that does not fit any other revenue account — such as parking revenue, sublease income (below the threshold for a dedicated account), or incidental sales. If a revenue type becomes material, create a specific account rather than accumulating in this account.

---

#### Special Events Revenue (5800)

---

##### 5810 · Special events — non-gift revenue
| | |
|---|---|
| **Category** | Special Event Revenue |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 8a |
| **Status** | Retained |

Used to record the gross non-gift portion of special event revenue — the fair market value of what ticket purchasers receive in exchange (meals, entertainment, auction items at FMV). This portion is exchange revenue. The gift portion (amount paid above FMV) is recorded in account 5820. Pair with accounts 5910–5919 to support the Form 990 Part VIII gross/direct cost/net presentation.

---

##### 5820 · Special events — gift revenue
| | |
|---|---|
| **Category** | Special Event Revenue |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 1f (contribution portion) |
| **Status** | Retained |

Used to record the contribution portion of special event proceeds — the amount paid by attendees above the fair market value of what they receive. This is contribution revenue. Record in the period the event occurs.

---

#### Special Event Direct Costs (5900)

> **NEW section in v4.0:** These accounts capture direct costs of special events, enabling proper gross/net reporting on Form 990 Part VIII Lines 8a–8c. They are direct costs only — staff time and overhead allocated to events belongs in functional expense reporting, not here.

---

##### 5910 · Special events — venue & catering
| | |
|---|---|
| **Category** | Special Event Direct Costs |
| **Normal Balance** | Debit |
| **Form 990** | Part VIII, Line 8b |
| **Status** | **NEW** |

Used to record venue rental, catering, food and beverage, table linen, and decoration costs directly attributable to a specific event.

---

##### 5911 · Special events — entertainment & production
| | |
|---|---|
| **Category** | Special Event Direct Costs |
| **Normal Balance** | Debit |
| **Form 990** | Part VIII, Line 8b |
| **Status** | **NEW** |

Used to record performer fees, A/V production, lighting, sound, and other entertainment costs directly attributable to a specific event.

---

##### 5912 · Special events — prizes & awards
| | |
|---|---|
| **Category** | Special Event Direct Costs |
| **Normal Balance** | Debit |
| **Form 990** | Part VIII, Line 8b |
| **Status** | **NEW** |

Used to record the cost of prizes, awards, and items donated or purchased for auction or raffle at a special event.

---

##### 5919 · Special events — other direct costs
| | |
|---|---|
| **Category** | Special Event Direct Costs |
| **Normal Balance** | Debit |
| **Form 990** | Part VIII, Line 8b |
| **Status** | **NEW** |

Used for other direct costs of a specific event not covered by accounts 5910–5912 — such as ticketing platform fees, event insurance, printing, postage, and event-specific marketing.

---

### 6 · Other Revenue & Gains

---

##### 6820 · Unrealized gain (loss) — investments
| | |
|---|---|
| **Category** | Gain/Loss on Investments |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Line 7 |
| **Status** | Retained |

Used to record changes in the fair value of marketable securities and other investments carried at fair value. Unrealized gains are credits; losses are debits.

---

##### 6830 · Gain (loss) on sale of assets
| | |
|---|---|
| **Category** | Gain/Loss on Sale of Assets |
| **Normal Balance** | Credit |
| **Form 990** | Part VIII, Lines 7a–7d, column (ii) Other |
| **Status** | **NEW (v4.2)** |

Used to record the gain or loss when property, equipment, or other non-inventory assets are sold or disposed of: sale proceeds less net book value (cost less accumulated depreciation). Remove the asset and its accumulated depreciation in the same entry. Unrealized changes in investment value belong in 6820, not here.

---

##### 6910 · Release of donor restrictions — purpose/program
| | |
|---|---|
| **Category** | Satisfaction of Restrictions |
| **Normal Balance** | Credit |
| **Form 990** | Not separately reported |
| **Status** | Modified |

Used to record the reclassification of net assets from *with donor restrictions* (account 3210) to *without donor restrictions* (account 3100) when purpose restrictions have been fulfilled. Per ASU 2016-14, this reclassification is presented as a line item on the statement of activities. This account has no cash flow impact — it is a non-cash reclassification entry.

---

##### 6930 · Release of donor restrictions — time
| | |
|---|---|
| **Category** | Satisfaction of Restrictions |
| **Normal Balance** | Credit |
| **Form 990** | Not separately reported |
| **Status** | Modified |

Used to record the reclassification of net assets from *with donor restrictions* (account 3220) to *without donor restrictions* (account 3100) when a time restriction lapses or when amounts are appropriated for expenditure. Non-cash reclassification entry — no cash impact.

---

### 7 · Personnel & Program Expenses

---

#### Grants & Direct Assistance (7000)

---

##### 7010 · Contracts — program-related
| | |
|---|---|
| **Category** | Grants Awarded Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 1 |
| **Status** | Retained |

Used to record payments to subcontractors engaged to deliver program services on behalf of the organization. Distinguish from professional service fees (7540) — these are program delivery contracts, not general services.

---

##### 7020 · Grants to other organizations
| | |
|---|---|
| **Category** | Grants Awarded Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 1 |
| **Status** | Retained |

Used to record grants awarded and paid to other organizations as part of the organization's grantmaking program. Expense is recognized when the grant is unconditionally awarded (conditions, if any, have been met by the grantee).

---

##### 7040 · Awards & grants — individuals
| | |
|---|---|
| **Category** | Grants Awarded Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 2 |
| **Status** | Retained |

Used to record scholarships, fellowships, and other awards paid directly to individuals as part of a formal grant program.

---

##### 7050 · Specific assistance — individuals
| | |
|---|---|
| **Category** | Grants Awarded Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 3 |
| **Status** | Retained |

Used to record direct financial assistance to program beneficiaries — such as emergency funds, housing assistance, or utility payments made on behalf of individuals served.

---

##### 7060 · Benefits paid to or for members
| | |
|---|---|
| **Category** | Grants Awarded Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 4 |
| **Status** | Retained |

Used for member benefit organizations (mutual benefit nonprofits) to record benefits paid to or on behalf of members per the organization's governing documents.

---

#### Salaries & Related (7200)

---

##### 7210 · Officers & directors salaries
| | |
|---|---|
| **Category** | Compensation of Officers |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 5 |
| **Status** | **DEPRECATED — DO NOT USE** |

> ⚠️ **DO NOT USE.** This account has been deprecated from the EBCFO standard build. Recording officer and director compensation in a dedicated GL account allows anyone with P&L access to back into what specific individuals are paid — a material confidentiality risk at organizations where only one or two people hold officer roles.
>
> **Record all employee compensation — including officers, directors, trustees, and key employees — in account 7220 · Salaries & wages.**
>
> The Form 990 Part IX, Line 5 breakout for officer/director compensation is derived from payroll records and the compensation schedule at year-end close, not from this GL account. This account is retained in the documentation as a reference only so that users who encounter it in older builds or source materials know to redirect to 7220.

---

##### 7220 · Salaries & wages
| | |
|---|---|
| **Category** | Salary and Wage Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Lines 5 & 6 |
| **Status** | Modified |

Used to record gross wages and salaries for **all** employees — including officers, directors, trustees, key employees, and all other staff. Includes regular pay, overtime, and bonuses. Do not use a separate account to segregate officer or director compensation (see the deprecation note on account 7210 above).

**Form 990 note:** Part IX Line 5 (officer/director compensation) and Line 6 (all other salaries) are both sourced from this account. The Line 5 figure is derived at year-end from payroll records and the compensation schedule, not from a separate GL account. Ensure your payroll system or year-end workpapers clearly identify officer/director gross compensation for 990 preparation purposes.

---

##### 7230 · Pension / retirement plan contributions
| | |
|---|---|
| **Category** | Benefit Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 8 |
| **Status** | **NEW** |

Used to record the organization's contributions to defined-contribution retirement plans on behalf of employees — such as 401(k) match, 403(b) contributions, SIMPLE IRA contributions, or SEP-IRA contributions. Includes any employer match and discretionary employer contributions. Does not include employee elective deferrals (which are captured in payroll processing as a payroll deduction).

---

##### 7240 · Employee benefits — other
| | |
|---|---|
| **Category** | Benefit Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 9 |
| **Status** | Retained |

Used to record non-pension employee benefits — including health, dental, and vision insurance premiums (employer portion), life and disability insurance, employee assistance programs, and other benefit costs. Does not include payroll taxes (account 7250) or retirement contributions (account 7230).

---

##### 7250 · Payroll taxes
| | |
|---|---|
| **Category** | Payroll Taxes |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 10 |
| **Status** | Retained |

Used to record the employer portion of payroll taxes — FICA (Social Security and Medicare), FUTA, and SUTA. Does not include employee-withheld amounts (which are a payroll liability, not an expense).

---

#### Contract Services (7500)

---

##### 7510 · Fundraising fees
| | |
|---|---|
| **Category** | Professional Services Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 11e |
| **Status** | Retained |

Used to record fees paid to professional fundraising consultants, fundraising firms, or direct mail agencies. Allocate to the Fundraising functional expense category.

---

##### 7520 · Accounting fees
| | |
|---|---|
| **Category** | Legal and Accounting Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 11a |
| **Status** | Retained |

Used to record fees paid to external accountants, auditors, bookkeepers, and payroll processors. Includes audit fees, tax preparation (Form 990), and outsourced accounting services.

---

##### 7530 · Legal fees
| | |
|---|---|
| **Category** | Legal and Accounting Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 11b |
| **Status** | Retained |

Used to record fees paid to outside legal counsel for any purpose — employment, contracts, litigation, governance, or regulatory matters.

---

##### 7540 · Professional fees — other
| | |
|---|---|
| **Category** | Professional Services Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 11d |
| **Status** | Retained |

Used for professional and consulting fees not covered by accounts 7510–7530 — such as HR consultants, management consultants, grant writers, and communications consultants.

---

##### 7550 · Temporary help — contract
| | |
|---|---|
| **Category** | Professional Services Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 11d |
| **Status** | Retained |

Used for fees paid to staffing agencies or placement firms for temporary or contract workers. Distinguish from independent contractor payments (7540) and from employees paid through payroll.

---

##### 7580 · Donated professional services — GAAP (expense)
| | |
|---|---|
| **Category** | In-Kind Expenses |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 11d |
| **Status** | Retained |

The expense offset to account 4110. When donated professional services meeting GAAP criteria are recognized as revenue, a corresponding expense is recorded here. Net effect on the change in net assets is zero; the entry ensures proper functional expense reporting.

---

##### 7590 · Donated other services — non-GAAP (expense)
| | |
|---|---|
| **Category** | In-Kind Expenses |
| **Normal Balance** | Debit |
| **Form 990** | Not reported in audited financials |
| **Status** | Retained |

The expense offset to account 4120. Used for internal tracking of volunteer service value only. Does not appear in audited financial statements as an expense.

---

### 8 · Non-Personnel Expenses

---

#### Office & Communications (8100)

---

##### 8110 · Supplies
| | |
|---|---|
| **Category** | Office Supplies Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for general office supplies — paper, pens, folders, toner, and similar consumables used in administration and programs. Technology hardware below the capitalization threshold belongs in account 8160, not here.

---

##### 8120 · Donated materials & supplies (in-kind)
| | |
|---|---|
| **Category** | In-Kind Expenses |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

The expense offset to account 4140 *(Gifts in kind — goods)*. Records the use or distribution of donated materials at fair value.

---

##### 8130 · Telephone & telecommunications
| | |
|---|---|
| **Category** | Telecommunication Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 15 |
| **Status** | Modified |

Used for telephone, mobile phone, internet service, and VoIP expenses. Includes both landline and mobile service costs. Software-based communication platforms (e.g., Zoom, Teams) whose primary function is communication belong here if the cost is subscription-based; IT infrastructure tools belong in account 8161.

---

##### 8140 · Postage & shipping
| | |
|---|---|
| **Category** | Postage and Delivery Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for postage, courier services, and shipping costs.

---

##### 8150 · Mailing services
| | |
|---|---|
| **Category** | Postage and Delivery Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for third-party mailing services — bulk mail processing, direct mail fulfillment, and mailing list management services.

---

#### Technology (8160)

> **NEW section in v4.0:** See `CHANGES.md` for rationale.

---

##### 8160 · Information technology — hardware
| | |
|---|---|
| **Category** | Information Technology |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | **NEW** |

Used for technology hardware purchased below the organization's capitalization threshold — computers, laptops, tablets, phones, printers, networking equipment, and peripherals. Hardware meeting or exceeding the capitalization threshold should be capitalized to account 1640. Technology repairs and maintenance contracts belong in account 8260.

---

##### 8161 · Information technology — software & subscriptions
| | |
|---|---|
| **Category** | Information Technology |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | **NEW** |

Used for software licenses and SaaS (Software as a Service) subscriptions — including accounting systems, HRIS, CRM, project management tools, cloud storage, cybersecurity, email platforms, and productivity suites. Also includes implementation fees for cloud-hosted systems that are expensed rather than capitalized. Annual prepaid software costs should initially be posted to account 1450 *(Prepaid expenses)* and expensed to 8161 monthly.

---

#### Publications & Printing (8170)

---

##### 8170 · Printing & copying
| | |
|---|---|
| **Category** | Printing and Publications Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for external printing costs — brochures, reports, stationery, forms, and copying services.

---

##### 8180 · Books, subscriptions, references
| | |
|---|---|
| **Category** | Printing and Publications Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for printed or digital publications, trade journals, reference books, and information service subscriptions (distinct from software subscriptions, which belong in 8161).

---

##### 8190 · In-house publications
| | |
|---|---|
| **Category** | Printing and Publications Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for the cost of producing publications created and distributed by the organization — newsletters, annual reports, program guides — excluding printing (8170) and design fees (7540).

---

#### Facility & Equipment (8200)

---

##### 8210 · Rent, parking & other occupancy
| | |
|---|---|
| **Category** | Rent Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 16 |
| **Status** | Retained |

Used for facility lease payments, parking costs, storage unit rent, and other occupancy-related costs. Includes base rent, common area maintenance (CAM) charges, and any pass-through costs billed by the landlord. Under ASC 842 (lease accounting), operating leases create right-of-use assets and lease liabilities on the balance sheet; the expense recognized here is the straight-line operating lease cost.

---

##### 8220 · Utilities
| | |
|---|---|
| **Category** | Utility Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 16 |
| **Status** | Retained |

Used for electricity, gas, water, and sewer costs for occupied facilities.

---

##### 8240 · Personal property taxes
| | |
|---|---|
| **Category** | Taxes and Licenses |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for personal property taxes assessed on equipment, vehicles, or other personal property owned by the organization.

---

##### 8260 · Equipment rental & maintenance
| | |
|---|---|
| **Category** | Repairs and Maintenance Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for equipment rental costs and maintenance/repair expenses for non-technology equipment — copiers, vehicles, office equipment. Technology hardware maintenance contracts belong here; technology software subscriptions belong in account 8161.

---

##### 8270 · Depreciation & amortization
| | |
|---|---|
| **Category** | Depreciation Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 22 |
| **Status** | Retained |

Used to record periodic depreciation of fixed assets and amortization of leasehold improvements. The offsetting credit is to the appropriate accumulated depreciation account (1725, 1745). Must be allocated across functional expense categories.

---

##### 8290 · Donated facilities (in-kind)
| | |
|---|---|
| **Category** | In-Kind Expenses |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 16 |
| **Status** | Retained |

The expense offset to account 4130 *(Donated use of facilities)*. Records the fair rental value of donated facility space used by the organization.

---

##### 8295 · Donated equipment rental & maintenance (in-kind)
| | |
|---|---|
| **Category** | In-Kind Expenses |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | **NEW** |

The expense offset to account 4135 *(Donated use of equipment)*. Records the fair rental value of donated equipment used by the organization.

---

#### Travel & Meetings (8300)

---

##### 8310 · Travel
| | |
|---|---|
| **Category** | Travel Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for all travel costs incurred by employees and authorized volunteers — airfare, rail, mileage reimbursement, lodging, and ground transportation. Does not include conference registration fees (account 8320).

---

##### 8320 · Conferences, conventions & meetings
| | |
|---|---|
| **Category** | Conferences |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for conference and convention registration fees, meeting room rental, and costs directly associated with attending or hosting meetings or conferences.

---

#### Program Supplies (8400)

---

##### 8410 · Program supplies
| | |
|---|---|
| **Category** | Program Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for supplies, materials, and consumables used directly in delivering program services — as distinct from general office supplies (8110). Allocate entirely to the program functional expense category.

---

#### Other Expenses (8500)

---

##### 8510 · Interest — general
| | |
|---|---|
| **Category** | Interest Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 23 |
| **Status** | Retained |

Used for interest expense on loans, lines of credit, mortgages, and capital leases. Report net of any interest capitalized during construction.

---

##### 8520 · Insurance — non-employee related
| | |
|---|---|
| **Category** | Insurance Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for property, liability, directors & officers (D&O), commercial auto, and other non-employee insurance premiums. Employee health, dental, and life insurance belongs in account 7240.

---

##### 8530 · Membership dues — organization
| | |
|---|---|
| **Category** | Dues and Subscriptions Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for dues paid by the organization to trade associations, professional societies, and peer networks. Amounts that are not deductible as a business expense (lobbying portion) should be separately identified per IRS requirements.

---

##### 8540 · Staff development
| | |
|---|---|
| **Category** | Staff Development Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Retained |

Used for employee training, professional development, continuing education, certification fees, and coaching — whether provided in-house or by external providers.

---

##### 8570 · Advertising & marketing
| | |
|---|---|
| **Category** | Advertising and Promotion Expense |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 17 |
| **Status** | Modified |

Used for advertising and marketing costs — including paid digital advertising (social media, search), print advertising, signage, and promotional materials. Includes costs of digital marketing campaigns, sponsored social content, and media buys. Distinguish from public relations consulting (7540) and in-house publication costs (8190).

---

##### 8590 · Other expenses
| | |
|---|---|
| **Category** | Other Expenses |
| **Normal Balance** | Debit |
| **Form 990** | Part IX, Line 24 |
| **Status** | Retained |

Used for expenses that do not fit any other account. If a type of expense accumulates material amounts in this account, consider adding a specific account. Review quarterly to ensure nothing material is being miscoded here.

---

## Activity Coding

Activity (functional) coding is applied as a suffix to revenue and expense account numbers to track functional classifications required for Form 990 Part IX and the statement of functional expenses.

| Code Range | Function | Form 990 |
|---|---|---|
| 100–199 | Program 1 | Part IX, Column (B) |
| 200–299 | Program 2 | Part IX, Column (B) |
| 300–399 | Program 3 | Part IX, Column (B) |
| 400–499 | Program 4 | Part IX, Column (B) |
| 500–599 | Program 5 | Part IX, Column (B) |
| 600–699 | Program 6 | Part IX, Column (B) |
| 700–799 | Program 7 | Part IX, Column (B) |
| 800–899 | Admin / management & general | Part IX, Column (C) |
| 900–999 | Fundraising & development | Part IX, Column (D) |
| 1000–1099 | Cost pools (for allocation) | Allocated |

**Example:** Account `7220-100` = Salaries & wages coded to Program 1. Account `7220-800` = Salaries & wages coded to Management & General.

Each program gets its own block of 100, so sub-codes inside a block can separate projects or sites within that program. Revenue accounts can carry any code — program, management & general, or fundraising.

Cost pools (1000–1099) are the only four-digit codes. They accumulate shared costs before allocation. Allocate and zero out cost pools before period-end close.

---

## Account Index

| Acct | Name | Type | Status |
|---|---|---|---|
| 1010 | Cash in bank — operating | Asset | Retained |
| 1040 | Petty cash | Asset | Retained |
| 1070 | Savings & short-term investments | Asset | Retained |
| 1110 | Accounts receivable | Asset | Retained |
| 1210 | Pledges receivable | Asset | Retained |
| 1240 | Grants receivable | Asset | Retained |
| 1310 | Employee & trustee receivables | Asset | Retained |
| 1410 | Inventories for sale | Asset | Retained |
| 1450 | Prepaid expenses | Asset | Retained |
| 1510 | Marketable securities | Asset | Retained |
| 1610 | Land — operating | Asset | Retained |
| 1620 | Buildings — operating | Asset | Retained |
| 1630 | Leasehold improvements | Asset | Retained |
| 1640 | Furniture, fixtures, & equipment | Asset | Retained |
| 1650 | Vehicles | Asset | Retained |
| 1660 | Construction in progress | Asset | Retained |
| 1725 | Accumulated depreciation — building | Asset | Retained |
| 1745 | Accumulated depreciation — furn, fix, equip | Asset | Retained |
| 2010 | Accounts payable | Liability | Retained |
| 2110 | Accrued payroll | Liability | Retained |
| 2120 | Accrued paid leave | Liability | Retained |
| 2130 | Accrued payroll taxes | Liability | Retained |
| 2150 | Accrued expenses — other | Liability | Retained |
| 2310 | Deferred contract revenue | Liability | Retained |
| 2410 | Conditional contributions — refundable advances | Liability | Modified |
| 2510 | Trustee & employee loans payable | Liability | Retained |
| 2550 | Line of credit | Liability | **NEW (v4.1)** |
| 2560 | Current portion — long-term debt | Liability | **NEW (v4.1)** |
| 2710 | Notes payable — long-term | Liability | **NEW (v4.1)** |
| 2730 | Mortgages payable | Liability | **NEW (v4.1)** |
| 2750 | Finance lease liabilities | Liability | **NEW (v4.1)** |
| 2770 | Long-term liabilities — other | Liability | **NEW (v4.1)** |
| 3100 | Net assets without donor restrictions | Net Assets | **NEW** |
| 3110 | Board-designated net assets | Net Assets | **NEW** |
| 3200 | Net assets with donor restrictions | Net Assets | **NEW** |
| 3210 | Donor-restricted — purpose/program | Net Assets | **NEW** |
| 3220 | Donor-restricted — time | Net Assets | **NEW** |
| 3230 | Donor-restricted — endowment | Net Assets | **NEW** |
| 4010 | Individual / small business contributions | Revenue | Retained |
| 4020 | Corporate contributions | Revenue | Retained |
| 4070 | Legacies & bequests | Revenue | Retained |
| 4075 | Uncollectible pledges — estimated (contra) | Revenue | Retained |
| 4110 | Donated professional services — GAAP | Revenue | Retained |
| 4120 | Donated other services — non-GAAP | Revenue | Retained |
| 4130 | Donated use of facilities | Revenue | Retained |
| 4135 | Donated use of equipment | Revenue | **NEW** |
| 4140 | Gifts in kind — goods | Revenue | Retained |
| 4210 | Corporate / business grants | Revenue | Retained |
| 4230 | Foundation / trust grants | Revenue | Retained |
| 4250 | Nonprofit organization grants | Revenue | Retained |
| 4510 | Agency (government) grants — general | Revenue | Retained |
| 4520 | Federal grants | Revenue | Retained |
| 4530 | State grants | Revenue | Retained |
| 4540 | Local government grants | Revenue | Retained |
| 5180 | Program service fees | Revenue | Retained |
| 5185 | Bad debts — estimated program fees (contra) | Revenue | Modified |
| 5210 | Membership dues — individuals | Revenue | Retained |
| 5220 | Assessments and dues — organizations | Revenue | Retained |
| 5310 | Interest — savings & short-term investments | Revenue | Retained |
| 5440 | Gross sales — inventory | Revenue | Retained |
| 5445 | Cost of inventory sold | Revenue | Retained |
| 5490 | Miscellaneous revenue | Revenue | Retained |
| 5810 | Special events — non-gift revenue | Revenue | Retained |
| 5820 | Special events — gift revenue | Revenue | Retained |
| 5910 | Special events — venue & catering | Expense | **NEW** |
| 5911 | Special events — entertainment & production | Expense | **NEW** |
| 5912 | Special events — prizes & awards | Expense | **NEW** |
| 5919 | Special events — other direct costs | Expense | **NEW** |
| 6820 | Unrealized gain (loss) — investments | Revenue | Retained |
| 6830 | Gain (loss) on sale of assets | Revenue | **NEW (v4.2)** |
| 6910 | Release of donor restrictions — purpose | Revenue | Modified |
| 6930 | Release of donor restrictions — time | Revenue | Modified |
| 7010 | Contracts — program-related | Expense | Retained |
| 7020 | Grants to other organizations | Expense | Retained |
| 7040 | Awards & grants — individuals | Expense | Retained |
| 7050 | Specific assistance — individuals | Expense | Retained |
| 7060 | Benefits paid to or for members | Expense | Retained |
| 7210 | ~~Officers & directors salaries~~ | Expense | **DEPRECATED — DO NOT USE → 7220** |
| 7220 | Salaries & wages | Expense | Modified |
| 7230 | Pension / retirement plan contributions | Expense | **NEW** |
| 7240 | Employee benefits — other | Expense | Retained |
| 7250 | Payroll taxes | Expense | Retained |
| 7510 | Fundraising fees | Expense | Retained |
| 7520 | Accounting fees | Expense | Retained |
| 7530 | Legal fees | Expense | Retained |
| 7540 | Professional fees — other | Expense | Retained |
| 7550 | Temporary help — contract | Expense | Retained |
| 7580 | Donated professional services — GAAP (expense) | Expense | Retained |
| 7590 | Donated other services — non-GAAP (expense) | Expense | Retained |
| 8110 | Supplies | Expense | Retained |
| 8120 | Donated materials & supplies (in-kind) | Expense | Retained |
| 8130 | Telephone & telecommunications | Expense | Modified |
| 8140 | Postage & shipping | Expense | Retained |
| 8150 | Mailing services | Expense | Retained |
| 8160 | Information technology — hardware | Expense | **NEW** |
| 8161 | Information technology — software & subscriptions | Expense | **NEW** |
| 8170 | Printing & copying | Expense | Retained |
| 8180 | Books, subscriptions, references | Expense | Retained |
| 8190 | In-house publications | Expense | Retained |
| 8210 | Rent, parking & other occupancy | Expense | Retained |
| 8220 | Utilities | Expense | Retained |
| 8240 | Personal property taxes | Expense | Retained |
| 8260 | Equipment rental & maintenance | Expense | Retained |
| 8270 | Depreciation & amortization | Expense | Retained |
| 8290 | Donated facilities (in-kind) | Expense | Retained |
| 8295 | Donated equipment rental & maintenance (in-kind) | Expense | **NEW** |
| 8310 | Travel | Expense | Retained |
| 8320 | Conferences, conventions & meetings | Expense | Retained |
| 8410 | Program supplies | Expense | Retained |
| 8510 | Interest — general | Expense | Retained |
| 8520 | Insurance — non-employee related | Expense | Retained |
| 8530 | Membership dues — organization | Expense | Retained |
| 8540 | Staff development | Expense | Retained |
| 8570 | Advertising & marketing | Expense | Modified |
| 8590 | Other expenses | Expense | Retained |

**Total accounts: 114**  
_(92 retained/modified from the EBCFO v3 standard build + 15 new accounts in v4.0 + 6 new debt accounts in v4.1 + 1 new account in v4.2; account 7210 retained in documentation as deprecated reference only — do not build into client COA)_
