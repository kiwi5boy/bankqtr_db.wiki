How to add a variable, a bank, a disclosure or an era to either build. The two
packages extend differently because their sources do.

## EDGAR panel — `bankqtr_db`


- **New variable**: add a `VarDef` in `variables.py`. The XBRL path, the HTML
  path and the coverage report all read from that one definition.
- **New ratio**: add a `RatioDef`; it is computed automatically wherever its
  inputs exist.
- **New bank**: add a `Bank` to `config.py`, and an `IRSource` to `ir.py` if
  its IR site is reachable — without one it still works, falling back to the
  8-K exhibits.
- **New HTML disclosure**: add a `TableSpec` in `html_fallback.py` where the
  row label names the variable, or a `GridSpec` where the **column** does —
  a past-due bucket or an origination year. A `GridSpec` needs a `caption`
  that matches before the table is read, because a column reader keyed on year
  headers will otherwise read an ordinary comparative table as a vintage one.
  A spec introducing a column the panel has never had also needs it named in
  `reconcile.HTML_NEW_COLUMNS` — `grid_columns()` derives the grid specs' own
  entries, and `test_every_grid_column_may_be_created_by_the_merge` holds the
  two together — and its name prefix added to `reconcile._SUBSET_OF_LOANS` if
  it is a slice of the loan book, so the plausibility ceiling applies to it.
- **New IR disclosure**: add an `IRTableSpec` (for a schedule) or a
  `PhraseSpec` (for a slide caption) in `ir_extract.py`. A spec that populates
  a column no filing carries also needs its `RatioDef`s in `variables.py` and
  an entry in `reconcile.NOT_APPLICABLE` for the business models it cannot
  apply to.
- **Unmapped members**: `taxonomy.unmapped()` reports dimension members seen but
  not mapped. An unmapped member means a bank's disclosure is silently missing
  from the panel, so the build prints the count on every run.
- **An older filing era**: element *and* axis names both changed in the 2018
  taxonomy, and both are handled the same way — append the legacy name to the
  tuple in `variables.py` or `instance.PROMOTED_AXES`, never prepend. Ranking
  is by position for tags, and by `panel.MODERN_LOAN_AXES` for axes, so a
  legacy name is reached only where a filing carries nothing else. Getting that
  backwards rewrites the modern panel rather than extending it;
  the [Extending to 2013](Extending-to-2013) page records what happened when the axis half of that
  rule was missing.
## FFIEC panel — `callrpt_db`


- **New variable**: add an `ItemSpec` in `mdrm.py`. Give it `alternatives` if
  some filers report a coarser line instead, and `prefixes` if it is not an
  ordinary balance-sheet item.
- **New partition check**: add a `PartitionCheck`. Any schedule stating its own
  total can be cross-footed the way RC-C is.
- **New check where the form states no total**: add a `BoundCheck` instead. It
  asserts only that a subset does not exceed the set it is drawn from, which
  is all RC-C Part II and RC-O guarantee. Prefer a `PartitionCheck` wherever
  one is possible — it is the stronger statement.
- **A new item's meaning**: read it off the schedule's own label row
  (`schedules.labels`) rather than from the code number. RC-C Part II
  alternates loan *counts* with balances under adjacent codes, and a count
  read as a balance passes every check in this package.
- **New bank**: add it to `bankqtr_db/config.py` and rerun
  `scripts/resolve_rssd.py --write-config`; the RSSD, the charter set and the
  evidence are all derived.
- **An older code for an existing item**: append it as an `alternatives`
  group, coarsest first, never as a new item; the most-complete-variant rule
  then prefers the modern detail wherever a filer reports it. The partition
  checks and `test_rcn_categories_reproduce_the_forms_total` say exactly what
  a change did across every filer.
- **A new predecessor rule**: `lineage.resolve` has two — transformations into
  a member, and relationships that bring an outsider in. Anything added there
  must keep `test_predecessor_and_successor_in_the_same_quarter_are_not_both_summed`
  green.


