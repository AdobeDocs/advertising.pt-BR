---
title: (Nova interface) Sobre portfólios
description: Saiba como os portfólios usam objetivos, modelos de previsão e gerenciamento de gastos para otimizar o desempenho da campanha.
feature: Search Portfolios, Search Optimization
exl-id: 8d023c22-a1dd-4608-8c72-0a61f055e7e5
TQID: 'https://experienceleague.adobe.com/w-NpuD1q3atytkO8AL-ekUWzwhX3NHH-byW9ZIY7WdU'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: ebef6e6f-6552-40b6-b842-0c5256698a4e
    internal-label: Predictive modeling
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '2873'
ht-degree: 0%
---
# (Nova interface) Sobre portfólios

*recurso do Beta*

Um portfólio é um conjunto de campanhas de anúncios ou conjuntos de anúncios, incluindo suas palavras-chave e anúncios associados, que o Search, Social e Commerce gerencia coletivamente para atingir um único objetivo comercial. Todas as campanhas em um portfólio usam a mesma moeda.

Algumas funções de usuário podem criar e configurar portfólios. Dependendo do tipo de portfólio, as configurações do portfólio podem incluir o objetivo do portfólio, as campanhas atribuídas, a estratégia de gastos, as restrições de lances no nível do portfólio e os parâmetros de modelagem e otimização. Quando estiver pronto para Search, Social e Commerce para iniciar a otimização de um portfólio, altere o status para &quot;otimizado&quot;.

Opcionalmente, é possível agrupar portfólios em [grupos de portfólios](portfolio-group-manage.md) para exibir dados compostos para todo o grupo.

Para obter uma visão geral da instalação e do gerenciamento contínuo, consulte &quot;[Visão geral da inicialização e do gerenciamento de portfólios](portfolio-launch-manage.md)&quot;. Para obter orientação sobre como avaliar resultados e ajustar suas estratégias, consulte &quot;[Monitoramento e gerenciamento do desempenho do portfólio](portfolio-monitor-manage-performance.md)&quot;.

## Como os portfólios funcionam {#how-portfolios-work}

### A abordagem da teoria do portfólio {#portfolio-theory}

Como um portfólio de investimentos, um portfólio de publicidade combina ativos com diferentes características de desempenho. A teoria Portfolio usa modelos matemáticos para maximizar o retorno geral ponderando o risco e o retorno de cada ativo. Search, Social e Commerce aplica essa abordagem usando modelos orientados por IA para avaliar a combinação de ofertas, orçamentos e metas de estratégia de oferta em campanhas e suas unidades de oferta.

