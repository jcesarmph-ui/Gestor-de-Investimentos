<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_English-current-1F6FEB?style=for-the-badge" alt="English (current)"/>
  <a href="README.pt-BR.md">
    <img src="https://img.shields.io/badge/Português-clique_para_ler_→-2EA043?style=for-the-badge" alt="Ler em português"/>
  </a>
</p>

---

<img width="100%" src="docs/img/pf_en_hero.svg" alt="Profits"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&lines=Your+whole+portfolio+in+one+window%3BCurrent+%C3%97+target+allocation%3BAutomatic+monthly+close%3BLive+dollar+and+Bitcoin+quotes" alt=""/>
</p>


<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="PySide6"/>
  <img src="https://img.shields.io/badge/Qt_Charts-41CD52?style=for-the-badge&logo=qt&logoColor=white" alt="Qt Charts"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/openpyxl-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="openpyxl"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/PyInstaller-.exe-4B8BBE?style=for-the-badge&logo=python&logoColor=white" alt="PyInstaller"/>
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge" alt="Windows"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  <img src="https://img.shields.io/badge/Codex-000000?style=for-the-badge&logo=openai&logoColor=white" alt="Codex"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/area-personal_finance-E2AD67?style=flat-square" alt="Area"/>
  <img src="https://img.shields.io/badge/type-desktop_application-orange?style=flat-square" alt="Type"/>
  <img src="https://img.shields.io/badge/quotes-AwesomeAPI-83B9AA?style=flat-square" alt="Quotes"/>
  <img src="https://img.shields.io/badge/app_language-Portuguese-green?style=flat-square" alt="App language"/>
  <img src="https://img.shields.io/badge/status-in_development-E2AD67?style=flat-square" alt="In development"/>
</p>

<p align="center">
  Desktop portfolio management application with a net worth dashboard, monthly evolution and records of purchases
  and dividends: fixed income, REITs (FIIs), stocks, crypto and ETFs in a single window, with current × target
  allocation, monthly closing, and real-time dollar and Bitcoin quotes.
</p>

<p align="center">
  <a href="#-overview">Overview</a> •
  <a href="#-in-numbers">In numbers</a> •
  <a href="#-screens">Screens</a> •
  <a href="#-features">Features</a> •
  <a href="#-how-the-calculations-work">How it works</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#️-data-model">Data model</a> •
  <a href="#️-how-it-was-built">Development</a> •
  <a href="#-repository-structure">Structure</a>
</p>

---

<img width="100%" src="docs/img/pf_en_sec_1.svg" alt=""/>

## 📌 Overview

**Profits** turns a spreadsheet-based investment management workflow into a desktop application. The portfolio
brings together fixed income, REITs (FIIs, Brazilian real estate investment funds), stocks, crypto and ETFs in
their own tabs, with a consolidated view of allocation and monthly growth.

> [!NOTE]
> The application interface is in Portuguese and built around the Brazilian market (amounts in reais, FIIs and
> ETFs bought in dollars). Labels from the interface appear in bold below, translated.

| ❌ Problem | 💡 Solution | ✅ Result |
|---|---|---|
| A new asset requires adjusting formulas and charts. | **+ New asset** registers the ticker and saves the first contribution in a single form. | The card appears in the tab and the position counts toward net worth and allocation. |
| Net worth and its evolution are spread across tabs. | Current and target portfolio donuts side by side, with editable targets. | The comparison uses the same colors in both donuts. |
| Contributions and dividends are scattered across tables. | Asset cards, history per ticker and a dividends window with filters. | Quantity, quote, amount invested and return stay together. |
| ETFs involve contributions and purchases in different currencies. | Separate records for transfers in reais and purchases in dollars. | The dollar balance enters the consolidated valuation in reais. |
| Dollar and Bitcoin quotes looked up by hand on another site. | Automatic lookup every **30 seconds** (AwesomeAPI). | Value and source time always visible in the ETFs and Crypto tabs. |
| Monthly closing copied by hand, prone to errors. | **Close current month** saves the totals with checks before saving. | Nothing is closed with a pending quote, out of order or with a later entry. |

<p align="center">
  <img src="docs/img/mm_README_1.svg" alt="Diagram 1"/>
</p>

### 🎯 Goals

| | Goal |
|---|---|
| 💼 | Bring all investments together in a single window, by asset class. |
| 🎯 | Compare the current allocation with the target and see where to invest next. |
| 📈 | Track the monthly evolution of net worth, returns and dividends. |
| 💱 | Handle dollar-denominated assets without losing the consolidated view in reais. |
| 📉 | Move away from a formula-heavy spreadsheet without losing its history. |

