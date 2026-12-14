# ADR-004: Garantia de entrega at-least-once com `X-Event-Id` para deduplicação

- **Status:** Aceito
- **Data:** 2026-12-14
- **Decisores:** Diego, Larissa, Sofia, Marcos

## Contexto

Com retry (ADR-002) e processo separado (ADR-005), uma entrega pode ser feita mais de uma vez — por exemplo, o cliente processa o evento mas a resposta expira. É preciso escolher a semântica de entrega e como o cliente lida com duplicados.

## Decisão

- Semântica **at-least-once**: o cliente pode receber o mesmo evento mais de uma vez (`[09:24] Diego`).
- Cada evento recebe um **UUID (`event_id`) gerado no momento da inserção na outbox**, enviado no header **`X-Event-Id`** e no payload; o cliente deduplica por ele (`[09:25] Diego`).
- A regra será destacada na documentação do portal de desenvolvedor (`[09:26] Marcos`).
- Ordering: apenas por `order_id`, enquanto houver um único worker; **não há ordering global** — limitação conhecida (`[09:12] Diego`, `[09:13] Larissa`, `[09:14] Marcos`).

## Alternativas Consideradas

1. **Exactly-once** — descartada: exige coordenação dos dois lados e é muito mais complexa (`[09:25] Diego`).
2. **At-most-once** — não discutida; perderia eventos em falhas, incompatível com o retry decidido.

## Consequências

**Positivas**
- Simples de implementar e compatível com a prática de mercado (Stripe, GitHub — `[09:25] Diego`).
- Nenhuma perda de evento em falhas transitórias.

**Negativas / trade-offs**
- Responsabilidade de idempotência passa ao cliente (`[09:25] Sofia` levantou esse ponto).
- A ordem por `order_id` só vale enquanto não há retentativa: um evento reagendado pode chegar depois de eventos posteriores do mesmo pedido. Reter os posteriores não foi discutido e está em aberto no [RFC](../RFC.md).

## Referências
- Transcrição: `[09:12] Diego`, `[09:13] Larissa`, `[09:24] Diego`, `[09:25] Diego`, `[09:25] Sofia`, `[09:26] Marcos`
- Código: `prisma/schema.prisma` (convenção de ids UUID `Char(36)`)
