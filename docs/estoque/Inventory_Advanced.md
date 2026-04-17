# Fluidez do Estoque: Funcionalidades Avançadas

Este documento complementa o modelo base e as dicas iniciais, focando em funcionalidades que tornam o estoque mais fluido, confiável e inteligente.

## 1. Alertas de Estoque Mínimo (Ponto de Reposição)
Sem isso, o operador só descobre que acabou o produto quando o cliente pede.

- **Estoque Mínimo:** Quantidade mínima aceitável antes de disparar um alerta.
- **Estoque de Segurança:** Margem extra para cobrir atrasos de fornecedor.
- **Ponto de Pedido:** Quando o saldo atinge esse valor, o sistema sugere automaticamente uma ordem de compra.

```
Exemplo:
Produto: Parafuso 6mm
Estoque Mínimo: 100 un
Estoque de Segurança: 50 un
Ponto de Pedido: 150 un (mínimo + segurança)

→ Quando chegar em 150, o sistema gera um alerta: "Hora de comprar!"
```

## 2. Fluxo de Aprovação para Transferências
Transferir estoque entre filiais sem controle é perigoso. Propomos um fluxo em etapas:

```
[Solicitação] → [Aprovação Origem] → [Em Trânsito] → [Recebimento Destino] → [Concluída]
```

| Status | Quem age | O que acontece |
|:---|:---|:---|
| Solicitação | Filial Destino | Pede X unidades do Produto Y |
| Aprovação | Filial Origem | Confirma que tem estoque e autoriza |
| Em Trânsito | Sistema | Saldo sai da origem mas ainda não entra no destino |
| Recebimento | Filial Destino | Confirma que recebeu fisicamente |
| Concluída | Sistema | Saldo entra no destino. Log registrado. |

> **Por que isso importa?** Sem o status "Em Trânsito", o produto some de um lugar e não aparece no outro durante o transporte. Isso bagunça os relatórios.

## 3. Inventário Físico (Contagem Periódica)
Estoque no sistema nunca bate 100% com o real. É preciso contagem periódica.

- **Contagem Cega:** O operador conta sem ver o saldo do sistema (evita vício).
- **Divergência:** O sistema compara o contado vs. esperado e gera um relatório de diferenças.
- **Ajuste:** Após aprovação de um gestor, o sistema ajusta o saldo e registra o motivo (perda, furto, erro de contagem, avaria).

## 4. Lotes e Validade (Opcional, mas poderoso)
Se algum produto tiver validade ou rastreabilidade:

- **Lote:** Agrupa unidades que entraram juntas (mesma compra, mesma data).
- **Validade:** Alerta quando um lote está próximo do vencimento.
- **PEPS (FIFO):** O sistema sugere vender primeiro o que entrou primeiro.

> *Dica: Comece sem lotes para simplificar. Adicione depois se o negócio exigir.*

## 5. Categorização e Localização Inteligente
Facilita busca e organização dos produtos dentro dos depósitos.

- **Categorias/Subcategorias:** Ex: Ferramentas > Parafusos > Parafuso 6mm.
- **Endereçamento Físico:** Corredor, Prateleira, Nível (Ex: `C3-P2-N1`). Isso acelera a separação de pedidos.

```
Depósito Geral:
├── Corredor 1 (Ferramentas)
│   ├── Prateleira 1, Nível 1: Martelos
│   ├── Prateleira 1, Nível 2: Chaves de Fenda
│   └── Prateleira 2, Nível 1: Parafusos
├── Corredor 2 (Elétrica)
│   └── ...
```

## 6. Código de Barras / QR Code
Agiliza entradas, saídas e contagens.

- **Entrada:** Lê o código → identifica o produto → registra quantidade.
- **Saída (Venda/Transferência):** Lê o código → baixa do estoque automaticamente.
- **Contagem:** Lê o código → digita a quantidade encontrada → sistema compara.

> *Dica: Para o MVP, basta ter o campo `barcode` no cadastro do produto. A leitura física pode ser implementada depois com um leitor USB ou câmera de celular.*

## 7. Dashboard de Estoque em Tempo Real
Para o gestor ter visão rápida:

- **Produtos Críticos:** Abaixo do estoque mínimo (em vermelho).
- **Transferências Pendentes:** Aguardando aprovação.
- **Últimas Movimentações:** As 10 últimas entradas/saídas.
- **Valor do Estoque:** Quanto vale tudo que está parado no depósito (custo médio × quantidade).
- **Giro de Estoque:** Quais produtos vendem mais e quais estão parados há muito tempo.

## 8. Devolução de Mercadoria (Logística Reversa)
O sistema deve prever o retorno de itens ao estoque em caso de devoluções.
- **Fluxo de Entrada por Devolução:** O item volta ao depósito (geralmente um depósito de "Trocas" ou "Avarias" para inspeção).
- **Vínculo com a Venda:** Idealmente, a devolução deve estar amarrada ao pedido original para manter a consistência financeira.

## 9. Variantes de Produto (Grade)
Para itens que possuem variações como Cor, Tamanho ou Material.
- **SKU Pai e Filho:** O "Produto: Camiseta" tem variações "P, M, G". Cada variação tem seu próprio saldo de estoque independente.
- **Visibilidade:** Na listagem geral, o gestor vê o saldo total; no detalhe, ele vê o saldo de cada variante.

## 10. Resumo: O que implementar e quando

| Funcionalidade | Complexidade | Quando implementar |
|:---|:---:|:---|
| Estoque Mínimo / Alertas | Baixa | Já no MVP |
| Fluxo de Transferência com Status | Média | MVP ou Fase 2 |
| Inventário Físico (Contagem) | Média | Fase 2 |
| Categorização de Produtos | Baixa | Já no MVP |
| Campo de Código de Barras | Baixa | Já no MVP |
| Devolução de Mercadoria | Média | Fase 2 |
| Variantes de Produto (Grade) | Alta | Fase 2/3 |
| Leitura de Código de Barras | Alta | Fase 3+ |
| Lote e Validade | Alta | Fase 3+ (se necessário) |
| Endereçamento Físico | Média | Fase 2 |
| Dashboard de Estoque | Média | Fase 2 |

---
*Próximo passo: Definir quais dessas funcionalidades você quer priorizar para o MVP.*
