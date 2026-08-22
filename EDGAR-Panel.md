How the SEC EDGAR panel is extracted and why the panel logic is what it is.
For the build commands see [Quick Start](Quick-Start); for the fallbacks see
[IR Supplements](IR-Supplements) and [HTML Fallback](HTML-Fallback).

## The one thing to know first


**The companyfacts API cannot produce a portfolio mix.** It returns only
*undimensioned* facts. Banks tag CRE loans, C&I loans and total loans with the
*same* XBRL element and distinguish them purely by dimension member — and
companyfacts drops every dimensioned fact. Verified on JPMorgan's FY2024 10-K:
companyfacts exposes 1 fact for the loans element at 2024-12-31; the filing's
own instance document carries **146**, including the segment and class
breakdowns.

So extraction runs in two tiers:

- `xbrl.companyfacts_long` — consolidated totals, one cheap call per bank.
- `xbrl.dimensional_long` — parses each filing's XBRL **instance document**
  (`*_htm.xml`), keeping the dimensions. This is where portfolio mix,
  criticized/classified balances and delinquency buckets come from.

Both return the same long schema; `source` records which path a fact came from.

## Pipeline

The EDGAR side; the FFIEC side has [its own](Call-Reports#pipeline).

```
filings.py     10-K/10-Q index per bank (submissions API, incl. overflow shards)
edgar.py       rate-limited, gzip-cached HTTP
instance.py    XBRL instance -> dimensional long frame
xbrl.py        companyfacts + instance -> unified long frame, dedup, restatement flags
taxonomy.py    heterogeneous dimension members -> canonical categories
variables.py   declarative variable and ratio definitions
panel.py       long frame -> bank-quarter panel (selection, quarterisation, ratios)
html_fallback.py  filing HTML (10-K/10-Q, or its EX-13) -> tables -> long frame
ir.py          IR supplement discovery and download (Q4 feed / page / 8-K)
ir_extract.py  supplement + presentation -> long frame (tables, lines, phrases)
reconcile.py   prefer XBRL, then HTML, then IR; report coverage and quality
```

## Why the panel logic is not a groupby

Four hazards, each of which silently produces plausible wrong numbers. All four
are covered by tests in `tests/test_pipeline.py`.

**1. Overlapping dimension cuts.** A bank tags the same balance on several
different cuts simultaneously — portfolio segment, loan class, industry,
vintage. Each cut sums to the same total, so treating "the CRE rows" as one
population roughly doubles it. Every summed column fixes a single *dimension
signature* (the exact axis set) per bank-quarter before aggregating.

**2. Incomplete shallow cuts.** The coarsest signature is not always the
complete one. Wells Fargo tags a single member at portfolio-segment level
(consumer, $375bn) while the full book only appears at segment × class
($909bn). Totals therefore prefer the most complete partition; individual
categories prefer the shallowest.

**3. Alias members.** JPMorgan tags credit-card loans as both
`CreditCardReceivablesMember` and `CreditCardLoanPortfolioSegmentMember` on the
same axis. Summing distinct members doubles the card book.

**4. Cumulative-only flows.** JPMorgan tags net charge-offs *only* year-to-date;
no quarterly figure exists in the filing. Quarters are recovered by
differencing consecutive cumulative points grouped by the fiscal-year start
each fact declares — which also recovers Q4 from a 10-K, and handles the
off-calendar fiscal years (Raymond James ends in September).

Restatements are kept, not hidden: the latest filed version of a fact wins and
`restated` marks where versions disagreed by more than rounding.

### The limitation this design accepts

Each loan category independently picks the signature that discloses it best. That
maximises how many categories get populated, but it means two categories can come
from different disclosure tables and are not guaranteed mutually exclusive — a
custody bank can show CRE larger than its commercial total.

Rather than hide this, the panel measures it. **`mix_coverage_pct`** is the sum of
the disjoint leaf categories over reported total loans:

- ≈100 — the mix is coherent and safe to rank on
- ≫100 — categories overlap; the breakdown is double-counting
- ≪100 — the breakdown is partial

Filter on it before ranking peers. It is also a quality flag (`mix_incoherent`).

**≈100 is necessary, not sufficient.** The metric is gameable by a single
mis-mapped rollup, and was being gamed: `TotalLoansandLeasesMember` — the grand
total — matched the lease rule, so Citizens' entire $93bn book was counted as
its lease line and `mix_coverage_pct` read a flawless 101.3%. M&T's commercial
rollup did the same at $27bn against a real lease book near $2bn, for a
flawless 100.6%. Both are fixed, and both now read honestly low (0 and 72)
because the rest of those breakdowns genuinely is not mapped. When one member
absorbs the whole book, the leaves sum to the total by construction — so treat
a suspiciously perfect score on a bank with few populated categories as a
reason to look at `panel_unmapped_members.csv`, not as a clean bill of health.

It could also go **stale**. It is computed on the XBRL frame, and until it was
recomputed after the fallbacks, any HTML or IR value that filled a loan
category left the earlier score standing — 97 bank-quarters across twelve banks
were carrying one, 14 of them reading exactly 100.0.
In practice the incoherent rows concentrate in the custody, broker and specialty
names (BNY Mellon, Morgan Stanley, Schwab, Santander USA), whose loan disclosures
are small and irregularly structured; the regional and universal banks that
matter most for CRE benchmarking come out coherent.

Forcing every category to share one signature was implemented and measured, and
it is worse on both axes: median `mix_coverage_pct` falls from 89 to 69 and the
flag count rises from 363 to 476, because the widest-coverage table usually names
only rollup members (commercial, consumer) and so drops CRE and C&I outright —
Bank of America loses its CRE column entirely. Per-category selection with a
coherence metric is the better trade for a database whose point is breadth of
comparable exposure metrics.

## Variable coverage, honestly

Which variables are obtainable differs sharply by category:

| Group | Source | Coverage |
|---|---|---|
| Total loans, ACL, NCO, provision, nonaccrual | XBRL, mostly consolidated | strong |
| Portfolio mix (CRE, C&I, construction, card, auto, resi) | XBRL dimensional | good for regionals, weaker for GSIBs |
| Criticized / classified / special mention | XBRL dimensional | good where banks tag the regulatory ladder |
| Investment-grade share, risk-rating distribution | XBRL dimensional | GSIBs mostly; regionals use the pass/criticized ladder instead |
| Delinquency buckets | XBRL dimensional | good |
| Owner-occupied vs investor CRE | XBRL where broken out, else HTML | partial |
| Office CRE exposure | IR decks (4 banks) + 10-K property-type table (2) | 6 banks — see below |
| Leveraged lending | — | **not extracted**; every pattern read something else |
| Small business | IR supplements + XBRL | 2 banks |

Two structural limits worth stating plainly:

- **Office CRE and leveraged lending exposure are not in 10-K/10-Q XBRL.**
  They appear in investor supplements and earnings presentations only. No
  amount of tag hunting recovers them; see *IR supplements* below for the
  path that does, and for how far it actually gets.
- **JPMorgan and Citigroup do not tag CRE as a loan class.** They disclose
  wholesale exposure by *industry* instead, on a different axis. Their `cre_pct`
  is legitimately null rather than wrong; filling it requires the industry-axis
  table or the IR supplement.

`panel_coverage.csv` distinguishes `missing` from `n/a` — a custody bank with no
CRE book is not a coverage failure, and `reconcile.NOT_APPLICABLE` encodes which
variables are meaningless for which business model.

