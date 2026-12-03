---
title: Gerenciar campanhas de anúncios conversacionais de [!DNL ChatGPT Ads]
description: Saiba como criar e gerenciar campanhas, grupos de anúncios e anúncios de cartão de chat do [!DNL ChatGPT Ads], um recurso beta que coloca anúncios dentro de conversas do assistente de IA.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '1660'
ht-degree: 0%
---
# Gerenciar campanhas publicitárias conversacionais, grupos de anúncios e anúncios de [!DNL ChatGPT Ads]

*recurso do Beta*

Gerencie campanhas, grupos de anúncios e anúncios de cartão de chat do [!DNL ChatGPT Ads] em uma [conta de anúncios conversacionais](account-manage.md).

Você será cobrado pelo uso de [!DNL ChatGPT Ads] no final do mês com suas outras faturas. Em caso de dúvidas sobre cobrança, entre em contato com a equipe de conta da Adobe.

## A visualização [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns] {#campaign-views-about}

A exibição [!UICONTROL Conversational Ads Beta] > [!UICONTROL Campaigns] inclui três guias: [!UICONTROL Campaigns], [!UICONTROL Ad Groups] e [!UICONTROL Ads]. Cada guia lista as campanhas, grupos de anúncios ou anúncios da conta selecionada, juntamente com os dados de desempenho do intervalo de datas selecionado. Os dados de desempenho nos níveis de campanha, grupo de anúncios e anúncio incluem [!UICONTROL Impressions], [!UICONTROL Clicks], [!UICONTROL Conversions], [!UICONTROL Media Cost], [!UICONTROL Total Cost], [!UICONTROL CTR], [!UICONTROL Avg CPC] e [!UICONTROL Avg CPM].

[!UICONTROL Media Cost] é o gasto com mídia. [!UICONTROL Total Cost] inclui gastos com mídia, [!DNL Adobe] taxas de tecnologia e imposto estimado. Os valores de custo estão na moeda da conta [!DNL ChatGPT Ads].

### Ações disponíveis

