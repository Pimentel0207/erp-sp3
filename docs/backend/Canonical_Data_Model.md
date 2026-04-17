# Modelo de Dados Canônico do ERP

Este documento centraliza o modelo de dados inicial do ERP em nível implementável. Ele não substitui os refinamentos por módulo, mas define as tabelas-base, colunas principais e convenções de modelagem para iniciar o projeto sem ambiguidade.

## 1. Convenções Gerais

- Banco-alvo: PostgreSQL.
- Chaves primárias: `uuid`.
- Datas: `timestamptz`.
- Valores monetários: `numeric(18,2)`.
- Quantidades: `numeric(18,6)`.
- Status: `varchar(30)` com enum controlado pela aplicação.
- Tabelas globais não têm `company_id`; tabelas locais têm `company_id` obrigatório.
- Toda tabela crítica deve ter `created_at`, `updated_at`, `created_by`, `updated_by`.
- Exclusão lógica preferencial: `deleted_at` quando aplicável.

## 2. Core Multiempresa

### Table: `business_groups`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `code` | `varchar(30)` | Sim | Código do grupo |
| `legal_name` | `varchar(180)` | Sim | Razão social do grupo |
| `display_name` | `varchar(120)` | Sim | Nome exibido |
| `default_currency_code` | `char(3)` | Sim | Ex: `BRL` |
| `timezone` | `varchar(60)` | Sim | Ex: `America/Sao_Paulo` |
| `status` | `varchar(20)` | Sim | `active`, `inactive` |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `companies`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `business_group_id` | `uuid` | Sim | FK `business_groups.id` |
| `parent_company_id` | `uuid` | Não | Para hierarquia matriz/filial quando necessário |
| `code` | `varchar(20)` | Sim | Código interno |
| `legal_name` | `varchar(180)` | Sim | Razão social |
| `trade_name` | `varchar(120)` | Sim | Nome fantasia |
| `cnpj` | `varchar(14)` | Sim | Somente números |
| `state_registration` | `varchar(20)` | Não | IE |
| `municipal_registration` | `varchar(20)` | Não | IM |
| `company_type` | `varchar(20)` | Sim | `matrix`, `branch`, `independent` |
| `tax_regime` | `varchar(20)` | Sim | `simples`, `presumed_profit`, `real_profit` |
| `status` | `varchar(20)` | Sim | `active`, `inactive`, `blocked` |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `users`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `email` | `varchar(180)` | Sim | Único |
| `full_name` | `varchar(160)` | Sim |  |
| `password_hash` | `varchar(255)` | Sim | `argon2id`/`bcrypt` |
| `mfa_enabled` | `boolean` | Sim | Default `false` |
| `status` | `varchar(20)` | Sim | `active`, `invited`, `blocked`, `disabled` |
| `last_login_at` | `timestamptz` | Não |  |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `user_company_roles`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `user_id` | `uuid` | Sim | FK `users.id` |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `role_code` | `varchar(60)` | Sim | Ex: `finance_manager` |
| `access_scope` | `varchar(20)` | Sim | `local`, `cross_company`, `global_read`, `global_write` |
| `is_default_context` | `boolean` | Sim | Empresa padrão |
| `valid_from` | `date` | Não |  |
| `valid_until` | `date` | Não |  |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

## 3. Cadastros Mestres

### Table: `partners`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `partner_type` | `varchar(20)` | Sim | `customer`, `supplier`, `hybrid` |
| `document_type` | `varchar(10)` | Sim | `cpf`, `cnpj`, `foreign` |
| `document_number` | `varchar(20)` | Sim | Normalizado |
| `legal_name` | `varchar(180)` | Sim |  |
| `trade_name` | `varchar(120)` | Não |  |
| `status` | `varchar(20)` | Sim | `active`, `inactive`, `blocked` |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `partner_company_settings`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `partner_id` | `uuid` | Sim | FK `partners.id` |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `credit_limit` | `numeric(18,2)` | Não | Para cliente |
| `payment_term_id` | `uuid` | Não | Condição padrão |
| `receivable_account_id` | `uuid` | Não | Conta contábil |
| `payable_account_id` | `uuid` | Não | Conta contábil |
| `status` | `varchar(20)` | Sim | `active`, `inactive`, `blocked` |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `master_products`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `sku` | `varchar(60)` | Sim | Único |
| `name` | `varchar(180)` | Sim |  |
| `product_type` | `varchar(20)` | Sim | `stockable`, `service`, `asset` |
| `uom_code` | `varchar(12)` | Sim | Unidade principal |
| `barcode` | `varchar(60)` | Não |  |
| `brand` | `varchar(80)` | Não |  |
| `category_code` | `varchar(40)` | Não |  |
| `ncm_code` | `varchar(10)` | Não |  |
| `status` | `varchar(20)` | Sim | `active`, `inactive` |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `product_company_settings`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `product_id` | `uuid` | Sim | FK `master_products.id` |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `sales_price` | `numeric(18,2)` | Não | Preço base |
| `average_cost` | `numeric(18,6)` | Não | Custo médio vigente |
| `min_stock` | `numeric(18,6)` | Não | Estoque mínimo |
| `reorder_point` | `numeric(18,6)` | Não | Ponto de reposição |
| `fiscal_profile_id` | `uuid` | Não | Perfil fiscal |
| `status` | `varchar(20)` | Sim | `active`, `inactive`, `blocked` |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

