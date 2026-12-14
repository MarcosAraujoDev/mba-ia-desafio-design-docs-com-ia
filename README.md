# Design Docs com IA — Sistema de Webhooks de Notificação de Pedidos

> Enunciado original do desafio: [`.desafio/desafio.md`](.desafio/desafio.md)

## Sobre o desafio

A partir da transcrição de uma reunião técnica de ~55 minutos (`TRANSCRICAO.md`) e do código de um Order Management System já em produção (Node.js + TypeScript + Prisma + MySQL), o desafio era produzir o pacote de design docs da feature **Sistema de Webhooks de Notificação de Pedidos**: PRD, RFC, FDD, ADRs e um Tracker de rastreabilidade, sem inventar nada que não tenha origem na reunião ou no código e **sem alterar o código da aplicação**.

O trabalho consistiu menos em "escrever" e mais em **filtrar e ancorar**: separar o que foi decidido, o que foi descartado, o que foi adiado e o que ficou em aberto; ligar cada afirmação a um timestamp `[09:xx] Nome` ou a um arquivo real; e manter cada documento na sua altura (RFC propõe, ADR registra, FDD detalha, PRD justifica).

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Claude Code** (modelo Claude) | Orquestração geral, leitura do repositório, redação dos documentos, correções e verificações finais |
| **Subagente `critique-agent`** (somente leitura) | Revisão adversarial independente do pacote contra os critérios de aceite, a transcrição e o código; só lista correções |
| **Subagentes Explore do Claude Code** | Dois agentes de leitura em paralelo e somente leitura: um extraiu da transcrição decisões, requisitos, descartes e questões em aberto; outro mapeou o código (módulo `orders`, schema Prisma, erros, middlewares, testes) com citação de `arquivo:linha` |
| **Modo plano do Claude Code** | Plano aprovado antes de qualquer escrita, com lista de armadilhas a evitar |
| **Shell (grep/awk/sed)** | Verificações mecânicas: existência dos caminhos citados, seções dos ADRs, cálculo das proporções do Tracker, conferência dos timestamps |

## Workflow adotado

1. **Contextualização:** leitura do enunciado e exploração em paralelo da transcrição e do código (somente leitura), antes de qualquer documento.
2. **Plano:** consolidação dos fatos (decisões, detalhes, fora de escopo, questões em aberto, âncoras de código) e das armadilhas, aprovado pelo usuário.
3. **Ordem de produção** (a sugerida pelo enunciado): **ADRs → RFC → FDD → PRD → TRACKER → README.** As decisões formam o esqueleto; o PRD, por ser mais alto nível, virou consolidação.
4. **Verificação:** timestamps conferidos contra o texto da transcrição, caminhos de arquivo contra o repositório, seções obrigatórias e proporções do Tracker por script.
5. **Regra de honestidade:** o que não foi dito na reunião mas é necessário para implementar (ex.: nomes de tabelas auxiliares, códigos de erro extras, path de rotação de secret) está marcado como **"proposta FDD"** no documento e listado separadamente no Tracker; o que ficou indefinido (ex.: armazenamento da secret) virou **questão em aberto**, não decisão.

## Prompts customizados

**1. Extração dirigida da transcrição (filtrando o que NÃO entra)**

```text
Leia INTEIRO o TRANSCRICAO.md. Entregue um relatório estruturado, sempre citando
[hh:mm] Nome: (1) as decisões FECHADAS com números exatos (intervalos de backoff,
nº de tentativas, timeouts, headers, tabelas); (2) requisitos funcionais explícitos;
(3) itens DESCARTADOS ou ADIADOS e alternativas rejeitadas com o motivo;
(4) questões em aberto / não decididas; (5) ganchos citados com o código existente.
Seja exaustivo e fiel, sem inventar. Se algo foi mencionado mas não decidido, diga isso.
```

**2. Mapeamento do código como âncora de integração**

```text
Somente leitura. Mapeie com citações caminho:linha: o método changeStatus e a
transação, o schema Prisma (convenções de ids/nomes/índices), a hierarquia de erros,
os middlewares (auth, validate, error), o wiring em app.ts/routes, os testes.
Entregue: padrões a reutilizar, o ponto exato para inserir o evento na outbox dentro
da transação, a lista de caminhos reais e tudo o que NÃO existe (filas, eventos, worker).
```

**3. Verificação adversarial dos documentos já escritos**

```text
Compare cada timestamp citado nos docs com o texto de TRANSCRICAO.md e liste qualquer
fala atribuída ao falante errado, número divergente ou decisão apresentada como fechada
sem fala correspondente. Liste também caminhos de arquivo citados que não existem.
```

## Iterações e ajustes

Foram três ciclos principais: **geração**, **autoverificação** e **revisão independente seguida de correção**. Na geração e na autoverificação, os ajustes foram:

