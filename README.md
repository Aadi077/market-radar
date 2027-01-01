# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, with a recap of every completed week. Collected by GitHub Actions.

**Last updated:** 2026-12-31

## Market close · 2026-12-31

| Index | Close | Change |
|---|---:|---:|
| S&P 500 (SPY) | 723.41 | -0.85% |
| Nasdaq 100 (QQQ) | 662.52 | -1.06% |
| Dow 30 (DIA) | 494.26 | -0.91% |
| Russell 2000 (IWM) | 259.94 | -0.96% |

![Sector performance](charts/sectors-daily.svg)

**Top large-cap gainers:** **CVX** +1.29% · **XOM** +1.19% · **TSLA** +0.63% · **PEP** +0.35% · **ADBE** +0.20%  
**Top large-cap decliners:** **GE** -2.98% · **CSCO** -2.23% · **IBM** -2.23% · **ORCL** -2.10% · **V** -2.00%

## Biggest insider buys · filed 2026-12-30

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| AGL Private Credit Income Fund | Abu Dhabi Investment Authority, Platinum International Investment Holding RSC Ltd, Platinum Falcon B 2018 RSC Ltd, Platinum Bird C 2024 RSC Ltd | 10% Owner | $37.9M | 1,633,798 | $23.21 | [Form 4](https://www.sec.gov/Archives/edgar/data/2011498/000119312526515031/0001193125-26-515031-index.htm) |
| **KYMR** Kymera Therapeutics, Inc. | BAKER BROS. ADVISORS LP, 667, L.P., Baker Bros. Advisors (GP) LLC, Baker Brothers Life Sciences LP, BAKER FELIX, BAKER JULIAN, BBA 860W S Fund, L.P., BBA 860W G Fund, L.P., BBA 860W A Fund, L.P. | Director, 10% Owner | $20.0M | 131,460 | $152.14 | [Form 4](https://www.sec.gov/Archives/edgar/data/1551139/000119312526515534/0001193125-26-515534-index.htm) |
| **BORR** Borr Drilling Ltd | Troim Tor Olav | Director | $18.2M | 4,000,000 | $4.55 | [Form 4](https://www.sec.gov/Archives/edgar/data/1715497/000162828026081463/0001628280-26-081463-index.htm) |
| **FUND** SPROTT FOCUS TRUST INC. | GEORGE W WHITNEY | Director, 10% Owner | $4.8M | 563,018 | $8.54 | [Form 4](https://www.sec.gov/Archives/edgar/data/1185838/000119312526515397/0001193125-26-515397-index.htm) |
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $1.7M | 13,400 | $128.19 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000065/0001666120-26-000065-index.htm) |
| **VRNO** Verano Holdings Corp. | Archos George Peter | CEO, President, Director | $1.3M | 700,000 | $1.84 | [Form 4](https://www.sec.gov/Archives/edgar/data/1935777/000149315226058850/0001493152-26-058850-index.htm) |
| **SJT** SAN JUAN BASIN ROYALTY TRUST | OLIVER ERIC L, SoftVest, LP, SoftVest GP I, LLC | 10% Owner | $737.2K | 149,288 | $4.94 | [Form 4](https://www.sec.gov/Archives/edgar/data/1168602/000110465926141698/0001104659-26-141698-index.htm) |
| **SDHY** PGIM Global High Yield Fund, Inc. | Cignarella Robert |  | $668.3K | 45,000 | $14.85 | [Form 4](https://www.sec.gov/Archives/edgar/data/1601702/000160170226000001/0001601702-26-000001-index.htm) |
| **PRTA** PROTHENA CORP PUBLIC LTD CO | SCULLY WILLIAM P | 10% Owner | $371.1K | 50,000 | $7.42 | [Form 4](https://www.sec.gov/Archives/edgar/data/1559053/000104546326000033/0001045463-26-000033-index.htm) |
| **LEE** LEE ENTERPRISES, Inc | Quint Digital Ltd | 10% Owner | $347.6K | 45,177 | $7.69 | [Form 4](https://www.sec.gov/Archives/edgar/data/58361/000201162026000008/0002011620-26-000008-index.htm) |

## Biggest insider sales · filed 2026-12-30

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **ABNB** Airbnb, Inc. | Chesky Brian | CEO and Chairman, Director, 10% Owner | $37.9M | 208,219 | $181.88 | [Form 4](https://www.sec.gov/Archives/edgar/data/1559720/000119312526515471/0001193125-26-515471-index.htm) |
| **ELMT** Elmet Group Co. | Schott George P. | 10% Owner | $20.0M | 1,000,000 | $20.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/2101698/000121390026134196/0001213900-26-134196-index.htm) |
| **WDAY** Workday, Inc. | DUFFIELD DAVID A | 10% Owner | $17.9M | 107,500 | $166.18 | [Form 4](https://www.sec.gov/Archives/edgar/data/938071/000093807126000081/0000938071-26-000081-index.htm) |
| **BRZE** Braze, Inc. | Agrawal Neeraj | Director | $14.2M | 304,120 | $46.68 | [Form 4](https://www.sec.gov/Archives/edgar/data/1532809/000153280926000010/0001532809-26-000010-index.htm) |
| **GRDN** Guardian Pharmacy Services, Inc. | BINDLEY WILLIAM E | Director, 10% Owner | $10.0M | 196,092 | $51.14 | [Form 4](https://www.sec.gov/Archives/edgar/data/903539/000119312526515293/0001193125-26-515293-index.htm) |

Full list: [`data/insider/2026/12/2026-12-30.md`](data/insider/2026/12/2026-12-30.md)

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