## 4. Estoque e Logística

### Table: `warehouses`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `code` | `varchar(30)` | Sim | Código do depósito |
| `name` | `varchar(120)` | Sim |  |
| `warehouse_type` | `varchar(20)` | Sim | `general`, `damaged`, `transit`, `production` |
| `address_line` | `varchar(180)` | Não | Endereço/localização |
| `status` | `varchar(20)` | Sim | `active`, `inactive` |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `inventory_balances`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `warehouse_id` | `uuid` | Sim | FK `warehouses.id` |
| `product_id` | `uuid` | Sim | FK `master_products.id` |
| `quantity_on_hand` | `numeric(18,6)` | Sim | Saldo físico |
| `quantity_reserved` | `numeric(18,6)` | Sim | Saldo reservado |
| `quantity_blocked` | `numeric(18,6)` | Sim | Qualidade / restrição |
| `average_cost` | `numeric(18,6)` | Sim | Custo médio atual |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `inventory_transactions`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `product_id` | `uuid` | Sim | FK `master_products.id` |
| `source_warehouse_id` | `uuid` | Não | Origem |
| `target_warehouse_id` | `uuid` | Não | Destino |
| `transaction_type` | `varchar(30)` | Sim | `purchase_in`, `sale_out`, `transfer`, `adjustment`, `return_in` |
| `quantity` | `numeric(18,6)` | Sim | Quantidade movimentada |
| `unit_cost` | `numeric(18,6)` | Não | Custo no momento |
| `reference_type` | `varchar(30)` | Sim | Ex: `sales_order`, `goods_receipt` |
| `reference_id` | `uuid` | Sim | ID do documento de origem |
| `reason` | `varchar(255)` | Não | Motivo em ajustes |
| `transaction_at` | `timestamptz` | Sim |  |
| `created_by` | `uuid` | Sim | Usuário |

## 5. Vendas e Compras

### Table: `sales_orders`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `order_number` | `varchar(40)` | Sim | Sequencial por empresa |
| `customer_id` | `uuid` | Sim | FK `partners.id` |
| `seller_user_id` | `uuid` | Sim | Usuário vendedor |
| `status` | `varchar(20)` | Sim | `draft`, `confirmed`, `invoiced`, `shipped`, `completed`, `cancelled` |
| `warehouse_id` | `uuid` | Sim | Depósito principal |
| `payment_term_id` | `uuid` | Não | Condição |
| `subtotal_amount` | `numeric(18,2)` | Sim |  |
| `discount_amount` | `numeric(18,2)` | Sim |  |
| `tax_amount` | `numeric(18,2)` | Sim |  |
| `total_amount` | `numeric(18,2)` | Sim |  |
| `order_date` | `date` | Sim |  |
| `expected_delivery_date` | `date` | Não |  |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `sales_order_items`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `sales_order_id` | `uuid` | Sim | FK `sales_orders.id` |
| `product_id` | `uuid` | Sim | FK `master_products.id` |
| `warehouse_id` | `uuid` | Não | Depósito por item |
| `quantity` | `numeric(18,6)` | Sim |  |
| `unit_price` | `numeric(18,2)` | Sim |  |
| `discount_amount` | `numeric(18,2)` | Sim |  |
| `tax_amount` | `numeric(18,2)` | Sim |  |
| `line_total` | `numeric(18,2)` | Sim |  |
| `item_status` | `varchar(20)` | Sim | `pending`, `picked`, `shipped`, `returned` |

