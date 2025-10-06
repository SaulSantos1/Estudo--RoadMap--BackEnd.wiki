Abaixo está um plano de estudo completo, diário, do extremo básico ao avançado, cobrindo os tópicos do roadmap.sh de Backend com foco em Node.js. O plano assume 12 semanas com 6 dias de estudo por semana (1 dia de descanso/revisão), com 2–4 horas por dia. Inclui teoria, prática e um projeto-guia contínuo (uma API de e-commerce) para consolidar os conceitos.

Orientações gerais

Stack sugerida para o projeto: Node.js LTS, TypeScript, pnpm, Fastify, Zod, Prisma + PostgreSQL, Redis, BullMQ, Pino, Jest + Supertest, OpenAPI/Swagger, OpenTelemetry, Docker/Compose, GitHub Actions.
Projeto-guia: API de e-commerce com usuários, produtos, carrinho, pedidos, pagamentos simulados, autenticação, cache, filas, WebSockets para atualizações, documentação, observabilidade e deploy.
Rotina por dia:
Estude: tópicos principais e subtemas
Pratique: exercícios e incrementos no projeto
Entregável: o que deve estar pronto no repositório
Semana 1 — Fundamentos da Internet, HTTP, Git, Ambiente Node Dia 1 — Internet e HTTP (1)

Estude: como a Internet funciona, DNS, IP, TCP/UDP, portas, latência vs throughput
Estude: HTTP 1.1 vs 2 vs 3, método, headers, status codes, idempotência
Pratique: usar curl/HTTPie para fazer GET/POST em APIs públicas; inspecionar respostas
Entregável: anotações e cheatsheet de HTTP/status codes no repositório
Dia 2 — HTTP (2) e REST

Estude: REST constraints, recursos, coleções, HATEOAS (conceitual), versionamento
Estude: cache HTTP (Cache-Control, ETag), compressão, content negotiation
Pratique: projetar endpoints para “produtos” (listar, obter, criar, atualizar, excluir)
Entregável: documento de design inicial dos endpoints de “produtos”
Dia 3 — Linux/CLI + Shell básico

Estude: navegação, permissões, processos, rede (ss/netstat, lsof), systemd básico
Estude: pipes, redirecionamentos, grep, sed, awk, xargs
Pratique: criar scripts simples de utilitários do projeto (ex: scripts de setup)
Entregável: script de setup inicial do ambiente (install deps, env files)
Dia 4 — Git e GitHub

Estude: branching (Git Flow vs Trunk), PRs, rebase, squash, tags, releases
Estude: commit messages semânticas e Conventional Commits
Pratique: repositório no GitHub com branch main/dev, PR de feat inicial
Entregável: repositório criado com README e CONTRIBUTING
Dia 5 — Instalação do Node.js, npm/pnpm, TypeScript

Estude: ESM vs CommonJS, tsconfig, scripts, ts-node/tsx
Estude: ESLint, Prettier, editorconfig
Pratique: configurar projeto Node+TS com pnpm; scripts dev/build/lint/test
Entregável: projeto base com TypeScript, lint e format funcionando
Dia 6 — JavaScript/TypeScript para backend

Estude: closures, this, prototypes, módulos, tipos TS (union, generics, utility types)
Estude: Promises, async/await, erros, try/catch/finally
Pratique: funções utilitárias tipadas (result/error), helpers de validação
Entregável: lib util interna com testes unitários
Dia 7 — Descanso e revisão

Semana 2 — Node Core, Event Loop, Módulos, Configuração Dia 8 — Node internals: Event Loop e Async

Estude: phases do event loop, microtasks vs macrotasks, timers, I/O callbacks
Estude: performance implications de async; starvation
Pratique: scripts para medir ordem de execução e latência
Entregável: exemplos comentados demonstrando event loop
Dia 9 — Módulos, Path/FS, Streams (intro)

Estude: import/export (ESM), __dirname equivalente, fs/promises, path, URL
Estude: Stream Readable/Writable/Transform (conceito)
Pratique: util de importação/exportação de CSV usando streams
Entregável: CLI de conversão CSV->JSON
Dia 10 — Configuração, Env e 12-Factor

Estude: gerenciamento de config (dotenv), schema validation (Zod)
Estude: 12-Factor app (config, logs, build/release/run)
Pratique: módulo config validando variáveis de ambiente
Entregável: config.ts com Zod + .env.example
Dia 11 — Logging e Erros

