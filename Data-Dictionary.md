The panels are wide — <!--stats:edgar-cols-->548<!--/stats--> columns on the EDGAR side, <!--stats:ffiec-cols-->279<!--/stats--> on the FFIEC side — so
this page documents the **naming scheme** rather than enumerating every column.
Once the scheme is clear the columns are predictable, and `panel_coverage.csv` /
`call_panel_coverage.csv` tell you which of them are actually populated for a
given bank.

Read [Reading the Panel](Reading-the-Panel) before using any of this in anger.

## Identity columns

Present on both panels:

| Column | Meaning |
|---|---|
| `bank` | display name |
| `ticker` | the key you will actually join on |
| `quarter` | `YYYYQn`, e.g. `2024Q3` |
| `period` | the quarter-end date |
| `basis` | `incurred` or `cecl` — **the accounting regime of the row** |

Panel-specific:

| Column | Panel | Meaning |
|---|---|---|
| `cik` | EDGAR | SEC registrant identifier |
| `rssd` | FFIEC | Federal Reserve entity identifier of the holding company |
| `n_charters`, `charters` | FFIEC | how many bank charters were summed, and which |

## The measure–category scheme

Almost every numeric column is `<measure>_<category>`.

**Measures** — the quantity:

| Prefix | Quantity | Type |
|---|---|---|
| `loans_` | outstanding balance | stock |
| `acl_` | allowance for credit losses | stock |
| `nonaccrual_` | nonaccrual balance | stock |
| `dpd_30_89_`, `dpd_90_plus_` | past-due balance by bucket | stock |
| `charge_offs_` | gross charge-offs | flow, quarterly |
| `recoveries_` | recoveries | flow, quarterly |
| `nco_` | net charge-offs (charge-offs less recoveries) | flow, quarterly |
| `provision_` | provision for credit losses | flow, quarterly |
| `commitments_` | unused commitments | stock (FFIEC) |

**Categories** — the slice of the book. The common set, shared by both panels:

`total`, `ci`, `cre_total`, `cre_owner_occupied`, `cre_investor`,
`construction`, `multifamily`, `resi_mortgage`, `home_equity`, `credit_card`,
`auto`, `lease`, `consumer_total`

So `nco_credit_card` is quarterly net charge-offs on the card book, and
`acl_cre_investor` is the allowance held against investor CRE. Not every
combination exists — the panels carry the ones some filer actually discloses.

FFIEC adds form-specific leaves the 10-K has no equivalent for —
`agricultural`, `farmland`, `depository_institutions`, `nondepository_fi`,
`municipal`, `foreign_office`, `foreign_govt`, `consumer_installment`,
`cre_nonfarm_nonres` — the last two chosen deliberately to cross the 2007 and
2011 form changes the finer columns cannot.

EDGAR adds disclosure-specific ones: `fund_finance`, `securities_based`,
`student`, `office_cre`, `financial_institutions`.

## Ratios

Ratios end in a suffix naming what they are. They are computed automatically
wherever their inputs exist, so a null ratio means a null input.

| Suffix / name | Meaning |
|---|---|
| `_pct` | share of total loans — `cre_pct`, `ci_pct`, `credit_card_pct` |
| `_rate` | annualised flow over average balance — `nco_rate`, `provision_rate` |
| `_yoy_pct`, `_qoq_ann_pct` | growth, year-on-year and annualised quarter-on-quarter |
| `reserve_coverage` | allowance over loans |
| `reserve_to_nonaccrual` | allowance over nonaccrual balance |
| `nonaccrual_ratio`, `npa_ratio` | nonaccrual / nonperforming assets over loans |
| `mix_coverage_pct` | the leaf categories summed over reported total loans |

`nco_rate_<category>` gives the segment charge-off rate — `nco_rate_ci`,
`nco_rate_cre`, `nco_rate_card`.

## Provenance — EDGAR only

**<!--stats:edgar-provenance-cols-->271<!--/stats--> of the EDGAR panel's <!--stats:edgar-cols-->548<!--/stats--> columns are `<column>__source`.** Each records
which tier produced the value beside it:

| Value | Came from |
|---|---|
| `xbrl` | companyfacts or the filing's instance document |
| `html` | the filing's own HTML tables ([HTML Fallback](HTML-Fallback)) |
| `ir` | an investor supplement or earnings deck ([IR Supplements](IR-Supplements)) |
| `derived_ir` | a ratio recomputed after the IR merge |

