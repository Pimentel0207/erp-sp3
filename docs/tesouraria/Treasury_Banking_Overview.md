# Tesouraria e Integração Bancária: Visão Geral

Tesouraria é a camada operacional do relacionamento entre o ERP e os bancos. Ela complementa o financeiro, cuidando de cobrança, pagamento, retorno bancário, liquidação e posição real de caixa.

## Diferença entre Financeiro e Tesouraria

- **Financeiro:** registra compromisso, vencimento, baixa e visão gerencial.
- **Tesouraria:** executa e reconcilia o relacionamento bancário real.

## Pilares do Domínio

| Pilar | Objetivo |
|:---|:---|
| Contas Bancárias e Caixas | Manter estrutura bancária por empresa |
| Cobrança | Boleto, PIX, carteiras e remessa/retorno |
| Pagamentos | Borderô, pagamentos em lote, liquidação e comprovantes |
| Conciliação Bancária | Casar extrato real com títulos e movimentos internos |
| DDA e Débitos Bancários | Capturar obrigações vindas do banco |
| Custos Financeiros | Tarifas, juros, antecipação e liquidação de cartões |

## Regras Multi-Empresa Fundamentais

1. Toda conta bancária pertence a uma `company_id`.
2. Credenciais bancárias, certificados e carteiras são sempre segregados por empresa.
3. Liquidação bancária deve apontar o título de origem; baixa sem vínculo explícito deve entrar em reconciliação.
4. Retorno bancário nunca pode alterar título silenciosamente sem trilha de evento.
5. A Matriz pode visualizar consolidado, mas a execução bancária deve respeitar escopo e alçada.

## Operações que a Tesouraria Deve Cobrir

- Emissão de boleto.
- Cobrança via PIX.
- Remessa CNAB de cobrança e pagamento.
- Retorno CNAB e baixa automática.
- Conciliação via OFX/CSV/API.
- DDA para contas a pagar.
- Liquidação de cartão e antecipação.
- Transferência entre contas do grupo, quando autorizada.

## Entidades Principais

- `bank_accounts`
- `bank_wallets`
- `payment_slips`
- `pix_charges`
- `cnab_batches`
- `cnab_batch_items`
- `bank_statements`
- `bank_statement_lines`
- `dda_documents`
- `payment_borderos`
- `card_settlements`
- `bank_fees`

## Fluxo de Recebimento

```text
[CR gerado]
    -> [Título segue para cobrança]
    -> [Boleto / PIX / Cartão]
    -> [Banco liquida]
    -> [Retorno bancário]
    -> [Baixa automática / reconciliação]
    -> [Fluxo de caixa e contabilidade atualizados]
```

## Fluxo de Pagamento

```text
[CP aprovado]
    -> [Borderô / lote de pagamento]
    -> [Remessa CNAB / API bancária]
    -> [Confirmação do banco]
    -> [Baixa financeira]
    -> [Fluxo de caixa e contabilidade atualizados]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Contas bancárias, conciliação simples, boleto e baixa manual assistida |
| Fase 2 | CNAB remessa/retorno, PIX, borderô e baixa automática |
| Fase 3 | DDA, cartões, antecipação, tarifas e integrações bancárias diretas |
| Fase 4 | Tesouraria corporativa, pooling e automações de caixa avançadas |

## Dependências Críticas

- Financeiro: títulos e baixas.
- Segurança: segredos bancários, MFA e alçadas.
- Integrações: CNAB, APIs bancárias, webhooks.
- Contabilidade: reflexos de liquidação, tarifa e antecipação.

---
*Sem tesouraria, o ERP conhece o título. Com tesouraria, ele acompanha o dinheiro de verdade.*