<img width="100%" src="docs/img/pf_en_sec_2.svg" alt=""/>

## 📊 In numbers

<table>
<tr><td width="33%"><img src="docs/img/pf_en_card_1.svg" alt="~1,100 lines"/></td><td width="33%"><img src="docs/img/pf_en_card_2.svg" alt="7 tabs"/></td><td width="33%"><img src="docs/img/pf_en_card_3.svg" alt="9 tables"/></td></tr>
<tr><td width="33%"><img src="docs/img/pf_en_card_4.svg" alt="4 chart types"/></td><td width="33%"><img src="docs/img/pf_en_card_5.svg" alt="30 seconds"/></td><td width="33%"><img src="docs/img/pf_en_card_6.svg" alt="6 screens"/></td></tr>
</table>

<details>
<summary><b>📋 See all numbers with explanations</b></summary>

| | Number | What it means |
|---|---|---|
| 🐍 | **~1,100 lines** of Python in **2 files** | Interface (`app.py`) separated from calculations and database (`carteira.py`). |
| 🗂️ | **7 tabs** | Overview, Monthly and one per class: fixed income, REITs, stocks, crypto and ETFs. |
| 🗄️ | **9 tables** in SQLite | Purchases, contributions, dividends, quotes, parameters, closings (overall and per class), targets and source data. |
| 📊 | **4 chart types** | Donut, line, bar and bar with values on hover (Qt Charts). |
| ⏱️ | **30 seconds** | Interval for the automatic dollar and Bitcoin lookup. |
| 📸 | **6 screens** documented | All with fictitious data. |

</details>

<img width="100%" src="docs/img/pf_en_sec_3.svg" alt=""/>

## 📸 Screens

The balances, sample assets, entries and quotes in the screenshots are fictitious.

<p align="center">
  <img width="100%" src="docs/img/pf_en_tela_1.svg" alt="Profits overview dashboard"/><br/>
  <img width="100%" src="docs/imagens/geral.png" alt="Profits overview dashboard"/><br/>
  <sub><i>Overview · Consolidated view: net worth, current × target allocation and targets per class</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/pf_en_tela_2.svg" alt="Monthly closings and charts"/><br/>
  <img width="100%" src="docs/imagens/mensal.png" alt="Monthly closings and charts"/><br/>
  <sub><i>Monthly · Closings and four evolution charts</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/pf_en_tela_3.svg" alt="REIT targets and positions"/><br/>
  <img width="100%" src="docs/imagens/fiis.png" alt="REIT targets and positions"/><br/>
  <sub><i>Asset cards with average price and return</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/pf_en_tela_4.svg" alt="Monthly REIT charts"/><br/>
  <img width="100%" src="docs/imagens/fiis-historico.png" alt="Monthly REIT charts"/><br/>
  <sub><i>Bars for each month's return and contribution</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/pf_en_tela_5.svg" alt="Dollar quote in the ETFs tab"/><br/>
  <img width="100%" src="docs/imagens/etfs.png" alt="Dollar quote in the ETFs tab"/><br/>
  <sub><i>Commercial dollar fetched automatically, with the source time</i></sub>
</p>

<details>
<summary><b>🖼️ 1 more screens in large size</b></summary>

<p align="center">
  <img width="100%" src="docs/img/pf_en_tela_6.svg" alt="Bitcoin quote in the Crypto tab"/><br/>
  <img width="100%" src="docs/imagens/cripto.png" alt="Bitcoin quote in the Crypto tab"/><br/>
  <sub><i>Bitcoin in reais, updated every 30 seconds</i></sub>
</p>

</details>

  

| REITs · Current and target allocation | REITs · Contribution and return |

| ETFs · Dollar panel | Crypto · Bitcoin panel |

<img width="100%" src="docs/img/pf_en_sec_4.svg" alt=""/>

## ✨ Features

