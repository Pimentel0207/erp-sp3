# Custeio: Visão Geral

Custeio define como o ERP calcula, distribui e fecha os custos de produtos, operações e resultados. Ele conecta compras, estoque, produção, vendas e contabilidade para transformar movimentação em valor econômico confiável.

## Pilares do Domínio

| Pilar | Objetivo |
|:---|:---|
| Custo de Estoque | Definir como o saldo recebe valor |
| Landed Cost | Incorporar frete, seguro, impostos e despesas acessórias |
| Custo Industrial | Apropriar insumos, mão de obra e overhead |
| CMV / Custo da Receita | Determinar o custo reconhecido na venda |
| Fechamento de Custo | Congelar período e reconciliar diferenças |
| Análise de Margem | Medir lucratividade por produto, pedido, canal e empresa |

## Regras Multi-Empresa Fundamentais

1. Política de custo deve ser definida por empresa, com eventual padrão do grupo.
2. Reprocessamento de custo em período fechado exige reabertura formal.
3. Despesas acessórias de compra precisam ter regra clara de rateio.
4. Produto global não significa custo global; custo é sempre local por empresa e contexto operacional.
5. Custo usado em relatórios gerenciais precisa reconciliar com contabilidade e estoque.

## Métodos e Conceitos a Suportar

- Custo médio.
- Custo de reposição.
- CMV.
- Landed cost.
- Custo padrão versus custo real.
- Reavaliação.
- Margem bruta e margem de contribuição.

## Entidades Principais

- `cost_policies`
- `inventory_cost_layers`
- `landed_cost_allocations`
- `cost_revaluations`
- `cogs_entries`
- `cost_closings`
- `margin_snapshots`

## Fluxo Principal

```text
[Compra / produção / ajuste]
        -> [Atualização de custo]
        -> [Venda ou consumo]
        -> [Reconhecimento de CMV/custo]
        -> [Fechamento de período]
        -> [Relatórios de margem]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Custo médio e CMV básico |
| Fase 2 | Landed cost, reavaliação e fechamento de custo |
| Fase 3 | Custo industrial detalhado e margem avançada |
| Fase 4 | Custeio multicritério e simulações gerenciais |

## Dependências Críticas

- Compras.
- Estoque.
- Vendas.
- Produção.
- Contabilidade e BI.

---
*Sem política de custeio, o ERP até mede receita, mas não consegue afirmar lucro com segurança.*
