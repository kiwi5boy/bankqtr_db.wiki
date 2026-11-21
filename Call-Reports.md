`callrpt_db` builds the same panel from the **Call Report** (FFIEC 031/041/051),
the quarterly regulatory filing every insured US bank makes. It is a different
source in every respect that matters: a different regulator, a different entity,
a fixed form rather than a disclosure choice, and — because the form states its
own totals — numbers that can be *checked* rather than merely believed.

```bash
export BANKQTR_UA="you@yourdomain.com"

uv run python scripts/fetch_call.py                         # ~850 MB, 103 quarters + NIC files
uv run python scripts/resolve_rssd.py --write-config        # bank -> RSSD, once
uv run python scripts/build_call_panel.py                   # 2001Q1 onward, with lineage
uv run python scripts/build_call_panel.py --since 2013-01-01 --no-lineage   # the 2026 RSSDs' own subtrees only
```

Fetching and building are separate on the same terms as the EDGAR side:
`build_call_panel.py` reads only what is cached and never touches the network.

See [Outputs](Outputs) for the files this build writes.

## What it buys

**The IHCs that EDGAR cannot reach.** This is the headline. Seven of the eight
firms in `config.NON_SEC_IHCS` are now in a panel, on the same schema as their
SEC-filing peers:

| | Loans, 2026Q2 | Quarters | From |
|---|---:|---:|---|
| TD Group US Holdings | $173.7bn | 54 | 2013Q1 |
| BMO Financial Corp | $141.6bn | 54 | 2013Q1 |
| UBS Americas Holding | $93.1bn | 44 | 2015Q3 |
| RBC US Group Holdings | $73.5bn | 33 | 2018Q2 |
| BNP Paribas USA | $60.1bn | 26 | 2016Q3 (last 2022Q4) |
| Barclays US | $29.2bn | 40 | 2016Q3 |
| DB USA Corporation | $15.5bn | 54 | 2013Q1 |

The windows differ because the IHC structure itself did: the Federal Reserve's
IHC requirement bit in mid-2016, and RBC's US bank arrived with the City
National acquisition. Credit Suisse Holdings (USA) is absent and correctly so —
its US intermediate holding company owned a broker-dealer, not a bank that files
a Call Report.

**A portfolio mix that cross-foots.** Schedule RC-C is a partition of a total
the schedule itself states, so `mix_coverage_pct` is not an estimate of
coherence — it is an arithmetic identity, and a departure from 100 is a
measurable quantity of loans in no category rather than a warning that
categories may overlap.

| | median `mix_coverage_pct` | 5th percentile |
|---|---:|---:|
| `bankqtr_db` (XBRL) | 90.0 | — |
| `callrpt_db` (Call Report) | **100.0** | 93.0 |

Across <!--stats:ffiec-partition-checked-->31,404<!--/stats--> charter-quarters the leaves tie to RC-C's own total
**exactly** in <!--stats:ffiec-partition-tied-->29,851<!--/stats--> of them (<!--stats:ffiec-partition-tied-pct-->95.1<!--/stats-->%), on the 2001 form as on the 2026 one. None of the
remainder is an over-count beyond a handful of 2001 filers' own arithmetic
(a few thousand dollars on books of tens of millions); the rest is
under-allocation with a single cause described under *What it does not buy*
below.

**Owner-occupied against investor CRE, for everyone.** The EDGAR panel calls
this split "partial" because it depends on the bank breaking it out. Items F160
and F161 are fixed lines on the form, so every filer reports both, every
quarter.

**Uninsured deposits, and the small-business book.** Three more schedules, all
on the form under one code or another since 2001Q1:

| Column | Schedule | Items |
|---|---|---|
| `deposits_uninsured` | RC-O 2.a | 5597 |
| `loans_small_business_ci` | RC-C II item 3 | 5571 + 5573 + 5575 |
| `loans_small_business_cre` | RC-C II item 2 | 5565 + 5567 + 5569 |
| `deposits_in_banks_average` | RC-K | 3381 |
| `securities_average` | RC-K | B558 + B559 + B560 |

Two of those needed the schedule's own label row read code by code rather than
taken from the code numbers, and both would have been quiet errors:

