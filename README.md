# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, updated every weekday with a recap each Monday. Collected by GitHub Actions.

**Last updated:** 2026-12-15

## Market close · 2026-12-11

| Index | Close | Change |
|---|---:|---:|
| S&P 500 (SPY) | 705.29 | +0.25% |
| Nasdaq 100 (QQQ) | 640.57 | +1.26% |
| Dow 30 (DIA) | 490.21 | -0.28% |
| Russell 2000 (IWM) | 263.25 | -0.33% |

![Sector performance](charts/sectors-daily.svg)

**Top large-cap gainers:** **AVGO** +8.72% · **META** +5.85% · **GE** +3.34% · **NFLX** +3.17% · **AMD** +3.15%  
**Top large-cap decliners:** **CVX** -5.53% · **XOM** -5.26% · **CRM** -2.87% · **COST** -1.64% · **WFC** -1.56%

## Biggest insider buys · filed 2026-12-14

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| Hamilton Lane Venture Capital & Growth Fund | HAMILTON LANE ADVISORS LLC | 10% Owner | $25.0M | 1,195,012 | $20.92 | [Form 4](https://www.sec.gov/Archives/edgar/data/1573767/000121390026129372/0001213900-26-129372-index.htm) |
| **SKYD** Skydance Corp | Cardinale Gerald J. | Director | $4.2M | 597,887 | $6.96 | [Form 4](https://www.sec.gov/Archives/edgar/data/1447258/000089534526000521/0000895345-26-000521-index.htm) |
| **GF** NEW GERMANY FUND INC | Saba Capital Management, L.P. | 10% Owner | $3.8M | 384,912 | $9.81 | [Form 4](https://www.sec.gov/Archives/edgar/data/858706/000151028126000539/0001510281-26-000539-index.htm) |
| **SYM** Symbotic Inc. | PAGLIUCA STEPHEN G | Director | $3.2M | 100,000 | $31.96 | [Form 4](https://www.sec.gov/Archives/edgar/data/1240386/000162828026079062/0001628280-26-079062-index.htm) |
| **LENZ** LENZ Therapeutics, Inc. | Leonard Braden Michael | 10% Owner | $2.5M | 975,424 | $2.58 | [Form 4](https://www.sec.gov/Archives/edgar/data/1815776/000137360426000091/0001373604-26-000091-index.htm) |
| **LOGC** ContextLogic Holdings Inc. | LEVY PAUL S | Director | $2.0M | 138,227 | $14.65 | [Form 4](https://www.sec.gov/Archives/edgar/data/2064307/000119312526496069/0001193125-26-496069-index.htm) |
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $1.7M | 13,400 | $126.01 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000054/0001666120-26-000054-index.htm) |
| **NMM** Navios Maritime Partners L.P. | Frangou Angeliki | See Remarks, Director, 10% Owner | $1.5M | 17,082 | $86.72 | [Form 4](https://www.sec.gov/Archives/edgar/data/1310495/000119312526496528/0001193125-26-496528-index.htm) |
| **QSI** Quantum-Si Inc | Kummeth Charles R. | Director | $981.5K | 1,000,000 | $0.98 | [Form 4](https://www.sec.gov/Archives/edgar/data/1534980/000119312526495264/0001193125-26-495264-index.htm) |
| **ECX** ECARX Holdings Inc. | Shen Ziyu | Chief Executive Officer, Director | $948.6K | 1,019,300 | $0.93 | [Form 4](https://www.sec.gov/Archives/edgar/data/1861974/000110465926136732/0001104659-26-136732-index.htm) |

## Biggest insider sales · filed 2026-12-14

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **CHWY** Chewy, Inc. | Argos Holdings GP LLC, Argos Holdings L.P., CIE Management IX Ltd, BC Partners Holdings Ltd, Citrus Intermediate Holdings L.P. | 10% Owner | $400.0M | 16,666,667 | $24.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/1778154/000119312526496425/0001193125-26-496425-index.htm) |
| **ADPT** Adaptive Biotechnologies Corp | ROBINS CHAD M | CEO and Chairman, Director | $14.8M | 497,530 | $29.83 | [Form 4](https://www.sec.gov/Archives/edgar/data/1478320/000178064926000020/0001780649-26-000020-index.htm) |
| **TALO** TALOS ENERGY INC. | Control Empresarial de Capitales S.A. de C.V. | 10% Owner | $12.0M | 800,000 | $15.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/1273693/000114036126048025/0001140361-26-048025-index.htm) |
| **P** Everpure, Inc. | Colgrove John | Chief Visionary Officer, Director | $11.0M | 100,000 | $110.37 | [Form 4](https://www.sec.gov/Archives/edgar/data/1651902/000147443226000115/0001474432-26-000115-index.htm) |
| **HPE** Hewlett Packard Enterprise Co | RUSSO FIDELMA | EVP, Pres,GM, Hybrid Cloud CTO | $9.1M | 212,174 | $42.67 | [Form 4](https://www.sec.gov/Archives/edgar/data/1645590/000170011826000015/0001700118-26-000015-index.htm) |

Full list: [`data/insider/2026/12/2026-12-14.md`](data/insider/2026/12/2026-12-14.md)

## Latest weekly recap

[2026-W46](data/weekly/2026-W46.md)

## How it works

- [`scripts/update.py`](scripts/update.py) (Python stdlib only) runs every weekday via [`.github/workflows/daily.yml`](.github/workflows/daily.yml).
- **Insider trades:** reads SEC EDGAR's daily index, parses every Form 4, and keeps open-market purchases (code `P`) and sales (code `S`).
- **Market:** closing prices for major index ETFs, the 11 S&P sector ETFs, and 40 large-cap stocks.
- **Weekly recap:** every Monday, covering the week just ended, including cluster buys (multiple insiders buying the same company).
- Raw JSON lives in [`data/`](data) for anyone who wants to analyze it.

_Informational only, not investment advice. Data: SEC EDGAR (Form 4) and Yahoo Finance; may contain errors or delays._
