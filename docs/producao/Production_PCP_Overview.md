# Módulo de Produção / PCP: Visão Geral

Produção e PCP transformam insumos em produto acabado com planejamento, controle de consumo e rastreabilidade de custos. Este módulo só faz sentido quando a empresa industrializa, monta ou beneficia produtos.

## Quando este módulo é necessário?

- Indústria, montagem, marcenaria, confecção, alimentos ou operação com transformação.
- Empresas que precisam explodir estrutura de produto, reservar matéria-prima e acompanhar etapas produtivas.
- Operações com custo industrial, perdas, refugos e apontamento de produção.

## Pilares do Módulo

| Pilar | Objetivo |
|:---|:---|
| Estrutura de Produto (BOM) | Definir componentes, quantidades e perdas padrão |
| Roteiro de Produção | Operações, centros de trabalho e tempos padrão |
| Planejamento (PCP) | Necessidade de materiais, capacidade e programação |
| Ordem de Produção | Executar fabricação e consumo de insumos |
| Apontamento de Chão de Fábrica | Registrar início, fim, perdas, retrabalho e produtividade |
| Custo Industrial | Apropriar mão de obra, máquina, insumos e overhead |

## Regras Multi-Empresa Fundamentais

1. BOM, roteiro e centros de trabalho podem ser globais, mas custo, versão ativa e disponibilidade devem aceitar variação por empresa.
2. Ordem de produção sempre pertence a uma `company_id` e a um estoque/deposito produtivo.
3. Consumo de matéria-prima e entrada de produto acabado precisam movimentar estoque com rastreabilidade de lote.
4. Produção terceirizada e industrialização por encomenda exigem tratamento fiscal e financeiro específico.
5. Alterações em BOM e roteiro devem ser versionadas para preservar histórico de custo e rastreabilidade.

## Entidades Principais

- `boms`
- `bom_versions`
- `bom_items`
- `work_centers`
- `routings`
- `routing_operations`
- `production_orders`
- `production_consumptions`
- `production_outputs`
- `material_requirements`
- `production_costs`

## Fluxo Principal

```text
[Demanda de venda/estoque mínimo] -> [MRP/PCP]
                                  -> [Ordem de produção]
                                  -> [Reserva de matéria-prima]
                                  -> [Apontamentos]
                                  -> [Consumo de insumos]
                                  -> [Entrada de produto acabado]
                                  -> [Custo industrial]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | BOM, ordem de produção simples e movimentação de estoque |
| Fase 2 | Roteiros, centros de trabalho, perdas e apontamentos |
| Fase 3 | MRP, capacidade produtiva, custo industrial e relatórios |
| Fase 4 | APS, manutenção integrada, qualidade e chão de fábrica em tempo real |

## Dependências Críticas

- Estoque: lotes, depósitos, custo, reserva e rastreabilidade.
- Compras: ressuprimento de matéria-prima.
- Fiscal: industrialização, remessas e retornos.
- Financeiro: custo padrão/real e impacto gerencial.

---
*Produção não deve ser ativada antes de estoque e compras estarem maduros. Caso contrário, o ERP perde rastreabilidade logo no primeiro consumo.*
