Everything needed to go from a clean checkout to a built panel. Both builds are
independent; you can run either on its own.

## The EDGAR build

```bash
uv sync
export BANKQTR_UA="you@yourdomain.com"          # SEC requires a real contact

uv run python scripts/fetch_facts.py            # companyfacts + submissions
uv run python scripts/fetch_instances.py --since 2020-01-01
uv run python scripts/fetch_ir.py --since 2020-01-01       # IR supplements
uv run python scripts/build_panel.py --since 2020-01-01 --html-fallback --ir
```

## The FFIEC build

The FFIEC build is independent and can be run on its own; it needs no EDGAR
data except the cached submissions the RSSD resolver reads EINs from. It
starts at **2001Q1** and follows each firm back through its predecessors:

```bash
uv run python scripts/fetch_call.py                      # 103 quarters, ~850 MB
uv run python scripts/build_call_panel.py                # 2001Q1 onward, with lineage
uv run python scripts/fetch_call.py --tfr                # the thrifts CDR has nothing for
uv run python scripts/build_call_panel.py --tfr          # ...folded in
```

See [Going Back to 2001](Going-Back-to-2001) before using the rows before 2013.

## The longer EDGAR window

The XBRL half of the panel reaches back to **2013**, and so, now, does the HTML
fallback:

```bash
uv run python scripts/fetch_instances.py --since 2013-01-01     # ~1,670 docs, 670 MB
uv run python scripts/build_panel.py --since 2013-01-01     --html-fallback --html-since 2013-01-01 --ir
```

The HTML window used to be held at 2020 on the grounds that the row-label
patterns were verified against post-2020 layouts. That was measured rather
than re-asserted: over the 423 cached filings the past-due grid yields **661
readings across 11 banks in 2012–2019**, and the 641 cells they and the older
specs contribute to the pre-2020 rows survive scale inference and both of
`reconcile`'s rejection rules — none of the 1,333 grid values exceeds its
bank's own loan book, and none is negative. `--html-since 2020-01-01` still
does the old thing if you want the narrower window.

**The origination-year columns stop at 2020 whatever you pass**, and not
because of the parser: CECL vintage disclosure is ASU 2016-13, so the table
does not exist in a 2019 filing. The spec finds 1,020 readings from 2020 on
and exactly zero before, which is the correct answer rather than a gap.

See [Extending to 2013](Extending-to-2013) for what the pre-CECL
dialect required and what it changed, and *Reading across 2020Q1* below before
using the longer window.

A full 2013-start build takes a few minutes: instance, IR and filing-HTML
parsing all run across cores, while every download stays serial behind the one
rate limiter in `edgar.py`. Output is byte-identical either way — set
`BANKQTR_WORKERS=1` to force the serial path if you ever need to check that.

See [Outputs](Outputs) for what each file in `data/out/` contains, and
[Data Dictionary](Data-Dictionary) for the columns.
