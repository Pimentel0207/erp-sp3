# Módulo Fiscal: Visão Geral

O módulo fiscal é responsável por garantir que operações de compra, venda, serviço e estoque estejam legalmente corretas e devidamente escrituradas. No Brasil, ele precisa ser tratado como um núcleo transversal do ERP, não como uma funcionalidade isolada.

## Por que é o módulo mais complexo?

- Regras mudam por UF, município, regime tributário e tipo de operação.
- O cálculo depende de NCM, CFOP, CST/CSOSN, origem, destinatário e finalidade da operação.
- Fiscal conversa com Vendas, Compras, Estoque, Financeiro e cadastros mestres ao mesmo tempo.
- Uma falha aqui afeta emissão de nota, apuração de imposto, crédito tributário e obrigações acessórias.

## Pilares do Módulo

| Pilar | Objetivo |
|:---|:---|
| Motor Tributário | Calcular ICMS, ICMS-ST, IPI, PIS, COFINS, ISS e retenções |
| Emissão Fiscal | NF-e, NFC-e, NFS-e, MDF-e e demais documentos conforme escopo |
| Recepção Fiscal | Importar XML de entrada e validar consistência com compras |
| Escrituração | Livros fiscais, apurações e relatórios legais |
| Obrigações Acessórias | SPED Fiscal, SPED Contribuições, Sintegra e arquivos municipais |
| Governança Fiscal | Parametrização, vigência, auditoria e rastreabilidade por regra |

## Regras Multi-Empresa Fundamentais

1. Cada empresa precisa ter sua própria configuração fiscal: regime, inscrições, certificados, séries e ambientes.
2. Produto, serviço e parceiro podem ser globais, mas parâmetros fiscais devem aceitar variação por empresa.
3. O cálculo de imposto deve ser versionado por vigência; nunca sobrescrever regra antiga.
4. Emissão fiscal depende de evento de negócio confirmado, não de dado digitado manualmente sem origem.
5. Toda rejeição de SEFAZ ou prefeitura precisa ficar registrada com status, protocolo e histórico de tentativa.

## Entidades Principais

- `tax_profiles`
- `fiscal_company_settings`
- `product_fiscal_profiles`
- `service_fiscal_profiles`
- `tax_rules`
- `electronic_documents`
- `electronic_document_items`
- `sefaz_events`
- `fiscal_books`
- `tax_apportionments`
- `sped_batches`

## Fluxo Principal de Saída

```text
[Pedido/Venda confirmada] -> [Validação fiscal] -> [Cálculo de impostos]
                           -> [Geração de XML] -> [Transmissão SEFAZ/Prefeitura]
                           -> [Autorização] -> [Escrituração] -> [Financeiro/Contábil]
```

## Fluxo Principal de Entrada

```text
[XML/NF recebida] -> [Validação fornecedor e itens] -> [Conferência com compra]
                  -> [Apuração de créditos/impostos] -> [Escrituração]
                  -> [Liberação para estoque e financeiro]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Parametrização fiscal básica, cadastro fiscal de produtos e integração com documentos de compra/venda |
| Fase 2 | Emissão de NF-e e importação XML de entrada com validações |
| Fase 3 | SPED/Sintegra, apuração automática e relatórios fiscais |
| Fase 4 | NFS-e multi-município, contingência, manifesto, automações avançadas e monitor fiscal |

## Dependências Críticas

- Cadastros mestres: produtos, serviços, clientes, fornecedores, empresas, municípios.
- Compras e Vendas: origem dos documentos fiscais.
- Estoque: natureza da movimentação, custo, lote e rastreabilidade.
- Financeiro: retenções, tributos a recolher, créditos tributários.

---
*No ERP brasileiro, fiscal precisa nascer acoplado ao processo de negócio. Se entrar no fim do projeto, vira retrabalho caro.*
