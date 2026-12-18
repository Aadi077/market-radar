# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, updated every weekday with a recap each Monday. Collected by GitHub Actions.

**Last updated:** 2026-12-17

## Market close · 2026-12-16

| Index | Close | Change |
|---|---:|---:|
| S&P 500 (SPY) | 696.15 | +1.10% |
| Nasdaq 100 (QQQ) | 638.94 | +1.98% |
| Dow 30 (DIA) | 479.43 | +0.39% |
| Russell 2000 (IWM) | 258.54 | +0.77% |

![Sector performance](charts/sectors-daily.svg)

**Top large-cap gainers:** **AMD** +9.30% · **TMO** +5.40% · **INTC** +4.54% · **ORCL** +3.79% · **NVDA** +3.41%  
**Top large-cap decliners:** **GE** -2.72% · **CRM** -2.69% · **DIS** -2.68% · **MCD** -1.31% · **MRK** -1.23%

## Biggest insider buys · filed 2026-12-16

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **RBCAA** REPUBLIC BANCORP INC /KY/ | TRAGER STEVE | EXECUTIVE CHAIR & CEO, Director, 10% Owner | $46.3M | 595,852 | $77.78 | [Form 4](https://www.sec.gov/Archives/edgar/data/921557/000107858726000002/0001078587-26-000002-index.htm) |
| Keenova Therapeutics plc | GOLDENTREE ASSET MANAGEMENT LP, GoldenTree Asset Management LLC, Tananbaum Steven A. | 10% Owner | $15.2M | 175,000 | $86.63 | [Form 4](https://www.sec.gov/Archives/edgar/data/1278951/000149315226057040/0001493152-26-057040-index.htm) |
| **BRSL** Brightstar Lottery PLC | Drago Enrico | Director | $3.9M | 450,000 | $8.76 | [Form 4](https://www.sec.gov/Archives/edgar/data/1619762/000161976226000087/0001619762-26-000087-index.htm) |
| **GF** NEW GERMANY FUND INC | Saba Capital Management, L.P. | 10% Owner | $3.3M | 343,732 | $9.67 | [Form 4](https://www.sec.gov/Archives/edgar/data/858706/000151028126000546/0001510281-26-000546-index.htm) |
| **LOBO** LOBO TECHNOLOGIES LTD. | Xu Huajian | CEO/Chairman, Director, 10% Owner | $2.2M | 5,000,000 | $0.44 | [Form 4](https://www.sec.gov/Archives/edgar/data/1932072/000149315226057100/0001493152-26-057100-index.htm) |
| **SIF** SIFCO INDUSTRIES INC | Topline Capital Management, LLC, McBirney Collin |  | $2.1M | 114,362 | $18.42 | [Form 4](https://www.sec.gov/Archives/edgar/data/1792547/000179254926000041/0001792549-26-000041-index.htm) |
| **SIF** SIFCO INDUSTRIES INC | Topline Capital Partners, LP | 10% Owner | $2.1M | 114,362 | $18.42 | [Form 4](https://www.sec.gov/Archives/edgar/data/90168/000175407426000004/0001754074-26-000004-index.htm) |
| **TMC** TMC the metals Co Inc. | Hess Michael Bernard | Director | $1.9M | 1,000,000 | $1.89 | [Form 4](https://www.sec.gov/Archives/edgar/data/2077938/000162828026079828/0001628280-26-079828-index.htm) |
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $1.7M | 13,400 | $123.73 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000056/0001666120-26-000056-index.htm) |
| **NMM** Navios Maritime Partners L.P. | Frangou Angeliki | See Remarks, Director, 10% Owner | $1.2M | 13,868 | $83.44 | [Form 4](https://www.sec.gov/Archives/edgar/data/1310495/000119312526500151/0001193125-26-500151-index.htm) |

## Biggest insider sales · filed 2026-12-16

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **BIO BIO.B** BIO-RAD LABORATORIES, INC. | SCHWARTZ NORMAN D | Chairman & CEO, Director, 10% Owner | $319.2M | 940,000 | $339.62 | [Form 4](https://www.sec.gov/Archives/edgar/data/12208/000094080526000008/0000940805-26-000008-index.htm) |
| **AVGO** Broadcom Inc. | SAMUELI HENRY | Director | $225.0M | 631,624 | $356.23 | [Form 4](https://www.sec.gov/Archives/edgar/data/1730168/000110465926137886/0001104659-26-137886-index.htm) |
| **U** Unity Software Inc. | SLTA IV (GP), L.L.C., Silver Lake Partners IV, L.P., Silver Lake Technology Investors IV (Delaware II), L.P., SLP Union Aggregator, L.P., SLP Union GP, L.L.C., Silver Lake Technology Associates IV, L.P., Silver Lake Group, L.L.C., Durban Egon | Director | $207.0M | 4,000,000 | $51.75 | [Form 4](https://www.sec.gov/Archives/edgar/data/1651403/000119312526499465/0001193125-26-499465-index.htm) |
| **TPC** TUTOR PERINI CORP | TUTOR RONALD N | Director | $93.5M | 1,000,000 | $93.49 | [Form 4](https://www.sec.gov/Archives/edgar/data/77543/000007754326000239/0000077543-26-000239-index.htm) |
| **RCUS** Arcus Biosciences, Inc. | GILEAD SCIENCES, INC. | 10% Owner | $86.0M | 5,896,226 | $14.59 | [Form 4](https://www.sec.gov/Archives/edgar/data/1724521/000112329226001696/0001123292-26-001696-index.htm) |

Full list: [`data/insider/2026/12/2026-12-16.md`](data/insider/2026/12/2026-12-16.md)

## Latest weekly recap

[2026-W46](data/weekly/2026-W46.md)

## How it works

- [`scripts/update.py`](scripts/update.py) (Python stdlib only) runs every weekday via [`.github/workflows/daily.yml`](.github/workflows/daily.yml).
- **Insider trades:** reads SEC EDGAR's daily index, parses every Form 4, and keeps open-market purchases (code `P`) and sales (code `S`).
- **Market:** closing prices for major index ETFs, the 11 S&P sector ETFs, and 40 large-cap stocks.
- **Weekly recap:** every Monday, covering the week just ended, including cluster buys (multiple insiders buying the same company).
- Raw JSON lives in [`data/`](data) for anyone who wants to analyze it.

_Informational only, not investment advice. Data: SEC EDGAR (Form 4) and Yahoo Finance; may contain errors or delays._
