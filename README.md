<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_English-current-1F6FEB?style=for-the-badge" alt="English (current)"/>
  <a href="README.pt-BR.md">
    <img src="https://img.shields.io/badge/Português-clique_para_ler_→-2EA043?style=for-the-badge" alt="Ler em português"/>
  </a>
</p>

---

# Profits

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

```mermaid
mindmap
  root((Profits))
    Overview
      Net worth and total invested
      Appreciation and dividends
      Current × target allocation
      Monthly evolution
    Monthly
      Closings
      Contribution and return
      Total dividends
    Asset classes
      Fixed income
      REITs FIIs
      Stocks
      Crypto
      ETFs in dollars
    Entries
      Purchases and contributions
      Transfers in reais and dollars
      Income and dividends
    Quotes
      Commercial dollar
      Bitcoin
      Every 30 seconds
    Data
      Local SQLite
      Spreadsheet import
      Source values preserved
```

### 🎯 Goals

| | Goal |
|---|---|
| 💼 | Bring all investments together in a single window, by asset class. |
| 🎯 | Compare the current allocation with the target and see where to invest next. |
| 📈 | Track the monthly evolution of net worth, returns and dividends. |
| 💱 | Handle dollar-denominated assets without losing the consolidated view in reais. |
| 📉 | Move away from a formula-heavy spreadsheet without losing its history. |

## 📊 In numbers

| | Number | What it means |
|---|---|---|
| 🐍 | **~1,100 lines** of Python in **2 files** | Interface (`app.py`) separated from calculations and database (`carteira.py`). |
| 🗂️ | **7 tabs** | Overview, Monthly and one per class: fixed income, REITs, stocks, crypto and ETFs. |
| 🗄️ | **9 tables** in SQLite | Purchases, contributions, dividends, quotes, parameters, closings (overall and per class), targets and source data. |
| 📊 | **4 chart types** | Donut, line, bar and bar with values on hover (Qt Charts). |
| ⏱️ | **30 seconds** | Interval for the automatic dollar and Bitcoin lookup. |
| 📸 | **6 screens** documented | All with fictitious data. |

## 📸 Screens

The balances, sample assets, entries and quotes in the screenshots are fictitious.

<p align="center">
  <img src="docs/imagens/geral.png" alt="Profits overview dashboard" width="90%"/><br/>
  <i>Overview · Consolidated view: net worth, current × target allocation and targets per class</i>
</p>

<p align="center">
  <img src="docs/imagens/mensal.png" alt="Monthly closings and charts" width="90%"/><br/>
  <i>Monthly · Closings and four evolution charts</i>
</p>

| REITs · Current and target allocation | REITs · Contribution and return |
|---|---|
| ![REIT targets and positions](docs/imagens/fiis.png) | ![Monthly REIT charts](docs/imagens/fiis-historico.png) |
| *Asset cards with average price and return* | *Bars for each month's return and contribution* |

| ETFs · Dollar panel | Crypto · Bitcoin panel |
|---|---|
| ![Dollar quote in the ETFs tab](docs/imagens/etfs.png) | ![Bitcoin quote in the Crypto tab](docs/imagens/cripto.png) |
| *Commercial dollar fetched automatically, with the source time* | *Bitcoin in reais, updated every 30 seconds* |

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

## 🧠 How the calculations work

Each class's net worth is calculated in real time from the entries; the monthly closing only saves the month's
snapshot when all the information is complete.

```mermaid
flowchart LR
    C["🛒 Purchases<br/>quantity × price"] --> P["📦 Position per asset"]
    Q["💲 Entered quote"] --> P
    P --> V["💼 Class net worth"]
    RF["🏦 Fixed income balance<br/>(entered)"] --> V
    R["💱 Dollar transfers<br/>− dollar purchases"] -->|"× exchange rate"| V
    V --> G["📊 Overview<br/>net worth, appreciation, allocation"]
    A["➕ Contributions"] --> G
    D["💰 Dividends"] --> G
    classDef ambar fill:#f4c884,stroke:#9c651d,color:#422908
    classDef lavanda fill:#ddd5fc,stroke:#7970ad,color:#322958
    classDef jade fill:#bfe8d8,stroke:#4d8e7a,color:#1d4439
    class G ambar
    class C,P,Q,A,D lavanda
    class RF,R,V jade
```

