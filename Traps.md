Every trap catalogued in this project shares one property: it produced a
**plausible, non-raising, wrong number**. Nothing threw, the panel still
rendered, and the value was wrong. That is the failure mode this codebase is
organised against, and why there are <!--stats:tests-->380<!--/stats--> tests for what is nominally a data
pull.

This page indexes them by *failure mode* rather than by module, because the same
mistake recurs across sources that have nothing else in common. Each links to
the page carrying the full account.

---

## Sign errors

The magnitude is right, nothing raises, and the value is wrong by exactly −1.

| Trap | Where | Effect |
|---|---|---|
| A negative typeset across several cells — `(1,423)` as three `<td>`s | [HTML](HTML-Fallback#the-traps-sign-errors-and-wrong-populations) | A $1.4bn charge-off entered as a $1.4bn **recovery**. 4,799 cells split this way |
| The currency marker leaves a space — `$ (3,573)` | [HTML](HTML-Fallback#the-traps-sign-errors-and-wrong-populations) | Balanced, unambiguous, parsed as null. A whole row dropped for a space |
| The sign convention lived in only one of two readers | [HTML](HTML-Fallback#the-traps-sign-errors-and-wrong-populations) | Masked by the trap above — the two defects cancelled |
| Presentation-only signs in an allowance rollforward | [IR](IR-Supplements#the-traps) | Balances taken as magnitudes; flows left alone, because a provision release and a net recovery are both real |

## Right label, wrong population

`EXCLUDE_LABEL` cannot reach these — there is nothing wrong with the label.

| Trap | Where | Effect |
|---|---|---|
| Average vs period-end, on facing pages with identical labels | [IR](IR-Supplements#the-traps), [HTML](HTML-Fallback#the-traps-sign-errors-and-wrong-populations) | Regions' EOP owner-occupied CRE 4,890 vs six-month average 4,882 |
| A rate/volume analysis | [HTML](HTML-Fallback#the-traps-sign-errors-and-wrong-populations) | US Bancorp's total loans read **549** against a real book near 391,000 — mix in proportion, so nothing looked odd |
| Unfunded commitments | [HTML](HTML-Fallback#the-traps-sign-errors-and-wrong-populations) | Wells Fargo credit card at 180,563 against a book of 59,540 |
| A business segment's balance sheet, printed first | [HTML](HTML-Fallback#the-traps-sign-errors-and-wrong-populations) | Wells Fargo total loans 223,399 vs 986,167 consolidated — and it never uses the word "segment" |
| …but a *portfolio* segment is a loan class, not a business unit | [HTML](HTML-Fallback#the-traps-sign-errors-and-wrong-populations) | Excluding on the bare word left Wells Fargo's C&I reading **157** |
| Sub-schedules — the same variable per segment, property type, risk grade | [IR](IR-Supplements#the-traps) | Wells Fargo Commercial Banking C&I 181,739 vs 487,630 consolidated |
| A contents page pairs section titles with page numbers | [IR](IR-Supplements#the-traps) | Wells Fargo loaded a **page number** into C&I |
| Percentage twins — the mix published in dollars and as a share | [IR](IR-Supplements#the-traps) | Same row labels, different units |
| A TDR schedule wearing the aging table's headings | [HTML](HTML-Fallback#grid-traps) | Fifth Third commercial at 411 against a book near 60,000 |
| Footnote markers — `Home equity (1) 3,184` | [IR](IR-Supplements#the-traps) | Read as a parenthesised negative: a $3.2bn book became **−$1** |

## Wrong column, right row

The quantity is named by the column; the row names only which slice it belongs
to. A row-addressed reader takes the left-most number and is confidently wrong.

| Trap | Where | Effect |
|---|---|---|
| Past-due aging read by row label | [HTML](HTML-Fallback#grids-when-the-variable-is-named-by-the-column) | The left-most column is *Current* — the **performing** balance reported as 30-89 day delinquency |
| "Total current or less than 30 days past due" matches a loose bucket pattern | [HTML](HTML-Fallback#grid-traps) | Bank of America's entire $225bn residential book read as delinquency against a real 1,639 |
| A table title is not a column header — `read_html` spans it across every column | [HTML](HTML-Fallback#grid-traps) | Citizens' title mapped the 90-day bucket onto a table whose columns are *years* |
| "Total loans and leases" contains "leases" | [HTML](HTML-Fallback#grid-traps) | BAC's whole-book 30-89 figure of 5,555 reported as **lease** delinquency |
| An ordinary comparative table has year columns too | [HTML](HTML-Fallback#grid-traps) | 115 of 615 candidate tables are `December 31 / 2019 / 2018 / 2017` — three reporting periods, not vintages |
| **F180 is not nonaccrual** — RC-N lays out F178 (30-89), F180 (90+), F182 (nonaccrual) | [Call Reports](Call-Reports#the-traps) | JPMorgan's nonaccrual owner-occupied CRE came out at **$1m** |
| `5572` is "NO OF LOANS", a **count** between two balance columns | [Call Reports](Call-Reports#what-it-buys) | A four-figure loan count through the thousands scale, reported as millions of dollars. No bound check would catch it |

## Double counting

A filer states a rollup *and* the detail that sums to it, and both get counted.

| Trap | Where | Effect |
|---|---|---|
| Overlapping dimension cuts — segment, class, industry, vintage all sum to the same total | [EDGAR](EDGAR-Panel#why-the-panel-logic-is-not-a-groupby) | Treating "the CRE rows" as one population roughly **doubles** it |
| Alias members on the same axis | [EDGAR](EDGAR-Panel#why-the-panel-logic-is-not-a-groupby) | JPMorgan tags cards as both `CreditCardReceivablesMember` and `CreditCardLoanPortfolioSegmentMember` |
| Rollups sitting beside their own components | [Call Reports](Call-Reports#the-traps) | Morgan Stanley Bank's item 1563 next to the J454/J451/1545 that sum to it — loan book **62% over its own reported total** |
| Nested totals in a vintage table | [HTML](HTML-Fallback#grid-traps) | "Total", "Total commercial" and "Total commercial and industrial" in one table — summing them multiplies the book two to four times |
| A disclosure table stating a rollup and its own parts | [Extending to 2013](Extending-to-2013) | The same hazard on the XBRL side |
| One member absorbing the whole book | [Reading the Panel](Reading-the-Panel#4-mix_coverage_pct-before-ranking-anything) | `TotalLoansandLeasesMember` matched the lease rule: Citizens' entire $93bn book counted as its lease line, and `mix_coverage_pct` read a flawless 101.3% |

## Incomplete, not absent

The mirror image — preferring the detail when the detail is empty.

| Trap | Where | Effect |
|---|---|---|
| **The detail can be zeros** | [Call Reports](Call-Reports#the-traps) | Zions reports the five-way interbank split as explicit zeros next to the single line carrying the real $59m. "Prefer the detail" reads its interbank book as **nothing** |
| Incomplete shallow cuts | [EDGAR](EDGAR-Panel#why-the-panel-logic-is-not-a-groupby) | Wells Fargo tags consumer at $375bn at segment level; the full book only appears at segment × class ($909bn) |
| `CONF` is not zero | [Call Reports](Call-Reports#the-traps) | A withheld line read as zero reports confidential exposure as an **absence** of exposure |
| The sum of nothing is zero | [Call Reports](Call-Reports#the-traps) | Polars sums an all-null column to 0.0 — CET1 of 0.0 for every bank before 2015 |

## Scale

| Trap | Where | Effect |
|---|---|---|
| `read_html` cannot see the "(in millions)" header | [HTML](HTML-Fallback) | Parsed magnitudes are unresolved; inferred by comparison against XBRL, and rows that cannot be established are **dropped, not guessed** |
| A declared unit overridden mid-document | [IR](IR-Supplements#scale) | PNC's supplement is headed "In millions" then overrides rows with "Average loans **In billions**" — reading only the table header is out by 1,000× |
| Scale that cannot be established | [IR](IR-Supplements#what-it-actually-recovered) | BAC's 2022 year-end office CRE dropped rather than guessed |

## Identity — which entity is this

| Trap | Where | Effect |
|---|---|---|
| **The EIN join has a leading zero** | [Call Reports](Call-Reports#identity-which-rssd-is-which-bank) | NIC stores `ID_TAX` as a number and drops it; EDGAR keeps it. Citizens then fell through to a name match — where there is an *unrelated* active BHC also called Citizens Financial Group |
| A firm is not one RSSD for all time | [Call Reports](Call-Reports#identity-which-rssd-is-which-bank) | Zions merged its holding company into its own bank in 2018: seven charters before, one after |
| The relationship graph is dated | [Call Reports](Call-Reports#the-traps) | Reading it as current puts SunTrust Bank under Truist in **2014** |
| NIC's attribute files omit real filers | [Call Reports](Call-Reports#the-traps) | Discover Bank, MUFG Union Bank, FirstMerit and National City have no attributes row |
| The ticker does not change when the company does | [Reading the Panel](Reading-the-Panel#2-two-discontinuities-that-read-as-growth) | `TFC` is BB&T's CIK; the SunTrust merger doubles the balance sheet in 2019Q4 |

## Time — flows, resets and restatements

| Trap | Where | Effect |
|---|---|---|
| Cumulative-only flows | [EDGAR](EDGAR-Panel#why-the-panel-logic-is-not-a-groupby) | JPMorgan tags NCO *only* year-to-date; quarters recovered by differencing against the fiscal-year start each fact declares |
| **Every** `RIAD` **item is year-to-date, for every bank** | [Call Reports](Call-Reports#the-traps) | Differencing must run **per charter and before the rollup** — otherwise an acquirer books the acquired bank's whole year as one quarter |
| Push-down accounting restarts the year | [Call Reports](Call-Reports#the-traps) | Fleet National's 2004Q2 less its Q1 gave charge-offs of **−$115m** |
| Pooling restates the survivor | [Call Reports](Call-Reports#the-traps) | A common-control merger has the survivor report as if combined from January 1 — double-counting the absorbed charter's year to date |
| A filing prints the same grid twice | [HTML](HTML-Fallback#grid-traps) | Once as of the period, again as of prior year end. "Largest wins" picks the **stale** one, because an older vintage has amortised *down* |
| Restatements | [Reading the Panel](Reading-the-Panel#6-check-where-a-number-came-from) | The latest filed version wins; `restated` marks where versions disagreed beyond rounding |

## The source is not what you think it is

The most expensive class: no parser could have fixed these, because the document
being parsed did not contain the numbers.

| Trap | Where | Effect |
|---|---|---|
| **companyfacts drops every dimensioned fact** | [EDGAR](EDGAR-Panel#the-one-thing-to-know-first) | It exposes 1 fact for JPMorgan's loans element at 2024-12-31; the instance document carries **146**. No portfolio mix is obtainable from it at all |
| **A 10-K need not contain the financial statements** | [HTML](HTML-Fallback#a-10-k-need-not-contain-the-financial-statements) | WFC, USB and BNY file an Item 8 cross-reference and put the statements in an **EX-13**. All 21 filings that yielded nothing were these three |
| The second row is not data | [Call Reports](Call-Reports#the-traps) | Bulk files carry MDRM codes on row 1 and labels on row 2 — a reader starting at row 2 gains an institution whose every field is a caption |
| `RCFD` vs `RCON` is a reporting basis, **per item** | [Call Reports](Call-Reports#the-traps) | Preferring `RCON` reads JPMorgan's book as $1,340bn instead of $1,497bn. RC-N reports totals on `RCFD` and its real-estate breakdown on `RCON`, same filing |
| There are two "total loans" | [Call Reports](Call-Reports#the-traps) | RC-C item 12 includes held-for-sale; RC item 4.b does not |
| Which shape a filer uses is not a function of the form | [Call Reports](Call-Reports#the-traps) | Keying on 031/041/051 got **5,368 of 6,974** filers wrong in 2013Q1 |
| RC-N had no total row before 2017 | [Call Reports](Call-Reports#the-traps) | A build reading only 1403/1406/1407 carries nothing for 2013–2016 |
| Item 12 subtracts item 11 | [Call Reports](Call-Reports#the-traps) | Almost every filer reports zero unearned income — until City National's $562m |
| An inline-XBRL exhibit is linked through the viewer | [HTML](HTML-Fallback#a-10-k-need-not-contain-the-financial-statements) | Reading the path alone named every such exhibit `ix` — not fetchable, and the *same* name for all of them |

## Ranking and precedence

| Trap | Where | Effect |
|---|---|---|
| A legacy axis must not outrank a modern one | [Extending to 2013](Extending-to-2013) | Getting the ranking backwards **rewrites the modern panel** rather than extending it |
| Order is load-bearing in label matching | [HTML](HTML-Fallback#grid-traps) | The whole-book row must be matched before the lease row, and net before gross in an allowance rollforward |
| Competing 8-Ks in one quarter | [IR](IR-Supplements#getting-the-documents) | JPMorgan's February investor-day deck claimed the 2025Q4 supplement slot with a file that is nothing but slide images |
| The caption is load-bearing, not decoration | [IR](IR-Supplements#reading-them) | An allowance rollforward, a charge-off table and a loan schedule score identically on body text alone — Wells Fargo produced five "loan schedules" per quarter, four of them charge-offs |

---

## The pattern

Three generalisations hold across every one of these:

1. **A bound check catches magnitude errors, not category errors.** The loan
   count read as a balance passed every check in the package, because a count is
   *small*. What established the mappings was reading the schedule's own label
   row — never the code number.

2. **A metric that looks perfect on a sparse row is not evidence.** When one
   member absorbs the whole book, the leaves sum to the total by construction.
   Perfection with few populated categories is a symptom.

3. **Two defects can cancel.** The split-parenthesis bug produced the magnitude
   the panel wanted, which is why applying the sign convention *alone* made
   things worse — impossible negative balances went from 33 to 42. Fixing half
   of a cancelling pair is a regression.

See [Testing](Testing) for the suites that hold these closed.
