# Modelo de Dados: Empresas, Estoques e Depósitos

Este documento detalha a lógica de hierarquia e funcionamento do sistema multi-empresa com foco em gestão de estoque.

## 1. Hierarquia de Entidades

A estrutura segue uma cascata de propriedade:

```mermaid
graph TD
    A[Empresa / CNPJ] --> B[Estoque]
    B --> C1[Depósito 1]
    B --> C2[Depósito 2]
    B --> Cn[Depósito N]
    
    P[Produto Global] -- Saldo por empresa --> B
    
    U[Usuário] -- Permissão --> B
```

### Detalhamento:
1.  **Empresa (Company):**
    - Identificada por ID e CNPJ.
    - Pode ser **Matriz** ou **Filial**.
2.  **Estoque (Inventory Account):**
    - Cada empresa possui seu próprio "Estoque" (unidade lógica).
    - O estoque guarda saldo, reserva, custo e disponibilidade dos produtos daquela empresa.
3.  **Depósito (Warehouse/Storage):**
    - Subdivisão física do estoque.
    - Uma empresa (via seu estoque) pode ter múltiplos depósitos (Ex: Depósito Geral, Depósito de Avarias, Showroom).
    - A numeração pode ser sequencial global ou relativa à empresa.

## 2. Visibilidade e Controle de Acesso
Conforme discutido, a visão do estoque não é apenas física, mas também baseada em quem está logado:
- **Visão Local:** Usuário vê apenas o seu `E` (Estoque).
- **Visão Global:** Usuários autorizados (Matriz/Gestores) podem "espiar" ou gerenciar os estoques de outras filiais.
- *Para mais detalhes sobre os níveis de acesso, veja:* [User_Permissions.md](../permissoes/User_Permissions.md)

## 2. Lógica de Transferência
O sistema deve permitir a **Transferência entre Empresas**:
- **Origem:** Empresa A -> Estoque A -> Depósito X.
- **Destino:** Empresa B -> Estoque B -> Depósito Y.
- **Processo:** Saída na origem e entrada no destino, gerando um histórico de movimentação (Log de Transferência).

## 3. Identificação e Sequenciamento
Conforme proposto:
- **Matriz (ID 1):** Possui seus estoques e depósitos (Ex: E1, D1, D2).
- **Filiais (ID 2, 3...):** Seguem a sequência conforme a criação, mantendo o vínculo com sua ID de empresa proprietária.

## 4. Estrutura de Tabelas (Esboço)

- **Table: `companies`**
    - `id`, `name`, `cnpj`, `is_matriz` (boolean)
- **Table: `inventories`**
    - `id`, `company_id` (FK), `name`
- **Table: `deposits`**
    - `id`, `inventory_id` (FK), `name`, `location`
- **Table: `products`**
    - `id`, `name`, `sku`, `brand_id`, `category_id`, `uom_id`
    - Cadastro mestre global compartilhado por todas as empresas.
- **Table: `inventory_balances`**
    - `id`, `company_id` (FK), `inventory_id` (FK), `deposit_id` (FK), `product_id` (FK), `quantity_on_hand`, `quantity_reserved`, `average_cost`
    - Saldo operacional por empresa/estoque/deposito.

---
*Decisão de arquitetura: usar "Cadastro Global de Produtos" e prender ao estoque apenas saldo, reserva, custo e movimentação. Isso evita duplicidade e facilita visão consolidada da matriz.*
