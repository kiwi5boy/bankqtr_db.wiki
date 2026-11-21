The FFIEC panel's floor is **2001Q1**, and reaching it is not simply a longer
window: before 2013 the organisation summed is not the 2026 RSSD's own subtree
but its **lineage**. This page has two halves — what a reader of the long window
needs to know, then the build record of how it was derived.

## Using the long window

The panel's floor is 2001Q1, and before 2013 — and in a good many quarters
after — the organisation summed is not the 2026 RSSD's own subtree but its
**lineage**: every predecessor later merged, acquired or failed into it, for
every quarter that predecessor still stood on its own. `rssd_lineage.csv` is
the map (<!--stats:lineage-predecessors-->1,680<!--/stats--> predecessors of <!--stats:ffiec-banks-->38<!--/stats--> firms;
<!--stats:lineage-fdic-assisted-->95<!--/stats--> of them FDIC-assisted failures, <!--stats:lineage-acquisitions-->126<!--/stats--> acquisitions
that NIC records only as a change of control),
and every bank-quarter says how much of it is reconstructed:

| Column | Meaning |
|---|---|
| `has_predecessor`, `predecessor_count`, `predecessors` | summed across organisations that were separate at the time, and which |
| `predecessor_failed` | includes an institution that subsequently failed — the stress observations |
| `n_insured_not_filing` | insured depositories in the tree that filed no Call Report (TFR-filing thrifts before 2012Q1): without `--tfr` the sum is a floor |
| `n_tfr_backfilled` | how many of those were recovered from FDIC BankFind (`--tfr` builds only) |
| `deposits_uninsured_coverage_pct` | share of the firm's deposits in charters that reported an uninsured estimate; RC-O item 2.a is a filer's option |
| `rcn_total_built` | RC-N total built from category rows (the form had none before 2017) |
| `n_flow_resets` | charters whose income statement restarted that quarter (push-down accounting) |

Three consequences to read before using the long window:

