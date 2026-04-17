# Comissões de Vendedores

Comissão é o que motiva o vendedor. Erros aqui geram conflitos internos e prejuízo.

## 1. Modelo de Comissão

O vendedor recebe um percentual sobre o valor da venda. Mas **quando** ele recebe e **sobre qual valor** precisa estar bem definido.

### Base de cálculo:

| Base | Descrição | Exemplo (venda de R$1.000) |
|:---|:---|:---|
| Valor Bruto | Sobre o total da venda | 5% × R$1.000 = R$50 |
| Valor Líquido | Descontando impostos e taxas | 5% × R$850 = R$42,50 |
| Lucro Bruto | Sobre a margem (venda - custo) | 10% × R$400 = R$40 |

> **Dica:** Comece com comissão sobre o **Valor Bruto** (mais simples). Evolua para Lucro Bruto quando o Plano de Contas estiver maduro.

### Momento do pagamento:

| Momento | Descrição | Risco |
|:---|:---|:---|
| Na venda (faturamento) | Paga quando o pedido é faturado | O cliente pode não pagar |
| No recebimento | Paga quando o CR é quitado | Mais justo, mas mais complexo |
| Misto | 50% na venda, 50% no recebimento | Equilíbrio |

## 2. Tipos de Comissão

| Tipo | Regra |
|:---|:---|
| **Fixa por percentual** | Todos os vendedores ganham X% |
| **Por faixa de meta** | Bateu 80% da meta: 3%. Bateu 100%: 5%. Bateu 120%: 7% |
| **Por categoria de produto** | Eletrônicos: 3%. Acessórios: 8%. Serviços: 10% |
| **Por categoria de cliente** | Varejo: 5%. Atacado: 2% |
| **Escalonada cumulativa** | 0-R$10k: 3%. R$10k-R$30k: 5%. R$30k+: 7% |

## 3. Multi-Empresa

- Cada vendedor pertence a uma `company_id`.
- A comissão é calculada **por empresa** onde a venda ocorreu.
- Um vendedor da Filial 1 não comissiona sobre vendas da Filial 2.
- A Matriz pode visualizar o total de comissões de todas as filiais (relatório consolidado).
- A comissão gera um **CP (Conta a Pagar)** no financeiro daquela empresa.

## 4. Metas de Vendas

Metas são complementares às comissões:

- **Meta mensal por vendedor:** R$50.000 em vendas.
- **Meta por equipe/loja:** Filial 2 deve faturar R$200.000/mês.
- **Dashboard:** Barra de progresso: "Vendedor João: R$38.000 / R$50.000 (76%)".

## 5. Campos Essenciais

- **Table: `sellers`** (ou vincular à tabela de `employees`)
    - `id`, `company_id`, `employee_id` (FK), `name`
    - `commission_type` (fixed | tiered | product_based)
    - `commission_rate` (percentual padrão)
    - `is_active`

- **Table: `commission_rules`** (para regras complexas)
    - `id`, `company_id`, `seller_id` (NULL = regra global)
    - `type` (product_category | customer_category | tiered)
    - `reference_id` (ID da categoria)
    - `rate` (percentual)
    - `min_amount`, `max_amount` (para faixas)

- **Table: `commissions`** (registros calculados)
    - `id`, `company_id`, `seller_id`, `order_id`
    - `base_amount` (valor sobre o qual foi calculado)
    - `rate`, `commission_amount`
    - `status` (pending | approved | paid)
    - `payment_trigger` (on_sale | on_receipt)
    - `financial_entry_id` (FK para o CP gerado)
    - `calculated_at`, `paid_at`

## 6. Estorno de Comissão

Se uma venda é **cancelada** ou **devolvida**:
- A comissão pendente é cancelada.
- Se a comissão já foi paga, gera um **débito** na folha do vendedor ou um lançamento de estorno.

## 7. Fase de Implementação
- **MVP:** Sem comissão (registro manual fora do sistema).
- **Fase 2:** Comissão fixa por percentual. Geração automática de CP.
- **Fase 3:** Regras por categoria, faixas de meta, estorno automático.

---
*Comissão transparente e automática evita conflitos. O vendedor vê quanto ganhou, o gestor vê quanto pagou.*
