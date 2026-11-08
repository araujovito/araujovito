<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f2027,50:203a43,100:2c5364&height=150&text=Vitor%20Barbosa&fontSize=50&fontColor=ffffff&fontAlignY=42&desc=Backend%20%C2%B7%20Data%20%C2%B7%20AI%20%E2%80%94%20Rio%20de%20Janeiro%2C%20Brazil&descSize=18&descAlignY=72" width="100%" alt="Vitor Barbosa · Backend · Data · AI — Rio de Janeiro, Brazil"/>

I build backend systems, data analyses and AI agents, and I write them so a reader can check every claim: guarantees come with the test that proves them, methodology is written down before results, and a finding that refutes the hypothesis is reported anyway.

<p>
  <a href="mailto:baraujovitor@gmail.com"><img src="https://img.shields.io/badge/baraujovitor@gmail.com-2c5364?style=flat-square&logo=gmail&logoColor=white" alt="E-mail: baraujovitor@gmail.com"/></a>
</p>

<p>
  <img src="https://skillicons.dev/icons?i=go,ts,python,java,rust,postgres,redis,docker,react,nodejs,fastapi,githubactions,linux&perline=13" alt="Go, TypeScript, Python, Java, Rust, PostgreSQL, Redis, Docker, React, Node.js, FastAPI, GitHub Actions, Linux"/>
</p>

## Featured

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/araujovito/liquidacao-pix"><img src="assets/liquidacao-pix.png" width="100%" alt="Architecture of liquidacao-pix: API, PostgreSQL outbox, relay, Redis Streams, workers, double-entry ledger"/></a>
      <h3><a href="https://github.com/araujovito/liquidacao-pix">liquidacao-pix</a></h3>
      Instant-payment (PIX) settlement engine with a double-entry ledger. A chaos test kills every component under load and wipes the queue; each accepted transfer must end settled exactly once.
      <br/><br/><sub><b>Go · PostgreSQL · Redis Streams</b></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/araujovito/hub-integracoes"><img src="assets/hub-integracoes.png" width="100%" alt="Operations dashboard of hub-integracoes"/></a>
      <h3><a href="https://github.com/araujovito/hub-integracoes">hub-integracoes</a></h3>
      Order-integration hub for multiple stores: signed webhooks, transactional outbox, Redis Streams, idempotent worker. CI kills the worker and stops PostgreSQL under load, then checks every accepted order was delivered exactly once.
      <br/><br/><sub><b>TypeScript · PostgreSQL · Redis · Docker · Prometheus</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/araujovito/atlas-cientifico"><img src="assets/atlas-cientifico.png" width="100%" alt="Architecture of atlas-cientifico: OpenAlex, authorized PDF, durable queue, text per page, measures with evidence, comparison"/></a>
      <h3><a href="https://github.com/araujovito/atlas-cientifico">atlas-cientifico</a></h3>
      Scientific literature with traceable evidence: every value in a comparison table points to the page and excerpt it came from. 117 tests in CI, with Testcontainers and Playwright.
      <br/><br/><sub><b>Java 21 · Spring Boot · PostgreSQL</b></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/araujovito/atribuicao-canais"><img src="assets/atribuicao-canais.png" width="100%" alt="Attribution dashboard comparing channels with and without cross-device identity"/></a>
      <h3><a href="https://github.com/araujovito/atribuicao-canais">atribuicao-canais</a></h3>
      Multi-touch attribution with cross-device identity, seven models with error margins and an incrementality test, under Brazil's data-protection law (LGPD).
      <br/><br/><sub><b>Python · FastAPI · PostgreSQL</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://raio-x-patrimonial.baraujovi.workers.dev"><img src="assets/raio-x-patrimonial.png" width="100%" alt="Home page of the Raio-X Patrimonial live demo"/></a>
      <h3><a href="https://github.com/araujovito/raio-x-patrimonial">raio-x-patrimonial</a> · <a href="https://raio-x-patrimonial.baraujovi.workers.dev">live ↗</a></h3>
      Electoral history and declared assets of Brazil's 513 federal representatives, with gender and race breakdowns, matched against the Electoral Court (TSE) for 511/513 records.
      <br/><br/><sub><b>TypeScript · official TSE data</b></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/araujovito/radar-cvm"><img src="assets/radar-cvm.png" width="100%" alt="Architecture of radar-cvm: CVM filings indexed with BM25 and reached by the agent only through tools"/></a>
      <h3><a href="https://github.com/araujovito/radar-cvm">radar-cvm</a></h3>
      AI agent that answers questions about filings to Brazil's securities regulator, citing company, category, date and page in every claim. When search finds nothing, the answer is "not found".
      <br/><br/><sub><b>Python · tool use · BM25</b></sub>
    </td>
  </tr>
