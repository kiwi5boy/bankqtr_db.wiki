Short answers, with links to the pages that give the full account.

## Getting started

**Which panel do I want?**
Depends on the question — see [Choosing a Source](Choosing-a-Source). Short
version: EDGAR for the consolidated firm and anything disclosure-specific
(office CRE, vintage, risk grades); FFIEC for anything before 2013, for a mix
that cross-foots, for capital, and for the foreign-bank IHCs.

**Do I need to run both builds?**
No. They are independent. The FFIEC build needs no EDGAR data except the cached
submissions the RSSD resolver reads EINs from.

**Why does it want an email address?**
`BANKQTR_UA` sets the User-Agent. The SEC requires a real contact on automated
requests and will block you without one.

**How long does a build take?**
A full 2013-start EDGAR build is a few minutes — instance, IR and filing-HTML
parsing run across cores while every download stays serial behind the one rate
limiter. Output is byte-identical either way; set `BANKQTR_WORKERS=1` to force
the serial path if you want to check that. The FFIEC fetch is ~850 MB across 102
quarters.

**Can I rebuild without network access?**
Yes, and that is the design. Every `build_*` script reads only what is already
cached. Fetching and building are separate commands everywhere.

## Coverage questions

**Why is `cre_pct` null for JPMorgan and Citigroup?**
They do not tag CRE as a loan class. They disclose wholesale exposure by
*industry* instead, on a different axis. The null is legitimate rather than a
miss — see [Reading the Panel](Reading-the-Panel#5-null-does-not-mean-zero).

**Why is leveraged lending always null?**
Because every pattern tried against it read something else — Goldman's net
revenues, Citizens' average hold position, PNC's CLO securitizations, and at its
worst US Bancorp's leveraged book at $1.18 **trillion** against a $381bn loan
book. The disclosure is qualitative at almost every bank. The column exists and
stays null, which is the correct answer.

**Why does office CRE only reach six banks?**
Because only six publish it in a form a parser can be trusted on. Phrase specs
are an **allowlist** — one spec per bank whose deck has been read and checked —
after an earlier version reached five banks and got four of them wrong,
including Bank of America's *share count* booked as $7.9bn of offices. Details
in [IR Supplements](IR-Supplements#what-it-actually-recovered).

**Why do the vintage columns stop at 2020?**
CECL vintage disclosure is ASU 2016-13, so the table does not exist in a 2019
filing. The spec finds 1,020 readings from 2020 on and exactly zero before,
which is the correct answer rather than a gap.

**Why is capital missing before 2015?**
Basel III restructured Schedule RC-R in 2015. The pre-2015 regime is carried
under its own names (`tier1_capital_basel1` and friends) and **never spliced**
into the Basel III columns. `tier1_leverage_ratio` is the one series that spans
both.

**Why does the EDGAR panel have no capital columns at all?**
XBRL has no dependable tags for CET1, tier 1, total capital or RWA. Use the
FFIEC panel.

**A bank I expect is missing.**
Check `config.NON_SEC_IHCS` first — most US IHCs of foreign banks file no 10-K,
and seven of the eight are in the FFIEC panel instead. Credit Suisse Holdings
(USA) is genuinely absent from both: its US IHC owned a broker-dealer, not a
Call-Report-filing bank.

## Numbers that look wrong

**A bank's balance sheet doubles in one quarter.**
Check whether it is `TFC` at 2019Q4 (BB&T absorbing SunTrust — the CIK is
BB&T's) or `FCNCA` at 2022/2023 (CIT, then SVB). Neither is growth. See
[Reading the Panel](Reading-the-Panel#2-two-discontinuities-that-read-as-growth).

**JPMorgan's loan book jumps 44% at 2008Q3.**
That is Washington Mutual, and it is the thrift gap. WaMu filed a Thrift
Financial Report, which CDR does not hold, so without `--tfr` it sits in the
lineage contributing nothing and then arrives all at once. Build with `--tfr`
and the same quarter reads −2.0%. See
[the thrift gap](Going-Back-to-2001#the-thrift-gap).

**Reserve coverage steps up sharply at 2020Q1.**
That is CECL, not a credit event. The `basis` column marks the seam. Filter or
control for it — [Reading the Panel](Reading-the-Panel#1-the-cecl-seam-at-2020q1).

**The two panels disagree on total loans.**
Usually because the entity differs, not because a number is wrong. A Call Report
is filed by a *bank*; the rollup excludes the broker-dealer, the card funding
trusts, the insurance arms and every non-bank lender. Ameriprise runs at 0.19
because almost all its lending happens outside Ameriprise Bank. Ratios above
1.00 are intercompany. Read `source_diff_summary.csv` and check
`has_predecessor`.

**`mix_coverage_pct` reads exactly 100 — is that good?**
Not necessarily. It is gameable by a single mis-mapped rollup, and has been
gamed: when one member absorbs the whole book, the leaves sum to the total by
construction. A perfect score on a bank with *few populated categories* is a
symptom, not a clean bill of health. On the FFIEC panel the same column **is** an
arithmetic identity and can be trusted as one.

**Categories sum to more than total loans.**
On the EDGAR panel that is the accepted limitation — each category independently
picks the disclosure signature that populates it best, so two can come from
different tables and are not guaranteed mutually exclusive. That is exactly what
`mix_coverage_pct` measures. On the FFIEC panel it should not happen: across
<!--stats:ffiec-partition-checked-->30,802<!--/stats--> charter-quarters there is **one** genuine over-count, M&T at 2003Q1, of
$8,000 on a $70bn book — the filer's own rounding.

**Categories sum to less than total loans (FFIEC).**
`loans_unallocated` and `rcc_residual_pct` quantify it. Items collected only in
the domestic-office column have no foreign column to sit in, so a bank with
foreign offices has exposure the form never breaks out abroad. BNY Mellon at
2017Q3 is the clearest case.

**A value I can see in the filing is missing from the panel.**
Most likely its **scale** could not be established and the row was dropped
rather than guessed — a silently mis-scaled peer is worse than a missing one.
Check `panel_unmapped_members.csv` too: an unmapped dimension member means a
bank's disclosure is silently absent.

## Analysis

**Can I compute a peer median for 2015?**
You can, but it is conditioned on surviving to 2026. The universe is today's
DFAST list; the 2013–2019 peer group also held SunTrust, BBVA USA, CIT, SVB,
First Republic, Signature, People's United, E*TRADE, MB Financial and TCF.

**Can I compare `loans_ci` across the two panels?**
No. FFIEC `loans_ci` runs about 0.80 of the 10-K's C&I line, because RC-C puts
loans to nondepository financial institutions and municipal obligations on their
own lines. `loans_cre_total` runs about 1.11 the other way, because RC-C's CRE
includes owner-occupied. Use one source or the other, not a mixture.

**How do I know where a number came from?**
Every EDGAR column has a `<column>__source` beside it: `xbrl`, `html`, `ir` or
`derived_ir`. <!--stats:edgar-provenance-cols-->271<!--/stats--> of the panel's <!--stats:edgar-cols-->548<!--/stats--> columns are provenance.

**Are the flows quarterly or year-to-date?**
Quarterly in both panels. Getting there is different: on the EDGAR side
cumulative-only tagging is one bank's quirk (JPMorgan), while on the FFIEC side
**every** RIAD item is year-to-date for every bank, and differencing has to
happen per charter before the rollup.

## Extending

**How do I add a variable?**
`VarDef` in `variables.py` for EDGAR; `ItemSpec` in `mdrm.py` for FFIEC. See
[Extending](Extending).

**How do I add a bank?**
Add a `Bank` to `bankqtr_db/config.py`, then rerun
`scripts/resolve_rssd.py --write-config` — the RSSD, charter set and evidence are
all derived.

**I want to support an older filing era.**
Append the legacy name to the tuple, **never prepend**. Ranking is by position
for tags and by `panel.MODERN_LOAN_AXES` for axes, so a legacy name is reached
only where a filing carries nothing else. Getting that backwards rewrites the
modern panel rather than extending it — see
[Extending to 2013](Extending-to-2013).

**Why are there <!--stats:tests-->308<!--/stats--> tests for a data pull?**
Because every one corresponds to a defect that produced plausible but wrong
numbers — nothing raised, and the panel still rendered. The catalogue is on
[Traps](Traps).