- **RC-C Part II is a size-bucket schedule, and it alternates counts with
  balances.** It is not a breakdown by borrower type; it is the same two RC-C
  Part I categories counted again by the *original amount* of the loan, in
  three buckets. So the small-business balance is the sum of three codes, not
  one — taking only the first reads the book as a third of itself. And
  `5572` is "NO OF LOANS > $100,000 THRU $250,000", a **loan count** sitting
  between two balance columns; mapping it as a balance puts a four-figure
  number of loans through the thousands scale and reports it as millions of
  dollars. Because a count is small, no bound check would ever have caught it.
- **RC-K has no average-securities line and no `3516`/`3517`.** Neither code
  appears in any schedule of any of the 102 bulk files. What RC-K carries is
  the three-way split of the securities average, and the interbank average
  under `3381`.

**`deposits_uninsured` is a filer's option, and the panel says how much of each
firm it covers.** RC-O item 2 asks whether the bank has a method to estimate
its uninsured deposits; item 2.a is the estimate, reported only by those that
answer yes. Coverage is therefore partial and always has been — 869 of this
universe's 956 charters at 2001Q2, 46 of 64 at 2026Q2 — and, worse for a
rollup, partial *within* an organisation. Summing what is present would make
a group's figure a floor with nothing to say so, so
`deposits_uninsured_coverage_pct` carries the share of the firm's own deposits
sitting in charters that reported an estimate, weighted by deposits rather
than by charter count. At 2001Q2 twenty of thirty-two firms are partial on
that measure; by 2026Q2 all thirty-five are complete.

None of these has a total on the form to cross-foot against, so they are
checked as **bounds** rather than partitions — `mdrm.BoundCheck`, which
asserts only what the form guarantees, that a subset cannot exceed the set it
is drawn from. All three hold on every one of the <!--stats:ffiec-bank-quarters-->3,798<!--/stats--> bank-quarters. That is
a guard rail and not evidence: what established the mappings was the label
row.

**Capital.** CET1, tier 1, total capital and risk-weighted assets come off
Schedule RC-R. The XBRL path has no dependable tags for these and the EDGAR
panel carries none. Populated from 2015 onward — Basel III restructured RC-R
Part I that year — and **null** before it rather than approximated from the
old items. The regime before 2015 is carried under its own names
(`tier1_capital_basel1`, `total_capital_basel1`, `risk_weighted_assets_basel1`
and their ratios) and never spliced into the Basel III columns;
`tier1_leverage_ratio` is the one series that spans both, and the build info
says where its numerator's definition steps.

**Depth.** 103 quarters back to 2001Q1 — two full credit cycles, including
2007–2009, which the 2013-start EDGAR panel does not reach — and, because
each firm is followed through its predecessors, the 2007 rows are Wells Fargo
*and* Wachovia, PNC *and* National City, Truist as BB&T *and* SunTrust *and*
Colonial. See [Going Back to 2001](Going-Back-to-2001).

## What it does not buy

**It is not the same company.** A Call Report is filed by a *bank*. The panel
sums the depository charters under each holding company using the NIC control
graph, and that rollup excludes the broker-dealer, the credit-card funding
trusts, the insurance arms and every non-bank lender. Both directions of
divergence follow, and both are real here:

| | `loans_total`, FFIEC ÷ EDGAR |
|---|---:|
| Ameriprise | 0.19 |
| Santander USA | 0.65 |
| BNY Mellon | 0.76 |
| Goldman Sachs | 0.85 |
| median across 31 firms | **1.00** |
| Bank of America | 1.00 (87% of quarters agree within 0.5%) |

Ameriprise at 0.19 is not a defect: almost all of its lending happens outside
Ameriprise Bank. Ratios above 1.00 are intercompany — a loan from the bank to
its own broker-dealer is an asset on the Call Report and is eliminated in the
holding company's consolidation. Every holding-company row carries `n_charters`
and `charters` so a reader can see exactly what was summed.

**The categories are the form's, not the filing's.** `loans_ci` runs about 0.80
of the 10-K's C&I line and `loans_cre_total` about 1.11 of its CRE line, and
neither is wrong. RC-C puts loans to nondepository financial institutions and
municipal obligations on their own lines, where a 10-K usually folds them into
C&I; and RC-C's CRE includes owner-occupied, which many 10-Ks exclude. Use one
source or the other for a mix comparison — not a mixture of the two.

