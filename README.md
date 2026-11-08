<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,50:203a43,100:2c5364&height=150&text=Vitor%20Barbosa&fontSize=50&fontColor=ffffff&fontAlignY=42&desc=Backend%20%C2%B7%20Data%20%C2%B7%20AI%20%E2%80%94%20Rio%20de%20Janeiro%2C%20Brazil&descSize=18&descAlignY=72" width="100%" alt="Vitor Barbosa · Backend · Data · AI — Rio de Janeiro, Brazil"/>

I build backend systems, data analyses and AI agents, and I write them so a reader can check every claim: guarantees come with the test that proves them, methodology is written down before results, and a finding that refutes the hypothesis is reported anyway.

<p>
  <img src="https://skillicons.dev/icons?i=go,ts,python,java,rust,postgres,redis,docker,react,nodejs,fastapi,githubactions,linux&perline=13" alt="Go, TypeScript, Python, Java, Rust, PostgreSQL, Redis, Docker, React, Node.js, FastAPI, GitHub Actions, Linux"/>
</p>

<sub>🇧🇷 Versão em português <a href="#português">mais abaixo</a> · Project documentation is in Portuguese.</sub>

## Backend and distributed systems

| Project | What it shows |
|---|---|
| [**hub-integracoes**](https://github.com/araujovito/hub-integracoes)<br>![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) | Order-integration hub for multiple stores: signed webhooks with replay protection, transactional outbox, Redis Streams and an idempotent worker. CI runs a load test that kills the worker and stops PostgreSQL, then checks every accepted order was delivered exactly once and that the backup restores |
| [**liquidacao-pix**](https://github.com/araujovito/liquidacao-pix)<br>![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) | Instant-payment (PIX) settlement engine with a double-entry ledger. A chaos test kills every component under load and wipes the queue; each accepted transfer must end settled exactly once, with the ledger reconciled |
| [**mesa-de-credito**](https://github.com/araujovito/mesa-de-credito)<br>![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) | Multiplayer credit-management game: simulated companies, competing lenders, and accounting checked on every command |

## Data and analysis

| Project | Question it answers |
|---|---|
| [**raio-x-patrimonial**](https://github.com/araujovito/raio-x-patrimonial) · [live demo ↗](https://raio-x-patrimonial.baraujovi.workers.dev)<br>![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | Electoral history and declared assets of Brazil's 513 federal representatives, with gender and race breakdowns, matched against the Electoral Court (TSE) for 511/513 records |
| [**capital-allocators-backtest**](https://github.com/araujovito/capital-allocators-backtest)<br>![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white) | Monthly contributions from 2006 to 2025, seen by a Brazilian investor: capital allocators vs. ETFs vs. fixed income, in real terms |
| [**atribuicao-canais**](https://github.com/araujovito/atribuicao-canais)<br>![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) | Multi-touch attribution with cross-device identity, seven models with error margins and an incrementality test, under Brazil's data-protection law (LGPD) |
| [**credit-radar**](https://github.com/araujovito/credit-radar)<br>![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) | Who actually owes the credit in a listed real-estate receivables fund (KNCR11): debtors, collateral and coverage read from each securitization document, plus a transparency score |
| [**fundo-eleitoral-br**](https://github.com/araujovito/fundo-eleitoral-br)<br>![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | How Brazilian parties allocate public campaign funds (FEFC), 2018 to 2026, from TSE open data |

## AI agents

| Project | What it shows |
|---|---|
| [**radar-cvm**](https://github.com/araujovito/radar-cvm)<br>![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) | Agent that answers questions about filings to Brazil's securities regulator (CVM), citing company, category, date and page in every claim. It only reaches documents through search tools, so "not found" is the only answer when search returns nothing |
| [**micropolis-agent**](https://github.com/araujovito/micropolis-agent)<br>![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | Why LLM agents play SimCity badly: spatial reasoning, or just representation and memory? |

<details>
<summary><b>More projects</b></summary>

| Project | |
|---|---|
| [diario-glicemia](https://github.com/araujovito/diario-glicemia) | Glucose diary for a child with diabetes, shared by several caregivers (Supabase with row-level security, Google login, AGP report) |
| [contratinho](https://github.com/araujovito/contratinho) | CLI that alerts when a public tender in your field appears on Brazil's procurement portal (PNCP) |
| [financas-rj](https://github.com/araujovito/financas-rj) | Public finances of the State of Rio de Janeiro from National Treasury data |
| [radar-sustentabilidade-educacao-superior](https://github.com/araujovito/radar-sustentabilidade-educacao-superior) | Where higher-education supply grows without turning seats into graduates *(in progress)* |
| [thronfolge](https://github.com/araujovito/thronfolge) | Political strategy game set in 936, with characters that remember; plain HTML, CSS and JavaScript |
| [hansestadt](https://github.com/araujovito/hansestadt) | Historical city builder in the medieval Hanseatic League, with production chains *(paused)* |

</details>

**Languages:** Portuguese (native) · English (professional) · Spanish and German (basic)

## Português

Construo sistemas backend, análises de dados e agentes de IA, e escrevo tudo para que quem lê consiga conferir cada afirmação: garantia vem junto com o teste que a prova, a metodologia é registrada antes dos resultados, e um achado que contraria a hipótese aparece do mesmo jeito.

- **Backend e sistemas distribuídos:** [hub-integracoes](https://github.com/araujovito/hub-integracoes) (integração de pedidos de várias lojas, com teste de queda sob carga no CI), [liquidacao-pix](https://github.com/araujovito/liquidacao-pix) (liquidação de PIX com livro-razão de partidas dobradas e teste de caos) e [mesa-de-credito](https://github.com/araujovito/mesa-de-credito) (jogo multiplayer de gestão de crédito).
- **Dados:** [raio-x-patrimonial](https://github.com/araujovito/raio-x-patrimonial) ([demo](https://raio-x-patrimonial.baraujovi.workers.dev)), [capital-allocators-backtest](https://github.com/araujovito/capital-allocators-backtest), [atribuicao-canais](https://github.com/araujovito/atribuicao-canais), [credit-radar](https://github.com/araujovito/credit-radar) e [fundo-eleitoral-br](https://github.com/araujovito/fundo-eleitoral-br).
- **Agentes de IA:** [radar-cvm](https://github.com/araujovito/radar-cvm) (respostas sobre documentos da CVM sempre com citação) e [micropolis-agent](https://github.com/araujovito/micropolis-agent).

A documentação dos projetos está em português.
