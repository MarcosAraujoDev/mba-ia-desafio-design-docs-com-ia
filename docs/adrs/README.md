# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) do projeto.
Cada decisão arquitetural relevante deve ser registrada aqui em arquivos individuais,
nomeados no formato `ADR-NNN-titulo-em-kebab-case.md`.

| ADR | Decisão |
|---|---|
| [ADR-001](ADR-001-outbox-no-mysql.md) | Outbox no MySQL |
| [ADR-002](ADR-002-retry-backoff-e-dlq.md) | Retry com backoff e DLQ |
| [ADR-003](ADR-003-autenticacao-hmac-sha256-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint |
| [ADR-004](ADR-004-entrega-at-least-once-com-x-event-id.md) | At-least-once com `X-Event-Id` |
| [ADR-005](ADR-005-worker-em-processo-separado-com-polling.md) | Worker separado com polling |
| [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md) | Reuso dos padrões existentes |
| [ADR-007](ADR-007-payload-snapshot-e-filtro-de-eventos-na-insercao.md) | Payload snapshot e filtro na inserção |
