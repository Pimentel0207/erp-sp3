# O Que Ainda Falta no ERP

Este documento consolidou os pontos que ainda não estavam suficientemente detalhados na documentação do ERP. Ele continua útil como mapa de expansão, mas os principais temas listados abaixo já foram incorporados ao projeto em documentos próprios.

## Status Atual

Os principais blocos mapeados aqui já estão documentados nestes arquivos:

- [Contabilidade](./docs/contabilidade/Accounting_Overview.md)
- [Intercompany](./docs/intercompany/Intercompany_Overview.md)
- [Cadastros Mestres (MDM)](./docs/cadastros/Master_Data_Management.md)
- [Tesouraria e Integração Bancária](./docs/tesouraria/Treasury_Banking_Overview.md)
- [Arquitetura de Integrações](./docs/integracoes/Integration_Architecture.md)
- [Gestão Documental](./docs/documentos/Document_Management_Overview.md)
- [Workflow, Aprovações e Notificações](./docs/workflow/Workflow_Notifications_Overview.md)
- [Expedição e Logística](./docs/logistica/Logistics_Fulfillment_Overview.md)
- [BI Executivo](./docs/bi/Executive_BI_Overview.md)
- [Custeio](./docs/custos/Costing_Overview.md)
- [Serviços / Ordem de Serviço](./docs/servicos/Service_Operations_Overview.md)
- [Qualidade](./docs/qualidade/Quality_Management_Overview.md)
- [Ativo Imobilizado](./docs/ativos/Fixed_Assets_Overview.md)
- [Estratégia de Testes](./docs/plataforma/Test_Strategy.md)
- [Migrações, Seeds e Releases](./docs/plataforma/Data_Migrations_and_Release.md)
- [Observabilidade e Operação](./docs/plataforma/Observability_and_Operations.md)

O restante deste arquivo permanece como visão executiva das frentes que precisavam ser incorporadas ao desenho do ERP e da prioridade recomendada entre elas.

## Como ler este documento

- **Crítico:** se ficar de fora, aumenta muito o risco de retrabalho, inconsistência ou limitação séria do ERP.
- **Importante:** não bloqueia o desenho inicial, mas fará falta quando a operação amadurecer.
- **Opcional por segmento:** depende do tipo de empresa atendida.

## 1. Lacunas Críticas

## 1.1 Contabilidade formal

Hoje o projeto cobre bem o financeiro gerencial, mas ainda não descreve a contabilidade como módulo próprio.

### O que falta

- Lançamentos contábeis automáticos a partir de eventos do ERP.
- Partidas dobradas.
- Diário, razão, balancete e balanço.
- Fechamento contábil por período.
- Conciliação entre financeiro, fiscal, estoque e contabilidade.
- Regras de integração contábil por tipo de operação.

### Por que isso importa

Sem esse bloco, o ERP fica forte na operação e no controle gerencial, mas incompleto para empresas que precisam fechamento contábil confiável e rastreável.

### Prioridade sugerida

Alta.

## 1.2 Operações intercompany

O projeto já fala de matriz, filiais e visão consolidada, mas ainda falta detalhar o que acontece quando empresas do mesmo grupo transacionam entre si.

### O que falta

- Transferências intercompany com reflexo físico, fiscal e financeiro.
- Venda de uma empresa do grupo para outra.
- Cobranças e repasses internos.
- Reconciliação intercompany.
- Eliminações no consolidado gerencial.

### Por que isso importa

Em grupo empresarial real, esse ponto aparece cedo. Se não nascer bem desenhado, o consolidado fica inconsistente.

### Prioridade sugerida

Alta.

## 1.3 Cadastros mestres como domínio próprio

Os cadastros mestres aparecem espalhados em vários documentos, mas ainda não viraram uma camada formal e central do ERP.

### O que falta

- Documento específico para Master Data Management.
- Governança de produto, serviço, parceiro, unidade, banco, município, NCM, CFOP, CNAE e tabelas auxiliares.
- Regras de deduplicação e versionamento.
- Processo de inativação sem perda histórica.
- Herança global com override local.

### Por que isso importa

Sem essa camada, cada módulo tende a “puxar” seu próprio cadastro e isso vira duplicidade e conflito de regra.

### Prioridade sugerida

Alta.

## 1.4 Tesouraria e integração bancária real

O financeiro já cobre CP, CR e fluxo de caixa, mas ainda falta a camada bancária de operação real.

### O que falta

- CNAB remessa/retorno.
- Boleto.
- PIX.
- DDA.
- Baixa por retorno bancário.
- Tarifas, antecipação, borderô e conciliação mais profunda.

### Por que isso importa

Sem isso, o ERP registra financeiro, mas ainda não opera o ciclo bancário completo.

### Prioridade sugerida

Alta.

## 1.5 Arquitetura de integrações

Os documentos citam integrações externas, mas ainda não existe um desenho técnico consolidado para isso.

### O que falta

- Estratégia de APIs e webhooks.
- Contratos de integração.
- Idempotência.
- Retries e reprocessamento.
- Filas assíncronas.
- Observabilidade de integrações.
- Segurança entre serviços.

### Por que isso importa

Fiscal, bancos, e-mail, WhatsApp e automações dependem disso. Se essa camada ficar informal, surgem falhas difíceis de controlar.

### Prioridade sugerida

Alta.

## 2. Lacunas Importantes

## 2.1 Expedição e logística

Vendas já cobre entrega em nível macro, mas a logística operacional ainda não está descrita com profundidade.

### O que falta

