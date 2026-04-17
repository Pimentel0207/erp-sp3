# Centro de Custo e Resultados

O Centro de Custo permite saber **para onde** o dinheiro está indo dentro da empresa, além de apenas **no que** ele foi gasto.

## 1. O que é?

Enquanto o Plano de Contas classifica o **tipo** da despesa (aluguel, salário, marketing), o Centro de Custo classifica **quem** ou **qual área** gerou aquela despesa.

```
Exemplo:
Uma conta de R$500 de internet.
- Plano de Contas: 2.1.3.3 - Internet e Telefonia (O QUE)
- Centro de Custo: Departamento Comercial (QUEM/ONDE)
```

## 2. Estrutura Hierárquica

```
Empresa ABC (Filial 1)
├── Administrativo
│   ├── Diretoria
│   └── Financeiro
├── Comercial
│   ├── Vendas Internas
│   └── Vendas Externas
├── Operacional
│   ├── Logística
│   └── Produção
└── TI
```

## 3. Centro de Custo vs Centro de Resultado
- **Centro de Custo:** Departamentos que só geram despesa (RH, TI, Financeiro).
- **Centro de Resultado:** Departamentos que geram receita E despesa (Vendas, Filial X). Permite calcular o lucro/prejuízo daquela unidade.

> **Dica multi-empresa:** Cada filial pode ser um "Centro de Resultado". Assim, a Matriz consegue ver qual filial dá lucro e qual dá prejuízo.

## 4. Campos Essenciais

- **Table: `cost_centers`**
    - `id`, `company_id`, `name`, `code`
    - `type` (cost | result)
    - `parent_id` (FK para hierarquia)
    - `manager` (responsável pelo centro)
    - `is_active` (boolean)

## 5. Uso Prático
- Todo lançamento financeiro (CP/CR) pode, opcionalmente, ser vinculado a um Centro de Custo.
- Relatórios: "Quanto o departamento Comercial gastou este mês?" / "Qual filial é mais lucrativa?"

## 6. Fase de Implementação
- **MVP:** Sem Centro de Custo (simplificar).
- **Fase 2:** Implementar com vinculação opcional nos lançamentos.
- **Fase 3:** Relatórios de performance por Centro de Resultado.

---
*O Centro de Custo é opcional no dia a dia, mas poderoso para gestão estratégica.*
