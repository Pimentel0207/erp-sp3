# Ordem de Serviço e Operação de Serviços: Visão Geral

Este domínio cobre empresas que vendem execução de serviço, manutenção, atendimento técnico, horas e contratos recorrentes. Ele complementa vendas e fiscal quando o negócio não é apenas comércio ou indústria.

## Pilares do Domínio

| Pilar | Objetivo |
|:---|:---|
| Ordem de Serviço | Registrar abertura, execução e encerramento |
| Contratos de Serviço | Controlar recorrência, SLA e escopo contratado |
| Apontamento | Registrar horas, materiais e deslocamentos |
| Faturamento | Gerar cobrança e documento fiscal a partir da operação |
| Atendimento e Histórico | Preservar chamados, anexos e evidências do serviço |

## Regras Multi-Empresa Fundamentais

1. Cada OS pertence a uma `company_id` executora.
2. Contratos podem ser globais, mas faturamento e equipe executora são locais por empresa.
3. NFS-e deve refletir a origem operacional do serviço.
4. Materiais consumidos em serviço devem impactar estoque e custo corretamente.

## Entidades Principais

- `service_contracts`
- `service_orders`
- `service_order_items`
- `service_time_entries`
- `service_material_consumptions`
- `service_sla_rules`

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Ordem de serviço básica e faturamento simples |
| Fase 2 | Contratos recorrentes, SLA e apontamento |
| Fase 3 | Equipes externas, mobilidade e automações de serviço |

## Dependências Críticas

- CRM e Vendas.
- Fiscal.
- Financeiro.
- Estoque, quando houver consumo de material.

---
*Quando serviço faz parte do negócio, pedido de venda sozinho não representa a operação real.*
