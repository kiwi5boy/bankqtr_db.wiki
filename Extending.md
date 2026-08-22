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

