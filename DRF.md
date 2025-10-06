Abaixo está um plano de estudo completo, do extremo básico ao avançado, com foco em Django REST Framework (DRF) e cobrindo os principais tópicos do roadmap.sh de Backend. Estruturei em 8 semanas, 6 dias de estudo por semana (1 dia livre), com 2–3h por dia. Cada dia tem objetivos, o que estudar e uma prática guiada. O plano gira em torno de um projeto contínuo que você evolui ao longo das semanas.

Projeto contínuo sugerido: API de e-commerce simplificada (usuários, produtos, categorias, carrinho, pedidos, pagamentos simulados), para permitir aplicar relacionamentos, autenticação/autorizações, filtros/paginação, cache, tasks assíncronas e deploy.

Recursos principais (favoritos)

DRF: https://www.django-rest-framework.org/
Django: https://docs.djangoproject.com/
MDN HTTP: https://developer.mozilla.org/pt-BR/docs/Web/HTTP
roadmap.sh Backend: https://roadmap.sh/backend
SimpleJWT: https://django-rest-framework-simplejwt.readthedocs.io/
django-filter: https://django-filter.readthedocs.io/
drf-spectacular: https://drf-spectacular.readthedocs.io/
pytest-django: https://pytest-django.readthedocs.io/
Celery: https://docs.celeryq.dev/
Redis: https://redis.io/docs/
Docker: https://docs.docker.com/
Semana 0 (preparação – faça antes do Dia 1 se possível)

Ambiente: Python 3.11+, pipx/venv, pyenv (opcional), VS Code/PyCharm, Poetry/pip-tools (opcional).
Banco: Postgres local (ou Docker), Redis (via Docker).
Git + GitHub configurados (SSH).
Comandos úteis: curl/httpie, docker compose.
Crie um repositório privado para o projeto contínuo.
Semana 1 — Fundamentos da Web, Python/Django base e setup Dia 1: Internet e HTTP (roadmap: How the web works)

Estude: cliente/servidor, DNS, TCP vs UDP, HTTP 1.1/2, métodos (GET/POST/PUT/PATCH/DELETE), status codes, headers, caching semantics (Cache-Control, ETag, Last-Modified), content negotiation, idempotência e segurança (safe vs unsafe).
Prática: use curl/httpie para chamar APIs públicas (GitHub API), inspecione headers e códigos. Anote diferenças entre PUT e PATCH.
Dia 2: Git e Terminal (roadmap: Version Control, Terminal)

Estude: fluxo Git (clone, branch, commit, push, PR), .gitignore, convenção de mensagens, GitHub Flow.
Prática: inicialize repo do projeto, configure pre-commit (black, isort, flake8/ruff).
Dia 3: Python base para backend

Estude: virtualenv, tipagem (typing), dataclasses, exceptions, módulos/pacotes, logging básico.
Prática: scripts simples com requests para consumir APIs e tratar erros.
Dia 4: Introdução a Django (MVC/MVT)

Estude: startproject/startapp, settings, urls, views, templates (noções), ORM básico, migrations, admin.
Prática: projeto “core”, app “catalog” com Model Category e Product, admin habilitado.
Dia 5: Django ORM e relações

Estude: relacionamentos (FK, M2M, OneToOne), constraints, signals (noções).
Prática: Product com FK para Category, criação via shell, queries com filter/select_related.
Dia 6: Preparação para DRF

Estude: Request/Response vs Django clássico, serialização no Django puro (limitações).
Prática: crie endpoints Django simples (JSONResponse) para entender “antes do DRF”.
Semana 2 — DRF fundamentos Dia 7: DRF visão geral

Estude: Serializers, APIView, Response, status, parsers/renderers, browsable API.
Prática: instale DRF, crie serializers para Category e Product, liste/crie via APIView.
Dia 8: Generic Views e Mixins

Estude: ListCreateAPIView, RetrieveUpdateDestroyAPIView, mixins comuns.
Prática: substitua APIViews por generics para Category/Product.
Dia 9: ViewSets e Routers

Estude: ModelViewSet, DefaultRouter/SimpleRouter, actions @action(detail=...).
Prática: migre para ViewSets com rotas automáticas.
Dia 10: Validações e Serializers avançados

Estude: validators, validate_field, validate, SerializerMethodField, read_only, write_only.
Prática: validação personalizada de preço, campo computado (ex.: estoque baixo/alto).
Dia 11: Relacionamentos no Serializer

Estude: PrimaryKeyRelatedField, StringRelatedField, nested serializers, depth vs explícito.
Prática: Product inclui Category aninhada em GET; escrita via PK.
Dia 12: Content negotiation e formatos

