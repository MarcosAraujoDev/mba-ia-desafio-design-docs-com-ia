# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Status** | Revisado pelo autor da entrega (não pelos participantes da reunião) |
| **Data** | 2026-12-14 |
| **Relacionados** | [PRD](PRD.md) · [RFC](RFC.md) · [ADRs](adrs/) · [TRACKER](TRACKER.md) |

> **Convenção de origem.** Itens com citação `[09:xx] Nome` foram decididos/ditos na reunião. Itens marcados **(proposta FDD)** são detalhamento de implementação derivado das decisões, sem fala explícita correspondente; foram revisados e aprovados pelo autor, não pelos participantes. Arquivos marcados **(a criar)** não existem hoje.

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
| `webhook_endpoints` (proposta) | `id`, `customer_id`, `url`, `secret`, `previous_secret`, `previous_secret_expires_at`, `events` (lista de `OrderStatus`), `active`, `created_at`, `updated_at` |
| `webhook_outbox` | `id` (UUID = `event_id`), `endpoint_id`, `order_id`, `payload` (JSON snapshot), `status` (`pendente`/`processando`/`falhou`/`entregue`), `attempts`, `next_attempt_at`, `processing_started_at`, `created_at`; índices em `status` e `created_at` (`[09:08]`) |
| `webhook_dead_letter` | `id`, `outbox_event_id`, `endpoint_id`, `order_id`, `payload`, `failure_reason`, `failed_at` (`[09:18]`), `replayed_at`, `replayed_by` |
| `webhook_deliveries` (proposta) | `id`, `endpoint_id`, `event_id`, `success`, `status_code`, `response_body`, `duration_ms`, `payload`, `created_at` — atende "sucesso/falha, payload, response e tempo de resposta" (`[09:34] Marcos`) |

**Relações e exclusão (proposta FDD).** O objetivo é não mudar o comportamento das APIs atuais:

- `webhook_outbox`, `webhook_dead_letter` e `webhook_deliveries` **não têm FK** para `orders` nem para `webhook_endpoints`; guardam só o id. O payload é snapshot, e um pedido `CANCELLED`/`PENDING` continua podendo ser excluído (`OrderService.delete`).
- `webhook_endpoints.customer_id` referencia `customers` com `onDelete: Cascade`, para que `DELETE /customers/:id` (exclusão física) não passe a falhar por causa de um webhook cadastrado.
- `DELETE /webhooks/:id` remove o endpoint. Eventos ainda não entregues de um endpoint removido ou com `active=false` não são enviados: o worker os move para a DLQ com o motivo "endpoint removido ou inativo".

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
- Uma linha por endpoint interessado, cada uma com seu `event_id` **(proposta FDD)**; a reunião define o `event_id` como "único por evento" (`[09:25] Diego`).
- `PENDING` nunca gera evento: nenhuma transição leva a ele (`order.status.ts`) e a criação do pedido não passa por `changeStatus`. O schema de cadastro exige lista `events` não vazia e sem `PENDING` **(proposta FDD)**.
- Payload montado e gravado na inserção (snapshot — `[09:52]`). Se passar de **64 KB**, não é enviado nem truncado (`[09:23]`–`[09:24]`). **Proposta FDD:** a transação falha com `WEBHOOK_PAYLOAD_TOO_LARGE`, o que faz `PATCH /orders/:id/status` responder 422 nesse caso; a alternativa (não bloquear o status) está no risco R3.
- A linha nasce `pendente`, com `attempts = 0` e `next_attempt_at = now()`, elegível no próximo poll **(proposta FDD)**.
- Falha no insert ⇒ rollback de toda a mudança de status (`[09:40] Bruno`).

### 5.2 Processamento pelo worker

```mermaid
sequenceDiagram
    participant W as Worker src/worker.ts
    participant DB as MySQL
    participant C as Endpoint do cliente
    loop a cada 2 segundos
        W->>DB: seleciona eventos vencidos, mais antigos, em batch
        W->>DB: marca cada linha como processando imediatamente antes do envio
        W->>C: POST url com headers e corpo assinado, timeout 10s
        W->>DB: grava delivery
        alt resposta 2xx
            W->>DB: status entregue
        else falha com retentativa disponível
            W->>DB: status falhou, incrementa attempts, agenda next_attempt_at
        else retentativas esgotadas
            W->>DB: insere na dead letter e remove da outbox
        end
    end
```