Ao contrário das abordagens baseadas em regras que avaliam [unidades de oferta](/help/search-social-commerce/glossary.md#a-b) individuais de maneira independente, uma abordagem de portfólio considera como cada unidade de oferta afeta o desempenho de todo o portfólio.

Como as campanhas e unidades de oferta podem gastar valores diferentes ou obter retornos diferentes, uma unidade de oferta individual não precisa atender à meta do portfólio sozinha. Por exemplo, uma palavra-chave pode ter um custo por transação mais elevado do que o objetivo do portfólio se a sua contribuição, juntamente com as outras unidades de oferta, ajudar o portfólio a alcançar um maior retorno global, cumprindo simultaneamente o objetivo de todo o portfólio.

### Objetivos do Portfolio {#portfolio-objectives}

O objetivo especifica as métricas de conversão a serem rastreadas e otimizadas, além de seus pesos relativos. O Search, Social e Commerce usa essas métricas para criar modelos de clique e receita, além de avaliar o desempenho usando o total de conversões ponderadas, chamadas de *valor do objetivo* do portfólio.

Por exemplo, uma revista online pode valorizar assinaturas online básicas em 20 USD, assinaturas online premium em 40 USD e assinaturas impressas em 30 USD. Pesos de 1, 2 e 1,5, respectivamente, representam esses valores relativos.

O objetivo e a estratégia de gastos trabalham juntos: o objetivo define o que maximizar, e a estratégia de gastos define o orçamento ou a meta de desempenho, como um orçamento mensal ou ROI de meta. A estratégia de oferta de campanha determina quais tipos de objetivos e pesos são compatíveis. Você pode usar o mesmo objetivo para vários portfólios, cada um com sua própria estratégia de gastos.

Para obter mais informações, consulte &quot;[Sobre objetivos](/help/search-social-commerce/goals/objectives/objective-about.md)&quot;.

### Vinculação de cliques a conversões {#clicks-to-conversions}

O Search, Social e Commerce usa dados de cliques e conversão para modelar o desempenho e otimizar ofertas de portfólio, orçamentos de campanha e metas de estratégia de oferta, conforme aplicável ao tipo de portfólio e estratégias de oferta de campanha. Rastreamento preciso e dados de conversão completos são essenciais para esses modelos.

Para opções de rastreamento, consulte &quot;[Sobre rastreamento para Search, Social e Commerce](/help/search-social-commerce/tracking/tracking-about.md)&quot;. Para obter dados de conversão e atribuição fornecidos por meio de integrações, consulte &quot;[Visão geral do [!DNL Analytics for Advertising]](/help/integrations/analytics/overview.md)&quot; e &quot;[Visão geral da integração entre o Adobe Advertising e o [!DNL Adobe Customer Journey Analytics]](/help/integrations/customer-journey-analytics/overview.md).&quot;

## Níveis de otimização e suporte a estratégia de oferta {#optimization-by-bid-strategy}

O nível de otimização determina como o Search, Social e Commerce gerencia o portfólio. A estratégia de oferta de campanha ou grupo de anúncios determina quais ações do Search, Social, &amp; Commerce e a rede de anúncios executam.

### Níveis de otimização {#portfolio-types}

* *Otimização no nível da campanha:* o Search, Social e Commerce otimiza os orçamentos da campanha e os públicos-alvo de custo por aquisição (CPA) ou retorno sobre o investimento (ROAS) com suporte no nível da campanha, bem como ofertas para campanhas CPC.

* *Otimização no nível do grupo de anúncios:* o Search, Social e Commerce otimiza os destinos de CPA ou ROAS com suporte no nível do grupo de anúncios. Os orçamentos da campanha ainda são gerenciados no nível da campanha e os lances podem ser otimizados para campanhas CPC.

* *Otimização no nível de palavra-chave:* o Search, Social e Commerce otimiza ofertas no nível de palavra-chave e orçamentos de campanha. Este é o nível de otimização herdado.

A otimização no nível de campanha e grupo de anúncios combina modelos de pesquisa, social e Commerce com as tecnologias de oferta das redes de anúncios. Para campanhas de lances inteligentes, a rede de anúncios controla lances no horário do leilão usando sinais como o termo de pesquisa, o idioma e o sistema operacional.

A otimização no nível da campanha ou do grupo de anúncios é recomendada mesmo quando o portfólio contém apenas campanhas CPC. Para obter detalhes sobre a configuração e considerações ao alterar o nível de otimização, consulte &quot;[configurações do Portfolio](portfolio-settings.md)&quot;.

### Quando considerar a otimização no nível da campanha ou do grupo de anúncios {#when-to-use}

Considere esses níveis de otimização quando:

* O desempenho de um portfólio foi plateado ou reduzido.

* Você deseja testar a oferta inteligente usando os controles familiares de Pesquisa, Social e Commerce.

* Você deseja usar a oferta inteligente com automação e supervisão de terceiros.

* A conta contém muitas palavras-chave de correspondência ampla.

### Suporte por estratégia de oferta {#bid-strategy-support}

A tabela a seguir lista as ações compatíveis com cada campanha ou estratégia de oferta de grupo de anúncios. A coluna unidade de oferta identifica o nível de otimização compatível por rede de anúncios. Portfólios com otimização no nível da campanha e do grupo de anúncios também podem otimizar ofertas de palavras-chave para campanhas CPC, de modo que o nível de otimização do portfólio e a unidade de oferta de uma campanha individual não são necessariamente os mesmos.

Para campanhas com lance manual de CPC, Search, Social e Commerce podem otimizar lances diretamente. Para campanhas com lances automatizados, a rede de anúncios controla os lances finais, enquanto o Search, Social e Commerce pode otimizar os orçamentos de campanha e as metas de estratégia de lances compatíveis.

>[!NOTE]
>
>As opções &quot;lance inteligente&quot; e &quot;lance automatizado&quot; geralmente são usadas alternadamente, mas não são a mesma coisa. As ofertas inteligentes se referem somente a [!DNL Google Ads] e [!DNL Microsoft Advertising] estratégias de lances automatizadas que usam lances no período do leilão, o que significa que a rede de anúncios otimiza para conversões ou valores de conversão no momento de cada leilão.

<!-- Add "Frequency of Bidding (or other actions, like adjusting campaign budget or bid adjustment values?) -->

| Estratégia de oferta | Lance inteligente? | Lance De Nível De Grupo De Produto/Palavra-Chave? | Nível de suporte | Tipo de Objetivo | Unidade de lance | O que o Adobe define? | O que a rede de publicidade define? |
|---|---|---|---|---|---|---|---|
| CPC manual (opção somente [!DNL Google Ads]) | — | Sim | Criar, Editar, Otimizar | Objetivo de uma ou várias propriedades com qualquer valor de peso | Palavra-chave + Tipo de correspondência + Campanha | Lance de palavra-chave, orçamento de campanha, valores de ajuste de oferta | n/d |
| ECPC (CPC avançado) | Sim | Sim | Criar, Editar, Otimizar | Objetivo de uma ou várias propriedades com qualquer valor de peso | Palavra-chave + Tipo de correspondência + Campanha | Lance de palavra-chave, orçamento de campanha | Ajusta ofertas em tempo real |
| Maximizar cliques[^1] | — | — | Criar, Editar, Otimizar | Nenhum; otimiza apenas para cliques | Campaign | Orçamento da campanha | Ajusta o lance em tempo real para maximizar os cliques dentro do orçamento |
| Maximizar conversões<br>(com ou sem TCPA) | Sim | — | Criar, Editar, Otimizar | Objetivo de propriedade única usando um peso de 1 | Campanha ou grupo de publicidade ([!DNL Google Ads])<br>Somente campanha ([!DNL Microsoft Advertising]) | Orçamento da campanha, CPA do Target quando definido<br>TCPA pode ser uma estratégia de oferta independente em [!DNL Microsoft Advertising]) | Ajusta o lance em tempo real para maximizar pedidos/leads dentro do orçamento, atendendo a uma meta de CPA quando o público-alvo é definido |
| Maximizar Valor de Conversão<br>(com ou sem TROAS) | Sim | — | Criar, Editar, Otimizar | Objetivo multipropriedade com qualquer valor de ponderação, ou objetivo de propriedade única com um valor de ponderação maior que 1 (para representar um valor monetário) | Campanha ou grupo de publicidade ([!DNL Google Ads])<br>Somente campanha ([!DNL Microsoft Advertising]) | Orçamento da campanha, ROAS do Target quando definido<br>O TROAS pode ser uma estratégia de oferta independente em [!DNL Microsoft Advertising]) | Ajusta ofertas em tempo real para maximizar a receita/lucro dentro do orçamento, atendendo a uma meta do ROAS quando a meta é definida |
| Compartilhamento de impressão do Target | — | — | Criar, Editar | n/d | n/d | n/d - não pode ser atribuído a um portfólio | Ajusta ofertas em tempo real para atender a uma meta de compartilhamento de impressão |

