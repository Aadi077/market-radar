# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, with a recap of every completed week. Collected by GitHub Actions.

**Last updated:** 2026-12-22

## Market close · 2026-12-21

| Index | Close | Change |
|---|---:|---:|
| S&P 500 (SPY) | 731.48 | +0.56% |
| Nasdaq 100 (QQQ) | 677.99 | +0.01% |
| Dow 30 (DIA) | 497.38 | +0.41% |
| Russell 2000 (IWM) | 267.59 | +0.29% |

![Sector performance](charts/sectors-daily.svg)

**Top large-cap gainers:** **GE** +2.88% · **GOOGL** +2.72% · **NFLX** +2.50% · **AVGO** +2.24% · **AMZN** +1.98%  
**Top large-cap decliners:** **PEP** -1.82% · **AMD** -1.54% · **CRM** -1.47% · **HD** -1.40% · **ADBE** -1.21%

## Biggest insider buys · filed 2026-12-21

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **NNI** NELNET INC | DUNLAP MICHAEL S | Executive Chairman of Board, Director, 10% Owner | $127.3M | 1,177,540 | $108.12 | [Form 4](https://www.sec.gov/Archives/edgar/data/1269797/000100888626000272/0001008886-26-000272-index.htm) |
| **MFM** ABERDEEN MUNICIPAL INCOME FUND | JPMorgan Chase Bank, N.A. | 10% Owner | $60.0M | 600 | $100,000.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/801961/000119312526505817/0001193125-26-505817-index.htm) |
| **KNOP** KNOT Offshore Partners LP | Seglem Trygve | Director | $50.5M | 4,036,424 | $12.50 | [Form 4](https://www.sec.gov/Archives/edgar/data/1564180/000110465926139650/0001104659-26-139650-index.htm) |
| **NNI** NELNET INC | DUNLAP MICHAEL S | Executive Chairman of Board, Director, 10% Owner | $43.9M | 405,814 | $108.12 | [Form 4](https://www.sec.gov/Archives/edgar/data/1269797/000100888626000271/0001008886-26-000271-index.htm) |
| 5C Lending Partners Corp. | MSD CAPITAL, L.P., MSD Portfolio L.P. - Investments, Noble Environmental Investments, LLC, DELL MICHAEL S | 10% Owner | $23.9M | 973,961 | $24.56 | [Form 4](https://www.sec.gov/Archives/edgar/data/1998387/000119312526505333/0001193125-26-505333-index.htm) |
| **CRH** CRH PUBLIC LTD CO | Buckley Peter J. | See Remarks | $5.3M | 62,799 | $85.01 | [Form 4](https://www.sec.gov/Archives/edgar/data/2040319/000119312526505334/0001193125-26-505334-index.htm) |
| **BPRE** Bluerock Private Real Estate Fund | KAMFAR RAMIN | Director | $2.7M | 230,000 | $11.75 | [Form 4](https://www.sec.gov/Archives/edgar/data/1551047/000139834426022121/0001398344-26-022121-index.htm) |
| **OPTU** Optimum Communications, Inc. | SUBIN NEIL S, MILFAM LLC, MILFAM GP, LLC, Dark Mirage, LP | 10% Owner | $2.5M | 5,000,000 | $0.50 | [Form 4](https://www.sec.gov/Archives/edgar/data/2023628/000121390026131509/0001213900-26-131509-index.htm) |
| Hamilton Lane Private Secondary Fund | Gildea Brian Charles | Co-President/Co-PEO, Director | $2.0M | 153,531 | $13.03 | [Form 4](https://www.sec.gov/Archives/edgar/data/1979235/000121390026131316/0001213900-26-131316-index.htm) |
| **MCHP** MICROCHIP TECHNOLOGY INC | Sanghi Steve | President, CEO and Chair of Bd, Director | $2.0M | 31,000 | $63.79 | [Form 4](https://www.sec.gov/Archives/edgar/data/827054/000118192826000044/0001181928-26-000044-index.htm) |

## Biggest insider sales · filed 2026-12-21

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **ATAT** Atour Lifestyle Holdings Ltd | Wang Haijun | Chief Executive Officer, Director | $162.7M | 4,600,000 | $35.37 | [Form 4](https://www.sec.gov/Archives/edgar/data/1853717/000095010326019583/0000950103-26-019583-index.htm) |
| **NNI** NELNET INC | DUNLAP MICHAEL S | Executive Chairman of Board, Director, 10% Owner | $127.3M | 1,177,540 | $108.12 | [Form 4](https://www.sec.gov/Archives/edgar/data/1269797/000100888626000272/0001008886-26-000272-index.htm) |
| **VOR** Vor Biopharma Inc. | RA CAPITAL MANAGEMENT, L.P., RA Capital Healthcare Fund LP, Kolchinsky Peter, Shah Rajeev M. | 10% Owner | $48.8M | 2,156,346 | $22.62 | [Form 4](https://www.sec.gov/Archives/edgar/data/1384859/000123191926001760/0001231919-26-001760-index.htm) |
| **NNI** NELNET INC | DUNLAP MICHAEL S | Executive Chairman of Board, Director, 10% Owner | $43.9M | 405,814 | $108.12 | [Form 4](https://www.sec.gov/Archives/edgar/data/1269797/000100888626000271/0001008886-26-000271-index.htm) |
| **FLYW** Flywire Corp | Voss Capital, LP, Voss Value Master Fund, LP, Voss Value-Oriented Special Situations Fund, LP, Voss Advisors GP, LLC, Cocke Travis W. | 10% Owner | $35.6M | 1,603,812 | $22.19 | [Form 4](https://www.sec.gov/Archives/edgar/data/1798383/000206075726000065/0002060757-26-000065-index.htm) |

Full list: [`data/insider/2026/12/2026-12-21.md`](data/insider/2026/12/2026-12-21.md)

## Latest weekly recap

[2026-W51](data/weekly/2026-W51.md)

## How it works

- [`scripts/update.py`](scripts/update.py) (Python stdlib only) runs via [`.github/workflows/daily.yml`](.github/workflows/daily.yml) on four or five days a week; [`scripts/schedule.py`](scripts/schedule.py) picks the days off from the ISO week number.
- Every stage backfills: a missed day is collected by the next run that sees the gap.
- **Insider trades:** reads SEC EDGAR's daily index, parses every Form 4, and keeps open-market purchases (code `P`) and sales (code `S`).
- **Market:** closing prices for major index ETFs, the 11 S&P sector ETFs, and 40 large-cap stocks.
- **Weekly recap:** one per completed week, including cluster buys (multiple insiders buying the same company).
- Raw JSON lives in [`data/`](data) for anyone who wants to analyze it.

_Informational only, not investment advice. Data: SEC EDGAR (Form 4) and Yahoo Finance; may contain errors or delays._
