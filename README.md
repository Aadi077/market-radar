# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, updated every weekday with a recap each Monday. Collected by GitHub Actions.

**Last updated:** 2026-12-16

## Market close · 2026-12-14

| Index | Close | Change |
|---|---:|---:|
| S&P 500 (SPY) | 697.43 | -1.11% |
| Nasdaq 100 (QQQ) | 631.80 | -1.37% |
| Dow 30 (DIA) | 485.31 | -1.00% |
| Russell 2000 (IWM) | 260.92 | -0.89% |

![Sector performance](charts/sectors-daily.svg)

**Top large-cap gainers:** **TSLA** +3.84% · **PEP** +3.61% · **ORCL** +1.46% · **MCD** +1.32% · **CSCO** +1.22%  
**Top large-cap decliners:** **INTC** -5.11% · **META** -4.10% · **NFLX** -4.01% · **NVDA** -3.07% · **JPM** -2.91%

## Biggest insider buys · filed 2026-12-15

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **FLG** FLAGSTAR BANK, NATIONAL ASSOCIATION | Liberty 77 Capital L.P., Liberty Strategic Capital (CEN) Holdings, LLC, Liberty 77 Capital Partners L.P., Liberty Capital L.L.C., STM Partners LLC, MNUCHIN STEVEN T | Director, 10% Owner | $50.1M | 5,450,000 | $9.19 | [Form 4](https://www.sec.gov/Archives/edgar/data/910073/000095014226003295/0000950142-26-003295-index.htm) |
| **PROK** PROKIDNEY CORP. | Legorreta Pablo G. | Director, 10% Owner | $28.7M | 24,364,405 | $1.18 | [Form 4](https://www.sec.gov/Archives/edgar/data/1507678/000119312526497465/0001193125-26-497465-index.htm) |
| **HOOD** Robinhood Markets, Inc. | Malka Meyer | Director | $14.9M | 222,000 | $67.31 | [Form 4](https://www.sec.gov/Archives/edgar/data/1571355/000110465926137350/0001104659-26-137350-index.htm) |
| **PROK** PROKIDNEY CORP. | Control Empresarial de Capitales S.A. de C.V. | 10% Owner | $10.0M | 8,474,576 | $1.18 | [Form 4](https://www.sec.gov/Archives/edgar/data/1273693/000114036126048197/0001140361-26-048197-index.htm) |
| **BH** Biglari Holdings Inc. | BIGLARI, SARDAR, BIGLARI CAPITAL CORP., LION FUND, L.P. | Chairman and CEO, Director, 10% Owner | $4.0M | 2,000 | $1,991.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/1334429/000092189526003344/0000921895-26-003344-index.htm) |
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $1.7M | 13,400 | $125.93 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000055/0001666120-26-000055-index.htm) |
| **TFIN** Triumph Financial, Inc. | Sepulveda Carlos M | Director | $1.5M | 30,000 | $49.91 | [Form 4](https://www.sec.gov/Archives/edgar/data/1405703/000162828026079293/0001628280-26-079293-index.htm) |
| **NMM** Navios Maritime Partners L.P. | Frangou Angeliki | See Remarks, Director, 10% Owner | $1.5M | 17,082 | $85.12 | [Form 4](https://www.sec.gov/Archives/edgar/data/1310495/000119312526498098/0001193125-26-498098-index.htm) |
| **NASDAQ:SVC** Service Properties Trust | PORTNOY ADAM D. | Director | $1.1M | 200,000 | $5.29 | [Form 4](https://www.sec.gov/Archives/edgar/data/1273871/000110465926137466/0001104659-26-137466-index.htm) |
| **GEV** GE Vernova Inc. | ANGEL STEPHEN F | Director | $1.0M | 1,500 | $695.40 | [Form 4](https://www.sec.gov/Archives/edgar/data/1190775/000162828026079346/0001628280-26-079346-index.htm) |

## Biggest insider sales · filed 2026-12-15

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **PI** IMPINJ INC | SYLEBRA CAPITAL LLC | Director | $15.0M | 77,999 | $191.97 | [Form 4](https://www.sec.gov/Archives/edgar/data/1114995/000200307426000020/0002003074-26-000020-index.htm) |
| **TDW** TIDEWATER INC | ROBOTTI ROBERT | Director | $13.3M | 197,069 | $67.44 | [Form 4](https://www.sec.gov/Archives/edgar/data/1105838/000110583826000011/0001105838-26-000011-index.htm) |
| **AXTI** AXT INC | YOUNG MORRIS S | CEO, Director | $8.0M | 227,429 | $35.38 | [Form 4](https://www.sec.gov/Archives/edgar/data/1051627/000143774926039958/0001437749-26-039958-index.htm) |
| **VMRK** VIVMARK RESIDENTIAL | NEITHERCUT DAVID J | Director | $6.7M | 100,000 | $66.67 | [Form 4](https://www.sec.gov/Archives/edgar/data/1219726/000090610726000091/0000906107-26-000091-index.htm) |
| **RBLX** Roblox Corp | Baszucki David | President & CEO, Director, 10% Owner | $4.9M | 66,896 | $73.10 | [Form 4](https://www.sec.gov/Archives/edgar/data/1834991/000131509826000231/0001315098-26-000231-index.htm) |

Full list: [`data/insider/2026/12/2026-12-15.md`](data/insider/2026/12/2026-12-15.md)

## Latest weekly recap

[2026-W46](data/weekly/2026-W46.md)

## How it works

- [`scripts/update.py`](scripts/update.py) (Python stdlib only) runs every weekday via [`.github/workflows/daily.yml`](.github/workflows/daily.yml).
- **Insider trades:** reads SEC EDGAR's daily index, parses every Form 4, and keeps open-market purchases (code `P`) and sales (code `S`).
- **Market:** closing prices for major index ETFs, the 11 S&P sector ETFs, and 40 large-cap stocks.
- **Weekly recap:** every Monday, covering the week just ended, including cluster buys (multiple insiders buying the same company).
- Raw JSON lives in [`data/`](data) for anyone who wants to analyze it.

_Informational only, not investment advice. Data: SEC EDGAR (Form 4) and Yahoo Finance; may contain errors or delays._
