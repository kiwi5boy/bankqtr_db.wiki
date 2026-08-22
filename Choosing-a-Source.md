The two panels are built from independent sources and are **not redundant**. This
page is the decision guide: which one answers your question, and what to do when
they disagree.

| | `bankqtr_db` | `callrpt_db` |
|---|---|---|
| Source | SEC EDGAR — XBRL, filing HTML, IR supplements | FFIEC — CDR bulk Call Reports, NIC structure |
| Entity | the **holding company**, as it reports itself | its **bank charters**, summed |
| Categories | the filing's own disclosure choices | the form's fixed lines |
| Window | <!--stats:edgar-window-->2013Q1 – 2026Q2<!--/stats--> | <!--stats:ffiec-window-->2001Q1 – 2026Q2<!--/stats--> |
| Rows / firms | <!--stats:edgar-rows-->1,648<!--/stats--> over <!--stats:edgar-banks-->31<!--/stats--> | <!--stats:ffiec-rows-->3,763<!--/stats--> over <!--stats:ffiec-banks-->38<!--/stats--> |
| Columns | <!--stats:edgar-cols-->548<!--/stats--> | <!--stats:ffiec-cols-->279<!--/stats--> |
| Output | `panel.parquet` | `call_panel.parquet` |

## Pick by question

| If you want… | Use | Why |
|---|---|---|
| What the market sees; the consolidated firm | **EDGAR** | The 10-K is the whole company, non-banks included |
| A mix that cross-foots | **FFIEC** | RC-C is a partition of a total the schedule states |
| Anything before 2013 | **FFIEC** | The XBRL floor is 2013; the Call Report reaches 2001 |
| The 2007–2009 credit cycle | **FFIEC** | And with predecessors: PNC *and* National City |
| The seven IHCs of foreign banks | **FFIEC** | They file no 10-K at all |
| Office CRE, leveraged lending | **EDGAR** | Only in IR decks and one 10-K table; not on the form |
| CET1, tier 1, RWA | **FFIEC** | Schedule RC-R; XBRL has no dependable tags, from 2015 |
| CECL vintage / origination year | **EDGAR** | ASU 2016-13 disclosure, 2020 on; not on the form |
| Criticized / classified ladder | **EDGAR** | An internal risk grade, disclosed not reported |
| Uninsured deposits | **FFIEC** | RC-O item 2.a — but read the coverage caveat |
| Owner-occupied vs investor CRE for **everyone** | **FFIEC** | Items F160/F161 are fixed lines; EDGAR is partial |

## Do not mix the two in one comparison

The categories are not the same categories, and the divergence is systematic
rather than noisy:

- `loans_ci` runs about **0.80** of the 10-K's C&I line — RC-C puts loans to
  nondepository financial institutions and municipal obligations on their own
  lines, where a 10-K usually folds them into C&I.
- `loans_cre_total` runs about **1.11** of the 10-K's CRE line — RC-C's CRE
  includes owner-occupied, which many 10-Ks exclude.

Neither is wrong. Use one source or the other for a mix comparison, not a
mixture of the two.

## When the totals disagree

`source_diff.csv` reports every bank-quarter and variable; `source_diff_summary.csv`
aggregates it. A ratio away from 1.00 usually means the **entity** differs, not
that a number is wrong:

| | `loans_total`, FFIEC ÷ EDGAR | Reading |
|---|---:|---|
| Ameriprise | 0.19 | Almost all its lending is outside Ameriprise Bank |
| Santander USA | 0.65 | Consumer/auto finance sits outside the charter |
| BNY Mellon | 0.76 | Custody balance sheet, much of it non-bank |
| Goldman Sachs | 0.85 | Broker-dealer excluded from the rollup |
| **median across 31 firms** | **1.00** | The rollup is the company for most banks |
| Bank of America | 1.00 | 87% of quarters agree within 0.5% |

A ratio **above** 1.00 is intercompany: a loan from the bank to its own
broker-dealer is an asset on the Call Report and is eliminated in the holding
company's consolidation.

Every holding-company row carries `n_charters` and `charters`, so what was summed
is always visible. Check `has_predecessor` before comparing a row against the
standalone SEC filer — from 2013 Truist carries SunTrust and First Citizens
carries CIT and SVB, and those rows legitimately differ.

## Coherence of the mix

`mix_coverage_pct` means different things on the two sides, and that difference is
the point:

| | median `mix_coverage_pct` | 5th percentile |
|---|---:|---:|
| `bankqtr_db` (XBRL) | 90.0 | — |
| `callrpt_db` (Call Report) | **100.0** | 93.0 |

On the EDGAR side it is an *estimate of coherence* — categories may overlap or be
partial, so filter on it before ranking peers. On the FFIEC side it is an
**arithmetic identity**, and a departure from 100 is a measurable quantity of
loans in no category. Across <!--stats:ffiec-partition-checked-->30,802<!--/stats--> charter-quarters the leaves tie to
RC-C's own total exactly in <!--stats:ffiec-partition-tied-->29,249<!--/stats--> of them (<!--stats:ffiec-partition-tied-pct-->95.0<!--/stats-->%).

See [EDGAR Panel](EDGAR-Panel) for why the XBRL figure cannot be an identity, and
[Call Reports](Call-Reports) for what the residual is when it is not 100.
