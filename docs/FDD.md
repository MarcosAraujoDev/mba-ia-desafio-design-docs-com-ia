# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Status** | Rascunho para revisão |
| **Data** | 2026-12-14 |
| **Relacionados** | [PRD](PRD.md) · [RFC](RFC.md) · [ADRs](adrs/) · [TRACKER](TRACKER.md) |

> **Convenção de origem.** Itens com citação `[09:xx] Nome` foram decididos/ditos na reunião. Itens marcados **(proposta FDD)** são detalhamento de implementação derivado das decisões, sem fala explícita correspondente; precisam de confirmação na revisão. Arquivos marcados **(a criar)** não existem hoje.

## 1. Contexto e motivação técnica

O OMS (Express 4 + Prisma 5 + MySQL 8, ESM) não possui eventos, filas, worker, cliente HTTP de saída nem assinatura HMAC. `changeStatus` (`src/modules/orders/order.service.ts`, L126–179) executa em um único `prisma.$transaction`: valida a transição, debita/repõe estoque, faz `tx.order.update` e grava `tx.orderStatusHistory.create`. Clientes B2B hoje fazem polling em `GET /orders` (`[09:00] Marcos`). A feature entrega notificações push com latência < 10 s (`[09:02] Marcos`), de forma atômica com a mudança de status e sem I/O externo dentro da transação (`[09:04] Bruno`).

## 2. Objetivos técnicos

1. Gerar um evento por (mudança de status × endpoint interessado) **na mesma transação** de `changeStatus` (ADR-001).
2. Entregar via HTTPS POST assinado com HMAC-SHA256 em até ~2 s + tempo de rede no caminho feliz (ADR-003, ADR-005).
3. Garantir at-least-once com `X-Event-Id` (ADR-004).
4. Retry com backoff 1m/5m/30m/2h/12h e DLQ com replay admin (ADR-002).
5. Reutilizar o padrão de módulos, erros, logger e RBAC existentes (ADR-006).
6. Não alterar a máquina de estados (`src/modules/orders/order.status.ts`) nem o comportamento de estoque.

## 3. Escopo e exclusões

**Dentro:** CRUD de endpoints de webhook; geração de evento `order.status_changed`; worker de entrega; retry/DLQ; replay admin; rotação de secret; histórico de entregas (últimos 100).

**Fora (descartado ou adiado):** envio de e-mail ao cliente (`[09:37] Larissa`); dashboard visual (`[09:40] Larissa`); ordering global e múltiplos workers (`[09:13] Diego`, `[09:14] Marcos`); arquivamento de entregues após ~30 dias (`[09:08] Diego`); rate limiting de saída (`[09:38]`–`[09:39]`, em aberto); webhooks inbound (`[09:02]`–`[09:03]`); endurecimento da role do CRUD (`[09:37] Sofia`); eventos além de `order.status_changed` (nenhum outro foi citado).

## 4. Modelo de dados (proposta FDD)

Convenções herdadas de `prisma/schema.prisma`: id `String @id @default(uuid()) @db.Char(36)`, `@@map` snake_case, `createdAt`/`updatedAt`, índices por FK e por campo de filtro. Nomes `webhook_outbox` e `webhook_dead_letter` vêm da reunião (`[09:08]`, `[09:18]`); os demais são propostos.

| Tabela | Campos principais |
|---|---|
| `webhook_endpoints` (proposta) | `id`, `customer_id` (FK `customers`), `url`, `secret`, `previous_secret`, `previous_secret_expires_at`, `events` (lista de `OrderStatus`), `active`, `created_at`, `updated_at` |
| `webhook_outbox` | `id` (UUID = `event_id`), `endpoint_id`, `order_id`, `payload` (JSON snapshot), `status` (`pendente`/`processando`/`falhou`/`entregue`), `attempts`, `next_attempt_at`, `created_at`; índices em `status` e `created_at` (`[09:08]`) |
| `webhook_dead_letter` | `id`, `outbox_event_id`, `endpoint_id`, `payload`, `failure_reason`, `failed_at` (`[09:18]`) |
| `webhook_deliveries` (proposta) | `id`, `endpoint_id`, `event_id`, `success`, `status_code`, `response_body`, `duration_ms`, `payload`, `created_at` — atende "sucesso/falha, payload, response e tempo de resposta" (`[09:34] Marcos`) |

