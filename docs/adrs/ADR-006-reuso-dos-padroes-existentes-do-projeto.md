# ADR-006: Reuso máximo dos padrões existentes do projeto

- **Status:** Aceito
- **Data:** 2026-12-14
- **Decisores:** Larissa, Bruno

## Contexto

O OMS já possui convenções consolidadas: módulos por domínio em `src/modules/<x>/` (controller, routes, schemas, service, repository), erros tipados baseados em `AppError`, validação Zod, logger Pino e RBAC por `requireRole`. A feature de webhooks poderia introduzir seus próprios padrões, mas isso aumentaria a superfície de manutenção.

## Decisão

"Reuso máximo" (`[09:30] Larissa`):

- Novo módulo **`src/modules/webhooks/`** com controller, service, repository, routes e schemas, como `orders`, `customers` etc. (`[09:27] Bruno`). Registro nos pontos de wiring existentes: `buildControllers` em `src/app.ts` e `buildApiRouter` em `src/routes/index.ts`.
- Erros: reusar `AppError` (`src/shared/errors/app-error.ts`) e as classes de `src/shared/errors/http-errors.ts`; códigos novos com prefixo **`WEBHOOK_`** (`[09:28] Bruno`, `[09:29] Larissa`).
- Tratamento de erro central: `src/middlewares/error.middleware.ts` já cobre `AppError`, Zod e Prisma (`[09:29] Bruno`).
- Logging: **Pino** existente (`src/shared/logger/index.ts`), sem biblioteca nova.
- Validação: schemas **Zod** + `validate` (`src/middlewares/validate.middleware.ts`).
- Autorização: `requireRole` de `src/middlewares/auth.middleware.ts` para as rotas administrativas (`[09:36] Larissa`).
- Integração com pedidos: o evento é gravado dentro da transação de `changeStatus` em `src/modules/orders/order.service.ts`, via função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `tx` e não o repository inteiro (`[09:41] Bruno`, `[09:41] Diego`).
- Banco: novos models em `prisma/schema.prisma` seguindo as convenções (UUID `Char(36)`, `@@map` em snake_case).

## Alternativas Consideradas

1. **Criar infraestrutura própria** (logger, hierarquia de erros, bootstrap) para o módulo — não discutida formalmente; rejeitada pela decisão de reuso máximo: duplicação e inconsistência com o resto da API.
2. **Injetar o `OrderRepository`/repository de webhooks em `changeStatus`** — preterida em favor de função pura que recebe `tx` (`[09:41] Diego`).

## Consequências

**Positivas**
- Menor curva de aprendizado e menos código novo; comportamento de erro e log consistente com a API.
- Revisão mais simples (padrão já conhecido pelo time).

**Negativas / trade-offs**
- Acopla a feature às convenções atuais (ex.: códigos de erro como strings soltas, sem enum central).
- `changeStatus` passa a depender de uma função do módulo de webhooks, criando acoplamento entre `orders` e `webhooks`.
- `requireRole` hoje só é aplicado em `src/modules/users/user.routes.ts`; seu uso em webhooks será o primeiro fora de usuários.

## Referências
- Transcrição: `[09:27] Bruno`, `[09:28] Bruno`, `[09:29] Larissa`, `[09:30] Larissa`, `[09:36] Larissa`, `[09:41] Bruno`
- Código: `src/modules/orders/order.service.ts`, `src/app.ts`, `src/routes/index.ts`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/shared/logger/index.ts`
