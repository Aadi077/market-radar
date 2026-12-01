# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, updated every weekday with a recap each Monday. Collected by GitHub Actions.

**Last updated:** 2026-12-01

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

## Biggest insider buys · filed 2026-11-30

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **LOOP** Loop Industries, Inc. | GEYGAN JEFFREY RICHART | Director | $3.2B | 16,490,000 | $195.67 | [Form 4](https://www.sec.gov/Archives/edgar/data/1733547/000173354726000004/0001733547-26-000004-index.htm) |
| **KYMR** Kymera Therapeutics, Inc. | BAKER BROS. ADVISORS LP, 667, L.P., Baker Bros. Advisors (GP) LLC, Baker Brothers Life Sciences LP, BAKER FELIX, BAKER JULIAN, BBA 860W S Fund, L.P., BBA 860W G Fund, L.P. | Director, 10% Owner | $625.0M | 4,156,414 | $150.37 | [Form 4](https://www.sec.gov/Archives/edgar/data/1551139/000119312526482201/0001193125-26-482201-index.htm) |
| **ET** Energy Transfer LP | WARREN KELCY L | Director | $18.8M | 1,000,000 | $18.82 | [Form 4](https://www.sec.gov/Archives/edgar/data/1276187/000119312526482256/0001193125-26-482256-index.htm) |
| **HOOD** Robinhood Markets, Inc. | Malka Meyer | Director | $15.0M | 240,500 | $62.36 | [Form 4](https://www.sec.gov/Archives/edgar/data/1571355/000110465926132872/0001104659-26-132872-index.htm) |
| **BH** Biglari Holdings Inc. | BIGLARI, SARDAR, BIGLARI CAPITAL CORP., LION FUND, L.P. | Chairman and CEO, Director, 10% Owner | $4.3M | 11,570 | $370.72 | [Form 4](https://www.sec.gov/Archives/edgar/data/1334429/000092189526003269/0000921895-26-003269-index.htm) |
| **COHR** COHERENT CORP. | PAGLIUCA STEPHEN G | Director | $2.2M | 11,250 | $195.67 | [Form 4](https://www.sec.gov/Archives/edgar/data/820318/000089914026001416/0000899140-26-001416-index.htm) |
| **BORR** Borr Drilling Ltd | Troim Tor Olav | Director | $2.1M | 500,000 | $4.18 | [Form 4](https://www.sec.gov/Archives/edgar/data/1715497/000162828026076150/0001628280-26-076150-index.htm) |
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $2.0M | 13,400 | $149.27 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000044/0001666120-26-000044-index.htm) |
| **FIVN** Five9, Inc. | Mathradas Amit | Chief Executive Officer | $1.5M | 61,957 | $24.13 | [Form 4](https://www.sec.gov/Archives/edgar/data/1288847/000177068626000012/0001770686-26-000012-index.htm) |
| **RELY** Remitly Global, Inc. | Gunningham Sebastian J | Chief Executive Officer, Director | $1.1M | 50,000 | $21.78 | [Form 4](https://www.sec.gov/Archives/edgar/data/1392259/000139225926000009/0001392259-26-000009-index.htm) |

## Biggest insider sales · filed 2026-11-30

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **IHT** INNSUITES HOSPITALITY TRUST | WIRTH JAMES F | President & CEO, 10% Owner | $625.4M | 25,000 | $25,015.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/82473/000149315226054715/0001493152-26-054715-index.htm) |
| **CTRI** Centuri Holdings, Inc. | ICAHN CARL C, ICAHN PARTNERS LP | 10% Owner | $55.8M | 2,544,653 | $21.91 | [Form 4](https://www.sec.gov/Archives/edgar/data/1981599/000153949726003130/0001539497-26-003130-index.htm) |
| **APH** AMPHENOL CORP /DE/ | WALTER LUC | President, HES Division | $42.9M | 568,460 | $75.50 | [Form 4](https://www.sec.gov/Archives/edgar/data/820313/000110465926132798/0001104659-26-132798-index.htm) |
| **AAPL** Apple Inc. | Khan Sabih | COO | $38.8M | 110,000 | $352.82 | [Form 4](https://www.sec.gov/Archives/edgar/data/320193/000114036126046128/0001140361-26-046128-index.htm) |
| **ESTC** Elastic N.V. | Banon Shay | Chief Technology Officer, Director | $33.4M | 400,000 | $83.58 | [Form 4](https://www.sec.gov/Archives/edgar/data/1753445/000112329226001570/0001123292-26-001570-index.htm) |

Full list: [`data/insider/2026/11/2026-11-30.md`](data/insider/2026/11/2026-11-30.md)

## Latest weekly recap

[2026-W46](data/weekly/2026-W46.md)

## How it works

- [`scripts/update.py`](scripts/update.py) (Python stdlib only) runs every weekday via [`.github/workflows/daily.yml`](.github/workflows/daily.yml).
- **Insider trades:** reads SEC EDGAR's daily index, parses every Form 4, and keeps open-market purchases (code `P`) and sales (code `S`).
- **Market:** closing prices for major index ETFs, the 11 S&P sector ETFs, and 40 large-cap stocks.
- **Weekly recap:** every Monday, covering the week just ended, including cluster buys (multiple insiders buying the same company).
- Raw JSON lives in [`data/`](data) for anyone who wants to analyze it.

_Informational only, not investment advice. Data: SEC EDGAR (Form 4) and Yahoo Finance; may contain errors or delays._
