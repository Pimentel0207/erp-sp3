# Ativo Imobilizado: Visão Geral

Ativo imobilizado administra bens permanentes da empresa: máquinas, veículos, mobiliário, equipamentos, imóveis e outros ativos sujeitos a controle patrimonial, transferência e depreciação.

## Pilares do Domínio

| Pilar | Objetivo |
|:---|:---|
| Cadastro Patrimonial | Identificar o bem e sua localização |
| Incorporação | Registrar aquisição e entrada em operação |
| Movimentação Interna | Transferir entre empresa, filial, centro de custo e responsável |
| Depreciação | Calcular e reconhecer desgaste contábil |
| Baixa e Alienação | Encerrar vida útil ou vender o ativo |

## Regras Multi-Empresa Fundamentais

1. O ativo pertence a uma empresa específica, ainda que o grupo acompanhe consolidado.
2. Transferência entre empresas do grupo exige trilha patrimonial, contábil e fiscal.
3. Depreciação deve respeitar política por classe de ativo e vigência.
4. Baixas e vendas precisam de aprovação e reflexo financeiro/contábil.

## Entidades Principais

- `fixed_assets`
- `asset_classes`
- `asset_movements`
- `asset_depreciations`
- `asset_impairments`
- `asset_disposals`

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Cadastro patrimonial e movimentação básica |
| Fase 2 | Depreciação e integração contábil |
| Fase 3 | Transferências intercompany, baixa e alienação |

## Dependências Críticas

- Compras.
- Contabilidade.
- Intercompany.
- Gestão Documental.

---
*Ativo imobilizado não é só lista de bens. É patrimônio com valor, localização e reflexo contábil contínuo.*