1. **`customer_id` no cadastro.** A primeira leitura da fala de Marcos (`[09:31]`: "customer_id implícito do JWT") levaria a documentar que o id vem do token. A correção de Larissa em `[09:32]` (body ou path, não JWT) prevalece; o FDD registra a correção e deixa "body vs path" como questão em aberto.
2. **Convenção de nome dos ADRs.** `docs/adrs/README.md` do boilerplate sugeria `0001-titulo.md`, mas o enunciado exige `ADR-NNN-titulo-em-kebab-case.md`; seguiu-se o enunciado.
3. **Backoff "quase 15 horas".** A soma literal de 1m+5m+30m+2h+12h é **14h36**, e Diego também falou em "janela de 12 ou 24 horas" para 5 tentativas. Os documentos usam os intervalos exatos e a expressão "~15 h", sem criar outro número; o FDD ainda sinaliza a ambiguidade entre "5 tentativas totais" e "1 envio + 5 retries".
4. **Detalhes não ditos que a IA tenderia a afirmar.** Tabelas `webhook_endpoints`/`webhook_deliveries`, mecanismo de *claim* de linhas, path `rotate-secret`, códigos `WEBHOOK_*` além dos três citados e a escolha de 2xx como sucesso não foram falados; ficaram rotulados como proposta, e o Tracker os separa dos itens com origem direta.
5. **Uso de `requireRole`.** A reunião fala em "reaproveitar o `requireRole` que já existe", mas no código ele só é usado em `src/modules/users/user.routes.ts`; os docs não afirmam que seja padrão em `orders`.
6. **Armazenamento da secret** (texto claro ou cifrada) e **formato de `X-Signature`** não foram discutidos: viraram questões em aberto e riscos, em vez de decisão inventada.
7. **Prazo (primeira versão, errada).** A primeira versão tratava "fim de novembro" e "três sprints" como conflito não conciliado; a revisão independente mostrou que isso não tem base (ver abaixo).
8. **Inconsistência na transcrição.** `[09:27]` Larissa diz "uma hora de reunião" com o relógio em 09:27; ignorada por não afetar nenhum requisito.
9. **Efeito colateral de ambiente.** Rodar `npm install` para destravar o build do hook de qualidade alterou o `package-lock.json`; a alteração foi revertida para respeitar a regra de não mexer no código/configuração.

### Revisão independente

Depois do primeiro commit, um subagente somente leitura revisou o pacote e **reprovou**: 4 achados bloqueantes e 27 no total. A autoverificação por script não tinha pegado nenhum deles, porque conferia existência (timestamps e caminhos), não significado nem comportamento do código. Os principais:

- **Critério de aceite falho:** só 1 endpoint do FDD tinha exemplo de request e de response.
- **Rotação de secret inviável:** quem assina é o OMS, então "a secret antiga vale por 24 h" não funciona com uma assinatura só. O FDD agora propõe duas assinaturas durante o grace.
- **Código de erro impossível:** os documentos esperavam `WEBHOOK_INVALID_URL` para URL `http` validada no Zod, mas `validate.middleware.ts` converte todo `ZodError` em `VALIDATION_ERROR`.
- **FKs que quebrariam APIs existentes:** excluir pedido ou cliente passaria a falhar, contrariando a frase "nenhuma API muda". O modelo de dados foi redesenhado.
- **Prazo:** o "fim do trimestre" da ameaça da Atlas (`[09:00]`) tinha sumido, e o "conflito" com os 3 sprints era inferência sem base.
- **Conteúdo sem origem no PRD:** ERP/WMS, time de Suporte e piloto. Removidos ou marcados como proposta.
- **Falhas de desenho:** ordem por pedido quebrada pelo retry, "5 tentativas" contado de formas diferentes, replay sem colunas para ser implementado, redirect contornando o https.
- **Riscos do código existente não registrados:** `/auth/register` é público e aceita `ADMIN`; usuário não é vinculado a cliente.
- **Tracker:** critérios de aceite, objetivos e riscos sem linha própria, e IDs diferentes dos usados no PRD.

### Segundo ciclo de revisão

O mesmo revisor confirmou os 4 bloqueantes como resolvidos e achou problemas introduzidos pelas próprias correções: a leitura "5 retentativas" aparecia no RFC como decisão fechada (a reunião diz "total 5 tentativas" em `[09:48]`), e uma linha nova do Tracker citava uma fala que não sustentava o conteúdo. Esses e os achados menores restantes foram corrigidos e conferidos por script e releitura, sem um terceiro ciclo de revisão.

**Limitação conhecida:** não houve revisão humana; as marcações "proposta FDD" e as questões em aberto do [RFC](docs/RFC.md) precisam ser validadas pelos participantes da reunião.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/PRD.md`](docs/PRD.md) — por que e o quê
2. [`docs/RFC.md`](docs/RFC.md) — proposta, alternativas e questões em aberto
3. [`docs/adrs/`](docs/adrs/) — decisões isoladas:
   - [ADR-001 Outbox no MySQL](docs/adrs/ADR-001-outbox-no-mysql.md)
   - [ADR-002 Retry, backoff e DLQ](docs/adrs/ADR-002-retry-backoff-e-dlq.md)
   - [ADR-003 HMAC-SHA256 com secret por endpoint](docs/adrs/ADR-003-autenticacao-hmac-sha256-secret-por-endpoint.md)
   - [ADR-004 At-least-once com X-Event-Id](docs/adrs/ADR-004-entrega-at-least-once-com-x-event-id.md)
   - [ADR-005 Worker separado com polling](docs/adrs/ADR-005-worker-em-processo-separado-com-polling.md)
   - [ADR-006 Reuso dos padrões existentes](docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
   - [ADR-007 Payload snapshot e filtro na inserção](docs/adrs/ADR-007-payload-snapshot-e-filtro-de-eventos-na-insercao.md)
4. [`docs/FDD.md`](docs/FDD.md) — como construir (fluxos, contratos, erros, integração com o código)
5. [`docs/TRACKER.md`](docs/TRACKER.md) — origem de cada item na transcrição ou no código

Insumos: [`TRANSCRICAO.md`](TRANSCRICAO.md) (não alterada) e o código em `src/`, `prisma/`, `tests/` (não alterado).
