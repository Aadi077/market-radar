# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, updated every weekday with a recap each Monday. Collected by GitHub Actions.

**Last updated:** 2026-12-02

## Market close · 2026-11-30

| Index | Close | Change |
|---|---:|---:|
| S&P 500 (SPY) | 732.92 | +0.63% |
| Nasdaq 100 (QQQ) | 658.15 | +1.10% |
| Dow 30 (DIA) | 507.43 | -0.03% |
| Russell 2000 (IWM) | 273.60 | -0.07% |

![Sector performance](charts/sectors-daily.svg)

**Top large-cap gainers:** **GOOGL** +7.35% · **AVGO** +3.83% · **TSLA** +3.43% · **INTC** +3.14% · **ORCL** +3.09%  
**Top large-cap decliners:** **ADBE** -3.56% · **CRM** -2.35% · **WMT** -2.33% · **PLTR** -2.20% · **HD** -1.89%

## Biggest insider buys · filed 2026-12-01

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $2.0M | 13,400 | $145.74 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000045/0001666120-26-000045-index.htm) |
| **NAT** NORDIC AMERICAN TANKERS Ltd | Hansson Alexander | Director | $1.4M | 200,000 | $6.87 | [Form 4](https://www.sec.gov/Archives/edgar/data/2127731/000091957426008314/0000919574-26-008314-index.htm) |
| **CHRN** ChronoScale Holdings Corp | Cummins Wes | Director | $994.2K | 100,000 | $9.94 | [Form 4](https://www.sec.gov/Archives/edgar/data/1549084/000149315226054803/0001493152-26-054803-index.htm) |
| **UMAC** Unusual Machines, Inc. | Evans Allan Thomas | Chief Executive Officer, Director | $991.6K | 100,000 | $9.92 | [Form 4](https://www.sec.gov/Archives/edgar/data/1840143/000168316826009210/0001683168-26-009210-index.htm) |
| **NLY** ANNALY CAPITAL MANAGEMENT INC | Wede Scott | Director | $875.0K | 50,000 | $17.50 | [Form 4](https://www.sec.gov/Archives/edgar/data/1043219/000199443626000005/0001994436-26-000005-index.htm) |
| **PLBY** Playboy, Inc. | Docler Holding S.a r.l., Byborg Enterprises S.A., Million S.a r.l., Gattyan Gyorgy | Director, 10% Owner | $872.9K | 653,321 | $1.34 | [Form 4](https://www.sec.gov/Archives/edgar/data/2044291/000101297526001130/0001012975-26-001130-index.htm) |
| **MXF** MEXICO FUND INC | Saba Capital Management, L.P. | 10% Owner | $822.3K | 40,094 | $20.51 | [Form 4](https://www.sec.gov/Archives/edgar/data/65433/000151028126000495/0001510281-26-000495-index.htm) |
| **TMS** Teamshares Inc | Shiiba Kevin Rikio | Chief Technology Officer | $517.1K | 122,000 | $4.24 | [Form 4](https://www.sec.gov/Archives/edgar/data/2134151/000162828026076517/0001628280-26-076517-index.htm) |
| **BKD** Brookdale Senior Living Inc. | FIORAVANTI MARK | Director | $460.8K | 50,000 | $9.22 | [Form 4](https://www.sec.gov/Archives/edgar/data/1332349/000133234926000078/0001332349-26-000078-index.htm) |
| **CRML** Critical Metals Corp. | Sage Antony William Paul | Chief Executive Officer, Director | $391.2K | 134,907 | $2.90 | [Form 4](https://www.sec.gov/Archives/edgar/data/1951089/000121390026125461/0001213900-26-125461-index.htm) |

## Biggest insider sales · filed 2026-12-01

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **BLKB** BLACKBAUD INC | CLEARLAKE CAPITAL GROUP, L.P., Feliciano Jose Enrique, Eghbali Behdad | 10% Owner | $414.2M | 8,000,000 | $51.77 | [Form 4](https://www.sec.gov/Archives/edgar/data/1280058/000090514826005194/0000905148-26-005194-index.htm) |
| **ANT** Anthropic, PBC | Rao Krishna | Chief Financial Officer | $75.2M | 830,000 | $90.60 | [Form 4](https://www.sec.gov/Archives/edgar/data/2130357/000215800226000003/0002158002-26-000003-index.htm) |
| **ACT** Enact Holdings, Inc. | Genworth Holdings, Inc. | 10% Owner | $45.2M | 980,036 | $46.11 | [Form 4](https://www.sec.gov/Archives/edgar/data/1823529/000157298326000025/0001572983-26-000025-index.htm) |
| **CDRE** Cadre Holdings, Inc. | KANDERS WARREN B | CEO AND CHAIRMAN, Director, 10% Owner | $43.1M | 1,417,039 | $30.40 | [Form 4](https://www.sec.gov/Archives/edgar/data/1860543/000110465926133457/0001104659-26-133457-index.htm) |
| **BSY** BENTLEY SYSTEMS INC | BENTLEY GREGORY S | Executive Chair & President, Director, 10% Owner | $18.3M | 427,494 | $42.75 | [Form 4](https://www.sec.gov/Archives/edgar/data/1214661/000110465926133353/0001104659-26-133353-index.htm) |

Full list: [`data/insider/2026/12/2026-12-01.md`](data/insider/2026/12/2026-12-01.md)

## Latest weekly recap

[2026-W46](data/weekly/2026-W46.md)

## How it works

- [`scripts/update.py`](scripts/update.py) (Python stdlib only) runs every weekday via [`.github/workflows/daily.yml`](.github/workflows/daily.yml).
- **Insider trades:** reads SEC EDGAR's daily index, parses every Form 4, and keeps open-market purchases (code `P`) and sales (code `S`).
- **Market:** closing prices for major index ETFs, the 11 S&P sector ETFs, and 40 large-cap stocks.
- **Weekly recap:** every Monday, covering the week just ended, including cluster buys (multiple insiders buying the same company).
- Raw JSON lives in [`data/`](data) for anyone who wants to analyze it.

_Informational only, not investment advice. Data: SEC EDGAR (Form 4) and Yahoo Finance; may contain errors or delays._
