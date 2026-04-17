# MVP 1: Backlog Arquitetural e Funcional

Este documento transforma a arquitetura atual do ERP em um plano de execução do **MVP 1** sem escrever código. O objetivo é congelar o escopo inicial, explicitar dependências e criar uma trilha prática de implementação.

## 1. Objetivo do MVP 1

O MVP 1 existe para provar que a arquitetura principal do ERP funciona na prática:

- autenticação e contexto multiempresa;
- cadastros mínimos compartilhados;
- estoque operacional básico;
- compras simples;
- vendas simples;
- financeiro básico;
- auditoria e workflow mínimo.

Se isso funcionar de ponta a ponta, o ERP sai do campo teórico e entra no campo implementável com baixo risco de retrabalho estrutural.

## 2. Escopo Fechado do MVP 1

## 2.1 O que entra

### Core de acesso

- login com JWT;
- MFA para perfis críticos;
- troca de empresa ativa;
- RBAC básico por empresa;
- sessão e contexto multiempresa.

### Cadastros mínimos

- empresas;
- usuários;
- parceiros;
- produtos;
- depósitos;
- contas bancárias básicas;
- condições de pagamento mínimas.

### Estoque mínimo

- saldo por depósito;
- movimentações;
- reserva;
- ajuste controlado;
- entrada via compra;
- saída via venda.

### Compras mínimas

- ordem de compra;
- aprovação básica;
- recebimento simples;
- entrada de estoque;
- geração de conta a pagar.

### Vendas mínimas

- pedido de venda rascunho;
- confirmação;
- reserva de estoque;
- baixa de estoque;
- geração de conta a receber.

### Financeiro mínimo

- contas a pagar e receber;
- baixa simples;
- contas bancárias básicas;
- fluxo de caixa elementar ligado à baixa.

### Camadas transversais mínimas

- auditoria funcional;
- workflow simples de aprovação;
- notificações `in_app`;
- testes mínimos de isolamento multiempresa.

## 2.2 O que fica fora

- fiscal completo;
- tesouraria avançada;
- contabilidade completa;
- intercompany avançado;
- produção;
- RH/DP;
- qualidade;
- CRM completo;
- BI executivo;
- serviços / OS;
- ativo imobilizado;
- logística avançada;
- notificações por e-mail/whatsapp/sms.

## 2.3 O que é obrigatório para provar a arquitetura

1. `company_id` respeitado em todos os fluxos.
2. Compra gera entrada de estoque e CP.
3. Venda gera reserva/saída e CR.
4. Workflow bloqueia ação quando exigido.
5. Auditoria registra eventos críticos.
6. Backend monolítico modular sustenta os domínios-base sem duplicação de regra.

## 3. Matriz de Escopo

| Camada | Core imediato | Core depois | Expansão por segmento |
|:---|:---|:---|:---|
| Acesso e contexto | Auth, MFA, empresa ativa, RBAC | SSO, políticas avançadas | - |
| Cadastros | Empresas, usuários, parceiros, produtos, depósitos | Governança MDM completa | - |
| Operação | Estoque, compras, vendas, financeiro básico | Tesouraria, contabilidade, fiscal | Produção, serviços, RH |
| Transversal | Auditoria, workflow, notificações `in_app` | Gestão documental, integrações avançadas | BI avançado, qualidade, ativos |

## 4. Backlog por Fases

## 4.1 Sprint 0: Fundação

### Épico

Fundação técnica e operacional do MVP 1.

### Módulos

- backend;
- plataforma;
- UX base;
- segurança base.

### Objetivo

Preparar a estrutura para que os módulos do core possam entrar sem retrabalho.

### Dependências

- decisão oficial de stack;
- modelo de dados canônico;
- contratos de API do core.

### Critérios de aceite

- ambiente local definido;
- API monolítica modular definida;
- convenções de projeto aprovadas;
- backlog do MVP 1 congelado.

### Risco

Começar a codar sem fundação comum e depois reorganizar tudo.

## 4.2 Sprint 1: Auth + Multiempresa

### Épico

Acesso, identidade e contexto operacional.

### Módulos

- auth;
- admin;
- permissões.

### Objetivo

Permitir login seguro e troca de empresa ativa.

### Dependências

- `companies`;
- `users`;
- `user_company_roles`.

### Critérios de aceite

- usuário faz login;
- MFA funciona para perfil crítico;
- usuário troca empresa ativa;
- escopo de empresa é refletido nas consultas;
- auditoria registra login e troca de contexto.

### Risco

Vazar contexto entre empresas desde o começo.

## 4.3 Sprint 2: Cadastros + Estoque

### Épico

Base cadastral e saldo operacional.

### Módulos

