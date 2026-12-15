<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <a href="README.md">
    <img src="https://img.shields.io/badge/English-click_to_read_→-1F6FEB?style=for-the-badge" alt="Read in English"/>
  </a>
  <img src="https://img.shields.io/badge/✓_Português-atual-2EA043?style=for-the-badge" alt="Português (atual)"/>
</p>

---

<img width="100%" src="docs/img/pf_pt_hero.svg" alt="Profits"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&lines=Toda+a+carteira+numa+s%C3%B3+janela%3BAloca%C3%A7%C3%A3o+atual+%C3%97+desejada%3BFechamento+mensal+autom%C3%A1tico%3BCota%C3%A7%C3%A3o+do+d%C3%B3lar+e+do+Bitcoin+em+tempo+real" alt=""/>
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
  <img src="https://img.shields.io/badge/área-finanças_pessoais-E2AD67?style=flat-square" alt="Área"/>
  <img src="https://img.shields.io/badge/tipo-aplicação_desktop-orange?style=flat-square" alt="Tipo"/>
  <img src="https://img.shields.io/badge/cotações-AwesomeAPI-83B9AA?style=flat-square" alt="Cotações"/>
  <img src="https://img.shields.io/badge/idioma-pt--BR-green?style=flat-square" alt="Idioma"/>
  <img src="https://img.shields.io/badge/status-em_desenvolvimento-E2AD67?style=flat-square" alt="Em desenvolvimento"/>
</p>

<p align="center">
  Aplicativo desktop de gestão de carteira com painel de patrimônio, evolução mensal
  e registro de compras e proventos: renda fixa, FIIs, ações, cripto e ETFs numa só janela,
  com alocação atual × desejada, fechamento mensal e cotação do dólar e do Bitcoin em tempo real.
</p>

<p align="center">
  <a href="#-visão-geral">Visão geral</a> •
  <a href="#-em-números">Em números</a> •
  <a href="#-telas">Telas</a> •
  <a href="#-funcionalidades">Funcionalidades</a> •
  <a href="#-como-as-contas-são-feitas">Como funciona</a> •
  <a href="#-arquitetura">Arquitetura</a> •
  <a href="#️-modelo-de-dados">Modelo de dados</a> •
  <a href="#️-como-foi-desenvolvido">Desenvolvimento</a> •
  <a href="#-estrutura-do-repositório">Estrutura</a>
</p>

---

<img width="100%" src="docs/img/pf_pt_sec_1.svg" alt=""/>

## 📌 Visão geral

O **Profits** transforma um fluxo de gestão de investimentos baseado em planilha em um aplicativo desktop.
A carteira reúne renda fixa, FIIs, ações, cripto e ETFs em abas próprias, com uma visão consolidada
da alocação e do crescimento mensal.

| ❌ Problema | 💡 Solução | ✅ Resultado |
|---|---|---|
| Um ativo novo exige ajustar fórmulas e gráficos. | **+ Novo ativo** cadastra o código e salva o primeiro aporte num único formulário. | O cartão aparece na aba e a posição passa a compor o patrimônio e a alocação. |
| O patrimônio e a evolução ficam distribuídos entre abas. | Roscas de carteira atual e desejada lado a lado, com metas editáveis. | A comparação usa as mesmas cores em ambas as roscas. |
| Aportes e dividendos ficam espalhados em tabelas. | Cartões de ativos, histórico por código e janela de dividendos com filtros. | Quantidade, cotação, valor aportado e rendimento ficam juntos. |
| ETFs envolvem aportes e compras em moedas diferentes. | Registro separado das remessas em reais e das compras em dólares. | O saldo em dólares entra na avaliação consolidada em reais. |
| Cotação do dólar e do Bitcoin procurada à mão em outro site. | Consulta automática a cada **30 segundos** (AwesomeAPI). | Valor e horário da fonte sempre à vista nas abas ETFs e Cripto. |
| Fechamento do mês copiado à mão, sujeito a erro. | **Fechar mês atual** grava os totais com conferências antes de salvar. | Nada é fechado com cotação pendente, fora de ordem ou com lançamento posterior. |

