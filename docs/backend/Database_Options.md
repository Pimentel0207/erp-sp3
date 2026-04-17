# Banco de Dados Oficial

O banco de dados oficial do ERP será o **PostgreSQL**.

Esta decisão já está fechada e faz parte da arquitetura base do projeto. Não vamos começar com SQLite nem tratar PostgreSQL como “migração futura”.

## 1. Por que PostgreSQL?

Para este ERP, PostgreSQL é a escolha mais segura porque combina:

- consistência transacional forte;
- excelente suporte a relacionamentos complexos;
- maturidade para sistemas empresariais;
- recursos úteis para multiempresa;
- compatibilidade muito boa com FastAPI + SQLAlchemy.

## 2. O que o PostgreSQL resolve bem neste ERP

### Multiempresa

- suporte sólido a filtros por `company_id`;
- possibilidade de usar Row Level Security (RLS) em camadas mais sensíveis;
- boa governança de índices e particionamento futuro.

### Regras transacionais

- pedidos que impactam estoque, financeiro e fiscal;
- compras com recebimento e títulos financeiros;
- fechamentos contábeis e conciliações;
- fluxos com alto acoplamento entre módulos.

### Escalabilidade

- suporta crescimento em volume e complexidade;
- ótimo ecossistema de backup, replicação e observabilidade;
- permite começar bem e crescer sem troca de banco.

## 3. Diretrizes de Uso

- Banco principal único: PostgreSQL.
- Ambiente local também com PostgreSQL via Docker Compose.
- Migrations formais com Alembic.
- Nada de usar SQLite “só para começar”.
- FKs, índices e constraints devem fazer parte do desenho desde o início.

## 4. Recursos do PostgreSQL que Devem Ser Aproveitados

- `uuid` para chaves primárias.
- `jsonb` para casos controlados de flexibilidade.
- índices compostos por `company_id` + chave de busca.
- constraints e unique indexes por escopo de empresa quando necessário.
- `timestamptz` para auditoria e rastreabilidade.
- views/materialized views para cenários analíticos selecionados.

## 5. Cuidados de Projeto

- Não abusar de `jsonb` para dados que deveriam ser relacionais.
- Não confiar apenas na aplicação para integridade referencial.
- Modelar índices pensando em filtros por empresa, período e status.
- Definir política clara de backup e restore desde cedo.

## 6. Stack Relacionada

- **Framework:** FastAPI
- **Linguagem:** Python
- **ORM recomendada:** SQLAlchemy 2.x
- **Migrations:** Alembic
- **Banco:** PostgreSQL

## 7. Conclusão

Para este ERP, PostgreSQL não é só a melhor opção. É a opção certa para a arquitetura escolhida.

---
*Decisão oficial: PostgreSQL como banco principal desde o início do projeto.*
