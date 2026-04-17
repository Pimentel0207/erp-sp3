# Roadmap do Projeto ERP

Este arquivo define a ordem de prioridade para o desenvolvimento do ERP. Cada fase será detalhada em seu próprio arquivo `.md`.

## Prioridade 1: Fundação do Projeto
- Configuração básica do Frontend (React + Vite + TypeScript).
- Estruturação do Backend (Python).
- Definição do sistema de design (Cores, Tipografia, Componentes Base).
- Ambiente local, contratos de API, modelo de dados e UX base.
- **Arquivos Detalhados:** [Priority_1_Foundation.md](./Priority_1_Foundation.md), [Backend_Planning.md](../backend/Backend_Planning.md), [Canonical_Data_Model.md](../backend/Canonical_Data_Model.md) e [API_Contracts.md](../backend/API_Contracts.md)

## Prioridade 2: Sistema Multi-Empresa & Autenticação
- Lógica de contexto de empresa (Tenant Context).
- Login e seleção de filial.
- Cadastros mestres compartilhados e parametrização local.
- RBAC, auditoria, aprovações e fechamentos.
- **Arquivo Detalhado:** [Priority_2_MultiCompany.md](./Priority_2_MultiCompany.md)

## Prioridade 3: Operação Base Integrada
- Estoque, Vendas, Financeiro e Compras totalmente conectados.
- Fluxos de pedido, recebimento, contas a pagar/receber e movimentação.
- Relatórios operacionais por empresa e consolidado.
- Custo básico e rastreabilidade operacional.

## Prioridade 4: Camadas Corporativas do ERP
- Tesouraria, integração bancária, cobrança e conciliação.
- Contabilidade, fechamento, balancete e integrações contábeis.
- Intercompany, reconciliação e eliminações consolidadas.
- Workflow, gestão documental e integrações externas.

## Prioridade 5: Administração Central, Fiscal e Logística
- Painel da matriz, usuários, auditoria global, alertas e alçadas.
- Motor tributário, NF-e/NFS-e, XML de entrada, SPED e apuração.
- Expedição, transportadoras, frete e rastreio.

## Prioridade 6: RH/DP, Produção e Patrimônio
- RH, folha, ponto e integração financeira.
- Produção/PCP para cenários industriais.
- Qualidade, custeio avançado e ativo imobilizado.

## Prioridade 7: CRM, Serviços e Analytics
- CRM completo, automações comerciais, integrações externas e BI.
- Ordem de serviço, contratos recorrentes e faturamento por serviço.
- Plataforma analítica corporativa e dashboards executivos.

## Primeira Entrega Implementável

Para evitar paralisia por planejamento, o recorte inicial recomendado está em:

- [Implementation_Starter_Slice.md](./Implementation_Starter_Slice.md)

---
*Nota: A ordem prioriza a sustentação do multiempresa e das camadas corporativas antes da expansão setorial do ERP.*
