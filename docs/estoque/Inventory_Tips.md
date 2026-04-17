# Dicas e Boas Práticas: Gestão de Estoque ERP

Para que o sistema de estoque seja robusto e profissional, aqui estão algumas dicas fundamentais baseadas em sistemas de alto nível:

## 1. Cadastro Único (Global SKU) - A Dica de Ouro
**Recomendação:** Tenha um cadastro global de produtos.
- **Por que?** Se a Matriz transfere o "Produto A" para a Filial, a Filial deve receber o "Produto A" automaticamente. Se cada empresa tiver sua lista, você terá problemas de "duplicidade" e "incompatibilidade" de nomes (ex: um chama de "Prego 10mm" e outro de "Prego Aço 10mm").
- **Dica:** O cadastro do produto (nome, código de barras, peso) é global, mas o **preço de venda** e a **quantidade** podem ser específicos de cada filial.

## 2. Nunca use apenas um campo "Quantidade" (Audit Log)
**Recomendação:** Nunca faça apenas `quantidade = quantidade + 1`.
- **Por que?** Se um dia o estoque não bater, você não saberá o porquê.
- **Dica:** Use uma tabela de **Movimentações (Stock Transactions)**. Para cada alteração, registre:
    - Quem fez?
    - Quando?
    - De onde saiu? (Depósito Origem)
    - Para onde foi? (Depósito Destino)
    - Motivo? (Venda, Compra, Transferência, Ajuste).
- O saldo final é a soma de todas as movimentações.

## 3. Estados de Estoque (Físico vs Disponível)
**Recomendação:** Separe o que está na prateleira do que pode ser vendido.
- **Estoque Físico:** O que realmente existe no galpão.
- **Estoque Reservado:** Itens vendidos mas que ainda não saíram do prédio.
- **Estoque Disponível:** (Físico - Reservado). Isso evita vender o mesmo item para dois clientes.

## 4. Unidades de Medida (UOM)
**Recomendação:** Preveja conversões.
- **Dica:** Você pode comprar em "Caixa com 12" e vender em "Unidade". O sistema deve saber que 1 Caixa = 12 Unidades para não bagunçar o inventário.

## 5. Custo Médio vs PEPS (FIFO)
**Recomendação:** Comece com o **Custo Médio**.
- **Por que?** É o mais simples para começar. Sempre que entra uma compra nova com um preço diferente, o sistema recalcula o valor médio do estoque para fins de cálculo de lucro.

---
*Sugestão:* Se você quer começar simples, foque no **Cadastro Único** e no **Audit Log (Movimentações)**. Isso vai te poupar meses de retrabalho no futuro.*