Tarefas de schema ficam em nova migration Prisma; **não** são feitas neste desafio (entrega documental).

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox

```mermaid
sequenceDiagram
    participant API as PATCH orders status
    participant OS as OrderService
    participant DB as MySQL
    API->>OS: changeStatus(id, toStatus, userId, reason)
    OS->>DB: BEGIN
    OS->>DB: update orders, history, estoque
    OS->>OS: publishWebhookEvent(tx, order, from, to)
    OS->>DB: SELECT endpoints ativos do customer que ouvem toStatus
    opt existe endpoint interessado
        OS->>DB: INSERT webhook_outbox com payload snapshot
    end
    OS->>DB: COMMIT
```

Regras:
- `publishWebhookEvent(tx, order, fromStatus, toStatus)` recebe o **tx client** (tipo `TxClient = Prisma.TransactionClient`, `order.service.ts` L24) e é função "pura", sem injetar repository (`[09:41] Bruno`, `[09:41] Diego`).
- Chamada após `tx.orderStatusHistory.create` (L159–167) e antes do recarregamento do pedido (L169).
- Filtro por status na inserção; sem endpoint interessado, nada é gravado (`[09:34]`).
- Payload montado e gravado na inserção (snapshot — `[09:52]`). Se `> 64 KB`, a operação falha com `WEBHOOK_PAYLOAD_TOO_LARGE` (proposta de código; limite em `[09:23]`–`[09:24]`). Como a falha ocorre na transação, ver Risco R3 sobre o efeito na mudança de status.
- Falha no insert ⇒ rollback de toda a mudança de status (`[09:40] Bruno`).

### 5.2 Processamento pelo worker

```mermaid
sequenceDiagram
    participant W as Worker src/worker.ts
    participant DB as MySQL
    participant C as Endpoint do cliente
    loop a cada 2 segundos
        W->>DB: seleciona pendentes vencidos, mais antigos, em batch
        W->>DB: marca como processando
        W->>C: POST url com headers e corpo assinado, timeout 10s
        alt resposta 2xx
            W->>DB: status entregue, grava delivery
        else falha ou timeout
            W->>DB: incrementa attempts, agenda next_attempt_at
        end
    end
```

- Entry-point `src/worker.ts` **(a criar)**, ao lado de `src/server.ts`; script `npm run worker` (`[09:11] Larissa`). Instancia **PrismaClient próprio** com a mesma `DATABASE_URL` (`[09:29]`–`[09:30]`).
- Intervalo de polling: 2 s (`[09:09]`–`[09:10]`). Batch pequeno (`[09:08] Diego`); tamanho exato **(proposta FDD: configurável por env)**.
- Ordenação por `created_at`; ordering garantido só por `order_id` e só com um worker (`[09:12]`–`[09:13]`).
- *Claim* de linhas: a reunião prevê o status `processando` mas não o mecanismo; **(proposta FDD)** `UPDATE ... SET status='processando'` condicional sobre pendentes e recuperação de linhas `processando` órfãs após timeout do worker. Com worker único não há concorrência; `FOR UPDATE SKIP LOCKED` fica como evolução (questão aberta de escala).
- Considera-se sucesso resposta HTTP 2xx **(proposta FDD)**; timeout de 10 s conta como falha (`[09:42] Diego`).
- Shutdown gracioso espelhando `src/server.ts` (SIGINT/SIGTERM + `prisma.$disconnect`).

### 5.3 Retry

Tentativa *n* falha ⇒ `status=pendente`, `next_attempt_at = agora + backoff[n]`, com `backoff = [1 min, 5 min, 30 min, 2 h, 12 h]` (`[09:17] Larissa`). Total: 5 tentativas; soma dos intervalos ≈ 14h36 ("quase 15 horas" — `[09:17] Diego`).

> Interpretação a confirmar na revisão: se "5 tentativas" inclui o envio inicial e os intervalos são entre elas, ou se são 5 *retries* após o primeiro envio. A transcrição lista 5 intervalos; este FDD adota **1 envio inicial + 5 retries nos intervalos listados** como leitura literal dos 5 intervalos **(proposta FDD)**.

### 5.4 DLQ e replay

