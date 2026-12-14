# Tracker de Rastreabilidade

Cada item registrado nos documentos do pacote aponta para a origem na transcrição (`TRANSCRICAO.md`, formato `[hh:mm] Nome`) ou no código existente (caminho real do repositório). Itens marcados **Proposta** nos documentos (detalhamento de implementação sem fala correspondente) estão listados na seção final, com a derivação indicada, e **não** contam como decisão da reunião.

## Itens com origem direta

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CTX-01 | docs/PRD.md | Restrição | Três clientes B2B (Atlas, MaxDistribuição, Nova Cargo) pediram a feature | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | docs/PRD.md | Restrição | Clientes fazem polling em GET /orders hoje | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-03 | docs/PRD.md | Restrição | Atlas quer entrega até o fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-RNF-01 | docs/PRD.md | Requisito Não Funcional | "Tempo real" = menos de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-ESC-01 | docs/PRD.md | Restrição | Webhooks são somente outbound | TRANSCRICAO | [09:02] Marcos |
| PRD-RF-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook: url, status, secret gerada e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-RF-01b | docs/PRD.md | Decisão | customer_id vai no body/path, não vem do JWT | TRANSCRICAO | [09:32] Larissa |
| PRD-RF-02 | docs/PRD.md | Requisito Funcional | PATCH, DELETE e GET (listar) de webhooks do customer | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-03 | docs/PRD.md | Requisito Funcional | Filtro por lista de status de pedido | TRANSCRICAO | [09:33] Marcos |
| PRD-RF-04 | docs/PRD.md | Requisito Funcional | Evento atômico com a mudança de status; rollback se falhar | TRANSCRICAO | [09:40] Bruno |
| PRD-RF-05 | docs/PRD.md | Requisito Funcional | Payload order.status_changed sem items | TRANSCRICAO | [09:43] Diego |
| PRD-RF-05b | docs/PRD.md | Requisito Funcional | Headers X-Event-Id, X-Signature, X-Timestamp, Content-Type | TRANSCRICAO | [09:44] Diego |
| PRD-RF-05c | docs/PRD.md | Requisito Funcional | Header X-Webhook-Id adicionado | TRANSCRICAO | [09:44] Sofia |
| PRD-RF-06 | docs/PRD.md | Requisito Funcional | Assinatura HMAC-SHA256 com secret por endpoint | TRANSCRICAO | [09:22] Sofia |
| PRD-RF-07 | docs/PRD.md | Requisito Funcional | 5 tentativas, backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| PRD-RF-07b | docs/PRD.md | Requisito Funcional | Timeout de 10 s por chamada, falha vai para retry | TRANSCRICAO | [09:42] Diego |
| PRD-RF-08 | docs/PRD.md | Requisito Funcional | DLQ com payload, motivo e timestamp | TRANSCRICAO | [09:18] Diego |
| PRD-RF-09 | docs/PRD.md | Requisito Funcional | Replay de DLQ por ADMIN com log de quem executou | TRANSCRICAO | [09:36] Sofia |
| PRD-RF-10 | docs/PRD.md | Requisito Funcional | Rotação de secret por API, antiga válida 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-RF-11 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas (GET /webhooks/:id/deliveries) | TRANSCRICAO | [09:34] Marcos |
| PRD-RF-12 | docs/PRD.md | Requisito Funcional | URL deve ser https; http é recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-RNF-08 | docs/PRD.md | Requisito Não Funcional | Payload limitado a 64 KB; erro, sem truncar | TRANSCRICAO | [09:24] Larissa |
| PRD-RF-13 | docs/PRD.md | Requisito Funcional | At-least-once; cliente deduplica por X-Event-Id | TRANSCRICAO | [09:25] Diego |
| PRD-RNF-02 | docs/PRD.md | Requisito Não Funcional | Revisão de segurança de ≥ 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-RNF-03 | docs/PRD.md | Requisito Não Funcional | Worker em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-RNF-04 | docs/PRD.md | Restrição | Sem nova infra (sem Redis) | TRANSCRICAO | [09:07] Diego |
| PRD-RNF-05 | docs/PRD.md | Requisito Não Funcional | Usar logger Pino existente | TRANSCRICAO | [09:29] Bruno |
| PRD-RNF-06 | docs/PRD.md | Decisão | Reuso máximo de padrões existentes | TRANSCRICAO | [09:30] Larissa |
| PRD-RNF-07 | docs/PRD.md | Requisito Não Funcional | Ids em UUID | TRANSCRICAO | [09:51] Larissa |
| PRD-OUT-01 | docs/PRD.md | Fora de escopo | E-mail de aviso ao cliente adiado | TRANSCRICAO | [09:37] Larissa |
| PRD-OUT-02 | docs/PRD.md | Fora de escopo | Dashboard visual descartado, só endpoints | TRANSCRICAO | [09:40] Larissa |
| PRD-OUT-03 | docs/PRD.md | Fora de escopo | Ordering global/multi-worker adiado | TRANSCRICAO | [09:13] Diego |
| PRD-OUT-04 | docs/PRD.md | Fora de escopo | Rate limiting de saída: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| PRD-OUT-05 | docs/PRD.md | Fora de escopo | Arquivamento de entregues após ~30 dias fora do escopo | TRANSCRICAO | [09:08] Diego |
| PRD-OUT-06 | docs/PRD.md | Fora de escopo | Exactly-once descartado | TRANSCRICAO | [09:25] Diego |
| PRD-OUT-07 | docs/PRD.md | Fora de escopo | Endurecer role do CRUD fica para o futuro | TRANSCRICAO | [09:37] Sofia |
| RFC-TLDR-01 | docs/RFC.md | Decisão | Resumo das decisões fechadas (outbox, worker 2 s, retry, HMAC, at-least-once) | TRANSCRICAO | [09:48] Larissa |
| RFC-CTX-01 | docs/RFC.md | Restrição | Transação de changeStatus é pesada; síncrono não é viável | TRANSCRICAO | [09:04] Bruno |
| RFC-CTX-02 | docs/RFC.md | Restrição | changeStatus atualiza order, history e estoque numa transação | CODIGO | src/modules/orders/order.service.ts |
| RFC-ALT-01 | docs/RFC.md | Alternativa | Envio síncrono descartado | TRANSCRICAO | [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa | Redis Streams descartado (infra a mais) | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa | Trigger do MySQL não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa | DLQ como "failed" na outbox preterida pela tabela separada | TRANSCRICAO | [09:18] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa | Exactly-once exige coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| RFC-IMP-01 | docs/RFC.md | Restrição | Novas variáveis exigidas ficam validadas em env.ts | CODIGO | src/config/env.ts |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL, evento na mesma transação | TRANSCRICAO | [09:08] Larissa |
| ADR-001-a | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Índices em status e created_at; worker lê só pendentes | TRANSCRICAO | [09:08] Diego |
| ADR-001-b | docs/adrs/ADR-001-outbox-no-mysql.md | Restrição | Não existe fila/broker na aplicação; docker-compose só tem MySQL | CODIGO | docker-compose.yml |
| ADR-002 | docs/adrs/ADR-002-retry-backoff-e-dlq.md | Decisão | 5 tentativas, backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| ADR-002-a | docs/adrs/ADR-002-retry-backoff-e-dlq.md | Restrição | Manutenção planejada de 2 h motiva descartar 3 tentativas | TRANSCRICAO | [09:16] Diego |
| ADR-002-b | docs/adrs/ADR-002-retry-backoff-e-dlq.md | Decisão | DLQ em tabela webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| ADR-002-c | docs/adrs/ADR-002-retry-backoff-e-dlq.md | Decisão | Replay admin recoloca o evento como pendente | TRANSCRICAO | [09:18] Diego |
| ADR-002-d | docs/adrs/ADR-002-retry-backoff-e-dlq.md | Decisão | Replay exige ADMIN e reaproveita requireRole | TRANSCRICAO | [09:36] Larissa |
| ADR-002-e | docs/adrs/ADR-002-retry-backoff-e-dlq.md | Restrição | requireRole existente em auth.middleware | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-003 | docs/adrs/ADR-003-autenticacao-hmac-sha256-secret-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo, secret por endpoint, grace de 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-003-a | docs/adrs/ADR-003-autenticacao-hmac-sha256-secret-por-endpoint.md | Trade-off | Secret global descartada: vazamento comprometeria todos | TRANSCRICAO | [09:21] Sofia |
| ADR-003-b | docs/adrs/ADR-003-autenticacao-hmac-sha256-secret-por-endpoint.md | Decisão | Secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| ADR-003-c | docs/adrs/ADR-003-autenticacao-hmac-sha256-secret-por-endpoint.md | Decisão | URL https obrigatória via Zod | TRANSCRICAO | [09:23] Sofia |
| ADR-003-d | docs/adrs/ADR-003-autenticacao-hmac-sha256-secret-por-endpoint.md | Restrição | Lista redact do logger precisará incluir secrets | CODIGO | src/shared/logger/index.ts |
| ADR-004 | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id UUID para dedup | TRANSCRICAO | [09:26] Larissa |
| ADR-004-a | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Trade-off | Responsabilidade de dedup passa ao cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-004-b | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Restrição | Ordering só por order_id e single-worker | TRANSCRICAO | [09:13] Larissa |
| ADR-004-c | docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md | Restrição | Convenção de ids UUID Char(36) do schema | CODIGO | prisma/schema.prisma |
| ADR-005 | docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md | Decisão | Worker em polling de 2 s | TRANSCRICAO | [09:10] Larissa |
| ADR-005-a | docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md | Decisão | Processo separado; src/worker.ts e npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-005-b | docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md | Decisão | PrismaClient separado, mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| ADR-005-c | docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md | Restrição | MySQL sem listener tipo NOTIFY/LISTEN | TRANSCRICAO | [09:09] Diego |
| ADR-005-d | docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md | Restrição | Entry-point atual src/server.ts, sem worker | CODIGO | src/server.ts |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Reuso máximo de AppError, Pino, middleware, módulos, Zod | TRANSCRICAO | [09:30] Larissa |
| ADR-006-a | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Módulo src/modules/webhooks com a estrutura padrão | TRANSCRICAO | [09:27] Bruno |
| ADR-006-b | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Prefixo WEBHOOK_ nos códigos de erro | TRANSCRICAO | [09:29] Larissa |
| ADR-006-c | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | publishWebhookEvent(tx, ...) recebe o tx, sem injetar repository | TRANSCRICAO | [09:41] Diego |
| ADR-006-d | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | Hierarquia AppError e subclasses de erro | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-e | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | Classe base AppError(message, statusCode, errorCode) | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-f | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | Middleware de erro central trata AppError, Zod e Prisma | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-g | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | requireRole só é usado hoje em user.routes.ts | CODIGO | src/modules/users/user.routes.ts |
| ADR-006-h | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | Wiring de módulos em buildControllers | CODIGO | src/app.ts |
| ADR-006-i | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Restrição | Montagem de rotas em buildApiRouter | CODIGO | src/routes/index.ts |
| ADR-007 | docs/adrs/ADR-007-payload-snapshot-e-filtro-de-eventos-na-insercao.md | Decisão | Payload renderizado (snapshot) na inserção | TRANSCRICAO | [09:52] Diego |
| ADR-007-a | docs/adrs/ADR-007-payload-snapshot-e-filtro-de-eventos-na-insercao.md | Decisão | Filtro de status aplicado na inserção da outbox | TRANSCRICAO | [09:34] Bruno |
| ADR-007-b | docs/adrs/ADR-007-payload-snapshot-e-filtro-de-eventos-na-insercao.md | Decisão | Truncar payload descartado; erro | TRANSCRICAO | [09:23] Sofia |
| ADR-007-c | docs/adrs/ADR-007-payload-snapshot-e-filtro-de-eventos-na-insercao.md | Restrição | Valores de OrderStatus usados em from/to_status | CODIGO | src/modules/orders/order.status.ts |
| FDD-CTX-01 | docs/FDD.md | Restrição | changeStatus em $transaction (L126-179) | CODIGO | src/modules/orders/order.service.ts |
| FDD-FLUXO-01 | docs/FDD.md | Decisão | Insert na outbox dentro da transação; rollback se falhar | TRANSCRICAO | [09:40] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Decisão | Função publishWebhookEvent(tx, order, from, to) | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Decisão | Worker faz polling a cada 2 s dos pendentes mais antigos | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Restrição | Ordenação por created_at; só por order_id | TRANSCRICAO | [09:12] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Decisão | Retry com backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-06 | docs/FDD.md | Decisão | DLQ e replay por endpoint admin | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-07 | docs/FDD.md | Decisão | Filtro por status na inserção | TRANSCRICAO | [09:34] Diego |
| FDD-DADOS-01 | docs/FDD.md | Decisão | Tabela webhook_outbox com status e created_at indexados | TRANSCRICAO | [09:08] Diego |
| FDD-DADOS-02 | docs/FDD.md | Decisão | Tabela webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-03 | docs/FDD.md | Restrição | Tabela de config guarda url, secret, customer_id e ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-04 | docs/FDD.md | Restrição | Convenções do schema: UUID Char(36), @@map snake_case | CODIGO | prisma/schema.prisma |
| FDD-CONTRATO-01 | docs/FDD.md | Requisito Funcional | POST /webhooks: url, status, secret devolvida na criação | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Requisito Funcional | GET /webhooks (listar) e PATCH/DELETE | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Requisito Funcional | GET /webhooks/:id/deliveries, últimos 100 | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-04 | docs/FDD.md | Requisito Funcional | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-05 | docs/FDD.md | Requisito Funcional | CRUD aberto a qualquer role autenticada | TRANSCRICAO | [09:37] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Requisito Funcional | Payload JSON e campos do evento | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-07 | docs/FDD.md | Requisito Funcional | Headers de saída | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Restrição | Formato de erro {error:{code,message,details}} existente | CODIGO | src/middlewares/error.middleware.ts |
| FDD-CONTRATO-09 | docs/FDD.md | Restrição | Paginação via paginated() | CODIGO | src/shared/http/response.ts |
| FDD-ERRO-01 | docs/FDD.md | Decisão | WEBHOOK_NOT_FOUND, WEBHOOK_INVALID_URL, WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Decisão | Prefixo WEBHOOK_ para todo o módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-03 | docs/FDD.md | Restrição | WEBHOOK_PAYLOAD_TOO_LARGE decorre do limite de 64 KB | TRANSCRICAO | [09:24] Larissa |
| FDD-RES-01 | docs/FDD.md | Requisito Não Funcional | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Decisão | Retry com teto e DLQ em vez de retry infinito | TRANSCRICAO | [09:15] Diego |
| FDD-OBS-01 | docs/FDD.md | Decisão | Logger Pino existente | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Requisito Não Funcional | Replay registra quem executou | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-03 | docs/FDD.md | Restrição | Logger pino com eventos em snake_case | CODIGO | src/server.ts |
| FDD-OBS-04 | docs/FDD.md | Restrição | requestId já gerado pelo request-logger | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-INT-01 | docs/FDD.md | Restrição | Ponto de inserção após orderStatusHistory.create no changeStatus | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Restrição | Máquina de estados mantida, sem alteração | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Restrição | AppError e classes http-errors reutilizadas | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-04 | docs/FDD.md | Restrição | authenticate/requireRole | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Restrição | Middleware validate (Zod) | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Restrição | Registro do módulo em buildControllers | CODIGO | src/app.ts |
| FDD-INT-07 | docs/FDD.md | Restrição | Registro de rotas em buildApiRouter | CODIGO | src/routes/index.ts |
| FDD-INT-08 | docs/FDD.md | Restrição | worker.ts espelha bootstrap/shutdown de server.ts | CODIGO | src/server.ts |
| FDD-INT-09 | docs/FDD.md | Restrição | Novas variáveis no envSchema | CODIGO | src/config/env.ts |
| FDD-INT-10 | docs/FDD.md | Restrição | Limpeza das novas tabelas nos testes | CODIGO | tests/setup.ts |
| FDD-INT-11 | docs/FDD.md | Restrição | Novo script npm run worker | CODIGO | package.json |
| FDD-INT-12 | docs/FDD.md | Decisão | Entry-point src/worker.ts e script npm run worker | TRANSCRICAO | [09:11] Larissa |
| FDD-RISCO-R6 | docs/FDD.md | Risco | Estoque lido e gravado sem lock em changeStatus | CODIGO | src/modules/orders/order.service.ts |
| FDD-RISCO-R4 | docs/FDD.md | Risco | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-01 | docs/FDD.md | Restrição | Sem Redis; nenhuma infra nova | TRANSCRICAO | [09:07] Diego |
| FDD-DEP-02 | docs/FDD.md | Restrição | Ids em UUID | TRANSCRICAO | [09:51] Larissa |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Notificar em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Janela de ~15 h de retentativas | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Atender os três clientes solicitantes | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Nenhuma mudança de status sem o evento correspondente | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-05 | docs/PRD.md | Restrição | Prazo: 3 sprints incluindo revisão de segurança | TRANSCRICAO | [09:46] Larissa |
| PRD-RISK-01 | docs/PRD.md | Risco | Perder a Atlas por prazo (fim do trimestre) | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | docs/PRD.md | Risco | Cliente processa evento duplicado | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-03 | docs/PRD.md | Risco | Vazamento de secret de um cliente | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-04 | docs/PRD.md | Risco | Worker único acumula eventos ou cai | TRANSCRICAO | [09:11] Diego |
| PRD-RISK-05 | docs/PRD.md | Risco | Rajada de eventos sobre o cliente | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-06 | docs/PRD.md | Risco | Latência ou falha em changeStatus | TRANSCRICAO | [09:04] Bruno |
| PRD-RISK-07 | docs/PRD.md | Risco | Ordem por pedido se perde com retentativa | TRANSCRICAO | [09:12] Diego |
| PRD-RISK-08 | docs/PRD.md | Risco | Cadastro público aceita role ADMIN e contorna a restrição do replay | CODIGO | src/modules/auth/auth.schemas.ts |
| PRD-RISK-09 | docs/PRD.md | Risco | Usuário não é vinculado a cliente; CRUD aberto | CODIGO | prisma/schema.prisma |
| PRD-DEP-01 | docs/PRD.md | Dependência | changeStatus, MySQL e Prisma existentes | CODIGO | src/modules/orders/order.service.ts |
| PRD-DEP-02 | docs/PRD.md | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-03 | docs/PRD.md | Dependência | Documentação no portal a cargo de Marcos | TRANSCRICAO | [09:40] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Marcos atualiza os clientes | TRANSCRICAO | [09:49] Marcos |
| PRD-CA-01 | docs/PRD.md | Critério de aceite | Evento SHIPPED assinado em menos de 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-02 | docs/PRD.md | Critério de aceite | Status não assinado não gera envio | TRANSCRICAO | [09:34] Bruno |
| PRD-CA-03 | docs/PRD.md | Critério de aceite | Falha ao gravar o evento reverte o status | TRANSCRICAO | [09:40] Bruno |
| PRD-CA-04 | docs/PRD.md | Critério de aceite | Retentativas com backoff e DLQ | TRANSCRICAO | [09:17] Larissa |
| PRD-CA-05 | docs/PRD.md | Critério de aceite | Replay só por ADMIN, com registro do executor | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-06 | docs/PRD.md | Critério de aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-07 | docs/PRD.md | Critério de aceite | Secret anterior válida por 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-08 | docs/PRD.md | Critério de aceite | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-09 | docs/PRD.md | Critério de aceite | Payload acima de 64 KB não é enviado | TRANSCRICAO | [09:24] Larissa |
| PRD-TEST-01 | docs/PRD.md | Teste | Integração com vitest e supertest no padrão existente | CODIGO | tests/orders.test.ts |
| PRD-TEST-03 | docs/PRD.md | Teste | Revisão de segurança de HMAC e geração de secret | TRANSCRICAO | [09:46] Sofia |
| PRD-TEST-05 | docs/PRD.md | Teste | Suíte existente continua verde | CODIGO | tests/orders.test.ts |
| RFC-ALT-04a | docs/RFC.md | Alternativa | Retry indefinido deixa evento pendurado | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-04b | docs/RFC.md | Alternativa | 3 tentativas é pouco | TRANSCRICAO | [09:16] Diego |
| RFC-OPEN-01 | docs/RFC.md | Questão em aberto | Rate limiting de saída | TRANSCRICAO | [09:39] Larissa |
| RFC-OPEN-02 | docs/RFC.md | Questão em aberto | Multi-worker e ordem sob retry | TRANSCRICAO | [09:13] Diego |
| RFC-OPEN-03 | docs/RFC.md | Questão em aberto | Rotação de secret: detalhes não fechados | TRANSCRICAO | [09:21] Sofia |
| RFC-OPEN-04 | docs/RFC.md | Questão em aberto | Armazenamento da secret e formato da assinatura | TRANSCRICAO | [09:20] Sofia |
| RFC-OPEN-05 | docs/RFC.md | Questão em aberto | Nome do arquivo de processamento do worker | TRANSCRICAO | [09:28] Bruno |
| RFC-OPEN-06 | docs/RFC.md | Questão em aberto | customer_id por body ou path | TRANSCRICAO | [09:32] Larissa |
| RFC-OPEN-07 | docs/RFC.md | Questão em aberto | Marcos ainda confirma o prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| RFC-OPEN-08 | docs/RFC.md | Questão em aberto | Código de erro para URL http | TRANSCRICAO | [09:23] Sofia |
| RFC-RISK-01 | docs/RFC.md | Risco | Insert na outbox alonga a transação | TRANSCRICAO | [09:04] Bruno |
| RFC-RISK-02 | docs/RFC.md | Risco | Duplicidade de eventos | TRANSCRICAO | [09:24] Diego |
| RFC-RISK-03 | docs/RFC.md | Risco | Vazamento de secret | TRANSCRICAO | [09:22] Diego |
| RFC-RISK-04 | docs/RFC.md | Risco | Worker único é ponto de falha | TRANSCRICAO | [09:11] Diego |
| RFC-RISK-05 | docs/RFC.md | Risco | Prazo | TRANSCRICAO | [09:45] Marcos |
| RFC-RISK-06 | docs/RFC.md | Risco | Controle de acesso existente insuficiente | CODIGO | src/modules/auth/auth.routes.ts |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | Evento na mesma transação | TRANSCRICAO | [09:06] Diego |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | Entrega HTTPS assinada com HMAC-SHA256 | TRANSCRICAO | [09:20] Sofia |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | At-least-once com X-Event-Id | TRANSCRICAO | [09:25] Diego |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | Retry com backoff e DLQ | TRANSCRICAO | [09:17] Larissa |
| FDD-OBJ-05 | docs/FDD.md | Objetivo | Reuso dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| FDD-OBJ-06 | docs/FDD.md | Restrição | Máquina de estados inalterada | CODIGO | src/modules/orders/order.status.ts |
| FDD-CA-02 | docs/FDD.md | Critério de aceite | Rollback não deixa linha na outbox | TRANSCRICAO | [09:06] Diego |
| FDD-CA-03 | docs/FDD.md | Critério de aceite | Falha no insert reverte o status | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-04 | docs/FDD.md | Critério de aceite | Headers de entrega | TRANSCRICAO | [09:44] Diego |
| FDD-CA-05 | docs/FDD.md | Critério de aceite | http recusado com VALIDATION_ERROR | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-CA-06 | docs/FDD.md | Critério de aceite | Backoff e envio para a DLQ | TRANSCRICAO | [09:17] Diego |
| FDD-CA-08 | docs/FDD.md | Critério de aceite | Duas secrets verificáveis por 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-09 | docs/FDD.md | Critério de aceite | Menos de 10 s no caminho feliz | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-10 | docs/FDD.md | Critério de aceite | Payload acima de 64 KB não enviado | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-11 | docs/FDD.md | Critério de aceite | Suíte existente verde | CODIGO | tests/orders.test.ts |
| FDD-RISCO-R1 | docs/FDD.md | Risco | Transação de changeStatus mais longa | TRANSCRICAO | [09:04] Bruno |
| FDD-RISCO-R2 | docs/FDD.md | Risco | Worker único trava | TRANSCRICAO | [09:11] Diego |
| FDD-RISCO-R3 | docs/FDD.md | Risco | Payload grande bloqueia mudança de status | TRANSCRICAO | [09:23] Sofia |
| FDD-RISCO-R5 | docs/FDD.md | Risco | Cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| FDD-RISCO-R7 | docs/FDD.md | Risco | Prazo | TRANSCRICAO | [09:00] Marcos |
| FDD-RISCO-R8 | docs/FDD.md | Risco | Endpoint lento atrasa os demais | TRANSCRICAO | [09:42] Diego |
| FDD-RISCO-R9 | docs/FDD.md | Risco | Cadastro público aceita ADMIN | CODIGO | src/modules/auth/auth.routes.ts |
| FDD-RISCO-R10 | docs/FDD.md | Risco | Usuário sem vínculo com cliente | CODIGO | prisma/schema.prisma |
| RFC-OPEN-09 | docs/RFC.md | Questão em aberto | Contagem: 5 tentativas com ou sem o envio inicial | TRANSCRICAO | [09:48] Larissa |

## Itens marcados "Proposta" nos documentos (sem fala correspondente)

Estes itens são detalhamento de implementação, derivados das decisões acima, e devem ser validados na revisão.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-PROP-01 | docs/FDD.md | Proposta | Tabelas webhook_endpoints e webhook_deliveries (nomes e colunas) | TRANSCRICAO | [09:21] Bruno (derivado: tabela de config) e [09:34] Marcos (derivado: deliveries) |
| FDD-PROP-02 | docs/FDD.md | Proposta | Mecanismo de claim de linhas "processando" e recuperação de órfãs | TRANSCRICAO | [09:08] Diego (derivado: status processando) |
| FDD-PROP-03 | docs/FDD.md | Proposta | POST /webhooks/:id/rotate-secret como path de rotação | TRANSCRICAO | [09:21] Sofia (derivado: endpoint de rotação) |
| FDD-PROP-04 | docs/FDD.md | Proposta | Códigos WEBHOOK_DEAD_LETTER_NOT_FOUND, REPLAY_NOT_ALLOWED, DELIVERY_TIMEOUT, DELIVERY_FAILED, RETRIES_EXHAUSTED | TRANSCRICAO | [09:28] Bruno (derivado: padrão de códigos, "etc.") |
| FDD-PROP-05 | docs/FDD.md | Proposta | Sucesso = HTTP 2xx; leitura "envio inicial + 5 retentativas" | TRANSCRICAO | [09:17] Diego (derivado: 5 intervalos) |
| FDD-PROP-06 | docs/FDD.md | Proposta | Eventos de log e métricas listados | CODIGO | src/server.ts (padrão logger.info com evento em snake_case) |
| FDD-PROP-07 | docs/FDD.md | Proposta | Duas assinaturas no grace e formato sha256=hex | TRANSCRICAO | [09:21] Sofia (derivado: grace de 24 h) |
| FDD-PROP-08 | docs/FDD.md | Proposta | Relações, cascade e destino de eventos de endpoint removido | CODIGO | src/modules/customers/customer.repository.ts (derivado: exclusão física) |
| FDD-PROP-09 | docs/FDD.md | Proposta | Máquina de estados da outbox e concorrência dentro do worker | TRANSCRICAO | [09:08] Diego (derivado: status da tabela) |
| FDD-PROP-10 | docs/FDD.md | Proposta | Replay preserva event_id, zera attempts e retorna 202/409 | TRANSCRICAO | [09:18] Diego (derivado: replay) |
| FDD-PROP-11 | docs/FDD.md | Proposta | Não seguir redirects | TRANSCRICAO | [09:23] Sofia (derivado: https obrigatório) |
| FDD-PROP-12 | docs/FDD.md | Proposta | Uma linha e um event_id por endpoint; PENDING recusado no cadastro | CODIGO | src/modules/orders/order.status.ts (derivado) |
| FDD-PROP-13 | docs/FDD.md | Proposta | Prefixo whsec_, secret omitida no GET, script start:worker | TRANSCRICAO | [09:31] Marcos (derivado: secret na criação) |
| PRD-TEST-04 | docs/PRD.md | Proposta | Medir latência com um cliente antes de liberar aos demais | TRANSCRICAO | [09:02] Marcos (derivado: meta de 10 s) |
| RFC-RISK-07 | docs/RFC.md | Proposta | Risco de SSRF por URL interna (não discutido) | TRANSCRICAO | [09:34] Marcos (derivado: histórico expõe a resposta) |
| FDD-RISCO-R11 | docs/FDD.md | Proposta | Risco de SSRF por URL interna (não discutido) | TRANSCRICAO | [09:34] Marcos (derivado: histórico expõe a resposta) |
| PRD-TEST-02 | docs/PRD.md | Proposta | Testes do worker: falhas, backoff, assinatura e dedup | TRANSCRICAO | [09:17] Larissa (derivado: política de retry) |
| FDD-CA-01 | docs/FDD.md | Proposta | Uma linha na outbox por endpoint interessado | TRANSCRICAO | [09:34] Bruno (derivado: filtro na inserção) |
| FDD-CA-07 | docs/FDD.md | Proposta | Replay ADMIN mantém o event_id e barra duplicado com 409 | TRANSCRICAO | [09:36] Sofia (derivado: replay por ADMIN com registro) |
