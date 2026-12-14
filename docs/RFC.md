# RFC — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Autor** | Larissa (Tech Lead) — consolidado a partir da reunião técnica |
| **Status** | Revisado pelo autor da entrega (não pelos participantes da reunião) |
| **Data** | 2026-12-14 |
| **Revisores** | Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Segurança) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/) · [TRACKER](TRACKER.md) |

## 1. Resumo executivo (TL;DR)

Propomos notificar clientes B2B sobre mudanças de status de pedido via **webhooks outbound**. A mudança de status grava, **na mesma transação MySQL**, um evento numa tabela *outbox*; um **worker em processo separado** faz polling a cada 2 s e entrega o evento por HTTPS, **assinado com HMAC-SHA256** (secret por endpoint), com **at-least-once**, **5 tentativas com backoff exponencial** (lidas como 5 retentativas após o envio inicial) e **DLQ** com replay administrativo. Não introduz nova infraestrutura e reaproveita os padrões do projeto. Meta: entrega em menos de 10 s no caminho feliz.

## 2. Contexto e problema

Três clientes (Atlas Comercial, MaxDistribuição e Nova Cargo) fazem polling em `GET /orders` para saber que um pedido mudou de status — lento e caro para ambos os lados; a Atlas sugeriu migrar para um concorrente se não houver entrega até o fim do trimestre (`[09:00] Marcos`). A aplicação não tem nenhum mecanismo de eventos, filas, worker ou notificação externa.

A restrição central está em `changeStatus` (`src/modules/orders/order.service.ts`): ele atualiza o pedido, grava o histórico e movimenta estoque numa única transação. Qualquer notificação precisa ser **atômica** com essa transação sem **bloqueá-la** por I/O externo (`[09:04] Bruno`).

## 3. Proposta técnica

Visão geral (detalhes de implementação no [FDD](FDD.md)):

```text
changeStatus (tx) ──► webhook_outbox (mesma tx) ──► Worker (polling 2s) ──► HTTPS POST ──► cliente
                                                       │ falha → backoff (5 tentativas)
                                                       └ esgotou → webhook_dead_letter ──► replay (ADMIN)
```

1. **Outbox no MySQL** ([ADR-001](adrs/ADR-001-outbox-no-mysql.md)): evento gravado na transação de `changeStatus`; rollback leva o evento junto.
2. **Worker separado com polling de 2 s** ([ADR-005](adrs/ADR-005-worker-em-processo-separado-com-polling.md)): entry-point `src/worker.ts` (a criar), script `npm run worker`.
3. **Retry e DLQ** ([ADR-002](adrs/ADR-002-retry-backoff-e-dlq.md)): 1 min, 5 min, 30 min, 2 h, 12 h; depois `webhook_dead_letter` + replay manual.
4. **Segurança** ([ADR-003](adrs/ADR-003-autenticacao-hmac-sha256-secret-por-endpoint.md)): HMAC-SHA256, secret por endpoint, rotação com 24 h de grace, HTTPS obrigatório.
5. **Semântica de entrega** ([ADR-004](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md)): at-least-once; cliente deduplica por `X-Event-Id`.
6. **Payload e filtro** ([ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-de-eventos-na-insercao.md)): snapshot na inserção, filtro por status na inserção, limite de 64 KB.
7. **Reuso** ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)): módulo `src/modules/webhooks` nos moldes dos demais.

Superfície de API: CRUD de endpoints de webhook, histórico de entregas, rotação de secret e replay de DLQ (`ADMIN`).

## 4. Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Envio HTTP síncrono em `changeStatus`** | Prende a transação (e o estoque) esperando o cliente; cliente offline forçaria rollback de uma mudança válida (`[09:04] Bruno`, `[09:06] Diego`). |
| **Redis Streams / fila externa** | Nova infraestrutura (Cluster) é overengineering para time pequeno (`[09:07] Diego`). |
| **Trigger do MySQL para acionar o envio** | MySQL não tem `LISTEN/NOTIFY`; trigger só executa SQL (`[09:09] Diego`). |
| **Retry infinito / só 3 tentativas** | Infinito deixa evento pendurado; 3 tentativas não cobrem manutenção de 2 h (`[09:15]`–`[09:16]`). |
| **DLQ como status `failed` na outbox** | Tabela separada deixa a leitura da outbox limpa e serve de evidência (`[09:18] Diego`). |
| **Exactly-once** | Exige coordenação dos dois lados e é muito mais complexo (`[09:25] Diego`). |