Estude: Pino vs Winston, níveis, correlação (requestId)
Estude: error handling, error boundaries, classes de erro, stack traces
Pratique: logger central, formatação JSON, middleware de erros
Entregável: logger.ts com integração futura ao Fastify
Dia 12 — Fastify (setup)

Estude: rotas, hooks, schema validation (Zod via fastify-type-provider-zod)
Estude: middlewares/hook lifecycle, plugin pattern
Pratique: servidor Fastify base com rota healthcheck e logger
Entregável: app.ts com server e healthcheck
Dia 13 — Estrutura do projeto e padrões

Estude: camadas (controller/service/repo), DTOs, adapters
Estude: separação de domínio vs infra
Pratique: estrutura inicial do projeto (src/modules)
Entregável: skeleton de módulos “users” e “products”
Dia 14 — Descanso e revisão

Semana 3 — REST API na prática, Validação, Erros, Documentação Dia 15 — Design de API e Contratos

Estude: convenções de rotas, paginação, ordenação, filtragem
Estude: idempotência e safeness; PUT vs PATCH
Pratique: definir contrato OpenAPI inicial
Entregável: swagger inicial (fastify-swagger) com rota /products
Dia 16 — Validação e Serialização

Estude: Zod schemas para request/response; coerções; defaults
Pratique: rotas de CRUD de produtos com validação e erros adequados
Entregável: CRUD /products funcional e testado manualmente
Dia 17 — Tratamento de Erros e Respostas

Estude: mapeamento de erros de domínio para HTTP (404, 409, 422)
Pratique: middleware global de erro convertendo exceções em respostas
Entregável: padrão de erro consistente (código, mensagem, details)
Dia 18 — Documentação viva (OpenAPI)

Estude: schemas, components, securitySchemes, examples
Pratique: gerar documentação para /products; exemplos de requests/responses
Entregável: docs acessíveis em /docs
Dia 19 — Testes (Jest + Supertest)

Estude: test pyramid, unit vs integration, mocking
Pratique: testes unitários de services e integração das rotas /products
Entregável: pipeline de testes local com cobertura básica
Dia 20 — Qualidade e DX

Estude: ESLint rules, tsconfig strict, path aliases
Pratique: configurar lint-staged, commitlint, husky
Entregável: pre-commit e commit-msg hooks ativos
Dia 21 — Descanso e revisão

Semana 4 — Banco de Dados SQL com Prisma + PostgreSQL Dia 22 — SQL e Modelagem

Estude: normalização, chaves, índices, joins, transações
Pratique: modelagem de produtos/usuários/pedidos (v1)
Entregável: diagrama simples (mermaid ou ferramenta) no repo
Dia 23 — Prisma (setup)

Estude: schema.prisma, migrations, Prisma Client
Pratique: conectar ao Postgres (docker-compose), criar migrations iniciais
Entregável: prisma configurado + migrations aplicadas
Dia 24 — Repositórios e Serviços

Estude: padrões Repository/Service e transações Prisma
Pratique: reimplementar /products usando Prisma
Entregável: repository de products com testes de integração
Dia 25 — Paginação, Filtros e Índices

Estude: keyset vs offset pagination; estratégias no Postgres
Pratique: paginação e filtros em /products; criar índices necessários
Entregável: query performática com EXPLAIN analisado
Dia 26 — Migrações e Seeds

Estude: versionamento de schema; seeds determinísticas
Pratique: seed de dados de teste; rollback/redo migrations
Entregável: script “db:reset” idempotente
Dia 27 — Transações e Consistência

Estude: níveis de isolamento, deadlocks, estratégias de retry
Pratique: operação atômica: criar pedido e reservar estoque
Entregável: service de criação de pedido com transação
Dia 28 — Descanso e revisão

Semana 5 — NoSQL (Mongo) e Cache (Redis) Dia 29 — Quando usar NoSQL

Estude: documentos vs relacional; trade-offs; schema evolution
Pratique: configurar MongoDB (docker) e Mongoose
Entregável: módulo opcional de “logs de atividade” em Mongo
Dia 30 — Redis e Caching