</table>

## More projects

**Backend**
- [**mesa-de-credito**](https://github.com/araujovito/mesa-de-credito): multiplayer credit-management game with accounting checked on every command. <sub>Go · React · PostgreSQL</sub>

**AI agents**
- [**micropolis-agent**](https://github.com/araujovito/micropolis-agent): why LLM agents play SimCity badly, spatial reasoning or memory? <sub>JavaScript</sub>

**Data**
- [**capital-allocators-backtest**](https://github.com/araujovito/capital-allocators-backtest): monthly contributions 2006 to 2025 seen by a Brazilian investor, capital allocators vs. ETFs vs. fixed income, in real terms. <sub>Python · Rust</sub>
- [**credit-radar**](https://github.com/araujovito/credit-radar): who actually owes the credit in a listed real-estate receivables fund (KNCR11), from each securitization document. <sub>Java</sub>
- [**fundo-eleitoral-br**](https://github.com/araujovito/fundo-eleitoral-br): how Brazilian parties allocate public campaign funds, 2018 to 2026. <sub>TypeScript</sub>
- [**financas-rj**](https://github.com/araujovito/financas-rj) and [**radar-sustentabilidade-educacao-superior**](https://github.com/araujovito/radar-sustentabilidade-educacao-superior) *(in progress)*: Rio de Janeiro's public finances; higher-education supply in Brazil. <sub>Python</sub>

**Apps and games**
- [**diario-glicemia**](https://github.com/araujovito/diario-glicemia): glucose diary for a child with diabetes, shared by several caregivers. <sub>Supabase</sub>
- [**contratinho**](https://github.com/araujovito/contratinho): alerts for public tenders in your field. <sub>Python</sub>
- [**thronfolge**](https://github.com/araujovito/thronfolge) and [**hansestadt**](https://github.com/araujovito/hansestadt): historical strategy and city-building games. <sub>JavaScript · C++</sub>

**Languages:** Portuguese (native) · English (professional) · Spanish and German (basic). Project documentation is in Portuguese.

## Português

Construo sistemas backend, análises de dados e agentes de IA, e escrevo tudo para que quem lê consiga conferir cada afirmação: garantia vem junto com o teste que a prova, a metodologia é registrada antes dos resultados, e um achado que contraria a hipótese aparece do mesmo jeito.

Em destaque: [liquidacao-pix](https://github.com/araujovito/liquidacao-pix) (liquidação de PIX com teste de caos), [hub-integracoes](https://github.com/araujovito/hub-integracoes) (integração de pedidos com teste de queda sob carga no CI), [atlas-cientifico](https://github.com/araujovito/atlas-cientifico) (literatura científica com evidência rastreável, Java e Spring Boot), [atribuicao-canais](https://github.com/araujovito/atribuicao-canais), [raio-x-patrimonial](https://github.com/araujovito/raio-x-patrimonial) ([demo](https://raio-x-patrimonial.baraujovi.workers.dev)) e [radar-cvm](https://github.com/araujovito/radar-cvm) (respostas sobre documentos da CVM sempre com citação). Contato: [baraujovitor@gmail.com](mailto:baraujovitor@gmail.com).
