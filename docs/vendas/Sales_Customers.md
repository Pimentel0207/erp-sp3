# Cadastro de Clientes

O cliente é o ponto central do módulo de vendas. Ele precisa existir antes de qualquer venda ser registrada.

## 1. Estratégia Multi-Empresa: Cadastro Compartilhado

O cadastro de clientes será **global** (compartilhado entre todas as empresas do grupo), mas o **histórico de vendas e o financeiro** são separados por empresa.

### Por que compartilhado?
- Evita duplicidade: se o "João da Silva" compra na Matriz e na Filial 1, ele é o mesmo registro.
- Facilita a visão consolidada: "Quanto o João já gastou no grupo todo?"
- Reduz retrabalho: a Filial 2 não precisa recadastrar um cliente que já existe na Matriz.

### O que é separado por empresa?
- Histórico de pedidos.
- Contas a receber (CR).
- Tabela de preço aplicável.
- Limite de crédito (pode variar por filial).

## 2. Tipos de Cliente

| Tipo | Documento | Uso |
|:---|:---|:---|
| Pessoa Física (PF) | CPF | Consumidor final |
| Pessoa Jurídica (PJ) | CNPJ | Empresas, revendas |
| Consumidor Final Anônimo | Sem documento | Venda balcão rápida (PDV) |

## 3. Dados Cadastrais

### Dados Gerais (obrigatórios)
- `id`, `name`, `document_type` (cpf | cnpj), `document_number`
- `email`, `phone`, `mobile`
- `is_active` (boolean)
- `created_at`, `updated_at`

### Endereços (1:N — um cliente pode ter vários)
- `id`, `customer_id`, `label` (Principal, Entrega, Cobrança)
- `street`, `number`, `complement`, `neighborhood`
- `city`, `state`, `zip_code`
- `is_default` (boolean)

### Contatos adicionais (para PJ)
- `id`, `customer_id`, `name`, `role` (Compras, Financeiro, Diretoria)
- `email`, `phone`

## 4. Limite de Crédito

Controla quanto o cliente pode comprar a prazo:

- **Table: `customer_credit_limits`**
    - `id`, `customer_id`, `company_id`
    - `credit_limit` (valor máximo)
    - `current_balance` (quanto já está devendo — soma dos CRs em aberto)
    - `status` (active | suspended | blocked)

### Regras:
- Se `current_balance >= credit_limit`, o sistema **bloqueia** novas vendas a prazo para esse cliente naquela empresa.
- Vendas à vista (dinheiro, PIX, débito) não são afetadas pelo limite.
- Um Admin pode liberar manualmente uma venda acima do limite (com registro de quem liberou).

## 5. Classificação e Segmentação

Para facilitar relatórios e estratégias comerciais:
- **Categoria:** Varejo, Atacado, Revenda, Governo, Funcionário.
- **Região:** Norte, Sul, Sudeste (ou por estado/cidade).
- **Tags personalizáveis:** VIP, Inadimplente, Novo, Inativo.

## 6. Histórico do Cliente (Visão 360°)

Tela de detalhe do cliente mostra:
- Dados cadastrais.
- Últimas compras (por empresa ou consolidado).
- CRs em aberto e vencidos.
- Limite de crédito utilizado.
- Histórico de contatos/interações (CRM básico).

## 7. Tabelas de Banco

- **Table: `customers`**
    - `id`, `name`, `document_type`, `document_number` (unique)
    - `email`, `phone`, `mobile`
    - `category`, `region`, `tags` (JSON array)
    - `notes`, `is_active`
    - `created_at`, `updated_at`

- **Table: `customer_addresses`**
    - `id`, `customer_id`, `label`, `street`, `number`, `complement`
    - `neighborhood`, `city`, `state`, `zip_code`, `is_default`

- **Table: `customer_contacts`** (PJ)
    - `id`, `customer_id`, `name`, `role`, `email`, `phone`

- **Table: `customer_credit_limits`**
    - `id`, `customer_id`, `company_id`
    - `credit_limit`, `current_balance`, `status`

## 8. Fase de Implementação
- **MVP:** Cadastro básico (nome, documento, contato, endereço). Sem limite de crédito.
- **Fase 2:** Limite de crédito por empresa, classificação/segmentação, visão 360°.
- **Fase 3:** CRM avançado (interações, follow-ups, funil).

---
*O cadastro de clientes é global, mas o relacionamento comercial é por empresa.*
