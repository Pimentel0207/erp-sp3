# Módulo de CRM: Visão Geral

CRM organiza relacionamento comercial antes da venda. Ele acompanha leads, oportunidades e interações até a conversão em orçamento, pedido ou contrato.

## Diferença para o módulo de Vendas

- CRM trabalha o potencial de negócio.
- Vendas executa o pedido já negociado.
- O mesmo cliente pode existir sem oportunidade, e a mesma oportunidade pode existir antes do cadastro fiscal completo do cliente.

## Pilares do Módulo

| Pilar | Objetivo |
|:---|:---|
| Gestão de Leads | Capturar e qualificar contatos |
| Contas e Contatos | Organizar empresas, decisores e relacionamentos |
| Funil de Vendas | Acompanhar estágios, probabilidade e próximos passos |
| Histórico de Interações | Registrar reuniões, e-mails, ligações e tarefas |
| Agenda Comercial | Compromissos, follow-ups e SLA de atendimento |
| Conversão para Vendas | Gerar orçamento, pedido ou cadastro definitivo |

## Regras Multi-Empresa Fundamentais

1. Lead e conta podem ser globais ao grupo, mas a oportunidade deve ter empresa responsável.
2. Uma oportunidade pode ser compartilhada entre matriz e filial, desde que exista dono e etapa claros.
3. Conversão para cliente deve respeitar cadastro fiscal e financeiro por empresa.
4. Histórico de interação precisa ser consolidado sem expor dados comerciais para empresas sem permissão.
5. Metas e pipeline devem suportar visão por usuário, equipe, empresa e consolidado do grupo.

## Entidades Principais

- `leads`
- `accounts`
- `contacts`
- `opportunities`
- `pipeline_stages`
- `activities`
- `interaction_logs`
- `sales_playbooks`
- `campaign_sources`

## Fluxo Principal

```text
[Lead] -> [Qualificação] -> [Oportunidade]
                            -> [Proposta/Orçamento]
                            -> [Conversão para cliente]
                            -> [Pedido de venda]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| MVP | Leads, oportunidades, funil simples e histórico de interações |
| Fase 2 | Tarefas, agenda, conversão para orçamento/pedido e relatórios comerciais |
| Fase 3 | Automação comercial, campanhas, SLA e playbooks de venda |
| Fase 4 | Integração com e-mail, WhatsApp, telefonia e score de oportunidade |

## Dependências Críticas

- Vendas: conversão em orçamento e pedido.
- Administração Central: equipes, usuários, metas e visões consolidadas.
- Permissões: acesso por carteira, equipe ou empresa.

---
*CRM bem desenhado reduz perda de oportunidade e evita que a operação comercial comece já no pedido, quando o relacionamento deveria ter começado antes.*
