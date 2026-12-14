# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Status** | Revisado pelo autor da entrega (não pelos participantes da reunião) |
| **Data** | 2026-12-14 |
| **Participantes da reunião** | Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno), Diego (Eng. Sênior), Sofia (Segurança) |
| **Relacionados** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) · [TRACKER](TRACKER.md) |

## 1. Resumo e contexto

O Order Management System (OMS) passará a **notificar proativamente** os sistemas dos clientes B2B quando o status de um pedido mudar, por meio de **webhooks outbound**. Hoje o OMS não tem nenhum mecanismo de notificação externa, evento ou fila; os clientes consultam a API repetidamente. A feature já teve a decisão técnica tomada em reunião; este documento descreve o *porquê* e o *quê*, deixando o *como* para o [RFC](RFC.md) e o [FDD](FDD.md).

## 2. Problema e motivação

- Três clientes B2B — **Atlas Comercial, MaxDistribuição e Nova Cargo** — pediram a feature (`[09:00] Marcos`).
- Hoje fazem **polling em `GET /orders`**, o que torna a integração lenta e cara (`[09:00] Marcos`).
- A Atlas sugeriu que pode migrar para um concorrente se não houver entrega até o **fim do trimestre** (`[09:00] Marcos`) e quer a feature para o **fim de novembro** (`[09:45] Marcos`).
- "Tempo real" para os clientes significa **menos de 10 segundos** (`[09:02] Marcos`).

## 3. Público-alvo e cenários de uso

**Público:** sistemas dos clientes B2B e os desenvolvedores que os integram; admins do OMS (replay).

**Cenários:**
1. *Integrador cadastra um webhook* para `SHIPPED` e `DELIVERED` e passa a receber só esses eventos (`[09:33] Marcos`).
2. *Pedido muda para `SHIPPED`*: o sistema do cliente recebe a notificação assinada em segundos, sem fazer polling.
3. *Endpoint do cliente fica fora do ar por manutenção*: o OMS reenvia automaticamente por ~15 h antes de desistir (`[09:16]`–`[09:17]`).
4. *Evento esgotou as tentativas*: um admin investiga e reenvia (replay) (`[09:18]`).
5. *Suspeita de vazamento de secret*: o cliente rotaciona a secret sem indisponibilidade (`[09:21] Sofia`).
6. *Cliente investiga falha*: consulta o histórico das últimas 100 entregas (`[09:34] Marcos`).

## 4. Objetivos e métricas de sucesso

| # | Objetivo | Métrica | Meta |
|---|---|---|---|
| O1 | Notificar em tempo real | Latência entre commit do status e primeira tentativa de entrega (caminho feliz) | **< 10 s** (`[09:02]`); polling de 2 s garante ≤ ~2 s de atraso de pickup (`[09:10]`) |
| O2 | Não perder eventos por indisponibilidade temporária | Eventos entregues dentro da janela de retry | Janela de ~15 h com 5 tentativas (lidas como 5 retentativas após o envio inicial) (`[09:17]`) |
| O3 | Atender os clientes solicitantes | Clientes usando webhooks em vez de polling | 3 de 3 (Atlas, MaxDistribuição, Nova Cargo) — *meta derivada de `[09:00]`* |
| O4 | Consistência com o pedido | Mudanças de status sem evento (quando há webhook interessado) | **0** (atomicidade — `[09:40]`) |
| O5 | Cumprir o prazo | Entrega em 3 sprints, com a revisão de segurança (≥ 2 dias úteis) incluída | `[09:46]`–`[09:47]`; Marcos confirma a data com a Atlas |

## 5. Escopo

### Incluso
Cadastro/edição/remoção/listagem de endpoints de webhook; seleção dos status a ouvir; evento `order.status_changed`; entrega assinada com retry e DLQ; replay administrativo; rotação de secret; histórico de entregas.

### Fora de escopo (descartado ou adiado na reunião)
| Item | Situação | Origem |
|---|---|---|
| Aviso por **e-mail** ao cliente quando o webhook falha | Adiado — "talvez próxima fase" | `[09:37] Larissa`, `[09:38] Marcos` |
| **Dashboard visual** de webhooks | Fora — projeto separado do time de frontend; só endpoints | `[09:40] Larissa` |
| **Ordering global** e múltiplos workers | Adiado — apenas ordering por `order_id` com um worker | `[09:13] Diego`, `[09:14] Marcos` |
| **Rate limiting de saída** | Adiado — "observar e decidir depois" | `[09:38] Diego`, `[09:39] Larissa` |
| **Arquivamento** de eventos entregues (~30 dias) | Fora do escopo | `[09:08] Diego` |
| **Exactly-once** | Descartado | `[09:25] Diego` |
| **Webhooks inbound** (cliente → OMS) | Fora — só outbound | `[09:02] Marcos`, `[09:03] Sofia` |
| **Endurecer a role** do CRUD de webhooks | Futuro | `[09:37] Sofia` |
| Fila externa (Redis) | Descartado | `[09:07] Diego` |

