# ADR-005: Worker em processo separado com polling a cada 2 segundos

- **Status:** Aceito
- **Data:** 2026-12-14
- **Decisores:** Diego, Larissa, Bruno, Marcos

## Contexto

Alguém precisa ler a outbox (ADR-001) e enviar os HTTP calls. O requisito de negócio é "tempo real" = **menos de 10 segundos** (`[09:02] Marcos`). Hoje `src/server.ts` só sobe a API Express; não há worker, scheduler ou cron.

## Decisão

- O worker é um **processo separado da API**, para que um restart da API não perca o worker (`[09:11] Diego`).
- Novo entry-point **`src/worker.ts`** ao lado de `src/server.ts`, executado por `npm run worker` (`[09:11] Larissa`).
- **Polling a cada 2 s**, buscando os pendentes mais antigos em batch pequeno (`[09:09] Diego`, `[09:10] Larissa`). Latência mínima no pior caso: 2 s.
- Mesmo banco e mesma stack, porém com **`PrismaClient` próprio** (o client é por processo) usando a mesma `DATABASE_URL` (`[09:29] Diego`, `[09:30] Bruno`).
- **Um único worker** nesta fase. Escalar para vários (particionar por `order_id` ou lock pessimista) fica como problema futuro (`[09:13] Diego`).

## Alternativas Consideradas

1. **Trigger / listener do MySQL** — descartado: MySQL não tem `LISTEN/NOTIFY` como o Postgres; trigger só executa SQL (`[09:09] Diego`).
2. **Worker dentro do processo da API** — descartado: restart da API perderia o worker (`[09:11] Diego`).
3. **Fila externa (Redis Streams)** — descartada em [ADR-001](ADR-001-outbox-no-mysql.md).

## Consequências

**Positivas**
- 2 s de polling atende com folga o requisito de <10 s.
- Isolamento de falhas e de deploy entre API e worker; nenhuma infraestrutura nova.

**Negativas / trade-offs**
- Consultas periódicas ao MySQL mesmo sem eventos.
- Single-worker é ponto único de throughput; escala horizontal exigirá decisão adicional (questão em aberto no RFC).
- A lógica de "claim" de linhas em `processando` não foi detalhada na reunião; será proposta no FDD.
- Segundo processo para operar e monitorar.

## Referências
- Transcrição: `[09:02] Marcos`, `[09:09] Diego`, `[09:10] Larissa`, `[09:11] Diego`, `[09:11] Larissa`, `[09:13] Diego`, `[09:29] Diego`
- Código: `src/server.ts`, `src/config/database.ts`, `package.json` (scripts)
