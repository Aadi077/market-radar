# 📊 Market Radar

An automatically updated record of **insider trading** (SEC Form 4 open-market buys and sales) and **US market performance**, updated every weekday with a recap each Monday. Collected by GitHub Actions.

**Last updated:** 2026-12-03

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

## Biggest insider buys · filed 2026-12-02

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| John Hancock GA Senior Loan Trust | Manufacturers Life Reinsurance Ltd | 10% Owner | $38.0M | 2,343,602 | $16.21 | [Form 4](https://www.sec.gov/Archives/edgar/data/1742951/000176549626000022/0001765496-26-000022-index.htm) |
| John Hancock GA Senior Loan Trust | Manufacturers Life Insurance Co (Bermuda Branch) | 10% Owner | $22.0M | 1,356,822 | $16.21 | [Form 4](https://www.sec.gov/Archives/edgar/data/1742951/000183368326000022/0001833683-26-000022-index.htm) |
| John Hancock GA Mortgage Trust | Manulife (International) Ltd | 10% Owner | $10.0M | 556,945 | $17.95 | [Form 4](https://www.sec.gov/Archives/edgar/data/1742952/000176551826000008/0001765518-26-000008-index.htm) |
| **LAKEX** Clearlake Private Markets Fund | Clearlake Capital RIC Management, LLC | 10% Owner | $9.9M | 990,000 | $10.00 | [Form 4](https://www.sec.gov/Archives/edgar/data/2129582/000119312526485500/0001193125-26-485500-index.htm) |
| **LRN** Stride, Inc. | Haggart Dylan G., Fivespan Partners, LP, Fivespan Partners GP, LLC | Director | $9.7M | 124,911 | $77.72 | [Form 4](https://www.sec.gov/Archives/edgar/data/2162829/000121390026126134/0001213900-26-126134-index.htm) |
| **DXYZ** Destiny Tech100 Inc. | Saba Capital Management, L.P. | 10% Owner | $4.4M | 169,460 | $25.90 | [Form 4](https://www.sec.gov/Archives/edgar/data/1843974/000151028126000498/0001510281-26-000498-index.htm) |
| John Hancock GA Mortgage Trust | Manufacturers Life Reinsurance Ltd | 10% Owner | $2.0M | 111,389 | $17.95 | [Form 4](https://www.sec.gov/Archives/edgar/data/1742952/000176549626000023/0001765496-26-000023-index.htm) |
| John Hancock GA Mortgage Trust | Manulife (Singapore) Pte. Ltd. | 10% Owner | $2.0M | 111,389 | $17.95 | [Form 4](https://www.sec.gov/Archives/edgar/data/1742952/000183747826000020/0001837478-26-000020-index.htm) |
| **TEAM** Atlassian Corp | Cannon-Brookes Michael | CEO, Co-Founder, Director, 10% Owner | $1.9M | 13,400 | $144.27 | [Form 4](https://www.sec.gov/Archives/edgar/data/1650372/000166612026000046/0001666120-26-000046-index.htm) |
| **LAB** STANDARD BIOTOOLS INC. | Casdin Partners Master Fund, L.P., Casdin Eli, Casdin Capital, LLC, Casdin Partners GP, LLC, Casdin Private Growth Equity Fund II, L.P., Casdin Private Growth Equity Fund II GP, LLC, Casdin Private Growth Equity Fund, L.P., CASDIN PRIVATE GROWTH EQUITY FUND GP, LLC | Director, 10% Owner | $1.3M | 60,000 | $22.13 | [Form 4](https://www.sec.gov/Archives/edgar/data/1864554/000091957426008336/0000919574-26-008336-index.htm) |

## Biggest insider sales · filed 2026-12-02

| Company | Insider | Role | Value | Shares | Avg price | Filing |
|---|---|---|---:|---:|---:|---|
| **KNTK** Kinetik Holdings Inc. | ISQ Global Fund II GP LLC, I Squared Capital, LLC, ISQ Holdings, LLC, Wahba Sadek, Bhandari Gautam | 10% Owner | $130.3M | 2,251,072 | $57.86 | [Form 4](https://www.sec.gov/Archives/edgar/data/2020876/000090514826005207/0000905148-26-005207-index.htm) |
| **PANW** Palo Alto Networks Inc | GOETZ JAMES J | Director | $38.2M | 95,000 | $402.38 | [Form 4](https://www.sec.gov/Archives/edgar/data/1219231/000121923126000010/0001219231-26-000010-index.htm) |
| **GILD** GILEAD SCIENCES, INC. | Dickinson Andrew D | Chief Financial Officer | $32.9M | 188,582 | $174.59 | [Form 4](https://www.sec.gov/Archives/edgar/data/1310204/000131020426000035/0001310204-26-000035-index.htm) |
| **MSI** Motorola Solutions, Inc. | BROWN GREGORY Q | Chairman and CEO, Director | $21.7M | 40,000 | $543.31 | [Form 4](https://www.sec.gov/Archives/edgar/data/1201232/000120123226000031/0001201232-26-000031-index.htm) |
| **WDAY** Workday, Inc. | DUFFIELD DAVID A | 10% Owner | $18.2M | 105,575 | $171.93 | [Form 4](https://www.sec.gov/Archives/edgar/data/938071/000093807126000069/0000938071-26-000069-index.htm) |

Full list: [`data/insider/2026/12/2026-12-02.md`](data/insider/2026/12/2026-12-02.md)

## Latest weekly recap

[2026-W46](data/weekly/2026-W46.md)

## How it works

- [`scripts/update.py`](scripts/update.py) (Python stdlib only) runs every weekday via [`.github/workflows/daily.yml`](.github/workflows/daily.yml).
- **Insider trades:** reads SEC EDGAR's daily index, parses every Form 4, and keeps open-market purchases (code `P`) and sales (code `S`).
- **Market:** closing prices for major index ETFs, the 11 S&P sector ETFs, and 40 large-cap stocks.
- **Weekly recap:** every Monday, covering the week just ended, including cluster buys (multiple insiders buying the same company).
- Raw JSON lives in [`data/`](data) for anyone who wants to analyze it.

_Informational only, not investment advice. Data: SEC EDGAR (Form 4) and Yahoo Finance; may contain errors or delays._