<!-- * [Refresh information about your campaigns](#refresh) -- Add topic below. -->

* [Criar](#campaign-create) ou [editar](#campaign-edit) uma campanha

* [Criar](#ad-group-create) ou [editar](#ad-group-edit) um grupo de anúncios para uma campanha existente

* [Crie](#ad-create) ou [edite](#ad-edit) um anúncio para um grupo de anúncios existente

* [Ativar ou pausar uma campanha, grupo de publicidade ou anúncio](#pause-activate)

* [Arquivar uma campanha, grupo de anúncios ou anúncio](#archive)

* [Detalhar de campanhas a grupos de anúncios e anúncios](#drill-down)

* [Atualizar a campanha, o grupo de publicidade ou a lista de publicidade](#refresh)

## Campanhas

### Criar uma campanha publicitária conversacional [!DNL ChatGPT Ads] {#campaign-create}

Ao criar uma campanha, você pode, opcionalmente, criar seu primeiro grupo de anúncios e anúncio. Cada etapa cria essa entidade assim que você clica em **[!UICONTROL Next]**, de modo que não é possível voltar para uma etapa anterior. Se precisar alterar algo depois, edite-a depois que o assistente for fechado.

Para uma campanha com o objetivo [!UICONTROL Conversions], primeiro [crie um evento de conversão](conversion-event-create.md) para a conta.

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu, clique na guia **[!UICONTROL Campaigns]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. No canto superior direito, clique em **[!UICONTROL Create]>[!UICONTROL Campaign]**.

1. Especifique as [configurações da campanha](#campaign-settings).

1. Clique em **[!UICONTROL Next]** para salvar as configurações da campanha.

1. Siga um destes procedimentos:

   * Se não quiser criar um grupo de anúncios para a campanha, clique em **[!UICONTROL Close]**.

     >[!TIP]
     >
     >Para criar um grupo de anúncios ou um anúncio mais tarde, consulte &quot;[Criar um grupo de anúncios](#ad-group-create)&quot; ou &quot;[Criar um anúncio](#ad-create).&quot;

   * (Opcional) Crie um grupo de anúncios:

     1. Especifique as [configurações do grupo de anúncios](#ad-group-settings).

     1. Clique em **[!UICONTROL Next]** para salvar as configurações do grupo de anúncios.

     1. (Opcional) Se não quiser criar um anúncio para a campanha, clique em **[!UICONTROL Close]**.

   * (Opcional após criar um grupo de anúncios) Crie um anúncio:

     1. Especifique as [configurações de anúncio](#ad-settings).

     1. Clique em **[!UICONTROL Create ad]**.

### Editar configurações de campanha publicitária conversacional de [!DNL ChatGPT Ads] {#campaign-edit}

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu à esquerda, clique em **[!UICONTROL Campaigns]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. (Se necessário) Acima da tabela de dados, clique na guia **[!UICONTROL Campaigns]**.

1. Mantenha o cursor sobre a linha e clique em **[!UICONTROL ...]>[!UICONTROL Edit]**.

1. Edite as [configurações da campanha](#campaign-settings).

1. Clique em **[!UICONTROL Save]**.

### [!DNL ChatGPT Ads] configurações de campanha publicitária conversacional {#campaign-settings}

**[!UICONTROL Campaign name]:** Um nome exclusivo para a campanha. O nome deve incluir pelo menos três caracteres.

**[!UICONTROL Campaign type]:** (Somente leitura) *Standard* é o único tipo disponível.

**[!UICONTROL Objective]:** A métrica na qual focalizar a campanha: *Alcance*, *Cliques* ou *Conversões*. O objetivo determina as [estratégias de lance de grupo de anúncios](#ad-group-settings) disponíveis. Você não pode alterar o objetivo depois de criar a campanha.

**[!UICONTROL Billing event]:** (Campanhas somente com o objetivo [!UICONTROL Conversions]) Como você é cobrado: *Cliques (CPC)* (padrão) ou *Impressões (CPM)*. Você não pode alterar o evento de faturamento depois de criar a campanha. Campanhas com o objetivo [!UICONTROL Reach] são cobradas por impressões e campanhas com o objetivo [!UICONTROL Clicks] são cobradas por cliques.

**[!UICONTROL Conversion event]** ou **[!UICONTROL Conversion events]:** os [eventos de conversão](conversion-event-create.md) da conta para usar na campanha:

* As campanhas com o objetivo [!UICONTROL Conversions] exigem um evento para serem otimizadas. Você não pode alterar o evento depois de criar a campanha.

* Campanhas com o objetivo [!UICONTROL Reach] ou [!UICONTROL Clicks] podem, opcionalmente, rastrear vários eventos. É possível alterar os eventos selecionados posteriormente.

**[!UICONTROL Enable Tracking]:** Define se o rastreamento baseado em sufixo de página de aterrissagem deve ser habilitado para a campanha. As novas campanhas usam a [configuração de rastreamento da conta](account-manage.md#account-settings) por padrão. Você pode alterar a configuração de rastreamento de uma campanha individual.

Quando você habilita o rastreamento, o DSP gerencia o parâmetro de rastreamento `ef_id` no sufixo da página de aterrissagem que envia para [!DNL OpenAI]. Para contas com uma integração do Adobe Analytics, o DSP também gerencia o parâmetro da ID do AMO (`s_kwcid`). Para a medição do Adobe Analytics, você pode confirmar os conjuntos de relatórios [!DNL Analytics] para os quais os dados da conta [!DNL ChatGPT Ads] são enviados em [as configurações da conta](account-manage.md#account-settings).

A configuração [!UICONTROL Enable Tracking] é separada do pixel de rastreamento [!DNL OpenAI] e dos eventos de conversão.

**[!UICONTROL Landing page suffix]:** (Opcional) Parâmetros adicionais a serem acrescentados à URL da página de aterrissagem, como `utm_source=chatgpt&utm_medium=cpc`. Inserir parâmetros como `key=value` pares separados por `&`, sem um `?` ou `&` à esquerda e sem espaços.

**[!UICONTROL Locations]:** (Opcional) Um ou mais países, estados ou cidades a serem alvos. Para direcionar todos os locais compatíveis, exceto exclusões, deixe essa configuração vazia. Para localizar um local, insira pelo menos dois caracteres no nome e selecione o local nos resultados da pesquisa.

**[!UICONTROL Excluded locations]:** (Opcional) Um ou mais países, estados ou cidades nos quais você não deseja executar anúncios. Procure e selecione locais da mesma forma que para [!UICONTROL Locations].

**[!UICONTROL Platforms]:** As plataformas nas quais os anúncios devem ser executados: *aplicativo Android*, *Web do Android*, *Web da área de trabalho*, *aplicativo iOS* e *Web do iOS*. Todas as plataformas são selecionadas por padrão. Select pelo menos uma plataforma.

**[!UICONTROL Include audience]:** (Opcional) Um ou mais [públicos-alvo personalizados](audience-manage.md) para direcionar. Somente públicos-alvo prontos com pelo menos 25.000 usuários correspondentes podem ser incluídos.

**[!UICONTROL Exclude audience]:** (Opcional) Um ou mais [públicos-alvo personalizados](audience-manage.md) a serem excluídos. Os públicos devem estar prontos, mas não há uma contagem mínima de usuários correspondentes para exclusões. Não é possível incluir e excluir o mesmo público-alvo.

**[!UICONTROL Budget type]:** *Orçamento diário* ou *Orçamento vitalício*.

**[!UICONTROL Budget]:** O orçamento para o tipo de orçamento especificado, na moeda da conta. O valor deve ser maior que zero (0).

**[!UICONTROL Start date]:** A data de início da campanha, no fuso horário da conta.

**[!UICONTROL Set an end date]:** (opcional) permite que você especifique uma data de término para a campanha. Ao selecionar esta opção, especifique o **[!UICONTROL End date]**.

## Grupos de anúncios

### Criar um grupo de anúncios [!DNL ChatGPT Ads] para uma campanha existente {#ad-group-create}

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu, clique na guia **[!UICONTROL Campaigns]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. No canto superior direito, clique em **[!UICONTROL Create]>[!UICONTROL Ad Group]**.

1. Especifique as [configurações do grupo de anúncios](#ad-group-settings), incluindo a campanha pai.

1. Clique em **[!UICONTROL Create ad group]**.

## Editar um grupo de anúncios [!DNL ChatGPT Ads] {#ad-group-edit}

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu à esquerda, clique em **[!UICONTROL Campaigns]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. Acima da tabela de dados, clique na guia **[!UICONTROL Ad Groups]**.

1. Mantenha o cursor sobre a linha e clique em **[!UICONTROL ...]>[!UICONTROL Edit]**.

1. Edite as configurações de [grupo de anúncios](#ad-group-settings).

1. Clique em **[!UICONTROL Save]**.

### Configurações do grupo de anúncios [!DNL ChatGPT Ads] {#ad-group-settings}

**[!UICONTROL Parent campaign]:** (Grupos de anúncios somente para campanhas existentes) A campanha à qual o grupo de anúncios pertence.

**[!UICONTROL Ad group name]:** Um nome exclusivo para o grupo de anúncios. O nome deve incluir pelo menos três caracteres.

**[!UICONTROL Bid strategy]:** (Campanhas somente com o objetivo [!UICONTROL Clicks] ou [!UICONTROL Conversions]) Como as ofertas são definidas:

* **[!UICONTROL Autobid]:** (o padrão para novos grupos de anúncios) Define automaticamente ofertas para obter o máximo de cliques ou conversões, dependendo do objetivo da campanha, dentro do orçamento da campanha.

* **[!UICONTROL Target CPC]:** (Campanhas somente com o objetivo [!UICONTROL Clicks]) Otimiza em direção a um custo médio por clique.

* **[!UICONTROL Target CPA]:** (Campanhas somente com o objetivo [!UICONTROL Conversions]) Otimiza em direção a um custo médio por conversão.

Os grupos de anúncios existentes que usam uma oferta máxima manual também mostram [!UICONTROL Manual: Max bid]. O valor da oferta é somente leitura e é mantido, a menos que você alterne para [!UICONTROL Autobid], [!UICONTROL Target CPC] ou [!UICONTROL Target CPA], conforme aplicável.

**[!UICONTROL Target CPC]** ou **[!UICONTROL Target CPA]:** (quando você seleciona uma estratégia de oferta de público alvo) O valor médio que você deseja pagar por clique ou conversão, na moeda da conta. O valor deve ser maior que zero (0). Cliques individuais ou conversões podem custar mais ou menos do que o target; o target não é um lance máximo.

**[!UICONTROL Maximum CPM bid]:** (Campanhas somente com o objetivo [!UICONTROL Reach]) O valor máximo que você pagará por 1.000 impressões, na moeda da conta. O valor deve ser maior que zero (0). Lances mais altos podem ganhar mais leilões.

**[!UICONTROL Context hints]:** (Opcional) Uma descrição das conversas, tópicos ou palavras-chave para os quais seus produtos ou serviços são relevantes. Essas dicas orientam a correspondência, mas não são regras de direcionamento de correspondência exata.

## Anúncios

### Crie um anúncio de cartão de chat [!DNL ChatGPT Ads] para um grupo de anúncios existente {#ad-create}

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu, clique na guia **[!UICONTROL Campaigns]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. No canto superior direito, clique em **[!UICONTROL Create]>[!UICONTROL Ad]**.

1. Especifique as [configurações de anúncios](#ad-settings), incluindo a campanha pai e o grupo de anúncios.

1. Clique em **[!UICONTROL Create ad]**.

## Editar um anúncio de cartão de chat do [!DNL ChatGPT Ads] {#ad-edit}

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu à esquerda, clique em **[!UICONTROL Campaigns]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. Acima da tabela de dados, clique na guia **[!UICONTROL Ads]**.

1. Mantenha o cursor sobre a linha e clique em **[!UICONTROL ...]>[!UICONTROL Edit]**.

1. Edite as configurações de [ad](#ad-settings).

1. Clique em **[!UICONTROL Save]**.

### Configurações de anúncio de cartão de chat do [!DNL ChatGPT Ads] {#ad-settings}

**[!UICONTROL Parent campaign]** e **[!UICONTROL Parent ad group]:** (Anúncios somente em grupos de anúncios existentes) A campanha e o grupo de anúncios aos quais o anúncio pertence.

**[!UICONTROL Ad name]:** Um nome exclusivo para o anúncio. O nome deve incluir pelo menos três caracteres.

**[!UICONTROL Ad URL (Link)]:** A URL da página de aterrissagem, iniciando com `http://` ou `https://`.

**[!UICONTROL Title (headline)]:** O título do anúncio. O título deve ter entre 3 e 50 caracteres. **Observação:** o título pode estar truncado em alguns tipos de posicionamento.

**[!UICONTROL Description]:** O texto do corpo do anúncio. A descrição deve ter entre 3 e 100 caracteres.

**[!UICONTROL Ad image]:** Uma imagem JPG ou PNG para incluir no anúncio. Para carregar uma imagem, clique em (novos anúncios) **[!UICONTROL Upload image (PNG/JPG)]** ou **[!UICONTROL Change image]** e localize e selecione um arquivo em seu dispositivo ou rede.

**[!UICONTROL Preview]:** Uma visualização do anúncio, com base nas configurações do anúncio.

## Ativar ou pausar uma campanha, grupo de publicidade ou anúncio [!DNL ChatGPT Ads] {#pause-activate}

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu à esquerda, clique em **[!UICONTROL Campaigns]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. Na guia **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** ou **[!UICONTROL Ads]**, localize a linha.

1. Na coluna **[!UICONTROL Active]**, siga um destes procedimentos:

   * Para ativar um item pausado, ative o alternador (à direita).

   * Para pausar um item ativo, desative o botão de alternância (à esquerda).

## Arquivar uma campanha, grupo de anúncios ou anúncio de [!DNL ChatGPT Ads] {#archive}

O arquivamento remove permanentemente a campanha, grupo de anúncios ou anúncio das exibições [!UICONTROL Conversational Ads].

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu à esquerda, clique em **[!UICONTROL Campaigns]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. Na guia **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** ou **[!UICONTROL Ads]**, mantenha o cursor sobre a linha e clique em **[!UICONTROL ...]>[!UICONTROL Archive]**.

## Detalhar campanhas de [!DNL ChatGPT Ads] para grupos de anúncios e anúncios {#drill-down}

* Clique em uma linha de campanha para exibir apenas seus grupos de anúncios na guia **[!UICONTROL Ad Groups]** ou clique em uma linha de grupo de anúncios para exibir apenas seus anúncios na guia **[!UICONTROL Ads]**.

Para remover o filtro e ver todas as linhas no modo de exibição, clique em **X** no filtro acima da tabela de dados.

## Atualizar a campanha, o grupo de publicidade ou a lista de publicidade {#refresh}

Exibe novamente a lista de campanhas, grupos de anúncios ou anúncios quando outros usuários podem ter feito alterações ou adições.

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. Na exibição **[!UICONTROL Campaigns]**, **[!UICONTROL Ad Groups]** ou **[!UICONTROL Ads]**, clique em **[!UICONTROL Refresh]** acima da tabela de dados.

>[!MORELIKETHIS]
>
>* [Sobre [!DNL ChatGPT Ads] no DSP](about.md)
>* [Gerenciar contas de anúncios conversacionais](account-manage.md)
>* [Criar um evento de conversão](conversion-event-create.md)
>* [Gerenciar públicos-alvo personalizados](audience-manage.md)
>* [Exibir histórico de alterações](change-history-view.md)