[^1]: a configuração da estratégia de oferta [!UICONTROL Maximize Clicks] na rede de anúncios não é a mesma que o objetivo de Pesquisa, Social e Commerce [!UICONTROL Maximize Clicks]. Se a estratégia de oferta for [!UICONTROL Maximize Clicks], você deverá atribuí-la somente a um portfólio com otimização no nível da campanha ou do grupo de anúncios, não a um portfólio com otimização no nível da palavra-chave.

### Requisitos de dados de conversão para otimização no nível da campanha e do grupo de anúncios {#conversion-data}

Para portfólios com otimização de nível de campanha e grupo de anúncios, Search, Social e Commerce e a rede de anúncios devem otimizar para as mesmas métricas de conversão. As fontes compatíveis dependem das campanhas e do objetivo no portfólio. Consulte sua equipe de conta da Adobe se não tiver certeza de qual fonte é a melhor para sua organização.

#### [!DNL Google Ads] conversões rastreadas {#google-conversions}

Para portfólios com otimização de nível de campanha e grupo de anúncios que contêm apenas [!DNL Google Ads] campanhas, você pode usar um objetivo que contém apenas [!DNL Google Ads] conversões rastreadas, cada uma com um peso de 1. As conversões selecionadas devem corresponder àquelas para as quais [!DNL Google Ads] otimiza as campanhas no portfólio.

