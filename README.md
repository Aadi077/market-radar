# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, with a recap of every completed week. Collected by GitHub Actions.

**Last updated:** 2026-12-20

## Market close · 2026-12-18

| Index | Close | Change |
|---|---:|---:|
| S&P 500 (SPY) | 727.39 | +1.15% |
| Nasdaq 100 (QQQ) | 677.90 | +1.57% |
| Dow 30 (DIA) | 495.34 | +1.04% |
| Russell 2000 (IWM) | 266.81 | +0.71% |

![Sector performance](charts/sectors-daily.svg)

**Top large-cap gainers:** **PLTR** +4.86% · **TSLA** +4.60% · **CSCO** +4.59% · **MSFT** +2.95% · **XOM** +2.78%  
**Top large-cap decliners:** **MRK** -1.36% · **CRM** -0.99% · **LLY** -0.75% · **UNH** -0.54% · **TMO** +0.05%

## Biggest insider buys · filed 2026-12-18

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **DAL** DELTA AIR LINES, INC. | BERKSHIRE HATHAWAY INC | 10% Owner | $308.4M | 3,815,762 | $80.83 | [Form 4](https://www.sec.gov/Archives/edgar/data/1067983/000119312526503585/0001193125-26-503585-index.htm) |
| 5C Lending Partners Corp. | LIBERTY MUTUAL HOLDING Co INC. | 10% Owner | $24.4M | 993,688 | $24.56 | [Form 4](https://www.sec.gov/Archives/edgar/data/1998387/000119312526503362/0001193125-26-503362-index.htm) |
| **FMFG** Farmers & Merchants Bancshares, Inc. | RENBAUM BARRY J., RENBAUM CAROL ELLEN | 10% Owner | $13.1M | 6,998 | $1,867.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/1698022/000163168026000002/0001631680-26-000002-index.htm) |
| **BWG** BrandywineGLOBAL-Global Income Opportunities Fund Inc | THRIVENT FINANCIAL FOR LUTHERANS | 10% Owner | $7.0M | 700,000 | $10.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/1504545/000031498426000054/0000314984-26-000054-index.htm) |
| **ANGX** Angel Studios, Inc. | Sarowitz Steven I | Director | $2.7M | 622,636 | $4.29 | [Form 4](https://www.sec.gov/Archives/edgar/data/1865200/000186520026000116/0001865200-26-000116-index.htm) |
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $1.7M | 13,400 | $124.96 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000058/0001666120-26-000058-index.htm) |
| **ZVIA** Zevia PBC | Topline Capital Management, LLC, McBirney Collin |  | $1.2M | 1,490,423 | $0.78 | [Form 4](https://www.sec.gov/Archives/edgar/data/1792547/000179254926000043/0001792549-26-000043-index.htm) |
| **ZVIA** Zevia PBC | Topline Capital Partners, LP | 10% Owner | $1.2M | 1,490,423 | $0.78 | [Form 4](https://www.sec.gov/Archives/edgar/data/1754074/000175407426000006/0001754074-26-000006-index.htm) |
| **DSM** BNY MELLON STRATEGIC MUNICIPAL BOND FUND, INC. | Saba Capital Management, L.P. | 10% Owner | $1.1M | 217,906 | $5.25 | [Form 4](https://www.sec.gov/Archives/edgar/data/855887/000151028126000555/0001510281-26-000555-index.htm) |
| **TCPC** BlackRock TCP Capital Corp. | Saba Capital Management, L.P. | 10% Owner | $1.1M | 304,236 | $3.71 | [Form 4](https://www.sec.gov/Archives/edgar/data/1370755/000151028126000558/0001510281-26-000558-index.htm) |

## Biggest insider sales · filed 2026-12-18

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **SYY** Sysco Holdings Corp | Ki Atlantic Holdings Limited | 10% Owner | $5.0B | 66,725,133 | $75.67 | [Form 4](https://www.sec.gov/Archives/edgar/data/2168014/000114036126048884/0001140361-26-048884-index.htm) |
| **BILI** Bilibili Inc. | Chen Rui | Chairman of the Board and CEO, Director, 10% Owner | $30.9M | 2,500,000 | $12.38 | [Form 4](https://www.sec.gov/Archives/edgar/data/1723690/000095010326019488/0000950103-26-019488-index.htm) |
| **IOT** Samsara Inc. | Andreessen Marc L | Director | $24.7M | 600,000 | $41.15 | [Form 4](https://www.sec.gov/Archives/edgar/data/1160077/000116007726000015/0001160077-26-000015-index.htm) |
| **BSY** BENTLEY SYSTEMS INC | Bentley Raymond B. | Director, 10% Owner | $19.3M | 500,000 | $38.70 | [Form 4](https://www.sec.gov/Archives/edgar/data/1031308/000110465926139137/0001104659-26-139137-index.htm) |
| **LI** Li Auto Inc. | Wang Xing | Director, 10% Owner | $16.5M | 2,908,600 | $5.68 | [Form 4](https://www.sec.gov/Archives/edgar/data/1791706/000181859926000014/0001818599-26-000014-index.htm) |

Full list: [`data/insider/2026/12/2026-12-18.md`](data/insider/2026/12/2026-12-18.md)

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
