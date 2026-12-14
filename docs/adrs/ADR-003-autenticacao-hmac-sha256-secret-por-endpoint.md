# ADR-003: Autenticação das entregas com HMAC-SHA256 e secret por endpoint

- **Status:** Aceito
- **Data:** 2026-12-14
- **Decisores:** Sofia (Segurança), Larissa, Diego, Bruno

## Contexto

O cliente precisa verificar que a requisição recebida veio realmente do OMS e não foi adulterada. A reunião também apontou o risco de vazamento de secrets: já houve cliente que expôs secret em log (`[09:22] Diego`).

## Decisão

- Cada entrega leva o header `X-Signature` com **HMAC-SHA256 calculado sobre o corpo** do request (`[09:20] Sofia`, `[09:22] Sofia`).
- **Uma secret por endpoint** cadastrado (não global), guardada na tabela de configuração junto de `url`, `customer_id` e estado ativo (`[09:21] Sofia`, `[09:21] Bruno`).
- A secret é **gerada pela plataforma** e devolvida na criação do endpoint (`[09:31] Marcos`).
- **Rotação** via endpoint da API; a secret antiga permanece válida por **24 h** (grace period) em paralelo à nova (`[09:21] Sofia`). Como o OMS é quem assina, propõe-se (não discutido na reunião) enviar duas assinaturas em `X-Signature` durante o grace, para o cliente validar com qualquer uma das secrets.
- A URL cadastrada deve ser `https`; `http` é rejeitada na validação Zod (`[09:23] Sofia`).
- `X-Timestamp` acompanha a requisição para permitir ao cliente detectar replay (`[09:44] Diego`). Como a assinatura cobre só o corpo, o header não é protegido; ver Consequências.

## Alternativas Consideradas

1. **Secret global única** — descartada: se vazar, compromete todos os clientes (`[09:21] Sofia`).
2. **Sem assinatura (apenas HTTPS)** — não discutida como opção formal; descartada implicitamente pela exigência de verificação de origem por parte de Sofia.

## Consequências

**Positivas**
- Vazamento fica contido a um endpoint; rotação não gera indisponibilidade graças ao grace period.
- HMAC-SHA256 é padrão de mercado (`[09:20] Sofia`) e usa `node:crypto`, sem dependência nova.

**Negativas / trade-offs**
- Mais estado a gerenciar (duas secrets válidas durante a rotação).
- **Lacuna:** a reunião não definiu se a secret é armazenada em texto claro ou cifrada, nem o formato exato do `X-Signature` (prefixo/encoding). Registrado como questão em aberto no [RFC](../RFC.md).
- `X-Timestamp` fora da assinatura pode ser alterado num reenvio; sozinho não garante proteção contra replay. Levar à revisão de segurança.
- Exige 2 dias úteis de revisão de segurança antes do deploy (`[09:46] Sofia`).

## Referências
- Transcrição: `[09:20] Sofia`, `[09:21] Sofia`, `[09:22] Sofia`, `[09:23] Sofia`, `[09:31] Marcos`, `[09:44] Diego`
- Código: `src/shared/logger/index.ts` (lista `redact` deverá incluir campos de secret)
