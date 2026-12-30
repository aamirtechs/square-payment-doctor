# square-payment-doctor

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/aamirtechs/square-payment-doctor/blob/main/LICENSE) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/aamirtechs/square-payment-doctor/issues)

A zero-dependency Python CLI that audits a Square
transactions CSV offline. Every Square seller knows
the deposit never equals gross sales, because fees,
tips, tax, discounts and refunds sit in between, and
the money cells so often arrive as text with currency
symbols inside them that spreadsheet sums return zero.
What nobody notices until the bookkeeper reconciles
the period is the row where the math itself is broken:
net sales that do not follow from gross plus
discounts, a total collected that is not net sales
plus tax plus tip, a net total that is not total
collected plus fees, a fee written positive, the same
payment recorded twice by overlapping exports, or a
deposit batch whose net total will never match the
bank line. Square shows the transactions as recorded.
This tool audits the file itself for those
contradictions, row by row, to the cent.

It runs on your own machine, in CI, or inside a
reconciliation script, with no account, no API token
and no network. No sales data leaves the machine,
which matters when the file carries every sale, tip
and location the business took in a period.

Money is Decimal end to end, never float, so a one
cent difference is a real cent and not rounding noise.

## Try it in your browser

No install needed:
[aamirtechs.github.io/square-payment-doctor](https://aamirtechs.github.io/square-payment-doctor/)
runs the same audit 100% in your browser, with the
bundled sample loaded. Nothing is uploaded.

## Install

Requires Python 3.9 or newer. No dependencies beyond
the standard library.

```bash
pip install square-payment-doctor
```

Or run it straight from the source checkout:

```bash
python3 square_payment_doctor.py examples/sample.csv --as-of 2026-12-23
```

## Input

The Square transactions CSV from the Dashboard
(Reports or Transactions, Export), one row per payment
or refund. Column sets vary by country and product, so
headers are detected by alias: the transactions shape
(`Date`, `Time`, `Time Zone`, `Category`, `Item`,
`Qty`, `Gross Sales`, `Discounts`, `Net Sales`, `Tax`,
`Tip`, `Total Collected`, `Source`, `Card Brand`,
`Fees`, `Net Total`, `Location`, `Dining Option`,
`Payment ID`) and the reconciliation variant that adds
`Transaction ID`, `Event Type`, `Deposit ID` and
`Deposit Date` are both read. The delimiter is
auto-detected from the header (comma, tab, semicolon
or pipe), so a spreadsheet copy saved in another
locale works too. The required columns are
`Gross Sales` plus at least one of `Net Sales`,
`Total Collected`, `Net Total`, `Payment ID` or
`Date`; a file without them is rejected with exit 2.
A missing core column (date, gross sales, net sales,
total collected, fees, net total, or any id column) is
reported as a `missing-column` warning naming the
aliases tried, and the checks that need it switch off
instead of flagging every row. Extra columns are
ignored, so the full export works as-is.

Header matching is case-insensitive, and underscores,
hyphens and parentheses fold to spaces, so
`Gross Sales`, `gross_sales` and `Gross` all match,
and likewise `Qty` and `Quantity`, `Fees` and `Fee`,
`Deposit ID` and `Payout ID`.

Money math, as Square writes it: discounts and fees
are negative.

```text
Net Sales       = Gross Sales + Discounts
Total Collected = Net Sales + Tax + Tip
Net Total       = Total Collected + Fees
```

A refund row (Event Type or Category reading refund)
runs the same equations with negative amounts and a
positive fee credit. Blank discounts, tax and tip read
as zero in the equations. Amounts accept plain
numbers, thousands commas, a leading or trailing
currency symbol or code (including the sign before the
symbol, `-$12.34`), a trailing minus, accounting
parentheses, and the European decimal comma form
(1.234,56) that semicolon locale exports produce.
Dates accept ISO 8601 with or without a timezone,
Square's US form (slash dates read month first), the
separate Date and Time columns combined, and a few
common export forms. The Time Zone column is read and
reported but not applied, because the checks work at
day level.

Future transaction dates are judged as of now by
default. `--as-of YYYY-MM-DD` pins the audit date,
which is how the bundled examples are run below so
their numbers never drift.

## Usage

```bash
# Audit a transactions export (exit 1 if any error is found)
python3 square_payment_doctor.py transactions.csv

# CI gate: fail on warnings too
python3 square_payment_doctor.py transactions.csv --strict

# Allow five cents of drift before a money equation is flagged
python3 square_payment_doctor.py transactions.csv --tolerance 0.05

# Machine-readable findings for a fixing spreadsheet
python3 square_payment_doctor.py transactions.csv --format csv --out findings.csv
python3 square_payment_doctor.py transactions.csv --json

# Read from stdin
cat transactions.csv | python3 square_payment_doctor.py -
```

| Flag | Default | Meaning |
| --- | --- | --- |
| `transactions_file` | required | Transactions export path, or `-` for stdin |
| `--statement BANK.csv` | off | Match positive deposit totals to bank credits |
| `--format text\|json\|csv` | `text` | Report format; csv is one finding per row |
| `--json` | off | Shortcut for `--format json` |
| `--check` | off | CI gate: exit 1 when any error is found |
| `--strict` | off | Exit 1 on warnings as well as errors |
| `--fail-on error\|warning\|never` | `error` | Fail level; `--strict` and `--check` override it |
| `--tolerance AMOUNT` | `0.01` | Money difference allowed before a money equation mismatch is flagged |
| `--fee-rate-tolerance FRACTION` | `0.02` | Effective fee rate distance from the file median, as a fraction, before a card sale is flagged |
| `--tip-rate-max FRACTION` | `0.50` | Tip as a share of net sales above which a sale is flagged |
| `--outlier-days N` | `92` | Days from the file median date after which a row date is flagged as outside the export range |
| `--as-of YYYY-MM-DD` | now | Judge future dates as of this date |
| `--verbose` | off | Show every finding, not just examples |
| `--max-examples N` | `5` | Example findings per check code in text mode |
| `--out FILE` | stdout | Write the report to a file |

Exit codes: 0 clean at the fail level, 1 findings at
or above the fail level, 2 file or usage error
(missing file, or no gross sales column, so the file
is not a transactions export).

### Match deposits to a bank statement

```bash
python3 square_payment_doctor.py examples/clean.csv --statement examples/statement-missing.csv
```

This example flags `DEP-2` for a missing credit of `9.29`.
The unrelated transfer for that amount does not count.

Use one currency and a UTF-8 statement covering the
deposit dates plus three days on either side. Supply a
date (e.g. `Posting Date` or `Date`) and a signed
`Amount` or positive `Credit Amount` column. With a
`Description`, `Memo` or similar column, only credits
labelled `Square`, `SquareUp` or `SQ *` in any of these
columns are considered. Without one, filter the file to
Square first. The report uses
statement line numbers and omits bank memos.

A credit must equal the batch net exactly and fall within
three calendar days of any recorded date for that deposit.
Each line can cover only one batch. Equal amounts in
overlapping windows can have several valid pairings.
Check the original records before deciding which payment
a credit represents. Zero and negative totals need no
credit. Missing credits, unexplained credits and batches
without the required data produce warnings. Use
`--strict` to fail on warnings.

## Example

Real output from the bundled messy sample
(`examples/sample.csv`, 32 data rows, one of them
malformed, so 31 rows), first 45 lines:

```text
square-payment-doctor 1.0.0
Rows: 31  Payments: 29  Sales: 26  Refunds: 2  Locations: 1  Deposits: 9
Audit date: 2026-12-23 00:00  Tolerance: 0.01
Health score: 39/100
Errors: 16  Warnings: 15
Gross sales: 443.23  Discounts: -20.00  Net sales: 418.23
Tax: 35.86  Tips: 52.50  Total collected: 521.19
Fees: -29.93  Net total: 495.32  Refunds: 102.77
Fee share: 5.5% of total collected on sales  Refund rate: 18.3% of gross sales
Dates: 2026-03-01 to 2026-12-28
Time zones: CST x30, EST x1

Sources:
  card                     29
  cash                     2
Locations:
  Downtown                 30
  (blank)                  1

Deposit batches (net total per deposit, ready to match the bank line):
deposit            rows deposit date        gross         fees    net total
DEP-21                5 2026-12-02,2026-12-03       120.00        -4.36       144.24
DEP-22                4 2026-12-04,2026-12-05       130.00        -2.08       139.18
DEP-23                4 2026-12-06,2026-12-07        30.00        -7.74        21.66
DEP-24                4 2026-12-08,2026-12-09       -56.77         1.49       -55.82
DEP-25                3 2026-12-10,2026-12-11        50.00        -1.54        45.96
DEP-26                4 2026-12-12,2026-12-13        37.00        -2.15        52.61
DEP-27                3 2026-12-14,2026-12-15,2026-12-16        59.00       -10.91        60.21
DEP-28                1 2026-12-29          24.00        -0.85        28.07
DEP-OLD               1 2026-03-02          22.00        -0.80        25.96

Monthly summary:
month      rows        gross    net sales          tax         fees    net total    fee %
2026-03       1        22.00        22.00         1.76        -0.80        25.96      3.0
2026-12      29       407.23       382.23        32.98       -28.58       452.79      5.7

Per-location health table (riskiest first):
location                   rows        gross    net total errors warnings score risk  
Downtown                     30       431.23       481.34     15       13   189 HIGH  
(blank)                       1        12.00        13.98      0        1     3 LOW   

Findings by code:
  fee-rate-outlier x3
  malformed-row x1
  net-sales-mismatch x1
```

Every finding then prints grouped by code, with the
payment id it belongs to and what is wrong. The sample
exits 1. Its 16 errors and 15 warnings cover nearly
every check in the tool: each of the three money
equations broken once, a positive fee on a sale, a
duplicate payment id, an exact duplicate row under a
different id, a negative gross on a row not marked as
a refund, a zero quantity, a deposit date before the
transaction date, an unreadable gross and a missing
net sales amount, a missing payment id, a missing
date, a future dated sale, a fee larger than the
total collected, and a malformed row, plus warnings
for three fee rate outliers against the file median, a
refund matching no sale amount in the file, a missing
location, mixed time zones, a March date in a December
export, a tip at 67 percent of net sales, tax on zero
net sales, a cash sale carrying fees, a card sale
carrying none, a positive discount, a zero amount row,
a missing deposit id, and a deposit batch that nets
negative.

The other bundled examples:

* `examples/clean.csv`: 8 rows, 0 errors, 0 warnings,
  health 100/100, exit 0. Seven sales across two
  locations and three deposit batches, one full refund
  with its fee credit, cash and card rows, all three
  money equations holding to the cent.
* `examples/warnings-only.csv`: 9 rows, 0 errors, 7
  warnings (a fee rate outlier, a refund matching no
  sale in the file, a missing location, mixed time
  zones, a tip rate outlier, a card sale with zero
  fees, and a deposit batch netting negative), health
  85/100, exit 0 by default and exit 1 with `--strict`.

## What it checks

Errors:

* `net-sales-mismatch`: gross sales plus discounts do
  not equal net sales within `--tolerance`.
* `total-collected-mismatch`: net sales plus tax plus
  tip do not equal total collected.
* `net-total-mismatch`: total collected plus fees do
  not equal net total, the amount that should reach
  the bank.
* `positive-fee`: fees written positive on a sale,
  where Square writes them negative; a sign flip
  inflates the net total by twice the fee. A positive
  fee on a refund is the normal credit and stays
  quiet.
* `duplicate-payment-id`, `duplicate-transaction-id`:
  the same id recorded again, double counting its
  money.
* `duplicate-row`: an exact copy of an earlier row
  (same date, time, item, quantity, amounts, source
  and location) under a different id, the shape of an
  overlapping export.
* `negative-gross-not-refund`: negative gross sales on
  a row not marked as a refund.
* `invalid-qty`: zero, negative or unreadable quantity
  on a sale.
* `fee-exceeds-total`: fees larger than the total
  collected, so the sale deposits negative.
* `deposit-before-transaction`: a deposit date earlier
  than the transaction date, so the row sits in the
  wrong deposit batch.
* `missing-payment-id`: a money row with no payment or
  transaction id (a warning on a zero row).
* `future-date`: a transaction date after the audit
  date.
* `missing-date`, `invalid-date`: a row with no date,
  or a date that does not parse.
* `invalid-amount`, `missing-amount`: a money cell
  that is not readable, or a row with no gross sales,
  net sales, total collected or net total.
* `malformed-row`: more or fewer cells than the
  header, the sign of a shifted column. The row is
  skipped and reported.

Warnings:

* `missing-column`: a core column absent from the
  header, with the aliases tried listed; its checks
  switch off.
* `fee-rate-outlier`: a card sale whose effective fee
  rate (fees as a share of total collected) sits far
  from the file median across at least five card
  sales, by more than the larger of
  `--fee-rate-tolerance` and three quarters of the
  median. Both directions flag: a near-zero fee on a
  card sale is as suspicious as a doubled one.
* `refund-no-original`: a refund whose amount matches
  no sale gross or total collected in the file. It may
  sit in an earlier export, but check the refund was
  not recorded twice.
* `cash-with-fees`: a cash sale carrying processing
  fees. `card-zero-fee`: a card sale carrying none.
* `tip-rate-outlier`: a tip over `--tip-rate-max` of
  net sales. `tax-on-zero-net`: tax on zero net sales.
* `positive-discount`, `negative-tax`, `negative-tip`,
  `negative-net-sales`, `refund-positive-gross`: sign
  conventions running the wrong way on a sale or
  refund.
* `missing-location`: a row with no location while
  other rows carry one, which skews per-location
  totals. `missing-deposit-id`: the same for deposit
  batches. `missing-qty`, `missing-fee`: gaps that
  stop a row being counted or checked.
* `mixed-time-zone`: more than one time zone in one
  file, shifting day boundaries between rows.
* `date-outlier`: a date more than `--outlier-days`
  from the file median date, usually a wrong export
  range.
* `negative-deposit-batch`: a deposit batch whose net
  total is negative, so refunds exceed its sales and
  the bank line will be a debit or a held deposit.
* `invalid-deposit-date`, `zero-amount-row`: data
  quality gaps that stop a row being matched to a bank
  line.

The summary also prints row, payment, sale, refund,
location and deposit counts, the money totals (gross
sales, discounts, net sales, tax, tips, total
collected, fees as signed, net total, refunds), fee
share of total collected on sales, refund rate of
gross sales, the date range, time zone, source,
location, card brand and event type breakdowns, a
deposit batch table (rows, deposit dates, gross, fees
and net total per deposit id, ready to match the bank
line), a monthly summary, a per-location health table
ranked riskiest first (risk score 10 per error and 3
per warning; HIGH at 20 or more, MEDIUM at 6 or more),
and findings by code. In JSON, money totals are exact
two place strings, never floats.

## Health score

```text
health = max(0, 100 - (100 * errors + 20 * warnings) // rows)
```

One error per row scores 0. A clean file scores 100.
The score is a triage number for comparing export
periods over time, not a grade.

## Judgment calls

* A refund matching no sale amount in the file is a
  warning, not an error, because the original sale
  often sits in the previous export. Square exports
  carry no reference id tying a refund to its sale in
  this shape, so the match is by amount: gross against
  gross, or total collected against total collected.
* The fee rate check judges against the file's own
  median rather than a published schedule, because
  Square pricing varies by country, product and entry
  mode (tapped, keyed in, online). The file knows its
  own normal; a row far from it is the finding. Cash
  rows and refunds never enter the median.
* Blank discounts, tax and tip read as zero in the
  money equations, because Square writes blanks there
  on plain sales. Blank gross, net sales, total
  collected or net total is an error, because the row
  then cannot be reconciled at all.
* A missing location or deposit id is judged only when
  other rows carry one. A single-location export with
  no locations at all gets no noise; a multi-location
  export gets its gaps named.
* Thresholds are strict: a mismatch of exactly the
  tolerance is not flagged, and a tip exactly at the
  maximum share is not flagged. All thresholds are
  flags.
* Optional columns that are absent entirely switch
  their checks off, and a missing core column is one
  file-level warning naming the aliases tried, not a
  finding per row.
* The audit date defaults to now, and `--as-of` pins
  it, so an old export can be re-audited later with the
  same answer.

## Development

```bash
python3 -m unittest discover -s tests
```

165 tests, zero dependencies. Examples live in
`examples/` and are covered by the test suite, so the
numbers in this README cannot drift silently.

## License

MIT. Copyright (c) 2026 Amir Hussain.
