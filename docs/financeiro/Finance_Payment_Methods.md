# Formas de Pagamento e Recebimento

Este documento detalha como o sistema lidará com as diferentes formas de pagamento e recebimento, tanto para CP quanto para CR.

## 1. Formas de Pagamento Suportadas

| Forma | Tipo | Observação |
|:---|:---:|:---|
| Dinheiro | Entrada imediata | Cai direto no caixa físico |
| PIX | Entrada imediata | Cai na conta bancária indicada |
| Boleto Bancário | Entrada com prazo | Pode levar 1-3 dias para compensar |
| Cartão de Débito | Entrada D+1 | Geralmente cai no próximo dia útil |
| Cartão de Crédito | Entrada D+30 | O valor só cai após 30 dias (ou parcelado) |
| Transferência Bancária (TED/DOC) | Entrada D+0/D+1 | Depende do horário |
| Cheque | Entrada com risco | Pode ser pré-datado e pode ser devolvido |
| Crediário/Promissória | Parcelado | Controle manual de parcelas |

## 2. Impacto no Fluxo de Caixa

A forma de pagamento afeta **quando** o dinheiro entra de fato:

```
Venda de R$1.000 no dia 01/04:

- Dinheiro/PIX:    Entra no Fluxo de Caixa em 01/04
- Cartão Débito:   Entra em 02/04 (D+1)
- Cartão Crédito:  Entra em 01/05 (D+30)
- Cartão 3x:       Entra R$333 em 01/05, R$333 em 01/06, R$333 em 01/07
- Boleto 30dd:     Entra em 01/05 (se o cliente pagar no vencimento)
```

> **Dica:** O sistema precisa saber a data prevista de **liquidação** (quando o dinheiro realmente cai), não apenas a data da venda.

## 3. Taxas e Deduções

Algumas formas de pagamento têm custos para a empresa:

| Forma | Taxa típica |
|:---|:---|
| Cartão de Crédito | 2% a 5% do valor (depende da bandeira/adquirente) |
| Cartão de Débito | 1% a 2% |
| Boleto Bancário | R$2 a R$5 por boleto emitido |
| PIX | Geralmente gratuito para PJ |

- O sistema deve registrar o **valor bruto** (R$1.000) e o **valor líquido** recebido (R$1.000 - taxa).
- A diferença (taxa) é registrada como uma despesa financeira automaticamente.

## 4. Parcelamentos

Quando uma venda ou CP é parcelado:
- O sistema gera múltiplos lançamentos (um por parcela).
- Cada parcela tem sua `data_vencimento`, `valor` e `status` individual.
- No dashboard, o gestor vê o valor total e o número de parcelas restantes.

## 5. Campos Essenciais

- **Table: `payment_methods`**
    - `id`, `company_id`, `name`
    - `type` (cash | pix | credit_card | debit_card | boleto | transfer | check | installment)
    - `days_to_settle` (dias para o dinheiro cair: 0 para PIX, 1 para débito, 30 para crédito)
    - `fee_percentage` (taxa percentual, ex: 3.5)
    - `fee_fixed` (taxa fixa por transação, ex: R$2.50)
    - `is_active` (boolean)

## 6. Fase de Implementação
- **MVP:** Formas básicas (Dinheiro, PIX, Boleto, Cartão). Sem cálculo automático de taxas.
- **Fase 2:** Cálculo automático de taxas e previsão de liquidação no Fluxo de Caixa.
- **Fase 3:** Integração com operadoras de cartão e bancos para conciliação automática.

---
*A forma de pagamento impacta diretamente o fluxo de caixa. Ignorar isso gera uma visão distorcida da saúde financeira.*