<p align="center">
  <img src="docs/img/mm_README_pt-BR_1.svg" alt="Diagrama 1"/>
</p>

### 🎯 Objetivos

| | Objetivo |
|---|---|
| 💼 | Reunir todos os investimentos numa única janela, por classe de ativo. |
| 🎯 | Comparar a alocação atual com a desejada e enxergar onde aportar. |
| 📈 | Acompanhar a evolução mensal do patrimônio, do rendimento e dos dividendos. |
| 💱 | Tratar ativos em dólar sem perder a visão consolidada em reais. |
| 📉 | Sair da planilha cheia de fórmulas sem perder o histórico dela. |

<img width="100%" src="docs/img/pf_pt_sec_2.svg" alt=""/>

## 📊 Em números

<table>
<tr><td width="33%"><img src="docs/img/pf_pt_card_1.svg" alt="~1.100 linhas"/></td><td width="33%"><img src="docs/img/pf_pt_card_2.svg" alt="7 abas"/></td><td width="33%"><img src="docs/img/pf_pt_card_3.svg" alt="9 tabelas"/></td></tr>
<tr><td width="33%"><img src="docs/img/pf_pt_card_4.svg" alt="4 tipos de gráfico"/></td><td width="33%"><img src="docs/img/pf_pt_card_5.svg" alt="30 segundos"/></td><td width="33%"><img src="docs/img/pf_pt_card_6.svg" alt="6 telas"/></td></tr>
</table>

<details>
<summary><b>📋 Ver todos os números com explicação</b></summary>

| | Número | O que significa |
|---|---|---|
| 🐍 | **~1.100 linhas** de Python em **2 arquivos** | Interface (`app.py`) separada das contas e do banco (`carteira.py`). |
| 🗂️ | **7 abas** | Geral, Mensal e uma por classe: renda fixa, FIIs, ações, cripto e ETFs. |
| 🗄️ | **9 tabelas** no SQLite | Compras, aportes, proventos, cotações, parâmetros, fechamentos (geral e por classe), metas e dados de origem. |
| 📊 | **4 tipos de gráfico** | Rosca, linhas, barras e barras com valores ao passar o mouse (Qt Charts). |
| ⏱️ | **30 segundos** | Intervalo da consulta automática do dólar e do Bitcoin. |
| 📸 | **6 telas** documentadas | Todas com dados fictícios. |

</details>

<img width="100%" src="docs/img/pf_pt_sec_3.svg" alt=""/>

## 📸 Telas

Os saldos, ativos de exemplo, lançamentos e cotações das capturas são fictícios.

<p align="center">
  <img width="100%" src="docs/img/pf_pt_tela_1.svg" alt="Painel geral do Profits"/><br/>
  <img width="100%" src="docs/imagens/geral.png" alt="Painel geral do Profits"/><br/>
  <sub><i>Geral · Visão consolidada: patrimônio, alocação atual × desejada e metas por classe</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/pf_pt_tela_2.svg" alt="Fechamentos e gráficos mensais"/><br/>
  <img width="100%" src="docs/imagens/mensal.png" alt="Fechamentos e gráficos mensais"/><br/>
  <sub><i>Mensal · Fechamentos e quatro gráficos de evolução</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/pf_pt_tela_3.svg" alt="Metas e posições de FIIs"/><br/>
  <img width="100%" src="docs/imagens/fiis.png" alt="Metas e posições de FIIs"/><br/>
  <sub><i>Cartões dos ativos com preço médio e rendimento</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/pf_pt_tela_4.svg" alt="Gráficos mensais de FIIs"/><br/>
  <img width="100%" src="docs/imagens/fiis-historico.png" alt="Gráficos mensais de FIIs"/><br/>
  <sub><i>Barras do rendimento e do aporte de cada mês</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/pf_pt_tela_5.svg" alt="Cotação do dólar na aba ETFs"/><br/>
  <img width="100%" src="docs/imagens/etfs.png" alt="Cotação do dólar na aba ETFs"/><br/>
  <sub><i>Dólar comercial consultado sozinho, com o horário da fonte</i></sub>
