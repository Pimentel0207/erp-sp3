# Relatórios de Vendas

Os relatórios transformam dados em decisões. Cada relatório deve respeitar o contexto multi-empresa: filtrar por filial individual ou mostrar o consolidado.

## 1. Relatórios do MVP

### 1.1 Vendas por Período
- Total de vendas (valor e quantidade de pedidos) por dia, semana, mês ou ano.
- Gráfico de linha/barra com evolução temporal.
- Filtros: empresa, vendedor, status do pedido.

### 1.2 Vendas por Produto (Ranking)
- Top 10 produtos mais vendidos (por quantidade e por faturamento).
- Produtos que não vendem há X dias ("estoque parado").
- Filtros: empresa, categoria de produto, período.

### 1.3 Vendas por Cliente
- Top 10 clientes (maior faturamento).
- Clientes novos vs recorrentes.
- Ticket médio por cliente.

### 1.4 Vendas por Vendedor
- Ranking de vendedores por faturamento.
- Número de pedidos por vendedor.
- Ticket médio por vendedor.

---

## 2. Relatórios da Fase 2

### 2.1 Análise de Conversão (Orçamento → Pedido)
- Quantos orçamentos foram enviados vs quantos viraram pedido.
- Taxa de conversão por vendedor.
- Motivos de recusa (se registrados).
- Tempo médio entre orçamento e confirmação.

### 2.2 Comissões por Período
- Valor total de comissões a pagar por vendedor.
- Comissões pendentes vs pagas.
- Ranking de vendedores por comissão.
- Filtro por empresa e período.

### 2.3 Desempenho por Filial (Multi-Empresa)
- Faturamento de cada filial lado a lado.
- Ranking de filiais por vendas.
- Comparativo mês a mês por filial.
- Gráfico de participação: "Filial 1 representa 45% das vendas do grupo".

### 2.4 Ticket Médio
- Valor médio por pedido (total de vendas ÷ número de pedidos).
- Evolução do ticket médio ao longo do tempo.
- Ticket médio por empresa, vendedor, categoria de produto.

### 2.5 Curva ABC de Produtos
- **A (20% dos produtos = 80% do faturamento):** Produtos estrela, manter estoque alto.
- **B (30% dos produtos = 15% do faturamento):** Produtos intermediários.
- **C (50% dos produtos = 5% do faturamento):** Produtos de baixo giro, avaliar descontinuar.

---

## 3. Relatórios da Fase 3

### 3.1 Devoluções e Trocas
- Taxa de devolução (devoluções ÷ vendas × 100).
- Motivos mais frequentes.
- Produtos mais devolvidos.
- Custo das devoluções para a empresa.

### 3.2 Inadimplência Comercial
- Clientes com CRs vencidos (vinculados a vendas).
- Aging Report: vencido 1-30, 31-60, 61-90, +90 dias.
- Taxa de inadimplência por empresa.

### 3.3 Metas vs Realizado
- Barra de progresso por vendedor: meta mensal vs vendido.
- Por equipe/filial.
- Projeção: "No ritmo atual, o vendedor vai atingir 87% da meta".

### 3.4 Margem de Contribuição por Produto
- Receita - Custo = Margem por produto.
- Quais produtos dão mais lucro (não necessariamente os que vendem mais).

---

## 4. Visão Consolidada Multi-Empresa (Admin Matriz)

O Admin Matriz tem acesso a uma dashboard exclusiva que mostra todos os dados de todas as filiais em uma visão unificada:

| KPI | Descrição |
|:---|:---|
| Faturamento total do grupo | Soma de todas as empresas |
| Faturamento por filial | Gráfico de barras comparativo |
| Participação % por filial | Gráfico de pizza |
| Melhor vendedor do grupo | Considerando todas as filiais |
| Produto mais vendido do grupo | Consolidado de todas as empresas |
| Ticket médio do grupo | Média ponderada |

### Regra de acesso:
- **Usuário Local:** Vê apenas relatórios da sua empresa.
- **Gestor Filial:** Vê relatórios da sua empresa + comparativo básico com outras.
- **Admin Matriz:** Vê tudo, consolidado e individual.

## 5. Formatos de Exportação

| Formato | Uso |
|:---|:---|
| Dashboard (tela) | Visualização rápida no dia a dia |
| PDF | Enviar para diretoria ou parceiros |
| CSV / Excel | Análise avançada em planilhas |
| Impressão | Relatórios para reunião |

## 6. Fase de Implementação
- **MVP:** Vendas por período, por produto e por vendedor (tabelas simples).
- **Fase 2:** Todos os relatórios da Fase 2, gráficos, exportação PDF/CSV, visão multi-empresa.
- **Fase 3:** Curva ABC, margem de contribuição, metas vs realizado, projeções.

---
*Relatórios não são luxo, são sobrevivência. Sem eles, o gerente toma decisão no achismo.*