Estude: JSON vs outros renderers (browsable API, JSONRenderer, CSV/XML opcionais).
Prática: force formatos por header Accept e teste respostas.
Semana 3 — CRUD sólido, filtros, paginação, documentação Dia 13: Paginação

Estude: PageNumber, LimitOffset, Cursor pagination; trade-offs.
Prática: configure PageNumber default e endpoints paginados.
Dia 14: Filtro e ordenação (django-filter)

Estude: FilterSet, filtros por campos e lookups, ordering.
Prática: filtros por categoria, preço_min/preço_max, ordenação por -price.
Dia 15: Busca e Q objects

Estude: search em DRF (SearchFilter), Q para composição.
Prática: SearchFilter por name/description; exemplos com Q no queryset.
Dia 16: Versionamento de API

Estude: URLPathVersioning, Namespace, Header; estratégias de deprecação.
Prática: crie v1/ e um rascunho v2 alterando um atributo do serializer.
Dia 17: Documentação de API (OpenAPI)

Estude: drf-spectacular ou drf-yasg, schemas, examples, tags.
Prática: instale drf-spectacular, exponha /schema e SwaggerUI/Redoc, adicione exemplos.
Dia 18: Boas práticas de design REST

Estude: recursos vs ações, ids, status apropriados, erros padronizados, idempotência, HATEOAS (noções).
Prática: revise endpoints para consistência; padronize mensagens de erro.
Semana 4 — Autenticação, autorização, segurança (roadmap: Web Security) Dia 19: Auth no Django/DRF visão geral

Estude: SessionAuth, TokenAuth, JWT; quando usar cada; CSRF (quando importa).
Prática: ative SessionAuth só para admin/browsable; entenda implicações.
Dia 20: JWT com SimpleJWT

Estude: access/refresh/rotating tokens, blacklist, expiração, clock skew.
Prática: instale SimpleJWT, endpoints /token/ e /token/refresh/, proteja /orders/.
Dia 21: Permissões

Estude: IsAuthenticated, IsAdminUser, DjangoModelPermissions, permissões personalizadas, object-level permissions.
Prática: somente o dono pode ver/alterar seu pedido; admin vê todos.
Dia 22: Throttling e Rate Limiting

Estude: AnonRateThrottle, UserRateThrottle, ScopedRateThrottle.
Prática: diferentes limites para /auth/ e /products/.
Dia 23: CORS, CSRF, Headers de segurança

Estude: django-cors-headers, CSRF em DRF com SessionAuth, Security headers (X-Frame-Options, CSP noções).
Prática: habilite CORS para um frontend local; teste CSRF quando usando autenticação de sessão.
Dia 24: Hardening e OWASP Top 10 aplicado

Estude: injeção, auth quebrada, exposição de dados, rate limit, logs.
Prática: revise configs secret key, DEBUG, ALLOWED_HOSTS, SAFE_METHODS, validações estritas.
Semana 5 — Banco de dados, performance e caching (roadmap: Databases, Caching) Dia 25: Postgres com Django

Estude: tipos (JSONField, ArrayField), índices, constraints, transações/atomic.
Prática: migre para Postgres, crie índice em campos de filtro, use constraints.
Dia 26: Otimização de consultas

Estude: N+1, select_related, prefetch_related, annotate, explain.
Prática: otimize endpoints críticos e meça com django-silk ou debug toolbar.
Dia 27: Caching em Django/DRF

Estude: backends (Redis), cache por view, low-level cache, cache keys, invalidação.
Prática: cache para listagem de produtos; invalide ao criar/editar.
Dia 28: ETag/Last-Modified

Estude: Conditional responses; throttling vs caching.
Prática: adicione suporte a ETag/Last-Modified em list/detail.
Dia 29: Uploads e arquivos

Estude: FileUploadParser, MultiPartParser, storage (S3/minio).
Prática: imagem no Product com S3 (ou MinIO local) e URLs assinadas (opcional).
Dia 30: Internacionalização e timezones

Estude: i18n/l10n, USE_TZ, aware datetimes.
Prática: normalize TZ, serialize ISO 8601, valide input com TZ.
Semana 6 — Testes, qualidade e CI/CD (roadmap: Testing, CI/CD) Dia 31: Testes com pytest-django

Estude: fixtures, markers, database, APIClient do DRF.
Prática: testes de serializers e views (CRUD básico).
Dia 32: Testes de autenticação e permissões

Estude: parametrização, factories (factory_boy), coverage.
Prática: cubra fluxos de JWT, permissões por dono/admin.
Dia 33: Testes de performance e cargas

Estude: locust/k6 (noções), smoke vs load.
Prática: um cenário simples de carga para listagem de produtos.
Dia 34: Linters e formatação

