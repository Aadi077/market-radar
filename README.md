# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, with a recap of every completed week. Collected by GitHub Actions.

**Last updated:** 2026-12-18

## Market close · 2026-12-17

| Index | Close | Change |
|---|---:|---:|
| S&P 500 (SPY) | 719.14 | +3.30% |
| Nasdaq 100 (QQQ) | 667.39 | +4.45% |
| Dow 30 (DIA) | 490.23 | +2.25% |
| Russell 2000 (IWM) | 264.92 | +2.47% |

![Sector performance](charts/sectors-daily.svg)

**Top large-cap gainers:** **NVDA** +11.75% · **AMD** +11.60% · **INTC** +9.21% · **AVGO** +7.87% · **ORCL** +6.75%  
**Top large-cap decliners:** **PG** -0.51% · **LLY** -0.46% · **KO** -0.38% · **JNJ** -0.23% · **DIS** +0.10%

## Biggest insider buys · filed 2026-12-17

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| Apollo Origination II (Levered) Capital Trust | Apollo Principal Holdings B GP, LLC, APH Holdings (DC), L.P., Apollo Direct Lending Fund II (Levered AIV), L.P., Apollo Direct Lending Advisors II, L.P., Apollo Origination Advisors II GP, LLC | 10% Owner | $110.0M | 4,166,667 | $26.40 | [Form 4](https://www.sec.gov/Archives/edgar/data/2021690/000119312526501512/0001193125-26-501512-index.htm) |
| Apollo Origination II (UL) Capital Trust | Apollo Principal Holdings B GP, LLC, APH Holdings (DC), L.P., Apollo Direct Lending Fund II (Unlevered AIV), L.P., Apollo Direct Lending Advisors II, L.P., Apollo Origination Advisors II GP, LLC | 10% Owner | $85.0M | 3,307,393 | $25.70 | [Form 4](https://www.sec.gov/Archives/edgar/data/2021690/000119312526501560/0001193125-26-501560-index.htm) |
| **PACK** Ranpak Holdings Corp. | JS Capital Management LLC, SOROS JONATHAN T ALLAN | 10% Owner | $17.4M | 4,630,292 | $3.75 | [Form 4](https://www.sec.gov/Archives/edgar/data/1562668/000215286626000001/0002152866-26-000001-index.htm) |
| **PYYX** PYXUS INTERNATIONAL, INC. | Owl Creek Asset Management, L.P., ALTMAN JEFFREY A | 10% Owner | $14.8M | 5,900,203 | $2.50 | [Form 4](https://www.sec.gov/Archives/edgar/data/1269751/000090266426004882/0000902664-26-004882-index.htm) |
| **JUSH** Jushi Holdings Inc. | Cacioppo James | Chief Executive Officer, Director, 10% Owner | $10.0M | 23,809,524 | $0.42 | [Form 4](https://www.sec.gov/Archives/edgar/data/1455939/000162828026080160/0001628280-26-080160-index.htm) |
| **FECOF** First Eagle Credit Opportunities Fund | First Eagle Investment Management, LLC |  | $10.0M | 442,078 | $22.60 | [Form 4](https://www.sec.gov/Archives/edgar/data/1818416/000090514826005387/0000905148-26-005387-index.htm) |
| **CRK** COMSTOCK RESOURCES INC | JWJ BES, LLC | 10% Owner | $8.3M | 828,993 | $9.99 | [Form 4](https://www.sec.gov/Archives/edgar/data/23194/000203348426000001/0002033484-26-000001-index.htm) |
| **BPRE** Bluerock Private Real Estate Fund | KAMFAR RAMIN | Director | $3.8M | 323,003 | $11.73 | [Form 4](https://www.sec.gov/Archives/edgar/data/1551047/000139834426021945/0001398344-26-021945-index.htm) |
| **USAR** USA Rare Earth, Inc. | BLITZER MICHAEL | Director | $2.8M | 600,000 | $4.66 | [Form 4](https://www.sec.gov/Archives/edgar/data/1458423/000145842326000014/0001458423-26-000014-index.htm) |
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $1.7M | 13,400 | $124.54 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000057/0001666120-26-000057-index.htm) |

## Biggest insider sales · filed 2026-12-17

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **ANET** Arista Networks, Inc. | BECHTOLSHEIM ANDREAS | 10% Owner | $57.4M | 300,000 | $191.34 | [Form 4](https://www.sec.gov/Archives/edgar/data/1596532/000159653226000334/0001596532-26-000334-index.htm) |
| **RH** RH | FRIEDMAN GARY G | CHAIRMAN & CEO, Director, 10% Owner | $25.6M | 450,000 | $56.94 | [Form 4](https://www.sec.gov/Archives/edgar/data/1137443/000113744326000004/0001137443-26-000004-index.htm) |
| **ONC** BeOne Medicines Ltd. | Wu Xiaobin | President and COO | $25.1M | 57,388 | $437.50 | [Form 4](https://www.sec.gov/Archives/edgar/data/1651308/000173945226000013/0001739452-26-000013-index.htm) |
| **TDW** TIDEWATER INC | ROBOTTI ROBERT | Director | $20.9M | 300,592 | $69.63 | [Form 4](https://www.sec.gov/Archives/edgar/data/1105838/000110583826000014/0001105838-26-000014-index.htm) |
| **PANW** Palo Alto Networks Inc | Klarich Lee | EVP Chief Product & Tech Ofcr, Director | $20.7M | 47,197 | $438.96 | [Form 4](https://www.sec.gov/Archives/edgar/data/1682260/000149315226057221/0001493152-26-057221-index.htm) |

Full list: [`data/insider/2026/12/2026-12-17.md`](data/insider/2026/12/2026-12-17.md)

## Latest weekly recap

[2026-W50](data/weekly/2026-W50.md)

## How it works

- [`scripts/update.py`](scripts/update.py) (Python stdlib only) runs via [`.github/workflows/daily.yml`](.github/workflows/daily.yml) on four or five days a week; [`scripts/schedule.py`](scripts/schedule.py) picks the days off from the ISO week number.
- Every stage backfills: a missed day is collected by the next run that sees the gap.
- **Insider trades:** reads SEC EDGAR's daily index, parses every Form 4, and keeps open-market purchases (code `P`) and sales (code `S`).
- **Market:** closing prices for major index ETFs, the 11 S&P sector ETFs, and 40 large-cap stocks.
- **Weekly recap:** one per completed week, including cluster buys (multiple insiders buying the same company).
- Raw JSON lives in [`data/`](data) for anyone who wants to analyze it.

_Informational only, not investment advice. Data: SEC EDGAR (Form 4) and Yahoo Finance; may contain errors or delays._
