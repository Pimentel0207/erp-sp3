# Prioridade 2: Core Multi-Empresa e Governança

Esta fase prepara o ERP para crescer sem retrabalho. Antes de ampliar módulos operacionais, o sistema precisa definir identidade corporativa, escopo de acesso, cadastros mestres e mecanismos de auditoria.

## Objetivos da Fase

- Implementar contexto de empresa consistente em backend e frontend.
- Separar cadastro global de parametrização local por empresa.
- Estruturar permissões configuráveis com escopo por empresa.
- Garantir auditoria, trilha de aprovação e fechamentos por período.

## Entregas Obrigatórias

| Bloco | Entregas |
|:---|:---|
| Estrutura corporativa | Grupo econômico, matriz, filiais, status e herança de configuração |
| Identidade e acesso | Usuários, convites, login, troca de contexto e papéis por empresa |
| Cadastros mestres | Produtos, parceiros, serviços, unidades, tabelas auxiliares |
| Governança | Logs globais, aprovação, bloqueio de período e versionamento de parâmetros |
| Base técnica | Tenant middleware, filtros automáticos, seeds, testes de isolamento |

## Critérios de Pronto

1. Toda API crítica aceita e valida `company_id`.
2. Toda query sensível respeita escopo do usuário.
3. O frontend deixa explícita a empresa ativa em qualquer tela operacional.
4. Alterações críticas geram log auditável.
5. O sistema consegue operar com matriz e pelo menos duas filiais sem duplicar cadastros mestres.

## Dependências das Próximas Fases

- Compras depende de fornecedores globais e aprovações.
- Fiscal depende de parâmetros por empresa e histórico versionado.
- RH depende de usuários, pessoas e centros de custo.
- Produção depende de produtos globais e estoque local.

---
*Esta fase é o alicerce que impede o ERP de se fragmentar quando o grupo empresarial crescer.*