- Esgotado o retry: insere em `webhook_dead_letter` (payload, motivo, timestamp) e remove/encerra a linha da outbox na mesma transação (`[09:18] Diego`).
- `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (role `ADMIN`) recoloca o evento na outbox como `pendente` (`[09:18]`, `[09:36]`), registrando em log `userId` do executor (`[09:36] Sofia`).

## 6. Contratos públicos

Prefixo `/api/v1` (montado em `src/app.ts`). Todas as rotas exigem `authenticate`; erro no formato existente `{ "error": { "code", "message", "details?" } }` (`src/middlewares/error.middleware.ts`). Paths além de `POST/PATCH/DELETE/GET /webhooks`, `GET /webhooks/:id/deliveries` e o replay são **propostas FDD** (`[09:31]`–`[09:35]`).

### 6.1 `POST /webhooks` — cadastrar endpoint
Autorização: qualquer role autenticada (`[09:36]`–`[09:37]`). `customer_id` vem no body (a premissa "JWT" foi corrigida em `[09:32] Larissa`; body vs path segue em aberto).

Request:
```json
{
  "customerId": "6f1b2c3e-0000-4000-8000-000000000001",
  "url": "https://erp.cliente.com.br/hooks/oms",
  "events": ["SHIPPED", "DELIVERED"]
}
```
Response `201`:
```json
{
  "id": "0a9d4e52-1111-4222-8333-444455556666",
  "customerId": "6f1b2c3e-0000-4000-8000-000000000001",
  "url": "https://erp.cliente.com.br/hooks/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_exemplo_exibido_somente_na_criacao"
}
```
Status: `201`; `400 VALIDATION_ERROR`/`WEBHOOK_INVALID_URL` (http não aceito); `404` customer inexistente; `401`.

### 6.2 `GET /webhooks?customerId=...` — listar
Response `200`: `{ "data": [ { "id": "...", "url": "...", "events": ["SHIPPED"], "active": true } ], "pagination": { ... } }` (usa `paginated()` de `src/shared/http/response.ts`). A `secret` **não** é retornada.

### 6.3 `PATCH /webhooks/:id` — editar
Request: `{ "url": "https://novo.cliente.com.br/hooks", "events": ["DELIVERED"], "active": true }`. Response `200` com o recurso. Status: `200`, `400`, `404 WEBHOOK_NOT_FOUND`.

### 6.4 `DELETE /webhooks/:id` — remover
Response `204`. Status: `204`, `404 WEBHOOK_NOT_FOUND`.

### 6.5 `GET /webhooks/:id/deliveries` — histórico
Últimos 100 (`[09:34] Marcos`). Response `200`:
```json
{
  "data": [
    {
      "eventId": "b7c1e0aa-2222-4333-8444-555566667777",
      "success": false,
      "statusCode": 503,
      "durationMs": 1240,
      "responseBody": "Service Unavailable",
      "payload": { "event_type": "order.status_changed" },
      "createdAt": "2026-12-14T12:00:00.000Z"
    }
  ]
}
```
Status: `200`, `404 WEBHOOK_NOT_FOUND`.

### 6.6 `POST /webhooks/:id/rotate-secret` — rotacionar secret (path proposta FDD)
Response `200`: `{ "secret": "whsec_nova_exibida_uma_vez", "previousSecretValidUntil": "2026-12-15T12:00:00.000Z" }`. A secret anterior segue válida por 24 h (`[09:21] Sofia`).

### 6.7 `POST /admin/webhooks/dead-letter/:id/replay` — reprocessar DLQ
Role `ADMIN` (`requireRole`). Response `202`: `{ "eventId": "...", "status": "pendente" }`. Status: `202`, `401`, `403`, `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.

### 6.8 Requisição enviada ao cliente (contrato de saída)
```http
POST /hooks/oms HTTP/1.1
Content-Type: application/json
X-Event-Id: b7c1e0aa-2222-4333-8444-555566667777
X-Webhook-Id: 0a9d4e52-1111-4222-8333-444455556666
X-Timestamp: 2026-12-14T12:00:00Z
X-Signature: <HMAC-SHA256 do corpo>
```
```json
{
  "event_id": "b7c1e0aa-2222-4333-8444-555566667777",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-14T12:00:00Z",
  "order_id": "…",
  "order_number": "ORD-000001",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "…",
  "total_cents": 15990
}
```
Sem lista de itens (o cliente consulta `GET /orders/:id` — `[09:43] Diego`). Headers: `[09:44]`–`[09:45]`. Formato exato do `X-Signature` (prefixo/encoding) **não definido** na reunião.

## 7. Matriz de erros