- **Overview** shows net worth, total invested, appreciation and dividends. The slices show the percentage and the value on hover.
- **Monthly** brings together the closings table and four line charts for monthly contribution, monthly return, total return and total dividends.
- **REITs, stocks and ETFs** compare the current and target allocation in side-by-side donuts, with editable targets per asset. The dividends window shows totals, a monthly chart and payments by date.
- **Investment tabs** show the contribution and return charts at the bottom of the page. Negative returns have their own color and values appear on hover. In ETFs, the contributions series shows the transfers in reais.
- **REITs, stocks and ETFs** have current quotes fetched every 5 minutes from [Yahoo Finance](https://finance.yahoo.com), with no account or key. [brapi](https://brapi.dev) and [Finnhub](https://finnhub.io) serve as fallbacks if keys are present in `dados/chaves.json`. ETF values also appear in reais, using the current dollar rate.
- **ETFs and Crypto** automatically fetch the commercial dollar and Bitcoin in reais every 30 seconds. The panels show the source time. The quotes used to value the portfolio are entered in the interface. [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas)
- **Each class tab** shows, next to the contribution, net worth and dividends, the class **return**: net worth minus contributions, adding up all assets. A highlight in the class color shows the **return with dividends**: the return plus the dividends received.
- **Cards** show the position data. Use **+** to add a contribution and **…** to see the history.
- **ETFs** open with the cards in dollars. The **View in R$** button converts the card values at the current exchange rate (USD/BRL) and switches back to **View in US$**.
- **Fixed income** records contributions and uses the balance entered by the user to value the holdings.
- **Indigo and Amber theme** uses amber in the Overview, glacial blue in fixed income, lavender in REITs, coral in stocks, jade in crypto and mauve in ETFs.

<details>
<summary><b>🔎 More details on each part</b></summary>

| Part | What it does |
|---|---|
| 🃏 **Asset card** | Current value highlighted, quantity, average price, current price, total invested and total return. |
| 📜 **Full information** | Contribution history of the asset: date, amount, units, price paid and the quote entered at each contribution. |
| 💰 **Dividends window** | Filter by asset and by period (last 12 months or the full history), total received, last payment, monthly average, chart by month and list of payments. |
| 🎯 **Targets** | Target percentage per class (in the Overview) and per asset (REITs, stocks and ETFs); the total must add up to 100%. |
| 💱 **Transfers** | In ETFs, each transfer stores the amount paid in reais and the dollars received after fees. |
| 📥 **Source data** | Window with the values preserved from the original spreadsheet, tab by tab and cell by cell. |
| 🛡️ **Checks** | Duplicate assets, zero values, targets that do not add up to 100% and invalid exchange rates are rejected with a clear message. |

</details>

<img width="100%" src="docs/img/pf_en_sec_5.svg" alt=""/>

## 🧠 How the calculations work

Each class's net worth is calculated in real time from the entries; the monthly closing only saves the month's
snapshot when all the information is complete.

<p align="center">
  <img src="docs/img/mm_README_2.svg" alt="Diagram 2"/>
</p>

<p align="center">
  <img src="docs/img/mm_README_3.svg" alt="Diagram 3"/>
</p>

> [!NOTE]
> While a quote or the fixed income balance is missing, the Overview flags which classes are pending and the
> allocation uses only the classes with a known balance.

<img width="100%" src="docs/img/pf_en_sec_6.svg" alt=""/>

## 🧩 Architecture

<p align="center">
  <img src="docs/img/mm_README_4.svg" alt="Diagram 4"/>
</p>

<details>
<summary><b>🧱 Layers</b></summary>

<p align="center">
  <img src="docs/img/mm_README_5.svg" alt="Diagram 5"/>
</p>

The spreadsheet and the database stay only on the user's computer and never go into the repository.

</details>

| Technology | Use in the project |
|---|---|
| Python | Portfolio operations, calculations and import. |
| PySide6 and Qt Charts | Desktop interface, forms, tables and charts. |
| SQLite | Local storage of entries and closings. |
| openpyxl | Reading the spreadsheet during the initial import. |
| Qt Network + AwesomeAPI | Fetching the commercial dollar and Bitcoin in reais without freezing the window. |
| Yahoo Finance (`mercado.py`) | Quotes for REITs, stocks and ETFs, with no account or key. |
| PyInstaller | Windows version with the coin icon, opening maximized. |
| Git and GitHub | Project history and pull requests. |
| Codex (OpenAI) | AI used as a development tool, with the rules defined manually. |

<img width="100%" src="docs/img/pf_en_sec_7.svg" alt=""/>

## 🗃️ Data model

| Record | Information stored |
|---|---|
| Purchases | Class, date, asset, quantity, unit price and amount paid. |
| Contributions and transfers | Class, date, amount in reais and dollars received, when applicable. |
| Dividends | Class, date, asset and amount received. |
| Quotes and parameters | Last price entered per asset, exchange rate and fixed income balance. |
| Closings | Monthly totals of contributions, net worth, return and dividends. |
| Targets | Target percentage per class and per asset in REITs, stocks and ETFs. |
| Source data | Values from the local spreadsheet, identified by tab and cell. |

<details>
<summary><b>🗄️ Table diagram</b></summary>

<p align="center">
  <img src="docs/img/mm_README_6.svg" alt="Diagram 6"/>
</p>

Table and column names are in Portuguese: `COMPRAS` (purchases), `COTACOES` (quotes), `APORTES` (contributions),
`PROVENTOS` (dividends), `PARAMETROS` (parameters), `MENSAL` (monthly closing) and `ORIGEM_PLANILHA` (spreadsheet
source). Targets, the exchange rate and the fixed income balance are stored in `PARAMETROS` (name → value).

</details>

<img width="100%" src="docs/img/pf_en_sec_8.svg" alt=""/>

## 🛠️ How it was built

| Practice | How it was applied |
|---|---|
| 🔀 **Pull requests** | The first version was built on its own branch and merged through a pull request. |
| 🧱 **Separated layers** | Calculations and database in `carteira.py`, independent of the screen; the interface only displays and collects data. |
| 🔒 **Protected data** | Spreadsheet, database and executable stay out of Git; the screenshots use a fictitious portfolio. |
| 📥 **Faithful migration** | The original spreadsheet is only read, and cells without their own field are kept for reference. |
| 🤖 **AI as a tool** | Developed with Codex (OpenAI): the rules are defined manually and each step is reviewed and approved. |

### 🗺️ Roadmap

- [x] Overview dashboard and tabs per asset class.
- [x] Records of purchases, contributions, transfers and dividends.
- [x] Initial import and monthly closing.
- [x] Automatic dollar and Bitcoin lookup in reais.
- [x] Windows executable with the coin icon, opening maximized.

<details>
<summary><b>📅 Project history</b></summary>

| Stage | What changed |
|---|---|
| 🌱 First version | Desktop portfolio management application, with tabs per class and a local database (PR #1). |
| 🌍 Regional settings | Numbers and dates in Brazilian format from startup. |
| 🎨 Redesigned dashboard | Current × target allocation donuts, asset cards and dividends window. |
| 💱 Quotes and Windows | Automatic dollar and Bitcoin quotes and a Windows version. |
| 📖 Portfolio | Complete README with screens, architecture and data model. |

</details>

<img width="100%" src="docs/img/pf_en_sec_9.svg" alt=""/>

## 📁 Repository structure

```text
Profits/
├── app.py              # window, tabs, forms, tables and charts
├── carteira.py         # database, import and portfolio calculations
├── requirements.txt    # dependencies
├── assets/moeda.png    # coin icon
├── docs/imagens/       # screens with fictitious data
├── README.md           # this page (English)
└── README.pt-BR.md     # this page (Portuguese)
```

<details>
<summary>Repository structure</summary>

| File | Responsibility |
|---|---|
| `app.py` | Window, forms, tables and charts. |
| `carteira.py` | Storage, import and portfolio calculations. |
| `requirements.txt` | Application dependencies. |
| `assets/moeda.png` | Coin icon with a transparent background. |
| `docs/imagens/` | Interface screenshots with fictitious data. |

The spreadsheet and the portfolio database stay on the user's computer and are ignored by Git.

</details>

<img width="100%" src="docs/img/pf_en_sec_10.svg" alt=""/>

## 🏅 Skills demonstrated

| | Skill |
|---|---|
| 🐍 | Desktop application development in Python with PySide6. |
| 📊 | Financial data visualization with Qt Charts (interactive donut, line and bar charts). |
| 🌐 | Consuming a public API without freezing the interface (asynchronous requests). |
| 🗃️ | Data modeling and persistence in SQLite. |
| 📥 | Data migration from a legacy spreadsheet, preserving the source. |
| 💱 | Business rules with multiple currencies and consolidation in reais. |
| 🎨 | Custom visual identity, with one color per asset class. |
| 🤖 | Use of AI (Codex) as a development tool, with the rules under manual control. |

---

<p align="center">
  <b>Profits brings entries, positions and monthly closings together in a single interface.</b>
</p>

<p align="center">
  🌐 <a href="README.pt-BR.md">Ler esta página em português</a>
</p>

<p align="center">
  <img width="100%" src="docs/img/pf_rodape.svg" alt=""/>
</p>
