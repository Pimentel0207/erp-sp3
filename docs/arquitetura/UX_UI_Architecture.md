# Arquitetura de UX/UI do ERP

Este documento define a estrutura de navegação, layout e padrões de experiência do ERP. O objetivo é garantir consistência entre módulos, clareza no contexto multiempresa e eficiência para operação diária.

## 1. Objetivos da Interface

- Tornar o contexto de empresa sempre visível.
- Reduzir cliques para tarefas operacionais repetitivas.
- Manter padrão consistente entre módulos, sem telas “soltas”.
- Funcionar bem em desktop e tablet, com suporte básico mobile para aprovações e consultas.

## 2. Shell Principal da Aplicação

### Desktop

- **Sidebar fixa:** navegação principal por domínio.
- **Topbar:** busca global, atalhos, usuário, notificações e ambiente.
- **Barra de contexto:** empresa ativa, filial/unidade, período, permissões e indicadores rápidos.
- **Área de conteúdo:** lista, formulário, dashboard ou detalhe.
- **Painel lateral contextual:** histórico, auditoria, anexos, workflow e atalhos.

### Tablet

- Sidebar recolhível.
- Topbar fixa.
- Filtros e ações principais sempre visíveis.

### Mobile

- Escopo reduzido para aprovações, consultas, notificações e indicadores.
- Módulos operacionais pesados continuam priorizados para desktop/tablet.

## 3. Navegação Principal

### Grupos da Sidebar

- `Visão Executiva`
- `Admin Central`
- `Cadastros`
- `Comercial`
- `Suprimentos`
- `Estoque e Logística`
- `Financeiro e Tesouraria`
- `Contabilidade`
- `Fiscal`
- `RH/DP`
- `Produção e Qualidade`
- `Serviços`
- `Ativo Imobilizado`
- `Plataforma`

### Regras de navegação

- Itens disponíveis respeitam papel e empresa.
- O usuário nunca deve se perguntar “em qual empresa estou operando”.
- Mudança de empresa deve atualizar shell, breadcrumbs e filtros de forma explícita.

## 4. Padrões de Tela

### 4.1 Listagem

- Cabeçalho com título, contexto e ações primárias.
- Barra de filtros persistente.
- Tabela com colunas configuráveis.
- Ações em lote controladas por permissão.
- Exportação quando aplicável.

### 4.2 Formulário

- Blocos por assunto.
- Validação inline.
- Autosave somente onde fizer sentido.
- Rodapé fixo com `Salvar`, `Salvar e continuar`, `Cancelar`.

### 4.3 Tela de Detalhe

- Resumo do documento no topo.
- Abas para itens, financeiro, fiscal, workflow, anexos e auditoria.
- Timeline lateral para eventos.

### 4.4 Dashboard

- KPIs principais no topo.
- Gráficos e listas de atenção no miolo.
- Alertas e pendências na lateral.

## 5. Contexto Multiempresa na UI

- Seletor de empresa sempre visível no topo.
- Cor/identidade discreta por empresa ou grupo, sem fragmentar o design.
- Toda tela operacional mostra `empresa ativa`, `período` e, quando necessário, `depósito` ou `unidade`.
- Visão consolidada da matriz deve ser explicitamente diferente da visão operacional local.

## 6. Componentes Essenciais

- `AppShell`
- `CompanySwitcher`
- `GlobalSearch`
- `NotificationInbox`
- `KpiCard`
- `DataGrid`
- `FilterBar`
- `ApprovalBanner`
- `AuditTimeline`
- `DocumentDrawer`
- `StatusBadge`
- `ContextHeader`

## 7. Responsividade e Estados

### Responsividade

- Desktop primeiro para operação.
- Tablet para uso em logística, compras, gestão e aprovações.
- Mobile para consulta e decisão rápida.

### Estados obrigatórios em toda a interface

- `loading`
- `empty`
- `error`
- `no-permission`
- `blocked-by-workflow`
- `closed-period`

## 8. Princípios Visuais

- Visual corporativo contemporâneo, sem parecer sistema genérico.
- Tipografia clara e hierarquia forte.
- Contraste suficiente para operação longa.
- Status e risco sempre visíveis por cor + texto.
- Tabelas densas, mas legíveis.

## 9. Fluxos que Precisam de Protótipo Antes de Codar

1. Login + MFA + troca de empresa.
2. Dashboard da matriz.
3. Lista/detalhe de pedido de venda.
4. Recebimento de compra.
5. Inbox de aprovações.
6. Conciliação financeira.
7. Emissão/rejeição fiscal.

## 10. Arquivos Relacionados

- [Priority_1_Foundation.md](./Priority_1_Foundation.md)
- [ERP_Architecture.md](./ERP_Architecture.md)
- [Security_Architecture_OWASP.md](./Security_Architecture_OWASP.md)

---
*Em ERP multiempresa, boa UX não é enfeite. É o que impede o usuário de operar no contexto errado.*
