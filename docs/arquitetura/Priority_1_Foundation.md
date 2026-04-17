# Prioridade 1: Fundação do Projeto

Esta fase define a base real para iniciar a implementação do ERP sem retrabalho estrutural.

## 1. Stack Técnica Alvo

- **Frontend:** React + Vite + TypeScript.
- **Backend:** FastAPI + Python.
- **Banco principal:** PostgreSQL.
- **Cache / fila / locks:** Redis.
- **Storage local e homologação:** S3 compatível (MinIO no local).
- **E-mail local:** MailHog.

## 2. Fundação de Frontend

- App Shell com sidebar, topbar e barra de contexto multiempresa.
- Roteamento por domínio.
- Estrutura de componentes base para tabela, formulário, dashboard, status e workflow.
- Estado de autenticação e contexto de empresa.
- Design tokens centralizados.

Arquivo relacionado:
- [UX_UI_Architecture.md](./UX_UI_Architecture.md)

## 3. Fundação de Backend

- Estrutura `api`, `core`, `models`, `schemas`, `services`, `workers`.
- Middleware de tenant.
- Enforcement server-side de autorização.
- Auditoria estruturada.
- Base para fila assíncrona e integrações.

Arquivos relacionados:
- [Backend_Planning.md](../backend/Backend_Planning.md)
- [Canonical_Data_Model.md](../backend/Canonical_Data_Model.md)
- [API_Contracts.md](../backend/API_Contracts.md)

## 4. Fundação de Plataforma

- Ambiente local padronizado.
- Estratégia de migrations e seeds.
- Estratégia de testes.
- Logs, métricas e monitoramento inicial.

Arquivos relacionados:
- [Development_Environment.md](../plataforma/Development_Environment.md)
- [Test_Strategy.md](../plataforma/Test_Strategy.md)
- [Data_Migrations_and_Release.md](../plataforma/Data_Migrations_and_Release.md)
- [Observability_and_Operations.md](../plataforma/Observability_and_Operations.md)

## 5. Entrega Inicial Recomendada

O time não deve iniciar por “todos os módulos”. A primeira entrega implementável recomendada está em:

- [Implementation_Starter_Slice.md](./Implementation_Starter_Slice.md)

## 6. Critérios de Saída da Fase

1. Projeto roda localmente com ambiente padronizado.
2. Modelo de dados canônico inicial está validado.
3. Contratos de API do core estão definidos.
4. Shell da interface e contexto multiempresa estão especificados.
5. Primeira fatia implementável está priorizada.

---
*A fundação certa não é a que parece sofisticada no papel. É a que já prepara o primeiro incremento sem quebrar o segundo.*
