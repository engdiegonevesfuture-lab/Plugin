# Padrão documental Inteligência Operacional (POP e IT)

Use este padrão sempre que o usuário pedir um procedimento, POP, IT, manual ou "como documentar" um processo.

## Tipos de documento
- **POP (Procedimento Operacional Padrão):** visão do setor inteiro (ex.: POP Compras, POP Estoque, POP Expedição, POP Comercial). Descreve objetivo do setor, fluxograma macro, etapas e responsabilidades, e aponta para as ITs de cada etapa.
- **IT (Instrução de Trabalho):** passo a passo de UMA tarefa no sistema (ex.: IT Cadastro de Produtos, IT Romaneio e Faturamento, IT Conferência da Pré-Separação, IT Baixa de Entregas, IT Relatórios).
- **Ficha técnica / Anexo:** formulários de apoio (ex.: ficha de dados obrigatórios do fornecedor para cadastro de produto).
- **Manual Interno de Procedimentos (MIP):** consolidação de todos os POPs e ITs da empresa.

## Numeração sugerida
- POP 00, POP 01, POP 02… por setor.
- IT NN-RR, onde NN = número da instrução e RR = revisão do grupo (ex.: IT 01-01 Cadastro, IT 05-01 Planejamento e Logística).
- Toda revisão aumenta o campo "Rev." (00, 01, 02…).

## Cabeçalho (todo documento)
| Campo | Conteúdo |
|---|---|
| Título | INSTRUÇÃO DE TRABALHO / PROCEDIMENTO OPERACIONAL PADRÃO + código + nome |
| Rev. | 00, 01… |
| Elaboração | Consultoria responsável |
| Aprovação | Nome e cargo do gestor do cliente que aprovou |
| Data | Data da aprovação |

## Estrutura obrigatória do corpo
1. **Objetivo** — uma ou duas frases: o que o procedimento padroniza e qual resultado garante (acuracidade, prazo, conformidade fiscal, rastreabilidade).
2. **Fluxograma do processo operacional** — desenho BPMN com raias por área (ex.: Cadastro Básico | Compras e Comercial | Fiscal). Ferramenta usada: Bizagi Modeler (ou similar).
3. **Procedimento / Manual sistêmico** — passo a passo com o caminho de menus do sistema (Módulo → Tela → Aba), filtros a preencher, botões, e blocos "IMPORTANTE:" para regras críticas. Quando o fornecedor do ERP tem curso oficial, apontar o link do curso em vez de repetir tudo.
4. **Campos principais por responsabilidade** — tabela com três colunas:
   | Descrição da etapa/campo | Responsável por PASSAR a informação | Responsável por LANÇAR no sistema |
   Essa tabela é a assinatura do método: separa quem informa de quem executa e elimina o "não é comigo".
5. **Conclusão** — por que seguir o procedimento (controle, redução de erros, conformidade) e que deve ser revisado periodicamente.
6. **Controle de revisões** — Data | Descrição | Revisão | Elaboração | Aprovação.

## Boas práticas de escrita
- Verbo no imperativo ("Acesse", "Selecione", "Confira").
- Um passo por linha; prints da tela entre os passos quando possível.
- Destaque regras com "IMPORTANTE:" (ex.: "Durante o inventário é proibido autorizar recepção de mercadorias").
- Defina termos no início quando o público é operacional (ex.: Pedido de Venda, Status do Pedido, Pré-carga, Romaneio).
- Feche cada POP apontando as ITs relacionadas.

## Checklist de qualidade antes de aprovar
- [ ] Objetivo claro e mensurável
- [ ] Fluxograma com raias e decisões (losangos) para as exceções
- [ ] Caminho de menus completo e testado no sistema do cliente
- [ ] Tabela informa × lança preenchida (sem linhas vazias)
- [ ] Exceções tratadas (falta de produto, divergência, devolução)
- [ ] Aprovado pelo gestor da área e datado
