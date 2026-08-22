Office CRE, leveraged lending, small business and the criticized/classified ladder
are disclosed in quarterly investor supplements and earnings presentations, not in
XBRL. This is the path that reaches them.


Office CRE, leveraged lending, small business and the criticized/classified
ladder are disclosed in quarterly *investor supplements* and earnings
presentations, not in XBRL. `scripts/fetch_ir.py` collects those documents into
`data/ir/`, `ir_extract.py` reads them, and `reconcile.merge_ir` folds them in
behind XBRL and HTML.

```bash
uv run python scripts/fetch_ir.py --since 2020-01-01
uv run python scripts/fetch_ir.py --discover-only        # audit the routes
uv run python scripts/build_panel.py --since 2020-01-01 --html-fallback --ir
```

Fetching and building are separate on purpose: `build_panel --ir` reads only
what is already cached and never touches the network, so a rebuild is
reproducible.

## Getting the documents

There is no standard for how a bank publishes a supplement, so `ir.py` carries a
registry of three routes and records which applies to whom. `--discover-only`
prints the table.

| Route | How | Banks |
|---|---|---|
| `q4` | Q4 Inc hosts most large-cap IR sites. The pages are client-rendered and return **zero** document links to a scripted fetch, but the widget behind them reads a stable JSON feed at `/feed/FinancialReport.svc/GetFinancialReportList` carrying every quarter's documents with titles and types. | USB, RF, FITB, KEY, FCNCA, AXP, AMP, STT |
| `page` | A server-rendered index of quarterly PDFs, scraped by link pattern. | BAC, WFC, TFC, ALLY, BNY |
| `edgar8k` | Everyone else: the document list is JavaScript with no feed, the host returns 403 to a scripted client, or documents sit under opaque per-document UUID paths that cannot be enumerated. | the rest |

The `edgar8k` route is not a shortcut. A bank furnishes its quarterly supplement
and earnings deck as EX-99 exhibits to the Item 2.02 earnings 8-K — the same
documents, reachable through the rate limiter and cache already in `edgar.py`,
and frequently as **HTML where the IR site serves a PDF**, which extracts far
more reliably. Every bank gets `edgar8k` appended to its own route, because an
IR index is usually pruned: Truist's page lists earnings decks back six years
but no Quarterly Performance Summary at all, and the 8-K supplies it.

Two things make that route work rather than merely plausible:

- **Exhibits are classified by content, not by name.** A modern EDGAR filing
  index puts only `EX-99.2` in its description column and the filename says no
  more (`ex992-qpsx2q26.htm`), so each exhibit is read and identified from its
  own opening text. Verdicts are cached per CIK, and the cache is versioned so
  changing the classifier re-derives them.
- **Competing 8-Ks are ranked by earnings lag.** More than one 8-K can fall in a
  quarter's window. JPMorgan's February investor-day deck lands in the same
  window as its January earnings release and claimed the 2025Q4 supplement slot
  with a file that is nothing but slide images; filings are now visited in order
  of how close they sit to a typical two-to-three-week earnings lag, and a
  document with no extractable text is refused a slot outright.

Documents land at `data/ir/<TICKER>/<TICKER>_<YYYYQn>_<doctype>.<ext>` with a
manifest at `data/ir/manifest.csv` and `data/out/ir_manifest.csv`.

## Reading them

Three shapes, three readers — see the `ir_extract` docstring for the full
reasoning:

- **HTML tables** — `read_html`, one table at a time through lxml so each keeps
  the caption printed above it. The caption is load-bearing, not decoration: a
  bank's allowance rollforward, its charge-off table and its loan schedule all
  list the loan classes down the side and score identically on body text alone.
  Wells Fargo's supplement produced five "loan schedules" per quarter, four of
  them charge-offs, until the caption was allowed to decide.
- **PDF lines** — PDF supplements are typeset without cell borders, so table
  detection has to guess column boundaries from whitespace and guesses
  differently for two blocks on the same page. Lines are parsed directly
  instead.
- **Slide phrases** — office CRE exists in no table anywhere. Regions publishes
  it as a caption reading `Balances $858 % of Total Loans 0.9% NPL $121 ... ACL
  $35`, read by a section-scoped label/value scan.

## The traps

Each of these produced plausible, wrong, non-raising numbers, and each has a
test in `tests/test_ir.py`:

- **Average vs period-end.** Supplements print both on facing pages with
  identical row labels. Regions' end-of-period owner-occupied CRE is 4,890 and
  its six-month average is 4,882.
- **Sub-schedules.** The same variable is stated for the whole bank and again
  per segment, per property type, per risk grade. Wells Fargo's Commercial
  Banking segment reports C&I of 181,739 against a consolidated 487,630. Segment
  tables are skipped, and where readings still compete the largest wins — every
  sub-schedule is a subset of the consolidated figure.
- **Percentage twins.** The portfolio mix is published twice, in dollars and as
  a share of loans, with the same row labels.
- **Footnote markers.** `Home equity—lines of credit (1) 3,184` — `(1)` is a
  footnote, and reading it as a parenthesised negative turned a $3.2bn book
  into -$1.
- **Contents pages.** A supplement's table of contents pairs section titles with
  page numbers, and those titles contain every phrase the loan schedule matches
  on. Wells Fargo's loaded a page number into C&I.
- **Presentation-only signs.** An allowance rollforward writes the closing
  allowance as a deduction. Balances are taken as magnitudes; flows are left
  alone, because a provision release and a net recovery are both real.

## Scale

