When XBRL carries nothing, the filing's own HTML tables are parsed. This is the
second of three tiers — XBRL first, then HTML, then [IR](IR-Supplements).


`pandas.read_html` over the primary document, with tables located by the
caption printed above them and rows by matching *labels* rather than position
(table ordering is not stable across banks or years). Three notes:

- Filings are fetched as **bytes**: inline-XBRL documents open with an XML
  declaration, and lxml refuses a `str` carrying one.
- `read_html` cannot see the "(in millions)" header, so parsed magnitudes are
  unresolved. `reconcile.infer_html_scale` recovers the multiplier by comparing
  against XBRL values for the same bank-quarter and applies it per filing; rows
  whose scale cannot be established are **dropped**, not guessed. A silently
  mis-scaled peer is worse than a missing one.
- Tables are walked one at a time through lxml so each stays paired with the
  text above it, which is the same reader `ir_extract` uses and now shares with
  it. On body text alone a loan schedule, an allowance rollforward, an
  unfunded-commitment table and a business segment's balance sheet are
  indistinguishable — every one of them lists the loan classes down the side.

Measured against XBRL over the 210 cached filings — a reading counts as right
when it matches the XBRL value for the same bank-quarter up to a power of a
thousand — agreement went from **460 of 1,179 readings (39.0%) to 521 of 1,232
(42.3%)**: more readings, and fewer disagreements in absolute terms.

## A 10-K need not contain the financial statements

Wells Fargo, US Bancorp and BNY Mellon file a 10-K whose Item 8 reads
"Information in response to this Item can be found in the Annual Report to
Shareholders", and file the annual report itself as an **EX-13** in the same
submission. The primary document is a 1.5 MB wrapper of cross-references; the
statements are in an 11.6 MB exhibit beside it, and it contains not one
occurrence of "allowance", "nonaccrual" or "commercial and industrial".

All 21 of the cached filings that yielded no table at all were these three
banks. It was never a parsing problem, so no parser could have fixed it — the
document being parsed did not contain the numbers. `extract_filings` therefore
runs a **second pass**: filings the first pass got nothing from have their
EX-13 resolved from the filing index, cached beside the primary document as
`TICKER_ACCN.ex13.html.gz`, and parsed. All 21 now yield data, and the results
cross-foot against the filings' own totals — Wells Fargo's C&I 452,068 plus CRE
132,284 plus leases 15,543 makes the 599,895 commercial total its Table 11
states, and US Bancorp's charge-offs 2,693 less recoveries 529 makes its net
2,164.

Gating on the parsed result rather than on the text is deliberate: American
Express names none of the phrases a wrapper also lacks and scores identically
to one while parsing perfectly well. Gating on the presence of an EX-13 is
self-limiting for the same reason — EX-13 *is* the annual report, so a filing
that prints its statements inline has none, and nothing changes for the 189
filings that already parse.

Finding the exhibit needed a fix in `ir.exhibit_index`, which affects the 8-K
route too: an inline-XBRL attachment is linked through the viewer
(`/ix?doc=/Archives/.../wfc-20251231.htm`), so reading the path alone named
every such exhibit `ix` — not fetchable, and the *same* name for all of them.

## The traps: sign errors and wrong populations

The first three are sign errors, which is the failure mode this path is most
exposed to: the magnitude is right, nothing raises, and the value is wrong by
exactly a factor of −1.

- **A negative is typeset across several cells.** A filing writes a charge-off
  of (1,423) as three `<td>`s — the opening parenthesis glued to the digits,
  `read_html`'s duplicate of that cell for the column it spans, then the closer
  alone — so the minus sign lands in a different cell from the number it
  belongs to. `_to_number` honoured a parenthesis only when it saw both halves,
  so `(1,423` parsed as **+1,423**: a $1.4bn charge-off entering the panel as a
  $1.4bn recovery. 4,799 cells across the 210 cached filings are split this way.
  Fragments are now rejoined to their closer, but only across padding, a
  currency marker or `read_html`'s own duplicate — the 1.2% with no closer to
  be found are left exactly as they were, because inventing one is the same
  error in the other direction.
- **…and the currency marker leaves a space behind it.** `$ (3,573)` is
  balanced and unambiguous, and still parsed as null, because stripping the `$`
  left a leading space and `startswith("(")` is then false. A whole row dropped
  for a space.
