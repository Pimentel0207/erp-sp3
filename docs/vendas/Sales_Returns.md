# Devoluções e Trocas

Devoluções são o oposto de uma venda. Elas impactam **estoque**, **financeiro** e **comissões** simultaneamente.

## 1. Tipos de Devolução

| Tipo | Descrição | Impacto |
|:---|:---|:---|
| **Devolução Total** | Todos os itens do pedido voltam | CR cancelado ou Nota de Crédito |
| **Devolução Parcial** | Apenas alguns itens voltam | CR ajustado proporcionalmente |
| **Troca** | Item devolvido + novo item vendido | Devolução + novo Pedido |
| **Garantia** | Produto com defeito dentro do prazo | Sem impacto financeiro direto (custo para a empresa) |

## 2. Fluxo de Devolução

```
[Solicitação] → [Análise/Aprovação] → [Recebimento do Produto] → [Inspeção] → [Estoque / Avarias] → [Crédito ao Cliente]
                                                                       ↓
                                                                  [OK: Volta ao estoque normal]
                                                                  [Defeito: Vai para depósito de Avarias]
                                                                  [Descarte: Baixa definitiva]
```

## 3. Regras de Negócio

### Prazos
- Devolução padrão: até **7 dias** após a entrega (Código de Defesa do Consumidor para e-commerce).
- Devolução por defeito: prazo de **garantia** do produto (30, 90 dias ou mais).
- Configura-se por empresa.

### Motivos de Devolução
O vendedor/operador deve selecionar um motivo obrigatório:
- Produto com defeito.
- Produto errado enviado.
- Cliente desistiu (arrependimento).
- Produto danificado no transporte.
- Não atendeu expectativa.

### Multi-Empresa
- A devolução acontece na **empresa onde a venda ocorreu**.
- O produto volta para o **estoque daquela empresa** (depósito de devoluções ou depósito original).
- O CR daquela empresa é ajustado.
- Se a comissão do vendedor já foi paga, o estorno ocorre naquela empresa.

## 4. Impacto em cada módulo

| Módulo | O que acontece na devolução |
|:---|:---|
| **Estoque** | Entrada do produto no depósito (devolução ou avarias) |
| **Financeiro (CR)** | Cancelamento ou geração de Nota de Crédito |
| **Comissão** | Estorno total ou parcial da comissão do vendedor |
| **Cliente** | Crédito na conta (para usar em compra futura) ou reembolso |
| **Relatórios** | Receita líquida ajustada |

## 5. Nota de Crédito

Quando o cliente devolver um produto pago, em vez de reembolsar imediatamente, o sistema pode gerar uma **Nota de Crédito**:
- Valor fica como "crédito" do cliente.
- Na próxima compra, o valor é abatido automaticamente.
- O cliente pode solicitar o reembolso em dinheiro a qualquer momento.

## 6. Campos Essenciais

- **Table: `returns`**
    - `id`, `company_id`, `return_number`
    - `order_id` (FK para o pedido original)
    - `customer_id`
    - `type` (full | partial | exchange | warranty)
    - `reason`, `reason_detail`
    - `status` (requested | approved | received | inspected | completed | rejected)
    - `refund_method` (credit_note | cash_refund | exchange)
    - `refund_amount`
    - `approved_by`, `approved_at`
    - `created_at`

- **Table: `return_items`**
    - `id`, `return_id`, `order_item_id`, `product_id`
    - `quantity_returned`
    - `condition` (good | defective | damaged)
    - `destination_deposit_id` (para qual depósito o item vai)

- **Table: `credit_notes`**
    - `id`, `company_id`, `customer_id`, `return_id`
    - `amount`, `used_amount`, `remaining_amount`
    - `status` (active | fully_used | expired | refunded)
    - `expiration_date`

## 7. Fase de Implementação
- **MVP:** Sem devolução formal (ajuste manual no estoque).
- **Fase 2:** Devolução simples com reentrada no estoque e cancelamento de CR.
- **Fase 3:** Fluxo completo com inspeção, nota de crédito e estorno de comissão.

---
*Devolução bem gerida protege o financeiro e o estoque. Devolução mal gerida gera prejuízo oculto.*