**Some loans are in no category, and only on form 031.** Items 1545 (securities
lending), 2165 (leases), J451 and J454 are collected in the *domestic-office*
column while the total is consolidated, so a bank with foreign offices has
exposure the form never breaks out abroad. BNY Mellon at 2017Q3 is the clearest
case: $29.5bn consolidated against $15.6bn domestic, with $4.9bn of the
difference belonging to lines that have no foreign column to sit in. This is
reported, not hidden — as `loans_unallocated` in dollars, as `rcc_residual_pct`
as a share, and as the `rcc_partition_under` flag, which fires on
<!--stats:plain-flag-rcc-partition-under-->1,308<!--/stats--> of <!--stats:plain-bank-quarters-->3,711<!--/stats--> bank-quarters. The only other arithmetic flags the build raises are one
`rcc_partition_over` — $8,000 on M&T's $70bn book in 2003Q1, a filer's own
rounding — and one `nonaccrual_exceeds_loans`, at Ameriprise Bank in 2012Q3,
when nearly its whole book was held for sale and so outside `loans_total`.
Everything else in `call_panel_flags.csv` is the predecessor bookkeeping
described under [Going Back to 2001](Going-Back-to-2001).

**Office CRE and leveraged lending are not here either.** The Call Report has no
property-type breakdown. Those remain IR-supplement territory, and the EDGAR
build is the one that reaches them.

## Pipeline

```
cdr.py         CDR bulk download (an ASP.NET form, not an API), cached per quarter
nic.py         NIC entity graph: who owns whom, dated; who became whom; EIN bridge to EDGAR
lineage.py     each 2026 firm's predecessors, quarter by quarter, from the NIC graph
mdrm.py        MDRM item codes -> panel variables across four redesigns of the form
schedules.py   bulk TSV -> long frame -> one column per variable
panel.py       long -> charter panel -> holding-company panel, ratios, checks
crosscheck.py  EDGAR against FFIEC: agreement, stability, coverage gained
```

## The traps

Each of these produced plausible, non-raising, wrong numbers, and each has a
test in `tests/test_callrpt.py`.

- **The prefix is a reporting basis.** `RCFD` is the consolidated bank, `RCON`
  is domestic offices only. Preferring `RCON` reads JPMorgan's loan book as
  $1,340bn instead of $1,497bn — an 11% understatement that looks entirely
  plausible next to its peers. Insisting on `RCFD` instead drops Zions, which
  files no `RCFD` at all. And the preference is **per item, not per schedule**:
  Schedule RC-N reports its totals on `RCFD` and its entire real-estate
  breakdown on `RCON`, in the same filing, for the same bank.
- **There are two "total loans".** RC-C item 12 includes loans held for sale;
  RC item 4.b does not. The EDGAR panel's `loans_total` is held-for-investment,
  so `B528` is the comparable one — and `B528 + 5369 == 2122` holds to the
  dollar on every filer checked, which is how the two were told apart.
- **Rollups sit beside their own components.** A filer can report the coarse
  line *and* the detail it totals. Morgan Stanley Bank reports item 1563 next to
  the J454, J451 and 1545 that sum to it exactly; counting both put its loan
  book 62% over its own reported total. Another filer does the same with J464.
  And `1563` is not `J464` — 1563 covers the whole of RC-C item 9 including
  loans to nondepository financial institutions, while J464 covers only item
  9.b.
- **…and the detail can be zeros.** The mirror-image trap. Zions reports the
  five-way interbank split as explicit zeros next to the single line 1288 that
  carries the real $59m, so "prefer the detail where present" reads its
  interbank book as nothing. Variants are therefore chosen by **how completely
  the filer reported them**, with ties going to the coarser line.
- **Which shape a filer uses is not a function of the form.** Keying the choice
  on 031/041/051 got 5,368 of 6,974 filers wrong in 2013Q1, because a small 041
  filer before 2017 collapses C&I into 1766 and leases into 2165 exactly as the
  short form does — the short form did not exist yet.
- **Item 12 subtracts item 11.** Unearned income is deducted from the loan
  total. Almost every filer reports zero there, which is why omitting it went
  unnoticed until City National Bank, whose $562m put it 0.86% over its own
  total in every quarter with nothing else wrong.
