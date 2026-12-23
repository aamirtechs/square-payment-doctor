# Changelog

## 1.0.0 - 2026-12-23

Initial release.

* Offline audit of one Square transactions CSV, in
  either shape Square ships (the transactions export,
  or the reconciliation variant carrying transaction
  id, event type, deposit id and deposit date),
  delimiter auto-detected from the header (comma, tab,
  semicolon or pipe). The gross sales column plus one
  of net sales, total collected, net total, payment id
  or date is required; a file without them is rejected
  with exit 2. A missing core column is one file-level
  warning naming the aliases tried, and its checks
  switch off. Header matching is case-insensitive and
  folds underscores, hyphens and parentheses to spaces.
* Money is Decimal end to end. Amounts accept thousands
  commas, currency symbols and codes on either side
  (including a sign before the symbol), trailing minus,
  accounting parentheses and the European decimal comma
  form, because Square money cells so often arrive as
  text that spreadsheet sums return zero. Dates accept
  ISO 8601, Square US slash dates read month first, the
  separate Date and Time columns combined, and common
  export forms.
* Money math as Square writes it, discounts and fees
  negative: net sales equals gross sales plus
  discounts, total collected equals net sales plus tax
  plus tip, net total equals total collected plus
  fees. Refund rows run the same equations negative
  with a positive fee credit. Blank discounts, tax and
  tip read as zero.
* Errors: any of the three money equations broken
  beyond tolerance, fees written positive on a sale,
  duplicate payment or transaction ids, exact duplicate
  rows under different ids, negative gross on a row not
  marked as a refund, zero, negative or unreadable
  quantity on a sale, fees larger than the total
  collected, a deposit date before the transaction
  date, missing payment id on a money row, future
  dates, missing or invalid dates, invalid or missing
  amounts, malformed rows.
* Warnings: missing core columns with aliases listed,
  effective fee rate outliers against the file median
  across card sales, refunds matching no sale amount in
  the file, cash sales carrying card fees and card
  sales carrying none, tip rate outliers, tax on zero
  net sales, sign conventions running the wrong way
  (positive discount, negative tax or tip, negative
  net sales, refund with positive gross), missing
  location, deposit id, quantity or fee where other
  rows carry them, mixed time zones, dates far outside
  the export range, deposit batches netting negative,
  invalid deposit dates and zero amount rows.
* Report: row, payment, sale, refund, location and
  deposit counts, gross sales, discounts, net sales,
  tax, tips, total collected, fees as signed, net
  total, refunds, fee share and refund rate, date
  range, time zone, source, location, card brand and
  event type breakdowns, deposit batch table with net
  total per deposit ready to match the bank line,
  monthly summary, per-location health table ranked
  riskiest first, findings by code, findings grouped
  by code. JSON money totals are exact two place
  strings.
* Flags: `--format text|json|csv`, `--json`, `--check`,
  `--strict`, `--fail-on error|warning|never`,
  `--tolerance`, `--fee-rate-tolerance`,
  `--tip-rate-max`, `--outlier-days`, `--as-of`,
  `--verbose`, `--max-examples`, `--out`. Exit codes 0
  clean at the fail level, 1 findings at or above it,
  2 file or usage error.
* Examples: `examples/clean.csv` (8 rows, health 100,
  exit 0), `examples/warnings-only.csv` (9 rows, 0
  errors, 7 warnings, health 85, exit 0 by default and
  1 with `--strict`), `examples/sample.csv` (32 data
  rows, one malformed, 31 rows, 16 errors, 15
  warnings, health 39, exit 1), all run with
  `--as-of 2026-12-23`.
* Judgment calls: a refund matching no sale amount is a
  warning because the original may sit in an earlier
  export, and the match is by amount since this export
  shape carries no reference id; the fee rate check
  judges against the file median rather than a
  published schedule because Square pricing varies by
  country, product and entry mode; blank discounts,
  tax and tip read as zero while blank core amounts
  are errors; a missing location or deposit id is
  judged only when other rows carry one; thresholds
  are strict, exactly at the limit is not flagged.
* Browser demo: `index.html` runs the same audit 100
  percent in the browser with the messy sample
  preloaded and `--as-of 2026-12-23`, matching the CLI
  output byte for byte on the bundled examples. No
  network requests, nothing uploaded.
* Zero dependencies, Python 3.9 or newer. 157 tests.
