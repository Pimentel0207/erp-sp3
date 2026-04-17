# Pedidos de Venda (Sales Orders)

O Pedido de Venda é o documento central de todo o módulo comercial. Ele é a **confirmação** de que a venda vai acontecer, e a partir dele tudo dispara: reserva de estoque, faturamento, entrega e financeiro.

## 1. Ciclo de Vida Completo

```
[Criado/Rascunho] → [Confirmado] → [Faturado] → [Em Expedição] → [Entregue] → [Finalizado]
       ↓                 ↓              ↓              ↓               ↓
    Nenhum          Reserva          Gera CR       Baixa do        CR quitado
    impacto         Estoque        (Financeiro)    Estoque        (se à vista)
                                                                  
                                   ↘ [Cancelado] (em qualquer etapa, com regras)
```

### Status detalhados:

| Status | Significado | Impacto no Estoque | Impacto Financeiro |
|:---|:---|:---|:---|
| Rascunho | Ainda sendo montado | Nenhum | Nenhum |
| Confirmado | Cliente confirmou a compra | Reserva quantidade | Nenhum |
| Faturado | NF emitida (ou equivalente) | Mantém reserva | Gera CR |
| Em Expedição | Produto sendo separado/embalado | Mantém reserva | — |
| Entregue | Produto saiu do depósito | Baixa definitiva | — |
| Finalizado | Venda 100% concluída | — | CR quitado |
| Cancelado | Venda cancelada | Devolve reserva | Cancela CR |
| Devolvido | Cliente devolveu | Entrada por devolução | Nota de crédito |

## 2. Estrutura do Pedido

### Cabeçalho
- `id`, `company_id`, `order_number` (sequencial por empresa)
- `customer_id`, `seller_id`
- `quotation_id` (FK opcional — se veio de um orçamento)
- `status`
- `order_date`, `expected_delivery_date`
- `payment_method_id` (forma de pagamento)
- `payment_condition` (à vista, 30/60/90 dias, etc.)
- `shipping_address_id` (qual endereço do cliente para entrega)
- `deposit_id` (de qual depósito sai o produto)
- `subtotal`, `discount_total`, `shipping_cost`, `tax_total`, `total`
- `notes`, `internal_notes`
- `created_by`, `created_at`, `updated_at`

### Itens do Pedido
- `id`, `order_id`, `product_id`
- `quantity`, `unit_price`, `discount_percentage`, `line_total`
- `deposit_id` (pode variar por item — produto A sai do Depósito 1, produto B do Depósito 2)
- `status` (pending | shipped | delivered | returned)

## 3. Condições de Pagamento

O pedido define **como** o cliente vai pagar:

| Condição | Gera no Financeiro |
|:---|:---|
| À vista (dinheiro/PIX/débito) | 1 CR com vencimento = data da venda |
| 30 dias | 1 CR com vencimento = data + 30 |
| 30/60/90 | 3 CRs com vencimentos escalonados |
| Entrada + 30/60 | 1 CR à vista + 2 CRs a prazo |
| Cartão de crédito 3x | 3 CRs com datas de liquidação do cartão |

- A geração dos CRs é **automática** no momento do faturamento.
- O valor de cada parcela considera a forma de pagamento (taxas de cartão, por exemplo).

## 4. Numeração Multi-Empresa

Cada empresa tem sua sequência independente:
```
Matriz:     PV-2026-0001, PV-2026-0002...
Filial 1:   PV-2026-0001...
Filial 2:   PV-2026-0001...
```

O formato é configurável por empresa. Sugestão: `{prefixo}-{ano}-{sequencial}`.

## 5. Validações ao Confirmar Pedido

Antes de mudar de "Rascunho" para "Confirmado", o sistema valida:

1. **Estoque disponível:** Tem saldo suficiente no depósito selecionado?
2. **Limite de crédito:** O cliente não ultrapassou o limite? (para vendas a prazo)
3. **Preço mínimo:** O preço praticado respeita a margem mínima?
4. **Dados do cliente:** CPF/CNPJ e endereço estão preenchidos?
5. **Aprovação de desconto:** Se o desconto excede o limite do vendedor, precisa aprovação do gestor.

Se qualquer validação falhar, o pedido **fica bloqueado** com o motivo visível.

## 6. Pedido Parcial

Nem sempre tudo é entregue junto:
- O pedido tem 10 itens, mas só 7 estão em estoque.
- O vendedor pode fazer **entrega parcial**: envia os 7 e os outros 3 ficam como "pendente de entrega".
- Cada item do pedido tem seu próprio `status` (pendente, expedido, entregue).

## 7. Cancelamento de Pedido

Regras por status:

| Status atual | Pode cancelar? | O que acontece |
|:---|:---:|:---|
| Rascunho | Sim, livre | Nada a desfazer |
| Confirmado | Sim, com justificativa | Devolve reserva de estoque |
| Faturado | Sim, com aprovação do gestor | Cancela CR no financeiro |
| Entregue | Não (usar Devolução) | Processo de devolução separado |

## 8. Tabelas de Banco (Esboço)

- **Table: `sales_orders`**
    - Todos os campos do cabeçalho listados na Seção 2.

- **Table: `sales_order_items`**
    - Todos os campos dos itens listados na Seção 2.

- **Table: `payment_conditions`**
    - `id`, `company_id`, `name` (ex: "30/60/90")
    - `installments` (JSON array: [{days: 30, pct: 33.33}, {days: 60, pct: 33.33}, {days: 90, pct: 33.34}])

## 9. Fase de Implementação
- **MVP:** Pedido simples (criar, confirmar, baixar estoque, gerar CR). Sem faturamento separado.
- **Fase 2:** Fluxo completo com faturamento e expedição. Entrega parcial. Condições de pagamento.
- **Fase 3:** Integração NF-e. Aprovações de desconto bloqueantes.

---
*O Pedido de Venda é onde estoque, financeiro e cliente se encontram. Erros aqui se propagam para tudo.*
