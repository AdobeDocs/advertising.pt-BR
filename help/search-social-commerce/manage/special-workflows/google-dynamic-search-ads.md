---
title: Implementar anúncios de pesquisa dinâmica do [!DNL Google Ads]
description: Saiba mais sobre o fluxo de trabalho para configurar anúncios de pesquisa dinâmica do [!DNL Google Ads].
exl-id: 69e5069f-3f82-4ee3-841a-0c1292677223
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2HsYFUdcvlEr9-LZHMtgS07jZ5A0DOMEj-byGZlf6aE'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '599'
ht-degree: 0%
---
# Implementar anúncios de pesquisa dinâmica do [!DNL Google Ads]

*[!DNL Google Ads]campanhas somente de pesquisa com nível criativo ou nível de palavra-chave e nível criativo somente*

Os anúncios de pesquisa dinâmicos usam o conteúdo de seu site, em vez de palavras-chave, para decidir quando mostrar seus anúncios. Você pode definir as páginas dos sites cujo conteúdo é usado para direcionar os anúncios de pesquisa dinâmica, configurando alvos de pesquisa dinâmica separados para o grupo de publicidade ou escolhendo uma configuração no nível da campanha para direcionar os anúncios usando o conteúdo do site.

Você pode configurar anúncios de pesquisa dinâmica individualmente ou usando bulksheets. As instruções a seguir incluem links para a criação de entidades individuais.

## Etapas para configurar os anúncios de pesquisa dinâmica do [!DNL Google Ads]

1. [Crie uma campanha](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) para anúncios de pesquisa dinâmica:

   1. Na guia [!UICONTROL Budget Options], defina inicialmente o orçamento da campanha para 10% do gasto diário com a campanha de pesquisa.

      Posteriormente, você pode aumentar o orçamento depois que os anúncios provarem seu valor.

   1. (Se você quiser que o [!DNL Google Ads] mostre seus anúncios de pesquisa dinâmica com base no conteúdo do seu site) Especifique o domínio raiz em **[!UICONTROL Website Domain]** e o idioma para o domínio em **[!UICONTROL DSA Language]** na guia [!UICONTROL DSA Options].

      >[!NOTE]
      >
      >Seu domínio deve ser indexado pelo índice de pesquisa orgânica [!DNL Google Ads] para ser direcionado. Além disso, se o domínio contiver páginas em vários idiomas e você quiser direcionar todas elas, crie uma campanha separada para cada idioma.

      Se você não usar o domínio do site para direcionar anúncios, crie metas de pesquisa dinâmica (consulte a Etapa 4) para cada grupo de anúncios. Você pode criar os destinos [individualmente](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) ou usando [bulksheets](/help/search-social-commerce/set-up/bulksheets/about.md).

   1. Na guia [!UICONTROL Basic Settings], defina **[!UICONTROL Campaign Type]** como **[!UICONTROL Search Network Only]** (não a rede de exibição).

   1. (Opcional) Exclua palavras-chave em **[!UICONTROL Negative Keywords]** na guia [!UICONTROL Additional Campaign Information].

   1. (Opcional) Configure um **[!UICONTROL Tracking Template]** no nível de campanha na guia [!UICONTROL URL Options], que substitui o modelo de rastreamento no nível de conta, mas pode ser substituído nos níveis inferiores.

      (Anunciantes com Adobe Analytics sem rastreamento do lado do servidor) Para incluir o rastreamento do feed de dados do Search, Social e Commerce para [!DNL Analytics], adicione o código de rastreamento da ID do AMO ao nível de conta [!UICONTROL Landing Page Suffix], que anexa o código à URL final. Os sufixos de nível inferior substituem o sufixo de nível de conta, portanto, inclua a ID do AMO em qualquer sufixo de substituição. Consulte &quot;[Adobe Advertising IDs usadas por [!DNL Analytics]](/help/integrations/analytics/ids.md).&quot;

1. [Crie um grupo de anúncios](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) dentro da campanha, incluindo as seguintes etapas:

   1. Na guia [!UICONTROL Ad Group Details], defina **[!UICONTROL Ad Group Type]** como **[!UICONTROL Search Dynamic]**.

   1. Na guia [!UICONTROL Budget Options], defina o padrão **[!UICONTROL Bid]** para todos os anúncios.

      Você poderá substituir o lance padrão para destinos de pesquisa dinâmica individuais, se configurá-los.

   1. (Opcional) Configure um nível de grupo de anúncios **[!UICONTROL Tracking Template]** na guia [!UICONTROL URL Options], que substitui todos os modelos de rastreamento em níveis superiores, mas pode ser substituído no nível do anúncio.

1. [Crie cada anúncio de pesquisa dinâmica](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create) dentro do grupo de publicidade.

   Select a rede, a conta, a campanha, o grupo de anúncios e o tipo de anúncio em [!UICONTROL Basic Settings] e especifique as [configurações expandidas de anúncios de pesquisa dinâmica](/help/search-social-commerce/manage/ads/ad-settings-google-dsa.md).

   [!DNL Google Ads] gera dinamicamente o título, a URL de exibição e a URL da página de aterrissagem para cada anúncio. Opcionalmente, é possível adicionar redirecionamentos e rastreamento ao nível de anúncio **[!UICONTROL Tracking Template]** em [!UICONTROL Tracking URL], o que substitui modelos de rastreamento em níveis superiores.

1. (Obrigatório quando você não inclui o domínio raiz e o idioma para o domínio na guia [!UICONTROL DSA Options] das configurações da campanha; opcional; caso contrário) [Criar destinos de pesquisa dinâmica](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create) para o grupo de anúncios. Opcionalmente, você pode sobrepor o lance de nível de grupo de anúncios com lances de nível de destino.

   Os destinos definem se a rede de publicidade usa todas ou um subconjunto das páginas do site para direcionar seus anúncios de pesquisa dinâmica. Para melhor rastrear o desempenho, configure sua campanha com um grupo de anúncios por público alvo de pesquisa dinâmica e inclua um grupo de anúncios que segmente todos os critérios.

1. Conforme necessário, [edite as configurações da campanha](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) para ajustar o orçamento da campanha e refinar o tráfego excluindo palavras-chave adicionais da campanha.
