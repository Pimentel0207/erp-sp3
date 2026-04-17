# Contas a Pagar e a Receber (CP/CR)

O coração do financeiro. Toda entrada e saída de dinheiro começa aqui.

## 1. Contas a Receber (CR) — O que vão te pagar

### O que é?
Qualquer dinheiro que a empresa tem direito de receber mas ainda não recebeu.
- Uma venda feita no crediário.
- Uma NF emitida a prazo de 30 dias.
- Uma parcela de contrato mensal.

### Ciclo de vida de um CR

```
[Emissão (Venda/NF)] → [Aberto] → [Vencendo em breve] → [Vencido] → [Recebido/Quitado]
                                                                     ↘ [Inadimplente] → [Negociado]
```

### Campos essenciais
- `id`, `company_id`, `cliente`, `descricao`, `valor_original`
- `data_emissao`, `data_vencimento`, `data_recebimento`
- `status`: Aberto | Recebido | Vencido | Cancelado | Renegociado
- `parcela_atual` / `total_parcelas` (para parcelados)
- `origem`: Venda | Manual | Contrato Recorrente
- `categoria` (vínculo com Plano de Contas)

### Regras importantes
- Um CR pode ser gerado **automaticamente** quando uma Venda a prazo é finalizada.
- Recebimento parcial deve ser permitido (o cliente paga metade hoje).
- Juros e multa por atraso devem ser configuráveis por empresa.

---

## 2. Contas a Pagar (CP) — O que você deve pagar

### O que é?
Qualquer compromisso financeiro da empresa com terceiros.
- Fatura do fornecedor.
- Aluguel mensal.
- Salários (folha).
- Conta de luz, internet.

### Ciclo de vida de um CP

```
[Lançamento] → [Agendado] → [Vencendo em breve] → [Vencido] → [Pago/Quitado]
                                                               ↘ [Cancelado]
```

### Campos essenciais
- `id`, `company_id`, `fornecedor/credor`, `descricao`, `valor_original`
- `data_lancamento`, `data_vencimento`, `data_pagamento`
- `status`: Agendado | Pago | Vencido | Cancelado
- `parcela_atual` / `total_parcelas`
- `recorrente`: Sim/Não (ex: aluguel todo mês)
- `categoria` (vínculo com Plano de Contas)

### Regras importantes
- CP recorrentes devem ser gerados automaticamente pelo sistema (ex: aluguel cria um CP novo todo dia 5 do mês).
- Pagamentos parciais devem ser permitidos.
- Aprovação em dois níveis para CPs acima de determinado valor (configurável).

---

## 3. Multi-empresa no CP/CR
- Cada lançamento pertence a uma `company_id`.
- Um Admin da Matriz pode visualizar CP/CR de todas as filiais de forma consolidada.
- Transferências entre empresas do grupo geram um CP em uma e um CR em outra simultaneamente.

---

## 4. Integrações com outros módulos
| Módulo | O que gera |
|:---|:---|
| Vendas | CR automático para vendas a prazo |
| Compras/Estoque | CP automático para notas de entrada |
| RH / Folha | CP recorrente para salários |
| Manual | Lançamentos avulsos pelo financeiro |

---

## 5. Tabelas de Banco (Esboço)

- **Table: `financial_entries`** (unifica CP e CR)
    - `id`, `company_id`, `type` (payable | receivable)
    - `entity_name` (cliente ou fornecedor), `entity_id` (FK opcional)
    - `description`, `amount`, `amount_paid`
    - `issue_date`, `due_date`, `payment_date`
    - `status`, `is_recurring`, `recurrence_day`
    - `installment_current`, `installment_total`
    - `origin` (sale | purchase | manual | payroll)
    - `origin_id` (FK para o pedido de origem)
    - `chart_account_id` (FK para Plano de Contas)

---
*Próximo passo: planejar o Fluxo de Caixa, que consolida os recebimentos e pagamentos reais.*