- master data;
- inventory.

### Objetivo

Cadastrar produtos/parceiros e manter saldo por depósito.

### Dependências

- sprint 1;
- `master_products`;
- `partners`;
- `warehouses`;
- `inventory_balances`.

### Critérios de aceite

- produto é cadastrado;
- parceiro é cadastrado;
- depósito é criado por empresa;
- saldo é consultável por empresa e depósito;
- ajuste de estoque gera movimentação auditável.

### Risco

Duplicar cadastro ou modelar saldo sem rastreabilidade.

## 4.4 Sprint 3: Compras

### Épico

Compra simples integrada ao estoque e financeiro.

### Módulos

- purchases;
- inventory;
- finance;
- workflow.

### Objetivo

Permitir que uma OC gere recebimento, entrada em estoque e CP.

### Dependências

- sprint 2;
- `purchase_orders`;
- `purchase_order_items`;
- `financial_titles`.

### Critérios de aceite

- OC é criada;
- aprovação básica funciona;
- recebimento atualiza estoque;
- CP é gerado automaticamente;
- auditoria registra criação, aprovação e recebimento.

### Risco

Receber mercadoria sem reflexo financeiro ou refletir duas vezes.

## 4.5 Sprint 4: Vendas

### Épico

Venda simples integrada ao estoque e financeiro.

### Módulos

- sales;
- inventory;
- finance;
- workflow.

### Objetivo

Permitir que um pedido gere reserva/saída de estoque e CR.

### Dependências

- sprint 2;
- `sales_orders`;
- `sales_order_items`;
- `financial_titles`.

### Critérios de aceite

- pedido é criado;
- pedido é confirmado;
- estoque é reservado e/ou baixado conforme regra definida;
- CR é gerado automaticamente;
- cancelamento devolve reserva quando aplicável.

### Risco

Baixar estoque e não gerar CR, ou gerar CR sem evento comercial válido.

## 4.6 Sprint 5: Financeiro básico

### Épico

Liquidação mínima de títulos e fluxo de caixa básico.

### Módulos

- finance;
- treasury básico;
- audit.

### Objetivo

Permitir baixa de CP/CR e refletir isso em conta bancária básica.

### Dependências

- sprint 3 e sprint 4;
- `bank_accounts`;
- `bank_transactions`.

### Critérios de aceite

- título é baixado;
- conta bancária recebe movimento;
- fluxo de caixa básico reflete a baixa;
- trilha de auditoria registra a liquidação.

### Risco

Ter título financeiro, mas ainda sem ciclo mínimo de liquidação.

## 5. Refinamento do Modelo de Dados por Módulo

## 5.1 Auth / Multiempresa

### Tabelas críticas

- `business_groups`
- `companies`
- `users`
- `user_company_roles`

### Relacionamentos críticos

- um usuário pode ter vários papéis em várias empresas;
- uma empresa pertence a um grupo;
- o contexto ativo sempre referencia uma empresa permitida ao usuário.

### Constraints esperadas

- `users.email` único;
- `companies.cnpj` único;
- combinação `user_id + company_id + role_code` única.

### Índices esperados

- `users(email)`
- `companies(cnpj)`
- `user_company_roles(user_id, company_id)`

### Campos obrigatórios por fluxo

- login: `email`, `password_hash`, `status`;
- troca de empresa: `company_id`, `user_id`, `access_scope`.

## 5.2 Estoque

### Tabelas críticas

- `warehouses`
- `inventory_balances`
- `inventory_transactions`

### Relacionamentos críticos

- saldo por `company_id + warehouse_id + product_id`;
- toda movimentação referencia documento de origem.

### Constraints esperadas

- combinação `company_id + warehouse_id + product_id` única em saldo;
- quantidade nunca nula;
- `reference_type` e `reference_id` obrigatórios.

### Índices esperados

- `inventory_balances(company_id, warehouse_id, product_id)`
- `inventory_transactions(company_id, product_id, transaction_at)`

### Campos obrigatórios por fluxo

- ajuste: `transaction_type`, `quantity`, `reason`, `created_by`;
- entrada/saída: `reference_type`, `reference_id`, `warehouse_id`.

## 5.3 Vendas

### Tabelas críticas

- `sales_orders`
- `sales_order_items`

### Relacionamentos críticos

- pedido pertence a empresa;
- item referencia produto;
- pedido gera títulos financeiros e movimentação de estoque.

### Constraints esperadas

- `order_number` único por empresa;
- item sem produto não existe;
- status do pedido deve respeitar máquina de estados definida.

### Índices esperados

- `sales_orders(company_id, order_date, status)`
- `sales_orders(customer_id)`
- `sales_order_items(sales_order_id, product_id)`

