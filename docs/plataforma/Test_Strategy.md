# Estratégia de Testes do ERP

Este documento define como o ERP deve ser validado como plataforma, e não apenas como coleção de telas e CRUDs. O foco é reduzir regressões em regras críticas de multiempresa, financeiro, fiscal e segurança.

## Objetivos

- Garantir isolamento entre empresas.
- Proteger fluxos financeiros, fiscais e contábeis.
- Validar integrações e workflows críticos.
- Reduzir regressões em fechamentos e eventos encadeados.

## Pirâmide Recomendada

| Camada | Objetivo |
|:---|:---|
| Testes unitários | Regras puras, cálculos, validações e policies |
| Testes de integração | Banco, serviços, filas e integrações internas |
| Testes de contrato | APIs, webhooks e conectores externos |
| Testes end-to-end | Fluxos críticos ponta a ponta |
| Testes de segurança e autorização | Escopo, RBAC, MFA, abuso de fluxo |

## Cenários Obrigatórios

- Usuário da empresa A não acessa dados da empresa B.
- Venda gera estoque, financeiro e fiscal corretamente.
- Compra gera recebimento, CP e reflexo fiscal.
- Fechamento bloqueia retroatividade.
- Intercompany gera espelhamento e reconciliação.
- Reprocessamento de integração não duplica efeito.
- Workflow respeita alçadas e escalonamento.

## Ambientes e Dados

- Base semente com matriz e pelo menos duas filiais.
- Massa de dados com clientes, fornecedores, produtos e contas.
- Cenários especiais para fiscal, devolução, rateio e falha de integração.

## Gates de Qualidade

- Nenhuma rota crítica sem teste de autorização.
- Nenhum fluxo financeiro/fiscal sem integração mínima validada.
- Módulos com cálculo devem ter suite de regressão dedicada.
- Releases importantes devem passar por smoke test multiempresa.

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Unitários e integração para core multiempresa |
| Fase 2 | Contrato, autorização e fluxos críticos financeiros |
| Fase 3 | E2E, integrações externas e regressão por módulo |
| Fase 4 | Performance, caos controlado e resiliência operacional |

---
*ERP sem estratégia de testes vira refém do medo de mexer em regra crítica.*
