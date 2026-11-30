![Camila Teixeira · Engenharia de Software · Back-end e Full Stack](docs/cover.svg)

# Camila Teixeira

**Engenheira de software · Back-end, integrações e desenvolvimento full stack**

Belo Horizonte, Brasil · [Portfólio](https://acamilateixeira.github.io/camilat/) · [LinkedIn](https://www.linkedin.com/in/acamilateixeira/) · [Repositórios](https://github.com/acamilateixeira?tab=repositories)

**Português** · [English](#english)

## Português

Desenvolvo, integro e sustento aplicações em contextos de serviços financeiros, ERP, e-commerce e indústria. No **Grupo Mysa**, trabalho com evolução de aplicações PHP/Laravel, e-commerce e integrações entre ERP, Salesforce e sistemas internos. Minha trajetória também inclui sistemas financeiros no Sicoob Central Cecremge, Oracle APEX e PL/SQL na Easy Process / Triadd, evolução de legado na ZR System e Salesforce na Construtora Você.

### Projetos selecionados

| Caso | O que construí e por quê |
| --- | --- |
| **TripFlow** | API Laravel de viagens corporativas. Usei locks para proteger o orçamento, idempotência para reenvios e outbox com RabbitMQ para publicar eventos depois do commit. A demo usa um fornecedor simulado. [Código e documentação](https://github.com/acamilateixeira/Tripflow) |
| **Bora** | App solicitado pela Prefeitura de Conceição do Mato Dentro (MG) para registrar corridas de motoristas contratados, solicitantes, destinos, contatos e elegibilidade por órgão. Usei React Native, Expo e Supabase e separei o pedido da atribuição e o vínculo da disponibilidade. [Código e documentação](https://github.com/acamilateixeira/Bora) |
| **Livit Live Controller** | Controlador local da live da Livit, host virtual feita com IA no TikTok LIVE, criado diante do custo de vários overlays e do limite de um Mac com 8 GB de RAM. Separei prévia e saída, usei um motor de jogos compartilhado e criei uma extensão para a fila de música. [Estudo de caso](https://acamilateixeira.github.io/camilat/#livit-live-controller) |
| **Nexora Core** | Carteira digital em Laravel 13 e MySQL 8.4 com livro-razão imutável em centavos. Triggers e permissões impedem a aplicação de mexer no saldo, carteiras travam em ordem fixa e a idempotency key evita duplicidade. A paginação por cursor levou o extrato com 1 milhão de lançamentos de até 2,2 s para menos de 100 ms. [Código e documentação](https://github.com/acamilateixeira/nexora-ct) |
| **GEMP** | Laboratório de comparação de crédito em Go, React e TypeScript. Consulta provedores em paralelo e preserva ofertas válidas quando um falha. [Código e documentação](https://github.com/acamilateixeira/GEMP) |
| **Sorteador** | App Angular para sortear nomes e números no navegador. [Demo pública](https://acamilateixeira.github.io/sorteador-web/) · [Código](https://github.com/acamilateixeira/sorteador-web) |

### Outros projetos e próximos casos

| Projeto | Estágio | O que demonstra |
| --- | --- | --- |
| [Emppo Finance](https://github.com/acamilateixeira/emppo-finance) | API funcional local | Node.js e Fastify com lançamentos em SQLite, validação e cálculo do saldo em centavos. |
| [Release Relay](https://github.com/acamilateixeira/release-relay) | Demo local do contrato | App planejado no Lovable para entregar ao cliente um link com execução do GitHub, revisão do site e checklist por commit. |
| [MeterTrail](https://github.com/acamilateixeira/metertrail) | API Rust local | Serviço em Rust para medir uso de API sem duplicar contagens após falhas e reenvios. |
| [GMPE](https://github.com/acamilateixeira/gmpe) | Demo local de venda | Gestão por empresa para pequenas lojas, com venda, baixa de estoque, caixa e contas a receber na mesma operação. |
| [Mão na Obra](https://github.com/acamilateixeira/maonaobra) | Protótipo e proposta | Landing page para um profissional da construção em Portugal. Versão React inicial e evolução planejada para C# e ASP.NET Core. |


### Como trabalho

- Começo pela necessidade de negócio e transformo o fluxo em regras que a equipe consegue conferir.
- Registro o motivo das decisões de arquitetura e deixo claro o que é implementação, simulação ou plano.
- Uso IA para acelerar a análise de requisitos, levantar casos de borda e ajudar na implementação e revisão. Confiro as sugestões no diff e nos testes antes de integrar.
- Verifico as regras que mais afetam a operação, como concorrência, permissões e falhas de integração. Documentação e testes ajudam a revisar e manter o que foi entregue.

**Stack:** PHP, Laravel, TypeScript, React, Vue, React Native, Node.js, Python, PostgreSQL, MySQL, Oracle APEX/PLSQL e Salesforce. Experiência com Docker, Linux, GitLab CI/CD e GitHub Actions.

**Formação:** Pós-graduação em Gestão de Produtos Digitais pela PUC, Análise e Desenvolvimento de Sistemas pela Unibta e Processos Gerenciais pela Estácio. Ciência da Computação em andamento. Formação complementar em Engenharia de Software Moderna pela UFMG e trilha Salesforce Admin / App Builder.

## English

**Software engineer · Back-end, integrations, and full-stack development**

I build, integrate, and support applications across financial services, ERP, e-commerce, and industrial environments. At **Grupo Mysa**, I work on PHP/Laravel modernization, e-commerce, and integrations connecting ERP, Salesforce, and internal systems. My background also includes financial systems at Sicoob Central Cecremge, Oracle APEX and PL/SQL at Easy Process / Triadd, legacy application development at ZR System, and Salesforce at Construtora Você.

### Selected projects

| Case study | What I built and why |
| --- | --- |
| **TripFlow** | A Laravel corporate travel API. I used locks to protect budgets, idempotency to handle retries, and an outbox with RabbitMQ to publish events after commit. The demo uses a simulated supplier. [Code and documentation](https://github.com/acamilateixeira/Tripflow/blob/main/README.en.md) |
| **Bora** | A mobile app requested by the municipality of Conceição do Mato Dentro, Brazil, to track contracted drivers' rides, requesters, destinations, contacts, and eligibility. I used React Native, Expo, and Supabase and separated requests from assignments and membership from availability. [Code and documentation](https://github.com/acamilateixeira/Bora/blob/main/README.en.md) |
| **Livit Live Controller** | A local controller for TikTok LIVE streams hosted by Livit, an AI-made virtual character, built around the cost of multiple overlay tools and the constraints of an 8 GB Mac. I separated preview from broadcast output, used a shared game engine, and built a music queue extension. [Case study](https://acamilateixeira.github.io/camilat/#livit-live-controller) |
| **Nexora Core** | A Laravel 13 and MySQL 8.4 digital wallet with an immutable ledger in cents. Triggers and grants stop the application from changing balances, wallets are locked in a fixed order, and an idempotency key prevents duplicates. Cursor pagination took a 1-million-entry statement from up to 2.2 s down to under 100 ms. [Code and documentation](https://github.com/acamilateixeira/nexora-ct) |
| **GEMP** | A Go, React, and TypeScript credit comparison lab. It calls providers in parallel and preserves valid offers when one fails. [Code and documentation](https://github.com/acamilateixeira/GEMP/blob/main/README.en.md) |
| **Sorteador** | An Angular draw tool for names and numbers that runs in the browser. [Live demo](https://acamilateixeira.github.io/sorteador-web/) · [Code](https://github.com/acamilateixeira/sorteador-web/blob/main/README.en.md) |

### Additional projects and upcoming cases

| Project | Stage | What it demonstrates |
| --- | --- | --- |
| [Emppo Finance](https://github.com/acamilateixeira/emppo-finance/blob/main/README.en.md) | Working local API | Node.js and Fastify API with SQLite persistence, input validation, and balances in cents. |
| [Release Relay](https://github.com/acamilateixeira/release-relay) | Local contract demo | A planned Lovable app for client handoffs with a GitHub run, site review, and a checklist pinned to a commit. |
| [MeterTrail](https://github.com/acamilateixeira/metertrail) | Local Rust API | A Rust API usage meter designed to preserve counts through failures and retries. |
| [GMPE](https://github.com/acamilateixeira/gmpe/blob/main/README.en.md) | Local sales demo | Multi-tenant retail management that connects sales, inventory movements, cash, and receivables. |
| [Mão na Obra](https://github.com/acamilateixeira/maonaobra/blob/main/README.en.md) | Prototype and proposal | A landing page for a builder in Portugal, with an early React prototype and a planned ASP.NET Core rebuild. |


### How I work

- I start with the business need and turn the workflow into rules the team can verify.
- I document why architectural choices were made and identify what is implemented, simulated, or planned.
- I use AI to accelerate requirements analysis, surface edge cases, and assist implementation and review. I verify suggestions against the diff and tests before merging.
- I verify the rules that matter most to the operation, including concurrency, access, and integration failures. Documentation and tests help others review and maintain the work.

**Stack:** PHP, Laravel, TypeScript, React, Vue, React Native, Node.js, Python, PostgreSQL, MySQL, Oracle APEX/PLSQL, and Salesforce. Experience with Docker, Linux, GitLab CI/CD, and GitHub Actions.

**Education:** Postgraduate degree in Digital Product Management at PUC, Systems Analysis and Development at Unibta and Business Process Management at Estácio. Computer Science degree in progress. Further study in Modern Software Engineering at UFMG and the Salesforce Admin / App Builder learning track.

[Portfolio](https://acamilateixeira.github.io/camilat/) · [LinkedIn](https://www.linkedin.com/in/acamilateixeira/)
