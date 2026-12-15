---
title: Sobre simulações
description: Saiba mais sobre simulações de portfólio.
feature: Search Optimization, Search Portfolios, Search Simulations
exl-id: 2fbefee2-f8f7-4b3d-a039-e1ca0236c61a
TQID: 'https://experienceleague.adobe.com/9B4gKrZnnUmgj0LzxwM2CIkJsIO9Pe9R8RDR4mAmIwo'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: 1d0fea65-a874-543d-94c9-b4dbf9e0360a
    internal-label: Search Simulations
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '1245'
ht-degree: 0%
---
# Sobre simulações

*recurso do Beta*

Os relatórios de simulação mostram o valor do custo marginal estimado para objetivo, o custo, o número de cliques e o valor do objetivo que você pode esperar de um portfólio em vários níveis de gastos (custo) e os orçamentos diários correspondentes ou outras metas. Opcionalmente, você pode [personalizar a exibição](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) para ver métricas de tráfego adicionais, configurações de simulação e apenas um tipo de simulação específico ([!UICONTROL Weekly] ou [!UICONTROL Custom]).

<!--
 Not available as of 6/21/25:
When the portfolio has a daily budget, you can optionally change the portfolio's spend target to any of the spend targets listed in the simulation.
-->

## Tipos de simulações

* Simulações semanais automatizadas

* Simulações personalizadas geradas pelo usuário

### Simulações semanais automatizadas

Search, Social e Commerce executam automaticamente relatórios de simulação toda semana usando as configurações atuais do portfólio. As simulações semanais automatizadas estão disponíveis apenas para períodos em que o portfólio está [otimizado ou ativo](/help/search-social-commerce/manage/portfolios/portfolio-about.md).