- **Every flow is year-to-date.** JPMorgan's charge-offs run 730 → 3,346 →
  5,022 → 6,810 through 2019 and reset at 1,902 in 2020Q1. Unlike the XBRL
  panel, where cumulative-only tagging is one bank's quirk, this is how *every*
  `RIAD` item behaves for *every* bank. Quarters are recovered by differencing,
  **per charter and before the rollup** — otherwise a holding company that
  acquires a bank mid-year books that bank's whole year to date as one quarter.
- **The second row is not data.** Each bulk file has MDRM codes on row 1 and
  human labels on row 2. A reader that starts at row 2 gains an institution
  whose every field is a caption.
- **`CONF` is not zero.** A withheld line read as zero reports a bank's
  confidential exposure as an absence of exposure.
- **The relationship graph is dated.** `DT_END = 99991231` means open; anything
  else closed. Reading the graph as current puts SunTrust Bank under Truist in
  2014. Every quarter resolves its charter set against the graph as it stood
  then.
- **The EIN join has a leading zero.** NIC stores `ID_TAX` as a number and drops
  it; EDGAR keeps it. Joining the raw strings misses Citizens Financial Group
  (`050412693` against `50412693`), State Street and Santander USA — and
  Citizens then fell through to a name match, where there is an *unrelated*
  active bank holding company also called Citizens Financial Group, Inc.
- **The sum of nothing is zero.** Polars sums an all-null column to 0, so a
  column no charter reported rolled up as 0.0 rather than null: CET1 of 0.0
  for every bank before 2015, nonaccrual of 0.0 for every bank before 2017.
  The rollup now keeps null.
- **RC-N had no total row before 2017.** Items 1403/1406/1407 exist from
  2017Q1, so a build that reads only them carries nothing for 2013–2016. The
  total is built from fourteen category rows, checked against the form's own
  total from 2017 on (99.6% tie) — which is how it emerged that agricultural
  loans and real-estate loans to non-US addressees are memoranda inside other
  rows, and that form 031's foreign-office loans sit on their own `RCFN` line.
- **F180 is not nonaccrual.** RC-N lays out owner-occupied CRE as F178
  (30–89), F180 (90+), F182 (nonaccrual). The nonaccrual columns read the
  90-days-past-due one; JPMorgan's nonaccrual owner-occupied CRE came out at
  $1m.
- **Push-down accounting restarts the year.** An acquired charter's
  year-to-date begins again on the acquisition date, so differencing Fleet
  National Bank's 2004Q2 against its Q1 gave charge-offs of −$115m. A fall in
  a gross flow that cannot fall marks the restart, and the quarter is taken
  as the year-to-date since it.
- **Pooling restates the survivor.** A common-control merger has the survivor
  report income as if combined from January 1, so its next difference carries
  the absorbed charter's whole year to date — already counted under that
  charter's own RSSD. NIC's accounting-method flag says which mergers these
  are and the amount is taken back out.
- **Acquisitions are not transformations.** NIC's transformations table
  records mergers and failures; a company bought and kept as a subsidiary —
  Countrywide, Merrill Lynch, Bear Stearns, MUFG Americas — appears only as a
  control relationship that begins on the closing date. Both tables are read.
- **NIC's attribute files omit real filers.** Discover Bank, MUFG Union Bank,
  FirstMerit Bank and National City Bank have no attributes row. The Call
  Report roster is the authority on who is a depository, and supplies the
  names NIC lacks.

## Identity: which RSSD is which bank

NIC carries no CIK, so `scripts/resolve_rssd.py` bridges on **EIN** — a federal
tax identifier both registries collect independently from the filer — rather
than on company name. Names are used only for the IHCs, which have no SEC
registration to carry an EIN. Every match is written to `rssd_resolution.csv`
with the evidence that produced it, so a name match is visibly weaker than a tax
match rather than indistinguishable from one.

Two refinements were needed and both came from the data:

- **Candidates are ranked by whether they own a bank.** Three distinct *active*
  holding companies are called some form of "Citizens Financial", one of them a
  $220bn DFAST participant and another the owner of a single bank in West
  Virginia. Comerica, Valley National and Synovus each have a plausibly-named
  sibling entity with no charter under it. Having a Call Report filer underneath
  is the only criterion that tests what the panel actually needs.
- **A firm is not one RSSD for all time.** Zions Bancorporation merged its
  holding company into its own bank in 2018: RSSD 1027004 until then, 276579
  after, with a different EIN and no parent. `Holding.also_rssd` carries the
  other era, and the quarter's filers are the union — seven charters before the
  merger, one after.