Prefixo `WEBHOOK_` (`[09:28] Bruno`, `[09:29] Larissa`). Citados na reunião: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` ("etc."). Os demais são **propostas FDD**. Implementar como subclasses de `AppError` (`src/shared/errors/app-error.ts`), no estilo de `http-errors.ts`.

| Código | HTTP | Quando | Origem |
|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | Endpoint inexistente | Reunião |
| `WEBHOOK_INVALID_URL` | 400 | URL inválida ou não-https | Reunião (uso para http: inferido) |
| `WEBHOOK_SECRET_REQUIRED` | 400/422 | Secret ausente onde exigida | Reunião |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Payload > 64 KB | Proposta (limite: `[09:23]`) |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Replay de id inexistente | Proposta |
| `WEBHOOK_REPLAY_NOT_ALLOWED` | 409 | Evento já reprocessado | Proposta |
| `WEBHOOK_DELIVERY_TIMEOUT` | — (interno) | Sem resposta em 10 s | Proposta (timeout: `[09:42]`) |
| `WEBHOOK_DELIVERY_FAILED` | — (interno) | Resposta não-2xx ou erro de rede | Proposta |
| `WEBHOOK_RETRIES_EXHAUSTED` | — (interno) | 5 tentativas esgotadas → DLQ | Proposta (`[09:17]`) |

Códigos "internos" são gravados como motivo em deliveries/DLQ, não retornados por HTTP.

## 8. Estratégias de resiliência

| Aspecto | Estratégia |
|---|---|
| Timeout | 10 s por chamada (`[09:42]`) |
| Retry | 5 tentativas, backoff 1m/5m/30m/2h/12h (`[09:17]`) |
| Fallback | DLQ + replay manual (`[09:18]`); sem fallback para outro canal |
| Atomicidade | Evento e mudança de status na mesma transação; rollback conjunto (`[09:40]`) |
| Duplicidade | At-least-once + `X-Event-Id` (`[09:24]`–`[09:25]`) |
| Crash do worker | Eventos persistem na outbox; worker é processo separado (`[09:11]`); recuperação de `processando` órfão (proposta) |
| Retry de replay | Replay recoloca como `pendente`, reiniciando o ciclo |
| Backpressure | Não há rate limit de saída nesta fase (`[09:38]`–`[09:39]`) |

## 9. Observabilidade

A reunião só decidiu o uso do logger Pino existente (`[09:29] Bruno`); métricas e tracing abaixo são **propostas FDD**.

- **Logs** (Pino, padrão `logger.info({...}, 'snake_case_event')`): `webhook_event_enqueued`, `webhook_delivery_succeeded`, `webhook_delivery_failed`, `webhook_moved_to_dlq`, `webhook_replay_requested` (com `userId`, `[09:36] Sofia`). Campos: `eventId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `durationMs`. Adicionar `*.secret` ao `redact` em `src/shared/logger/index.ts` e **nunca** logar secret/assinatura.
- **Métricas** (contadores/histogramas): eventos enfileirados, entregas por resultado, tentativas, tamanho da DLQ, idade do evento pendente mais antigo, latência de entrega (alvo < 10 s — `[09:02]`). O projeto não tem lib de métricas; exposição fica a definir (no mínimo, derivar de logs/consultas SQL).
- **Tracing:** não existe tracing hoje (só `requestId` em `src/middlewares/request-logger.middleware.ts`). Propagar `eventId` como correlation id entre o log da API (via `requestId`), a outbox e o worker.

## 10. Integração com o sistema existente