Você pode [baixar simulações semanais de até 100 portfólios para uma data de execução selecionada no [!UICONTROL Portfolios] modo de exibição](/help/search-social-commerce/manage/portfolios/portfolio-create-simulation.md#download-simulations) ou [baixar simulações individuais no [!UICONTROL Simulations] modo de exibição](simulation-download.md).

#### Simulações semanais baixadas

É possível baixar simulações semanais como pastas de trabalho individuais ou combiná-las em uma pasta de trabalho. O relatório de cada simulação inclui a meta de cada um dos 20 níveis de etapa e o custo projetado, os cliques, a receita ponderada (valor do objetivo) e as métricas de conversão no objetivo, com base na meta correspondente. A simulação calcula as primeiras 20 linhas de dados sem restrições e as linhas de dados restantes com restrições.

#### Detalhes da simulação semanal na tela

Os detalhes da simulação na tela mostram insights visuais e tabulares em nível de portfólio. Para dados por campanha, grupos de anúncios, unidades de oferta ou dispositivo, [baixe a simulação](simulation-download.md).

##### Exibição em gráfico

A exibição em gráfico mostra o valor do objetivo esperado ou outra métrica especificada ([!UICONTROL Y-Axis Metric]<!-- I see Objective Value, Cost, Clicks, the metrics in the portfolio's objective, and then a couple of other conversion metrics. Where do the other conversion metrics come from? -->) para a meta de gastos para cada um dos 20 níveis de gastos. O gráfico identifica o ponto intermediário de destino e, como opção, é possível alterar o ponto intermediário de destino para ver os dados previstos usando esse valor. Mantenha o cursor sobre qualquer ponto do gráfico para ver os dados desse ponto.

É possível exibir dados com restrições, sem restrições ou ambos. Quando você exibe dados com restrições, a exibição identifica essas restrições acima do gráfico.

##### Visualização em tabela

A exibição de tabela mostra a meta de gasto para cada um dos 20 níveis de gasto. Também inclui o custo estimado correspondente, o custo marginal para o valor do objetivo, cliques, valor do objetivo e métricas de conversão no objetivo do portfólio para cada nível de gastos. A tabela identifica o ponto intermediário de destino e, como opção, você pode alterar o ponto intermediário de destino para ver os dados previstos usando esse valor.

É possível exibir dados com restrições, sem restrições ou ambos. Quando você exibe dados com restrições, a exibição identifica essas restrições acima do gráfico.

##### Configurações de simulação

A exibição mostra as configurações de simulação somente leitura abaixo do gráfico ou tabela.

##### Configurações do Portfolio

Para ver as configurações somente leitura do portfólio aplicável, clique em **[!UICONTROL Portfolio Settings]** no canto superior direito.

### Simulações personalizadas geradas pelo usuário

Você pode criar um relatório de simulação personalizado para um único portfólio [otimizado ou ativo](/help/search-social-commerce/manage/portfolios/portfolio-about.md) usando as configurações atuais do portfólio ou usando configurações personalizadas do portfólio, com ou sem restrições de nível de unidade de oferta aplicadas, para ver os resultados que essas configurações produziriam sem realmente alterá-los. Por exemplo, você pode criar uma simulação personalizada para ver o efeito de usar uma estratégia de gastos ou orçamento de aprendizado diferente sem considerar as restrições ativas em unidades de oferta no portfólio. Você pode visualizar o desempenho estimado nos níveis de portfólio, campanha, unidade de oferta e dispositivo.

#### Simulações personalizadas baixadas

É possível baixar simulações personalizadas como pastas de trabalho individuais ou combiná-las em uma pasta de trabalho. O relatório de cada simulação inclui uma planilha para cada nível de entidade especificado (portfólios, campanhas, grupos de anúncios, unidades de oferta) quando os dados estiverem disponíveis para esse nível. Quando você especifica dados de nível de dispositivo, cada planilha inclui uma coluna [!UICONTROL Device]. Cada planilha inclui uma linha para cada entidade aplicável e, quando você solicitar dados no nível do dispositivo, um tipo de dispositivo para cada uma das 20 etapas (por exemplo, uma linha por campanha). Os dados em cada linha incluem o custo marginal projetado para a receita, o custo, os cliques, a receita ponderada (valor do objetivo), o tipo de dispositivo e as métricas de conversão no objetivo, com base no destino correspondente. A planilha de nível de portfólio também inclui o target para os níveis da etapa, e a planilha de nível de entidade inclui a rede de publicidade, a conta, a campanha e (quando aplicável) o grupo de publicidade.   <!-- I don't see a Bid Units tab when specified; clarify when it is and isn't included -->

#### Detalhes da simulação personalizada na tela

Os detalhes da simulação na tela mostram insights visuais e tabulares em nível de portfólio. Para dados por campanha, grupos de anúncios, unidades de oferta ou dispositivo, [baixe a simulação](simulation-download.md).

#### Exibição em gráfico

A exibição em gráfico mostra o valor do objetivo esperado ou outra métrica especificada ([!UICONTROL Y-Axis Metric]<!-- I see Objective Value, Cost, Clicks, the metrics in the portfolio's objective, and then a couple of other conversion metrics. Where do the other conversion metrics come from? -->) para o destino de gasto para o número especificado de níveis de gasto (etapas) para a simulação. O gráfico identifica o ponto médio do target. Mantenha o cursor sobre qualquer ponto do gráfico para ver os dados desse ponto.

Quando a simulação leva em conta as restrições, a exibição identifica essas restrições acima do gráfico.

##### Visualização em tabela

A exibição de tabela mostra a meta de gasto para cada um dos números especificados de níveis de gasto (etapas) para a simulação. Ele também mostra o custo estimado correspondente, o custo marginal para o valor do objetivo, cliques, valor do objetivo e métricas de conversão no objetivo do portfólio para cada nível de gastos. A tabela identifica o ponto intermediário de destino.

Quando a simulação leva em conta as restrições, a exibição identifica essas restrições acima do gráfico.

##### Configurações de simulação

A exibição mostra as configurações de simulação somente leitura abaixo do gráfico ou tabela.

##### Configurações do Portfolio

Para ver as configurações somente leitura do portfólio aplicável, clique em **[!UICONTROL Portfolio Settings]** no canto superior direito.

## A visualização [!UICONTROL Simulations]

A exibição [!UICONTROL Simulations] lista simulações semanais e simulações personalizadas. O administrador e alguns outros tipos de usuário<!-- Verify which --> podem ver simulações personalizadas que outros usuários criam. Todos os outros usuários podem ver somente as simulações personalizadas que criam.

A tabela de dados mostra o progresso de cada simulação; o [!UICONTROL Target Midpoint] de cada linha; e colunas para previsões de valor de custo/impressão/clique/objetivo, valores reais e precisão. Opcionalmente, é possível adicionar mais colunas personalizadas (incluindo métricas de aumento, como o valor do objetivo real dividido pelo custo).

### Ações disponíveis {#simulations-actions}

* [Personalize a exibição](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) para incluir métricas adicionais, incluindo as impressões estimadas; o custo real, os cliques, as impressões e o valor do objetivo; o valor do custo para o objetivo; a precisão do custo, a precisão do clique e a precisão do valor do objetivo; e a diferença (delta) entre o valor do objetivo previsto e real e o valor do custo para o objetivo. Você também pode incluir colunas para a maioria das configurações de simulação e o tipo de simulação ([!UICONTROL Custom] ou [!UICONTROL Weekly]).

* [Gere uma simulação personalizada](simulation-create.md#simulation-create) para um único portfólio, usando as configurações atuais do portfólio como padrão.

* [Execute novamente até 10 simulações com suas configurações existentes](simulation-create.md#rerun-a-simulation-with-the-existing-settings). O Search, Social e Commerce ignora simulações com status de [!UICONTROL Queued] ou [!UICONTROL In Progress].

* [Exibir uma simulação semanal ou personalizada na tela](simulation-view.md).

* [Baixe até 10 simulações semanais e personalizadas](simulation-download.md) como uma única pasta de trabalho [!DNL Microsoft Excel] ou como pastas de trabalho separadas em um arquivo ZIP.

* Usando o botão [!UICONTROL Spend Planner], abra a ferramenta herdada Recomendação de gasto, que ajuda a identificar a distribuição de gastos ideal entre portfólios.

## Práticas recomendadas

Monitore relatórios de simulação nas seguintes situações:

* Antes de iniciar um portfólio, [estabeleça uma linha de base de desempenho](/help/search-social-commerce/manage/portfolios/portfolio-establish-baseline.md) para estimar o desempenho que você pode esperar com as configurações de portfólio correspondentes; use pelo menos duas semanas de dados. Se os resultados da simulação indicarem um desempenho menor do que o esperado com base nos dados históricos das campanhas incluídas, investigue e resolva os problemas antes de iniciar o portfólio.

* Após qualquer alteração importante em um portfólio, como adicionar uma campanha ou alterar o objetivo. Se você fizer alterações na data de início da modelagem do portfólio, no peso de uma métrica de conversão ou no valor de clique de um objetivo, aguarde até depois das 17:00 PST do dia seguinte para executar a simulação, quando modelos de custo e receita atualizados estiverem disponíveis.

* Periodicamente, para monitorar tendências de desempenho no nível da métrica de conversão.

>[!MORELIKETHIS]
>
>* [Executar ou executar novamente uma simulação](simulation-create.md)
>* [Exibir detalhes da simulação](simulation-view.md)
>* [Baixar simulações](simulation-download.md)
