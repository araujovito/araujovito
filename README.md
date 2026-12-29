# Vitor Barbosa Araujo

**Analista de TI | Backend Java e Spring Boot**

Rio de Janeiro, Brasil · [Contato](mailto:baraujovitor@gmail.com)

Atuo com suporte de TI, automação de processos e integração de sistemas no setor gráfico. Curso Análise e Desenvolvimento de Sistemas no Senac (conclusão prevista em dezembro de 2027) e busco uma oportunidade como desenvolvedor backend júnior.

**Foco técnico:** Java 21 · Spring Boot · SQL · PostgreSQL · APIs REST · Docker · GitHub Actions · AWS

## Projetos em destaque

### [Carteira Aberta](https://github.com/araujovito/de-olho-no-fundo) — dados financeiros e risco de crédito

**Java 21 · Spring Boot · PostgreSQL · Next.js · AWS**

Plataforma independente de análise de fundos, com conciliação de documentos públicos da CVM e rastreabilidade da origem de cada indicador. O recorte publicado inclui 57 nomes de devedores e fundos investidos no RURA11, com referência de outubro de 2026.

- Ingestão de documentos, conciliação de posições, migrações Flyway e testes de integração e de mutação.
- Infraestrutura AWS com Terraform; CI com testes, build e verificações de acessibilidade.
- [Demonstração publicada](https://dtzljvdhpfcyx.cloudfront.net) · [Arquitetura e decisões](https://github.com/araujovito/de-olho-no-fundo/blob/main/docs/decisoes.md) · [CI](https://github.com/araujovito/de-olho-no-fundo/actions)

### [Atlas Científico](https://github.com/araujovito/atlas-cientifico) — processamento assíncrono de documentos

**Java 21 · Spring Boot · PostgreSQL · Testcontainers**

Backend para catalogar literatura científica e vincular informações a evidências. Implementa fila durável no PostgreSQL, recuperação após interrupções, autorização por recurso e testes de integração.

- Fluxo local de catálogo, processamento e revisão implementado. OCR e extração automática por IA ainda não fazem parte da entrega.
- [Decisões técnicas](https://github.com/araujovito/atlas-cientifico/blob/main/docs/decisoes.md) · [CI](https://github.com/araujovito/atlas-cientifico/actions)

### [Liquidação PIX](https://github.com/araujovito/liquidacao-pix) — consistência e recuperação de falhas

**Go · PostgreSQL · Redis Streams · Docker**

Simulação de um motor de pagamentos instantâneos com livro-razão de partidas dobradas, transactional outbox, idempotência, conciliação e testes de concorrência e carga. Não integra o SPI real.

- [Contrato OpenAPI](https://github.com/araujovito/liquidacao-pix/blob/main/docs/openapi.yaml) · [Testes de carga](https://github.com/araujovito/liquidacao-pix/blob/main/docs/carga.md) · [CI](https://github.com/araujovito/liquidacao-pix/actions)
- Demonstração local: `make demo`.

### [Hub de Integrações](https://github.com/araujovito/hub-integracoes) — integração confiável entre sistemas

**TypeScript · PostgreSQL · Redis Streams · Docker**

Recebe pedidos via webhooks assinados (HMAC), persiste eventos com idempotência e entrega-os de forma assíncrona a um ERP simulado, com retentativas, dead letters e observabilidade.

- [Modelo de ameaças](https://github.com/araujovito/hub-integracoes/blob/main/docs/modelo-de-ameacas.md) · [Decisões técnicas](https://github.com/araujovito/hub-integracoes/blob/main/docs/decisoes.md) · [CI](https://github.com/araujovito/hub-integracoes/actions)

## Outros projetos

| Projeto | Competência demonstrada |
| --- | --- |
| [De Olho no Deputado](https://github.com/araujovito/de-olho-no-deputado) | Java, Spring Boot, PostgreSQL, Redis, AWS SQS e S3; ingestão de dados públicos |
| [Capital Allocators Backtest](https://github.com/araujovito/capital-allocators-backtest) | Python, Rust, análise quantitativa e metodologia reproduzível |
| [Atribuição de Canais](https://github.com/araujovito/atribuicao-canais) | Python, FastAPI, PostgreSQL, modelagem de eventos e análise de dados |

## Como trabalho

- Documento decisões arquiteturais, limitações e procedimentos de reprodução.
- Uso ferramentas de IA como apoio ao desenvolvimento e à revisão, validando os resultados com testes e estudando os fundamentos.
- Mantenho os projetos pessoais separados dos dados e sistemas privados da empresa.

[Todos os repositórios](https://github.com/araujovito?tab=repositories)

---

<details>
<summary><strong>English summary</strong></summary>

IT analyst and Systems Analysis and Development student in Rio de Janeiro, Brazil, seeking a junior backend development role focused on Java, Spring Boot, SQL and PostgreSQL.

My portfolio focuses on reliable data pipelines, asynchronous processing, financial systems and resilient integrations. Selected projects include Carteira Aberta, Atlas Científico, Liquidação PIX and Hub de Integrações. Each repository documents its architecture, tests and limitations.

Contact: [baraujovitor@gmail.com](mailto:baraujovitor@gmail.com).

</details>
