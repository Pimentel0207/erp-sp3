# Módulo de Vendas: Visão Geral

O módulo de Vendas é o motor de receita do ERP. Ele conecta **Clientes**, **Produtos (Estoque)** e **Financeiro**, gerando impacto direto nos três módulos simultaneamente.

## Por que exige cuidado em Multi-Empresa?

- Cada empresa (CNPJ) emite suas próprias vendas e documentos fiscais.
- Um mesmo **cliente** pode comprar em filiais diferentes.
- Cada empresa pode ter **preços diferentes** para o mesmo produto.
- A venda baixa o estoque **daquela empresa específica**.
- O financeiro (CR) é gerado para **aquela empresa específica**.
- Comissões de vendedores pertencem à empresa onde a venda ocorreu.
- A Matriz precisa ver o **consolidado de vendas de todas as filiais**.

## Pilares do Módulo de Vendas

| Pilar | Arquivo |
|:---|:---|
| Cadastro de Clientes | [Sales_Customers.md](./Sales_Customers.md) |
| Tabela de Preços | [Sales_Pricing.md](./Sales_Pricing.md) |
| Orçamentos (Propostas) | [Sales_Quotations.md](./Sales_Quotations.md) |
| Pedidos de Venda | [Sales_Orders.md](./Sales_Orders.md) |
| Comissões de Vendedores | [Sales_Commissions.md](./Sales_Commissions.md) |
| Devoluções e Trocas | [Sales_Returns.md](./Sales_Returns.md) |
| Relatórios de Vendas | [Sales_Reports.md](./Sales_Reports.md) |

## Fluxo Completo de uma Venda

```
[Cliente solicita] → [Orçamento] → [Pedido de Venda] → [Faturamento/NF] → [Expedição/Entrega] → [Recebimento do Pagamento]
                                         ↓                    ↓                    ↓                        ↓
                                    Reserva Estoque      Gera CR no          Baixa Estoque           Gera entrada no
                                    (Disponível → Reservado)  Financeiro     (Reservado → Saída)      Fluxo de Caixa
```

### Integração com outros módulos a cada etapa:

| Etapa da Venda | Módulo de Estoque | Módulo Financeiro |
|:---|:---|:---|
| Orçamento criado | Nenhum impacto | Nenhum impacto |
| Pedido confirmado | Reserva quantidade (Disponível -1) | Nenhum impacto |
| Faturamento | Nenhum impacto adicional | Gera CR (Conta a Receber) |
| Expedição/Entrega | Baixa definitiva (Reservado → Saída) | Nenhum impacto |
| Pagamento recebido | Nenhum impacto | CR quitado → Entrada no Fluxo de Caixa |
| Devolução | Estoque volta (Entrada por devolução) | CR cancelado ou Nota de Crédito |

## Regra Multi-Empresa Fundamental

> **Toda venda pertence a uma `company_id`.** Isso define:
> - De qual estoque o produto sai.
> - Para qual CNPJ o CR é gerado.
> - Qual tabela de preço se aplica.
> - Qual vendedor comissiona.
> - Qual filial aparece nos relatórios.

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| MVP | Cadastro de Clientes, Pedido de Venda simplificado (sem orçamento), Baixa de estoque |
| Fase 2 | Orçamentos, Tabela de Preços por empresa, Comissões, Relatórios |
| Fase 3 | Devoluções/Trocas, Faturamento com NF-e, Condições comerciais avançadas |

---
*Uma venda não é apenas "vender". É reservar, faturar, entregar, receber e registrar. Cada etapa importa.*