Para obter as métricas e a sincronização de dados disponíveis, consulte &quot;[[!DNL Google Ads] dados de conversão](/help/search-social-commerce/tracking/google-conversion-data.md)&quot;.

#### [!DNL Microsoft Advertising] conversões rastreadas {#microsoft-conversions}

Para portfólios com otimização de nível de campanha e grupo de anúncios que contêm apenas [!DNL Microsoft Advertising] campanhas, você pode usar um objetivo que contém apenas [!DNL Microsoft Advertising] conversões rastreadas, cada uma com um peso de 1. As conversões selecionadas devem corresponder àquelas para as quais [!DNL Microsoft Advertising] otimiza as campanhas no portfólio.

Para obter as métricas e a sincronização de dados disponíveis, consulte &quot;[[!DNL Microsoft Advertising] dados de conversão](/help/search-social-commerce/tracking/microsoft-conversion-data.md)&quot;.

#### [!DNL Adobe] e outros dados de conversão próprios {#first-party-conversions}

Para usar objetivos que incluem conversões rastreadas pelo Adobe Advertising, métricas padrão e personalizadas rastreadas pelo [!DNL Adobe Analytics] ou conversões de feeds corporativos primários para otimização de nível de campanha e grupo de anúncios, habilite o carregamento objetivo.

Esses portfólios podem incluir campanhas de [!DNL Google Ads] e [!DNL Microsoft Advertising] com CPC e estratégias de lances automatizadas com suporte, bem como campanhas CPC de outras redes de anúncios.

Para requisitos de configuração e meta de conversão, consulte &quot;[Habilitar carregamento de objetivos em redes de anúncios](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)&quot;.

## Previsão e modelagem {#forecasting-models}

O Search, Social e Commerce usa modelos de previsão para estimar o desempenho da campanha em diferentes níveis de gastos. O recurso de otimização usa essas previsões para tomar decisões de alocação, e as simulações ajudam a avaliar as alterações potenciais antes de aplicá-las.

As opções de modelagem disponíveis dependem do tipo de portfólio. Para obter detalhes sobre a configuração, consulte &quot;[configurações do Portfolio](portfolio-settings.md)&quot; e o Guia de Otimização, disponíveis no Search, Social e Commerce.

### Previsões de unidade de oferta {#bid-unit-forecasts}

Com base no desempenho histórico, o recurso de otimização prevê custo, tráfego e receita para unidades de oferta em diferentes níveis de gastos usando dois tipos de modelos:

* Os *modelos de custo* preveem a oferta necessária para ganhar um leilão, o volume de cliques ou impressões e o custo por clique (CPC) ou custo por mil impressões (CPM), conforme aplicável ao canal de marketing.

* *Os modelos de receita* preveem a taxa de conversão e o retorno esperado, com base nos dados de clique ou impressão e nas métricas de conversão do objetivo do portfólio.

