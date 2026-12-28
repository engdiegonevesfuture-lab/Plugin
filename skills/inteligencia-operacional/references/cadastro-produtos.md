# Cadastro de produtos (modelo de referência)

Cadastro errado é a causa raiz mais comum de estoque divergente, erro fiscal e preço errado. Sempre investigue o cadastro quando a dor for estoque, nota fiscal ou margem.

## Fluxo (raias: Cadastro Básico | Compras e Comercial | Fiscal)
1. Cadastro obtém dados cadastrais e a ficha técnica do fornecedor.
2. Existe estrutura mercadológica (seção / grupo / subgrupo)? Se não, cadastrar antes.
3. Cadastro lança as informações básicas do produto.
4. Fiscal obtém os dados fiscais e cadastra a tributação.
5. Compras analisa o custo e define margem líquida e bruta.
6. Compras cadastra a tabela de preços.
7. Compras relaciona o produto aos fornecedores.

## Matriz de responsabilidade (informa × lança)
| Campo | Passa a informação | Lança no sistema |
|---|---|---|
| Descrição comercial | Comercial | Cadastro |
| Descrição técnica | Compras | Cadastro |
| Embalagem de entrada e saída | Compras | Cadastro |
| Código de barras principal e alternativos | Compras | Cadastro |
| Multiplicador de venda (embalagens) | Compras | Cadastro |
| Fabricante / marca | Compras | Cadastro |
| Estrutura mercadológica | Comercial / Cadastro | Cadastro |
| Controle de lote e validade | Compras | Cadastro |
| Medidas do produto | Compras | Cadastro |
| NCM, CEST, tributação no estado, entrada e saída, ICMS/IPI | Fiscal | Fiscal |
| Relacionamento com fornecedores / fornecedor principal | Compras | Compras |
| Imagens e descrição SEO (e-commerce) | Comercial / Marketing | Marketing |
| Logística: gôndola, endereçamento, abastecimento | Operações de estoque | Operações de estoque |
| Custo fixo e gerencial, margem líquida e bruta, tabelas de preço | Comercial | Comercial |

## Ficha técnica que o fornecedor deve enviar (Anexo I)
| Campo | Obrigatório | Complementar |
|---|---|---|
| Descrição comercial e técnica | X | |
| Embalagem e EAN de entrada e saída | X | |
| Códigos de barras principal e alternativos | X | |
| Embalagens de venda e fator de venda | X | |
| Fabricante / marca | X | |
| Estrutura mercadológica | | X |
| Controle de lote e validade | X | |
| Medidas | X | |
| NCM, CEST, tributação no estado, entrada e saída, ICMS/IPI | X | |
| Imagens, descrição SEO | | X |
| Cadastro de gôndola | | X |
| Custo líquido e custo com impostos | X | |
| Sugestão de preço de venda | | X |

Regra: produto novo só entra em pedido de compra depois do cadastro completo e validado pelo fiscal.