Estude: ruff/flake8, black, isort, mypy nível básico.
Prática: configure pre-commit para padronizar.
Dia 35: CI com GitHub Actions

Estude: jobs/matrices, cache pip, secrets.
Prática: pipeline: lint + testes + build docker.
Dia 36: Qualidade contínua

Estude: code coverage badge, dependabot, segurança de dependências.
Prática: ative dependabot; gere relatório de cobertura.
Semana 7 — Assíncrono, mensageria e arquitetura (roadmap: Message Brokers, Async) Dia 37: Celery + Redis

Estude: tasks, beat, retries, backoff, idempotência.
Prática: task para enviar e-mail de confirmação de pedido.
Dia 38: Workflows assíncronos

Estude: encadeamento, chords, dead-letter (conceito).
Prática: pipeline de processamento pós-pagamento (simulado).
Dia 39: Webhooks e integrações

Estude: assinatura HMAC, reentrega, idempotência.
Prática: endpoint webhook de pagamento simulado; valide assinatura.
Dia 40: Arquitetura e camadas em Django

Estude: separação de domínios (services/usecases), DTOs, repositórios (quando faz sentido).
Prática: extraia lógica de negócios das views/serializers para services.
Dia 41: Patterns úteis

Estude: DTO, Factory, Strategy (ex.: cálculo de frete), Adapter (gateways).
Prática: implemente Strategy para cálculo de desconto/frete.
Dia 42: Observabilidade

Estude: logging estruturado (structlog), tracing (OpenTelemetry noções), métricas (django-prometheus).
Prática: adicione métricas simples e logs estruturados.
Semana 8 — Deploy, produção e tópicos avançados (roadmap: Containers, Web Servers, Cloud) Dia 43: Dockerização

Estude: Dockerfile (multi-stage), docker compose (web, db, redis).
Prática: app sobe com Gunicorn + Postgres + Redis via compose.
Dia 44: Servidor de aplicação e proxy

Estude: Gunicorn vs uWSGI, Nginx como reverse proxy, healthcheck.
Prática: Nginx em frente ao Gunicorn (local via compose).
Dia 45: Configurações por ambiente

Estude: 12-factor, env vars, settings split (dev/stage/prod), secrets.
Prática: settings modularizados, .env com django-environ.
Dia 46: Deploy em nuvem

Estude: Render/Fly.io/Hetzner/EC2; volumes e networking.
Prática: faça deploy em Render ou Fly.io com Postgres gerenciado.
Dia 47: Monitoramento e alertas

Estude: Sentry, uptime checks, logs centralizados.
Prática: integre Sentry, configure alerta simples.
Dia 48: Endurecimento final e governança

Estude: backups, migrações seguras, zero-downtime, rotação de chaves, políticas de acesso.
Prática: playbook de release/migração; revisão de permissões e limites.
Extras opcionais (após concluir o plano)

GraphQL no ecossistema Django (Strawberry/Graphene) para comparação de paradigmas.
Elasticsearch/OpenSearch para busca avançada.
Multi-tenant (django-tenants), sharding/partitioning.
Async Django (3.2+/4.x) e DRF compatibilidade com ASGI; Django Channels para websockets.
Feature flags (Unleash/Flagsmith).
Blueprint de migração para microserviços, se for seu objetivo.
Checkpoints semanais (resumo do que você deve ter entregue)

Semana 1: Projeto Django rodando, models Category/Product, CRUD no admin, entendimento sólido de HTTP.
Semana 2: CRUD completo via DRF com ViewSets e validações.
Semana 3: API versionada, paginada, filtrada, documentada (OpenAPI).
Semana 4: JWT implementado, permissões por papel/objeto, throttling e CORS configurados, hardening básico.
Semana 5: Postgres com índices e otimizações, cache (Redis) e ETag configurados, uploads OK.
Semana 6: Suite de testes com boa cobertura, CI no GitHub Actions.
Semana 7: Celery+Redis com tasks de negócio, serviços desacoplados (services), métricas/logs estruturados.
Semana 8: Docker + Nginx + Gunicorn, deploy na nuvem, Sentry/monitoramento, playbook de release.
Dicas de estudo

Mantenha o projeto sempre versionado; cada dia = 1 PR pequeno.
Leia a documentação oficial do DRF para cada tópico do dia antes de procurar blogs.
Escreva testes junto com as features para evitar regressões.
Meça antes de otimizar (perfiladores, explain analyze).
Documente decisões arquiteturais (ADR simples no repositório).
Quer que eu gere um checklist em Markdown para colar no seu repositório com todos os dias e tarefas marcáveis, ou adaptar o plano ao seu tempo diário disponível?