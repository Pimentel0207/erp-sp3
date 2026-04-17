# Operações Intercompany: Visão Geral

Intercompany é o domínio que trata transações entre empresas do mesmo grupo. Em um ERP multiempresa maduro, isso precisa existir como camada própria, porque a visão consolidada depende de regras claras para movimentações internas.

## Onde Intercompany Aparece

- Transferência de estoque entre empresas do grupo.
- Venda de uma empresa para outra.
- Rateio ou repasse de despesas.
- Compartilhamento de serviços administrativos.
- Empréstimos, adiantamentos e contas correntes internas.
- Consolidação e eliminações gerenciais/contábeis.

## Pilares do Domínio

| Pilar | Objetivo |
|:---|:---|
| Operações Internas | Registrar compra, venda, transferência ou repasse entre empresas do grupo |
| Reflexo Espelhado | Garantir documento correspondente em ambas as empresas |
| Reconciliação Intercompany | Confirmar que origem e destino batem entre si |
| Política de Preço de Transferência | Definir como o grupo precifica operações internas |
| Consolidação e Eliminação | Remover efeitos internos da visão consolidada |

## Regras Multi-Empresa Fundamentais

1. Toda operação intercompany deve registrar empresa origem e empresa destino explicitamente.
2. Transferência física entre empresas não pode ser tratada como mera movimentação interna de depósito.
3. Cada lado da operação precisa ter reflexo fiscal, financeiro e contábil compatível com sua natureza.
4. Divergências entre os lados da operação devem abrir fila de reconciliação, nunca ajuste invisível.
5. Consolidação do grupo deve considerar eliminações de receita, despesa, contas recíprocas e estoque interno quando aplicável.

## Tipos de Operação

| Tipo | Exemplo |
|:---|:---|
| Transferência de estoque | Matriz envia mercadoria para filial de outro CNPJ do grupo |
| Compra e venda interna | Empresa A vende produto para Empresa B |
| Rateio de despesa | Matriz rateia aluguel, marketing ou TI para filiais |
| Reembolso / repasse | Uma empresa paga algo em nome de outra |
| Serviço intercompany | Centro administrativo presta serviço para outra empresa do grupo |

## Entidades Principais

- `intercompany_transactions`
- `intercompany_transaction_items`
- `intercompany_policies`
- `intercompany_price_rules`
- `intercompany_accounts`
- `intercompany_reconciliations`
- `intercompany_disputes`
- `consolidation_eliminations`

## Fluxo Principal

```text
[Empresa origem inicia operação]
        -> [Política intercompany define reflexo]
        -> [Documento espelhado criado na empresa destino]
        -> [Estoque / Fiscal / Financeiro / Contábil são atualizados]
        -> [Reconciliação entre as partes]
        -> [Consolidação aplica eliminações]
```

## Pontos Críticos de Projeto

- Não misturar transferência entre depósitos da mesma empresa com transferência entre CNPJs diferentes.
- Garantir numeração e rastreabilidade entre documentos espelhados.
- Definir conta corrente intercompany para diferenças temporárias.
- Versionar política de preço e regras de alocação.
- Controlar aprovações especiais quando a matriz impõe a operação para filiais.

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Transferência intercompany com reflexo operacional e financeiro básico |
| Fase 2 | Compra/venda interna, conta corrente intercompany e reconciliação |
| Fase 3 | Rateios, serviços intercompany e eliminações consolidadas |
| Fase 4 | Regras avançadas de preço de transferência e automações corporativas |

## Dependências Críticas

- Estoque: transferências e saldos.
- Compras e Vendas: documentos espelhados.
- Fiscal: natureza da operação e documentos fiscais.
- Financeiro e Tesouraria: liquidação e repasse.
- Contabilidade: contas recíprocas e eliminações.

---
*Sem intercompany explícito, o ERP até opera, mas o consolidado do grupo passa a mentir sem ninguém perceber rápido.*
