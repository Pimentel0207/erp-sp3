# Workflow, Aprovações e Notificações: Visão Geral

Workflow é a camada que coordena decisões, aprovações e tarefas entre módulos. Em vez de cada área implementar seu próprio fluxo isolado, o ERP deve ter uma engine comum e parametrizável.

## Onde o Workflow é Necessário

- Aprovação de compra.
- Aprovação de pagamento.
- Aprovação de desconto comercial.
- Divergência em recebimento.
- Ajuste de estoque.
- Mudança cadastral sensível.
- Reabertura de período.
- Exceções fiscais e operacionais.

## Pilares do Domínio

| Pilar | Objetivo |
|:---|:---|
| Engine de Workflow | Orquestrar estados, etapas e responsáveis |
| Aprovação por Alçada | Respeitar valor, empresa, centro de custo e perfil |
| Inbox de Tarefas | Concentrar pendências operacionais do usuário |
| Notificações | Enviar alertas, lembretes e avisos de SLA |
| Escalonamento | Reencaminhar tarefas atrasadas ou não tratadas |
| Auditoria | Registrar quem aprovou, rejeitou, delegou ou expirou |

## Canais de Notificação

Os canais concretos de notificação do ERP são:

- `in_app`
- `email`
- `push`
- `whatsapp`
- `sms`

O detalhamento de política por canal, prioridade, templates e providers está em [Notification_Channels_Overview.md](../notificacoes/Notification_Channels_Overview.md).

## Regras Multi-Empresa Fundamentais

1. Todo fluxo deve carregar contexto de empresa, módulo e tipo de evento.
2. Alçadas podem variar por empresa, política global e papel funcional.
3. Delegação temporária deve ser auditável e reversível.
4. Aprovação por exceção nunca pode apagar a regra original.
5. Notificações devem respeitar preferência de canal, criticidade e escopo de acesso.

## Entidades Principais

- `workflow_definitions`
- `workflow_steps`
- `workflow_instances`
- `workflow_tasks`
- `approval_rules`
- `task_delegations`
- `notification_templates`
- `notification_deliveries`
- `escalation_rules`

## Fluxo Principal

```text
[Evento gera necessidade de decisão]
        -> [Workflow identifica regra]
        -> [Tarefa entra na inbox]
        -> [Aprovado / rejeitado / devolvido]
        -> [Notificações e escalonamento]
        -> [Módulo de origem segue ou bloqueia]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Aprovação simples por alçada e inbox básica |
| Fase 2 | Notificações multicanal, SLA e escalonamento |
| Fase 3 | Delegação, workflows parametrizáveis e histórico avançado |
| Fase 4 | Orquestração complexa com múltiplos ramos e automações |

## Dependências Críticas

- Admin Central.
- Permissões.
- Segurança.
- Compras, Financeiro, Estoque, Fiscal e Cadastros Mestres.
- Camada de notificações multicanal.

---
*Quando workflow é comum e bem desenhado, a regra vive em um lugar só e o ERP inteiro fica mais coerente.*
