# Data inputs

Obtain authorised access before using source data. Files are excluded from the repository. The analysis begins with a previously audited panel. It does not reconstruct all manual reconciliation decisions. Exact replication requires matching input files. The stock hash is checked by the notebook. SHA256SUMS also records the TASI copy used in the separate calendar check.

## ICS701_Cleaned_Audited_Tadawul_Data.csv

24,501 stock-date rows for 12 Saudi Exchange stocks, 3 June 2018 through 1 October 2026. Saudi Aramco begins 11 December 2019. Prices were compared across Investing.com and Yahoo Finance. Corporate actions and disputed prices were checked against exchange and issuer records as described in the paper.

Columns are stock (ticker), Date (YYYY-MM-DD), clean (verified close), Dividends, Stock Splits, ret_total (decimal return including cash dividends, blank on each stock's first date), stale and point_conflict (audit flags). The first 20 valid returns are used to predict the following session. Samples are allocated by target date.

## TASI_daily_raw.csv

The exploratory extension uses Investing.com daily TASI levels. Date is MM/DD/YYYY and Price is the close. Include 2,074 rows covering 31 May 2018 and all 2,073 market sessions. The extra close enables calculation of the first daily market return. Returns enter only the gate at the forecast origin.

Keep input files in the Drive folder configured in the notebook. The repository's ignore rules are intended for local Git use. Always review files before uploading from a browser.
