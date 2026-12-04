# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, updated every weekday with a recap each Monday. Collected by GitHub Actions.

**Last updated:** 2026-12-04

## Market close · 2026-12-03

| Index | Close | Change |
|---|---:|---:|
| S&P 500 (SPY) | 739.18 | +0.04% |
| Nasdaq 100 (QQQ) | 672.16 | +0.89% |
| Dow 30 (DIA) | 511.73 | -0.17% |
| Russell 2000 (IWM) | 276.71 | -0.09% |

![Sector performance](charts/sectors-daily.svg)

**Top large-cap gainers:** **IBM** +8.71% · **CSCO** +7.51% · **AMD** +7.14% · **INTC** +4.23% · **AVGO** +1.09%  
**Top large-cap decliners:** **CRM** -4.93% · **META** -2.91% · **ADBE** -2.24% · **BAC** -2.08% · **MSFT** -1.98%

## Biggest insider buys · filed 2026-12-03

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| Hamilton Lane Credit Income Fund | HAMILTON LANE ADVISORS LLC | 10% Owner | $37.2M | 3,677,869 | $10.11 | [Form 4](https://www.sec.gov/Archives/edgar/data/1573767/000121390026126407/0001213900-26-126407-index.htm) |
| **NTZ** NATUZZI S P A | NATUZZI PASQUALE | Director | $20.2M | 49,115,910 | $0.41 | [Form 4](https://www.sec.gov/Archives/edgar/data/942985/000119312526486834/0001193125-26-486834-index.htm) |
| Hamilton Lane Private Secondary Fund | HAMILTON LANE ADVISORS LLC | 10% Owner | $14.5M | 1,132,228 | $12.81 | [Form 4](https://www.sec.gov/Archives/edgar/data/1573767/000121390026126405/0001213900-26-126405-index.htm) |
| Core University Living Real Estate Income Trust | SEI Core Property Fund, L.P. | 10% Owner | $10.0M | 980,584 | $10.20 | [Form 4](https://www.sec.gov/Archives/edgar/data/2119505/000139834426021179/0001398344-26-021179-index.htm) |
| **JBS** JBS N.V. | Batista Joesley Mendonca | Director | $4.7M | 384,300 | $12.35 | [Form 4](https://www.sec.gov/Archives/edgar/data/1479205/000121390026126612/0001213900-26-126612-index.htm) |
| **JBS** JBS N.V. | Batista Wesley Mendonca | Director | $4.7M | 384,300 | $12.35 | [Form 4](https://www.sec.gov/Archives/edgar/data/1479450/000121390026126614/0001213900-26-126614-index.htm) |
| **FUN** Six Flags Entertainment Corporation/NEW | JAFFER REHAN | Director | $4.1M | 345,000 | $11.82 | [Form 4](https://www.sec.gov/Archives/edgar/data/1364501/000199900126000127/0001999001-26-000127-index.htm) |
| **ABTC** American Bitcoin Corp. | Mateen Justin | Director | $4.0M | 675,000 | $5.98 | [Form 4](https://www.sec.gov/Archives/edgar/data/1755953/000119312526485881/0001193125-26-485881-index.htm) |
| **DXYZ** Destiny Tech100 Inc. | Saba Capital Management, L.P. | 10% Owner | $2.9M | 112,286 | $25.91 | [Form 4](https://www.sec.gov/Archives/edgar/data/1843974/000151028126000505/0001510281-26-000505-index.htm) |
| **FBDT** First Breach, Inc. | BASOLIS ELBERT G JR | Director | $2.0M | 2,000,000 | $1.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/1243340/000121390026126592/0001213900-26-126592-index.htm) |

## Biggest insider sales · filed 2026-12-03

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **TALO** TALOS ENERGY INC. | Control Empresarial de Capitales S.A. de C.V. | 10% Owner | $53.2M | 3,338,271 | $15.93 | [Form 4](https://www.sec.gov/Archives/edgar/data/1273693/000114036126046838/0001140361-26-046838-index.htm) |
| **ABNB** Airbnb, Inc. | Chesky Brian | CEO and Chairman, Director, 10% Owner | $44.2M | 242,310 | $182.59 | [Form 4](https://www.sec.gov/Archives/edgar/data/1559720/000119312526487451/0001193125-26-487451-index.htm) |
| **ALAB** Astera Labs, Inc. | ALBA MANUEL | Director | $41.5M | 183,000 | $226.54 | [Form 4](https://www.sec.gov/Archives/edgar/data/1134727/000113472726000015/0001134727-26-000015-index.htm) |
| **LTH** Life Time Group Holdings, Inc. | Akradi Bahram | FOUNDER & CEO, Director | $38.5M | 808,130 | $47.60 | [Form 4](https://www.sec.gov/Archives/edgar/data/1295679/000129567926000029/0001295679-26-000029-index.htm) |
| **EL** ESTEE LAUDER COMPANIES INC | FRIBOURG PAUL J | Director | $32.9M | 279,672 | $117.50 | [Form 4](https://www.sec.gov/Archives/edgar/data/1001250/000107093826000033/0001070938-26-000033-index.htm) |

Full list: [`data/insider/2026/12/2026-12-03.md`](data/insider/2026/12/2026-12-03.md)

## Latest weekly recap

[2026-W46](data/weekly/2026-W46.md)

## How it works

- [`scripts/update.py`](scripts/update.py) (Python stdlib only) runs every weekday via [`.github/workflows/daily.yml`](.github/workflows/daily.yml).
- **Insider trades:** reads SEC EDGAR's daily index, parses every Form 4, and keeps open-market purchases (code `P`) and sales (code `S`).
- **Market:** closing prices for major index ETFs, the 11 S&P sector ETFs, and 40 large-cap stocks.
- **Weekly recap:** every Monday, covering the week just ended, including cluster buys (multiple insiders buying the same company).
- Raw JSON lives in [`data/`](data) for anyone who wants to analyze it.

_Informational only, not investment advice. Data: SEC EDGAR (Form 4) and Yahoo Finance; may contain errors or delays._