Estude: TTL, políticas de invalidação (write-through, cache-aside), cache stampede
Pratique: cache para GET /products/:id com invalidação em updates
Entregável: camada de cache abstraída (interface + impl Redis)
Dia 31 — Rate Limiting e Throttling

Estude: token bucket, sliding window; chaves por IP/usuário
Pratique: fastify-rate-limit ou implementação com Redis
Entregável: proteção de endpoints sensíveis
Dia 32 — Sessões baseadas em Store

Estude: sessão server-side com Redis; cookies, assinatura, expiração
Pratique: rota de login com sessão e cookie httpOnly/SameSite
Entregável: autenticação por sessão funcional (v1)
Dia 33 — Estratégias de invalidação e Coerência

Estude: cache tags, eventos; double-write (DB + cache)
Pratique: invalidar cache de produto ao atualizar/deletar
Entregável: testes de cache/invalidação
Dia 34 — Observações de performance

Estude: métricas de cache hit/miss; logs
Pratique: medir efeitos do cache em latência
Entregável: dashboard simples (logs/metrics locais)
Dia 35 — Descanso e revisão

Semana 6 — Autenticação e Segurança (profundo) Dia 36 — Fundamentos de Autenticação

Estude: senhas seguras (argon2/bcrypt), MFA conceitos, brute-force mitigation
Estude: cookies vs tokens; storage seguro; XSS/CSRF implicações
Pratique: cadastro/login com hash (argon2), bloqueio progressivo após tentativas
Entregável: fluxos de signup/login seguros + testes
Dia 37 — JWT: Access/Refresh

Estude: estrutura JWT, exp/iat/nbf, rotacionar refresh tokens, revoke listas
Estude: escopos/claims, relógio (clock skew)
Pratique: implementar login com access/refresh tokens + rota de refresh
Entregável: middleware de auth e autorização básica (RBAC inicial)
Dia 38 — OAuth2/OIDC

Estude: Authorization Code + PKCE, OIDC id_token, scopes, consent
Pratique: social login (Google/GitHub) via Passport/Grant/NextAuth API-like
Entregável: login social integrado ao usuário local
Dia 39 — Autorização

Estude: RBAC vs ABAC, policies, ownership checks
Pratique: permissões por papel (admin/user) para rotas de produtos e pedidos
Entregável: guardas de rota e testes de autorização
Dia 40 — Segurança Web

Estude: CORS, CSRF, XSS, SSRF, SQLi/NoSQLi, clickjacking, HSTS
Pratique: Helmet, CORS configurado, CSRF para sessões, validação/sanitização
Entregável: checklist OWASP aplicada ao projeto
Dia 41 — Gestão de Segredos e Compliance

Estude: .env, secret managers (AWS/GCP), rotação, least privilege
Pratique: separar configs por ambiente; preparar para Secret Manager
Entregável: documentação de segredos + scripts de rotação local
Dia 42 — Descanso e revisão

Semana 7 — Testes, Qualidade, Documentação avançada Dia 43 — Testes Unitários e Mocks

Estude: jest.fn, spies, dependency injection
Pratique: testar services com mocks de repo/cache
Entregável: cobertura >80% em módulos core
Dia 44 — Testes de Integração e E2E

Estude: testcontainers, bancos efêmeros
Pratique: e2e das rotas /products e /orders com DB real
Entregável: suíte e2e reproduzível
Dia 45 — Contratos e OpenAPI

Estude: contract-first vs code-first, geração de clients
Pratique: garantir que OpenAPI cobre erros e exemplos
Entregável: contrato robusto + CI validando spec
Dia 46 — Idempotência e Confiabilidade

Estude: idempotency keys, retries com backoff, deduplicação
Pratique: criar endpoint idempotente de criação de pedido
Entregável: middleware de idempotência com Redis
Dia 47 — Arquitetura e Padrões

Estude: Clean Architecture, Ports & Adapters, DDD (básico), CQRS (conceito)
Pratique: refatorar um módulo para portas/adapters
Entregável: diagrama de arquitetura e notas de trade-offs
Dia 48 — Métricas de Qualidade e Sonar-like

Estude: code smells, complexidade ciclomática
Pratique: ajustar lints, dividir funções grandes, adicionar tipos estritos
Entregável: relatório e melhorias aplicadas
Dia 49 — Descanso e revisão

Semana 8 — Node Avançado: Streams, Workers, Perf, Debug Dia 50 — Streams avançado

