# Módulo de RH e Departamento Pessoal: Visão Geral

RH e DP administram pessoas, vínculos e obrigações trabalhistas. Em um ERP multiempresa, esse módulo precisa separar o cadastro global do colaborador da alocação legal e financeira em cada empresa.

## Por que exige cuidado em Multi-Empresa?

- Um colaborador pode atuar em mais de uma filial, mas seu vínculo empregatício precisa apontar para a empresa contratante.
- Custos de folha podem ser apropriados para centros de custo ou filiais diferentes da empresa pagadora.
- Permissões de RH são altamente sensíveis e exigem trilha de auditoria.
- Eventos de folha, benefícios e ponto precisam respeitar calendário, sindicato e convenção aplicáveis por empresa.

## Pilares do Módulo

| Pilar | Objetivo |
|:---|:---|
| Cadastro de Colaboradores | Dados pessoais, documentos, dependentes, contratos e anexos |
| Estrutura Organizacional | Cargos, departamentos, centros de custo, gestores e lotações |
| Departamento Pessoal | Admissão, férias, afastamentos, rescisão e benefícios |
| Controle de Ponto/Frequência | Jornadas, escalas, banco de horas, exceções e aprovações |
| Folha de Pagamento | Proventos, descontos, encargos e provisões |
| Segurança e Auditoria | Proteção de dados pessoais e histórico de alterações |

## Regras Multi-Empresa Fundamentais

1. O cadastro da pessoa pode ser global (`person_id`), mas o vínculo empregatício deve ser por empresa (`employment_contract.company_id`).
2. Toda verba de folha deve indicar competência, empresa pagadora, centro de custo e natureza contábil.
3. Transferência de colaborador entre empresas do grupo não pode sobrescrever histórico; deve gerar encerramento e novo vínculo.
4. Ponto e folha precisam suportar alocação operacional em outra filial sem quebrar a obrigação legal da empresa contratante.
5. Dados sensíveis devem ter permissão em nível de campo e logs de visualização para perfis de RH.

## Entidades Principais

- `people`
- `employees`
- `employment_contracts`
- `employee_allocations`
- `job_positions`
- `work_schedules`
- `time_entries`
- `payroll_periods`
- `payroll_runs`
- `payroll_events`
- `benefits`
- `vacations`
- `terminations`

## Fluxo Principal

```text
[Admissão] -> [Contrato e lotação] -> [Ponto/Frequência] -> [Fechamento da competência]
                                                         -> [Cálculo da folha]
                                                         -> [Encargos e provisões]
                                                         -> [Integração com financeiro e contábil]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| MVP | Cadastro de colaboradores, cargos, salários, lotação e folha simplificada |
| Fase 2 | Controle de ponto, banco de horas, férias, afastamentos e aprovações |
| Fase 3 | Encargos, provisões, integração contábil/financeira e relatórios gerenciais |
| Fase 4 | eSocial, benefícios flexíveis, autosserviço do colaborador e portal do gestor |

## Dependências Críticas

- Financeiro: salários, encargos, benefícios e provisões como contas a pagar.
- Permissões: LGPD, acesso restrito, segregação entre consulta e alteração salarial.
- Administração Central: gestão global de usuários, matriz de acesso e auditoria.

---
*Em RH multiempresa, pessoa e vínculo não são a mesma coisa. Separar bem essas camadas evita erro legal, contábil e operacional.*
