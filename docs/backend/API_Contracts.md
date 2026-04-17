# Contratos de API do ERP

Este documento define o contrato inicial da API do ERP para destravar a implementação do core. Ele cobre padrões globais e endpoints mínimos dos módulos prioritários.

## 1. Convenções Gerais

- Arquitetura da API: **monolítica modular**
- Base path: `/api/v1`
- Formato: `application/json`
- Autenticação: `Authorization: Bearer <jwt>`
- Contexto de empresa: header `X-Company-Id: <uuid>`
- Idempotência para `POST`/`PATCH` críticos: header `Idempotency-Key`
- Paginação padrão:
  - `page`
  - `page_size`
  - `sort`
  - `direction`
- Envelope de erro:

```json
{
  "error": {
    "code": "validation_error",
    "message": "Campo company_id obrigatorio",
    "details": {
      "field": "company_id"
    },
    "request_id": "req_01H..."
  }
}
```

### O que significa API monolítica aqui

- uma única aplicação FastAPI;
- um único versionamento principal de API;
- módulos separados logicamente dentro do mesmo backend;
- sem divisão em múltiplos serviços HTTP independentes nesta fase.

## 2. Autenticação e Contexto

| Método | Rota | Finalidade |
|:---|:---|:---|
| `POST` | `/auth/login` | Login com e-mail e senha |
| `POST` | `/auth/mfa/challenge` | Iniciar desafio MFA |
| `POST` | `/auth/mfa/verify` | Confirmar MFA |
| `POST` | `/auth/refresh` | Renovar token |
| `POST` | `/auth/logout` | Encerrar sessão |
| `GET` | `/auth/me` | Dados do usuário autenticado |
| `POST` | `/context/switch-company` | Trocar empresa ativa |
| `GET` | `/companies/accessible` | Empresas acessíveis ao usuário |

### Exemplo: `POST /auth/login`

Request:

```json
{
  "email": "financeiro@grupo.com",
  "password": "senha-forte"
}
```

Response:

```json
{
  "access_token": "jwt...",
  "refresh_token": "jwt...",
  "requires_mfa": true,
  "user": {
    "id": "uuid",
    "name": "Maria Silva",
    "email": "financeiro@grupo.com"
  }
}
```

## 3. Cadastros Mestres

| Método | Rota | Finalidade |
|:---|:---|:---|
| `GET` | `/master-data/products` | Listar produtos |
| `POST` | `/master-data/products` | Criar produto mestre |
| `GET` | `/master-data/products/{product_id}` | Detalhar produto |
| `PATCH` | `/master-data/products/{product_id}` | Atualizar produto |
| `GET` | `/master-data/partners` | Listar parceiros |
| `POST` | `/master-data/partners` | Criar parceiro |
| `PATCH` | `/master-data/partners/{partner_id}/company-settings/{company_id}` | Atualizar parâmetros locais |

## 4. Estoque

| Método | Rota | Finalidade |
|:---|:---|:---|
| `GET` | `/inventory/warehouses` | Listar depósitos da empresa ativa |
| `GET` | `/inventory/balances` | Consultar saldo por produto/depósito |
| `GET` | `/inventory/movements` | Consultar movimentações |
| `POST` | `/inventory/adjustments` | Ajuste manual controlado |
| `POST` | `/inventory/transfers` | Transferência entre depósitos/empresas |

### Exemplo: `GET /inventory/balances?product_id=<uuid>&warehouse_id=<uuid>`

Response:

```json
{
  "items": [
    {
      "product_id": "uuid",
      "warehouse_id": "uuid",
      "quantity_on_hand": 120.000000,
      "quantity_reserved": 10.000000,
      "quantity_available": 110.000000,
      "average_cost": 54.320000
    }
  ]
}
```

## 5. Vendas

| Método | Rota | Finalidade |
|:---|:---|:---|
| `GET` | `/sales/orders` | Listar pedidos |
| `POST` | `/sales/orders` | Criar pedido |
| `GET` | `/sales/orders/{order_id}` | Detalhar pedido |
| `POST` | `/sales/orders/{order_id}/confirm` | Confirmar pedido |
| `POST` | `/sales/orders/{order_id}/invoice` | Faturar pedido |
| `POST` | `/sales/orders/{order_id}/ship` | Expedir pedido |
| `POST` | `/sales/orders/{order_id}/cancel` | Cancelar pedido |

### Exemplo: `POST /sales/orders`

Request:

```json
{
  "customer_id": "uuid",
  "seller_user_id": "uuid",
  "warehouse_id": "uuid",
  "payment_term_id": "uuid",
  "items": [
    {
      "product_id": "uuid",
      "quantity": 5,
      "unit_price": 129.90
    }
  ],
  "notes": "Entrega parcial permitida"
}
```

