# ERP Multi-Empresa

ERP moderno para grupos empresariais com foco em matriz e filiais, integração entre módulos críticos e arquitetura pensada para escalar com segurança.

> Planejamento funcional e técnico de um ERP com visão consolidada, operação por empresa, governança central e base preparada para o contexto brasileiro.

## Visão Geral

Este repositório concentra a documentação de produto, arquitetura e operação do projeto. A proposta do sistema é unir:

- multiempresa com isolamento por `company_id`;
- cadastros mestres compartilhados;
- operação integrada entre estoque, vendas, compras, financeiro, tesouraria, contabilidade, fiscal, RH e produção;
- painel central para matriz com auditoria, permissões e visão consolidada;
- camadas corporativas para intercompany, workflow, gestão documental, integrações e observabilidade;
- segurança tratada desde o design, com foco em OWASP Top 10 e LGPD.

## Destaques do Projeto

| Pilar | O que isso significa no ERP |
|:---|:---|
| Multiempresa real | Matriz e filiais convivem no mesmo sistema sem misturar dados operacionais |
| Integração entre módulos | Compra gera estoque e contas a pagar; venda gera estoque, fiscal e contas a receber |
| Governança central | Usuários, permissões, auditoria, políticas globais e consolidação gerencial |
| Camadas corporativas | Tesouraria, contabilidade, intercompany, workflow e gestão documental entram no desenho-base |
| Arquitetura escalável | Backend planejado para FastAPI + PostgreSQL e frontend moderno |
| Segurança by design | Threat modeling, RBAC server-side, logs auditáveis, backups e DevSecOps |

## Módulos Planejados

| Módulo | Escopo |
|:---|:---|
| Administração Central | Matriz, filiais, usuários, auditoria, políticas e visão consolidada |
| Cadastros Mestres | Produtos, serviços, parceiros e tabelas legais com governança central |
| Estoque | Depósitos, saldos, transferências, inventário e rastreabilidade |
| Logística | Picking, conferência, expedição, frete, rastreio e entrega |
| Vendas | Clientes, orçamentos, pedidos, comissões, devoluções e relatórios |
| Intercompany | Operações entre empresas do grupo, reconciliação e eliminações |
| Compras | Fornecedores, solicitações, ordens de compra, recebimento e integração fiscal/financeira |
| Financeiro | CP/CR, orçamento, centro de custo, plano de contas e aprovações |
| Tesouraria | Boleto, PIX, CNAB, borderô, retorno bancário e conciliação |
| Contabilidade | Lançamentos contábeis, fechamento, balancete, DRE e balanço |
| Fiscal | Motor tributário, XML, NF-e/NFS-e, SPED e apuração |
| RH/DP | Colaboradores, contratos, ponto, folha e encargos |
| Produção / PCP | BOM, ordens de produção, consumo de insumos e custo industrial |
| Qualidade | Inspeção, não conformidade, bloqueio e ação corretiva |
| Custeio | CMV, landed cost, reavaliação, fechamento e margem |
| CRM | Leads, oportunidades, funil, histórico de interações e conversão em vendas |
| Serviços / OS | Ordem de serviço, contratos recorrentes e faturamento de serviços |
| Ativo Imobilizado | Bens permanentes, depreciação, transferência e baixa |
| Gestão Documental | XML, contratos, anexos e retenção |
| Workflow | Aprovações, inbox, SLA, escalonamento e notificações |
| BI Executivo | KPIs consolidados, dashboards e analytics do grupo |

## Arquitetura Base

| Tema | Diretriz |
|:---|:---|
| Modelo de dados | Cadastros globais + parametrização e transação local por empresa |
| Controle de acesso | RBAC com escopo por empresa, módulo e ação |
| Backend | FastAPI com validação forte, service layer e enforcement server-side |
| Banco de dados | PostgreSQL como opção principal para relações e governança multiempresa |
| Integrações | Contratos, filas, idempotência, monitoramento e segurança entre serviços |
| Plataforma | Testes, migrações, observabilidade, workflows e gestão documental compartilhada |
| Auditoria | Logs estruturados, trilha funcional e histórico de mudanças críticas |
| Segurança | MFA para perfis críticos, criptografia, segregação de função e checklist OWASP |

## Estrutura da Documentação

### Arquitetura e Fundação

- [Roadmap do Projeto](./docs/arquitetura/Project_Roadmap.md)
- [Prioridade 1: Fundação](./docs/arquitetura/Priority_1_Foundation.md)
- [Prioridade 2: Core Multi-Empresa](./docs/arquitetura/Priority_2_MultiCompany.md)
- [Design Geral](./docs/arquitetura/ERP_Architecture.md)
- [Arquitetura de UX/UI](./docs/arquitetura/UX_UI_Architecture.md)
- [Primeira Entrega Implementável](./docs/arquitetura/Implementation_Starter_Slice.md)
- [Backlog do MVP 1](./docs/arquitetura/MVP1_Backlog_and_Execution.md)
- [Quadro do MVP 1](./docs/arquitetura/MVP1_Sprint_Board.md)
- [Modelo Operacional Multi-Empresa](./docs/arquitetura/MultiCompany_Operating_Model.md)
- [Segurança com OWASP Top 10](./docs/arquitetura/Security_Architecture_OWASP.md)
- [Mapa de Lacunas e Expansão](./ERP_Gaps_and_Next_Steps.md)