### Table: `purchase_orders`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `order_number` | `varchar(40)` | Sim | Sequencial por empresa |
| `supplier_id` | `uuid` | Sim | FK `partners.id` |
| `status` | `varchar(20)` | Sim | `draft`, `approved`, `sent`, `received_partial`, `received`, `cancelled` |
| `currency_code` | `char(3)` | Sim |  |
| `payment_term_id` | `uuid` | Não |  |
| `subtotal_amount` | `numeric(18,2)` | Sim |  |
| `discount_amount` | `numeric(18,2)` | Sim |  |
| `tax_amount` | `numeric(18,2)` | Sim |  |
| `total_amount` | `numeric(18,2)` | Sim |  |
| `order_date` | `date` | Sim |  |
| `expected_receipt_date` | `date` | Não |  |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `purchase_order_items`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `purchase_order_id` | `uuid` | Sim | FK `purchase_orders.id` |
| `product_id` | `uuid` | Sim | FK `master_products.id` |
| `warehouse_id` | `uuid` | Sim | Depósito destino |
| `ordered_quantity` | `numeric(18,6)` | Sim |  |
| `received_quantity` | `numeric(18,6)` | Sim |  |
| `unit_cost` | `numeric(18,6)` | Sim |  |
| `tax_amount` | `numeric(18,2)` | Sim |  |
| `line_total` | `numeric(18,2)` | Sim |  |

## 6. Financeiro e Tesouraria

### Table: `financial_titles`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `title_type` | `varchar(20)` | Sim | `payable`, `receivable` |
| `origin_module` | `varchar(30)` | Sim | `sales`, `purchases`, `payroll`, `manual` |
| `origin_id` | `uuid` | Sim | Documento gerador |
| `partner_id` | `uuid` | Não | Cliente/fornecedor |
| `document_number` | `varchar(60)` | Não |  |
| `installment_number` | `int` | Sim | Parcela |
| `total_installments` | `int` | Sim | Total de parcelas |
| `issue_date` | `date` | Sim |  |
| `due_date` | `date` | Sim |  |
| `amount` | `numeric(18,2)` | Sim | Valor original |
| `open_amount` | `numeric(18,2)` | Sim | Saldo aberto |
| `status` | `varchar(20)` | Sim | `open`, `partial`, `settled`, `cancelled`, `overdue` |
| `chart_account_id` | `uuid` | Não | Classificação financeira |
| `cost_center_id` | `uuid` | Não | Rateio principal |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `bank_accounts`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `bank_code` | `varchar(10)` | Sim | Ex: `341` |
| `branch_number` | `varchar(20)` | Sim | Agência |
| `account_number` | `varchar(30)` | Sim | Conta |
| `wallet_code` | `varchar(20)` | Não | Carteira cobrança |
| `pix_key` | `varchar(120)` | Não | Chave PIX |
| `account_type` | `varchar(20)` | Sim | `checking`, `savings`, `cash` |
| `status` | `varchar(20)` | Sim | `active`, `inactive` |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `bank_transactions`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `bank_account_id` | `uuid` | Sim | FK `bank_accounts.id` |
| `financial_title_id` | `uuid` | Não | Título conciliado |
| `transaction_type` | `varchar(20)` | Sim | `inflow`, `outflow`, `transfer`, `fee` |
| `transaction_date` | `date` | Sim |  |
| `amount` | `numeric(18,2)` | Sim |  |
| `description` | `varchar(255)` | Sim | Histórico bancário |
| `external_reference` | `varchar(120)` | Não | Nosso número / TXID / retorno |
| `reconciliation_status` | `varchar(20)` | Sim | `pending`, `matched`, `manual`, `ignored` |
| `created_at` | `timestamptz` | Sim |  |

## 7. Contabilidade e Intercompany

### Table: `journal_entries`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `entry_number` | `varchar(40)` | Sim | Sequencial por período |
| `entry_date` | `date` | Sim |  |
| `period_code` | `varchar(7)` | Sim | Ex: `2026-04` |
| `origin_module` | `varchar(30)` | Sim | `sales`, `purchase`, `payroll`, `inventory`, `manual` |
| `origin_id` | `uuid` | Não | Documento gerador |
| `status` | `varchar(20)` | Sim | `draft`, `posted`, `reversed` |
| `description` | `varchar(255)` | Sim | Histórico |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `journal_entry_lines`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `journal_entry_id` | `uuid` | Sim | FK `journal_entries.id` |
| `account_code` | `varchar(30)` | Sim | Conta contábil |
| `debit_amount` | `numeric(18,2)` | Sim | Default `0` |
| `credit_amount` | `numeric(18,2)` | Sim | Default `0` |
| `cost_center_id` | `uuid` | Não | Centro de custo |
| `partner_id` | `uuid` | Não | Terceiro relacionado |
| `description` | `varchar(255)` | Não | Histórico complementar |

