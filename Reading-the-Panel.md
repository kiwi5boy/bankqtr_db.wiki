Six things that will produce a wrong answer if you skip them. None of them is a
bug; each is a property of the underlying disclosure that the panel reports
rather than hides.

If you read only one page before running an analysis, read this one.

## 1. The CECL seam at 2020Q1

The panel spans two accounting regimes, and every row says which one it is on in
the **`basis`** column: `incurred` before CECL adoption, `cecl` from it.

This is not cosmetic. Under CECL the allowance is a lifetime expected-loss
estimate; before 2020Q1 it is an incurred-loss reserve, and the level step
between them shows up in `reserve_coverage` and `reserve_to_nonaccrual` as a
jump that **looks exactly like a credit event**. `acl`, `provision` and the two
reserve ratios all change meaning at that line; the move from recorded
investment to amortised cost shifts loan and nonaccrual levels slightly too.

The panel splices the two anyway — one continuous series is what a user wants —
but says where the seam is so it can be seen, filtered on, or controlled for.

Adoption dates live in `config.CECL_ADOPTION`: 2020-01-01 for every filer here
except Raymond James, whose September fiscal year puts its first CECL quarter at
2020Q4. That is the standard large-filer effective date rather than a per-filer
confirmation from each 10-K.

```python
# never pool across the seam without saying so
df.filter(pl.col("basis") == "cecl")
# or control for it
df.group_by(["ticker", "basis"])
```

## 2. Two discontinuities that read as growth

The ticker does not change when the company does.

- **`TFC`'s CIK is BB&T's.** Everything before 2019Q4 is BB&T standalone; the
  SunTrust merger lands in 2019Q4 and roughly **doubles the balance sheet**.
- **`FCNCA`** excludes CIT before 2022 and SVB before 2023.

Neither is growth. On the FFIEC side the same firms are carried *with* their
predecessors from 2013Q1, so the two panels legitimately disagree on exactly
these rows — check `has_predecessor` before comparing them.

See [Universe](Universe) for the full list.

## 3. The 2013 start is survivors-only

The universe is **today's** DFAST list. The 2013–2019 peer group also held
SunTrust, BBVA USA, CIT, SVB, First Republic, Signature, People's United,
E*TRADE, MB Financial and TCF — none of which is in the panel.

**Any cross-sectional statistic computed over the early years is conditioned on
surviving to 2026.** A "median peer NCO rate" for 2015 is the median among banks
that made it, which is not the same number.

This is a deliberate scope decision, not an oversight; adding the failed and
acquired names is a separate piece of work.

## 4. `mix_coverage_pct` before ranking anything

On the EDGAR panel each loan category independently picks the disclosure
signature that populates it best. That maximises coverage but means two
categories can come from different tables and **are not guaranteed mutually
exclusive** — a custody bank can show CRE larger than its commercial total.

`mix_coverage_pct` is the sum of the disjoint leaf categories over reported
total loans:

| Value | Reading |
|---|---|
| ≈100 | the mix is coherent and safe to rank on |
| ≫100 | categories overlap; the breakdown is double-counting |
| ≪100 | the breakdown is partial |

**≈100 is necessary, not sufficient.** The metric is gameable by a single
mis-mapped rollup, and has been gamed in the past — when one member absorbs the
whole book the leaves sum to the total by construction. Treat a suspiciously
perfect score on a bank with *few populated categories* as a reason to look at
`panel_unmapped_members.csv`, not as a clean bill of health.

It is also **computed on the XBRL frame before the fallbacks run**, so it
describes the coherence of the XBRL-sourced mix rather than of the final panel.

Incoherent rows concentrate in the custody, broker and specialty names (BNY
Mellon, Morgan Stanley, Schwab, Santander USA). The regional and universal banks
that matter most for CRE benchmarking come out coherent.

On the **FFIEC** panel the same column is an arithmetic identity instead — see
[Choosing a Source](Choosing-a-Source#coherence-of-the-mix).

## 5. Null does not mean zero

Three distinct things all look like an empty cell, and the panel distinguishes
them:

| | Meaning |
|---|---|
| `missing` in `panel_coverage.csv` | the bank should disclose this and the extractor did not get it |
| `n/a` in `panel_coverage.csv` | meaningless for this business model — `reconcile.NOT_APPLICABLE` |
| null in the panel | no value for this bank-quarter |

A custody bank with no CRE book is not a coverage failure. Two null columns are
null **on purpose** and no amount of work will fill them:

- **JPMorgan and Citigroup do not tag CRE as a loan class.** They disclose
  wholesale exposure by *industry* instead, on a different axis. Their `cre_pct`
  is legitimately null rather than wrong.
- **Leveraged lending is not extracted at all.** Every pattern tried against it
  read something else. The disclosure is qualitative at almost every bank. The
  column exists and stays null, which is the correct answer.

Rows whose **scale** could not be established are dropped rather than guessed,
on both fallback paths. A silently mis-scaled peer is worse than a missing one.

## 6. Check where a number came from

On the EDGAR panel every value has a `__source` beside it. An `ir`-sourced
office CRE figure and an `xbrl`-sourced total loans figure are not equally
robust, and the panel does not pretend otherwise.

```python
df.select(["ticker", "quarter", "cre_pct", "cre_pct__source"])
```

Coverage is also uneven by *bank type*, not randomly: extraction is far better
for regionals than for GSIBs and specialty lenders. Wells Fargo, Zions, Regions,
KeyCorp and Truist each yield 250–350 IR rows; JPMorgan, Capital One and Ally
yield a handful.

Restatements are kept, not hidden: the latest filed version of a fact wins and
**`restated`** marks where versions disagreed by more than rounding.

## Before the long FFIEC window

Everything above applies to both panels. Using the FFIEC panel before 2013 adds
three more — thrift invisibility without `--tfr`, predecessor bookkeeping, and
the pre-2015 capital break. Those are on
[Going Back to 2001](Going-Back-to-2001).

## Sanity checks the build already ran

Do not re-derive these; read them.

| File | Contents |
|---|---|
| `panel_flags.csv` / `call_panel_flags.csv` | bank-quarters failing a sanity check |
| `panel_coverage.csv` | per bank and variable, how many quarters are populated |
| `panel_gaps.csv` | variables ranked by how many banks lack them |
| `panel_unmapped_members.csv` | dimension members seen but not mapped — silent absences |
| `panel_build_info.json` | window, settings, commit, cell-provenance counts |

An unmapped member means a bank's disclosure is silently missing from the panel,
so the build prints the count on every run.