### Campos obrigatórios por fluxo

- pedido: `company_id`, `customer_id`, `warehouse_id`, `status`;
- item: `product_id`, `quantity`, `unit_price`.

## 5.4 Compras

### Tabelas críticas

- `purchase_orders`
- `purchase_order_items`

### Relacionamentos críticos

- OC pertence a empresa;
- item referencia produto;
- recebimento gera estoque e CP.

### Constraints esperadas

- `order_number` único por empresa;
- `ordered_quantity >= received_quantity`;
- status coerente com o recebido.

### Índices esperados

- `purchase_orders(company_id, order_date, status)`
- `purchase_orders(supplier_id)`
- `purchase_order_items(purchase_order_id, product_id)`

### Campos obrigatórios por fluxo

- OC: `company_id`, `supplier_id`, `status`;
- item: `product_id`, `warehouse_id`, `ordered_quantity`, `unit_cost`.

## 5.5 Financeiro

### Tabelas críticas

- `financial_titles`
- `bank_accounts`
- `bank_transactions`

### Relacionamentos críticos

- título pertence a empresa;
- título referencia documento de origem;
- baixa financeira pode gerar movimento bancário.

### Constraints esperadas

- `title_type` obrigatório;
- `amount >= open_amount`;
- baixa não pode exceder saldo em aberto.

### Índices esperados

- `financial_titles(company_id, title_type, due_date, status)`
- `financial_titles(origin_module, origin_id)`
- `bank_transactions(company_id, bank_account_id, transaction_date)`

### Campos obrigatórios por fluxo

- título: `company_id`, `origin_module`, `origin_id`, `amount`, `due_date`, `status`;
- baixa: `bank_account_id`, `settlement_date`, `settled_amount`.

## 6. Contratos do Core Congelados

Estes contratos são os que devem ser considerados fechados para o MVP 1:

### Auth / contexto

- `POST /auth/login`
- `POST /auth/mfa/challenge`
- `POST /auth/mfa/verify`
- `GET /auth/me`
- `POST /context/switch-company`

### Cadastros

- `GET/POST /master-data/products`
- `GET/POST /master-data/partners`

### Estoque

- `GET /inventory/warehouses`
- `GET /inventory/balances`
- `POST /inventory/adjustments`

### Compras

- `GET/POST /purchases/orders`
- `POST /purchases/orders/{order_id}/approve`
- `POST /purchases/receipts`

### Vendas

- `GET/POST /sales/orders`
- `POST /sales/orders/{order_id}/confirm`

### Financeiro

- `GET /finance/titles`
- `POST /finance/titles/{title_id}/settle`

### Workflow básico

- `GET /workflow/tasks`
- `POST /workflow/tasks/{task_id}/approve`
- `POST /workflow/tasks/{task_id}/reject`

## 7. Fluxos Críticos Ponta a Ponta

## 7.1 Compra simples

### Entrada

- empresa ativa;
- fornecedor;
- itens;
- depósito destino.

### Validações

- fornecedor ativo;
- produto ativo;
- depósito da empresa ativa;
- usuário com permissão.

### Efeitos colaterais

- OC criada;
- workflow de aprovação, se exigido;
- recebimento gera movimentação de estoque;
- recebimento gera CP.

### Tabelas afetadas

- `purchase_orders`
- `purchase_order_items`
- `inventory_transactions`
- `inventory_balances`
- `financial_titles`
- `audit_logs`

### Logs / auditoria

- criação da OC;
- aprovação;
- recebimento;
- geração do CP.

### Possíveis erros

- produto inativo;
- depósito inválido;
- recebimento maior que pedido;
- tentativa de receber OC cancelada.

## 7.2 Venda simples

### Entrada

- empresa ativa;
- cliente;
- itens;
- depósito origem.

### Validações

- cliente ativo;
- estoque suficiente;
- usuário com permissão;
- produto ativo.

### Efeitos colaterais

- pedido criado;
- confirmação reserva/baixa estoque conforme regra;
- geração de CR.

### Tabelas afetadas

- `sales_orders`
- `sales_order_items`
- `inventory_transactions`
- `inventory_balances`
- `financial_titles`
- `audit_logs`

### Logs / auditoria

- criação;
- confirmação;
- geração do CR;
- cancelamento, se houver.

### Possíveis erros

- estoque insuficiente;
- cliente bloqueado;
- produto inativo;
- pedido já confirmado/cancelado.

## 7.3 Ajuste de estoque

### Entrada

- empresa ativa;
- produto;
- depósito;
- quantidade;
- motivo.

### Validações

- permissão especial;
- motivo obrigatório;
- produto e depósito válidos.

### Efeitos colaterais

