# Primeira Entrega Implementável

Este documento existe para evitar paralisia por planejamento. Ele define o menor recorte que já entrega valor real e cria a base correta para o restante do ERP.

## Objetivo da Primeira Entrega

Construir o core multiempresa e um fluxo operacional mínimo, sem tentar resolver todos os módulos de uma vez.

## Escopo Recomendado

### 1. Core de acesso

- login
- JWT
- MFA para perfis críticos
- troca de empresa ativa
- RBAC básico por empresa

### 2. Cadastros mínimos

- empresas
- usuários
- parceiros
- produtos
- depósitos

### 3. Estoque mínimo

- saldo por depósito
- movimentações
- ajuste controlado

### 4. Vendas mínimas

- pedido de venda rascunho
- confirmação de pedido
- reserva de estoque

### 5. Financeiro mínimo

- geração de CR a partir da venda
- baixa simples
- contas bancárias básicas

### 6. Compras mínimas

- ordem de compra
- recebimento simples
- geração de CP

### 7. Camadas transversais mínimas

- auditoria
- workflow simples
- notificações `in_app`
- testes de isolamento multiempresa

## O que Fica Fora da Primeira Entrega

- fiscal completo
- tesouraria avançada
- contabilidade completa
- intercompany avançado
- produção
- RH/DP
- BI executivo

## Critérios de Pronto

1. Usuário faz login e troca de empresa.
2. Produto e parceiro são cadastrados.
3. Compra gera entrada e CP.
4. Venda gera reserva, saída e CR.
5. Tudo respeita `company_id`.
6. Logs e testes básicos já existem.

## Resultado Esperado

Ao final dessa primeira entrega, o ERP ainda não está “completo”, mas já sai da fase teórica e entra em operação controlada de ponta a ponta no núcleo mais importante.

---
*Se a primeira entrega for pequena demais, ela não prova nada. Se for grande demais, ela nunca termina.*
