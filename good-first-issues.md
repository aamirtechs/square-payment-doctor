# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Warn on mixed currencies

Title: Warn when one export mixes currencies, with per-currency totals

Description: The parser already reads a `Currency` or
`Currency Code` column, but nothing checks it, so an
export spanning a USD and a CAD location silently adds
the two together into one gross sales and net total
that match no bank line in either currency. Add a
`mixed-currency` warning when rows carry more than one
currency code, and break the money totals down per
currency in the text and JSON reports, so each
currency can be reconciled on its own. Files with one
currency or no currency column stay byte-identical to
today.

Difficulty: Easy

Acceptance criteria: a fixture with USD and CAD rows
flags `mixed-currency` naming both codes with their row
counts; the per-currency gross, fees and net total
match a hand sum; the three bundled examples are
unchanged; JSON gains a `per_currency` block only when
a currency column is present; tests cover mixed, single
and missing currency columns.

## 2. Add a second-file diff mode

Title: Add a diff mode comparing two transactions exports

Description: Add a `--diff OLD.csv` flag that compares
two transactions exports by payment id and reports
rows added, rows removed, and payments whose amounts
or deposit id changed between exports. A seller who
exports the same period twice, or compares consecutive
weeks, then answers "what moved and by how much"
without a spreadsheet join, and overlapping exports
stop double counting in silence. The normal audit of
the new file still runs.

Difficulty: Medium

Acceptance criteria: diffing the messy sample against
the clean file lists added and removed payment ids; a
changed net total on a shared id is reported with old
and new values; JSON gains a `diff` block; running
without `--diff` is byte-identical to today; tests
cover added, removed, changed and unchanged.

## 3. Reconcile against a bank statement CSV

Title: Match deposit batches against a bank statement export

Description: The summary already prints the net total
per deposit id, ready to match the bank line, but the
matching is still manual. Accept a bank statement CSV
with a `--statement BANK.csv` flag (date and amount
columns detected by alias) and check each deposit
batch against it: every batch net total should appear
as a bank credit within a few days of its deposit
date, and every Square-looking bank credit should
explain itself by a batch. No new dependencies and no
network.

Difficulty: Medium

Acceptance criteria: a statement fixture missing one
batch credit flags that deposit id with its net total;
a matching statement stays quiet; a bank credit with
no batch is reported; running without `--statement`
is byte-identical to today; tests cover the match,
the missing credit and the unexplained credit.

## 4. Break fees and tips down by location and source

Title: Report per-location and per-source fee share and tip rate

Description: The summary ranks locations by risk and
flags a single sale whose fee rate sits far from the
file median, but it never shows the full per-location
money table, so the location keying in every card (and
paying the higher keyed-in rate on every sale) hides
behind a healthy store total. Report per location and
per source: sales, gross sales, total collected, fees,
fee share, tips, tip rate and net total, in the text
and JSON reports, ranked by fee share descending so
the most expensive location prints first.

Difficulty: Easy

Acceptance criteria: a fixture with two locations
reports the exact per-location numbers; the three
bundled examples report their tables with numbers
matching a hand sum; JSON gains fee share and tip rate
on the existing `per_location` and `per_source`
blocks; tests cover the two-location fixture and a
location with refunds only.
