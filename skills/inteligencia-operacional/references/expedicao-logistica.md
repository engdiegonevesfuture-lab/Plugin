# Comercial, expedição e entrega (modelo de referência)

Objetivo: entregar a mercadoria correta, segura e no prazo, com conformidade fiscal.

## Comercial (POP Comercial)
- Vendedor consulta estoque, cadastra/atualiza o cliente (CPF/CNPJ, endereço, telefones) e lança o pedido de venda ou orçamento.
- Status do pedido: em processamento → separado → em trânsito → entregue.
- Regra: o comercial consulta o status do pedido no sistema antes de acionar a logística; não prometer horário de entrega ao cliente.
- Papéis: gerente geral de vendas (resultado), gerente de loja (treina e integra vendedores), vendedor (cadastro e pedido), assistente de expedição (status, separação e despacho), supervisor de logística (conformidade da entrega).

## Fluxo de expedição
1. **Identificar pedidos** do dia seguinte (filtro: data de entrega = amanhã, status "a entregar"). Pedidos de marketplace já chegam efetivados.
2. **Romaneio / pré-carga** — agrupar por data, região, canal ou veículo. Nomear a pré-carga de forma padronizada (ex.: identificação do carrinho/veículo + canal). Referência de tamanho: ~90 itens por pré-carga no e-commerce.
3. **Separação** — pelo coletor (separação guiada) ou pela folha impressa; carrinho identificado com número e canal.
4. **Falta de produto?** → **desmembrar** o pedido da pré-carga, tratar com o cliente (substituição ou devolução do item faltante) e faturar o restante da carga.
5. **Conferência de carregamento** (quando a separação foi por papel; separação por coletor dispensa).
6. **Fechamento da carga e faturamento** — informar transportador, motorista e placa; notas emitidas; status muda para "em trânsito".
7. **Conferência da pré-separação** (e-commerce) — bipar o código do pedido na DANFE simplificada e bipar os produtos até as quantidades baterem.
8. **Etiqueta de envio, embalagem** — produtos + DANFE + etiqueta na caixa; caixa na área de coleta.
9. **Entrega** — motorista apresenta a nota e colhe assinatura no canhoto; canhoto grampeado no romaneio volta ao CD.
10. **Baixa da entrega no mesmo dia** — relacionar motorista/veículo e confirmar entrega no sistema (libera estoque, encerra a rota e dispara financeiro/pós-venda).

## Desmembramento e cancelamento
- Retirar o pedido da pré-carga → volta para "entrega depósito" → incluir em outra pré-carga ou cancelar a entrega (com motivo) → nota de devolução.
- Pagamento pré-fixado no caixa gera crédito ao cliente; efetivação pela logística não gera.

## Matriz informa × lança
| Etapa | Passa a informação | Lança |
|---|---|---|
| Montar pré-carga | Logística | Logística |
| Separação | Separadores | Logística |
| Conferência e faturamento | Logística / Conferente | Logística / Conferente |
| Item faltante na pré-carga | Separador | Logística |
| Crédito ao cliente | Logística / Financeiro | Logística / Financeiro |
| Envio para entrega | Expedição | Logística |

## Indicadores
- Pedidos entregues no prazo e completos (OTIF) ≥ 95%
- Pedidos desmembrados por falta (% da carga)
- Erros de separação por 1.000 itens
- Canhotos baixados no mesmo dia: 100%