### Table: `intercompany_transactions`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `origin_company_id` | `uuid` | Sim | Empresa origem |
| `target_company_id` | `uuid` | Sim | Empresa destino |
| `transaction_type` | `varchar(30)` | Sim | `stock_transfer`, `internal_sale`, `cost_allocation`, `service_charge` |
| `status` | `varchar(20)` | Sim | `draft`, `pending_reconciliation`, `reconciled`, `cancelled` |
| `source_document_type` | `varchar(30)` | Sim | Documento na origem |
| `source_document_id` | `uuid` | Sim |  |
| `mirror_document_type` | `varchar(30)` | Não | Documento espelhado |
| `mirror_document_id` | `uuid` | Não |  |
| `amount` | `numeric(18,2)` | Não | Valor da operação |
| `transaction_date` | `date` | Sim |  |
| `created_at` | `timestamptz` | Sim |  |

## 8. Workflow, Notificações e Auditoria

### Table: `workflow_tasks`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Sim | FK `companies.id` |
| `workflow_code` | `varchar(60)` | Sim | Ex: `purchase_approval` |
| `origin_module` | `varchar(30)` | Sim | Módulo gerador |
| `origin_id` | `uuid` | Sim | Documento de origem |
| `assigned_user_id` | `uuid` | Não | Responsável atual |
| `task_status` | `varchar(20)` | Sim | `pending`, `approved`, `rejected`, `expired`, `delegated` |
| `priority` | `varchar(10)` | Sim | `low`, `normal`, `high`, `critical` |
| `due_at` | `timestamptz` | Não | SLA |
| `decision_reason` | `varchar(255)` | Não | Motivo da decisão |
| `created_at` | `timestamptz` | Sim |  |
| `updated_at` | `timestamptz` | Sim |  |

### Table: `notification_deliveries`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Não | Nulo para alerta global |
| `recipient_user_id` | `uuid` | Sim | Usuário destino |
| `channel` | `varchar(20)` | Sim | `in_app`, `email`, `push`, `whatsapp`, `sms` |
| `template_code` | `varchar(60)` | Sim | Template usado |
| `event_code` | `varchar(60)` | Sim | Evento disparador |
| `payload_json` | `jsonb` | Sim | Variáveis resolvidas |
| `delivery_status` | `varchar(20)` | Sim | `queued`, `sent`, `delivered`, `failed`, `read` |
| `provider_reference` | `varchar(120)` | Não | ID externo |
| `sent_at` | `timestamptz` | Não |  |
| `read_at` | `timestamptz` | Não | Para canais suportados |

### Table: `audit_logs`

| Coluna | Tipo SQL | Obrigatório | Observação |
|:---|:---|:---:|:---|
| `id` | `uuid` | Sim | PK |
| `company_id` | `uuid` | Não | Pode ser global |
| `actor_user_id` | `uuid` | Sim | Quem executou |
| `module_code` | `varchar(40)` | Sim | Ex: `finance`, `admin`, `inventory` |
| `entity_type` | `varchar(40)` | Sim | Tipo da entidade |
| `entity_id` | `uuid` | Sim | ID da entidade |
| `action` | `varchar(30)` | Sim | `create`, `update`, `delete`, `approve`, `login` |
| `before_json` | `jsonb` | Não | Snapshot anterior |
| `after_json` | `jsonb` | Não | Snapshot posterior |
| `request_id` | `varchar(64)` | Não | Correlação |
| `ip_address` | `inet` | Não |  |
| `created_at` | `timestamptz` | Sim |  |

## 9. Observações Finais

- Este é o modelo canônico inicial para a implementação.
- Cada módulo pode detalhar tabelas auxiliares e regras específicas em documentos complementares.
- Antes de codar, o time deve validar este modelo com:
  - convenções de nomenclatura;
  - política de índices e constraints;
  - estratégia de migrations;
  - relacionamentos opcionais x obrigatórios;
  - impactos em segurança, LGPD e retenção.

---
*Com modelo de dados concreto, o ERP sai da intenção e entra no terreno onde a implementação realmente começa.*
