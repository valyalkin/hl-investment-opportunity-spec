# EODHD coverage check for 003 Prices and FX (2026-12-21)

Run at 2026-12-21 18:37 UTC.

## 1. Plan and call accounting

| Item | Value |
|---|---|
| Subscription | monthly |
| Daily limit | 10000 |
| Requests used before this run | 0 |
| `/api/user` free (two calls, count unchanged) | yes |

## 2. History from 2007-01-01

| Symbol | First bar | Last bar | Bars | Cost |
|---|---|---|---|---|
| KO.US | 2007-01-03 | 2026-12-18 | 5023 | 1 |
| AAPL.US | 2007-01-03 | 2026-12-18 | 5023 | 1 |
| JPM.US | 2007-01-03 | 2026-12-18 | 5023 | 1 |

## 3. OHLC raw or split-adjusted (AAPL 4:1 on 2020-08-31)

| Date | close | adjusted_close |
|---|---|---|
| 2020-08-28 | 499.23 | 120.8638 |
| 2020-08-31 | 129.04 | 124.9626 |

close ratio 08-28 / 08-31 = 3.869 → **RAW (as traded)**

## 4. Bulk endpoints

| Request | Cost | Rows | Notes |
|---|---|---|---|
| bulk last day (latest) | 100 | 49270 | dates ['2026-12-18']; sample present: AAPL, GOOG, GOOGL, BRK-A, BRK-B, SPY; run at 18:37 UTC |
| bulk splits 2020-08-31 | 100 | 15 | AAPL 4.000000/1.000000; TSLA 5.000000/1.000000 |
| bulk dividends 2020-08-31 | 100 | 5447 | no sample codes |

## 5. Per-symbol splits and dividends

| Request | Cost | Result |
|---|---|---|
| splits AAPL.US | 1 | [{'date': '2014-06-09', 'split': '7.000000/1.000000'}, {'date': '2020-08-31', 'split': '4.000000/1.000000'}] |
| div AAPL.US (from 2024) | 1 | 12 rows; keys ['currency', 'date', 'declarationDate', 'paymentDate', 'period', 'recordDate', 'unadjustedValue', 'value'] |

## 6. Security types (exchange-symbol-list/US)

Cost: 1

| Ticker | Exchange | Type | Name |
|---|---|---|---|
| GOOG | NASDAQ | Common Stock | Alphabet Inc Class C |
| GOOGL | NASDAQ | Common Stock | Alphabet Inc Class A |
| BRK-A | NYSE | Common Stock | Berkshire Hathaway Inc |
| BRK-B | NYSE | Common Stock | Berkshire Hathaway Inc |
| FOX | NASDAQ | Common Stock | Fox Corp Class B |
| FOXA | NASDAQ | Common Stock | Fox Corp Class A |
| NWS | NASDAQ | Common Stock | News Corp B |
| NWSA | NASDAQ | Common Stock | News Corp A |
| JPM-PC | NYSE | Preferred Stock | JPMorgan Chase & Co |
| AMJB | NYSE ARCA | ETF | Alerian MLP Index ETN |
| JPM | NYSE | Common Stock | JPMorgan Chase & Co |
| V | NYSE | Common Stock | Visa Inc. Class A |

All types in the list: BOND (2), Common Stock (17555), ETC (2), ETF (5986), FUND (20594), INDEX (3), Mutual Fund (4734), Notes (132), Preferred Stock (499), Unit (273), Warrant (487)

## Total

Calls used by this run: 306
