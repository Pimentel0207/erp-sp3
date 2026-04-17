# Fluxo de Caixa

O fluxo de caixa mostra a movimentação real de dinheiro: o que entrou e saiu da conta bancária de fato.

## Diferença crucial: CP/CR vs Fluxo de Caixa

| | CP/CR | Fluxo de Caixa |
|:---|:---|:---|
| **O que registra?** | O compromisso futuro | O dinheiro que de fato moveu |
| **Quando registra?** | Na emissão/lançamento | No momento do pagto/recebimento |
| **Para que serve?** | Saber o que vou pagar/receber | Saber quanto tem na conta hoje |

> **Exemplo:** Você emitiu uma NF de R$1.000 para o cliente em 01/04 com vencimento em 30/04. Isso vira um **CR** em 01/04. O **Fluxo de Caixa** só registra em 30/04, quando o dinheiro entra de fato na conta.

## 1. Visões do Fluxo de Caixa

### Visão Diária
- Saldo de ontem + Entradas de hoje - Saídas de hoje = **Saldo de hoje**

### Visão Projetada (Futuro)
- Com base nos CP/CR em aberto, o sistema projeta como estará o caixa nos próximos 7, 30 ou 90 dias.
- Essencial para antecipar problemas ("Em 15 dias vou ficar negativo").

### Visão por Conta Bancária
- Cada empresa pode ter mais de uma conta bancária (Banco X, Banco Y, Caixa físico).
- O fluxo de caixa deve mostrar o saldo consolidado E separado por conta.

## 2. Contas Bancárias (Caixas)

Cada empresa gerencia suas próprias contas:

```
Empresa (Filial 1)
├── Conta Corrente Bradesco (saldo: R$12.000)
├── Conta Corrente Itaú    (saldo: R$8.500)
└── Caixa Físico           (saldo: R$1.200)
```

- **Transferência entre contas:** O sistema deve registrar quando o dinheiro sai de uma conta e entra em outra (não é receita nem despesa, é uma transferência interna).

## 3. Conciliação Bancária (Fase 2)
Comparar o extrato bancário real com os registros do sistema.

- Importar extrato via arquivo OFX/CSV.
- Sistema sugere o "par" de cada linha do extrato com um CP ou CR pago.
- Lançamentos no extrato sem par no sistema ficam sinalizados como "Não identificado".

## 4. Campos Essenciais

- **Table: `bank_accounts`**
    - `id`, `company_id`, `name`, `bank_name`, `agency`, `account_number`, `initial_balance`

- **Table: `cash_flow_entries`** *(geradas automaticamente quando um CP/CR é pago)*
    - `id`, `company_id`, `bank_account_id`
    - `type` (inflow | outflow | internal_transfer)
    - `amount`, `date`
    - `description`
    - `financial_entry_id` (FK para o CP/CR que originou)
    - `created_by` (usuário que confirmou)

## 5. KPIs do Fluxo de Caixa (Dashboard)
- **Saldo Atual Total** (consolidado de todas as contas).
- **Entradas Previstas (30 dias):** Soma dos CR a vencer.
- **Saídas Previstas (30 dias):** Soma dos CP a vencer.
- **Saldo Projetado (30 dias):** Saldo Atual + Entradas - Saídas.
- **Alerta de Saldo Negativo:** Se a projeção ficar negativa, alertar o gestor.

---
*Próximo passo: Plano de Contas — classificação de receitas e despesas.*
