Who is in the panels, who is deliberately not, and the discontinuities inside the
universe that read as growth and are not.


31 banks: supervisory stress-test (DFAST) participants that file 10-K/10-Q,
plus the two US IHCs of foreign banks that file with the SEC. CIKs were
resolved against EDGAR, not from memory, and every entry was confirmed to have
periodic filings.

Ten additional non-DFAST regional comparators are available behind
`--comparators`.

**Not reachable from EDGAR.** Most US IHCs of foreign banking organisations —
BMO Financial Corp, TD Group US Holdings, UBS Americas, DB USA, Barclays US,
RBC US Group, BNP Paribas USA — file no 10-K at all; they report only on
FR Y-9C. They are listed in `config.NON_SEC_IHCS` so the absence is explicit
rather than an unexplained hole. **That gap is now closed by `callrpt_db`**,
which reads their bank subsidiaries' Call Reports — see
[Call Reports](Call-Reports). Seven of the eight are
in that panel, with 305 bank-quarters between them; Credit Suisse Holdings
(USA) is the exception, and genuinely so, since its US intermediate holding
company owned a broker-dealer rather than a Call-Report-filing bank.

Firms that stopped filing mid-window (Discover, acquired 2025; MUFG Americas,
2021) carry a `last_filing` date so "no disclosure" stays distinguishable from
"no longer exists".

**On the 2013 start, the universe is survivors-only.** It is today's DFAST
list, and the 2013-2019 peer group also held SunTrust, BBVA USA, CIT, SVB,
First Republic, Signature, People's United, E\*TRADE, MB Financial and TCF.
Adding them is a separate decision — new `inactive` entries with a
`last_filing` — not part of the back-extension. Any cross-sectional statistic
computed over the early years is conditioned on surviving to 2026.

Two discontinuities *inside* the existing universe matter more than they look,
because the ticker does not change when the company does:

- **`TFC`'s CIK is BB&T's.** Everything before 2019Q4 is BB&T standalone; the
  SunTrust merger lands in 2019Q4 and roughly doubles the balance sheet.
- **`FCNCA`** excludes CIT before 2022 and SVB before 2023.

Both read as growth in a time series and are not.

