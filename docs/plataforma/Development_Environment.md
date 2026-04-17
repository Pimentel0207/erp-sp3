# Ambiente de Desenvolvimento

Este documento define o ambiente-alvo para desenvolvimento local do ERP. Mesmo antes da implementação completa, ele serve como referência para stack, variáveis, serviços auxiliares e fluxo de trabalho do time.

## 1. Objetivo

- Padronizar como o projeto roda localmente.
- Evitar diferenças grandes entre máquinas do time.
- Preparar o caminho para Docker Compose, testes e CI/CD.

## 2. Serviços Locais Esperados

| Serviço | Papel |
|:---|:---|
| `frontend` | Aplicação React/Vite |
| `api` | API principal FastAPI |
| `worker` | Jobs assíncronos, integrações, notificações |
| `postgres` | Banco principal |
| `redis` | Cache, fila, rate limiting e locks |
| `minio` | Storage local para documentos e anexos |
| `mailhog` | Captura de e-mails em desenvolvimento |

## 3. Estrutura Recomendada

```text
.
├── frontend/
├── backend/
├── infra/
│   ├── docker/
│   └── compose/
├── .env.example
└── docker-compose.yml
```

## 4. Variáveis de Ambiente Principais

| Variável | Exemplo | Finalidade |
|:---|:---|:---|
| `APP_ENV` | `development` | Ambiente atual |
| `FRONTEND_PORT` | `5173` | Porta do frontend |
| `API_PORT` | `8000` | Porta da API |
| `POSTGRES_DB` | `erp_sp3` | Nome do banco |
| `POSTGRES_USER` | `erp` | Usuário do banco |
| `POSTGRES_PASSWORD` | `erp_local` | Senha local |
| `DATABASE_URL` | `postgresql+psycopg://...` | Conexão da aplicação |
| `REDIS_URL` | `redis://redis:6379/0` | Cache/fila |
| `JWT_SECRET` | `change-me` | Segredo JWT |
| `STORAGE_ENDPOINT` | `http://minio:9000` | Storage local |
| `STORAGE_BUCKET` | `erp-documents` | Bucket padrão |
| `MAILER_HOST` | `mailhog` | SMTP local |

## 5. Docker Compose de Referência

Estrutura-alvo:

```yaml
services:
  postgres:
    image: postgres:16
  redis:
    image: redis:7
  minio:
    image: minio/minio
  mailhog:
    image: mailhog/mailhog
  api:
    build: ./backend
  worker:
    build: ./backend
  frontend:
    build: ./frontend
```

## 6. Fluxo Local Esperado

### Subir serviços base

```bash
docker compose up -d postgres redis minio mailhog
```

### Rodar backend

```bash
cd backend
uvicorn app.main:app --reload --port 8000
```

### Rodar worker

```bash
cd backend
python -m app.worker
```

### Rodar frontend

```bash
cd frontend
npm install
npm run dev
```

## 7. Fluxo de Testes Esperado

### Backend

```bash
cd backend
pytest
```

### Frontend

```bash
cd frontend
npm test
```

### Integração

```bash
docker compose up -d
pytest tests/integration
```

## 8. Regras de Ambiente

- Nada de segredos reais em desenvolvimento local.
- `.env` local não deve ir para o repositório.
- Seeds devem criar matriz + duas filiais + usuários padrão de teste.
- O ambiente local precisa suportar anexos, e-mails e filas simuladas.

## 9. Próximos Artefatos que Devem Surgir

- `api` e `frontend` com Dockerfiles próprios
- scripts de seed
- scripts de reset do ambiente
- Makefile ou task runner padronizado

## 10. Artefatos Já Disponíveis no Repositório

- [`.env.example`](../../.env.example)
- [`docker-compose.yml`](../../docker-compose.yml)

---
*Ambiente local bem definido economiza dias de atrito antes mesmo do primeiro módulo ficar pronto.*
