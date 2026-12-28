# Estoque, recebimento e armazenagem (modelo de referência)

Objetivo: manter acuracidade, organização e rastreabilidade do estoque.

## 1. Recebimento
- Compras autoriza a recepção → Estoque faz a **conferência cega** (conta sem ver a nota; pode ser pelo coletor) → **conferência de recepção**: pedido × nota × quantidade contada.
- Divergência (quantidade, produto, avaria): registrar com foto, separar e tratar com compras/fornecedor antes de gravar a nota.
- Erro de tributação: Fiscal corrige antes da entrada.
- Boa prática: entrada da NF-e pelo XML (manifesto do destinatário), agendamento de entregas para evitar picos, 2 responsáveis por turno.
- Checklist do recebimento: quantidade, qualidade, validade, lote, embalagem.

## 2. Controle e monitoramento
- Movimentação em tempo real no ERP; ajuste de estoque só com procedimento e aprovação (IT de ajuste).
- **Indicadores:**
  - Cobertura (dias de estoque para atender a demanda)
  - Giro (vezes que o estoque renova no período)
  - Índice de perdas (danificados, vencidos, extraviados)
  - Acuracidade (meta ≥ 98%)
- **Ponto de reposição:** definir estoque mínimo e máximo por produto e empresa; alertas quando atingir o mínimo.

## 3. Abastecimento e transferências internas
- Reposição de loja/gôndola baseada no estoque mínimo configurado.
- Transferências pelo coletor (rápido) ou manual no ERP; documento de transferência conferido e assinado por quem recebe.

## 4. Avarias, perdas e devoluções
- **Avaria** (quebrado, amassado, vencido): separar e registrar; decidir entre reparar, vender com desconto (alinhado com comercial), devolver ao fornecedor (nota de devolução de compra) ou lançar perda.
- **Perda** (vencimento, dano, furto, consumo interno): nota de perda.
- **Devolução de cliente:** pedido não entregue (ainda no depósito) → cancelar entrega/devolver; pedido já entregue → nota de entrada de devolução e reintegrar ao estoque após análise.

## 5. Inventário
| Tipo | Quando | Como |
|---|---|---|
| Geral | 1 a 2 vezes por ano | Parar operações, data única, equipe toda |
| Rotativo | Ao longo do ano | Cronograma por setor/grupo, sem parar tudo |
| Cíclico | Semanal / diário | Contagens rápidas dos itens críticos (curva A) |

**Antes de contar (suspensão de movimentações):**
- Comunicar vendas, logística e clientes sobre o período.
- Zerar pendências: transferências entre empresas não importadas e notas de compra não lançadas (manifesto/XML).
- Bloquear vendas, transferências e recebimento durante a contagem.
- Durante o inventário é proibido autorizar recepção de mercadorias.

**Contagem → exportação do coletor → importação no ERP → análise das divergências → encerramento (lançamento de balanço).**
- Balanço substituindo o saldo (não acumula): redefine o saldo pelo contado.
- Balanço acumulando: soma ao saldo existente (uso em contagens parciais).

## Matriz informa × lança
| Etapa | Passa a informação | Lança |
|---|---|---|
| Recepção e conferência cega | Estoque | Compras |
| Monitoramento, ajuste e indicadores | Compras | Compras |
| Reposição | Repositores | Abastecimento |
| Transferências | Abastecimento | Abastecimento |
| Avarias | Estoque | SAC |
| Devoluções | SAC | SAC |

## Plano de ação típico
| Prioridade | Ação | Boa prática |
|---|---|---|
| Alta | Endereçamento fixo ou dinâmico | Agilidade e localização |
| Alta | Saldo atualizado automaticamente após recebimento | Evita ruptura e erro de picking |
| Alta | Layout por categoria, peso e volume; sinalização de endereços (etiqueta/QR/código de barras) | Fluxo e menos avaria |
| Média | Contagem cíclica semanal + inventário geral trimestral | Acuracidade acima de 98% |
| Média | Coletores para movimentações | Sistema em tempo real |
| Média | 5S diário | Padrão de organização |
| Baixa | Curva ABC no layout; ergonomia | Produtividade e segurança |
