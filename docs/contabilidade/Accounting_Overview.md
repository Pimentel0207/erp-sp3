# Módulo de Contabilidade: Visão Geral

Contabilidade é a camada que transforma eventos operacionais em escrituração formal. Ela não substitui o financeiro; ela organiza o reflexo contábil de compras, vendas, folha, estoque, fiscal, tesouraria e intercompany.

## Por que esse módulo é indispensável?

- O financeiro mostra compromisso e caixa; a contabilidade mostra patrimônio, resultado e posição formal da empresa.
- Sem contabilidade integrada, cada fechamento depende de retrabalho manual.
- Em grupo empresarial, cada empresa precisa ter sua própria escrituração e o grupo precisa consolidar resultados.
- Estoque, fiscal, folha e produção precisam gerar reflexo contábil consistente.

## Pilares do Módulo

| Pilar | Objetivo |
|:---|:---|
| Plano de Contas Contábil | Classificar patrimônio, resultado e contas de controle |
| Lançamentos Automáticos | Gerar partidas dobradas a partir dos eventos do ERP |
| Lançamentos Manuais Controlados | Permitir ajustes com trilha de auditoria e aprovação |
| Fechamento Contábil | Encerrar períodos com travas e validações |
| Conciliação | Garantir aderência entre financeiro, fiscal, estoque e contabilidade |
| Consolidação | Unir empresas do grupo com regras de eliminação e visão consolidada |

## Regras Multi-Empresa Fundamentais

1. Toda escrituração pertence a uma `company_id`.
2. Cada empresa pode ter seu plano contábil local, mas com mapeamento obrigatório para uma estrutura consolidada do grupo.
3. Eventos operacionais devem gerar lançamento contábil por template; não se deve depender de digitação manual recorrente.
4. Fechamento contábil bloqueia alteração retroativa, salvo permissão especial com reabertura formal.
5. Estornos e ajustes nunca sobrescrevem histórico; devem gerar novos lançamentos com referência ao movimento original.

## Eventos que Devem Gerar Reflexo Contábil

- Faturamento de venda.
- Recebimento de cliente.
- Entrada de compra.
- Pagamento a fornecedor.
- Folha, encargos e provisões.
- Produção, consumo de insumos e entrada de acabado.
- Depreciação de ativo.
- Tributos apurados e recolhidos.
- Operações intercompany.

## Entidades Principais

- `accounting_books`
- `accounting_periods`
- `accounting_policies`
- `journal_entries`
- `journal_entry_lines`
- `accounting_event_templates`
- `accounting_mappings`
- `reconciliation_items`
- `consolidation_batches`
- `elimination_entries`

## Fluxo Principal

```text
[Evento operacional confirmado]
        -> [Template contábil identifica débito/crédito]
        -> [Lançamento contábil gerado]
        -> [Conciliação com origem]
        -> [Fechamento do período]
        -> [Balancete / Balanço / DRE / Consolidação]
```

## Relatórios Essenciais

- Diário.
- Razão.
- Balancete.
- Balanço Patrimonial.
- DRE contábil.
- Livro caixa e auxiliares, quando aplicável.
- Conciliação entre saldos operacionais e contábeis.
- Consolidação do grupo com eliminações.

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Plano contábil, templates contábeis e lançamentos automáticos básicos |
| Fase 2 | Fechamento, balancete, razão, diário e conciliações |
| Fase 3 | Consolidação multiempresa, eliminações e integrações avançadas |
| Fase 4 | Contabilidade gerencial avançada, centros de resultado e análises multicritério |

## Dependências Críticas

- Financeiro: CP, CR, caixa, tesouraria.
- Fiscal: tributos, notas e apurações.
- Estoque: custo, movimentação, inventário.
- RH/DP: salários, encargos e provisões.
- Produção: custo industrial e apontamentos.
- Intercompany: espelhamento e eliminação.

---
*Em ERP completo, contabilidade não é um apêndice. É a trilha oficial de tudo o que a operação movimenta.*
