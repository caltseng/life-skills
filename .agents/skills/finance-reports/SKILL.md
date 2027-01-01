---
name: finance-reports
description: Build or refresh a private finance workbook from Monarch Money transaction and optional balance history exports, reconcile cash flow and net worth, and render optional private HTML summaries. Use for spending, income, cash-flow or net-worth reports that need a repeatable refresh.
---

# Finance reports

Use the user's existing private spreadsheet or create one in an authorized private destination. The workbook holds authoritative inputs, calculations, import history and report values. Keep exports, credentials, workbooks, backups and reports outside the public repository. Verify destination access before copying private data and preserve existing workbook permissions, formulas and user edits.

Map these roles onto an existing workbook's sheets, or create one sheet per role in a new workbook:

| Role | Holds |
| --- | --- |
| Imports | One row per batch: source, fingerprint, retrieval time, scope, coverage, status |
| Raw records | Literal source rows with batch and row locator, disposition and ledger ID or unresolved group |
| Ledger | One row per active or superseded transaction with a stable ledger ID and normalized values |
| Balances | Dated account balance observations with source locators |
| Accounts | Private account key, type, currency, sign convention and reporting inclusion |
| Overrides | User decisions by ledger ID or account key |
| Reconciliation | Per-batch and per-period counts, totals, variances and verified status |
| Summary | Saved report values by period and currency, calculated from the sheets above |

## Obtain data

Use an already authorized connector if it documents the needed read operations. Otherwise use supplied CSVs or the user's authorized signed-in Monarch web session. If access is missing, ask the user to export CSVs and supply them through an agreed private channel. Keep Monarch read-only: download only, and never import, edit, recategorize or delete there. Never extract or store credentials. Menu labels can change, so check the current [Monarch export documentation](https://help.monarch.com/hc/en-us/articles/15526600975764-Downloading-Transaction-or-Account-History) if the paths below do not match, and use the website because downloads may be unavailable in the mobile app.

- For all transactions, use **Settings → Data → Download transactions**. For a bounded export, use **Transactions → Summary → Download CSV** and record active filters and date ranges. Downloads may be capped (10,000 transactions has been reported), so split large histories by date or account and treat a suspiciously round row count or a missing early period as truncation until checked.
- For one account, open it under **Accounts → Edit** and select the transaction or balance history download. For balances across selected accounts, use **Settings → Data → Download account balances**.
- Record requested and observed coverage by account, period, filter and currency. Inspect actual headers and verify dates, decimal separators, signs and account mapping before converting. Preserve originals alongside normalized values. Import source text literally to prevent formula execution.

## Refresh and reconcile

1. **Stage each import.** Record batch ID, source type, private locator, file fingerprint or connector snapshot reference, retrieval time, coverage and field mapping. Preserve an immutable private source copy or extract. Identify each raw record by batch and CSV row number or connector locator, plus any source ID. A repeat of the same file and scope leaves the active ledger unchanged. Recover any interrupted batch before retrying.
2. **Match before appending.** Prefer a stable transaction ID scoped to its source, such as the ID column in Monarch exports that include one. If either side lacks an ID from the same source, compare normalized account, date, signed amount, currency and original statement descriptors (merchant, category, tags and notes are editable in Monarch, so a change there is a correction, not a new transaction) within overlapping coverage. Preserve multiplicity by matching occurrences one-to-one. After a confirmed one-to-one match, record the new source ID on the existing ledger record instead of appending a row. Equal counts of identical rows in comparable complete slices can carry forward the group of existing ledger IDs. Preserve separate ledger records for legitimate identical purchases. Review ambiguous matches and count or field changes that could be additions, edits or removals. Preserve links from each raw record to its ledger ID, or to its unresolved group if individual identity is ambiguous. Absence alone does not establish deletion. Preserve evidence of corrections and supersessions. Check pending versus posted and split versus parent relationships before counting.
3. **Apply durable overrides.** Store user decisions separately by stable ledger ID or private account key, with field, value and provenance. Apply after source normalization. Preserve categories, transfer decisions and report exclusions through refreshes. Flag conflicts, orphaned overrides and any ambiguity about which record should inherit an override. Resolve identity explicitly before moving an override.
4. **Reconcile and save.** Account for every raw row and parsed signed amount by batch, account and currency across new, matched, corrected, excluded, unresolved and rejected dispositions. Count parse failures with unknown amounts separately. Compare active ledger counts and totals against comparable source coverage where available. Bridge signed ledger totals to report totals with explicit adjustments for transfers, exclusions and unresolved amounts. Surface variances and withhold verified status from affected totals. Stage writes apart from the last verified summary, recheck for concurrent edits, and use an atomic update or a recoverable checkpoint with retry-safe writes. Recalculate and read back saved values before marking summaries verified.

## Summarize cash flow and balances

- Show inflows, gross outflows, refunds or reversals, and net cash flow by period and currency. Label the reporting basis and coverage. Exclude evidenced internal transfers and card repayments from income and spending, preserving their ledger legs. Classify third-party payments by purpose. Show ambiguous movements and their amounts as unresolved. Count the split children or the parent once and reconcile the split amounts to the parent.
- If balances are available, key observations by account, effective date and currency, with source locators. Collapse identical repeats and review conflicting values before superseding a snapshot. Calculate assets less liabilities using verified signs, a consistent account set and aligned observation dates. Label any approved carry-forward with its observation date and staleness. Show missing accounts or dates and label partial totals or omit unsupported net worth. Keep currencies separate unless the conversion basis, rates and dates are documented.

## Render optional HTML

When requested, render a self-contained HTML file at the private destination using the workbook's saved, verified summary values. Include period, currencies, refresh date or revision, coverage and material caveats. Escape workbook text and use inline styling and charts with no remote dependencies. Omit raw rows, source locators and private identifiers by default. Compare display values to the saved summary. Publishing and sharing require separate authorization.

## Synthetic refresh check

Start with a synthetic USD export covering two accounts. It has +1,000 pay into checking, two legitimate cafe purchases of −20 each on the card with identical exported fields, a card purchase of −80, and an internal card payment with legs of −80 from checking and +80 on the card. Omit source IDs from this first export. Add a category override to the card purchase. Refresh with a comparable overlapping export containing those six rows and a +10 cafe refund on the card, now with a source ID on every row, then import that same refresh again.

Expect seven active rows, two cafe purchases, the preserved override and an 890 USD signed ledger total. Confirm overlap evidence retains the original ledger IDs and that matched records gain the new source IDs, with the identical cafe pair linked as a group if individual identity is ambiguous. The cash-flow summary has 1,000 income, 120 gross spending, 10 refunds and 890 net cash flow. The internal legs contribute zero to income and spending. If a later overlapping slice contains only one of the identical cafe rows, surface the discrepancy and withhold verification for the affected period pending review.

For the same reporting date, use 500 USD in cash assets and a 100 USD card liability. Expect 400 USD net worth after importing the snapshots and after an identical refresh. With the liability observation missing for a later date, show the coverage gap and withhold complete net worth for that date. If rendering HTML, confirm displayed values match the verified workbook and the file has no transaction rows or remote dependencies.
