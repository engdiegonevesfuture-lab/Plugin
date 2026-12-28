# Compras e suprimentos (modelo de referência)

Objetivo: planejar, negociar e executar compras com controle, previsibilidade e eficiência.

## Fluxo do POP Compras
1. Fornecedor cadastrado? Se não, cadastrar. Produto cadastrado? Se não, solicitar ao Cadastro.
2. **Relacionamento produto × fornecedor** (quais produtos cada fornecedor atende).
3. **Mix de produtos** — parametrizar o pedido por comprador ou representante para agilizar.
4. **Análise de trocas pendentes e bonificações** — ao identificar o fornecedor no pedido, verificar trocas, devoluções e pendências financeiras; bonificação pode ser em desconto, produto ou verba.
5. **Sugestão de compras** — cálculo pelo sistema com base em giro, estoque mínimo/máximo e estoque em trânsito.
6. **Cotação de preços** — no mínimo 3 fornecedores, registrando o comparativo de preço e condições.
7. **Pedido de compra**.
8. **Autorização de recepção** — avisar o sistema que a mercadoria está autorizada a ser recebida.
9. **Conferência cega e conferência de recepção** (pedido × nota × físico) — ver estoque.md.
10. **Gravação da nota de entrada** — erro de tributação volta para o Fiscal antes de gravar.
11. **Precificação** — formação de preço (impostos, custos, margem), simulações, ofertas e etiquetas.

## Matriz informa × lança
| Etapa | Passa a informação | Lança |
|---|---|---|
| Cadastro de fornecedores | Comercial | Compras |
| Cadastro de produtos | Compras | Cadastro |
| Relacionamento produto × fornecedor, mix, trocas e bonificação | Compras | Compras |
| Sugestão de compras, cotação | Comercial | Compras |
| Pedido de compras | Compras | Compras |
| Autorização e recepção | Compras | Estoque |
| Conferência de recepção, gravação da nota | Estoque | Estoque |
| Precificação | Comercial | Comercial |

## Plano de ação típico (prioridade)
| Prioridade | Ação | Boa prática |
|---|---|---|
| Alta | Política de compras (fluxo, alçadas, prazos) | Formalizar e treinar a equipe |
| Alta | Cotação com no mínimo 3 fornecedores | Registrar comparativo |
| Alta | Pedido automático por estoque mínimo integrado ao estoque | Alertas para evitar ruptura e excesso |
| Média | Classificar fornecedores (qualidade, prazo, confiabilidade) | Avaliação periódica |
| Média | KPIs de compras: custo médio, prazo, variação de preço | Revisão mensal com plano de ação |
| Baixa | Cronograma de compras por linha e sazonalidade | Usar histórico de vendas |
