# Unified Chart of Accounts for Nonprofits (UCOA v4)

A modernized **Unified Chart of Accounts** for 501(c)(3) organizations — 114 accounts, each with plain-language guidance on what belongs in it, current-GAAP treatment (ASU 2016-14, ASU 2018-08, ASC 842), and cross-references to the current Form 990.

**Browse it:** https://EBCFO.github.io/nonprofit-ucoa/ — searchable, filterable, no download needed.

Maintained by [EBCFO](https://ebcfo.com), a firm providing integrated financial management for nonprofit organizations.

## Why this exists

The original UCOA was published by the California Association of Nonprofits (CAN) and the National Center for Charitable Statistics (NCCS) and last updated as **v3.0 in 2002**. Since then, FASB rewrote nonprofit financial statement presentation (ASU 2016-14) and contribution accounting (ASU 2018-08), the IRS completely redesigned the Form 990 (2008), and nonprofit operations changed — technology is now a core operating cost and special events carry real direct costs.

Version 4 is a **targeted modernization, not a replacement**. The account numbering scheme, the balance-sheet (1000–3999) / income-statement (4000–8999) split, and the activity-coding framework are all preserved from v3.0. What changed:

- Net assets restructured to the ASU 2016-14 two-class model
- Conditional contribution liabilities per ASU 2018-08
- All Form 990 cross-references updated to the current form
- Technology accounts (8160, 8161) and special-event direct cost accounts (5910–5919) added
- Every account description reviewed and rewritten in plain language
- **v4.1** adds six debt accounts (2550–2770) to the standard build and fixes the 2510 Form 990 reference
- **v4.2** realigns the activity code ranges to EBCFO practice (M&G 800s, fundraising 900s, cost pools 1000–1099) and adds 6830 Gain (loss) on sale of assets

The full rationale for every change is in [CHANGES.md](CHANGES.md).

## What's in this repository

| File | What it is |
|---|---|
| [`UCOA-v4.md`](UCOA-v4.md) | The full standard — every account with description, category, normal balance, Form 990 reference, and status |
| [`CHANGES.md`](CHANGES.md) | Rationale for every change from UCOA v3.0, with the accounting standards that drove each |
| [`data/ucoa-v4.csv`](data/ucoa-v4.csv) / [`data/ucoa-v4.json`](data/ucoa-v4.json) | The account list in machine-readable form, for import into accounting systems or tooling |
| [`docs/`](docs/) | Source for the website (GitHub Pages) |

## Using it

Use it as-is, adapt it for your organization, or use it as the starting point for a client implementation. Account numbering is kept consistent with UCOA v3.0 wherever possible, so organizations already on the UCOA can compare across versions.

One caution: account **7210** (Officers & directors salaries) is documented for reference but deprecated — record all salaries in 7220 and identify officer compensation through payroll reporting instead.

This chart of accounts is general guidance, not accounting, tax, or legal advice for any specific organization. Confirm treatment with your CPA or auditor.

## Attribution & license

This work is © 2026 [EBCFO](https://ebcfo.com) and licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). You are free to use, share, and adapt it — including commercially — as long as you credit EBCFO and link back to this repository.

It is derived from the **Unified Chart of Accounts v3.0** (2002), © California Association of Nonprofits (CAN) and the National Center for Charitable Statistics (NCCS), which was made freely available to the nonprofit community. This project is not affiliated with or endorsed by CAN (now [CalNonprofits](https://calnonprofits.org)) or NCCS (now at the [Urban Institute](https://nccs.urban.org)). The original v3.0 document is not redistributed here.

## Contributing

Spotted an error, a missing account, or a Form 990 reference that's gone stale? Open an issue. Versioned changes to the standard itself go through EBCFO's internal review before release.
