# Expedição e Logística: Visão Geral

Expedição e logística tratam a saída física da mercadoria depois que a venda é confirmada. Esse domínio conecta estoque, comercial, fiscal e transporte, garantindo que o pedido certo saia do lugar certo e chegue ao cliente com rastreabilidade.

## Pilares do Domínio

| Pilar | Objetivo |
|:---|:---|
| Separação (Picking) | Definir o que será coletado no depósito |
| Conferência e Embalagem | Garantir quantidade, integridade e volume transportado |
| Expedição | Autorizar saída e gerar documentação logística |
| Frete e Transportadoras | Controlar transportadora, modalidade e custo |
| Rastreio e Entrega | Acompanhar status até a prova de entrega |
| Ocorrências Logísticas | Registrar atraso, avaria, recusa e reentrega |

## Regras Multi-Empresa Fundamentais

1. Toda expedição pertence à empresa que vendeu e ao depósito de origem correto.
2. Cada embarque precisa manter vínculo com pedido, nota, volumes e transportadora.
3. Entrega parcial deve atualizar pedido, estoque e fiscal sem perda de rastreabilidade.
4. Custo logístico precisa estar disponível para análise gerencial por empresa e operação.
5. Devoluções logísticas e recusa de entrega devem reabrir fluxo operacional com trilha clara.

## Entidades Principais

- `shipments`
- `shipment_items`
- `pick_lists`
- `packing_units`
- `carriers`
- `freight_quotes`
- `tracking_events`
- `delivery_proofs`
- `logistics_occurrences`

## Fluxo Principal

```text
[Pedido liberado para expedição]
        -> [Picking]
        -> [Conferência]
        -> [Embalagem e volumes]
        -> [Expedição]
        -> [Transporte e rastreio]
        -> [Entrega / ocorrência / devolução]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Picking, conferência e expedição básica |
| Fase 2 | Transportadoras, frete, volumes e rastreio |
| Fase 3 | Prova de entrega, ocorrências e automações logísticas |
| Fase 4 | Otimização de roteirização, SLA de entrega e indicadores avançados |

## Dependências Críticas

- Vendas.
- Estoque.
- Fiscal.
- Clientes e endereços.
- BI e Custeio para análise de frete e desempenho.

---
*Venda confirmada sem expedição estruturada é promessa. Logística é o que transforma promessa em entrega real.*
