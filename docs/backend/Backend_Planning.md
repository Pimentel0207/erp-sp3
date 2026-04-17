# Planejamento do Backend

O backend oficial do ERP será uma **API monolítica** construída com **FastAPI + Python**, usando **PostgreSQL** como banco transacional principal.

Essa decisão é intencional. Para a fase inicial e intermediária do ERP, uma arquitetura monolítica modular entrega:

- mais velocidade de implementação;
- menos custo de operação e observabilidade;
- menos complexidade distribuída;
- regras transacionais mais fáceis de manter;
- melhor coerência entre módulos muito acoplados, como estoque, vendas, financeiro, fiscal e contabilidade.

## 1. Arquitetura Escolhida

### API monolítica modular

O sistema não será dividido em microserviços neste momento. A estratégia é:

- um único backend;
- uma única base principal PostgreSQL;
- módulos separados por domínio dentro do mesmo código;
- filas assíncronas apenas para jobs, integrações e tarefas desacopladas.

### Por que monolito neste ERP?

- ERP tem alta dependência entre domínios.
- Muitos fluxos precisam de consistência transacional forte.
- Segurança e multiempresa ficam mais fáceis de reforçar em uma única aplicação.
- O time ganha velocidade sem assumir o custo operacional de uma arquitetura distribuída cedo demais.

## 2. Stack Oficial do Backend

- **Linguagem:** Python.
- **Framework Web:** FastAPI.
- **Validação e contratos:** Pydantic.
- **ORM recomendada:** SQLAlchemy 2.x.
- **Banco principal:** PostgreSQL.
- **Fila/cache/locks:** Redis.
- **Migrations:** Alembic.

## 3. Por que FastAPI?

O **FastAPI** foi escolhido porque oferece:

- alta produtividade para APIs empresariais;
- documentação automática via OpenAPI/Swagger;
- excelente integração com Pydantic;
- suporte nativo a `async/await` onde fizer sentido;
- boa ergonomia para autenticação, validação, versionamento e testes.

## 4. Estrutura do Backend

Mesmo sendo monolítico, o backend será organizado por camadas e domínios:

```text
backend/
├── app/
│   ├── api/              # Rotas HTTP
│   ├── core/             # Configurações, segurança, tenant context
│   ├── db/               # Sessão, base, migrations hooks
│   ├── modules/          # Domínios: sales, inventory, finance, etc.
│   ├── schemas/          # Schemas compartilhados / DTOs
│   ├── services/         # Regras transversais reutilizáveis
│   ├── workers/          # Jobs assíncronos e conectores
│   └── main.py           # Bootstrap da aplicação
├── tests/
├── requirements.txt
└── .env
```

### Organização por domínio dentro do monolito

Exemplo:

```text
backend/app/modules/
├── auth/
├── admin/
├── master_data/
├── inventory/
├── sales/
├── purchases/
├── finance/
├── treasury/
├── accounting/
├── fiscal/
└── workflow/
```

## 5. Estratégia Multi-Empresa no Backend

- **Middleware de Tenant:** Um componente que identifica o `company_id` em cada requisição (via Header ou Token JWT).
- **Filtro Global:** Garantir que todas as queries ao banco sempre incluam `WHERE company_id = X`.
- **Enforcement no Service Layer:** Revalidar escopo, papel e ação mesmo quando a rota já passou por autenticação.
- **Security Core:** Centralizar autenticação, autorização, rate limiting, auditoria, gestão de sessão e segredos.

## 6. Estratégia de Persistência

- PostgreSQL como banco primário desde o início.
- Nada de banco “temporário” para começar e migrar depois.
- Uso de migrations formais com Alembic.
- Constraints, índices e FKs como parte do desenho, não etapa posterior.
- Possível uso de `jsonb` apenas onde houver justificativa clara.

## 7. Estratégia de Processamento

- Requisições síncronas para operações normais da API.
- Jobs assíncronos para:
  - integrações externas;
  - notificações;
  - reprocessamentos;
  - tarefas pesadas não bloqueantes.

Isso preserva o backend monolítico, mas permite desacoplamento operacional onde realmente vale a pena.

## 8. Integração com Frontend (React)
- Comunicação via REST API com JSON.
- Autenticação baseada em JWT (JSON Web Tokens).
- CORS configurado para permitir requisições do Vite (localhost:5173).

## 9. Requisitos de Segurança Mínimos

- Validação de entrada via Pydantic em todas as APIs.
- ORM/queries parametrizadas para evitar injeção.
- MFA para perfis críticos.
- Logs estruturados com `request_id`, `user_id` e `company_id`.
- Segredos fora do código e rotação controlada.
- Rate limiting, lockout inteligente e trilha de auditoria.
- Pipeline com SAST, SCA e secret scanning.

## 10. Diretriz de Evolução

O backend deve continuar monolítico enquanto:

- o time ainda estiver construindo o core;
- os módulos estiverem em forte acoplamento transacional;
- a operação puder ser sustentada em uma aplicação única;
- a complexidade distribuída custar mais do que ajudar.

Se um dia houver necessidade real, o caminho será:

1. monolito modular bem organizado;
2. extração controlada de jobs/conectores;
3. só depois, eventual separação de serviços específicos.

---
*Decisão oficial: API monolítica modular em FastAPI/Python com PostgreSQL como base transacional principal.*