## 6. Requisitos funcionais

| ID | Requisito | Origem |
|---|---|---|
| RF-01 | Cadastrar endpoint de webhook com `url`, lista de status a receber e `customer_id`; a plataforma gera e devolve a secret na criação | `[09:31] Marcos`, `[09:32] Larissa` |
| RF-02 | Editar (PATCH), remover (DELETE) e listar webhooks de um customer | `[09:33] Bruno` |
| RF-03 | Permitir filtrar por status de pedido (ex.: apenas `SHIPPED` e `DELIVERED`) | `[09:33] Marcos`, `[09:34] Diego` |
| RF-04 | Gerar o evento de forma **atômica** com a mudança de status (mesma transação); rollback do status se o evento não puder ser gravado | `[09:40] Bruno`, `[09:06] Diego` |
| RF-05 | Entregar o evento por HTTPS POST com payload `order.status_changed` (sem itens) e headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` | `[09:43] Diego`, `[09:44] Sofia`, `[09:45] Diego` |
| RF-06 | Assinar cada entrega com HMAC-SHA256, com secret única por endpoint | `[09:20]`–`[09:22] Sofia` |
| RF-07 | Reenviar automaticamente em falha: 5 tentativas, lidas como 5 retentativas após o primeiro envio, backoff 1 min, 5 min, 30 min, 2 h, 12 h; timeout de 10 s por chamada | `[09:17] Larissa`, `[09:42] Diego` |
| RF-08 | Mover eventos esgotados para uma DLQ com payload, motivo e timestamp | `[09:18] Diego` |
| RF-09 | Permitir replay de evento da DLQ por usuário `ADMIN`, registrando em log quem executou | `[09:18] Diego`, `[09:36] Sofia` |
| RF-10 | Permitir rotação de secret por endpoint, mantendo a anterior válida por 24 h | `[09:21] Sofia` |
| RF-11 | Expor histórico das últimas 100 entregas por webhook (sucesso/falha, payload, resposta, tempo) | `[09:34] Marcos` |
| RF-12 | Rejeitar URLs que não sejam `https` | `[09:23] Sofia` |
| RF-13 | Garantir entrega at-least-once, permitindo ao cliente deduplicar por `X-Event-Id` | `[09:24]`–`[09:26]` |

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
|---|---|---|
| RNF-01 | Latência de notificação < 10 s no caminho feliz (polling de 2 s) | `[09:02] Marcos`, `[09:10] Larissa` |
| RNF-02 | Segurança: HMAC-SHA256, secret por endpoint, HTTPS obrigatório, `X-Timestamp` enviado para detecção de replay (não é coberto pela assinatura); revisão de segurança ≥ 2 dias úteis antes do deploy | `[09:20]`–`[09:23]`, `[09:44]`, `[09:46]` |
| RNF-03 | Disponibilidade: o worker roda em processo separado da API | `[09:11] Diego` |
| RNF-04 | Sem nova infraestrutura (apenas MySQL) | `[09:07] Diego` |
| RNF-05 | Observabilidade via logger existente; log de auditoria do replay | `[09:29] Bruno`, `[09:36] Sofia` |
| RNF-06 | Consistência com os padrões do projeto (módulos, erros `WEBHOOK_*`, Zod, Pino) | `[09:27]`–`[09:30]` |
| RNF-07 | Ids em UUID | `[09:51] Larissa` |
| RNF-08 | Payload limitado a 64 KB: acima disso é erro, sem truncar | `[09:23] Sofia`, `[09:24] Larissa` |

## 8. Decisões e trade-offs principais

| Decisão | Trade-off | ADR |
|---|---|---|
| Outbox no MySQL | Atomicidade sem nova infra vs. carga extra no banco e polling | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| 5 tentativas (ver RF-07) + DLQ | ~15 h de resiliência vs. entrega possivelmente tardia | [ADR-002](adrs/ADR-002-retry-backoff-e-dlq.md) |
| HMAC-SHA256 por endpoint | Contenção de vazamento vs. gestão de rotação | [ADR-003](adrs/ADR-003-autenticacao-hmac-sha256-secret-por-endpoint.md) |
| At-least-once | Simplicidade vs. cliente precisa deduplicar | [ADR-004](adrs/ADR-004-entrega-at-least-once-com-x-event-id.md) |
| Worker separado com polling 2 s | Isolamento e simplicidade vs. latência mínima de 2 s e throughput de um worker | [ADR-005](adrs/ADR-005-worker-em-processo-separado-com-polling.md) |
| Reuso de padrões | Rapidez e consistência vs. acoplamento às convenções atuais | [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |
| Snapshot + filtro na inserção | Evento fiel ao momento vs. custo dentro da transação | [ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-de-eventos-na-insercao.md) |

## 9. Dependências

- Aplicação existente: `src/modules/orders/order.service.ts` (`changeStatus`), MySQL 8 e Prisma (`prisma/schema.prisma`).
- Revisão de segurança da Sofia (≥ 2 dias úteis) antes do deploy (`[09:46]`).
- Documentação de integração no portal de desenvolvedor, a cargo de Marcos (`[09:26]`, `[09:40]`).
- Comunicação com os clientes (Marcos atualiza os clientes — `[09:49]`).

## 10. Riscos e mitigação

| # | Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|---|
| 1 | Perder a Atlas por prazo (fim do trimestre; pedido para o fim de novembro) | Média | Alto | Escopo enxuto; estimativa de 3 sprints; Marcos confirma o prazo com a Atlas (`[09:47]`) |
| 2 | Evento duplicado processado duas vezes pelo cliente | Alta | Baixo | `X-Event-Id` + destaque no portal (`[09:26]`) |
| 3 | Vazamento de secret de um cliente | Baixa | Alto | Secret por endpoint, rotação com 24 h de grace (`[09:21]`–`[09:22]`) |
| 4 | Worker único acumula eventos ou cai | Média | Médio | Processo separado, eventos persistidos na outbox, monitorar idade do pendente |
| 5 | Endpoint do cliente sobrecarregado por rajada de eventos | Baixa | Médio | Rate limiting adiado: observar e decidir (`[09:38]`–`[09:39]`) |
| 6 | Aumento de latência ou falha em `changeStatus` | Média | Alto | Payload enxuto, índices, testes de rollback |
| 7 | Eventos do mesmo pedido fora de ordem quando há retentativa | Média | Médio | Documentar a limitação ao cliente; reter eventos posteriores está em aberto |
| 8 | Restrição de `ADMIN` no replay é contornável: o cadastro de usuário atual é público e aceita `role: ADMIN` | Alta | Alto | Levar à revisão de segurança antes do deploy |
| 9 | Qualquer usuário autenticado gerencia webhooks de qualquer cliente (usuário não é vinculado a cliente) | Média | Alto | A reunião aceitou qualquer role autenticada no CRUD (`[09:37] Sofia`). A falta de vínculo entre usuário e cliente não foi discutida e entra na revisão de segurança antes do deploy (`[09:46]`) |

## 11. Critérios de aceitação

1. Dado um webhook ativo para `SHIPPED`, quando um pedido muda para `SHIPPED`, então o cliente recebe `order.status_changed` em < 10 s com `X-Event-Id` e `X-Signature` válidos.
2. Dado um webhook que não ouve `PAID`, quando o pedido vai a `PAID`, então nenhum evento é enviado.
3. Dado um erro ao gravar o evento, então a mudança de status é revertida.
4. Dado endpoint que responde com erro, então há reenvio em 1 min, 5 min, 30 min, 2 h e 12 h e, falhando o último, o evento vai à DLQ.
5. Dado evento na DLQ, quando um `ADMIN` faz replay, então o evento volta como pendente e o executor é registrado em log; usuário sem `ADMIN` recebe 403.
6. Dado cadastro com URL `http://`, então a API recusa com erro de validação (400).
7. Dada uma rotação de secret, então por 24 h o cliente consegue validar as entregas com a secret anterior ou com a nova.
8. O histórico retorna as últimas 100 entregas com status, payload, resposta e tempo.
9. Payloads > 64 KB não são enviados.

## 12. Estratégia de testes e validação

- **Testes de integração** no padrão existente (vitest + supertest contra MySQL real, `tests/setup.ts`, `tests/helpers/factories.ts`): CRUD de webhooks, filtro, `PATCH /orders/:id/status` gerando outbox, rollback sem evento, replay com RBAC.
- **Testes do worker (proposta):** servidor HTTP fake para simular 2xx, 5xx e timeout; relógio controlado para validar o backoff; verificação de assinatura HMAC; deduplicação por `X-Event-Id`.
- **Segurança:** revisão da Sofia (HMAC e geração de secret), testes de URL `http`, de rotação e de redação em logs.
- **Validação de negócio (proposta):** medir a latência fim a fim (< 10 s) antes do deploy.
- **Não regressão:** `tests/orders.test.ts` continua verde.