- **Thrifts are invisible before 2012Q1 unless you build with `--tfr`.**
  Washington Mutual, Golden West, Countrywide Bank, Sovereign, ING Direct and
  IndyMac filed a Thrift Financial Report, which CDR does not hold. Without
  the backfill they are in the lineage and contribute nothing, and JPMorgan's
  loan book jumps by WaMu's entirety at 2008Q3. `n_insured_not_filing` says
  where that happens; [the thrift gap](Going-Back-to-2001#the-thrift-gap) says what closes it.
- **A firm tracked in its own right is never also its acquirer's history.**
  Discover Bank is Discover's row until Discover's last filing and Capital
  One's only afterwards.
- **The 2013–2026 rows changed too.** Truist carries SunTrust from 2013Q1;
  First Citizens carries CIT and SVB; the EDGAR cross-check compares such rows
  against the standalone SEC filer and they legitimately differ — read
  `source_diff_summary.csv` on the rows with `has_predecessor = false`. And
  four defects in the previous build are corrected: the all-null-to-zero
  rollup, the missing RC-N totals for 2013–2016, the CRE nonaccrual columns
  reading the wrong RC-N column, and null C&I charge-offs for every 041 filer.

Twenty-odd variables were added for the window — noncurrent loans and the
Texas ratio, delinquency and nonaccrual by loan category, TDRs, segment
charge-off rates, unused commitments, brokered deposits and wholesale funding,
tangible common equity, the pre-Basel III capital items, PPNR — and two
coarser partition leaves (`loans_cre_nonfarm_nonres`,
`loans_consumer_installment`) carry CRE and consumer lending continuously
across the 2007 and 2011 form changes that the finer columns cannot cross.
`call_panel_build_info.json` records every one with its items, its rationale
and its comparability caveats; [Going Back to 2001](Going-Back-to-2001)
records how the lineage is derived and what the form changes required.

## The thrift gap

An OTS-supervised savings institution filed a **Thrift Financial Report**, not
a Call Report, until the TFR was retired after 2011Q4. CDR holds nothing for
those institutions, so the largest thrifts of the last cycle sit in the
lineage and contribute zero to every quarter they existed. The effect is not
subtle: JPMorgan's loan book rises **44.2%** at 2008Q3, the quarter its Call
Report first consolidates Washington Mutual, and reads as growth.

The FDIC compiles its own quarterly series from whichever report an insured
institution filed and publishes it on one schema. That is the whole reason
this is closeable: the TFR numbers exist, mapped into common fields, and it is
only the FFIEC bulk files that are Call-Report-only.

```bash
uv run python scripts/build_call_panel.py                 # the gap is measured here
uv run python scripts/fetch_call.py --tfr                 # then fetched
uv run python scripts/build_call_panel.py --tfr           # then folded in
```

Three steps because which institutions are missing is a property of the
*panel* — it depends on the lineages, so on the universe — and because
fetching and building stay separate on the same terms as everywhere else here:
`build_call_panel --tfr` reads only what is cached and never goes to the
network.

| | Without `--tfr` | With |
|---|---:|---:|
| bank-quarters | <!--stats:plain-bank-quarters-->3,711<!--/stats--> | **<!--stats:ffiec-bank-quarters-->3,798<!--/stats-->** |
| charter-quarters | <!--stats:plain-charter-quarters-->31,404<!--/stats--> | **<!--stats:ffiec-charter-quarters-->32,898<!--/stats-->** |
| JPMorgan's 2008Q3 loan growth | **+44.2%** | −2.0% |

<!--stats:thrift-resolved-->74<!--/stats--> of the <!--stats:thrift-sought-->74<!--/stats--> non-filing depositories in this universe's lineages
resolve, for <!--stats:thrift-rows-->2,869<!--/stats--> quarterly rows. Washington Mutual arrives as a $307bn bank whose
nonaccruals run 2.9 → 9.7 $bn through 2007–2008, which is the observation the
long window exists for.

**The join is on RSSD, not on name.** BankFind's institution record carries
`FED_RSSD` and NIC's carries `fdic_cert`, so the two registries bridge on an
identifier each collects independently — the same standard `resolve_rssd`
holds the EIN bridge to, and for the same reason.

**The field names were settled by arithmetic, not by documentation.** Three
identities hold on the rows themselves, and `check_identities` measures them
on every build rather than asserting them:

| Identity | Settles | Held |
|---|---|---:|
| `LNLSGR − LNATRES == LNLSNET` | gross loans, not loans net of the allowance | <!--stats:thrift-identity-gross-less-allowance-is-net-->2,869 / 2,869<!--/stats--> |
| `NALNLS + P9ASSET == NCLNLS` | nonaccrual **loans**, not nonaccrual assets | <!--stats:thrift-identity-noncurrent-is-nonaccrual-plus-90-->2,862 / 2,869<!--/stats--> |
| `DRLNLS − CRLNLS == NTLNLS` | the two sides of the charge-off, not the net figure | <!--stats:thrift-identity-charge-offs-less-recoveries-is-net-->2,869 / 2,869<!--/stats--> |

The second is the BankFind form of the trap that put nonaccrual owner-occupied
CRE at $1m on the RC-N side. The third matters because `panel.with_nco` builds
NCO as charge-offs less recoveries: a net figure handed to it would either be
overwritten or would misstate the gross line by the whole recovery rate.

Four things it deliberately does not do:

- **It is not a Call Report, and it costs the partition check on those rows.**
  Backfilled rows carry `source = "tfr"` at charter level and populate
  fourteen columns — the balance sheet, four loan categories, the credit
  stocks and both sides of the charge-off — and no others. The TFR's loan
  breakdown does not partition the way RC-C does, so a bank-quarter that
  includes one has loan categories the RC-C total does not cover, and
  `rcc_residual` reads as an over-count. It is therefore left **null** on
  those rows: <!--stats:ffiec-partition-unchecked-->796<!--/stats--> of <!--stats:ffiec-bank-quarters-->3,798<!--/stats--> under `--tfr`, including M&T at 2003Q1, the single
  genuine over-count in the panel. The evidence is not lost, because it lives
  a level down — the partition still runs over all <!--stats:ffiec-partition-checked-->31,404<!--/stats--> Call
  Report charter-quarters and still ties for <!--stats:ffiec-partition-tied-->29,851<!--/stats-->. A build without `--tfr` keeps
  the holding-level check on every row. **That is the trade: the thrifts or
  the cross-foot, per bank-quarter.**
- **A charter that filed keeps its Call Report row.** The thrifts moved onto
  the Call Report in 2012Q1, so the two sources genuinely overlap at the
  boundary and the filed report wins.
- **A thrift is attributed only to the quarters its organisation owned it.**
  WaMu's own history runs from 2001 and it became JPMorgan's on 2008-09-25;
  the mapping comes from `unfiled_depositories`, so the two cannot disagree
  about who was missing whom.
- **`n_insured_not_filing` still counts what filed no Call Report.** That is
  what it means, and a reader comparing builds should see the same number.
  What was recovered is `n_tfr_backfilled` beside it.


---

# How the lineage was derived

*The build record: what the NIC graph gave, what the form changes required, and
what the extension did to the rows that already existed.*


The FFIEC panel now starts at **2001Q1**, the first quarter CDR offers, and
every firm in it is carried back through its **predecessors**: the
organisations that were later merged, acquired or failed into what is now
each 2026 DFAST institution. This note records what that required, what it
changed in the 2013–2026 rows that already existed, and what a user of the
longer window has to know. The shorter, operational version is in
[the summary above](Going-Back-to-2001#using-the-long-window); the decision log for every
variable is in `data/out/call_panel_build_info.json`.

```bash
uv run python scripts/fetch_call.py                  # 103 quarters, ~850 MB, NIC files
uv run python scripts/build_call_panel.py            # 2001Q1 onward, with lineage
uv run python scripts/build_call_panel.py --no-lineage --since 2013-01-01   # the old build
```

## Why the survivor's RSSD is the wrong entity before 2013

The universe is today's DFAST list, keyed on each firm's 2026 RSSD, and the
2013 build resolved that RSSD's charters quarter by quarter against the dated
NIC graph. That is exact for the entity that exists today and wrong for most
of the window. Wells Fargo in 2007 was Wells Fargo *and Wachovia*, two
organisations of similar size; PNC was PNC and National City; Truist was BB&T
and SunTrust and Colonial. A panel that carries only the survivor's own RSSD
back to 2001 shows Wells Fargo's loan book doubling at 2008Q4, reads it as
growth, and loses exactly the institutions whose 2007–2009 deterioration is
the reason to go back that far.

So the organisation summed in each quarter is its **lineage**: its own
subtree plus the subtree of every predecessor still standing on its own that
quarter. `callrpt_db/lineage.py` resolves the map; `panel.universe_filers`
applies it; `rssd_lineage.csv` is the map itself.

## Where the lineage comes from

NIC publishes a fourth structure file the package did not previously read,
**transformations**, recording every event in which one entity's balance
sheet passed to another. Its codes were read off the NIC data dictionary,
not guessed:

| `TRNSFM_CD` | Meaning | Used |
|---|---|---|
| 1 | Charter discontinued — merger or purchase and assumption | yes |
| 9 | Charter retained under a new RSSD, 95%+ of assets transferred | yes |
| 50 | Failure, government assistance provided | yes → `fdic_assisted` |
| 5, 7 | Split / sale of 40–94% of assets; predecessor continues | no |

The attributes table carries an independent record of failure
(`REASON_TERM_CD` 4 or 5), and the two agree on every case checked —
Washington Mutual, Colonial, First Republic, Park National. The union is
taken.

### The walk runs over members, not over the top entity

Washington Mutual Bank was sold by the FDIC to JPMorgan Chase *Bank*, a
charter, not to JPMorgan Chase & Co. Countrywide was merged into a Bank of
America subsidiary. A walk over the holding company's own transformations
finds Bank One and Fleet and misses both. So, for every quarter end from
2026Q3 back to 2001Q1, the organisation's *members* — own roots, every
predecessor still standing, and everything the dated graph puts beneath them
— are the set whose absorptions are examined, and an event counts only when
its successor was a member at the quarter end it falls in. A predecessor
found in 2008 is already a root when 2007 is examined, so SouthTrust (into
Wachovia, 2004) is Wells Fargo history and the FBOP banks (into U.S. Bank,
2009) are US Bancorp's.

### Acquisitions are not transformations

Countrywide Financial, Merrill Lynch & Co., Bear Stearns, MUFG Americas and
Golden West were **bought and kept as subsidiaries**. NIC records no
transformation until the shell is dissolved — 2013 for Merrill, never for
Countrywide — by which time the banks beneath it have long since been moved.
What NIC does record is a control *relationship* beginning on the closing
date. The second discovery rule therefore treats as a predecessor any entity
that was outside the organisation at the previous quarter end, is inside it
at this one, joined through a relationship that began in between, existed
before the quarter, and is or owns a depository. Such rows carry
`transformation_code = ACQ` and `succession_type = merger`. 125 were found,
and where such an entity's shell is later dissolved the acquisition date is
the one recorded, not the dissolution (MUFG Union Bank: 2022-12-01, not its
2023 merger into U.S. Bank).

### Three kinds of succession

| `succession_type` | What it means | Adds history? |
|---|---|---|
| `merger` | an outside organisation absorbed whole (or acquired and kept) | yes |
| `fdic_assisted` | the predecessor failed and the FDIC arranged the disposition | yes — the stress observations |
| `reorg` | the predecessor was already a member when absorbed (Chase Bank USA into JPMorgan Chase Bank; Zions' holding company into its own bank) | no — its reports were already summed |
| `self` | the firm's own top entity (and Zions' dissolved one) | — |

Reorgs are listed because the file should be complete and because they are
the events that restate year-to-date flows (below).

### What is deliberately not done

- **A firm tracked in its own right keeps its own row.** Discover Bank is
  Discover's until Discover's last filing and Capital One's only afterwards.
  `universe_filers` claims every firm's own charters first and predecessor
  charters second; a charter is never claimed twice in a quarter, and the
  lineage file marks the case `tracked_separately`.
- **A predecessor dated on a quarter end is claimed from both sides.** The
  merger date is inclusive at both ends of `effective_from..effective_to`,
  because the dated graph can put the charter under either parent on that
  day; the per-holding set union dedupes it. A charter reached through two
  live predecessors — the holding company that was merged, and the charter
  itself when later folded into a sibling — is attributed to the outside
  organisation, so `predecessors` names what was bought.
- **Thrifts are the gap the Call Report cannot close.** Washington Mutual,
  Golden West, Countrywide Bank, Sovereign, ING Direct, Hudson City, IndyMac
  and E\*TRADE Bank filed a Thrift Financial Report, not a Call Report, until
  2012Q1, and CDR has nothing for them. Their lineage rows are written — the
  succession is real — and `n_insured_not_filing` counts, per bank-quarter,
  the insured depositories in the organisation's tree that filed nothing CDR
  holds, so a reader can see where the synthetic history is a floor.
  JPMorgan's 2008Q3 loan book jumps by WaMu's entirety for this reason; it is
  flagged, not hidden. NIC's coverage of thrift holding companies before the
  Fed took them over in 2011 is thin (Golden West's holding company record
  ends in 2001), so the gap count is itself a floor.
- **NIC's attribute files omit real filers.** Discover Bank, MUFG Union
  Bank, FirstMerit Bank, National City Bank and PNC Bank Delaware have no row
  in either attributes file. The walk therefore takes the set of every RSSD
  that ever filed a Call Report as its definition of "is a depository", and
  the lineage file names such entities from the Call Report roster.

## Closing the thrift gap

The bullet above is what the panel does without `--tfr`. With it, the gap is
closed from a second source, and the finding that made that possible is worth
stating plainly: **the TFR data exists** — it is only the FFIEC bulk files
that are Call-Report-only. The FDIC compiles its own quarterly series from
whichever report an insured institution filed and publishes it on one schema
through BankFind, so an OTS thrift's 2001–2011 history is there, mapped into
common fields.

```bash
uv run python scripts/build_call_panel.py                 # measures the gap
uv run python scripts/fetch_call.py --tfr                 # fetches it
uv run python scripts/build_call_panel.py --tfr           # folds it in
```

Three steps, because which institutions are missing is a property of the panel
— it depends on the lineages — and because fetching and building stay separate
here as everywhere else: `build_call_panel --tfr` reads only the cache.

`callrpt_db/tfr.py` does the work. <!--stats:thrift-resolved-->74<!--/stats--> of the <!--stats:thrift-sought-->74<!--/stats--> non-filing
depositories in this universe's lineages resolve, for <!--stats:thrift-rows-->2,869<!--/stats--> quarterly
rows over 2001–2012,
with every mapped field populated on 100% of them.

### What it changes

| | Without | With |
|---|---:|---:|
| bank-quarters | <!--stats:plain-bank-quarters-->3,711<!--/stats--> | <!--stats:ffiec-bank-quarters-->3,798<!--/stats--> |
| charter-quarters | <!--stats:plain-charter-quarters-->31,404<!--/stats--> | <!--stats:ffiec-charter-quarters-->32,898<!--/stats--> |
| JPMorgan 2008Q3 loan growth | +44.2% | −2.0% |

The JPMorgan line is the whole point. Washington Mutual arrives as a $307bn
bank with $241bn of loans at 2008Q2 and nonaccruals running 2.9 → 9.7 $bn
through 2007–2008, so the step at the acquisition date becomes an ordinary
quarter and the deterioration that preceded it is in the panel rather than
absent from it.

### The two joins, and how each was established

**RSSD to certificate, not name to name.** BankFind's institution record
carries `FED_RSSD`; NIC's entity record carries `fdic_cert`. Every one of the
69 has a certificate in NIC, so the bridge is an identifier each registry
collects independently — the same standard `resolve_rssd` holds the EIN bridge
to, and for the same reason: a name match is weaker and there is more than one
"Citizens Financial".

**Field to column, by arithmetic.** BankFind's names do not say what they
mean, and two pairs are the same trap RC-N sprang when F180 was read as F182.
Three identities settle them, and `tfr.check_identities` measures them on
every build rather than asserting them, so a change in what BankFind publishes
shows up as a falling ratio instead of as silently different numbers:

| Identity | Settles | Held |
|---|---|---:|
| `LNLSGR − LNATRES == LNLSNET` | `loans_total` is gross, not net of the allowance | <!--stats:thrift-identity-gross-less-allowance-is-net-->2,869 / 2,869<!--/stats--> |
| `NALNLS + P9ASSET == NCLNLS` | `nonaccrual_total` is nonaccrual **loans**, not assets | <!--stats:thrift-identity-noncurrent-is-nonaccrual-plus-90-->2,862 / 2,869<!--/stats--> |
| `DRLNLS − CRLNLS == NTLNLS` | charge-offs and recoveries, not the net figure | <!--stats:thrift-identity-charge-offs-less-recoveries-is-net-->2,869 / 2,869<!--/stats--> |

The third is not a nicety. `panel.with_nco` builds NCO as gross charge-offs
less recoveries, so a net figure mapped to `nco_total` would be overwritten by
that subtraction, and one mapped to `charge_offs_total` would understate the
gross line by the whole recovery rate. Both sides are mapped instead, and both
are in `mdrm.FLOW_COLUMNS`, so `quarterize` differences them per charter and
before the rollup exactly as it does the Call Report's own year-to-date flows.

### What it deliberately does not do

- **It is not a Call Report, and it costs the partition check on those rows.**
  Backfilled rows carry `source = "tfr"` at charter level and populate
  fourteen columns and no others. The TFR's loan breakdown does not partition
  the way RC-C does, so a bank-quarter that includes one has loan categories
  its RC-C total does not cover and `rcc_residual` reads as an over-count —
  553 spurious `rcc_partition_over` flags, when it was computed anyway. It is
  left null on those rows instead: <!--stats:ffiec-partition-unchecked-->796<!--/stats--> of <!--stats:ffiec-bank-quarters-->3,798<!--/stats-->, and M&T at 2003Q1, the one
  genuine over-count in the panel, is among them because that row carries a
  thrift too. The evidence survives a level down — the partition still runs
  over all <!--stats:ffiec-partition-checked-->31,404<!--/stats--> Call Report charter-quarters and still ties for <!--stats:ffiec-partition-tied-->29,851<!--/stats--> — and
  a build without `--tfr` keeps the holding-level check on every row. The
  trade is the thrifts or the cross-foot, per bank-quarter.
- **A charter that filed keeps its Call Report row.** The thrifts moved onto
  the Call Report in 2012Q1, so the sources overlap at the boundary and the
  filed report — the one on the panel's own form — wins.
- **A thrift is attributed only to the quarters its organisation owned it.**
  The mapping is `unfiled_depositories` expanded back into rows rather than a
  second walk of the graph, so the backfill and the gap count cannot disagree
  about who was missing whom. WaMu's own history runs from 2001; it becomes
  JPMorgan's on 2008-09-25.
- **`n_insured_not_filing` still counts what filed no Call Report.** That is
  what the column means and a reader comparing builds should see the same
  number; `n_tfr_backfilled` beside it says how much was recovered.
- **Nine of the 69 do not resolve in `/institutions`** but do return
  financials, so the count of institutions with a BankFind *record* and the
  count with *data* are not the same number. The build info records both.

## What the panel carries for it

Per bank-quarter: `has_predecessor`, `predecessor_count` (distinct
predecessor organisations summed), `n_predecessor_charters`, `predecessors`
(their RSSDs), `predecessor_failed` (a summed charter, or the predecessor it
came through, later failed), `n_insured_not_filing` / `insured_not_filing`
(the thrift gap), `rcn_total_built` (RC-N total built from categories, see
below) and `n_flow_resets` (charters whose income statement restarted that
quarter). `call_panel_flags.csv` repeats the first three as rows
(`predecessor_history`, `predecessor_failed`,
`insured_depository_not_filing`) so a filter on the flags file finds them.
The charter file carries `via_rssd` and `via_type` per charter-quarter.

## Flows across a merger: two more traps

The existing rule — difference year-to-date flows **per charter, before the
rollup** — is necessary and not sufficient. Two accounting conventions break
it, and both produced large wrong numbers before they were handled:

- **Pooling restates the survivor.** When one charter is merged into another
  under common control, the survivor reports income *as if combined from
  January 1*. Its next difference then contains the absorbed charter's whole
  year to date — quarters that charter had already filed itself. NIC's
  `ACCT_METHOD = 1` marks these; `quarterize` subtracts the predecessor's
  previous-quarter year-to-date from the survivor's quarter. 219
  charter-quarters were adjusted.
- **Push-down restarts the acquired.** When a charter is acquired and the
  purchase price is pushed down to its books, its income statement begins
  again on the acquisition date, and its next year-to-date covers only the
  weeks since. Differenced against the previous quarter's full year-to-date
  that is a large negative: Fleet National Bank's 2004Q2 charge-offs,
  LaSalle's 2007Q4, National City's and Wachovia's 2008Q4. A restart is
  recognised when any gross flow that cannot fall (charge-offs, recoveries,
  interest income and expense, noninterest expense) has fallen; the quarter is
  then the year-to-date since the restart and `flow_reset` marks the row. What
  is lost is the charter's activity between the previous quarter end and the
  acquisition date; what is avoided is a negative loss.

Neither correction is exact, and both are documented as such in
`not_strictly_comparable` in the build info.

## The form changes under you

A 2001 start crosses four redesigns of the schedules. Every break below was
*measured* — the first and last quarter each code carries a value, counted
over all ~8,900 filers in every one of the 102 bulk files — and the rule for
all of them is the same: the modern codes are `items`, the retired ones are
`alternatives`, and a column's meaning never changes across the break. Where
the old form cannot support the modern meaning, the modern column stays null
and a coarser column that is consistent across the whole window is added
beside it.

| Quarter | Change | Handling |
|---|---|---|
| 2002Q1 | closed-end 1-4 family split into first/junior liens (RC-N, RI-B); fed funds & repos split | alternatives |
| 2007Q1 | construction and nonfarm nonresidential each split in two on RC-C, RC-N, RI-B, RC-L; leases split | `loans_construction`, **`loans_cre_nonfarm_nonres`** and `loans_lease` continuous; owner-occupied / investor null before 2007. Through 2007 the old codes are carried as derived totals and tie to the detail exactly (1415 = F158 + F159 for all 4,722 filers reporting both), so the most-complete-variant rule picks the detail |
| 2010Q1 | RC-C item 9 reorganised around nondepository FIs; RC-L other commitments split | `loans_other_total` continuous (the pre-2010 `1564` line added); `loans_nondepository_fi` null before |
| 2011Q1 | other loans to individuals split into auto and other (RC-C, RC-N, RI-B); TDRs by category | **`loans_consumer_installment`**, `charge_offs_consumer_noncard` continuous; `loans_auto`, `loans_consumer_other` null before |
| 2015Q1 | Basel III RC-R | as before: `cet1_capital`, `tier1_capital`, `total_capital`, `risk_weighted_assets` null before 2015Q1. The prior regime is carried under its own names, `*_basel1`, never spliced; `tier1_leverage_ratio` splices the numerators over RC-K average assets and says so |
| **2017Q1** | **RC-N gains a total row** | before it the totals are the sum of fourteen category rows — see below |
| 2018Q2 | goodwill moves RC → RC-M; other intangibles replaced by total intangibles | `goodwill` read from either schedule, never both; `intangibles_total` is 2143 or 3163 + 0426 |
| 2023Q1 | ASU 2022-02 replaces TDRs | `loans_tdr_accruing` continues under the broader definition; flagged |

### RC-N had no total before 2017

Items 1403/1406/1407 exist from 2017Q1 and not before. The 2013 build read
only them and — because the rollup summed all-null charters to zero — carried
**0.0** for nonaccrual and past-due totals in every one of its 2013–2016
bank-quarters, and for every ratio on them. Before 2017 the total is now the
sum of the category rows, and the category grid is checked against the form's
own total from 2017 on: it ties for 99.6% of filers. Getting there took three
findings, all from the data:

- **Agricultural loans are a memorandum.** They look like a row and the same
  dollars sit inside "all other loans"; for 877 of the 1,017 filers reporting
  agricultural past-dues in 2001Q1 the two lines are identical. Counting
  both put 523 filers over the 2017Q1 total.
- **Real-estate loans to non-US addressees are a memorandum too.** Mercantil
  Bank's sum came out 60% over by exactly that line.
- **Form 031's real-estate rows are domestic only.** The loans booked abroad
  are one line on the `RCFN` prefix (B572–B574); with it, 49 of the 70 031
  filers that were short tie exactly.

`rcn_total_built` marks the rows where the total was built. The same grid
fixes a second defect: `nonaccrual_cre_owner_occupied` and
`nonaccrual_cre_investor` were reading F180/F181, the **90-days-past-due**
column; nonaccrual is F182/F183.

### The null-versus-zero rollup

`roll_up` summed each column over a holding company's charters with Polars'
`sum`, whose sum of all-null is 0. Every column no charter reported was 0.0
rather than null at holding level — CET1 before 2015, the RC-N totals before
2017, and everything pre-2007 or pre-2011 would have joined them. It is now
null. This is the change most likely to be visible in a 2013–2026 comparison
against the previous build, and it is a correction.

## Variables added

Each is on the form since before 2001 under one code or another, and each
exists because the 2001–2012 window is where it earns its keep. The full list
with items and rationale is `variables_added` in the build info; the ones that
matter most for a stress model:

| Variable | Why |
|---|---|
| `noncurrent_total`, `noncurrent_ratio`, `reserve_to_noncurrent` | the FDIC's noncurrent definition; the series in every published GFC study |
| `texas_ratio` | the failure predictor that worked in 2009–2011 |
| `dpd_30_89_*`, `dpd_90_plus_*`, `nonaccrual_*` by category | early-stage delinquency by loan type; residential and construction 30–89 turned up in 2006, four quarters ahead of nonaccruals |
| `loans_tdr_accruing`, `tdr_pct` | the 2009–2012 restructuring wave |
| `nco_rate_construction`, `_cre_nonfarm_nonres`, `_multifamily`, `_resi`, `_home_equity`, `_consumer_noncard`; `provision_rate` | segment loss rates: the calibration targets |
| `commitments_*` (six RC-L lines), `standby_letters_of_credit`, `commitments_total`, `commitments_to_loans` | the unfunded pipeline drawn in a stress |
| `deposits_brokered`, `brokered_deposits_pct`; `fed_funds_repo_purchased`, `borrowings_other`, `wholesale_funding_pct` | the funding profile of the institutions that failed |
| `goodwill`, `intangibles_total`, `preferred_stock`, `tangible_common_equity`, `tce_ratio`, `equity_to_assets` | capital as the market re-measured it in 2008–2009; TARP preferred deducted |
| `tier1_capital_basel1`, `total_capital_basel1`, `risk_weighted_assets_basel1`, the two ratios, `tier1_leverage_ratio` | regulatory capital through two cycles under the definitions then in force |
| `interest_income`, `interest_expense`, `ppnr`, `ppnr_rate`, `roa`, `nii_to_avg_assets`, `assets_average`, `loans_average` | pre-provision net revenue, the quantity DFAST projects |
| `securities_htm`, `securities_htm_fair_value`, `securities_afs_amortized_cost`, the two unrealised columns | 2022–2023, and the 2008 private-label MBS marks |

Every new column with a structural break carries it in
`not_strictly_comparable` in the build info.

## What it did to the 2013–2026 rows

The existing rows change in four ways, all intended:

1. **Predecessors inside the window.** Truist now carries SunTrust from
   2013Q1, not 2019Q4; First Citizens carries CIT and SVB; JPMorgan carries
   First Republic; Huntington carries FirstMerit and TCF; Fifth Third carries
   MB Financial; KeyCorp carries First Niagara; M&T carries Hudson City and
   People's United. These rows are the 2026 firm's pro-forma past and say so
   (`has_predecessor`). The EDGAR cross-check (`source_diff.csv`) compares
   them against the standalone SEC filer and they legitimately differ; the
   cross-check summary should be read on the rows with `has_predecessor =
   false`, where agreement is what it was (Bank of America's loan book agrees
   within 0.5% in 87% of quarters).
2. **Nulls where there were zeros** (above).
3. **RC-N totals for 2013–2016**, and the CRE nonaccrual columns, corrected.
4. **C&I charge-offs, recoveries, nonaccrual and 30–89 past due for every
   form 041 filer**, which were null because only the 031 by-addressee items
   were mapped.

## Before and after

`call_panel_coverage_delta.csv` has the full table; the build log prints its
head. <!--stats:plain-delta-before-->1,964<!--/stats--> bank-quarters became <!--stats:plain-delta-after-->3,711<!--/stats--> (+<!--stats:plain-delta-added-->1,747<!--/stats-->);
<!--stats:plain-firms-->38<!--/stats--> firms; <!--stats:plain-build-columns-->278<!--/stats--> columns. The
firms that gained most are the ones whose 2026 entity is young and whose
history is all predecessors — RBC US (City National, from 2001Q1), Barclays
US, BNP Paribas USA (BancWest), UBS Americas — followed by the serial
acquirers (Huntington, PNC, Fifth Third, M&T, +48 each). The 95 FDIC-assisted
predecessors put `predecessor_failed = true` on the quarters before each
failure: Colonial in Truist's 2001–2009Q2, the FBOP banks in US Bancorp's,
Silver State, Alliance and Vineyard in Zions'.
