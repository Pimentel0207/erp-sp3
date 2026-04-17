# MVP 1: Quadro de Execução

Este quadro transforma o backlog do MVP 1 em uma sequência visual de execução. Ele serve como guia de acompanhamento do projeto antes do início do desenvolvimento e também como referência para organizar tarefas em ferramenta de gestão depois.

## Como usar este quadro

- **Now:** o que precisa ser atacado primeiro.
- **Next:** o que vem na sequência imediata.
- **Later:** o que só deve entrar depois que o núcleo estiver estável.
- Cada item abaixo já considera o fluxo recomendado do MVP 1.

## Colunas do Quadro

### Now

Itens que precisam estar fechados para começar o projeto com segurança.

### Next

Itens que dependem do bloco anterior e entram logo em seguida.

### Later

Itens que fazem parte do MVP 1 ampliado ou da preparação para a fase seguinte, mas não devem bloquear a largada.

## Sprint 0: Fundação

### Now

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S0-01` | Validar stack oficial: monólito modular + FastAPI + PostgreSQL | Arquitetura | Decisão congelada |
| `S0-02` | Validar modelo de dados canônico do core | Dados | Ajustes aprovados no documento |
| `S0-03` | Congelar contratos de API do core | API | Endpoints mínimos fechados |
| `S0-04` | Fechar convenções do projeto | Governança | Padrões de nomes, status, IDs e auditoria |
| `S0-05` | Confirmar ambiente local de desenvolvimento | Plataforma | `.env.example` e `docker-compose.yml` como referência oficial |

### Next

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S0-06` | Revisar backlog do MVP 1 com base nas convenções | Planejamento | Backlog estabilizado |
| `S0-07` | Definir responsáveis por domínio do MVP 1 | Coordenação | Donos por módulo |
| `S0-08` | Definir critério de pronto para sprint 1 | Gestão | Checklist de entrada e saída |

### Later

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S0-09` | Preparar template de issue/task por módulo | Operação | Modelo para gestão |
| `S0-10` | Preparar estrutura de board em ferramenta externa | Operação | Board espelhado em Jira/Trello/Linear |

## Sprint 1: Auth + Multiempresa

### Now

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S1-01` | Detalhar fluxo de login e MFA | Fluxo | Passo a passo validado |
| `S1-02` | Refinar entidades `users`, `companies`, `user_company_roles` | Dados | Campos, constraints e índices confirmados |
| `S1-03` | Definir papéis iniciais do sistema | Permissões | Matriz mínima de acesso |
| `S1-04` | Congelar endpoints de auth e troca de empresa | API | Rotas do sprint 1 aprovadas |
| `S1-05` | Prototipar login + MFA + troca de empresa | UX | Fluxo navegável em baixa fidelidade |

### Next

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S1-06` | Definir eventos mínimos de auditoria de acesso | Segurança | Lista de eventos obrigatórios |
| `S1-07` | Definir mensagens e erros padrão do fluxo de acesso | API/UX | Casos de falha documentados |
| `S1-08` | Validar isolamento multiempresa no nível de API | Arquitetura | Regras de escopo aprovadas |

### Later

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S1-09` | Planejar SSO e políticas avançadas | Expansão | Fora do MVP, mas mapeado |

## Sprint 2: Cadastros + Estoque

### Now

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S2-01` | Refinar entidades `master_products`, `partners`, `warehouses` | Dados | Estrutura aprovada |
| `S2-02` | Refinar `inventory_balances` e `inventory_transactions` | Dados | Regras de saldo e movimento fechadas |
| `S2-03` | Congelar contratos de cadastros e estoque | API | Rotas aprovadas |
| `S2-04` | Definir política de ajuste de estoque | Regra | Critérios, motivo e auditoria |
| `S2-05` | Prototipar lista de produtos, saldo e ajuste | UX | Telas-base desenhadas |

### Next

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S2-06` | Definir estados de produto e parceiro | Regra | Status padronizados |
| `S2-07` | Definir filtros essenciais de consulta de saldo | UX/API | Consulta mínima eficiente |
| `S2-08` | Definir logs obrigatórios de estoque | Auditoria | Eventos mínimos por movimento |

### Later

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S2-09` | Planejar inventário físico e transferência avançada | Expansão | Fora do núcleo do sprint |

## Sprint 3: Compras

### Now

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S3-01` | Refinar `purchase_orders` e `purchase_order_items` | Dados | Modelo fechado |
| `S3-02` | Fechar fluxo de compra simples ponta a ponta | Fluxo | Entrada, validação e efeitos documentados |
| `S3-03` | Congelar contratos de ordens e recebimento | API | Rotas aprovadas |
| `S3-04` | Definir aprovação básica de OC | Workflow | Regra mínima validada |
| `S3-05` | Prototipar criação e recebimento de compra | UX | Fluxo navegável |