### Backend, Integrações e Plataforma

- [Planejamento do Backend](./docs/backend/Backend_Planning.md)
- [Opções de Banco de Dados](./docs/backend/Database_Options.md)
- [Modelo de Dados Canônico](./docs/backend/Canonical_Data_Model.md)
- [Contratos de API](./docs/backend/API_Contracts.md)
- [Arquitetura de Integrações](./docs/integracoes/Integration_Architecture.md)
- [Ambiente de Desenvolvimento](./docs/plataforma/Development_Environment.md)
- [Estratégia de Testes](./docs/plataforma/Test_Strategy.md)
- [Migrações, Seeds e Releases](./docs/plataforma/Data_Migrations_and_Release.md)
- [Observabilidade e Operação](./docs/plataforma/Observability_and_Operations.md)

### Domínios Corporativos

- [Cadastros Mestres (MDM)](./docs/cadastros/Master_Data_Management.md)
- [Contabilidade](./docs/contabilidade/Accounting_Overview.md)
- [Tesouraria](./docs/tesouraria/Treasury_Banking_Overview.md)
- [Intercompany](./docs/intercompany/Intercompany_Overview.md)
- [Gestão Documental](./docs/documentos/Document_Management_Overview.md)
- [Workflow e Notificações](./docs/workflow/Workflow_Notifications_Overview.md)
- [Canais de Notificação](./docs/notificacoes/Notification_Channels_Overview.md)
- [Custeio](./docs/custos/Costing_Overview.md)
- [BI Executivo](./docs/bi/Executive_BI_Overview.md)

### Módulos Operacionais

- [Administração Central](./docs/admin/Admin_Central_Overview.md)
- [Estoque](./docs/estoque/Inventory_Model.md)
- [Logística / Expedição](./docs/logistica/Logistics_Fulfillment_Overview.md)
- [Compras](./docs/compras/Purchasing_Overview.md)
- [Vendas](./docs/vendas/Sales_Overview.md)
- [Financeiro](./docs/financeiro/Finance_Overview.md)
- [Fiscal](./docs/fiscal/Fiscal_Overview.md)
- [RH e Departamento Pessoal](./docs/rh/HR_Payroll_Overview.md)
- [Produção / PCP](./docs/producao/Production_PCP_Overview.md)
- [Qualidade](./docs/qualidade/Quality_Management_Overview.md)
- [CRM](./docs/crm/CRM_Overview.md)
- [Serviços / Ordem de Serviço](./docs/servicos/Service_Operations_Overview.md)
- [Ativo Imobilizado](./docs/ativos/Fixed_Assets_Overview.md)
- [Permissões e RBAC](./docs/permissoes/User_Permissions.md)

## Leitura Recomendada

Se alguém abrir o projeto pela primeira vez, esta é a melhor sequência:

1. [Project Roadmap](./docs/arquitetura/Project_Roadmap.md)
2. [ERP Architecture](./docs/arquitetura/ERP_Architecture.md)
3. [MultiCompany Operating Model](./docs/arquitetura/MultiCompany_Operating_Model.md)
4. [Security Architecture OWASP](./docs/arquitetura/Security_Architecture_OWASP.md)
5. Módulos operacionais conforme a prioridade da fase

## Status do Repositório

Hoje este repositório funciona como base de planejamento do ERP. A documentação já cobre visão de produto, arquitetura multiempresa, segurança, governança, camadas corporativas, módulos operacionais e plataforma técnica, servindo como guia para modelagem de banco, backlog técnico e futura implementação.

## Diferenciais do Projeto

- foco explícito em matriz e filiais, em vez de adaptar um sistema monoempresa depois;
- preocupação com fiscal, financeiro, tesouraria, contabilidade e segurança desde a fundação;
- separação clara entre cadastro global e operação local por empresa;
- governança central com auditoria e segregação de função;
- tratamento explícito de intercompany, workflow, documentos e integrações como domínios arquiteturais;
- documentação modular, pronta para crescer com o produto.

## Próximos Passos

- refinar o modelo de dados por módulo a partir do modelo canônico;
- transformar documentação em backlog técnico por fase;
- congelar contratos de API, eventos e fluxos críticos do core;
- priorizar as camadas corporativas antes da implementação;
- iniciar a implementação do core multiempresa e segurança base.

---

Se segurança não entra no design, ela vira incidente em produção.
