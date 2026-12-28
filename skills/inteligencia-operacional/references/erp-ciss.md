# Quando o cliente usa ERP CISS (CISSPoder / CISSControl)

Leia só se o usuário disser que usa CISS. Para outros ERPs, use os mesmos processos e adapte os caminhos de menu.

## Componentes
- **CISSPoder:** ERP (cadastros, compras, vendas, logística de entrega, controladoria, relatórios).
- **CISSControl:** app mobile/coletor para conferência cega, separação, transferências e inventário (balanço).
- **Uni-CISS / E-learning CISS:** plataforma de cursos oficiais com trilhas por área (ex.: "Trilha Cadastros CISSPoder"). Acesso pelo portal de suporte da CISS ("Esqueceu sua senha" no primeiro acesso, depois "E-learning CISS"). Indique os cursos oficiais nos POPs em vez de reescrever telas.

## Caminhos de menu mais usados
| Tarefa | Caminho |
|---|---|
| Logística de entregas (pedidos a entregar, pré-carga, fechamento, baixa) | Vendas > Logística de Entrega de Mercadorias (abas: Entrega Depósito, Conferência de Carregamento, Fechamento de Carga, Manutenção de Carga) |
| Conferência da pré-separação | Vendas > Separação de Mercadoria |
| Estoque e movimentação | Controladoria > Estoque de Produtos |
| Estoque mínimo / reposição | Cadastro > Produtos > aba Logística > Reposição de Estoque |
| Transferências pendentes | Compras > Entrada de Transferência Entre Empresas (situação "Não importados") |
| Notas de compra pendentes | Compras > Manifesto de Destinatário – Radar XML (status nota "Não lançados") |
| Venda com desconto de avaria | Vendas > Televendas, NFs de Saída, Orçamentos e Pré-Venda |
| Relatórios | Relatórios > Consulta pelo Número do Relatório (busca com %palavra%, ex.: %vendas%semana%) ou Relatórios > Relatórios Criados por setor |

## Dicas de implantação
- Use "Múltipla seleção" para exportar vários pedidos para a mesma pré-carga.
- Separação pelo CISSControl dispensa a conferência de carregamento.
- Balanço de inventário: "Acumula saldos" desmarcado substitui o saldo; marcado soma ao saldo de encerramento.
- Relatório de perdas e outros indicadores ficam na consulta de relatórios por número.