### Next

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S3-06` | Definir cenários de divergência simples | Regra | Escopo mínimo de exceção |
| `S3-07` | Definir geração automática de CP | Financeiro | Regra de origem fechada |
| `S3-08` | Definir eventos auditáveis de compras | Auditoria | Lista mínima aprovada |

### Later

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S3-09` | Planejar XML de entrada e fiscal de compra | Expansão | Fora da primeira entrega |

## Sprint 4: Vendas

### Now

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S4-01` | Refinar `sales_orders` e `sales_order_items` | Dados | Estrutura aprovada |
| `S4-02` | Fechar fluxo de venda simples ponta a ponta | Fluxo | Regras documentadas |
| `S4-03` | Congelar contratos de pedidos de venda | API | Rotas aprovadas |
| `S4-04` | Definir regra de reserva/baixa de estoque | Regra | Política mínima fechada |
| `S4-05` | Prototipar lista e detalhe de pedido | UX | Tela-base navegável |

### Next

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S4-06` | Definir validações mínimas do pedido | Regra | Estoque, cliente, status |
| `S4-07` | Definir geração automática de CR | Financeiro | Regra de origem fechada |
| `S4-08` | Definir eventos auditáveis de vendas | Auditoria | Lista mínima aprovada |

### Later

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S4-09` | Planejar faturamento fiscal e expedição avançada | Expansão | Fora do núcleo do sprint |

## Sprint 5: Financeiro Básico

### Now

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S5-01` | Refinar `financial_titles`, `bank_accounts` e `bank_transactions` | Dados | Modelo fechado |
| `S5-02` | Fechar fluxo de baixa financeira simples | Fluxo | Entrada, validação e efeito definidos |
| `S5-03` | Congelar contratos de CP/CR e baixa | API | Rotas aprovadas |
| `S5-04` | Definir status mínimos de títulos financeiros | Regra | Máquina de estados aprovada |
| `S5-05` | Prototipar lista de títulos e baixa simples | UX | Telas-base navegáveis |

### Next

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S5-06` | Definir visão mínima de fluxo de caixa | UX/Regra | Dashboard simples documentado |
| `S5-07` | Definir eventos auditáveis financeiros | Auditoria | Lista mínima aprovada |
| `S5-08` | Validar integração mínima entre compra/venda e financeiro | Arquitetura | Encadeamento aprovado |

### Later

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `S5-09` | Planejar tesouraria avançada, boletos e CNAB | Expansão | Próxima fase |

## Camada Transversal: Workflow, Auditoria e Notificações

Esses itens atravessam as sprints 1 a 5.

### Now

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `XT-01` | Fechar workflow simples de aprovação | Workflow | Fluxo mínimo aprovado |
| `XT-02` | Fechar eventos obrigatórios de auditoria | Auditoria | Lista transversal congelada |
| `XT-03` | Fechar notificações `in_app` | Notificação | Escopo mínimo definido |

### Next

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `XT-04` | Padronizar mensagens de sucesso, erro e bloqueio | UX/API | Textos-base aprovados |
| `XT-05` | Definir inbox mínima de tarefas | UX/Workflow | Tela-base e eventos definidos |

### Later

| ID | Tarefa | Tipo | Saída esperada |
|:---|:---|:---|:---|
| `XT-06` | Planejar email/push/whatsapp/sms | Expansão | Fora do MVP 1 |

## Checklist de Passagem Entre Sprints

Uma sprint só deve liberar a próxima quando:

1. o fluxo principal do sprint estiver fechado em documento;
2. os contratos do sprint estiverem congelados;
3. os protótipos críticos do sprint existirem;
4. as regras de auditoria e erro estiverem claras;
5. as dependências da sprint seguinte estiverem destravadas.

## Painel Resumido

| Ordem | Sprint | Entrega que prova valor |
|:---:|:---|:---|
| 0 | Fundação | Projeto pronto para implementação sem ambiguidade estrutural |
| 1 | Auth + Multiempresa | Usuário entra e opera no contexto correto |
| 2 | Cadastros + Estoque | Produtos, parceiros e saldo já existem com rastreabilidade |
| 3 | Compras | Compra gera estoque e conta a pagar |
| 4 | Vendas | Venda gera estoque e conta a receber |
| 5 | Financeiro básico | Títulos podem ser liquidados com reflexo bancário mínimo |

## Próximo Passo Depois do Quadro

Depois deste quadro, o passo mais natural é quebrar cada tarefa `Sx-yy` em:

- especificação curta;
- responsável;
- ordem exata;
- dependência;
- critério de aceite objetivo.

Ou seja: sair do board estratégico e entrar no board operacional.

---
*Quadro bom não é o que tem mais cartões. É o que mostra claramente por onde começar e o que não deve entrar cedo demais.*
