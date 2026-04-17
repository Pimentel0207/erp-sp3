# Impostos e Tributos (Contexto Brasil)

O Brasil tem um dos sistemas tributários mais complexos do mundo. Este documento planeja como o ERP lida com impostos.

## 1. Abordagem: Registro, não cálculo automático (no início)

No MVP, o sistema **registra** os impostos como lançamentos financeiros (CP com categoria de impostos), sem tentar calcular automaticamente alíquotas. O cálculo fica com o contador.

Na Fase 3+, conforme o sistema amadurece, podemos integrar cálculos automáticos.

## 2. Regimes Tributários do Brasil

O sistema deve saber em qual regime cada empresa opera, pois impacta tudo:

| Regime | Faturamento máx/ano | Complexidade |
|:---|:---|:---:|
| **MEI** | R$81.000 | Baixa |
| **Simples Nacional** | R$4.800.000 | Média |
| **Lucro Presumido** | R$78.000.000 | Alta |
| **Lucro Real** | Sem limite | Muito Alta |

- **Cada empresa (CNPJ) pode estar em um regime diferente.** A Matriz pode ser Lucro Presumido e uma filial pode ser Simples Nacional.

## 3. Impostos Comuns a Registrar

### Sobre Vendas (Receita)
| Imposto | Incidência | Nota |
|:---|:---|:---|
| ICMS | Circulação de mercadorias | Varia por estado (7% a 18%) |
| PIS | Receita bruta | 0,65% ou 1,65% |
| COFINS | Receita bruta | 3% ou 7,6% |
| ISS | Serviços | Varia por município (2% a 5%) |
| IPI | Industrializados | Varia por produto |

### Sobre Folha / RH
| Imposto | Incidência |
|:---|:---|
| INSS (patronal) | Sobre salário bruto |
| FGTS | 8% sobre salário bruto |
| IRRF (funcionário) | Retido na fonte |

### Sobre a Empresa
| Imposto | Incidência |
|:---|:---|
| DAS (Simples) | Imposto unificado mensal |
| IRPJ | Lucro da empresa |
| CSLL | Lucro da empresa |

## 4. Campos no Sistema

- **Na tabela `companies`:** Adicionar campo `tax_regime` (mei | simples | presumido | real).
- **Na tabela de produtos (futuro):** Adicionar `ncm` (código fiscal do produto) e `icms_rate`.
- **Na tabela de lançamentos:** O campo `category` / `chart_account_id` já permite classificar CPs como "Imposto".

## 5. Obrigações Acessórias (Informativo)

Além de pagar o imposto, a empresa precisa enviar declarações ao governo:

| Obrigação | Periodicidade | Quem entrega |
|:---|:---|:---|
| DAS (Simples) | Mensal | Simples Nacional |
| SPED Fiscal | Mensal | LP / LR |
| SPED Contribuições | Mensal | LP / LR |
| EFD-Reinf | Mensal | Todos |
| DIRF | Anual | Todos |
| Balanço / DRE | Anual | LP / LR |

> *O ERP não precisa gerar essas declarações no início, mas os dados financeiros devem estar organizados o suficiente para que o contador consiga extraí-los facilmente.*

## 6. Fase de Implementação
- **MVP:** Campo `tax_regime` na empresa. Impostos lançados manualmente como CP.
- **Fase 2:** Categorização automática de impostos. Alerta de vencimento do DAS.
- **Fase 3:** Cálculo automático de ICMS em vendas. Integração com SPED (exportação de dados).
- **Fase 4:** Integração NF-e / SEFAZ.

---
*No início, o contador é seu melhor amigo. O sistema só precisa facilitar o trabalho dele, não substituí-lo.*
