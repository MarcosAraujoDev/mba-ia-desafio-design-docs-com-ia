# ADR-007: Payload gravado como snapshot e filtro de eventos aplicado na inserção

- **Status:** Aceito
- **Data:** 2026-12-14
- **Decisores:** Larissa, Diego, Bruno, Marcos, Sofia

## Contexto

O worker (ADR-005) pode enviar o evento segundos ou horas depois da mudança de status (ADR-002). Além disso, cada cliente quer ouvir só alguns status (ex.: `SHIPPED` e `DELIVERED` — `[09:33] Marcos`). É preciso decidir *quando* o payload é montado e *quando* o filtro é aplicado.

## Decisão

- O payload é **renderizado e gravado já pronto (snapshot) no momento da inserção na outbox**, refletindo o estado do pedido na mudança (`[09:52] Larissa`, `[09:52] Diego`).
- O **filtro por status é aplicado na inserção**: se nenhum webhook do customer quer o status, nada é gravado na outbox (`[09:34] Bruno`, `[09:34] Diego`).
- Formato do payload: `event_id`, `event_type` (`order.status_changed`), `timestamp` ISO 8601, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido (ex.: `total_cents`); **sem itens** — o cliente consulta `GET /orders/:id` se precisar (`[09:43] Diego`).
- **Limite de 64 KB**: acima disso há erro, sem truncar (`[09:23] Sofia`, `[09:24] Larissa`). O efeito desse erro sobre a mudança de status está em aberto no [RFC](../RFC.md).
- Headers: `Content-Type: application/json`, `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` (`[09:44] Sofia`, `[09:45] Diego`).

## Alternativas Consideradas

1. **Renderizar o payload no momento do envio** — descartado: reflete o estado *atual* do pedido, não o da mudança (`[09:52]`).
2. **Filtrar no momento do envio** — descartado: gravaria linhas inúteis na outbox (`[09:34]`).
3. **Truncar payloads grandes** — descartado: Sofia prefere erro explícito (`[09:23]`).

## Consequências

**Positivas**
- Evento imutável e coerente com a mudança que o originou, mesmo após retries longos.
- Outbox menor; trabalho do worker reduzido.

**Negativas / trade-offs**
- O custo de montar o payload é pago dentro da transação de `changeStatus`, aumentando levemente sua duração.
- Alterar a configuração de filtro de um webhook não afeta eventos já gravados.
- Dados no snapshot podem ficar defasados em relação ao pedido (aceito: é o objetivo).

## Referências
- Transcrição: `[09:23] Sofia`, `[09:24] Larissa`, `[09:33] Marcos`, `[09:34] Bruno`, `[09:43] Diego`, `[09:44] Sofia`, `[09:52] Larissa`
- Código: `src/modules/orders/order.service.ts` (`changeStatus`), `src/modules/orders/order.status.ts` (`OrderStatus`)
