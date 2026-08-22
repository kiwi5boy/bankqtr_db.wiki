Bank-quarter panel databases for peer benchmarking, built **twice from two
independent sources**. One row per bank-quarter, columns per variable, with
provenance and coverage reporting attached.

| Package | Source | Entity | Output | Window |
|---|---|---|---|---|
| `bankqtr_db` | SEC EDGAR — XBRL, filing HTML, IR supplements | the holding company, as it reports itself | `panel.parquet` | <!--stats:edgar-window-->2013Q1 – 2026Q2<!--/stats--> |
| `callrpt_db` | FFIEC — CDR bulk Call Reports, NIC structure data | its bank charters, summed | `call_panel.parquet` | <!--stats:ffiec-window-->2001Q1 – 2026Q2<!--/stats--> |

They are not redundant. The EDGAR panel is what the market sees and covers the
whole consolidated firm; the FFIEC panel is a regulatory filing on a fixed form,
so its categories cross-foot, it reaches back to 2001, and it covers the seven US
intermediate holding companies of foreign banks that file no 10-K at all.

## Start here

| | |
|---|---|
| **[Quick Start](Quick-Start)** | Clean checkout to built panel, both sources |
| **[Choosing a Source](Choosing-a-Source)** | Which panel answers your question, and what to do when they disagree |
| **[Reading the Panel](Reading-the-Panel)** | **Read before analysis.** The six things that will produce a wrong answer if you skip them |

## Reference

| | |
|---|---|
| [Outputs](Outputs) | What each file in `data/out/` contains |
| [Data Dictionary](Data-Dictionary) | The column naming scheme, provenance, and the families |
| [Universe](Universe) | Who is in, who is deliberately out, and the discontinuities inside |
| [Glossary](Glossary) | RSSD, MDRM, RCFD/RCON, CECL, EX-13 — the two regulators' vocabularies |
| [FAQ](FAQ) | Short answers with links |

## The EDGAR panel — `bankqtr_db`

| | |
|---|---|
| [EDGAR Panel](EDGAR-Panel) | Two-tier extraction, the pipeline, and why the panel logic is not a groupby |
| [IR Supplements](IR-Supplements) | Office CRE, small business and the criticized ladder — the disclosures XBRL has no tag for |
| [HTML Fallback](HTML-Fallback) | Parsing the filing's own tables, and the grids the variable is named by column |
| [Extending to 2013](Extending-to-2013) | The build record for the back-extension into the pre-CECL dialect |

## The FFIEC panel — `callrpt_db`

| | |
|---|---|
| [Call Reports](Call-Reports) | What the second source buys, what it does not, and how identity is resolved |
| [Going Back to 2001](Going-Back-to-2001) | Lineage, predecessors, the thrift gap, and the form changes underneath |

## Building on it

| | |
|---|---|
| **[Traps](Traps)** | Every catalogued failure, indexed by failure mode. The most useful page here |
| [Testing](Testing) | 308 tests, one per defect that produced a plausible wrong number |
| [Extending](Extending) | Adding a variable, a bank, a disclosure or an era |

---

## The one thing to know first

**The SEC's companyfacts API cannot produce a portfolio mix.** It returns only
*undimensioned* facts. Banks tag CRE loans, C&I loans and total loans with the
*same* XBRL element and distinguish them purely by dimension member — and
companyfacts drops every dimensioned fact. Verified on JPMorgan's FY2024 10-K:
companyfacts exposes 1 fact for the loans element at 2024-12-31; the filing's own
instance document carries **146**.

Everything structural about this project follows from that. See
[EDGAR Panel](EDGAR-Panel).

## And the thing that shapes everything else

Every trap this codebase guards against produced a **plausible, non-raising,
wrong number**. Not a crash — a number that looked right and was not: a $1.4bn
charge-off entering the panel as a $1.4bn recovery, Bank of America's $225bn
performing book reported as 30-day delinquency, US Bancorp's leveraged lending at
$1.18 trillion against a $381bn loan book.

That is why there are <!--stats:tests-->308<!--/stats--> tests for what is nominally a data pull, why scale that
cannot be established is dropped rather than guessed, and why coverage is
reported rather than assumed. The catalogue is on [Traps](Traps).
