# Arquitetura de Integrações: Visão Geral

Integrações são a malha que conecta o ERP a serviços externos e, quando necessário, a componentes internos desacoplados. Em um sistema com fiscal, bancos, notificações e automações, essa arquitetura precisa ser explícita.

## Objetivos da Camada de Integração

- Padronizar comunicação com serviços externos.
- Reduzir acoplamento entre módulos e conectores.
- Garantir idempotência, rastreabilidade e segurança.
- Suportar reprocessamento e observabilidade operacional.

## Tipos de Integração do ERP

| Categoria | Exemplos |
|:---|:---|
| Fiscal | SEFAZ, prefeituras, provedores de NFS-e |
| Bancária | CNAB, APIs bancárias, PIX, DDA |
| Comunicação | E-mail, SMS, WhatsApp, push |
| Comercial | E-commerce, marketplaces, CRM externo |
| Identidade | SSO, diretórios corporativos |
| Analítica | Data warehouse, BI, exportações e eventos |

## Princípios Arquiteturais

1. **Contract-first:** integração nasce com contrato e payload definidos.
2. **Idempotência:** reenvio não pode duplicar efeito colateral.
3. **Segurança por padrão:** autenticação, assinatura, segregação de segredos e auditoria.
4. **Assincronismo quando necessário:** integrações externas não devem travar toda operação do ERP.
5. **Observabilidade total:** cada tentativa precisa ter status, tempo, erro e possibilidade de reprocessamento.

## Componentes Recomendados

- API Gateway para integrações síncronas.
- Webhook Gateway para eventos externos.
- Event Bus / fila assíncrona para processamento desacoplado.
- Workers/Connectors especializados por domínio.
- Dead Letter Queue para falhas permanentes.
- Painel de monitoramento e reprocessamento no Admin Central.

## Regras Multi-Empresa Fundamentais

1. Credenciais e configuração de integrações devem poder variar por empresa.
2. Eventos externos precisam carregar `company_id` ou regra clara de roteamento.
3. Erros de integração não podem perder a origem operacional que os gerou.
4. Reprocessamento deve manter vínculo com o evento original.
5. Integrações consolidadas da matriz não podem operar dados locais sem política explícita.

## Entidades Principais

- `integration_endpoints`
- `integration_credentials`
- `integration_subscriptions`
- `integration_jobs`
- `integration_job_attempts`
- `webhook_events`
- `idempotency_keys`
- `dead_letter_messages`
- `connector_health_checks`

## Fluxo Principal

```text
[Evento no ERP]
    -> [Contrato de integração selecionado]
    -> [Mensagem assinada / serializada]
    -> [Fila ou API]
    -> [Connector processa]
    -> [Resposta / webhook / erro]
    -> [Monitoramento e reprocessamento]
```

## Políticas Recomendadas

- Retry com backoff exponencial.
- Timeouts e circuit breakers.
- Assinatura de webhook e validação de origem.
- Versionamento de contratos.
- Allowlist de destinos.
- Mascaramento de payload sensível em logs.

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Contratos básicos, integração síncrona e monitor simples |
| Fase 2 | Fila assíncrona, retries, DLQ e painéis operacionais |
| Fase 3 | Webhooks assinados, catálogo de conectores e observabilidade avançada |
| Fase 4 | Plataforma de integração interna com versionamento e autosserviço controlado |

## Dependências Críticas

- Segurança.
- Observabilidade.
- Admin Central.
- Fiscal, Tesouraria, CRM e notificações.

---
*Integração sem arquitetura vira coleção de exceções. Integração com arquitetura vira plataforma.*
