# Gestão Documental: Visão Geral

Gestão documental organiza os arquivos e evidências que sustentam os processos do ERP: XML, contratos, comprovantes, laudos, documentos de funcionários, anexos de pedidos e registros legais.

## Por que isso precisa ser um domínio próprio?

- Documentos não são apenas anexos visuais; muitos têm valor legal, fiscal e operacional.
- RH, fiscal, compras, financeiro e qualidade dependem de retenção e acesso controlado.
- Sem governança documental, o ERP vira só um repositório disperso de arquivos.

## Pilares do Domínio

| Pilar | Objetivo |
|:---|:---|
| Repositório Central | Guardar documentos de forma organizada e segura |
| Vinculação por Contexto | Relacionar arquivos a empresa, módulo, entidade e processo |
| Versionamento | Manter histórico de revisões e evidência da versão válida |
| Permissões e Classificação | Restringir acesso por sensibilidade e tipo documental |
| Retenção e Descarte | Atender exigências legais e políticas internas |
| Assinatura e Integridade | Preservar originalidade e evidência de alteração |

## Tipos de Documento Esperados

- XML de NF-e, NFC-e, NFS-e e eventos fiscais.
- Contratos de clientes, fornecedores e colaboradores.
- Comprovantes de pagamento e liquidação.
- Laudos de qualidade e inspeção.
- Documentos pessoais e admissionais.
- Anexos de pedidos, orçamentos, devoluções e chamados.

## Regras Multi-Empresa Fundamentais

1. Todo documento deve ter vínculo claro com `company_id` ou com entidade global autorizada.
2. Permissão documental deve considerar tipo de documento, módulo, empresa e sensibilidade.
3. Documentos legais ou fiscais não podem ser substituídos sem versionamento.
4. Exclusão física deve ser exceção; por padrão, usar retenção, arquivamento e descarte controlado.
5. Logs de acesso e download são obrigatórios para documentos sensíveis.

## Entidades Principais

- `documents`
- `document_versions`
- `document_links`
- `document_categories`
- `document_policies`
- `retention_rules`
- `document_access_logs`
- `document_signatures`

## Fluxo Principal

```text
[Upload / geração do documento]
        -> [Classificação e vínculo]
        -> [Permissões e retenção]
        -> [Uso operacional]
        -> [Nova versão / arquivamento]
        -> [Descarte controlado quando permitido]
```

## Fases de Implementação

| Fase | O que entra |
|:---:|:---|
| Fase 1 | Repositório central, vínculo por módulo e permissões básicas |
| Fase 2 | Versionamento, retenção e trilha de acesso |
| Fase 3 | Assinatura, classificação avançada e políticas por tipo documental |
| Fase 4 | OCR, busca avançada e automação de indexação |

## Dependências Críticas

- Segurança e LGPD.
- Admin Central.
- Fiscal, RH, Compras, Financeiro e Qualidade.
- Observabilidade para auditoria de acesso.

---
*Em ERP maduro, documento é dado operacional com contexto, retenção e controle, não só arquivo solto.*