- Entry-point `src/worker.ts` **(a criar)**, ao lado de `src/server.ts`; script `npm run worker` (`[09:11] Larissa`). Instancia **PrismaClient próprio** com a mesma `DATABASE_URL` (`[09:29]`–`[09:30]`). A lógica de processamento fica em `src/modules/webhooks/webhook.processor.ts` **(a criar)** **(proposta FDD)**; a reunião citou esse nome e `webhook.worker.ts` (`[09:28] Bruno`).
- Intervalo de polling: 2 s (`[09:09]`–`[09:10]`). Batch pequeno (`[09:08] Diego`); tamanho exato **(proposta FDD: configurável por env)**.
- **Máquina de estados da outbox (proposta FDD):** `pendente` → `processando` → `entregue`; em falha, `processando` → `falhou` (aguardando retentativa) → `processando`; esgotadas as retentativas, a linha sai para a DLQ. O worker seleciona `pendente` e `falhou` com `next_attempt_at <= agora`.
- **Ordem:** os eventos saem por `created_at`. A ordem por `order_id` vale apenas com um worker (`[09:12]`–`[09:13]`) **e enquanto não houver retentativa**: se o evento `PAID` falha e é reagendado, o `PROCESSING` do mesmo pedido pode chegar antes. Reter os eventos posteriores do pedido é questão em aberto ([RFC](RFC.md)).
- **Concorrência (proposta FDD):** dentro do batch, envios em paralelo (limite configurável), exceto os do mesmo par (pedido, endpoint), que saem em série, para que um endpoint lento não atrase os demais, nem os outros endpoints do mesmo pedido (risco R8). O polling não espera o batch anterior terminar; pares (pedido, endpoint) com evento enviando ou aguardando a vez no worker ficam fora da seleção seguinte.
- *Claim* de linhas: a reunião prevê o status `processando` mas não o mecanismo; **(proposta FDD)** `UPDATE` condicional, gravando `processing_started_at`, feito linha a linha imediatamente antes de cada envio (e não no batch inteiro), para que um evento aguardando a vez não seja tratado como órfão; o limite deve superar o timeout de 10 s com folga; no boot e periodicamente, linhas `processando` há mais tempo que o limite voltam a `pendente`. Com worker único não há concorrência; `FOR UPDATE SKIP LOCKED` fica como evolução.
- Sucesso é resposta HTTP 2xx **(proposta FDD)**; timeout de 10 s conta como falha (`[09:42] Diego`). Redirects **não são seguidos** (`redirect: 'manual'`) e 3xx conta como falha **(proposta FDD)**, para que uma URL `https` não desvie o envio para `http`.
- Shutdown gracioso espelhando `src/server.ts` (SIGINT/SIGTERM + `prisma.$disconnect`).

### 5.3 Retry

A decisão é "5 tentativas, backoff 1m/5m/30m/2h/12h" (`[09:17] Larissa`). Este FDD a lê como **envio inicial + 5 retentativas (até 6 envios)** **(proposta FDD)**, porque são 5 intervalos e Diego mede "quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`).

`attempts` conta os envios feitos. Após a falha do envio *n* (1 a 5): `status=falhou`, `next_attempt_at = agora + backoff[n]`, com `backoff = [1 min, 5 min, 30 min, 2 h, 12 h]`. A falha do 6º envio (`attempts = 6`) manda o evento para a DLQ. A soma dos intervalos é 14h36.

### 5.4 DLQ e replay