Response:

```json
{
  "id": "uuid",
  "order_number": "PV-2026-0001",
  "status": "draft",
  "total_amount": 649.50
}
```

## 6. Compras

| Método | Rota | Finalidade |
|:---|:---|:---|
| `GET` | `/purchases/orders` | Listar OCs |
| `POST` | `/purchases/orders` | Criar OC |
| `GET` | `/purchases/orders/{order_id}` | Detalhar OC |
| `POST` | `/purchases/orders/{order_id}/approve` | Aprovar OC |
| `POST` | `/purchases/receipts` | Registrar recebimento |
| `POST` | `/purchases/invoices/import-xml` | Importar XML de entrada |

## 7. Financeiro e Tesouraria

| Método | Rota | Finalidade |
|:---|:---|:---|
| `GET` | `/finance/titles` | Listar CP/CR |
| `POST` | `/finance/titles/manual` | Criar título manual |
| `POST` | `/finance/titles/{title_id}/settle` | Baixar título |
| `GET` | `/treasury/bank-accounts` | Listar contas bancárias |
| `POST` | `/treasury/collections/payment-slips` | Emitir boleto |
| `POST` | `/treasury/payments/borderos` | Criar lote de pagamento |
| `POST` | `/treasury/cnab/remittances` | Gerar remessa |
| `POST` | `/treasury/cnab/returns/import` | Importar retorno bancário |
| `GET` | `/treasury/bank-transactions` | Consultar extrato e conciliação |

### Exemplo: `POST /finance/titles/{title_id}/settle`

Request:

```json
{
  "bank_account_id": "uuid",
  "settlement_date": "2026-04-17",
  "settled_amount": 649.50,
  "interest_amount": 0,
  "discount_amount": 0
}
```

## 8. Workflow e Notificações

| Método | Rota | Finalidade |
|:---|:---|:---|
| `GET` | `/workflow/tasks` | Listar tarefas pendentes |
| `GET` | `/workflow/tasks/{task_id}` | Detalhar tarefa |
| `POST` | `/workflow/tasks/{task_id}/approve` | Aprovar |
| `POST` | `/workflow/tasks/{task_id}/reject` | Rejeitar |
| `POST` | `/workflow/tasks/{task_id}/delegate` | Delegar |
| `GET` | `/notifications` | Caixa de notificações do usuário |
| `POST` | `/notifications/{notification_id}/read` | Marcar como lida |
| `GET` | `/notifications/preferences` | Preferências de canal |
| `PATCH` | `/notifications/preferences` | Atualizar preferências |

## 9. Contabilidade e Intercompany

| Método | Rota | Finalidade |
|:---|:---|:---|
| `GET` | `/accounting/journal-entries` | Listar lançamentos |
| `GET` | `/accounting/journal-entries/{entry_id}` | Detalhar lançamento |
| `POST` | `/accounting/periods/{period_code}/close` | Fechar período |
| `GET` | `/intercompany/transactions` | Listar operações internas |
| `POST` | `/intercompany/transactions` | Criar operação intercompany |
| `POST` | `/intercompany/transactions/{id}/reconcile` | Conciliar |

## 10. Admin Central

| Método | Rota | Finalidade |
|:---|:---|:---|
| `GET` | `/admin/users` | Listar usuários |
| `POST` | `/admin/invites` | Convidar usuário |
| `PATCH` | `/admin/users/{user_id}/roles` | Ajustar papéis por empresa |
| `GET` | `/admin/audit-logs` | Consultar trilha de auditoria |
| `GET` | `/admin/integration-jobs` | Monitorar integrações |

## 11. Webhooks e Integrações Externas

| Método | Rota | Finalidade |
|:---|:---|:---|
| `POST` | `/webhooks/banks/{provider}` | Receber retorno bancário/API |
| `POST` | `/webhooks/fiscal/{provider}` | Receber eventos fiscais |
| `POST` | `/webhooks/messages/{provider}` | Entrega de notificações |

### Regras obrigatórias para webhooks

- Verificação de assinatura.
- Idempotência por `event_id`.
- Persistência de payload original.
- Reprocessamento controlado.

## 12. Versão Inicial de Implementação

Para iniciar o desenvolvimento sem excesso de escopo, os contratos mínimos a codar primeiro são:

1. `POST /auth/login`
2. `GET /auth/me`
3. `POST /context/switch-company`
4. `GET/POST /master-data/products`
5. `GET /inventory/balances`
6. `POST /sales/orders`
7. `POST /sales/orders/{order_id}/confirm`
8. `GET /finance/titles`
9. `POST /finance/titles/{title_id}/settle`
10. `GET /workflow/tasks`

---
*Contrato de API bem definido reduz retrabalho entre frontend, backend, integrações e testes desde o primeiro endpoint.*
