# Módulo Financeiro: Visão Geral

Este documento organiza o planejamento completo do módulo financeiro. É o módulo mais sensível do ERP — erros aqui têm impacto direto em dinheiro real.

## Por que é complexo?
- Cada empresa (Matriz/Filial) tem seu próprio financeiro.
- Lançamentos precisam ser rastreáveis (quem fez, quando, por quê).
- Integração com outros módulos: uma venda gera uma conta a receber; uma compra gera uma conta a pagar.
- É necessário fechar o mês (competência) e não apenas registrar quando o dinheiro entra/sai (caixa).

## Pilares do Módulo Financeiro

| Pilar | Arquivo |
|:---|:---|
| Contas a Pagar e Receber (CP/CR) | [Finance_Payables_Receivables.md](./Finance_Payables_Receivables.md) |
| Fluxo de Caixa | [Finance_Cashflow.md](./Finance_Cashflow.md) |
| Plano de Contas (Contabilidade) | [Finance_Chart_of_Accounts.md](./Finance_Chart_of_Accounts.md) |
| Centro de Custo e Resultados | [Finance_Cost_Center.md](./Finance_Cost_Center.md) |
| Orçamento (Budget) | [Finance_Budget.md](./Finance_Budget.md) |
| Aprovação de Pagamentos | [Finance_Payment_Approval.md](./Finance_Payment_Approval.md) |
| Formas de Pagamento | [Finance_Payment_Methods.md](./Finance_Payment_Methods.md) |
| Impostos e Tributos (BR) | [Finance_Taxes.md](./Finance_Taxes.md) |
| Relatórios Financeiros | [Finance_Reports.md](./Finance_Reports.md) |

## Conceitos Chave (Glossário Rápido)

- **Conta a Pagar (CP):** Dinheiro que a empresa deve a terceiros (fornecedores, aluguel, salários).
- **Conta a Receber (CR):** Dinheiro que terceiros devem à empresa (clientes que compraram a prazo).
- **Fluxo de Caixa:** Registro de todo dinheiro que entrou e saiu de fato da conta bancária.
- **Regime de Caixa:** Registra receita/despesa quando o dinheiro move de fato.
- **Regime de Competência:** Registra receita/despesa quando o fato ocorre (a venda, não o recebimento). Mais acurado para gestão.
- **Plano de Contas:** Classificação hierárquica de todas as receitas e despesas (ex: Receita > Receita de Vendas > Produto X).
- **Centro de Custo:** Agrupa despesas por departamento ou projeto (ex: Comercial, TI, Logística).
- **Conciliação Bancária:** Comparar o que está no sistema com o extrato bancário real.
- **DRE:** Demonstração do Resultado do Exercício — mostra se a empresa dá lucro ou prejuízo.

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| MVP | CP/CR, Fluxo de Caixa básico, Formas de Pagamento, Relatórios simples |
| Fase 2 | Plano de Contas, Centro de Custo, Orçamento, Aprovação de pagamentos, DRE |
| Fase 3 | Impostos automáticos, Conciliação Bancária, Balanço Patrimonial |
| Fase 4 | Integração NF-e / SEFAZ, SPED, múltiplas moedas |

---
*Regra de ouro: comece pelo CP e CR. Tudo o mais deriva deles.*