- Esgotadas as retentativas, o evento vai para `webhook_dead_letter` com payload, motivo e timestamp (`[09:18] Diego`); na mesma transação a linha é removida da outbox **(proposta FDD)**.
- `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (role `ADMIN`) recoloca o evento na outbox como `pendente` (`[09:18] Diego`, `[09:36] Sofia`).
- **Proposta FDD:** o replay reinsere a linha com o **mesmo `event_id`** (o cliente continua deduplicando), `attempts = 0` e `next_attempt_at = agora`; grava `replayed_at`/`replayed_by` com `UPDATE ... WHERE replayed_at IS NULL` na mesma transação, o que barra replay duplicado ou concorrente (409). Se falhar de novo, gera nova entrada na DLQ.
- O executor é registrado em log (`[09:36] Sofia`).

## 6. Contratos públicos

Prefixo `/api/v1` (montado em `src/app.ts`). Todas as rotas exigem `Authorization: Bearer <jwt>` (`authenticate`). Erros seguem o formato existente `{ "error": { "code", "message", "details?" } }` (`src/middlewares/error.middleware.ts`). Os paths de `POST/PATCH/DELETE/GET /webhooks`, `GET /webhooks/:id/deliveries` e do replay vêm da reunião (`[09:31]`–`[09:35]`); o de rotação é **proposta FDD**. Os ids e valores dos exemplos são ilustrativos.

O CRUD aceita qualquer role autenticada (`[09:36]`–`[09:37]`). Em todos os endpoints, token ausente ou inválido responde `401`.

### 6.1 `POST /webhooks` — cadastrar endpoint

`customer_id` vai no body **(proposta FDD)** (a premissa "JWT" foi corrigida em `[09:32] Larissa`; body vs path segue em aberto).

Request:
```http
POST /api/v1/webhooks
```
```json
{
  "customerId": "6f1b2c3e-0000-4000-8000-000000000001",
  "url": "https://hooks.cliente.example/oms",
  "events": ["SHIPPED", "DELIVERED"]
}
```
Response `201`:
```json
{
  "id": "0a9d4e52-1111-4222-8333-444455556666",
  "customerId": "6f1b2c3e-0000-4000-8000-000000000001",
  "url": "https://hooks.cliente.example/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "exemplo-de-secret-exibida-somente-na-criacao"
}
```
A plataforma gera a secret e a devolve na criação (`[09:31] Marcos`).

Status: `201`; `400 VALIDATION_ERROR` (inclui URL `http`, recusada no schema Zod — `[09:23] Sofia`); `404 NOT_FOUND` (customer inexistente); `401`.

### 6.2 `GET /webhooks?customerId=...` — listar

Request (sem body):
```http
GET /api/v1/webhooks?customerId=6f1b2c3e-0000-4000-8000-000000000001&page=1&pageSize=20
```
Response `200` (formato de `paginated()` em `src/shared/http/response.ts`):
```json
{
  "data": [
    {
      "id": "0a9d4e52-1111-4222-8333-444455556666",
      "url": "https://hooks.cliente.example/oms",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```
A `secret` não é retornada **(proposta FDD)**. O `customerId` por query string é **proposta FDD** (um GET não leva body). A paginação (`page`, `pageSize`) também é **proposta FDD**, no padrão existente de `paginated()`. Status: `200`, `400 VALIDATION_ERROR`, `401`.

### 6.3 `PATCH /webhooks/:id` — editar

Request:
```http
PATCH /api/v1/webhooks/0a9d4e52-1111-4222-8333-444455556666
```
```json
{ "url": "https://novo.cliente.example/oms", "events": ["DELIVERED"], "active": true }
```
Response `200`:
```json
{
  "id": "0a9d4e52-1111-4222-8333-444455556666",
  "customerId": "6f1b2c3e-0000-4000-8000-000000000001",
  "url": "https://novo.cliente.example/oms",
  "events": ["DELIVERED"],
  "active": true
}
```
Status: `200`, `400 VALIDATION_ERROR`, `401`, `404 WEBHOOK_NOT_FOUND`.

### 6.4 `DELETE /webhooks/:id` — remover

Request (sem body):
```http
DELETE /api/v1/webhooks/0a9d4e52-1111-4222-8333-444455556666
```
Response `204` sem body. Status: `204`, `401`, `404 WEBHOOK_NOT_FOUND`.

### 6.5 `GET /webhooks/:id/deliveries` — histórico

Últimos 100 (`[09:34] Marcos`). Request (sem body):
```http
GET /api/v1/webhooks/0a9d4e52-1111-4222-8333-444455556666/deliveries
```
Response `200`:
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
Status: `200`, `401`, `404 WEBHOOK_NOT_FOUND`.

### 6.6 `POST /webhooks/:id/rotate-secret` — rotacionar secret (path proposta FDD)

Request (sem body):
```http
POST /api/v1/webhooks/0a9d4e52-1111-4222-8333-444455556666/rotate-secret
```
Response `200`:
```json
{
  "secret": "exemplo-de-nova-secret-exibida-uma-vez",
  "previousSecretValidUntil": "2026-12-15T12:00:00.000Z"
}
```
Status: `200`, `401`, `404 WEBHOOK_NOT_FOUND`.

A secret anterior segue válida por 24 h em paralelo à nova (`[09:21] Sofia`). Como quem assina é o OMS, **(proposta FDD)** durante o grace cada entrega leva **duas assinaturas** em `X-Signature`, a da secret nova e a da anterior, e o cliente aceita se qualquer uma conferir. Uma segunda rotação dentro das 24 h descarta a secret mais antiga e mantém apenas a que acabou de ser substituída.

### 6.7 `POST /admin/webhooks/dead-letter/:id/replay` — reprocessar DLQ

Role `ADMIN` (`requireRole`, `[09:36] Larissa`). Request (sem body):
```http
POST /api/v1/admin/webhooks/dead-letter/3c5e7a90-7777-4888-8999-000011112222/replay
```
Response `202` **(proposta FDD)**:
```json
{ "eventId": "b7c1e0aa-2222-4333-8444-555566667777", "status": "pendente" }
```
Status: `202`, `401`, `403`, `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`, `409 WEBHOOK_REPLAY_NOT_ALLOWED`.

### 6.8 Requisição enviada ao cliente (contrato de saída)

```http
POST /oms HTTP/1.1
Host: hooks.cliente.example
Content-Type: application/json
X-Event-Id: b7c1e0aa-2222-4333-8444-555566667777
X-Webhook-Id: 0a9d4e52-1111-4222-8333-444455556666
X-Timestamp: 2026-12-14T12:00:00Z
X-Signature: sha256=<hex>
```
```json
{
  "event_id": "b7c1e0aa-2222-4333-8444-555566667777",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-14T12:00:00Z",
  "order_id": "9d2f4b6a-3333-4444-8555-666677778888",
  "order_number": "ORD-000001",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1b2c3e-0000-4000-8000-000000000001",
  "total_cents": 15990
}
```
Sem lista de itens (o cliente consulta `GET /orders/:id` — `[09:43] Diego`). Headers: `[09:44]`–`[09:45]`.

- O formato do `X-Signature` **não foi definido** na reunião; `sha256=<hex>`, separado por vírgula durante o grace, é **proposta FDD**.
- A assinatura cobre **o corpo** (`[09:22] Sofia`). O corpo deve ser serializado uma única vez por envio, e os bytes assinados são os bytes enviados.
- `X-Timestamp` (momento do envio, `[09:44] Diego`) **não é assinado**, então sozinho não protege contra replay. O ponto entra na revisão de segurança prevista antes do deploy (`[09:46]`).

## 7. Matriz de erros

Prefixo `WEBHOOK_` (`[09:28] Bruno`, `[09:29] Larissa`). Citados na reunião: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED` ("etc."). Os demais são **propostas FDD**. Implementar como subclasses de `AppError` (`src/shared/errors/app-error.ts`), no estilo de `http-errors.ts`.

| Código | HTTP | Quando | Origem |
|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | Endpoint inexistente | Reunião |
| `WEBHOOK_INVALID_URL` | 400 | Reservado: sem cenário no desenho atual, porque a recusa de `http` acontece no schema Zod (ver nota) | Reunião |
| `WEBHOOK_SECRET_REQUIRED` | 400 | Reservado: sem cenário hoje, pois a plataforma gera a secret | Reunião |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Payload > 64 KB | Proposta (limite: `[09:23]`) |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Replay de id inexistente | Proposta |
| `WEBHOOK_REPLAY_NOT_ALLOWED` | 409 | Entrada já reprocessada, ou endpoint removido/inativo | Proposta |
| `WEBHOOK_DELIVERY_TIMEOUT` | — (interno) | Sem resposta em 10 s | Proposta (timeout: `[09:42]`) |
| `WEBHOOK_DELIVERY_FAILED` | — (interno) | Resposta não-2xx ou erro de rede | Proposta |
| `WEBHOOK_RETRIES_EXHAUSTED` | — (interno) | Retentativas esgotadas → DLQ | Proposta (`[09:17]`) |

Códigos "internos" são gravados como motivo em deliveries/DLQ, não retornados por HTTP.

> **Nota sobre URL `http`.** Sofia definiu que a recusa é "só uma validação no schema Zod" (`[09:23]`). No código atual, `src/middlewares/validate.middleware.ts` converte todo `ZodError` em `ValidationError`, então a resposta é `400 VALIDATION_ERROR` com `details` apontando `url`. Para devolver `WEBHOOK_INVALID_URL` seria preciso mover a checagem para o service; a escolha está em aberto no [RFC](RFC.md).

## 8. Estratégias de resiliência

| Aspecto | Estratégia |
|---|---|
| Timeout | 10 s por chamada (`[09:42]`) |
| Retry | Envio inicial + 5 retentativas, backoff 1m/5m/30m/2h/12h (`[09:17]`, §5.3) |
| Fallback | DLQ + replay manual (`[09:18]`); sem fallback para outro canal |
| Atomicidade | Evento e mudança de status na mesma transação; rollback conjunto (`[09:40]`) |
| Duplicidade | At-least-once + `X-Event-Id` (`[09:24]`–`[09:25]`) |
| Crash do worker | Eventos persistem na outbox; worker é processo separado (`[09:11]`); recuperação de `processando` órfão (proposta) |
| Retry de replay | Replay zera `attempts` e reinicia o ciclo (proposta) |
| Backpressure | Não há rate limit de saída nesta fase (`[09:38]`–`[09:39]`) |

## 9. Observabilidade

A reunião só decidiu o uso do logger Pino existente (`[09:29] Bruno`); métricas e tracing abaixo são **propostas FDD**.

- **Logs** (Pino, evento em snake_case como em `src/server.ts`): `webhook_event_enqueued`, `webhook_delivery_succeeded`, `webhook_delivery_failed`, `webhook_moved_to_dlq`, `webhook_replay_requested` (com `userId`, `[09:36] Sofia`). Campos: `eventId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `durationMs`. Acrescentar `secret`, `*.secret`, `previousSecret` e `*.previousSecret` ao `redact` em `src/shared/logger/index.ts` e **nunca** logar secret nem assinatura.
- **Métricas** (contadores/histogramas): eventos enfileirados, entregas por resultado, tentativas, tamanho da DLQ, idade do evento pendente mais antigo, latência de entrega (alvo < 10 s — `[09:02]`). O projeto não tem lib de métricas; a exposição fica a definir (no mínimo, derivar de logs/consultas SQL).
- **Tracing:** não existe tracing hoje, só `requestId` por requisição (`src/middlewares/request-logger.middleware.ts`). `eventId` é o correlation id entre outbox, worker e cliente; a ligação com a requisição da API é feita por `orderId`, já que a assinatura de `publishWebhookEvent` não recebe `requestId`.

## 10. Integração com o sistema existente

| Arquivo (real) | Como o módulo de webhooks se integra |
|---|---|
| `src/modules/orders/order.service.ts` | `changeStatus` (L126–179) chama `publishWebhookEvent(tx, order, from, to)` dentro do `$transaction`, após `tx.orderStatusHistory.create` (L159–167); usa o `TxClient` já tipado (L24). Rollback por `InsufficientStockError`/qualquer falha descarta o evento. |
| `src/modules/orders/order.status.ts` | Fonte dos valores válidos de `OrderStatus` usados no filtro `events` e nos campos `from_status`/`to_status`; **não modificado**. |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | Novas classes `Webhook*Error` estendem `AppError` e seguem o estilo de `NotFoundError`/`ValidationError`; export via `src/shared/errors/index.ts`. |
| `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas; `requireRole('ADMIN')` no replay (`[09:36]`). Hoje `requireRole` só é usado em `src/modules/users/user.routes.ts`. |
| `src/middlewares/validate.middleware.ts` e `error.middleware.ts` | Schemas Zod de body/params/query; erro padronizado `{error:{code,message,details}}` já tratado, sem mudança nos middlewares. |
| `src/app.ts` e `src/routes/index.ts` | Registro do módulo em `buildControllers`, no tipo `Controllers` e em `buildApiRouter`. |
| `src/server.ts` e `src/worker.ts` **(a criar)** | `worker.ts` espelha o bootstrap/shutdown de `server.ts`, sem subir Express; `buildApp` não inicia o worker (facilita testes). |
| `src/config/env.ts` | Novas variáveis (intervalo de polling, tamanho de batch, concorrência, timeout) validadas no `envSchema`; atualizar `.env.example`. |
| `src/shared/logger/index.ts` | Reuso do singleton `logger`; ampliar `redact` para secrets. |
| `prisma/schema.prisma` | Novos models seguindo as convenções; única relação nova é `webhook_endpoints` → `Customer` (§4). |
| `package.json` | Novo script `worker` (ex.: `tsx --env-file=.env src/worker.ts`). |
| `tests/setup.ts` e `tests/helpers/factories.ts` | Incluir as novas tabelas na limpeza e factories de endpoint de webhook. |

## 11. Dependências e compatibilidade

- Sem novas dependências obrigatórias: `fetch` nativo (engines `node >= 20`) e `node:crypto` para HMAC; `uuid` e `zod` já existem em `package.json`.
- Sem nova infraestrutura (sem Redis — `[09:07]`). `docker-compose.yml` segue só com MySQL.
- **Compatibilidade:** request e response das APIs atuais não mudam, e as exclusões de pedido e cliente seguem funcionando (§4). Efeitos em `PATCH /orders/:id/status`: transação um pouco mais longa, possibilidade de falha no insert da outbox e, no caso extremo de payload > 64 KB, um 422 novo (§5.1, R3).
- Ids UUID (`[09:51]`).

## 12. Critérios de aceite técnicos

1. Mudança de status gera exatamente 1 linha na outbox por endpoint ativo que ouve o status; nenhuma se nenhum ouve (uma linha por endpoint é **proposta FDD**).
2. Rollback de `changeStatus` (ex.: estoque insuficiente) não deixa linha na outbox.
3. Falha no insert da outbox faz rollback do status.
4. Entrega inclui `X-Event-Id`, `X-Signature` válido (HMAC-SHA256 com a secret do endpoint), `X-Timestamp`, `X-Webhook-Id`.
5. `http://` é rejeitado no cadastro com `400 VALIDATION_ERROR`.
6. Endpoint que responde 5xx/timeout gera retentativas em 1m/5m/30m/2h/12h; falhando a última, o evento vai para `webhook_dead_letter`.
7. Replay exige `ADMIN`, registra o executor, recoloca o evento como `pendente` com o mesmo `event_id`; o segundo replay da mesma entrada retorna 409 (mesmo `event_id` e 409 são **proposta FDD**).
8. Por 24 h após a rotação, cada entrega é verificável tanto com a secret antiga quanto com a nova; depois, só com a nova.
9. Evento chega ao cliente em < 10 s no caminho feliz (endpoint responsivo e sem fila de endpoints lentos à frente).
10. Payload > 64 KB não é enviado nem truncado.
11. Nenhum código de `src/modules/orders/order.status.ts` é alterado; suíte existente (`tests/orders.test.ts`) continua verde.

## 13. Riscos e mitigação

| # | Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|---|
| R1 | Transação de `changeStatus` mais longa | Média | Médio | Payload enxuto, índices, medir antes do rollout |
| R2 | Worker único trava e acumula eventos | Média | Alto | Alarme por idade do pendente mais antigo; restart; `processando` órfão recuperável |
| R3 | Payload > 64 KB falhando dentro da transação e bloqueando uma mudança de status válida | Baixa | Alto | Payload sem itens (`[09:43]`) torna improvável; **decisão em aberto** ([RFC](RFC.md)): falhar a transação vs. registrar na DLQ sem bloquear |
| R4 | Vazamento de secret em log/banco | Baixa | Alto | Redact, nunca logar; armazenamento (claro vs cifrado) não definido na reunião, ver [RFC](RFC.md); revisão de segurança ≥ 2 dias úteis (`[09:46]`) |
| R5 | Cliente não deduplica e processa duas vezes | Alta | Baixo | Documentação no portal (`[09:26]`) |
| R6 | Estoque: `changeStatus` faz read-then-write sem lock (existente) | Existente | Médio | Fora do escopo; não agravar com a outbox |
| R7 | Prazo: ameaça da Atlas até o "fim do trimestre" (`[09:00]`), pedido para o fim de novembro (`[09:45]`) | Média | Alto | Estimativa de 3 sprints; Marcos confirma o prazo com a Atlas (`[09:47]`) |
| R8 | Endpoint lento atrasa as entregas dos demais | Média | Médio | Concorrência por par (pedido, endpoint) dentro do worker (§5.2) e timeout de 10 s |
| R9 | `POST /api/v1/auth/register` é público e aceita `role: ADMIN` (código existente), o que esvazia a restrição do replay (`[09:36] Sofia`) | Alta | Alto | Fora do escopo desta feature; levar à revisão de segurança antes do deploy |
| R10 | `User` não tem vínculo com `Customer`: qualquer usuário autenticado gerencia webhooks de qualquer cliente (CRUD aberto, `[09:37] Sofia`) | Média | Alto | A reunião aceitou qualquer role autenticada no CRUD (`[09:37] Sofia`). A falta de vínculo entre usuário e cliente não foi discutida e entra na revisão de segurança antes do deploy (`[09:46]`) |
| R11 | SSRF: URL apontando para serviço interno, com a resposta visível no histórico de entregas | Baixa | Alto | Não discutido na reunião (sem requisito definido); entra na revisão de segurança antes do deploy |
