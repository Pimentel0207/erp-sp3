# Relatórios Financeiros

Os relatórios são o produto final de todo o módulo financeiro. Se os dados estão bem organizados (CP/CR, Plano de Contas, Centro de Custo), os relatórios se geram praticamente sozinhos.

## 1. Relatórios do MVP

### 1.1 Extrato de Movimentações
- Lista cronológica de todas as entradas e saídas.
- Filtros: período, tipo (entrada/saída), categoria, empresa.
- Exportação: PDF e CSV.

### 1.2 Contas a Pagar (Vencidas e a Vencer)
- Lista de CPs com status Agendado ou Vencido.
- Ordenado por data de vencimento.
- Totalizado por período e por fornecedor.

### 1.3 Contas a Receber (Vencidas e a Vencer)
- Lista de CRs por status.
- Destaque para inadimplentes (vencidos há mais de X dias).
- Totalizado por período e por cliente.

### 1.4 Fluxo de Caixa Realizado
- Gráfico de barras: entradas vs saídas por dia/semana/mês.
- Linha de saldo acumulado.

---

## 2. Relatórios da Fase 2

### 2.1 DRE — Demonstração do Resultado do Exercício
O relatório mais importante para saber se a empresa dá lucro ou prejuízo.

```
(+) Receita Bruta de Vendas
(-) Deduções (Impostos sobre vendas, devoluções)
(=) Receita Líquida
(-) Custo de Mercadorias Vendidas (CMV)
(=) Lucro Bruto
(-) Despesas Operacionais
    (-) Despesas Administrativas
    (-) Despesas Comerciais
    (-) Despesas com Pessoal
(=) Resultado Operacional (EBITDA)
(-) Despesas Financeiras
(-) Impostos sobre Lucro
(=) Lucro Líquido
```

> **Multi-empresa:** A DRE pode ser gerada por filial individual OU consolidada (todas as empresas juntas).

### 2.2 Fluxo de Caixa Projetado
- Baseado nos CP/CR em aberto.
- Mostra o saldo previsto para os próximos 30, 60, 90 dias.
- Alerta visual se o saldo projetado ficar negativo.

### 2.3 Análise por Centro de Custo
- Gráfico de pizza: distribuição de despesas por departamento.
- Comparativo mensal: quanto cada centro gastou mês a mês.

### 2.4 Previsto vs Realizado (Orçamento)
- Barras de progresso por categoria do Plano de Contas.
- Vermelho para categorias estouradas.
- Comparativo mensal com a meta orçamentária.

---

## 3. Relatórios da Fase 3

### 3.1 Balanço Patrimonial
- Ativo (bens + direitos) vs Passivo (obrigações) + Patrimônio Líquido.
- Requer um Plano de Contas completo (incluindo contas de Ativo e Passivo).

### 3.2 Relatório de Inadimplência
- Top clientes devedores.
- Aging Report: valor vencido por faixa de dias (1-30, 31-60, 61-90, +90 dias).
- Taxa de inadimplência (% de CRs não pagos no prazo).

### 3.3 Relatório Consolidado Multi-Empresa
- Visão única com os números de todas as filiais lado a lado.
- Ranking de filiais por faturamento, despesa, lucro.
- Apenas para usuários Admin da Matriz.

---

## 4. Formas de Apresentação

| Formato | Uso |
|:---|:---|
| **Dashboard (gráficos)** | Visão rápida no dia a dia |
| **Tabela interativa** | Análise detalhada com filtros |
| **PDF** | Enviar para diretoria, contador, banco |
| **CSV / Excel** | Cruzar com dados externos |

---
*Um ERP sem bons relatórios é apenas um formulário de dados glorificado.*