```mermaid
flowchart TD
    F(["Close current month"]) --> M{"Month after the<br/>last closing?"}
    M -- no --> X1["⚠️ Choose a later month"]
    M -- yes --> L{"Any entry<br/>after the month?"}
    L -- yes --> X2["⚠️ Later entries"]
    L -- no --> P{"Balance, exchange rate and<br/>quotes complete?"}
    P -- no --> X3["⚠️ Fill in the pending items"]
    P -- yes --> S["✅ Saves the month's totals<br/>overall and per class"]
    classDef ok fill:#bfe8d8,stroke:#4d8e7a,color:#1d4439
    classDef aviso fill:#f4c884,stroke:#9c651d,color:#422908
    class S ok
    class X1,X2,X3 aviso
```

> [!NOTE]
> While a quote or the fixed income balance is missing, the Overview flags which classes are pending and the
> allocation uses only the classes with a known balance.

## 🧩 Architecture

```mermaid
flowchart TB
    Profits(["Profits"])
    Profits --- Geral(["Overview · Net worth and targets"])
    Profits --- Mensal(["Monthly · Closings and evolution"])
    Profits --- Classes(["Portfolio · Fixed income, REITs, stocks, crypto and ETFs"])
    Profits --- Mercado(["Quotes · Dollar and Bitcoin"])
    Classes --- Operacoes(["Purchases, contributions, transfers and dividends"])
    Classes --- Dados(["SQLite · Local portfolio"])
    Mensal --- Dados
    Planilha(["Spreadsheet · Import through the source code"]) -.-> Dados
    classDef ambar fill:#f4c884,stroke:#9c651d,color:#422908
    classDef azul fill:#bee4f5,stroke:#4885a2,color:#163b51
    classDef lavanda fill:#ddd5fc,stroke:#7970ad,color:#322958
    classDef jade fill:#bfe8d8,stroke:#4d8e7a,color:#1d4439
    classDef coral fill:#f6cdc5,stroke:#ac6863,color:#592c29
    class Profits,Geral ambar
    class Mensal,Planilha azul
    class Classes,Operacoes lavanda
    class Mercado jade
    class Dados coral
```

<details>
<summary><b>🧱 Layers</b></summary>

```mermaid
flowchart LR
    UI["🖥️ Interface<br/>app.py<br/>tabs, cards, forms, charts"] --> REG["⚙️ Portfolio<br/>carteira.py<br/>positions, totals, closing, import"]
    REG --> DB[("🗄️ SQLite<br/>on the user's computer")]
    UI -. "every 30 s" .-> API["🌐 AwesomeAPI<br/>USD/BRL and BTC/BRL"]
    XLS["📊 Original spreadsheet<br/>(read only)"] -.-> REG
```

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

```mermaid
erDiagram
    COMPRAS {
        text classe
        text dia
        text ativo
        real quantidade
        real preco
        real custo
        real cotacao_registrada
    }
    COTACOES {
        text classe PK
        text ativo PK
        real preco
    }
    APORTES {
        text classe
        text dia
        real reais
        real dolares
    }
    PROVENTOS {
        text classe
        text dia
        text ativo
        real valor
    }
    PARAMETROS {
        text nome PK
        real valor
    }
    MENSAL {
        text mes PK
        real aporte_total
        real patrimonio
        real ganho_mes
        real provento_total
    }
    MENSAL_CLASSE {
        text classe PK
        text mes PK
        real patrimonio
        real ganho_total
    }
    ORIGEM_PLANILHA {
        text aba PK
        text celula PK
        text valor
    }
    COMPRAS }o--|| COTACOES : "class + asset"
    PROVENTOS }o--o| COTACOES : "class + asset"
    MENSAL ||--o{ MENSAL_CLASSE : "month"
```

Table and column names are in Portuguese: `COMPRAS` (purchases), `COTACOES` (quotes), `APORTES` (contributions),
`PROVENTOS` (dividends), `PARAMETROS` (parameters), `MENSAL` (monthly closing) and `ORIGEM_PLANILHA` (spreadsheet
source). Targets, the exchange rate and the fixed income balance are stored in `PARAMETROS` (name → value).

</details>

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