</p>

<details>
<summary><b>🖼️ Mais 1 telas em tamanho grande</b></summary>

<p align="center">
  <img width="100%" src="docs/img/pf_pt_tela_6.svg" alt="Cotação do Bitcoin na aba Cripto"/><br/>
  <img width="100%" src="docs/imagens/cripto.png" alt="Cotação do Bitcoin na aba Cripto"/><br/>
  <sub><i>Bitcoin em reais, atualizado a cada 30 segundos</i></sub>
</p>

</details>

  

| FIIs · Alocação atual e desejada | FIIs · Aporte e rendimento |

| ETFs · Painel do dólar | Cripto · Painel do Bitcoin |

<img width="100%" src="docs/img/pf_pt_sec_4.svg" alt=""/>

## ✨ Funcionalidades

- **Geral** mostra patrimônio, aporte acumulado, valorização e proventos. As fatias exibem o percentual e o valor ao passar o mouse.
- **Mensal** reúne a tabela de fechamentos e quatro gráficos de linha para aporte mensal, rendimento do mês, rendimento total e dividendo total.
- **FIIs, ações e ETFs** comparam a alocação atual e a desejada em roscas lado a lado, com metas editáveis por ativo. A janela de dividendos mostra totais, gráfico mensal e pagamentos por data.
- **Abas de investimento** exibem os gráficos de aporte e rendimento no fim da página. Rendimentos negativos têm cor própria e os valores aparecem ao passar o mouse. Em ETFs, a série de aportes mostra as remessas em reais.
- **FIIs, ações e ETFs** têm cotação atual consultada a cada 5 minutos no [Yahoo Finance](https://finance.yahoo.com), sem conta nem chave. A [brapi](https://brapi.dev) e a [Finnhub](https://finnhub.io) ficam como reserva, se houver chaves em `dados/chaves.json`. Os valores dos ETFs aparecem também em reais, pelo dólar atual.
- **ETFs e Cripto** consultam automaticamente o dólar comercial e o Bitcoin em reais a cada 30 segundos. Os painéis mostram o horário da fonte. As cotações usadas para avaliar a carteira são informadas na interface. [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas)
- **Cada aba de classe** mostra, ao lado do aporte, do patrimônio e dos proventos, o **rendimento** da classe: patrimônio menos aporte, somando todos os ativos. Um destaque na cor da classe mostra o **rendimento com dividendos**: o rendimento somado aos proventos recebidos.
- **Cartões** mostram os dados da posição. Use **+** para acrescentar um aporte e **…** para consultar o histórico.
- **ETFs** abrem com os cartões em dólar. O botão **Ver em R$** converte os valores dos cartões pelo câmbio atual (USD/BRL) e volta para **Ver em US$**.
- **Renda fixa** registra aportes e usa o saldo informado pelo usuário para avaliar o patrimônio.
- **Tema Índigo e Âmbar** usa âmbar no Geral, azul glacial em renda fixa, lavanda em FIIs, coral em ações, jade em cripto e malva em ETFs.

<details>
<summary><b>🔎 Mais detalhes de cada parte</b></summary>

| Parte | O que faz |
|---|---|
| 🃏 **Cartão do ativo** | Patrimônio atual em destaque, quantidade, preço médio, preço atual, total aportado e rendimento total. |
| 📜 **Informações completas** | Histórico de aportes do ativo: data, valor, unidades, preço pago e a cotação informada em cada aporte. |
| 💰 **Janela de dividendos** | Filtro por ativo e por período (últimos 12 meses ou todo o histórico), total recebido, último pagamento, média mensal, gráfico por mês e lista de pagamentos. |
| 🎯 **Metas** | Percentual desejado por classe (no Geral) e por ativo (FIIs, ações e ETFs); a soma precisa dar 100 %. |
| 💱 **Remessas** | Em ETFs, cada remessa guarda o valor pago em reais e os dólares recebidos depois das taxas. |
| 📥 **Dados de origem** | Janela com os valores preservados da planilha original, aba por aba e célula por célula. |
| 🛡️ **Conferências** | Ativo repetido, valores zerados, metas que não somam 100 % e câmbio inválido são recusados com uma mensagem clara. |

</details>

<img width="100%" src="docs/img/pf_pt_sec_5.svg" alt=""/>

## 🧠 Como as contas são feitas

O patrimônio de cada classe é calculado em tempo real, a partir dos lançamentos; o fechamento mensal
só grava o retrato do mês quando todas as informações estão completas.

<p align="center">
  <img src="docs/img/mm_README_pt-BR_2.svg" alt="Diagrama 2"/>
</p>

<p align="center">
  <img src="docs/img/mm_README_pt-BR_3.svg" alt="Diagrama 3"/>
</p>

> [!NOTE]
> Enquanto falta alguma cotação ou o saldo da renda fixa, o Geral avisa quais classes estão
> pendentes e a alocação usa só as classes com saldo conhecido.

<img width="100%" src="docs/img/pf_pt_sec_6.svg" alt=""/>

## 🧩 Arquitetura

<p align="center">
  <img src="docs/img/mm_README_pt-BR_4.svg" alt="Diagrama 4"/>
</p>

<details>
<summary><b>🧱 Camadas</b></summary>

<p align="center">
  <img src="docs/img/mm_README_pt-BR_5.svg" alt="Diagrama 5"/>
</p>

A planilha e o banco ficam só no computador do usuário e nunca vão para o repositório.

</details>

| Tecnologia | Aplicação no projeto |
|---|---|
| Python | Operações da carteira, cálculos e importação. |
| PySide6 e Qt Charts | Interface desktop, formulários, tabelas e gráficos. |
| SQLite | Armazenamento local dos registros e fechamentos. |
| openpyxl | Leitura da planilha na importação inicial. |
| Qt Network + AwesomeAPI | Consulta do dólar comercial e do Bitcoin em reais, sem travar a janela. |
| Yahoo Finance (`mercado.py`) | Cotações de FIIs, ações e ETFs, sem conta nem chave. |
| PyInstaller | Versão para Windows com ícone da moeda e abertura maximizada. |
| Git e GitHub | Histórico do projeto e pull requests. |
| Codex (OpenAI) | IA usada como ferramenta de desenvolvimento, com as regras definidas manualmente. |

<img width="100%" src="docs/img/pf_pt_sec_7.svg" alt=""/>

## 🗃️ Modelo de dados

| Registro | Informações guardadas |
|---|---|
| Compras | Classe, data, ativo, quantidade, preço unitário e valor pago. |
| Aportes e remessas | Classe, data, montante em reais e dólares recebidos, quando aplicável. |
| Proventos | Classe, data, ativo e valor recebido. |
| Cotações e parâmetros | Último preço informado por ativo, câmbio e saldo de renda fixa. |
| Fechamentos | Totais mensais de aportes, patrimônio, rendimento e proventos. |
| Metas | Percentual desejado por classe e por ativo em FIIs, ações e ETFs. |
| Dados de origem | Valores da planilha local identificados por aba e célula. |

<details>
<summary><b>🗄️ Diagrama das tabelas</b></summary>

<p align="center">
  <img src="docs/img/mm_README_pt-BR_6.svg" alt="Diagrama 6"/>
</p>

As metas, o câmbio e o saldo da renda fixa ficam em `PARAMETROS` (nome → valor).

</details>

<img width="100%" src="docs/img/pf_pt_sec_8.svg" alt=""/>

## 🛠️ Como foi desenvolvido

| Prática | Como foi aplicada |
|---|---|
| 🔀 **Pull requests** | A primeira versão foi feita num branch próprio e juntada por pull request. |
| 🧱 **Camadas separadas** | Contas e banco em `carteira.py`, sem depender da tela; a interface só mostra e coleta dados. |
| 🔒 **Dados protegidos** | Planilha, banco e executável ficam fora do Git; as fotos usam carteira fictícia. |
| 📥 **Migração fiel** | A planilha original só é lida, e as células sem campo próprio ficam guardadas para consulta. |
| 🤖 **IA como ferramenta** | Desenvolvimento com o Codex (OpenAI): as regras são definidas manualmente e cada etapa é revisada e aprovada. |

### 🗺️ Roteiro

- [x] Painel geral e abas por classe de ativo.
- [x] Registro de compras, aportes, remessas e proventos.
- [x] Importação inicial e fechamento mensal.
- [x] Consulta automática do dólar e do Bitcoin em reais.
- [x] Executável para Windows com ícone da moeda e abertura maximizada.

<details>
<summary><b>📅 História do projeto</b></summary>

| Etapa | O que mudou |
|---|---|
| 🌱 Primeira versão | Aplicativo desktop de gestão de carteira, com abas por classe e banco local (PR #1). |
| 🌍 Configuração regional | Números e datas no formato brasileiro desde a abertura. |
| 🎨 Painel renovado | Roscas de alocação atual × desejada, cartões de ativos e janela de dividendos. |
| 💱 Cotações e Windows | Dólar e Bitcoin automáticos e versão para Windows. |
| 📖 Portfólio | README completo com telas, arquitetura e modelo de dados. |

</details>

<img width="100%" src="docs/img/pf_pt_sec_9.svg" alt=""/>

## 📁 Estrutura do repositório

```text
Profits/
├── app.py              # janela, abas, formulários, tabelas e gráficos
├── carteira.py         # banco, importação e cálculos da carteira
├── requirements.txt    # dependências
├── assets/moeda.png    # ícone da moeda
└── docs/imagens/       # telas com dados fictícios
```

<details>
<summary>Estrutura do repositório</summary>

| Arquivo | Responsabilidade |
|---|---|
| `app.py` | Janela, formulários, tabelas e gráficos. |
| `carteira.py` | Armazenamento, importação e cálculos da carteira. |
| `requirements.txt` | Dependências do aplicativo. |
| `assets/moeda.png` | Ícone da moeda com fundo transparente. |
| `docs/imagens/` | Capturas da interface com dados fictícios. |

A planilha e o banco da carteira ficam no computador do usuário e são ignorados pelo Git.

</details>

<img width="100%" src="docs/img/pf_pt_sec_10.svg" alt=""/>

## 🏅 Competências demonstradas

| | Competência |
|---|---|
| 🐍 | Desenvolvimento de aplicações desktop em Python com PySide6. |
| 📊 | Visualização de dados financeiros com Qt Charts (roscas, linhas e barras interativas). |
| 🌐 | Consumo de API pública sem travar a interface (requisições assíncronas). |
| 🗃️ | Modelagem e persistência de dados em SQLite. |
| 📥 | Migração de dados de planilha legada, preservando a origem. |
| 💱 | Regras de negócio com várias moedas e consolidação em reais. |
| 🎨 | Identidade visual própria, com uma cor por classe de ativo. |
| 🤖 | Uso de IA (Codex) como ferramenta de desenvolvimento, com as regras sob controle manual. |

---

<p align="center">
  <b>O Profits reúne lançamentos, posições e fechamentos mensais em uma única interface.</b>
</p>

<p align="center">
  🌐 <a href="README.md">Read this page in English</a>
</p>

<p align="center">
  <img width="100%" src="docs/img/pf_rodape.svg" alt=""/>
</p>
