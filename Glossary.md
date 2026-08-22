The two sources come from different regulators with different vocabularies, and
a term that means one thing at the SEC often means something adjacent at the
FFIEC. This page is the decoder.

## Entities and identifiers

**BHC** — Bank Holding Company. The parent company that owns one or more bank
charters. What a 10-K describes.

**Charter** — a single legally chartered depository institution. What a Call
Report describes. One BHC can own many; `callrpt_db` sums them.

**CIK** — Central Index Key. SEC's registrant identifier, zero-padded to ten
digits. The key into EDGAR.

**RSSD** — the Federal Reserve's entity identifier, carried by both NIC and the
Call Report. Note that a *firm* is not one RSSD for all time — Zions changed
RSSD in 2018 when it merged its holding company into its own bank.

**EIN** — the federal tax identifier. The bridge between EDGAR and NIC, because
NIC carries no CIK. Both registries collect it independently, which is what
makes it a real join rather than a name match. **NIC stores it as a number and
drops the leading zero.**

**FDIC cert** — the FDIC's institution number. Bridges NIC to FDIC BankFind for
the [thrift backfill](Going-Back-to-2001#the-thrift-gap).

**IHC** — Intermediate Holding Company. The US subsidiary a foreign bank is
required to hold its US operations through. Most file no 10-K at all, reporting
only on FR Y-9C — which is why they are invisible to EDGAR and reachable only
through their bank subsidiaries' Call Reports.

**GSIB** — Global Systemically Important Bank. In this universe: JPM, BAC, WFC,
C, GS, MS, and the custody banks.

**DFAST** — Dodd-Frank Act Stress Test. Defines this project's universe: the
supervisory stress-test participants, effectively the $100bn-plus banks.

## Registries and systems

**EDGAR** — the SEC's filing system. Source of the `bankqtr_db` panel.

**FFIEC** — Federal Financial Institutions Examination Council. Publishes the
Call Report forms and the bulk data.

**CDR** — Central Data Repository. FFIEC's bulk Call Report download. An
ASP.NET form rather than an API, which is why `cdr.py` exists.

**NIC** — National Information Center. The Federal Reserve's entity graph: who
owns whom, dated; who became whom. Source of the lineage.

**BankFind** — the FDIC's institution API. Compiles a quarterly series from
whichever report an insured institution filed, on one schema — which is the only
reason the thrift gap is closeable.

**MDRM** — Micro Data Reference Manual. The dictionary of Call Report item
codes. A code like `RCFD2122` is a prefix plus a four-character item.

## Call Report vocabulary

**Schedule RC** — the balance sheet. **RC-C** is the loan schedule; **RC-N** is
past due and nonaccrual; **RC-O** is assessment data (including uninsured
deposits); **RC-K** is quarterly averages; **RC-R** is regulatory capital.

**Form 031 / 041 / 051** — the three Call Report variants: 031 for banks with
foreign offices, 041 for domestic, 051 for small domestic (introduced 2017).
**Which shape a filer uses is not a function of which form it files.**

**RCFD / RCON / RCFN** — the reporting-basis prefix on an item.
- `RCFD` — **consolidated** bank, foreign and domestic
- `RCON` — **domestic offices only**
- `RCFN` — foreign offices only

This is the single most consequential distinction on the FFIEC side. Preferring
`RCON` understates JPMorgan's loan book by 11%, and the correct choice is **per
item, not per schedule** — RC-N reports its totals on `RCFD` and its entire
real-estate breakdown on `RCON`, in the same filing.

**RIAD** — the prefix for income-statement items. **Every RIAD item is
year-to-date**, for every bank, every quarter. Quarters are recovered by
differencing, per charter, before the rollup.

**CONF** — a withheld (confidential) value. **Not zero.**

**TFR** — Thrift Financial Report. What an OTS-supervised savings institution
filed instead of a Call Report until it was retired after 2011Q4. CDR holds
nothing for these, which is why Washington Mutual, Golden West, Countrywide
Bank, Sovereign, ING Direct and IndyMac are invisible without `--tfr`.

**Push-down accounting** — an acquired charter's year-to-date restarts on the
acquisition date. Differencing across that boundary produces negative flows.

**Pooling** — a common-control merger where the survivor reports as if combined
from January 1, so its next difference carries the absorbed charter's whole year
to date.

## SEC / XBRL vocabulary

**XBRL** — the tagging standard behind machine-readable filings.

**companyfacts** — the SEC's per-company API. Cheap, one call per bank, and
**returns only undimensioned facts** — which is why it cannot produce a
portfolio mix.

**Instance document** — the filing's own XBRL payload (`*_htm.xml`), carrying
the dimensions companyfacts drops. Where portfolio mix, criticized balances and
delinquency buckets come from.

**Dimension / axis / member** — the structure that distinguishes CRE loans from
C&I loans when both carry the *same* element. The axis is the cut
(portfolio segment, loan class, industry, vintage); the member is the value.

**Dimension signature** — the exact set of axes on a fact. Fixing one signature
per bank-quarter before aggregating is what stops overlapping cuts from
double-counting.

**Inline XBRL / iXBRL** — XBRL embedded in the human-readable HTML document.
Attachments are linked through a viewer URL (`/ix?doc=...`), which is why naive
path parsing names every such exhibit `ix`.

**EX-13** — the Annual Report to Shareholders, filed as an exhibit. Wells Fargo,
US Bancorp and BNY Mellon put their financial statements here and file a 10-K
that is a wrapper of cross-references.

**EX-99** — the exhibit type an earnings supplement or deck is furnished as,
attached to an Item 2.02 earnings 8-K.

## Accounting

**CECL** — Current Expected Credit Losses (ASU 2016-13). Effective 2020Q1 for
large filers. The allowance becomes a **lifetime expected-loss** estimate.

**Incurred loss** — the regime before CECL. The `basis` column says which regime
a row is on; the step between them looks exactly like a credit event.

**ACL** — Allowance for Credit Losses. `acl_*` columns.

**NCO** — Net Charge-Offs: gross charge-offs less recoveries. A flow.

**Provision** — the expense taken to build the allowance. A flow. A provision
*release* is negative and real, which is why the sign convention treats flows
differently from balances.

**Nonaccrual** — a loan on which interest is no longer being accrued. Distinct
from **90+ days past due**, which is still accruing. Confusing the two is the
F180/F182 trap.

**Noncurrent** — nonaccrual plus 90+ days past due. `noncurrent_total`.

**NPA** — Non-Performing Assets: noncurrent loans plus OREO.

**OREO** — Other Real Estate Owned. Foreclosed property.

**TDR** — Troubled Debt Restructuring. A separate schedule that wears the aging
table's headings over a population two orders of magnitude smaller.

**Criticized / classified** — the regulatory risk ladder: pass, special mention,
substandard, doubtful, loss. *Criticized* is everything past pass; *classified*
is substandard and worse. The ladder is not uniform across filers, which is why
the panel takes criticised as total less pass.

**Owner-occupied vs investor CRE** — whether the borrower operates from the
property or rents it out. Fixed lines (F160/F161) on the Call Report; a
disclosure choice in a 10-K.

**Vintage** — origination year. CECL disclosure only, so it exists from 2020 and
genuinely not before.

**PPNR** — Pre-Provision Net Revenue. Net interest income plus noninterest
income less noninterest expense.

**Texas ratio** — noncurrent loans over tangible common equity plus the
allowance. A classic stress measure; `texas_ratio`.

**TCE** — Tangible Common Equity. Equity less goodwill and other intangibles.

**Basel I / Basel III** — the capital regimes either side of the 2015 RC-R
restructuring. Carried under separate column names and **never spliced**.

**RWA** — Risk-Weighted Assets. The denominator of the capital ratios.

**CET1** — Common Equity Tier 1. The strictest capital measure; Basel III only,
so 2015 onward.
