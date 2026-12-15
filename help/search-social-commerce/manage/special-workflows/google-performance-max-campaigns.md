---
title: Implementar campanhas de desempenho máximo de [!DNL Google Ads]
description: Saiba mais sobre o fluxo de trabalho para configurar campanhas de desempenho máximo do [!DNL Google Ads].
exl-id: 4208774c-e4dd-499d-987e-933fe073c04f
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2vNnyo0W66ZuIZ3cY1nlSYWTjEPOiNXkc-ppbuxNMnI'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: e8b0ea68e69738457b4cd7b7384209ff92216736
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# Implementar campanhas de desempenho máximo de [!DNL Google Ads]

Em [!DNL Google Ads] campanhas de desempenho máximo, você não configura grupos de anúncios, anúncios ou palavras-chave. Em vez disso, nas configurações da campanha, você especifica um ou mais grupos de ativos, que incluem títulos, descrições e imagens, logotipos e [!DNL YouTube videos] carregados. O [!DNL Google Ads] combina automaticamente os ativos para veicular anúncios com base no canal (como [!DNL YouTube], [!DNL Gmail] ou [!DNL Search]).

Você pode visualizar suas campanhas de desempenho máximo existentes, com dados de desempenho no formato de tabela e gráfico de tendências, na exibição [!UICONTROL Manage] > [!UICONTROL Campaigns]. Os dados de desempenho no nível de campanha também estão disponíveis nos relatórios e no Adobe Analytics (para anunciantes com uma [integração com o Analytics](/help/integrations/analytics/overview.md)). Os dados de desempenho do grupo de ativos estão disponíveis em &quot;[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)&quot;. Para exibir dados de desempenho para campanhas de desempenho máximo em [!DNL Analytics], a campanha deve usar o [código de rastreamento de ID do AMO atualizado](https://experienceleague.adobe.com/pt-br/docs/analytics/components/dimensions/amo-id#dimension-items) (que rastreia a ID da campanha e a ID do grupo de anúncios).

>[!NOTE]
>
>* Você pode carregar imagens e logotipos ou selecioná-los no [!UICONTROL Asset Library]. Os links para feeds de produto do [!DNL Google Merchant Center] não são suportados.
>* Somente as configurações necessárias estão disponíveis. Para configurações opcionais, faça logon no editor [!DNL Google Ads].
>* Não há suporte disponível para a listagem de grupos. Para gerenciar e exibir dados de grupos de listagem, faça logon no editor do [!DNL Google Ads].

## Etapas para configurar campanhas de desempenho máximo de [!DNL Google Ads]

Você pode configurar campanhas de desempenho máximo individualmente na exibição [!UICONTROL Manage] > [!UICONTROL Campaigns].

1. [Crie uma campanha](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) com **[!UICONTROL Campaign Type]** definido como **[!UICONTROL Performance Max]** na guia [!UICONTROL Basic Settings].

   Especifique as configurações nas guias [!UICONTROL Campaign Details], [!UICONTROL Budget Options], [!UICONTROL Campaign Targeting] e [!UICONTROL URL Options]. Na guia [!UICONTROL Additional Campaign Information], opcionalmente insira **[!UICONTROL Negative Keywords]**, insira **[!UICONTROL Negative Websites]** e/ou substitua as opções **[!UICONTROL Campaign Tracking]**.

1. Na seção [!UICONTROL Asset Groups] das configurações da campanha, crie grupos de ativos e especifique ativos para a campanha:

   1. Especifique as configurações para o primeiro grupo de ativos, incluindo imagens, logotipos e vídeos [!DNL YouTube] opcionais. Você pode carregar imagens e logotipos ou selecioná-los no [!UICONTROL Asset Library]; para vídeos, você pode inserir URLs ou selecionar vídeos no [!UICONTROL Asset Library].

      Consulte [descrições das configurações do grupo de ativos](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md) para entender os requisitos e as especificações.

   1. Adicione grupos de ativos adicionais, conforme necessário.

1. Clique em **[!UICONTROL Review and Save]**, revise as configurações e clique em **[!UICONTROL Create]**.

1. (Opcional) Adicione a campanha a um portfólio híbrido para otimização.

## Práticas recomendadas

* Organize cada grupo de ativos em torno de um tema comum, como uma categoria de produto ou tipo de serviço. Você pode combinar ativos no mesmo grupo para criar um anúncio, portanto, certifique-se de que eles trabalhem juntos. Forneça uma variedade de ativos de texto, imagem e vídeo de alta qualidade para suportar mais formatos de anúncio e inventário. Consulte a ajuda do [!DNL Google Ads] &quot;[Como os grupos de ativos funcionam](https://support.google.com/google-ads/answer/10724748?hl=en)&quot;.

* Execute novas campanhas por pelo menos seis semanas para conceder ao [!DNL Google Ads] tempo de aprendizado de máquina para coletar dados e otimizar o desempenho antes de avaliar os resultados. Evite alterações frequentes nos orçamentos, nas estratégias de oferta ou no status da campanha durante esse período de aprendizado inicial. Consulte a [!DNL Google Ads] ajuda &quot;[Dicas de otimização para a campanha Desempenho máximo para todos os tipos de empresa](https://support.google.com/google-ads/answer/11385582?hl=en).&quot;

## Interação com campanhas de pesquisa

As campanhas de desempenho máximo complementam as campanhas de pesquisa baseadas em palavras-chave. [!DNL Google Ads] determina qual anúncio elegível serve quando várias campanhas na mesma conta podem corresponder a uma pesquisa:

* Uma palavra-chave elegível de correspondência exata idêntica ao termo de pesquisa tem prioridade sobre as campanhas com máximo de desempenho. Esta não é uma preferência geral por palavras-chave de pesquisa de todos os tipos de correspondência.

* Palavras-chave de correspondência ampla e frase idêntica e temas de pesquisa máxima de desempenho têm o próximo nível de prioridade. Para candidatos que não são idênticos ao termo de pesquisa, [!DNL Google Ads] considera a relevância. Quando os candidatos têm a mesma prioridade, o anúncio com a classificação de anúncio mais alta é priorizado.

* Para pesquisas qualificadas para correspondência de termos de pesquisa [!DNL AI Max] e desempenho máximo, [!DNL Google Ads] usa a classificação de anúncio para selecionar o anúncio a ser veiculado.

Essas preferências dependem da qualificação. Restrições de orçamento, direcionamento, baixo volume de pesquisa ou anúncios ou páginas de aterrissagem desaprovados podem impedir que uma campanha de pesquisa seja veiculada. As preferências também não se aplicam aos formatos de anúncios de compra.

Para obter detalhes e exceções, consulte a ajuda do [!DNL Google Ads] &quot;[Sobre a priorização de grupos de anúncios e de ativos em uma conta do Google Ads](https://support.google.com/google-ads/answer/2756257?hl=en)&quot; e &quot;[Perguntas frequentes sobre o AI Max para campanhas de Pesquisa](https://support.google.com/google-ads/answer/15913066?hl=en).&quot;

## Desempenho máximo para metas de viagem em [!DNL Google Ads]

O [!DNL Google Ads] também oferece desempenho máximo para metas de viagem para ajudar os hotéis a direcionar reservas em seus canais de publicidade. Essas campanhas usam grupos de ativos específicos da propriedade e podem sugerir imagens, títulos, descrições e URLs dos dados do hotel. Você pode criar listas de propriedades em [!DNL Google Ads] ou vincular uma conta existente do [!DNL Hotel Center], e usar relatórios específicos de propriedade para avaliar o desempenho de cada hotel. Configurar campanhas de meta de viagem diretamente em [!DNL Google Ads]. Para obter configuração e relatórios específicos de propriedade, consulte a [!DNL Google Ads] ajuda &quot;[Sobre o Desempenho Máximo para metas de viagem](https://support.google.com/google-ads/answer/12200336?hl=en)&quot; e &quot;[Sobre metas de viagem de integração](https://support.google.com/google-ads/answer/12415140?hl=en).&quot;