A qualidade da previsão depende da disponibilidade de dados históricos, da capacidade de modelar unidades de oferta de baixo volume e da adaptabilidade a condições variáveis. As palavras-chave de cauda geralmente recebem menos de um clique por dia e têm poucos dados próprios. O Search, Social e Commerce usa modelos de mistura finitos para agrupar dados de clique e receita de várias unidades de oferta e criar um modelo comum para esses termos de baixo volume.

Os modelos são recriados diariamente para responder a mudanças nos algoritmos de competição, sazonalidade, comportamento do usuário e rede de anúncios. O direcionamento de campanha, os tipos de correspondência e as alterações na página de aterrissagem também podem afetar o desempenho. As meias-vidas do modelo controlam a intensidade do peso dos dados recentes e as exclusões de data impedem que dados atípicos influenciem as previsões.

Você pode examinar previsões de palavras-chave individuais em &quot;[Exibir detalhes de desempenho do portfólio](portfolio-details.md)&quot;.

### Simulações do Portfolio {#portfolio-simulations}

As previsões no nível da Portfolio, chamadas *simulações*, estimam a compensação entre gastos e o objetivo comercial. Eles mostram o custo esperado, os cliques, o valor do objetivo e as métricas de conversão em vários níveis de gastos e os orçamentos ou metas correspondentes. Use-as para avaliar quanto orçamento pode ser necessário para atingir um objetivo de desempenho e o retorno que você pode esperar desse orçamento.

As simulações semanais usam as configurações atuais do portfólio. As simulações personalizadas podem avaliar diferentes estratégias de gastos e outras configurações sem alterar o próprio portfólio. Os resultados da simulação são previsões, não garantias.

Para obter detalhes e instruções, consulte &quot;[Sobre simulações](/help/search-social-commerce/plan/simulations/simulation-about.md)&quot; e &quot;[Executar e baixar simulações do modo de exibição [!UICONTROL Portfolios]](portfolio-create-simulation.md).&quot;

