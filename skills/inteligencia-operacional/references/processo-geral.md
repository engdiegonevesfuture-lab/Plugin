# Processo geral de uma distribuidora / varejo com CD (modelo de referência)

Macrofluxo usado como ponto de partida do diagnóstico. Raias: **Administrativo** e **Operação** (ou **CD** e **Lojas**).

```
Compras → Recebimento → Armazenagem [Estoque CD] → Reposição de gôndola
                                   ↓
                          Transferências para lojas → Recebimento lojas → Armazenagem [Estoque loja]
Vendas (lojas / televendas / e-commerce) → Expedição → Entrega ou cliente retira?
        ├─ Entrega → Baixa da entrega (canhoto) → Contas a receber
        └─ Cliente retira na loja → Financeiro confirma pagamento → Contas a receber
Compras/Recebimento → Contas a pagar
```

## Subprocessos e documentos que normalmente saem dele
| Macroetapa | Subprocessos | Documentos |
|---|---|---|
| Cadastro | Cadastro básico, tributação, preço, relacionamento com fornecedor, estrutura mercadológica | IT Cadastro de Produtos + Ficha técnica do fornecedor |
| Compras | Sugestão de compra, cotação, pedido, autorização de recepção, precificação | POP Compras |
| Recebimento e estoque | Conferência cega, gravação da nota, armazenagem, abastecimento, transferências, avarias, inventário | POP Estoque + ITs de ajuste, transferência, perdas |
| Comercial | Cadastro de cliente, pedido de venda/orçamento, consulta de status | POP Comercial |
| Expedição | Romaneio/pré-carga, separação, desmembramento, faturamento, conferência, embalagem, entrega, baixa | POP Expedição + ITs |
| Retira na loja | Ficha de atendimento, separação, bipagem da nota e produtos, embalagem, carimbo de retirado | IT Retira |
| Gestão | Relatórios e indicadores | IT Relatórios |

## Fluxos detalhados de referência (BPMN resumido)
**Armazenagem (Estoque):** Armazenar produto na prateleira → Conferir estoque no sistema → Verificar estoque das lojas → Precisa transferir? → Verificar quantidade por loja → Verificar local do produto no sistema → Criar transferência → Separar mercadoria → Efetuar transferência no sistema → Colocar no local de transferência.

**Transferência CD → Loja:** Loja solicita → Expedição imprime transferência → Operador separa e carrega → Efetua transferência no sistema → Imprime documento → Portaria confere carregamento → Motorista entrega → Repositor da loja confere e assina.

**Retira de mercadorias:** Cliente pega a ficha de atendimento → Estoque pega a nota de retira → Separa → Bipa nota → Bipa produtos → Embala → Carimba a nota como retirada → Libera cliente.

**Separação de expedições:** Puxar no sistema as entregas do dia seguinte → Imprimir folhas de separação → Separar → Bipar produtos (conferência) → Embalar → Grampear nota na embalagem → Efetuar separação no sistema → Colocar na área de expedição.