## Counts quoted in prose

Figures that describe a *build* rather than the text — row counts, column
counts, the window, the number of tests — are **not maintained by hand**. They
drifted once already: the README claimed 3,741 bank-quarters while the parquet
beside it held 3,763, and nothing rendered differently.

Each is wrapped in a sentinel, in the README and in these wiki pages alike:

```markdown
the FFIEC panel — <!--stats:ffiec-extent-->3,763 rows, 38 firms, 279 columns<!--/stats-->
```

`scripts/sync_doc_stats.py` rewrites what sits between the markers. The comment
renders as nothing, so the sentence still reads like a sentence.

```bash
uv run python scripts/sync_doc_stats.py --check              # fail if stale
uv run python scripts/sync_doc_stats.py --write              # rewrite in place
uv run python scripts/sync_doc_stats.py --write --wiki ../bankqtr_db.wiki
uv run python scripts/sync_doc_stats.py --refresh-stats      # after a full build
```

The `.github/workflows/doc-stats.yml` workflow runs this on every push to `main`
that touches a panel, the tests or the script, and pushes the corrected README
and wiki back. A pull request gets `--check` instead, which reports rather than
rewrites.

**Adding a new figure.** Add the key to `values()` in the script, then wrap the
number in the document. An unknown sentinel key is always an error, so a typo
fails the build rather than silently leaving the old number in place.

**Where the numbers come from.** `data/*.parquet` are committed, so CI reads
them directly — they are the authority for rows, columns, distinct banks and the
window. Figures only a full build knows, such as charter-quarters, live in
`data/out/call_panel_build_info.json`, which is gitignored; `--refresh-stats`
copies the handful the documents quote into the committed
`data/panel_stats.json`. CI cross-checks that file against the panels on every
fact they share, so a stale one is caught rather than propagated.

**Recording both builds.** The documents compare the shipped `--tfr` panel
against the plain one, and `data/out/` holds one build at a time. Each refresh
files the build it finds under the variant its own `tfr` flag names and carries
the other forward, so run it after each:

```bash
uv run python scripts/build_call_panel.py        && uv run python scripts/sync_doc_stats.py --refresh-stats
uv run python scripts/build_call_panel.py --tfr  && uv run python scripts/sync_doc_stats.py --refresh-stats
```

Keys for the shipped build are unprefixed (`ffiec-charter-quarters`); the
comparison build is `plain-` (`plain-bank-quarters`).

**The test for whether a figure can be automated is whether the artefacts carry
_both halves_ of it.** `72 of the 72 non-filing depositories resolve, for 2,749
quarterly rows` is safe — `sought`, `resolved` and `rows` are all recorded by the
same build, so the sentence stays internally consistent however it moves.

[Extending to 2013](Extending-to-2013) is split by that test, and the split is
worth understanding because most build records will look the same.

Figures describing the panel *as it stands* pass, once both halves are made
computable. `N of 31 banks have all 28 quarters of 2013-2019` was not
automatable until `_early_coverage()` derived the count *and* the exceptions
from the panel together; now it is, and wrapping it corrected a claim that had
gone wrong in three places at once. The determinism check's `1,648 x 456`
likewise — the fact count was current and the column count was 92 behind.

Figures measuring *what one change did* fail it and are left alone: `newly
populated 6,162`, `changed 516`, element usage like "at 9 of 29 banks". These
came from diffing two builds during development and no artefact records either
side. `363 → 330` fails twice over, having been measured on a 2020-start panel
whose flag population is not the current one's.

The rule that falls out: **if you cannot recompute every number in a sentence,
do not wrap any of them.** A half-refreshed sentence states something no build
ever produced, which is worse than a stale one.

This is also why `scripts/build_call_panel.py` records `partition` and `tfr` in
its build info: those numbers were previously only logged, and a figure that
exists only in a log line is one nothing can check a document against.
