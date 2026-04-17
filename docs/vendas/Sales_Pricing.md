# Tabela de Preços (Pricing)

Este é um dos pontos mais sensíveis em multi-empresa: **cada filial pode vender o mesmo produto por preços diferentes.**

## 1. Estratégia de Preço

O produto tem um **cadastro global** (nome, SKU, código de barras), mas o **preço é local** por empresa.

### Hierarquia de preço (qual é aplicado na venda?)

```
1. Preço negociado para o cliente específico (se existir)
   ↓ senão
2. Preço da tabela especial (Atacado, Funcionário, etc.)
   ↓ senão
3. Preço da tabela da empresa (padrão daquela filial)
   ↓ senão
4. Preço base do produto (cadastro global)
```

O sistema verifica de cima para baixo e aplica o primeiro que encontrar.

## 2. Tipos de Tabela de Preço

| Tipo | Descrição | Exemplo |
|:---|:---|:---|
| **Base (Global)** | Preço padrão do produto no cadastro | R$100,00 |
| **Empresa** | Preço específico de uma filial | Filial SP: R$95,00 |
| **Categoria de Cliente** | Preço por tipo de cliente | Atacado: R$80,00 |
| **Negociado** | Preço exclusivo para um cliente | Cliente X: R$75,00 |
| **Promocional** | Preço temporário com data de início/fim | Promoção: R$69,90 (01-15/abril) |

## 3. Regras de Desconto

Além da tabela de preço, o vendedor pode precisar aplicar descontos:

- **Desconto máximo por perfil:** Um vendedor júnior pode dar até 5%, um sênior até 15%.
- **Desconto acima do limite:** Exige aprovação do gestor.
- **Desconto em cascata:** Ex: 10% da tabela + 5% do vendedor = preço final.
- **Desconto por quantidade:** Comprou 10+ unidades? Desconto automático de 8%.

## 4. Markup e Margem

O sistema deve permitir calcular o preço de venda a partir do custo:

```
Custo do produto: R$50,00
Markup desejado: 100%
Preço de venda sugerido: R$100,00
Margem: 50%
```

- **Alerta de margem mínima:** Se o vendedor tentar vender abaixo de X% de margem, o sistema bloqueia ou exige aprovação.

## 5. Multi-Empresa na Prática

### Cenário real:
```
Produto: Camiseta Polo
├── Preço Base (Global): R$89,90
├── Matriz (SP):         R$89,90 (usa o base)
├── Filial 1 (RJ):      R$94,90 (custo de frete maior)
├── Filial 2 (MG):      R$84,90 (promoção local)
│
├── Cliente "Loja ABC" (negociado): R$79,90 (válido em todas as empresas)
└── Categoria Atacado:              R$69,90 (mínimo 20 unidades)
```

## 6. Tabelas de Banco

- **Table: `price_lists`**
    - `id`, `name`, `company_id` (NULL = global)
    - `type` (base | company | category | customer | promotional)
    - `customer_id` (FK, se tipo = customer)
    - `customer_category` (se tipo = category)
    - `start_date`, `end_date` (para promoções)
    - `is_active`, `priority` (para resolver conflitos)

- **Table: `price_list_items`**
    - `id`, `price_list_id`, `product_id`
    - `price`, `min_quantity` (para desconto por volume)
    - `discount_percentage` (desconto fixo da tabela)

- **Table: `discount_rules`**
    - `id`, `company_id`, `role` (vendedor_junior | vendedor_senior | gerente)
    - `max_discount_percentage`
    - `min_margin_percentage` (margem mínima permitida)

## 7. Fase de Implementação
- **MVP:** Preço único por produto (sem tabela). Desconto manual livre.
- **Fase 2:** Tabela de preço por empresa. Limite de desconto por perfil.
- **Fase 3:** Tabelas por categoria de cliente, preços negociados, promoções com data.

---
*Preço errado é dinheiro perdido. A hierarquia de preço garante que o sistema sempre aplique o valor correto.*