Estude: backpressure, pipeline, stream/promises
Pratique: importador de catálogo em lote via streams
Entregável: CLI robusta com tratamento de erros
Dia 51 — Buffers e Binário

Estude: Buffer, encoding, UTF-8 pitfalls, zlib
Pratique: compressão/arquivamento de exports
Entregável: endpoint que gera export compactado
Dia 52 — Cluster e Worker Threads

Estude: cluster vs PM2, worker_threads para CPU-bound
Pratique: job CPU-bound com worker thread (ex: geração de relatório)
Entregável: módulo de processamento paralelo
Dia 53 — Profiling e Benchmarking

Estude: node --prof, clinic.js, flamegraphs
Pratique: localizar hot paths; otimizar consultas/cache
Entregável: relatórios de perf + PRs de otimização
Dia 54 — Debugging

Estude: Node Inspector, sourcemaps, logging estruturado
Pratique: session de debug em testes e servidor
Entregável: scripts “debug” e docs de troubleshooting
Dia 55 — Resiliência

Estude: circuit breaker, bulkhead, timeout, retry
Pratique: implementar wrapper resiliente para HTTP externo
Entregável: util resiliente com métricas
Dia 56 — Descanso e revisão

Semana 9 — Mensageria, Filas e Integração Dia 57 — Mensageria: conceitos

Estude: assíncrono, at-least-once, exactly-once (difícil), ordering
Estude: RabbitMQ vs Kafka vs Redis streams
Pratique: escolher BullMQ (Redis) para jobs
Entregável: BullMQ configurado
Dia 58 — Filas no projeto

Estude: delayed/retry/backoff, dead-letter queues
Pratique: enviar email de confirmação de pedido via fila
Entregável: worker de emails + testes
Dia 59 — Outbox e Consistência

Estude: padrão Outbox, transactional outbox, relay
Pratique: implementar outbox para evento “OrderCreated”
Entregável: tabela outbox + processador
Dia 60 — Event-driven

Estude: eventos de domínio vs integração, schemas de evento
Pratique: publicar/consumir eventos para atualização de estoque
Entregável: módulo de eventos com tipagem
Dia 61 — Integrações externas

Estude: webhooks, assinatura/verificação, idempotência
Pratique: webhook de pagamento simulado (assinatura HMAC)
Entregável: endpoint webhook seguro e testado
Dia 62 — Observabilidade de filas

Estude: métricas de fila (latência, DLQ), dashboards
Pratique: expor métricas prom-client para filas
Entregável: /metrics com fila instrumentada
Dia 63 — Descanso e revisão

Semana 10 — Realtime, GraphQL, gRPC Dia 64 — WebSockets

Estude: ws vs Socket.IO, rooms, reconexão, auth
Pratique: notificar status do pedido em tempo real
Entregável: gateway WS com autenticação
Dia 65 — GraphQL

Estude: schema, resolvers, N+1, DataLoader, persisted queries
Pratique: expor catálogo via GraphQL (Mercurius ou Apollo)
Entregável: /graphql com schema e DataLoader
Dia 66 — gRPC

Estude: proto3, serviços, streaming, @grpc/grpc-js
Pratique: serviço gRPC interno para cálculo de frete
Entregável: client+server gRPC com tipos gerados
Dia 67 — Comparações e quando usar

Estude: REST vs GraphQL vs gRPC vs WebSockets
Pratique: documentar decisão arquitetural (ADR)
Entregável: ADR no repositório
Dia 68 — Segurança em Realtime e GraphQL

Estude: auth nas subscriptions, depth/complexity limits
Pratique: rate limit em WS, limites em GraphQL
Entregável: proteções habilitadas com testes
Dia 69 — Versionamento e Compatibilidade

Estude: versionar APIs REST/GraphQL, header-based, federation (conceito)
Pratique: estratégia de depreciação de campos/rotas
Entregável: plano de versionamento no README
Dia 70 — Descanso e revisão

Semana 11 — DevOps básico, Docker, CI/CD, Nginx Dia 71 — Docker

Estude: Dockerfile multi-stage, imagens slim, .dockerignore
Pratique: Dockerfile para app; rodar local com envs
Entregável: imagem mínima funcional
Dia 72 — Docker Compose