## 5. Questões em aberto

1. **Rate limiting de saída** — risco de rajadas (ex.: 50 pedidos/min) sobre um cliente; "observar e decidir depois" (`[09:38] Diego`, `[09:39] Larissa`).
2. **Escala para múltiplos workers e ordem sob retry** — particionar por `order_id` ou usar lock pessimista (`[09:13] Diego`). Mesmo com um worker, um evento reagendado pode ser ultrapassado por outro do mesmo pedido; reter os posteriores não foi discutido.
3. **Rotação de secret** — path do endpoint e como o envio se comporta com as duas secrets durante o grace (`[09:21] Sofia`; detalhes não fechados). O FDD propõe duas assinaturas no header.
4. **Armazenamento e assinatura** — secret em texto ou cifrada, formato de `X-Signature` e o fato de `X-Timestamp` ficar fora da assinatura não foram discutidos.
5. **Origem do `customer_id` no cadastro** — body ou path; a premissa "vem do JWT" foi corrigida (`[09:32] Larissa`). O FDD propõe o body no cadastro e a query string na listagem, já que um GET não leva body.
6. **Confirmação do prazo** — estimativa de 3 sprints com a revisão de segurança incluída (`[09:46]`–`[09:47]`); Marcos ainda vai confirmar com a Atlas, que quer o fim de novembro (`[09:45]`).
7. **Código de erro para URL `http`** — a recusa no schema Zod (`[09:23] Sofia`) sai como `VALIDATION_ERROR`; usar `WEBHOOK_INVALID_URL` (`[09:28] Bruno`) exige validar no service.
8. **Contagem das tentativas** — "total 5 tentativas" (`[09:48] Larissa`) inclui ou não o envio inicial? O FDD propõe envio inicial + 5 retentativas, porque são 5 intervalos (`[09:17] Diego`).
9. **Payload acima de 64 KB** — a reunião decidiu que é erro (`[09:24] Larissa`), mas não o que acontece com a mudança de status. O FDD propõe que ela falhe junto (422); a alternativa é mudar o status e registrar o evento na DLQ.

## 6. Impacto e riscos

**Impacto:** nova migration Prisma (tabelas de endpoints, outbox, DLQ e entregas); alteração em `changeStatus`; novo módulo e novo processo (`worker`); novas variáveis em `src/config/env.ts`.

| Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|
| Insert na outbox alonga a transação de `changeStatus` | Média | Médio | Função `publishWebhookEvent` enxuta, payload sem itens, índices adequados |
| Duplicidade de eventos para o cliente | Alta | Baixo | At-least-once + `X-Event-Id` documentado no portal (`[09:26] Marcos`) |
| Vazamento de secret | Baixa | Alto | Secret por endpoint, rotação com grace, redação em logs, revisão de segurança |
| Worker único é ponto de falha | Média | Médio | Processo separado reiniciável; eventos persistem na outbox |
| Prazo | Média | Alto | Escopo restrito (ver Fora de escopo no PRD) |
| Controle de acesso existente: cadastro público aceita `ADMIN` e usuário não é vinculado a cliente | Alta | Alto | Levar à revisão de segurança antes do deploy (FDD, R9 e R10) |
| URL cadastrada apontando para serviço interno (SSRF) | Baixa | Alto | Não discutido; levar à revisão de segurança |

## 7. Decisões relacionadas

[ADR-001](adrs/ADR-001-outbox-no-mysql.md) · [ADR-002](adrs/ADR-002-retry-backoff-e-dlq.md) · [ADR-003](adrs/ADR-003-autenticacao-hmac-sha256-secret-por-endpoint.md) · [ADR-004](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md) · [ADR-005](adrs/ADR-005-worker-em-processo-separado-com-polling.md) · [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) · [ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-de-eventos-na-insercao.md)
