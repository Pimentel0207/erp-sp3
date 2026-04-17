# Observabilidade e Operação

Observabilidade é a camada que permite entender a saúde do ERP em produção. Ela cobre logs, métricas, traces, jobs, filas, alertas e playbooks de operação.

## Objetivos

- Detectar falhas antes que virem incidente maior.
- Enxergar gargalos de performance e integrações.
- Rastrear eventos críticos por usuário, empresa e request.
- Dar ao time operacional capacidade real de resposta.

## Pilares

| Pilar | Objetivo |
|:---|:---|
| Logs Estruturados | Registrar eventos técnicos e funcionais com correlação |
| Métricas | Medir throughput, erro, latência e filas |
| Tracing | Seguir uma operação ponta a ponta |
| Monitor de Jobs | Controlar processos assíncronos e integrações |
| Alertas | Notificar anomalias e falhas por severidade |
| Runbooks | Definir resposta operacional para eventos conhecidos |

## Eventos que Precisam de Observabilidade Reforçada

- Falhas de autenticação e abuso de acesso.
- Emissão fiscal rejeitada.
- Retorno bancário inconsistente.
- Fila parada ou DLQ crescendo.
- Fechamento com divergência.
- Integração externa indisponível.
- Lentidão em consulta multiempresa pesada.

## Regras Recomendadas

1. Toda operação crítica deve carregar `request_id`, `user_id` e `company_id`.
2. Jobs assíncronos precisam de status, tentativas e motivo de falha.
3. Alertas devem ter dono operacional e playbook vinculado.
4. Observabilidade deve separar o que é incidente técnico do que é exceção funcional.
5. Logs precisam respeitar políticas de segurança e mascaramento.

## Entidades/Componentes Esperados

- `application_logs`
- `audit_logs`
- `job_runs`
- `queue_metrics`
- `integration_monitors`
- `alert_rules`
- `incident_playbooks`

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Logs estruturados, health checks e monitor de jobs |
| Fase 2 | Métricas, alertas e dashboards operacionais |
| Fase 3 | Tracing distribuído, correlação ponta a ponta e runbooks formais |
| Fase 4 | SLOs, capacity planning e automações operacionais |

---
*Sem observabilidade, todo bug em produção começa parecendo mistério. Com observabilidade, ele começa parecendo trabalho resolvível.*
