# Módulo de Compras (Suprimentos): Visão Geral

Compras é o espelho operacional de Vendas. Enquanto Vendas reduz estoque e gera contas a receber, Compras repõe estoque, formaliza obrigações com fornecedores e gera contas a pagar.

## Por que exige cuidado em Multi-Empresa?

- Um mesmo fornecedor pode atender várias empresas do grupo.
- Cada compra pertence a uma `company_id` e a um CNPJ comprador.
- A entrada de mercadoria impacta o estoque da empresa correta.
- O financeiro deve gerar a obrigação para a empresa correta.
- O fiscal precisa validar CFOP, CST, NCM, XML e impostos da nota daquela empresa.
- A Matriz pode negociar globalmente, mas a execução precisa respeitar a autonomia de cada filial.

## Pilares do Módulo

| Pilar | Objetivo |
|:---|:---|
| Cadastro Global de Fornecedores | Compartilhar parceiros entre empresas com regras locais por filial |
| Solicitação de Compra | Registrar demanda interna antes da negociação |
| Ordem de Compra | Formalizar o pedido ao fornecedor |
| Recebimento de Mercadoria | Confirmar quantidades, lotes, qualidade e divergências |
| Integração com Estoque | Gerar entrada física e atualização de saldo |
| Integração com Financeiro | Gerar contas a pagar a partir da nota/condição negociada |
| Integração com Fiscal | Validar XML, tributos recuperáveis e escrituração |

## Fluxo Principal

```text
[Necessidade interna] -> [Solicitação de compra] -> [Cotação] -> [Ordem de compra]
                                                              -> [Recebimento físico]
                                                              -> [Conferência fiscal]
                                                              -> [Entrada no estoque]
                                                              -> [Geração de contas a pagar]
```

## Regras Multi-Empresa Fundamentais

1. Toda ordem de compra deve carregar `company_id`, `branch_id`, `supplier_id`, `currency_id` e `operation_type`.
2. Fornecedor pode ser global, mas inscrição estadual, condição de pagamento, conta contábil e retenções podem variar por empresa.
3. Recebimento físico e aceite fiscal não precisam acontecer no mesmo momento; o sistema deve suportar pendência de conferência.
4. Divergências entre pedido, recebimento e nota devem gerar workflow de aprovação, nunca ajuste silencioso.
5. Contas a pagar só podem ser geradas a partir de documento confirmado e rastreável.

## Entidades Principais

- `suppliers`
- `supplier_company_settings`
- `purchase_requisitions`
- `purchase_quotes`
- `purchase_orders`
- `purchase_order_items`
- `goods_receipts`
- `goods_receipt_items`
- `supplier_invoices`
- `supplier_invoice_taxes`
- `accounts_payable_links`

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| MVP | Cadastro de fornecedores, ordem de compra, recebimento simples, entrada em estoque, geração básica de contas a pagar |
| Fase 2 | Solicitação de compra, cotação, aprovação por alçada, divergência de recebimento, múltiplos depósitos |
| Fase 3 | Integração fiscal completa com XML, impostos recuperáveis, retenções e compra de serviço |
| Fase 4 | Contratos de fornecimento, portal do fornecedor, compras centralizadas pela matriz |

## Dependências Críticas

- Estoque: saldos, lotes, depósitos, custo médio e bloqueio por inspeção.
- Financeiro: contas a pagar, rateio por centro de custo, aprovação de pagamento.
- Fiscal: validação de documento, crédito tributário e escrituração.
- Permissões: segregação entre solicitar, aprovar, receber e lançar financeiro.

---
*Compras robusto não é só registrar pedido; é conectar necessidade, recebimento, obrigação financeira e conformidade fiscal sem perder rastreabilidade.*
