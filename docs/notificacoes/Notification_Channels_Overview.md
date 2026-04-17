# Notificações e Canais de Entrega: Visão Geral

Este documento detalha a camada concreta de notificações do ERP. Ele complementa o módulo de workflow e define como os eventos do sistema chegam ao usuário pelos canais corretos.

## 1. Objetivo

- Entregar alertas e tarefas no canal adequado.
- Priorizar mensagens críticas sem poluir o usuário.
- Permitir rastreabilidade de envio, leitura, falha e reprocessamento.

## 2. Canais Suportados

| Canal | Uso principal | Quando usar |
|:---|:---|:---|
| `in_app` | Caixa interna do ERP | Sempre que a ação exigir rastreabilidade na interface |
| `email` | Resumos, alertas e aprovações | Eventos não imediatos ou com contexto mais longo |
| `push` | Ações rápidas em mobile/web | Lembretes e pendências urgentes |
| `whatsapp` | Comunicação operacional externa | Confirmações e alertas rápidos para usuários habilitados |
| `sms` | Último recurso e alta urgência | Falha em outros canais ou eventos muito críticos |

## 3. Tipos de Evento

- Aprovação pendente.
- Aprovação vencendo SLA.
- Tarefa delegada.
- Pedido bloqueado por regra.
- Divergência em recebimento.
- Título vencido ou liquidado.
- Emissão fiscal rejeitada.
- Falha de integração.
- Documento adicionado ou atualizado.
- Alerta de estoque mínimo.

## 4. Política de Prioridade

| Prioridade | Canais padrão | Exemplo |
|:---|:---|:---|
| `low` | `in_app` | Atualização informativa |
| `normal` | `in_app`, `email` | Nova tarefa de rotina |
| `high` | `in_app`, `email`, `push` | SLA próximo do vencimento |
| `critical` | `in_app`, `email`, `push`, `whatsapp`/`sms` | Falha bancária, fiscal ou bloqueio operacional grave |

## 5. Templates

### Estrutura mínima do template

- `template_code`
- `channel`
- `subject`
- `body`
- `variables_schema`
- `language_code`
- `is_active`

### Variáveis esperadas

- `company_name`
- `user_name`
- `task_title`
- `due_at`
- `document_number`
- `action_url`
- `priority`

## 6. Preferências por Usuário

Cada usuário poderá definir:

- canais habilitados por tipo de evento;
- janelas silenciosas;
- idioma preferido;
- recebimento de resumos ou alertas imediatos.

Perfis críticos podem ter políticas obrigatórias definidas pelo Admin Central, sem permitir desativação total de certos alertas.

## 7. Entidades Principais

- `notification_events`
- `notification_templates`
- `notification_template_versions`
- `notification_preferences`
- `notification_deliveries`
- `notification_providers`
- `notification_failures`

## 8. Fluxo Principal

```text
[Evento no ERP]
    -> [Motor de notificação identifica prioridade]
    -> [Escolhe canais permitidos]
    -> [Template é renderizado]
    -> [Envio para provider]
    -> [Status: sent / delivered / failed / read]
```

## 9. Regras Multi-Empresa Fundamentais

1. Todo evento deve carregar `company_id`, salvo alertas globais do grupo.
2. Preferências podem ser por usuário e por empresa quando o contexto exigir.
3. Templates corporativos podem ser herdados com override local controlado.
4. Mensagens não podem expor dados de empresas fora do escopo do destinatário.

## 10. Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | `in_app` e `email` com templates básicos |
| Fase 2 | `push`, preferência por usuário e SLA |
| Fase 3 | `whatsapp`, `sms`, políticas por prioridade e reprocessamento |
| Fase 4 | Resumos inteligentes, batching e automações orientadas a perfil |

## 11. Integrações Esperadas

- Provedor de e-mail transacional.
- Push web/mobile.
- WhatsApp Business API.
- Gateway SMS.
- Painel de monitoramento no Admin Central.

---
*Notificação boa não é a que dispara mais mensagens. É a que chega no canal certo, na hora certa, para a pessoa certa.*
