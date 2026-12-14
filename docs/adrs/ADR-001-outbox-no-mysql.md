# ADR-001: Padrão Outbox no MySQL para publicação de eventos de webhook

- **Status:** Aceito
- **Data:** 2026-12-14
- **Decisores:** Larissa (Tech Lead), Diego, Bruno (reunião técnica de webhooks)

## Contexto

A feature de webhooks precisa notificar sistemas de clientes a cada mudança de status de pedido. O método `changeStatus` em `src/modules/orders/order.service.ts` executa tudo em uma única `prisma.$transaction`: atualiza `orders`, insere em `order_status_history` e ajusta o estoque dos produtos. Uma chamada HTTP dentro dessa transação prenderia a transação (e as linhas de estoque) enquanto espera um cliente externo, e um cliente fora do ar causaria rollback de uma mudança de status válida (`[09:04] Bruno`). Além disso, o evento não pode existir se a transação sofrer rollback, nem pode ser perdido se ela confirmar.

A aplicação hoje não possui fila, broker, eventos ou worker (nenhuma ocorrência de `outbox`, `queue` ou `redis` em `src/`).

## Decisão

Adotamos o **padrão Outbox sobre o próprio MySQL**: dentro da mesma transação de `changeStatus`, insere-se uma linha na tabela `webhook_outbox` para o evento. Propõe-se uma linha por endpoint interessado, detalhe não discutido na reunião. Um worker separado (ver [ADR-005](ADR-005-worker-em-processo-separado-com-polling.md)) lê a tabela e faz o envio HTTP. Se a inserção na outbox falhar, a transação inteira sofre rollback; se a transação sofrer rollback, o evento desaparece junto (`[09:06] Diego`, `[09:40] Bruno`).

A tabela terá índice no status (`pendente`, `processando`, `falhou`, `entregue`) e em `created_at`; o worker lê apenas os eventos que aguardam envio, em batch pequeno (`[09:08] Diego`). Ids são UUID, como no restante do schema (`[09:51] Larissa`).

## Alternativas Consideradas

1. **Envio HTTP síncrono dentro da transação** — descartado: trava a transação e obriga rollback quando o cliente está offline (`[09:04] Bruno`, `[09:06] Diego`).
2. **Redis Streams / fila externa** — descartado: nova infraestrutura (Redis Cluster) é overengineering para um time pequeno (`[09:07] Diego`). O `docker-compose.yml` hoje só tem MySQL.
3. **Trigger de banco para acionar o envio** — descartado: trigger MySQL só executa SQL e não notifica processo externo (`[09:09] Diego`).

## Consequências

**Positivas**
- Atomicidade entre mudança de status e geração do evento, sem nova infraestrutura.
- Reaproveita MySQL, Prisma e o padrão de transação já existentes.

**Negativas / trade-offs**
- Latência mínima introduzida pelo polling (ver ADR-005).
- A tabela cresce; arquivamento de entregues após ~30 dias é desejável mas está **fora de escopo** nesta fase (`[09:08] Diego`).
- MySQL passa a ser também o "broker": carga adicional de leitura/escrita no mesmo banco transacional.

## Referências
- Transcrição: `[09:04] Bruno`, `[09:06] Diego`, `[09:07] Larissa`, `[09:08] Larissa`, `[09:40] Bruno`
- Código: `src/modules/orders/order.service.ts` (`changeStatus`), `prisma/schema.prisma`
