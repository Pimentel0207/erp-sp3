# Gestão de Matriz e Filiais (Admin Central): Visão Geral

Admin Central é a camada de governança do grupo empresarial. Ele não substitui os módulos operacionais, mas orquestra configurações globais, usuários, acessos e auditoria entre empresas.

## Objetivos do Módulo

- Dar ao dono do grupo uma visão consolidada e segura.
- Centralizar regras compartilhadas sem quebrar a autonomia local.
- Manter rastreabilidade de mudanças críticas em qualquer empresa.
- Controlar usuários, convites, vínculos e escopos de acesso.

## Pilares do Módulo

| Pilar | Objetivo |
|:---|:---|
| Estrutura Corporativa | Matriz, filiais, grupos econômicos, unidades e status operacional |
| Configurações Globais | Catálogos, parâmetros compartilhados, políticas e templates |
| Gestão de Usuários | Convites, vínculos, papéis, escopo por empresa e segregação de função |
| Auditoria Global | Logs de inclusão, alteração, exclusão, aprovação e login |
| Observabilidade Operacional | Alertas, falhas de integração, jobs pendentes, saúde do ambiente e eventos de segurança |
| Consolidação Gerencial | KPIs e relatórios consolidados com recorte por empresa |
| Governança de Segurança | Políticas de MFA, sessões, segredos, retenção e resposta a incidente |

## Regras Multi-Empresa Fundamentais

1. Configuração global só pode ser herdada localmente quando o módulo aceitar override explícito.
2. Toda permissão deve considerar três eixos: papel, empresa e ação.
3. Um usuário pode atuar em várias empresas, mas com perfis diferentes em cada uma.
4. Logs críticos devem registrar `who`, `when`, `where`, `before`, `after` e motivo da ação quando aplicável.
5. Operações consolidadas nunca podem escrever em massa em empresas diferentes sem workflow de confirmação.

## Entidades Principais

- `business_groups`
- `companies`
- `branches`
- `global_settings`
- `company_settings`
- `users`
- `user_company_roles`
- `invites`
- `audit_logs`
- `approval_policies`
- `integration_monitors`
- `security_policies`
- `incident_events`

## Fluxo Principal de Governança

```text
[Matriz define política] -> [Empresas herdam ou personalizam]
                          -> [Usuários são convidados]
                          -> [Papéis são atribuídos por empresa]
                          -> [Ações operacionais são auditadas]
                          -> [Painel central monitora riscos e exceções]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| MVP | Cadastro de grupo, empresas, filiais, usuários, convites e escopo por empresa |
| Fase 2 | Configurações globais herdáveis, auditoria detalhada e permissões configuráveis |
| Fase 3 | Painel consolidado, alertas operacionais, alçadas e trilha de aprovação global |
| Fase 4 | SSO, políticas avançadas, governança de dados e administração delegada |

## Dependências Críticas

- Permissões/RBAC para enforcement.
- Todos os módulos operacionais para consolidação e auditoria.
- Backend para tenant context, logging estruturado, políticas de segurança e observabilidade.

---
*Em ERP multiempresa, Admin Central é o sistema nervoso do grupo. Sem ele, os módulos funcionam, mas a governança fica cega.*
