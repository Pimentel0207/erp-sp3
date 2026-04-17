# Permissões e Perfis de Acesso (RBAC)

Este documento descreve como o sistema lidará com diferentes níveis de acesso, especialmente em relação à visão multi-empresa.

## 1. Princípios Gerais

- Permissão deve considerar **papel + empresa + ação + módulo**.
- Um mesmo usuário pode ter papéis diferentes em empresas diferentes.
- Perfis sensíveis (financeiro, fiscal, RH, auditoria) exigem segregação de função e log detalhado.
- A Matriz pode ter visão consolidada sem receber poder irrestrito de edição em massa.

## 2. Níveis de Usuário

Propomos três níveis-base, que depois podem ser refinados por módulo:

### A. Usuário de Filial (Local)
- **Escopo:** Apenas a empresa à qual está vinculado.
- **Visibilidade:** Vê apenas o estoque e depósitos da sua filial.
- **Ações:** Operações do dia a dia (vendas, entradas, saídas locais).

### B. Gestor de Filial / Supervisor
- **Escopo:** Filial atual + Visão limitada de outras unidades.
- **Visibilidade:** Pode consultar o saldo de outras filiais (para verificar disponibilidade para transferência), mas não pode alterar dados de outras empresas.

### C. Administrador / Usuário Matriz (Global)
- **Escopo:** Todas as empresas do grupo.
- **Visibilidade:** Acesso total a todos os estoques, depósitos e movimentações de todas as filiais.
- **Ações:** Pode realizar transferências entre quaisquer unidades e gerar relatórios consolidados.

## 3. Controle de Visibilidade de Estoque

A visibilidade será controlada por uma política de **Contexto de Empresa**:

1.  **Sessão do Usuário:** Armazena o `current_company_id` e a `role` (papel).
2.  **Filtro de Consulta:** 
    - Se `role == Admin`, a query ao banco pode omitir o filtro de empresa (ou permitir selecionar qual empresa ver).
    - Se `role == Local`, a query sempre anexa `WHERE company_id = {user.company_id}`.
3.  **Consulta de Terceiros:** Teremos um endpoint específico `GET /inventory/search-all` para usuários com permissão de "Consulta Global" verem onde existe estoque de determinado produto em outras filiais.

## 4. Matriz de Permissões Base (Exemplo)

| Funcionalidade | Usuário Local | Gestor Filial | Admin Matriz |
| :--- | :---: | :---: | :---: |
| Ver Estoque Próprio | Sim | Sim | Sim |
| Ver Estoque Outras Filiais | Não | Apenas Consulta | Sim |
| Criar Transferência (Envio) | Sim | Sim | Sim |
| Autorizar Transferência (Recebimento) | Sim | Sim | Sim |
| Editar Dados de Outra Filial | Não | Não | Sim |

## 5. Perfis Funcionais Recomendados

Além dos níveis-base, o sistema deve suportar perfis funcionais combináveis:

- **Operacional de Vendas:** pedidos, clientes, consulta de preços e devoluções permitidas.
- **Comprador:** solicita compra, cota, emite OC; aprovação depende de alçada.
- **Recebedor:** confere mercadoria e registra recebimento, sem liberar pagamento sozinho.
- **Financeiro:** lança, aprova e baixa títulos conforme escopo e alçada.
- **Fiscal:** parametriza regras, valida documentos e acompanha rejeições.
- **RH/DP:** acessa colaboradores, folha e ponto com proteção de dados sensíveis.
- **Auditor/Compliance:** consulta global com acesso a logs e trilhas, sem operação transacional.

## 6. Regras Críticas de Segregação

1. O mesmo usuário não deve solicitar, aprovar e pagar a mesma despesa sem exceção formal registrada.
2. Ajustes manuais de estoque, financeiro e fiscal devem exigir motivo e trilha de auditoria.
3. Dados salariais e documentos pessoais devem ter restrição por campo e por módulo.
4. A troca de empresa ativa deve refletir imediatamente no escopo das APIs e relatórios.

---
*Próxima Ação: detalhar o modelo de permissões configuráveis por módulo no Admin Central, sem abandonar os níveis-base acima.*