- **The sign convention was in only one of the two readers.** `ir_extract`
  takes balances as magnitudes and leaves flows alone — a provision release and
  a net recovery are both real — and this module had no notion of it, which
  went unnoticed only because the split-parenthesis defect was cancelling it
  out: reading `(1,423` as positive accidentally produced the magnitude the
  panel wanted. Repairing the parentheses without also applying the convention
  takes the impossible negative balances from 33 to 42. The rule now lives
  here, on the lower layer that `ir_extract` already imports from, so the two
  cannot drift apart.

Across the cached filings those two fixes together change **100 values in 22
banks** — 67 flow signs corrected (`charge_offs` 29, `nco` 20, `provision` 10,
`recoveries` 8) and all 33 negative loan balances, allowances and OREO
readings brought back to magnitudes.

The rest are tables carrying the right row *labels* against the wrong
population, which `EXCLUDE_LABEL` cannot reach because there is nothing wrong
with the label. They surfaced on the EX-13 path, where the document is a whole
annual report rather than one filing and prints every variant of every
schedule, but two of them were misreading the 10-Ks as well.

- **A rate/volume analysis.** Its rows are "Total loans", "Commercial real
  estate", "Credit card" — the loan schedule's labels exactly — against the
  *change in interest income* those books produced. US Bancorp's put total
  loans at 549 against a real book near 391,000, with the mix in proportion so
  nothing looked odd.
- **Unfunded commitments.** Same labels, and the numbers are the lines
  *available* rather than drawn: Wells Fargo's Table 3.4 reports credit card at
  180,563 against a book of 59,540.
- **Average balances**, which sit under the period-end labels — the same trap
  `ir_extract` guards on the supplement side.
- **A business segment's balance sheet**, which repeats the consolidated labels
  over a fraction of the book and is printed *first*. Wells Fargo reports total
  loans of 223,399 for Commercial Banking against 986,167 consolidated, and it
  never uses the word "segment" — the caption is "Table 9d: Commercial Banking
  – Balance Sheet", so the segment has to be matched by name.
- **…but a *portfolio* segment is a loan class, not a business unit.** Excluding
  on the bare word threw away the one table this module most wants — "Table 16:
  Total Loans Outstanding by Portfolio Segment and Class of Financing
  Receivable" — and left Wells Fargo's C&I reading 157.

Two rules settle what is left when several tables still offer the same
variable. The caption decides first, weighted three to one over body text; and
where readings still compete the **largest wins**, which is `ir_extract`'s rule
and holds for the same reason — every sub-schedule is a subset of the
consolidated figure. Taking the first instead is a property of the typesetting:
Wells Fargo's report offers "total loans" at 986,167, 927,491 and 223,399, and
document order picks between them arbitrarily.

## Grids: when the variable is named by the column

Every spec above reads a row label and takes the left-most number, which in a
comparative table is the current period. Two disclosures cannot be read that
way at all, and measuring them is what showed it — the quantity wanted is named
by the **column**, and the row names only which slice of the book it belongs
to. `GridSpec` carries a `column_map` beside its `row_map`; the row-addressed
specs are untouched.

- **Past-due aging.** Rows are loan classes; columns are
  `Current | 30-89 | 90 days or more | Nonaccruing | Total`. The left-most
  number is *Current* — the performing balance — so a row-addressed spec
  matching "residential mortgage" would report Bank of America's performing
  book as its 30-89 day delinquency. Right label, right magnitude, wrong
  column, nothing raises.
- **CECL vintage.** Rows are credit-quality grades under a loan-class heading;
  columns are origination years. Over the 231 cached documents, **633 of 711**
  candidate tables put the years in columns and exactly one puts them in rows.

Together they yield 1,847 readings from 16 banks — 1,020 vintage rows over 85
filings and 827 delinquency rows over 77. Validated against XBRL where the
panel has a comparable value: 10 of 13 whole-book past-due readings match
exactly up to a power of a thousand.

**Geographic concentration was measured and skipped.** The target was US
Census regions (`new_england`, `middle_atlantic`, …). Exactly **one** bank —
Ameriprise — discloses on that basis. Sixteen disclose by *state*, but that is
a different variable with a different shape: fifty-odd rows, one table per
product, so there is no single geographic table per filing to reconcile. The
rule was fewer than eight banks means skip, and one is fewer than eight.

