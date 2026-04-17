# Modelo Operacional Multi-Empresa

Este documento amarra as regras transversais do ERP para evitar pontas soltas entre módulos. Ele define o que é global, o que é local por empresa e quais mecanismos precisam existir antes de crescer o escopo funcional.

## 1. Princípios Estruturais

1. Toda transação operacional pertence a uma `company_id`.
2. Cadastros mestres podem ser globais, mas precisam de camada de parametrização por empresa.
3. Histórico nunca deve ser sobrescrito em processos legais, fiscais, financeiros ou trabalhistas.
4. Nenhum módulo crítico deve gerar efeito colateral sem evento rastreável e auditável.
5. Consolidação gerencial da matriz não pode romper o isolamento operacional das filiais.

## 2. O que é Global x Local

| Domínio | Global ao Grupo | Local por Empresa |
|:---|:---|:---|
| Empresas e Estrutura | Grupo econômico, matriz, filiais | Inscrições, regime tributário, certificados |
| Usuários | Pessoa, login, identidade | Papel, escopo, empresas permitidas |
| Produtos | Cadastro mestre, família, marca | Preço, estoque, fiscal, custo, disponibilidade |
| Parceiros | Cliente/fornecedor global | Limite de crédito, condição comercial, retenções |
| Pessoas | Cadastro base | Contrato, salário, sindicato, lotação |
| Regras | Templates globais | Overrides com vigência e auditoria |

## 3. Mecanismos Obrigatórios do Core

### 3.1 Tenant Context
- `current_company_id` explícito na sessão.
- Suporte a visão consolidada apenas para perfis autorizados.
- Logs devem guardar empresa ativa e empresa de origem do registro.

### 3.2 RBAC com Escopo
- Papel não basta sozinho; a regra precisa considerar empresa, ação e módulo.
- Perfis críticos: solicitante, aprovador, lançador, auditor, administrador global.
- Segregação mínima: quem aprova não deve ser o mesmo usuário que executa etapas financeiras sensíveis sem justificativa.

### 3.3 Motor de Aprovação
- Necessário para compras, pagamentos, descontos, divergência de recebimento, ajustes de estoque e mudanças cadastrais sensíveis.
- Regras por faixa de valor, empresa, centro de custo e tipo de operação.

### 3.4 Auditoria e Histórico
- Log funcional e técnico.
- Versionamento de parâmetros fiscais, preços, BOM, salários e permissões.
- Registro de motivo da alteração em eventos sensíveis.

### 3.5 Fechamentos e Competências
- Fechamento financeiro mensal.
- Fechamento fiscal por período.
- Fechamento de folha por competência.
- Bloqueio de retroatividade sem permissão especial.

### 3.6 Integração por Eventos
- Vendas gera estoque, fiscal e financeiro.
- Compras gera estoque, fiscal e contas a pagar.
- Folha gera financeiro e contabilidade.
- Produção gera movimentação de estoque e custo.

### 3.7 Segurança by Design
- Threat modeling antes de módulos críticos entrarem em desenvolvimento.
- Classificação de dados por sensibilidade e retenção.
- Segredos fora do código, rotação e cofres dedicados.
- Logs auditáveis com mascaramento de dados sensíveis.
- Backups testados, RTO/RPO definidos e plano de resposta a incidente.

### 3.8 Contabilidade, Tesouraria e Consolidação
- Financeiro registra compromissos; tesouraria executa o ciclo bancário real; contabilidade reconhece o reflexo oficial.
- Fechamentos devem ser coordenados entre caixa, competência, apuração fiscal e escrituração contábil.
- Consolidação do grupo deve considerar operações intercompany e eliminações.

### 3.9 Intercompany
- Operações entre empresas do grupo exigem documento espelhado, reconciliação e trilha de auditoria.
- Transferência entre CNPJs diferentes não pode ser tratada como simples movimentação interna de depósito.
- Diferenças entre origem e destino devem abrir fila de reconciliação.

### 3.10 Plataforma Operacional Compartilhada
- Integrações, workflows, gestão documental, testes, migrações e observabilidade devem ser tratados como camadas comuns do ERP.
- Módulos não devem reinventar fila, notificação, anexo, aprovação ou monitoramento.

## 4. Cadastros Mestres como Domínio Central

- Cadastro global de produtos e serviços.
- Cadastro global de clientes, fornecedores e contatos.
- Catálogo de unidades, NCM, CFOP, CNAE, municípios, bancos e formas de pagamento.
- Estrutura organizacional: departamentos, centros de custo, cargos, filiais e depósitos.

## 5. Riscos de Projeto que Precisam Ser Evitados

1. Misturar cadastro global com saldo/transação local.
2. Fazer fiscal como camada manual separada dos processos de compra e venda.
3. Permitir que usuário troque de empresa sem refletir isso no escopo das consultas e gravações.
4. Não versionar parâmetros que afetam cálculo histórico.
5. Tentar ativar Produção ou Folha antes de estoque, financeiro e permissões estarem estáveis.

## 6. Blocos Estruturais do ERP

Além dos módulos operacionais, o ERP precisa tratar estes blocos como parte oficial da arquitetura:

- **Cadastros mestres compartilhados:** produtos, serviços, parceiros e tabelas legais.
- **Tesouraria e integração bancária:** cobrança, pagamentos, retorno e conciliação real.
- **Contabilidade formal:** partidas dobradas, fechamento e consolidação.
- **Intercompany:** operações internas, reconciliação e eliminações.
- **Motor de workflow/aprovação:** para compras, pagamentos, ajustes e exceções.
- **Gestão documental e anexos:** XML, contratos, documentos de funcionário, comprovantes.
- **API e integrações externas:** bancos, SEFAZ, prefeitura, e-mail, WhatsApp e conectores analíticos.
- **Observabilidade, testes e migrações:** para sustentar a operação e a evolução do sistema.
- **Security Core:** autenticação forte, sessão, rate limiting, auditoria, segredos e políticas globais.

## 7. Ordem Recomendada de Construção

1. Core multiempresa, autenticação, RBAC, auditoria e cadastros mestres.
2. Estoque, vendas, financeiro e compras totalmente integrados.
3. Tesouraria, contabilidade, custeio e intercompany.
4. Workflow, gestão documental, integrações e observabilidade.
5. Admin Central, fiscal e logística.
6. RH/DP, produção, qualidade e ativo imobilizado, conforme segmento.
7. CRM, serviços, BI e automações comerciais.

---
*Se o core multiempresa ficar sólido, os módulos crescem de forma segura. Se o core ficar frouxo, cada novo módulo multiplica a complexidade.*
