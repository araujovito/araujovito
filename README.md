# Vitor Barbosa Araujo

**Analista de TI | Backend Java | Estudante de Análise e Desenvolvimento de Sistemas**

Rio de Janeiro, Brasil · [Contato](mailto:baraujovitor@gmail.com)

Atuo com suporte de TI, automação de processos e integração de sistemas em uma empresa gráfica. Cursando ADS no Senac, com previsão de conclusão em dezembro de 2027, direciono minha formação para desenvolvimento backend e engenharia de dados.

Nos projetos pessoais, trabalho com problemas de negócio que exigem dados confiáveis, transações consistentes e recuperação de falhas. Registro decisões técnicas, escrevo testes e documento os limites de cada solução. Busco oportunidades de desenvolvimento backend júnior.

**Foco técnico:** Java 21 · Spring Boot · SQL · PostgreSQL · APIs REST · Git · Docker · GitHub Actions · AWS

---

## Projetos em destaque

### 01 · [Carteira Aberta](https://github.com/araujovito/de-olho-no-fundo)

**Java 21 / Spring Boot / PostgreSQL / Next.js / AWS**

Plataforma independente para analisar carteiras de fundos e risco de crédito a partir de documentos públicos. Integra dados da CVM, rastreia a origem dos indicadores e separa informações confirmadas de lacunas documentais.

- **Engenharia:** ingestão e conciliação de dados, APIs e migrações versionadas com Flyway.
- **Entrega:** aplicação publicada na AWS, conforme o [histórico de implantação](https://github.com/araujovito/de-olho-no-fundo/blob/main/docs/deploy-aws.md).
- **Verificação:** [CI de testes e build](https://github.com/araujovito/de-olho-no-fundo/actions/runs/48462940488).

### 02 · [Atlas Científico](https://github.com/araujovito/atlas-cientifico)

**Java 21 / Spring Boot / PostgreSQL / Testcontainers**

Backend para catalogar literatura científica e relacionar resultados a trechos de evidência. O processamento de documentos utiliza uma fila durável no PostgreSQL, com recuperação de tarefas após falhas.

- **Engenharia:** processamento assíncrono, persistência, idempotência e testes de integração.
- **Estado:** fluxo local implementado; OCR e extração automática por IA ainda não fazem parte da entrega.
- **Verificação:** [CI](https://github.com/araujovito/atlas-cientifico/actions/runs/40133966157) · [código e documentação](https://github.com/araujovito/atlas-cientifico).

### 03 · [Liquidação PIX](https://github.com/araujovito/liquidacao-pix)

**Go / PostgreSQL / Redis Streams / Docker**

Simulação de um motor de pagamentos instantâneos com livro-razão de partidas dobradas. O foco é preservar a consistência das transferências aceitas mesmo quando componentes falham.

- **Engenharia:** transactional outbox, processamento idempotente, conciliação e auditoria.
- **Verificação:** [CI](https://github.com/araujovito/liquidacao-pix/actions/runs/39884805718) · demonstração local com `make demo`.
- **Escopo:** projeto de portfólio, não uma integração com o SPI real.

---

## Outros projetos selecionados

| Projeto | O que demonstra | Tecnologias |
| :--- | :--- | :--- |
| [Hub de Integrações](https://github.com/araujovito/hub-integracoes) | Webhooks assinados, entrega assíncrona, deduplicação e observabilidade | TypeScript, PostgreSQL, Redis |
| [Atribuição de Canais](https://github.com/araujovito/atribuicao-canais) | Pipeline de eventos, SQL, modelos de atribuição e análise de incrementalidade | Python, FastAPI, PostgreSQL |
| [Raio-X Patrimonial](https://github.com/araujovito/raio-x-patrimonial) | Pipeline de dados públicos do TSE, reconciliação e visualização interativa | Python, TypeScript, Next.js |
| [Credit Radar](https://github.com/araujovito/credit-radar) | Análise de crédito e rastreabilidade documental | Java, Python |

[Ver todos os repositórios](https://github.com/araujovito?tab=repositories)

## Como trabalho

- Prefiro soluções reproduzíveis, com dados de teste, documentação e instruções de execução.
- Uso ferramentas de IA como apoio ao desenvolvimento e à revisão, com foco em entender as decisões, validar o comportamento e estudar os fundamentos envolvidos.
- Mantenho projetos de portfólio separados dos dados e sistemas privados da empresa.

---

<details>
<summary><strong>English summary</strong></summary>

I am an IT analyst and a Systems Analysis and Development student in Rio de Janeiro, Brazil. My focus is junior backend development with Java, Spring Boot, SQL and PostgreSQL.

My selected portfolio includes Carteira Aberta (financial data and credit analysis), Atlas Científico (asynchronous document processing with traceable evidence), and Liquidação PIX (a simulated payment settlement engine). Each repository documents the architecture, implementation status, tests and known limitations.

I use AI-assisted development tools, study the underlying engineering decisions and validate the results with reproducible tests.

Contact: [baraujovitor@gmail.com](mailto:baraujovitor@gmail.com).

</details>
