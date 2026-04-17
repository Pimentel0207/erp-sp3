# Plano de Contas

O Plano de Contas é a espinha dorsal da contabilidade do ERP. Ele classifica todas as receitas e despesas para que os relatórios façam sentido.

## O que é?
Uma árvore hierárquica de categorias financeiras. Cada lançamento (CP ou CR) é vinculado a uma conta desse plano.

## Exemplo de Estrutura

```
1. RECEITAS
   1.1 Receita Operacional
       1.1.1 Receita de Venda de Produtos
       1.1.2 Receita de Prestação de Serviços
   1.2 Receita Não Operacional
       1.2.1 Rendimento de Aplicações
       1.2.2 Venda de Ativo

2. DESPESAS
   2.1 Despesas Operacionais
       2.1.1 Custo de Mercadorias Vendidas (CMV)
       2.1.2 Despesas com Pessoal
           2.1.2.1 Salários
           2.1.2.2 Encargos Sociais
           2.1.2.3 Benefícios
       2.1.3 Despesas Administrativas
           2.1.3.1 Aluguel
           2.1.3.2 Energia Elétrica
           2.1.3.3 Internet e Telefonia
       2.1.4 Despesas Comerciais
           2.1.4.1 Comissões de Vendas
           2.1.4.2 Marketing e Publicidade
   2.2 Despesas Financeiras
       2.2.1 Juros e Encargos Bancários
       2.2.2 IOF e Tarifas
   2.3 Impostos e Tributos
       2.3.1 Simples Nacional / IRPJ / CSLL
```

## Regras do Plano de Contas

- **Cada empresa pode ter seu próprio Plano de Contas** (customizável) OU usar um modelo padrão do sistema.
- **Somente contas "folha" (sem filhos) podem receber lançamentos.** Contas pai servem apenas para agrupamento.
- O Plano de Contas é a base dos relatórios DRE e Balanço.

## Campos Essenciais

- **Table: `chart_of_accounts`**
    - `id`, `company_id`, `code` (ex: "2.1.3.1"), `name`
    - `type` (revenue | expense | asset | liability)
    - `parent_id` (FK para conta pai — estrutura de árvore)
    - `is_leaf` (boolean — só folhas recebem lançamentos)

## Impacto nos Relatórios
Com um Plano de Contas bem estruturado, o sistema gera automaticamente:
- **DRE (Demonstração de Resultado):** Receitas - Despesas = Lucro/Prejuízo.
- **Relatório por Categoria:** Quanto gastei em "Aluguel" nos últimos 12 meses?
- **Comparativo Mensal:** Janeiro vs Fevereiro em cada categoria.

---
*Esse módulo pode ser simplificado no MVP: comece com categorias simples (Receita / Despesa / Transferência) e evolua para o Plano de Contas completo na Fase 2.*
