# ADR-002: Política de retry com backoff exponencial e DLQ em tabela separada

- **Status:** Aceito
- **Data:** 2026-12-14
- **Decisores:** Larissa, Diego, Bruno, Marcos

## Contexto

Endpoints de clientes podem ficar indisponíveis (inclusive por manutenção planejada de ~2 h, caso já ocorrido — `[09:16] Diego`). É preciso decidir quantas vezes e com que intervalos reenviar, e o que fazer com eventos que nunca são entregues, sem deixar eventos "pendurados" para sempre.

## Decisão

- **5 tentativas** com backoff de **1 min, 5 min, 30 min, 2 h e 12 h** (`[09:17] Larissa`), lidas como **5 retentativas após o envio inicial** (até 6 envios). Essa leitura vem de Diego medir o total "entre primeira falha e última tentativa" e foi adotada como proposta, já que a reunião fala em "total 5 tentativas" (`[09:48] Larissa`). A soma dos intervalos é de ~14h36 ("quase 15 horas" — `[09:17] Diego`).
- Esgotadas as retentativas, o evento é movido para a tabela **`webhook_dead_letter`** (DLQ), com payload, motivo da falha e timestamp (`[09:18] Diego`).
- **Replay manual** via `POST /admin/webhooks/dead-letter/:id/replay`: recoloca o evento na outbox como pendente. Exige role `ADMIN` (reuso de `requireRole`) e registra em log quem executou (`[09:36] Sofia`, `[09:36] Larissa`).
- **Timeout** de 10 s por chamada HTTP; sem resposta é falha e entra no retry (`[09:42] Diego`).

## Alternativas Consideradas

1. **Retry indefinido** — descartado: evento fica pendurado se o cliente desaparecer (`[09:15] Diego`).
2. **3 tentativas** (proposta de Bruno) — descartado: 3 tentativas em ~30 min "matariam" o evento numa manutenção de 2 h (`[09:16] Diego`).
3. **Marcar `failed` na própria outbox** em vez de tabela separada — descartado: a leitura da outbox fica mais limpa e a DLQ serve de evidência para debug e reprocessamento (`[09:18] Diego`).

## Consequências

**Positivas**
- Janela de recuperação de ~15 h cobre manutenções e indisponibilidades longas.
- Outbox permanece enxuta; DLQ é auditável e reprocessável.

**Negativas / trade-offs**
- Eventos podem chegar atrasados em até ~15 h; o cliente precisa tolerar isso (ver [ADR-004](ADR-004-entrega-at-least-once-com-x-event-id.md)).
- Uma tabela a mais para manter e um endpoint administrativo a proteger.
- Sem notificação automática ao cliente quando um evento vai para a DLQ (aviso por e-mail ficou para fase futura — `[09:37] Larissa`).

## Referências
- Transcrição: `[09:15] Diego`, `[09:16] Bruno`, `[09:17] Larissa`, `[09:18] Diego`, `[09:36] Sofia`, `[09:42] Diego`
- Código: `src/middlewares/auth.middleware.ts` (`requireRole`)