Para portfólios otimizados e ativos com o mesmo objetivo e moeda, o [!UICONTROL Spend Planner] usa dados de simulação semanais para recomendar a distribuição de orçamento ideal. Consulte &quot;[Usando o [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md).&quot;

### Aprendizado e exposição de palavras-chave {#learning-and-exposure}

As opções de aprendizado e exposição ajudam a testar unidades de oferta novas ou subtestadas, em vez de alocar todo o orçamento aos executores estabelecidos:

* *O aprendizado* usa [!UICONTROL Set Learning Budget] para alocar uma porcentagem do destino de gastos do portfólio para testar unidades de oferta não aprendidas. Essa opção se aplica à otimização no nível da campanha e no nível da palavra-chave herdada.

* *Exposição a impressão zero* usa [!UICONTROL Manually manage zero impression bid units] para aumentar ofertas de unidades de oferta CPC que não têm dados suficientes para gerar modelos de custo, usando incrementos, intervalos e limites de oferta especificados. Os gastos podem exceder o orçamento de aprendizado alocado.

### Otimização intradiária {#intraday-bidding}

A otimização intradiária ajuda a responder a alterações durante o dia atual. As opções disponíveis dependem do tipo de portfólio e das estratégias de oferta de campanha:

* O [!UICONTROL Enable Intraday Pacing] ajusta os orçamentos da campanha várias vezes ao dia sem alterar permanentemente a meta de gastos diários do portfólio. Aplica-se a portfólios com otimização de nível de campanha e grupo de anúncios que contêm apenas [!DNL Google Ads] e [!DNL Microsoft Advertising] campanhas de lances inteligentes.

* O [!UICONTROL Enable Intraday Model And Optimize] recupera dados adicionais de cliques e custos, atualiza modelos e ajusta ofertas conforme necessário durante o dia. Ela se aplica às campanhas [!DNL Google Ads] e [!DNL Microsoft Advertising] em portfólios de nível de palavra-chave herdados.

Para obter os tempos de execução, consulte &quot;[Ciclos de oferta automatizados para portfólios](portfolio-automated-bid-cycles.md)&quot;.

### Meia-vida do modelo de custo e receita {#model-half-lives}

As meias-vidas do modelo controlam a rapidez com que os modelos respondem às condições de mercado em mudança, ponderando cada evento de custo ou conversão de acordo com sua idade. Os dados de uma meia-vida atrás recebem metade do peso dos dados mais recentes.

Por exemplo, com uma meia-vida de modelo de receita de 30 dias, a receita de 30 dias atrás recebe 50% do peso da receita mais recente, e a receita de 60 dias atrás recebe 25%. Uma meia-vida mais curta responde mais rapidamente às alterações recentes; uma meia-vida mais longa retém mais influência dos dados mais antigos.

### Exclusão de datas de modelos {#exclude-model-dates}

Use [!UICONTROL Date Exclusions] para excluir dados atípicos ou ausentes dos modelos de custo ou receita do portfólio atual ou de todos os portfólios na conta. A remoção de uma exclusão reinicia o uso desses dados nos modelos.

Para obter orientação sobre como ajustar aprendizados, meia-vida e exclusões, consulte &quot;[Monitorando e gerenciando o desempenho do portfólio](portfolio-monitor-manage-performance.md#adjust-modeling).&quot;

## Gerenciamento de gastos {#spend-management}

As opções de gerenciamento de gastos dependem do tipo de portfólio e das estratégias de oferta de campanha.

### Estratégias de gastos {#spending-strategies}

As estratégias de gastos podem otimizar o valor do objetivo enquanto tentam gastar uma quantidade específica diariamente, semanalmente, mensalmente ou de acordo com os orçamentos para dias individuais da semana ou do mês. Outras estratégias otimizam o valor objetivo ao tentar atender a um retorno do investimento (ROI), custo por transação (CPT) ou meta marginal de CPT. Para estratégias de meta de desempenho, você pode configurar metas de gastos diários mínimas e máximas.

### Orçamentos de campanha otimizados {#campaign-budgets}

Search, Social e Commerce podem ajustar automaticamente limites de orçamento de campanha individuais para gerenciar gastos no portfólio. Ele estima o gasto diário da campanha com o desempenho histórico e o cenário de ofertas. Você pode especificar um orçamento de campanha mínimo e um multiplicador para o gasto previsto.

O limite de orçamento da campanha definido na rede de anúncios é o maior de:

* Gasto previsto da campanha multiplicado pelo multiplicador configurado.

* O limite de orçamento mínimo da campanha.

### Compartilhamento de gastos da rede {#network-spend-share}

Para portfólios com campanhas em pelo menos duas redes de anúncios com suporte, [!UICONTROL Network spend share] define compartilhamentos de orçamento mínimos e máximos por rede. Ela suporta estratégias de gastos diárias, semanais, de dia da semana, de dia do mês e mensais e está disponível somente quando [!UICONTROL Manually set campaign budget limits] está desativado.

Quando a Pesquisa, o Social e o Commerce ajustam automaticamente os orçamentos da campanha, as restrições de gastos da rede operam dentro do multiplicador de orçamento da campanha configurado e das configurações de orçamento de campanha mínimo.

### Ajustes de oferta otimizados para campanhas CPC {#bid-adjustments}

Para campanhas CPC qualificadas em portfólios otimizados, o Search, Social e Commerce pode ajustar automaticamente ofertas por dispositivo, públicos-alvo com suporte no nível da campanha ou do grupo de anúncios e [!DNL Google Ads] públicos-alvo de localização no nível da campanha.

As exclusões de público-alvo e localização não são otimizadas. Cada tipo de ajuste é calculado separadamente usando os dados de desempenho da rede de anúncios aplicável. Os ajustes são normalmente atualizados durante [ciclos diários de oferta](portfolio-automated-bid-cycles.md) ou com mais frequência quando a otimização intradiária se aplica.

### Exposição da marca {#brand-awareness}

As palavras-chave de marca podem auxiliar as conversões depois de um clique posterior em uma palavra-chave que não seja de marca, mesmo sem receber crédito de conversão direta. Avalie os caminhos de conversão para identificar termos que possam justificar maior exposição. Para unidades de oferta elegíveis em portfólios otimizados de nível de palavra-chave herdada, as restrições podem suportar a exposição da marca, mas substituem as decisões de oferta do otimizador. Para obter orientações de avaliação, consulte &quot;[Monitoramento e gerenciamento do desempenho do portfólio](portfolio-monitor-manage-performance.md#brand-strategy)&quot;.

## Status do Portfolio {#portfolio-status}

Um portfólio pode ter os seguintes status:

<!-- **Link to include file for "Portfolio status"** -->

{{$include /help/_includes/search-portfolio-status.md}}

## A visualização [!UICONTROL Portfolios]

A exibição [!UICONTROL Portfolios] lista todos os portfólios existentes na exibição filtrada, com dados de desempenho personalizáveis. Você pode [personalizar as colunas na exibição](/help/search-social-commerce/common-tasks/data-views/custom-default-views-manage.md) e filtrar dados para incluir portfólios específicos [da barra de ferramentas](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-toolbar.md) ou do [cabeçalho da coluna](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-filter-apply-from-column-heading.md).

### Ações disponíveis {#available-actions}

* [Criar um portfólio](portfolio-create.md)

* [Duplicação de um portfólio](portfolio-duplicate.md)

* Editar configurações:

  * [Renomear um portfólio](portfolio-rename.md)

  * [Editar as configurações completas do portfólio](portfolio-edit.md)

  * Edite algumas configurações, incluindo o status do portfólio, diretamente na linha do portfólio.

  * [Editar configurações de portfólio em massa usando arquivos de bulksheet](portfolio-bulksheets.md)

* Faça drill-down nas redes de anúncios, contas, campanhas, grupos de anúncios e anúncios incluídos no portfólio e, opcionalmente, faça drill-down nas palavras-chave de uma campanha incluída. Para começar, clique no nome do portfólio. As informações são listadas pela primeira vez pela rede de anúncios na exibição [!UICONTROL Networks] filtrada. Clique em uma rede de publicidade para ver as contas incluídas na exibição [!UICONTROL Accounts] filtrada, clique em uma conta para ver as campanhas na exibição [!UICONTROL Campaigns] filtrada e assim por diante.

  Para abrir uma lista de palavras-chave na exibição [!UICONTROL Keywords] da exibição [!UICONTROL Campaigns] filtrada, clique no valor na coluna [!UICONTROL Keywords].

* Abra uma lista de todas as restrições do portfólio, incluindo o nível e o tipo de restrição. Para exibir a lista de restrições, clique em [!UICONTROL Yes] na coluna [!UICONTROL Constraints]. Essa opção está disponível quando um portfólio ou suas campanhas associadas e entidades de campanha secundárias são configuradas com qualquer restrição que afete os gastos (incluindo rede, orçamento da campanha, target, limites de CPC ou restrições de unidade de oferta).

* [Exibir um gráfico de desempenho em todos os portfólios na exibição](portfolio-view-performance-graph.md)

* [Exibir detalhes de desempenho do portfólio](portfolio-details.md)

* [Executar uma simulação personalizada ou baixar simulações semanais](portfolio-create-simulation.md)

* [Exibir o histórico de alterações de um portfólio](portfolio-view-change-history.md)

* [Baixar dados na exibição [!UICONTROL Portfolios]](portfolio-view-report.md)

* [Adicionar um portfólio a um grupo de portfólio e gerenciar grupos de portfólio](portfolio-group-manage.md)

>[!MORELIKETHIS]
>
>* [Visão geral da inicialização e do gerenciamento de portfólios](portfolio-launch-manage.md)
>* [Monitoramento e gerenciamento do desempenho do portfólio](portfolio-monitor-manage-performance.md)
>* [Criar um portfólio](portfolio-create.md)
>* [Duplicar um portfólio](portfolio-duplicate.md)
>* [Editar um portfólio](portfolio-edit.md)
>* [Gerenciar relatórios de exibição de dados da [!UICONTROL Portfolios] exibição](portfolio-view-report.md)