**What reaches `panel.parquet`.** `reconcile.HTML_NEW_COLUMNS` is an allowlist
of columns the HTML path may *create*, and these qualify on the same test
`loans_office_cre` does — no filing tags a past-due bucket by loan class or an
origination-year balance, so there is no XBRL column for them to land in. The
names are derived from the specs by `html_fallback.grid_columns()` rather than
transcribed, because a column left off that tuple does not raise: it is parsed,
scaled, and then silently dropped at the merge, which looks exactly like a
filing that disclosed nothing.

Over the 2020Q1–2026Q2 window that fills **1,029 cells** across 36 columns:
past-due by loan class for up to 12 banks a bucket, and nine origination years
for 11–14 banks each. Nothing is created empty — the allowlist permits 78
columns and only the 36 actually extracted appear.

They are bounded like every other slice of the book. `dpd_` and `vintage_`
were added to `reconcile._SUBSET_OF_LOANS`, so a reading that exceeds the
tagged loan book by more than 5% is discarded — the check that caught US
Bancorp's leveraged lending at $1.18 trillion, and which these would otherwise
have skipped, since neither prefix was covered by the original list. Measured
on the built panel: 0 of 684 vintage values exceed the loan book, 0 of 345
delinquency values reach a quarter of it, and none is negative. Truist's
2020-vintage book comes out at $43.494bn against the 43,494 read by hand off
its 10-K, so the scale inference carries these as it does the rest.

### Grid traps

Four of these were live defects found by running the specs over the corpus,
not hypotheticals; each has a test.

- **The performing column contains the phrase "30 days past due".** Bank of
  America heads it "Total current or less than 30 days past due", which a
  loose bucket pattern matches, and its entire $225bn residential book was
  read as 30-89 day delinquency against a real 1,639. Only explicit day ranges
  match now, and the rollup column beside it — "Total past due 30 days or
  more", the sum of the three buckets — is left unmatched on purpose.
- **A table title is not a column header.** `read_html` repeats a spanned cell
  across every column it covers, so Citizens' "Table 13: Nonaccrual loans and
  leases, accruing and 90 days or more past due and restructured loans" is one
  cell spanned over thirty columns. It matched the 90-day pattern and mapped
  that bucket onto the whole width of a table whose columns are *years*.
- **"Total loans and leases" contains "leases".** Matched first, it reported
  Bank of America's whole-book 30-89 figure of 5,555 as its lease
  delinquency — the same order-is-load-bearing trap the allowance rollforward
  documents for net against gross charge-offs. The whole-book row is now
  matched first, and feeds `pd_dpd_30_89`, which is where it belongs.
- **A filing prints the same grid twice.** Once as of the period it reports and
  again as of the prior year end, and "largest wins" — which settles every
  other contest in this module — picks the stale one, because an older vintage
  has amortised *down*: Truist's 2017 origination year is 780 in the 2020
  table and 590 in the 2021 one. The header date separates them.
- **An ordinary comparative table has year columns too.** Ally's
  "December 31, | 2019 | 2018 | 2017" is three reporting periods, and 115 of
  the 615 candidate tables are that shape. A caption match is therefore
  required before a grid is read at all, which is stricter than
  `classify_table`.
- **A TDR schedule wears the aging table's headings.** Same loan classes down
  the side, same buckets across the top, over a population two orders of
  magnitude smaller — Fifth Third's Table 56 reports commercial at 411 against
  a book near 60,000. `EXCLUDE_LABEL` cannot see it, because every row label in
  it is an ordinary loan class.

**Vintage totals are built from the grade rows, not read from the total
rows.** These tables state a *nested* set of totals — "Total", "Total
commercial" and "Total commercial and industrial" all appear in one table — so
summing the rows labelled "total" multiplies the book by two to four. It is
the same hazard `mdrm.ItemSpec` documents on the Call Report side, where a
filer reports a rollup beside the detail that sums to it. The grades appear
once per loan class, so summing them across classes is a partition; and
criticised is taken as everything that is not pass, because the ladder is not
uniform — Truist writes pass / special mention / substandard / nonperforming
where others write doubtful and loss. Total less pass is the one definition
every filer's own table supports, and it keeps the total and the criticised
share describing the same population.

Checked against Truist's 2020 10-K: criticised 2020-vintage comes out 1,644
against 970 + 582 + 71 read by hand off the C&I, CRE and construction blocks,
the balance being the remaining classes.

