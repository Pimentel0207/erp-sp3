# Aprovação de Pagamentos (Workflow Financeiro)

Nem todo pagamento pode sair sem autorização. Este documento define o fluxo de aprovação para Contas a Pagar.

## 1. Por que é necessário?

Sem aprovação:
- Um funcionário pode cadastrar um CP falso e pagá-lo diretamente.
- Pagamentos grandes podem sair sem o conhecimento da diretoria.
- Não há rastro de quem autorizou a saída de dinheiro.

## 2. Níveis de Aprovação

O sistema trabalha com **faixas de valores** configuráveis por empresa:

| Faixa de Valor | Quem aprova | Exemplo |
|:---|:---|:---|
| Até R$500 | Ninguém (auto-aprovação) | Material de escritório |
| R$500 a R$5.000 | Gestor do departamento | Manutenção, serviços |
| R$5.000 a R$20.000 | Diretor financeiro | Equipamentos, contratos |
| Acima de R$20.000 | Diretoria + Matriz | Investimentos, reformas |

> **Multi-empresa:** A Matriz pode definir que qualquer CP de filial acima de R$10.000 precisa de aprovação centralizada.

## 3. Fluxo de Aprovação

```
[CP Criado] → [Aguardando Aprovação] → [Aprovado] → [Agendado para pagamento]
                                      ↘ [Rejeitado] → [Devolvido ao solicitante com motivo]
```

### Status detalhados:
- **Rascunho:** O CP ainda está sendo preenchido.
- **Aguardando Aprovação:** Enviado, esperando a ação do aprovador.
- **Aprovado:** Pode ser pago.
- **Rejeitado:** O aprovador recusa. O solicitante pode editar e reenviar.
- **Pago:** O pagamento foi efetivado.

## 4. Notificações
- **Solicitante:** Notificado quando o CP é aprovado ou rejeitado.
- **Aprovador:** Notificado quando um CP novo está aguardando sua aprovação (com prazo para agir).
- **Escalação:** Se o aprovador não agir em X dias, o CP sobe para o próximo nível.

## 5. Segregação de Funções (Segurança)
Regra crítica: **quem cadastra o CP não pode ser a mesma pessoa que aprova o pagamento.**
- Evita fraudes internas.
- No sistema: o campo `created_by` não pode ser igual ao campo `approved_by`.

## 6. Campos Adicionais na Tabela CP

Estes campos são adicionados ao modelo de `financial_entries`:
- `approval_status` (pending | approved | rejected)
- `approved_by` (FK para usuário)
- `approved_at` (timestamp)
- `rejection_reason` (texto, se rejeitado)
- `approval_level_required` (calculado pelo valor do CP)

## 7. Fase de Implementação
- **MVP:** Sem aprovação (todo CP é auto-aprovado).
- **Fase 2:** Aprovação simples em 1 nível.
- **Fase 3:** Aprovação multinível + escalação + segregação de funções.

---
*Aprovação de pagamentos é o que separa um controle financeiro amador de um profissional.*
