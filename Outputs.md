Both builds write to `data/out/`. Fetching and building are separate everywhere
here: every `build_*` script reads only what is already cached and never touches
the network, so a rebuild is reproducible.

## EDGAR panel — `bankqtr_db`


| File | Contents |
|---|---|
| `panel.parquet` / `.csv` | the bank-quarter panel |
| `panel_facts.parquet` | every extracted fact, long format, with dimensions |
| `panel_coverage.csv` | per bank and variable: how many quarters are populated |
| `panel_gaps.csv` | variables ranked by how many banks lack them |
| `panel_flags.csv` | bank-quarters failing a sanity check |
| `panel_build_info.json` | the window, settings, commit and cell-provenance counts of the build |

## FFIEC panel — `callrpt_db`


| File | Contents |
|---|---|
| `call_panel.parquet` / `.csv` | the holding-company panel — one row per firm-quarter, <!--stats:ffiec-banks-->38<!--/stats--> firms, <!--stats:ffiec-window-->2001Q1 – 2026Q2<!--/stats--> |
| `call_panel_charters.parquet` | one row per **bank charter** per quarter, each with the predecessor it came through |
| `call_panel_coverage.csv` | per bank and variable: how many quarters are populated |
| `call_panel_coverage_delta.csv` | before/after the lineage extension: quarters added per firm, and how many carry predecessor history |
| `call_panel_flags.csv` | bank-quarters failing a sanity check, or carrying synthetic (predecessor) history |
| `call_panel_build_info.json` | the window, settings, commit, cell counts — and the decision log for every schedule break and variable the 2001 window required |
| `rssd_lineage.csv` | every predecessor of every firm: who was absorbed into whom, when, and how (merger / fdic_assisted / reorg) |
| `rssd_resolution.csv` | how each firm was matched to its RSSD, with the evidence |
| `source_diff.csv` | EDGAR against FFIEC, per bank-quarter per variable |
| `source_diff_summary.csv` | the same, aggregated per bank and variable |
| `source_coverage.csv` | which firms each source reaches |

## Cross-source

`source_diff.csv`, `source_diff_summary.csv` and `source_coverage.csv` are written
by the FFIEC build and compare the two panels bank-quarter by bank-quarter — see
[Choosing a Source](Choosing-a-Source).

## How many rows to expect

Row counts depend on the flags, so `call_panel_build_info.json` is the authority
for any given build rather than a number written here. The panel currently
published on the [downloads page](https://keithcsqueensu.github.io/bankqtr_db/)
is a `--tfr` build:

| | Bank-quarters | Charter-quarters |
|---|---:|---:|
| shipped `--tfr` build | <!--stats:ffiec-rows-->3,763<!--/stats--> | <!--stats:ffiec-charter-quarters-->32,283<!--/stats--> |

A build **without** `--tfr` yields fewer of both — the thrifts sit in the lineage
and contribute nothing. It also keeps the holding-level partition check on every
row, which the `--tfr` build cannot. That trade is described under
[the thrift gap](Going-Back-to-2001#the-thrift-gap).