- movimento de ajuste;
- saldo recalculado;
- auditoria obrigatória.

### Tabelas afetadas

- `inventory_transactions`
- `inventory_balances`
- `audit_logs`

### Possíveis erros

- ajuste sem motivo;
- empresa incorreta;
- usuário sem permissão.

## 7.4 Baixa financeira

### Entrada

- título;
- conta bancária;
- data de liquidação;
- valor liquidado.

### Validações

- título aberto;
- conta bancária pertence à empresa;
- valor não excede saldo em aberto.

### Efeitos colaterais

- título liquidado/parcial;
- movimento bancário criado;
- fluxo de caixa refletido.

### Tabelas afetadas

- `financial_titles`
- `bank_transactions`
- `audit_logs`

### Possíveis erros

- conta bancária de outra empresa;
- valor maior que saldo;
- título já liquidado.

## 7.5 Aprovação básica

### Entrada

- tarefa pendente;
- decisão;
- justificativa quando necessário.

### Validações

- tarefa pertence ao usuário/escopo;
- tarefa ainda pendente;
- motivo obrigatório em rejeição.

### Efeitos colaterais

- tarefa aprovada ou rejeitada;
- documento de origem é liberado ou bloqueado;
- notificação `in_app` disparada.

### Tabelas afetadas

- `workflow_tasks`
- `audit_logs`
- `notification_deliveries`

### Possíveis erros

- tarefa já concluída;
- usuário sem escopo;
- rejeição sem motivo.

## 8. Protótipos Obrigatórios Antes de Codar

Não é UI final. É protótipo estrutural.

1. Login + MFA.
2. Troca de empresa.
3. Dashboard inicial.
4. Lista e detalhe de pedido de venda.
5. Recebimento de compra.
6. Inbox de aprovações.

Cada protótipo deve deixar claro:

- contexto de empresa;
- ações primárias;
- estados de erro;
- status do documento;
- onde ficam anexos, histórico e workflow.

## 9. Convenções do Projeto

## 9.1 Nomes de tabelas

- plural em inglês;
- `snake_case`;
- sem abreviações obscuras.

Exemplos:

- `sales_orders`
- `purchase_order_items`
- `financial_titles`

## 9.2 Nomes de rotas

- prefixo por domínio;
- substantivo no plural;
- ações especiais como verbo no final.

Exemplos:

- `/sales/orders`
- `/sales/orders/{id}/confirm`
- `/workflow/tasks/{id}/approve`

## 9.3 Convenção de IDs

- `uuid` em toda entidade principal.
- IDs externos nunca substituem PK interna.

## 9.4 Padrão de status

- string controlada pela aplicação;
- sem misturar português e inglês;
- estados devem ser documentados por entidade.

## 9.5 Política de auditoria

Eventos mínimos:

- login/logout;
- troca de empresa;
- criação/edição/exclusão lógica;
- aprovação/rejeição;
- ajuste de estoque;
- baixa financeira.

## 9.6 Exclusão lógica

- por padrão usar `deleted_at`;
- não apagar histórico transacional crítico;
- bloqueio por período fechado prevalece.

## 9.7 Datas e timezone

- banco em `timestamptz`;
- aplicação sempre consciente de timezone;
- exibição pode respeitar contexto do usuário/grupo.

## 10. Dependências entre Módulos

| Origem | Depende de | Motivo |
|:---|:---|:---|
| Compras | Estoque -> Financeiro | Recebimento impacta saldo e gera CP |
| Vendas | Estoque -> Financeiro | Confirmação impacta saldo e gera CR |
| Financeiro | Tesouraria -> Contabilidade | Liquidação bancária e reflexo formal |
| Workflow | Auth -> Permissões | Aprovação depende de escopo e alçada |
| Fiscal | Quase tudo | Compra, venda, produto, empresa e parceiro afetam regra fiscal |

## 11. Cadência Recomendada

| Sprint | Foco |
|:---:|:---|
| 0 | Fundação |
| 1 | Auth + Multiempresa |
| 2 | Cadastros + Estoque |
| 3 | Compras |
| 4 | Vendas |
| 5 | Financeiro básico |

## 12. Critério Final de Saída do MVP 1

O MVP 1 estará pronto quando:

1. o usuário fizer login e trocar de empresa com segurança;
2. produtos, parceiros e depósitos forem gerenciáveis;
3. compra simples gerar estoque e CP;
4. venda simples gerar estoque e CR;
5. workflow simples bloquear/liberar documentos;
6. auditoria registrar os eventos principais;
7. o sistema provar o isolamento multiempresa.

---
*O MVP 1 não precisa provar que o ERP inteiro está pronto. Ele precisa provar que a arquitetura certa aguenta os fluxos certos.*