| Arquivo (real) | Como o módulo de webhooks se integra |
|---|---|
| `src/modules/orders/order.service.ts` | `changeStatus` (L126–179) chama `publishWebhookEvent(tx, order, from, to)` dentro do `$transaction`, após `tx.orderStatusHistory.create` (L159–167); usa o `TxClient` já tipado (L24). Rollback por `InsufficientStockError`/qualquer falha descarta o evento. |
| `src/modules/orders/order.status.ts` | Fonte dos valores válidos de `OrderStatus` usados no filtro `events` e nos campos `from_status`/`to_status`; **não modificado**. |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Novas classes `Webhook*Error` estendem `AppError`/seguem o estilo de `NotFoundError`/`ValidationError`; reutiliza `NotFoundError` quando aplicável; export via `src/shared/errors/index.ts`. |
| `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas; `requireRole('ADMIN')` no replay (`[09:36]`). Hoje `requireRole` só é usado em `src/modules/users/user.routes.ts`. |
| `src/middlewares/validate.middleware.ts` e `error.middleware.ts` | Schemas Zod de body/params/query; erro padronizado `{error:{code,message,details}}` já tratado. |
| `src/app.ts` e `src/routes/index.ts` | Registro do módulo em `buildControllers`, no tipo `Controllers` e em `buildApiRouter`. |
| `src/server.ts` e `src/worker.ts` **(a criar)** | `worker.ts` espelha o bootstrap/shutdown de `server.ts`, sem subir Express; `buildApp` não inicia o worker (facilita testes). |
| `src/config/env.ts` | Novas variáveis (intervalo de polling, tamanho de batch, timeout, nº de tentativas) validadas no `envSchema`; atualizar `.env.example`. |
| `src/shared/logger/index.ts` | Reuso do singleton `logger`; ampliar `redact` para secrets. |
| `prisma/schema.prisma` | Novos models seguindo as convenções; relação com `Customer` e `Order`. |
| `package.json` | Novo script `worker` (ex.: `tsx --env-file=.env src/worker.ts`) e `start:worker` para produção. |
| `tests/setup.ts` e `tests/helpers/factories.ts` | Incluir as novas tabelas na limpeza (antes das tabelas pai) e factories de endpoint de webhook. |

## 11. Dependências e compatibilidade

- Sem novas dependências obrigatórias: `fetch` nativo (engines `node >= 20`) e `node:crypto` para HMAC; `uuid` e `zod` já existem em `package.json`.
- Sem nova infraestrutura (sem Redis — `[09:07]`). `docker-compose.yml` segue só com MySQL.
- **Compatibilidade:** nenhuma API existente muda de contrato; `PATCH /orders/:id/status` mantém request/response. Efeito colateral: latência da transação ligeiramente maior e nova possibilidade de falha ao inserir na outbox.
- Ids UUID (`[09:51]`).

## 12. Critérios de aceite técnicos

1. Mudança de status gera exatamente 1 linha na outbox por endpoint ativo que ouve o status; nenhuma se nenhum ouve.
2. Rollback de `changeStatus` (ex.: estoque insuficiente) não deixa linha na outbox.
3. Falha no insert da outbox faz rollback do status.
4. Entrega inclui `X-Event-Id`, `X-Signature` válido (HMAC-SHA256 com a secret do endpoint), `X-Timestamp`, `X-Webhook-Id`.
5. `http://` é rejeitado no cadastro com `WEBHOOK_INVALID_URL`.
6. Endpoint que responde 5xx/timeout gera retries conforme 1m/5m/30m/2h/12h; após a última, evento vai para `webhook_dead_letter`.
7. Replay exige `ADMIN`, registra o executor e recoloca o evento como `pendente`.
8. Após rotação, ambas as secrets são aceitas por 24 h; depois, só a nova.
9. Evento chega ao cliente em < 10 s no caminho feliz.
10. Payload > 64 KB não é enviado nem truncado.
11. Nenhum código de `src/modules/orders/order.status.ts` é alterado; suíte existente (`tests/orders.test.ts`) continua verde.

## 13. Riscos e mitigação

| # | Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|---|
| R1 | Transação de `changeStatus` mais longa | Média | Médio | Payload enxuto, índices, medir antes do rollout |
| R2 | Worker único trava e acumula eventos | Média | Alto | Alarme por idade do pendente mais antigo; restart; `processando` órfão recuperável |
| R3 | Payload > 64 KB falhando dentro da transação e bloqueando uma mudança de status válida | Baixa | Alto | Payload sem itens (`[09:43]`) torna improvável; **decisão em aberto**: falhar a transação vs. registrar na DLQ sem bloquear — levar à revisão |
| R4 | Vazamento de secret em log/banco | Baixa | Alto | Redact, nunca logar; armazenamento (claro vs cifrado) a decidir com Sofia; revisão de segurança ≥ 2 dias úteis (`[09:46]`) |
| R5 | Cliente não deduplica e processa duas vezes | Alta | Baixo | Documentação no portal (`[09:26]`) |
| R6 | Estoque: `changeStatus` faz read-then-write sem lock (existente) | Existente | Médio | Fora do escopo; não agravar com a outbox |
| R7 | Prazo (novembro vs 3 sprints) | Média | Alto | Cortar escopo conforme PRD |