The precedence is XBRL, then HTML, then IR. A ratio already computed is never
disturbed by a later tier. The FFIEC panel carries no `__source` columns because
it has one source; its charter-level file carries `source = "tfr"` on backfilled
rows instead.

## Credit quality — EDGAR

`cq_` is the internal risk-rating ladder as the bank discloses it. Banks do not
use one ladder, which is why there are several families here:

- **Regulatory** — `cq_pass`, `cq_special_mention`, `cq_substandard`,
  `cq_doubtful`, `cq_classified`, `cq_criticized`
- **Investment grade** — `cq_investment_grade`, `cq_non_investment_grade`
  (GSIBs mostly)
- **FICO** — `cq_fico_prime`, `cq_fico_near_prime`, `cq_fico_subprime`
- **Opaque internal** — `cq_internal_grade_high` / `_mid` / `_low`

`cq_rated_total` and `cq_unrated` say how much of the book the ladder covers.
`criticized_pct`, `classified_pct`, `substandard_pct`, `special_mention_pct` and
`investment_grade_pct` are the shares.

## Past-due grid — EDGAR

`pd_` is the whole-book aging: `pd_current`, `pd_dpd_30_59`, `pd_dpd_60_89`,
`pd_dpd_30_89`, `pd_dpd_90_plus`, `pd_nonaccrual`, `pd_nonperforming`,
`pd_in_foreclosure`, `pd_past_due_total`. `dpd_30_89_<class>` and
`dpd_90_plus_<class>` are the same buckets broken out by loan class.

These are read by **column**, not by row label — see
[HTML Fallback](HTML-Fallback#grids-when-the-variable-is-named-by-the-column).

## CECL vintage — EDGAR, 2020 on only

`vintage_total_<year>` and `vintage_criticized_<year>` carry the book by
origination year. **These stop at 2020 whatever window you build**, and that is
correct rather than a gap: vintage disclosure is ASU 2016-13, so the table does
not exist in a 2019 filing.

Criticised is taken as *everything that is not pass*, because the ladder is not
uniform across filers. Totals are built from the grade rows, never from the
rows labelled "total" — those tables state a nested set of totals.

## Lineage and reconstruction — FFIEC

The columns that say how much of a row is reconstructed rather than filed. Read
these before using anything before 2013 — see
[Going Back to 2001](Going-Back-to-2001).

| Column | Meaning |
|---|---|
| `has_predecessor`, `predecessor_count`, `predecessors` | summed across organisations separate at the time, and which |
| `n_predecessor_charters` | how many charters those contributed |
| `predecessor_failed` | includes an institution that subsequently failed |
| `n_insured_not_filing`, `insured_not_filing` | insured depositories that filed no Call Report (TFR thrifts before 2012Q1) |
| `n_tfr_backfilled` | how many of those were recovered from FDIC BankFind (`--tfr` builds) |
| `rcn_total_built` | RC-N total built from category rows (the form had none before 2017) |
| `n_flow_resets` | charters whose income statement restarted that quarter (push-down accounting) |
| `deposits_uninsured_coverage_pct` | share of the firm's deposits in charters that reported an uninsured estimate |

## Partition residual — FFIEC

| Column | Meaning |
|---|---|
| `loans_rcc_total` | RC-C's own stated total |
| `loans_unallocated` | loans the form states but breaks out in no category |
| `rcc_residual`, `rcc_residual_pct` | the same, as a quantity and a share |

`loans_unallocated` is not an error — items collected only in the
*domestic-office* column (securities lending, leases, J451, J454) have no
foreign column to sit in, so a bank with foreign offices has exposure the form
never breaks out abroad.

## Capital — FFIEC, and the Basel break

Basel III restructured Schedule RC-R in 2015. The two regimes are carried under
**separate names and never spliced**:

| From 2015 | Before 2015 |
|---|---|
| `cet1_capital`, `cet1_ratio` | — (no equivalent) |
| `tier1_capital`, `tier1_ratio` | `tier1_capital_basel1`, `tier1_ratio_basel1` |
| `total_capital`, `total_capital_ratio` | `total_capital_basel1`, `total_capital_ratio_basel1` |
| `risk_weighted_assets` | `risk_weighted_assets_basel1` |

`tier1_leverage_ratio` is the one series that spans both;
`call_panel_build_info.json` records where its numerator's definition steps.
The EDGAR panel carries no capital columns at all — XBRL has no dependable tags
for them.