Estude: orquestrar Postgres, Redis, app, Mongo opcional
Pratique: compose com healthchecks, depends_on
Entregável: docker-compose.yml reproduzível
Dia 73 — Nginx e Reverse Proxy

Estude: proxy, TLS termination, gzip, caching reverso (conceito)
Pratique: Nginx na frente do app; configurar timeouts e headers
Entregável: nginx.conf com proxy para app
Dia 74 — CI/CD (GitHub Actions)

Estude: caches, matrices, secrets, ambientes
Pratique: pipeline: lint+test+build+docker push
Entregável: workflows/.yml com gates e badges
Dia 75 — Deploy (preview e prod)

Estude: ambientes, variáveis, migrações em deploy
Pratique: job de deploy fake (ou a provedor grátis) e migração automatizada
Entregável: documento de deploy + scripts
Dia 76 — Config por ambiente e feature flags

Estude: toggles, dark launches, canary (conceito)
Pratique: feature flag simples por env
Entregável: mecanismo de flag e exemplo
Dia 77 — Descanso e revisão

Semana 12 — Observabilidade, Escala e Conclusão Dia 78 — Logging estruturado

Estude: correlação (traceId/spanId), pino-http, mascaramento de dados
Pratique: requestId em todas as requisições
Entregável: logs com correlação
Dia 79 — Métricas

Estude: Prometheus, counters/gauges/histograms, RED/USE
Pratique: instrumentar latência de rotas e DB
Entregável: /metrics com labels úteis
Dia 80 — Tracing distribuído

Estude: OpenTelemetry SDK, exporters (OTLP), sampling
Pratique: spans em rotas principais e jobs de fila
Entregável: tracing básico integrado
Dia 81 — Saúde e Prontidão

Estude: health/liveness/readiness, graceful shutdown
Pratique: endpoints e sinais (SIGTERM), draining
Entregável: shutdown gracioso com fechamento de conexões
Dia 82 — Escalabilidade e Padrões

Estude: horizontal vs vertical scaling, load balancers, CDN
Estude: caches (CDN/edge), sharding/partitioning (conceito)
Pratique: checklist de escala e gargalos
Entregável: plano de escala com métricas-alvo
Dia 83 — Segurança avançada e Compliance

Estude: segurança de headers, CSP, auditoria de dependências, SAST/DAST
Pratique: npm audit, dependabot, pinagem de versões
Entregável: automações de segurança no CI
Dia 84 — Fechamento do Projeto (capstone)

Pratique: estabilizar tudo, testar ponta a ponta, polir docs
Entregável: release v1.0.0 com changelog e release notes
Extras opcionais (após o plano)

Kubernetes básico (Deployments, Services, Ingress)
Terraform para infra como código
S3 + uploads assinados, processamento de imagem/vídeo
Buscas com Elasticsearch/OpenSearch
Microservices: serviço de catálogo separado, API Gateway, service mesh (conceito)
Padrões avançados: Saga, TCC, Outbox polido, CDC com Debezium
Mapa de cobertura do roadmap.sh (resumo)

Internet, protocolos e HTTP: Semanas 1–3
SO/Linux/CLI: Semana 1
Linguagem (JS/TS): Semana 1 e 2
Versionamento (Git): Semana 1
DBs: Semanas 4–5 (SQL, NoSQL)
Caching: Semana 5
Web Security: Semana 6 + 12
APIs (REST, GraphQL, gRPC): Semanas 3, 10
Logging/Testing: Semanas 3, 7, 12
CI/CD: Semana 11
Arquitetura, padrões, princípios: Semanas 7–8 e 12
Message Brokers: Semana 9
Containerização/Orquestração: Semana 11 (Docker; K8s opcional)
Cloud e Deploy: Semana 11 (conceitos e pipelines)
Observabilidade: Semana 12
Realtime: Semana 10
Escalabilidade: Semana 12
Dicas finais

Mantenha um diário de aprendizados e um board (Kanban) para o projeto.
Foque em profundidade: implemente, teste e meça.
Refaça partes difíceis (autorização, idempotência, outbox).
Leia RFCs/Docs oficiais quando possível (HTTP, JWT, OAuth2/OIDC).
Se quiser, adapto a carga diária (ex.: 1–2 horas) ou troco o framework (Express/Nest). Também posso gerar um checklist de tarefas por semana em GitHub Issues.