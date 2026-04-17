# Orçamentos (Propostas Comerciais)

O orçamento é o passo antes do pedido. É uma proposta sem compromisso que o cliente pode aceitar, negociar ou recusar.

## 1. Por que ter orçamento separado do pedido?

- O cliente pediu um preço mas ainda não confirmou a compra.
- O vendedor precisa enviar uma proposta impressa/PDF para aprovação do cliente.
- O estoque **não é reservado** no orçamento (ele não é uma venda confirmada).
- Um orçamento pode virar pedido com um clique, evitando redigitação.

## 2. Ciclo de vida do Orçamento

```
[Rascunho] → [Enviado ao Cliente] → [Em Negociação] → [Aprovado → Gera Pedido]
                                                      ↘ [Recusado]
                                                      ↘ [Expirado]
```

### Regras:
- Um orçamento tem **validade** (ex: 7, 15 ou 30 dias). Após a data de validade, ele expira automaticamente.
- Um orçamento **pode ser revisado**: o vendedor altera itens/preços e incrementa a versão (V1, V2, V3).
- Um orçamento **Aprovado** gera um Pedido de Venda automaticamente, copiando todos os itens.

## 3. Multi-Empresa

- O orçamento pertence a uma `company_id`.
- Os preços aplicados seguem a tabela de preço **daquela empresa** (conforme [Sales_Pricing.md](./Sales_Pricing.md)).
- O vendedor vinculado é funcionário **daquela empresa**.
- Ao converter em Pedido, o pedido herda a mesma `company_id`.

## 4. Campos Essenciais

- **Table: `quotations`**
    - `id`, `company_id`, `quotation_number` (sequencial por empresa: ORC-001, ORC-002)
    - `customer_id`, `seller_id` (vendedor)
    - `status` (draft | sent | negotiating | approved | rejected | expired)
    - `version` (incrementa a cada revisão)
    - `validity_date` (data de expiração)
    - `subtotal`, `discount_total`, `total`
    - `notes` (observações para o cliente)
    - `internal_notes` (observações internas, invisíveis no PDF)
    - `created_at`, `updated_at`

- **Table: `quotation_items`**
    - `id`, `quotation_id`, `product_id`
    - `quantity`, `unit_price`, `discount_percentage`, `total`
    - `notes` (observação específica do item)

## 5. Numeração Multi-Empresa

Cada empresa tem sua própria sequência de numeração:

```
Matriz:    ORC-0001, ORC-0002, ORC-0003...
Filial 1:  ORC-0001, ORC-0002...  (sequência independente)
Filial 2:  ORC-0001...
```

Ou com prefixo por empresa:
```
MTZ-ORC-0001  (Matriz)
F01-ORC-0001  (Filial 1)
F02-ORC-0001  (Filial 2)
```

## 6. Saída: PDF do Orçamento

O sistema deve gerar um PDF profissional contendo:
- Logo e dados da empresa emissora.
- Dados do cliente.
- Lista de produtos com quantidade, preço unitário e total.
- Condições de pagamento.
- Validade da proposta.
- Espaço para assinatura (opcional).

## 7. Fase de Implementação
- **MVP:** Sem orçamento (venda direta via Pedido).
- **Fase 2:** Orçamento com conversão para Pedido. PDF básico.
- **Fase 3:** Versionamento, negociação, expiração automática.

---
*O orçamento é onde o vendedor convence o cliente. Dar agilidade nesse processo é dar agilidade na receita.*
