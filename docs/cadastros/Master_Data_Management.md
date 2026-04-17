# Cadastros Mestres (MDM): Visão Geral

Cadastros mestres são a espinha dorsal do ERP. Eles definem os dados compartilhados que sustentam todos os módulos, evitando duplicidade, inconsistência e conflitos entre empresas do grupo.

## O que entra como dado mestre?

- Produtos.
- Serviços.
- Clientes, fornecedores e contatos.
- Unidades de medida.
- Bancos, carteiras, contas auxiliares.
- NCM, CFOP, CNAE, municípios, países, naturezas de operação.
- Formas e condições de pagamento.
- Estrutura organizacional base: departamentos, cargos, centros de custo.

## Pilares do MDM

| Pilar | Objetivo |
|:---|:---|
| Cadastro Global | Manter uma versão mestre compartilhada pelo grupo |
| Parametrização Local | Permitir regras por empresa sem duplicar o cadastro |
| Governança | Definir dono, aprovador e critérios de publicação |
| Qualidade de Dados | Deduplicação, validação, status e consistência |
| Versionamento | Preservar histórico de atributos sensíveis |
| Ciclo de Vida | Criar, revisar, inativar e substituir sem perder rastreabilidade |

## Regras Multi-Empresa Fundamentais

1. O cadastro mestre deve ser global por padrão; a exceção local precisa ser explícita.
2. Regras locais não devem criar nova entidade quando bastaria parametrização por empresa.
3. Inativação não pode apagar histórico transacional.
4. Dados legais e fiscais sensíveis precisam de vigência/versionamento.
5. Mudanças críticas no mestre devem disparar auditoria e, quando necessário, workflow de aprovação.

## Estrutura Conceitual

| Camada | Exemplo |
|:---|:---|
| Mestre Global | Produto `SKU-001`, Cliente `ABC Ltda`, Banco `341` |
| Parametrização por Empresa | Preço, custo, crédito, fiscal, disponibilidade, conta contábil |
| Uso Operacional | Pedido, nota, pagamento, folha, produção |

## Entidades Principais

- `master_products`
- `master_services`
- `master_partners`
- `partner_contacts`
- `master_units`
- `master_legal_tables`
- `master_banks`
- `master_payment_terms`
- `company_master_overrides`
- `master_versions`
- `master_merge_history`

## Fluxo Principal

```text
[Solicitação de novo cadastro]
        -> [Validação e deduplicação]
        -> [Aprovação de governança]
        -> [Publicação no mestre global]
        -> [Overrides locais por empresa]
        -> [Uso pelos módulos operacionais]
```

## Regras de Governança Recomendadas

- Produto e serviço: governança central com participação das áreas fiscal, compras e comercial.
- Parceiros: criação global com validação de documento e risco básico.
- Tabelas legais: atualização controlada por vigência.
- Estruturas organizacionais: criação central com uso local.
- Merge de duplicados: sempre preservar histórico e aliases.

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Produtos, serviços, parceiros, UOM e tabelas auxiliares básicas |
| Fase 2 | Governança, deduplicação, versionamento e overrides por empresa |
| Fase 3 | Stewardship, score de qualidade de dados e manutenção em massa controlada |
| Fase 4 | MDM avançado com APIs de publicação e sincronização externa |

## Dependências Críticas

- Todos os módulos operacionais.
- Admin Central para governança e políticas.
- Segurança para trilha de alteração.
- Integrações para sincronização com serviços externos.

---
*Quando o cadastro mestre é fraco, cada módulo tenta consertar por conta própria. Aí o ERP cresce, mas a consistência encolhe.*