`reconcile.resolve_ir_scale` follows `infer_html_scale` — compare against the
XBRL value for the same bank-quarter, snap the ratio to 1/1e3/1e6/1e9, take the
modal snap per document — with one addition. Unlike a 10-K table, an IR document
usually *declares* its unit where a parser can see it, and a declared unit beats
an inferred one. It is also the only thing that can scale office CRE at all,
since there is no XBRL counterpart to compare against.

Declared units are read at three levels, most specific first, because PNC needs
all three: its supplement is headed "In millions" and then overrides individual
rows with "Average loans **In billions**". Reading only the table header puts
those rows out by a factor of a thousand.

Rows whose scale cannot be established are **dropped**, not guessed — the same
rule the HTML fallback uses.

## What it actually recovered

Over the 2020Q1–2026Q2 window, 976 documents (1.0 GB) across 30 of the 31
banks — HSBC USA publishes no quarterly earnings materials at all. From those,
2,168 extracted rows filled **532 panel cells directly and 576 more through the
ratios they enable**, against 110 cells from the HTML fallback. 50 variables
improved, none regressed.

The gains are concentrated where they were expected: `provision_to_nco` +9.9pp,
`ci_pct` +8.5, `nco_rate` +8.1, `loans_ci` +6.6, `cre_pct` +4.3, and the
owner-occupied/investor CRE split that XBRL only partly carries.

Three honest limits:

- **Office CRE reaches four banks, and each publishes something different.**
  An early version reached five and four of them were wrong: it read Bank of
  America's *share count* (7.87 billion shares booked as $7.9bn of offices),
  Citizens' *allowance* in place of the balance it is held against, First
  Citizens' *venture* book, US Bancorp's *NPA table*, and Zions' *chart axis
  labels*. Every value was plausible, nothing raised, and the column looked
  well populated.

  The cause is structural. A statistical schedule has a caption, row labels and
  aligned columns to lean on; a slide has none, so the only evidence that a
  number belongs to a heading is that it is printed nearby — and "nearby" is
  worthless when the neighbouring caption is a share count. Phrase specs are
  therefore an **allowlist**: one spec per bank whose deck has been read and
  checked, not one pattern stretched over the universe.

  | Bank | What it publishes | Recovered |
  |---|---|---|
  | ZION | the balance inside the slide heading, `Office ($1.6B)`, twice per deck | 16 quarters; 2.3 → 1.6 ($bn), plus nonaccrual rate |
  | RF | a fixed "Key Portfolio Metrics" block — balance, NPL, ACL, charge-offs | 9 quarters; 1,504 → 858 ($m) |
  | CFG | a sentence: "CRE General Office portfolio of $3.4 billion" | 6 quarters; 3.7 → 2.52 ($bn) |
  | USB | no balance since 2Q23, only the CRE split by property class | 6 quarters of `office_cre_share_of_cre`; 13% → 9% |

  **Bank of America and M&T come from the 10-K instead.** Neither publishes
  office exposure in its earnings deck — Bank of America names it in every
  quarter's materials but only ever as the *explanation* of a number ("net
  charge-offs ... driven by commercial real estate office"), never as one. It
  is not in the 10-Q either, and its XBRL instance carries no office member and
  no property-type axis at all.

  It is in the **10-K**, as a table: "Outstanding Commercial Real Estate Loans
  by Geographic Region and Property Type". `html_fallback.CRE_PROPERTY_TYPE`
  reads it, which is squarely that module's remit — its docstring already named
  office CRE as a target. Annual rather than quarterly, so the values land at
  Q4:

  | Bank | Recovered | Cross-check |
  |---|---|---|
  | BAC | 5 of 6 year-ends; 17.7 → 12.4 ($bn), 1.9% → 1.05% of loans | 15,061 − 12,447 = 2,614 vs the prose "decreased $2.6 billion, or 17 percent" |
  | MTB | 2023–2025; 4.73 → 3.42 ($bn) | maturity buckets sum to the total taken, all three years |

  The two tables are laid out differently — BAC's columns are years, M&T's are
  maturity buckets followed by a total — so both were checked row by row
  against the filings rather than assumed. M&T's population is its "permanent
  finance" CRE, a narrower book than the consolidated CRE line, so its office
  share of loans is not strictly comparable with Bank of America's.

  BAC's 2022 year-end is absent: too few rows in that filing snapped to a
  plausible multiplier, so the scale could not be established and the row was
  dropped rather than guessed — the same rule the rest of the HTML path uses.

  Six other large banks were checked for the same table and have none, so the
  spec does not contaminate anyone it was not verified against.

- **Leveraged lending is not extracted at all.** Every pattern tried against it
  read something else: Goldman's *net revenues* ($58.28bn), Citizens' *average
  hold position* ($12m), PNC's *CLO securitizations*, First Citizens' *rail*
  business, and, at its worst, US Bancorp's leveraged book at $1.18 **trillion**
  against a $381bn loan book. The disclosure is qualitative at almost every
  bank. The column exists and stays null, which is the correct answer.

- **Extraction is far better for regionals than for GSIBs and specialty
  lenders.** Wells Fargo, Zions, Regions, KeyCorp and Truist each yield 250–350
  rows; JPMorgan, Capital One and Ally yield a handful, because their
  supplements are laid out differently and their loan disclosures are thinner.

## What this stage does not do

`mix_coverage_pct` and the `mix_incoherent` flag are computed in
`panel.add_derived`, which runs on the XBRL frame before either fallback has
filled anything. They therefore describe the coherence of the *XBRL-sourced*
mix, not of the final panel. Ratios are refreshed after the merge
(`reconcile.refresh_ratios`, provenance `derived_ir`), but only where they were
null — an already-computed ratio is never disturbed — and the coherence metric
is deliberately left alone rather than recomputed from a duplicated copy of the
leaf-category list.