- Separação e conferência.
- Romaneio.
- Embalagem.
- Transportadoras.
- Cálculo e gestão de frete.
- Rastreio.
- Prova de entrega.
- Ocorrências logísticas.

### Prioridade sugerida

Média/Alta, dependendo do tipo de operação.

## 2.2 Gestão documental

O projeto já cita anexos e documentos como necessidade transversal, mas ainda não existe um documento próprio para isso.

### O que falta

- Regras de anexos por módulo.
- Versionamento de documentos.
- Permissões por tipo de documento.
- Retenção e descarte.
- Armazenamento seguro para XML, contratos, documentos pessoais e comprovantes.

### Prioridade sugerida

Média/Alta.

## 2.3 Motor de workflow e notificações

Aprovação aparece em compras, financeiro, descontos, estoque e governança, mas o motor comum ainda não foi detalhado.

### O que falta

- Engine única de workflow.
- Inbox de tarefas.
- SLA de aprovação.
- Escalonamento.
- Lembretes.
- Histórico das etapas.
- Regras configuráveis por empresa, módulo e valor.

### Prioridade sugerida

Média/Alta.

## 2.4 BI executivo e visão analítica consolidada

Há relatórios por módulo, mas ainda falta a visão de BI mais estratégica.

### O que falta

- KPIs executivos do grupo.
- Painel de rentabilidade por empresa.
- Visão comparativa entre filiais.
- Tendências e séries históricas.
- Indicadores financeiros, comerciais, operacionais e fiscais em uma camada analítica comum.

### Prioridade sugerida

Média.

## 2.5 Custeio mais detalhado

Há custo médio, custo industrial e margem, mas ainda não há política de custo fechada no ERP como um todo.

### O que falta

- CMV formal.
- Custo de reposição.
- Landed cost em compras.
- Rateio de frete e despesas acessórias.
- Reavaliação de custo.
- Fechamento de custo por período.

### Prioridade sugerida

Média/Alta.

## 3. Lacunas Opcionais por Segmento

## 3.1 Ordem de serviço / prestação de serviços

Se o ERP também atender empresa de serviços, ainda falta um domínio operacional específico.

### O que falta

- Ordem de serviço.
- Contratos recorrentes.
- Apontamento de horas.
- Faturamento por serviço.
- Integração com NFS-e baseada na operação.

### Quando isso entra

Quando o ERP não for apenas comércio/indústria.

## 3.2 Qualidade

Produção e recebimento já encostam nesse tema, mas ainda não existe gestão da qualidade como área explícita.

### O que falta

- Inspeção de recebimento.
- Não conformidade.
- Controle de qualidade no processo.
- Ação corretiva.
- Rastreabilidade de lote com qualidade.

### Quando isso entra

Mais importante para indústria, alimentos, farmacêutico e operações com rastreabilidade forte.

## 3.3 Ativo imobilizado

Ainda não há um módulo para bens permanentes da empresa.

### O que falta

- Cadastro de ativos.
- Aquisição e incorporação.
- Transferência entre filiais.
- Depreciação.
- Baixa e venda de ativo.
- Integração contábil e fiscal.

### Quando isso entra

Quando a gestão patrimonial fizer parte do escopo do ERP.

## 4. Lacunas Técnicas e Operacionais

## 4.1 Estratégia de testes

Hoje existe preocupação com segurança, mas ainda não há um plano de testes do ERP como plataforma.

### O que falta

- Estratégia de testes unitários.
- Testes de integração.
- Testes de autorização e isolamento multiempresa.
- Testes de regressão financeira e fiscal.
- Testes de fechamento de período.

## 4.2 Migrações, seeds e versionamento operacional

Ainda falta documentar como o sistema evolui sem quebrar ambientes ou dados.

### O que falta

- Estratégia de migrations.
- Seeds iniciais.
- Versionamento de parâmetros.
- Rollout entre ambientes.
- Backfill de dados quando houver mudança estrutural.

## 4.3 Observabilidade detalhada

Admin Central já cita observabilidade, mas ainda não há desenho operacional explícito.

### O que falta

- Métricas.
- Logs centralizados.
- Tracing.
- Health checks.
- Monitoramento de filas e jobs.
- Alertas por severidade.

## 4.4 Arquivamento, soft delete e retenção legal

Esse ponto ainda está implícito, mas é importante em ERP.

### O que falta

- Política de exclusão lógica.
- Bloqueio após fechamento.
- Retenção legal por tipo de dado.
- Arquivamento histórico.
- Regras de restauração e consulta de históricos.

## 5. Ordem Recomendada do Que Falta

Se a ideia for continuar fortalecendo o planejamento antes da implementação, esta é a sequência mais segura:

1. Contabilidade.
2. Intercompany.
3. Cadastros mestres.
4. Tesouraria e integração bancária.
5. Arquitetura de integrações.
6. Gestão documental.
7. Workflow e notificações.
8. Expedição e logística.
9. BI executivo.
10. Custeio detalhado.

## 6. Resumo Executivo

O ERP já tem uma base muito boa e está acima da média em preocupação com multiempresa, segurança e integração entre módulos. O que falta agora é amadurecer as camadas estruturais que transformam a documentação de um “ERP com muitos módulos” em um “ERP empresarial completo”.

Os três maiores vazios hoje são:

- contabilidade formal;
- operações intercompany;
- cadastros mestres como domínio central.

Depois deles, o maior ganho vem de tesouraria bancária, integrações e gestão documental.

---
*Este arquivo serve como mapa de expansão do ERP. A ideia é usar essa lista para decidir, com calma, o que entra no escopo e em qual ordem.*
