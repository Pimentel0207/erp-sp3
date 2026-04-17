# BI Executivo e Analytics: Visão Geral

BI é a camada analítica que transforma dados operacionais do ERP em indicadores executivos, comparativos e visão consolidada do grupo. Ele vai além de relatórios transacionais e precisa de governança própria.

## Pilares do Domínio

| Pilar | Objetivo |
|:---|:---|
| KPIs Executivos | Medir saúde financeira, comercial, operacional e fiscal |
| Camada Analítica | Organizar fatos e dimensões sem sobrecarregar o transacional |
| Consolidação Multi-Empresa | Unir indicadores do grupo com visão por empresa |
| Governança Métrica | Garantir definição única de indicador |
| Exploração e Exportação | Permitir filtros, drill-down e compartilhamento |

## Regras Multi-Empresa Fundamentais

1. Indicadores consolidados precisam respeitar regras de intercompany e eliminações.
2. O usuário só pode ver métricas e detalhamentos compatíveis com seu escopo.
3. Definições de KPI devem ser centralizadas e versionadas.
4. A camada analítica não deve depender exclusivamente de consultas pesadas no banco transacional.
5. Dados sensíveis devem permitir masking e agregação segura.

## Indicadores Esperados

- Faturamento do grupo.
- EBITDA e margem por empresa.
- Saldo projetado e inadimplência.
- Giro, cobertura e ruptura de estoque.
- SLA de compra, expedição e entrega.
- Eficiência produtiva.
- Indicadores fiscais e de folha.

## Entidades Principais

- `kpi_catalog`
- `kpi_definitions`
- `analytic_dimensions`
- `analytic_snapshots`
- `executive_dashboards`
- `dashboard_widgets`
- `report_exports`

## Fluxo Principal

```text
[Dados operacionais]
        -> [Transformação analítica]
        -> [Snapshots / fatos / dimensões]
        -> [Dashboards executivos]
        -> [Drill-down e exportação]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | KPIs operacionais e executivos básicos por empresa |
| Fase 2 | Consolidação do grupo e dashboards corporativos |
| Fase 3 | Camada analítica dedicada, tendências e séries históricas |
| Fase 4 | Projeções, alertas inteligentes e benchmarking interno |

## Dependências Críticas

- Todos os módulos operacionais.
- Intercompany.
- Contabilidade e Tesouraria.
- Integrações para cargas analíticas.

---
*Relatório responde o que aconteceu. BI ajuda a entender por que aconteceu e para onde o grupo está indo.*
