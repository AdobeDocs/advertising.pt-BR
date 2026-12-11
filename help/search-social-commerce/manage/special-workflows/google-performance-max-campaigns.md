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
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '334'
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
