# Orçamento (Budget)

Planejar quanto pode gastar é tão importante quanto registrar quanto gastou.

## 1. O que é?

O Orçamento é um **plano financeiro antecipado**: a empresa define metas de receita e limites de despesa para um período (mensal, trimestral ou anual). O sistema então compara o **Previsto** vs **Realizado** em tempo real.

## 2. Fluxo do Orçamento

```
[Definição] → [Aprovação] → [Vigência] → [Acompanhamento] → [Revisão (se necessário)]
```

1. **Definição:** Gestor define quanto cada categoria (Plano de Contas) ou cada Centro de Custo pode gastar.
2. **Aprovação:** O orçamento precisa ser aprovado pela Diretoria/Matriz.
3. **Vigência:** Uma vez aprovado, ele passa a ser monitorado automaticamente.
4. **Acompanhamento:** Dashboard mostra barras de progresso (ex: "Marketing usou 72% do orçamento mensal").
5. **Revisão:** Se necessário, o orçamento pode ser revisado no meio do período.

## 3. Alertas de Orçamento

| Percentual consumido | Ação |
|:---:|:---|
| 0–70% | Normal (verde) |
| 70–90% | Atenção (amarelo) — notificação para o gestor |
| 90–100% | Crítico (vermelho) — alerta para a diretoria |
| >100% | Estourado — pode bloquear novos CPs naquela categoria |

## 4. Granularidade

O orçamento pode ser definido em diferentes níveis:
- **Por empresa:** Cada filial tem seu orçamento.
- **Por categoria (Plano de Contas):** Limite de R$5.000/mês para Marketing.
- **Por Centro de Custo:** O departamento de TI pode gastar até R$15.000/mês.
- **Combinado:** TI da Filial 2 pode gastar R$8.000/mês em Equipamentos.

## 5. Campos Essenciais

- **Table: `budgets`**
    - `id`, `company_id`, `name`, `period_start`, `period_end`
    - `status` (draft | approved | active | closed)
    - `approved_by`, `approved_at`

- **Table: `budget_lines`**
    - `id`, `budget_id`
    - `chart_account_id` (FK para Plano de Contas)
    - `cost_center_id` (FK opcional para Centro de Custo)
    - `planned_amount`
    - `realized_amount` (calculado automaticamente a partir dos CPs pagos)

## 6. Fase de Implementação
- **MVP:** Sem orçamento.
- **Fase 2:** Orçamento simples por categoria.
- **Fase 3:** Orçamento por Centro de Custo + alertas automáticos.

---
*Orçamento sem acompanhamento é só um documento bonito. O valor está no comparativo Previsto vs Realizado.*
