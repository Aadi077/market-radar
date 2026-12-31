# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, with a recap of every completed week. Collected by GitHub Actions.

**Last updated:** 2026-12-30

## Market close · 2026-12-30

| Index | Close | Change |
|---|---:|---:|
| S&P 500 (SPY) | 729.61 | -0.90% |
| Nasdaq 100 (QQQ) | 669.63 | -0.75% |
| Dow 30 (DIA) | 498.80 | -0.99% |
| Russell 2000 (IWM) | 262.45 | -1.55% |

![Sector performance](charts/sectors-daily.svg)

**Top large-cap gainers:** **PLTR** +2.11% · **CSCO** +1.80% · **TSLA** +0.86% · **IBM** +0.38% · **BRK-B** +0.08%  
**Top large-cap decliners:** **NVDA** -2.46% · **META** -2.34% · **PEP** -2.16% · **CRM** -2.14% · **HD** -1.78%

## Biggest insider buys · filed 2026-12-28

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **UA** Under Armour, Inc. | WATSA V PREM ET AL, FAIRFAX FINANCIAL HOLDINGS LTD/ CAN | 10% Owner | $29.4M | 6,677,749 | $4.40 | [Form 4](https://www.sec.gov/Archives/edgar/data/915191/000094787126001134/0000947871-26-001134-index.htm) |
| **UTI** UNIVERSAL TECHNICAL INSTITUTE INC | Coliseum Capital Management, LLC, Shackelton Christopher S, Coliseum Capital, LLC, COLISEUM CAPITAL PARTNERS, L.P., Gray Adam | Director | $25.2M | 950,613 | $26.56 | [Form 4](https://www.sec.gov/Archives/edgar/data/1356974/000119312526510972/0001193125-26-510972-index.htm) |
| **DMAC** DiaMedica Therapeutics Inc. | TRILL AB, STAHLBERG JAN | 10% Owner | $12.5M | 1,562,500 | $7.98 | [Form 4](https://www.sec.gov/Archives/edgar/data/1401040/000188743626000007/0001887436-26-000007-index.htm) |
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $1.7M | 13,400 | $128.41 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000063/0001666120-26-000063-index.htm) |
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $1.7M | 13,400 | $125.51 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000062/0001666120-26-000062-index.htm) |
| **GEMI** Gemini Space Station, Inc. | Winklevoss Capital Fund, LLC, Winklevoss Cameron Howard, Winklevoss Tyler Howard | Director, 10% Owner | $1.5M | 1,183,462 | $1.25 | [Form 4](https://www.sec.gov/Archives/edgar/data/2055592/000110465926141053/0001104659-26-141053-index.htm) |
| **BNC** BNB Standard Corp | YZILabs Management Ltd., Zhao Changpeng | 10% Owner | $1.4M | 482,694 | $2.91 | [Form 4](https://www.sec.gov/Archives/edgar/data/1482541/000092189526003399/0000921895-26-003399-index.htm) |
| **MITT** TPG Mortgage Investment Trust, Inc. | Smith Nicholas P | Chief Investment Officer, Director | $792.8K | 183,000 | $4.33 | [Form 4](https://www.sec.gov/Archives/edgar/data/1858499/000162828026081305/0001628280-26-081305-index.htm) |
| **CLDI** Calidi Biotherapeutics, Inc. | Leftwich Scott | Director | $500.0K | 526,316 | $0.95 | [Form 4](https://www.sec.gov/Archives/edgar/data/1855485/000149315226058526/0001493152-26-058526-index.htm) |
| **ABEO** ABEONA THERAPEUTICS INC. | Funicular Funds, LP, Cable Car Capital, LP, Ma-Weaver Jacob | 10% Owner | $463.2K | 180,686 | $2.56 | [Form 4](https://www.sec.gov/Archives/edgar/data/318306/000207367926000186/0002073679-26-000186-index.htm) |

## Biggest insider sales · filed 2026-12-28

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **ESLT** ELBIT SYSTEMS LTD | Machlis Bezhalel | President and CEO | $97.6M | 122,789 | $795.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/1027664/000117891326005907/0001178913-26-005907-index.htm) |
| **KNTK** Kinetik Holdings Inc. | ISQ Global Fund II GP LLC, I Squared Capital, LLC, ISQ Holdings, LLC, Wahba Sadek, Bhandari Gautam | 10% Owner | $28.9M | 489,547 | $59.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/2020876/000090514826005449/0000905148-26-005449-index.htm) |
| **VRT** Vertiv Holdings Co | Sanghi Anand | Pres. Americas | $19.7M | 107,591 | $182.69 | [Form 4](https://www.sec.gov/Archives/edgar/data/1843242/000095014226003362/0000950142-26-003362-index.htm) |
| **ESLT** ELBIT SYSTEMS LTD | Kagan Yaacov Shimon | Executive Vice President, CFO | $18.2M | 22,890 | $795.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/1027664/000117891326005901/0001178913-26-005901-index.htm) |
| **GRDN** Guardian Pharmacy Services, Inc. | BINDLEY WILLIAM E | Director, 10% Owner | $14.9M | 284,396 | $52.45 | [Form 4](https://www.sec.gov/Archives/edgar/data/903539/000119312526510702/0001193125-26-510702-index.htm) |

Full list: [`data/insider/2026/12/2026-12-28.md`](data/insider/2026/12/2026-12-28.md)

## Latest weekly recap

[2026-W52](data/weekly/2026-W52.md)

## How it works

- [`scripts/update.py`](scripts/update.py) (Python stdlib only) runs via [`.github/workflows/daily.yml`](.github/workflows/daily.yml) on four or five days a week; [`scripts/schedule.py`](scripts/schedule.py) picks the days off from the ISO week number.
- Every stage backfills: a missed day is collected by the next run that sees the gap.
- **Insider trades:** reads SEC EDGAR's daily index, parses every Form 4, and keeps open-market purchases (code `P`) and sales (code `S`).
- **Market:** closing prices for major index ETFs, the 11 S&P sector ETFs, and 40 large-cap stocks.
- **Weekly recap:** one per completed week, including cluster buys (multiple insiders buying the same company).
- Raw JSON lives in [`data/`](data) for anyone who wants to analyze it.

_Informational only, not investment advice. Data: SEC EDGAR (Form 4) and Yahoo Finance; may contain errors or delays._
