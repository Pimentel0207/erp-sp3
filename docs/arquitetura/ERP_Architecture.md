# ERP Multi-Empresa: Arquitetura Geral

Este documento resume a arquitetura do ERP em um nível executivo e técnico. Ele organiza os domínios do sistema, as camadas compartilhadas e a forma recomendada de sair do planejamento para a implementação.

## 1. Visão do Produto

O ERP foi desenhado para grupos empresariais com matriz e filiais, com foco em:

- isolamento operacional por empresa;
- visão consolidada da matriz;
- cadastros mestres compartilhados;
- integração entre módulos críticos;
- segurança e auditoria desde a fundação;
- aderência ao contexto brasileiro.

## 2. Princípio Arquitetural Central

O sistema é **multiempresa por design**, e não adaptado depois. Isso significa:

1. toda transação operacional pertence a uma `company_id`;
2. dados mestres podem ser globais, com parametrização local;
3. regras críticas vivem em camadas compartilhadas, e não duplicadas por módulo;
4. consolidação do grupo só é confiável com intercompany, auditoria e contabilidade consistentes.

## 3. Camadas da Arquitetura

### 3.1 Experiência e Interface

- shell principal com contexto de empresa;
- dashboards operacionais e executivos;
- formulários, grids, workflow inbox e trilha de auditoria;
- padrões responsivos para desktop, tablet e uso móvel limitado.

### 3.2 API e Serviços de Domínio

- FastAPI como camada principal de entrega;
- contratos de API versionados;
- validação de entrada com schemas;
- services como camada de regra de negócio;
- enforcement de autorização no servidor.

### 3.3 Dados e Persistência

- PostgreSQL como base transacional;
- modelo canônico por domínio;
- migrations e seeds controladas;
- histórico, vigência e versionamento para regras sensíveis.

### 3.4 Processamento Assíncrono

- filas para integrações, notificações, jobs e reprocessamentos;
- workers dedicados por tipo de carga;
- retries, DLQ e monitoramento operacional.

### 3.5 Plataforma Compartilhada

- autenticação, MFA, RBAC e auditoria;
- workflow e notificações;
- gestão documental;
- integrações externas;
- observabilidade, testes e release management.

## 4. Domínios do ERP

### Núcleo Corporativo

- Admin Central
- Cadastros Mestres (MDM)
- Contabilidade
- Tesouraria
- Intercompany
- BI Executivo

### Núcleo Operacional

- Estoque
- Logística
- Compras
- Vendas
- Financeiro
- Fiscal
- RH/DP
- Produção / PCP
- Qualidade

### Núcleo de Expansão

- CRM
- Serviços / Ordem de Serviço
- Ativo Imobilizado

### Camadas Transversais

- Workflow e Notificações
- Gestão Documental
- Integrações
- Segurança
- Testes, Migrações e Observabilidade

## 5. Estratégia de Dados

- `company_id` obrigatório em toda tabela operacional local.
- Cadastros mestres globais com tabelas de override por empresa.
- Trilha de auditoria para ações críticas.
- Soft delete e retenção onde houver obrigação legal.
- Fechamentos por período para financeiro, fiscal, contabilidade e folha.

Arquivo relacionado:
- [Canonical_Data_Model.md](../backend/Canonical_Data_Model.md)

## 6. Estratégia de APIs e Integrações

- API REST versionada em `/api/v1`.
- Header explícito de empresa ativa.
- Idempotência em operações críticas.
- Webhooks assinados.
- Filas e reprocessamento para integrações externas.

Arquivo relacionado:
- [API_Contracts.md](../backend/API_Contracts.md)
- [Integration_Architecture.md](../integracoes/Integration_Architecture.md)

## 7. Arquitetura de Experiência

- Sidebar orientada por domínios.
- Company switcher sempre visível.
- Telas padronizadas para lista, detalhe, formulário e dashboard.
- Estados globais para `loading`, `empty`, `error`, `no-permission` e `closed-period`.

Arquivo relacionado:
- [UX_UI_Architecture.md](./UX_UI_Architecture.md)

## 8. Segurança e Governança

- MFA para perfis críticos.
- RBAC por empresa, módulo e ação.
- Logs estruturados e trilha funcional.
- Segregação de função para compras, financeiro, fiscal e RH.
- Threat modeling e OWASP Top 10 como requisitos de arquitetura.

Arquivo relacionado:
- [Security_Architecture_OWASP.md](./Security_Architecture_OWASP.md)

## 9. Da Arquitetura para a Implementação

O projeto já tem documentação suficiente para começar a implementação do core. A recomendação não é iniciar por todos os módulos, e sim por uma fatia mínima e transversal:

- autenticação + contexto de empresa;
- cadastros mínimos;
- estoque base;
- vendas mínimas;
- compras mínimas;
- financeiro mínimo;
- auditoria e workflow simples.

Arquivo relacionado:
- [Implementation_Starter_Slice.md](./Implementation_Starter_Slice.md)

## 10. Próximos Passos Recomendados

- validar o modelo de dados canônico;
- congelar os contratos de API do core;
- definir o ambiente local e a estratégia de testes;
- implementar a primeira entrega atravessando os módulos-base.

---
*Arquitetura boa não é a que descreve tudo. É a que mantém o sistema coerente quando a implementação começa a crescer.*
