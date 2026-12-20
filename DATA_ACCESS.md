# Data access

The paper uses daily closing prices from Yahoo Finance, 1 January 2005 to 29 December 2023
(Bitcoin from 17 September 2014), downloaded with the `yfinance` Python package.

| Series | Yahoo ticker | Snapshot file |
| --- | --- | --- |
| S&P 500 index | `^GSPC` | `SP500_clean.csv` |
| EUR/USD | `EURUSD=X` | `EURUSD_clean.csv` |
| Gold futures (continuation) | `GC=F` | `GOLD_clean.csv` |
| WTI crude oil futures (continuation) | `CL=F` | `WTI_clean.csv` |
| 10-year Treasury note futures (continuation) | `ZN=F` | `UST10Y_clean.csv` |
| Bitcoin | `BTC-USD` | `BTC_clean.csv` |
| SPDR Gold Shares (Section 5.6) | `GLD` | `GLD_clean.csv` |
| United States Oil Fund (Section 5.6) | `USO` | `USO_clean.csv` |
| iShares 7–10 Year Treasury Bond ETF (Section 5.6) | `IEF` | `IEF_clean.csv` |

## Why the price files are not in this archive

Yahoo Finance provides its data for personal use, so the archived price files are not
redistributed here, and neither are the daily returns or losses computed from them: the forecast
files in `outputs/forecasts/` contain dates, forecasts and violation indicators only. The archive
contains everything else: the code, the environment specification, and the outputs computed from
the archived snapshots (see `outputs/`).

## How to obtain matching inputs

1. Run Part 0B of the notebook (or let Part 1 do it: `download_if_missing=True`). It downloads
   every series for the dates above and writes `data/clean/<ASSET>_clean.csv`.
2. Compare the files with `CHECKSUMS.csv` (Part 1 prints the comparison). A matching SHA-256
   checksum means the input is identical to the one used in the paper.
3. A checksum identifies a file but cannot reconstruct it, and the vendor revises its series.
   One revision is known: the archived WTI continuation has no observation for 20 April 2020,
   while a later download adds that date with the negative settlement (Section 4.1). A fresh
   download on 31 October 2026 matched the archived snapshots on every common date. If a
   fresh download differs, Part 1 reports the dates that differ, and the forecast files in
   `outputs/forecasts/` show the exact dates, forecasts and violations on which every backtest was
   computed.
4. The corresponding author can make the archived snapshots available to the editor and
   reviewers for the purpose of verification, where the data provider's terms allow.
