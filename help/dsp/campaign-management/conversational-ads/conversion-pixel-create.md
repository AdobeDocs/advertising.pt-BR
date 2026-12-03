---
title: Criar um pixel de rastreamento para [!DNL ChatGPT Ads]
description: Saiba como criar um pixel de rastreamento e copiar seu código para medir a atividade do site para anúncios ChatGPT.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 0%
---
# Criar um pixel de rastreamento para [!DNL ChatGPT Ads]

*recurso do Beta*

Crie um pixel de rastreamento para enviar a atividade do site para [!DNL ChatGPT Ads]. Um pixel pertence a uma [conta de anúncio de conversação](account-manage.md) e não pode ser compartilhado entre contas. Após criar o pixel, [crie um evento de conversão que use o pixel](conversion-event-create.md). Cada campanha pode especificar eventos de conversão nos quais otimizar ou rastrear.

Esses pixels de rastreamento são gerenciados separadamente das métricas de conversão na visualização [!UICONTROL Settings] > [!UICONTROL Conversions] do DSP.

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu, clique em **[!UICONTROL Conversions]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. Clique na guia **[!UICONTROL Pixels]**.

1. Clique em **[!UICONTROL Create pixel]**.

1. Insira um **[!UICONTROL Pixel name]** de 3 a 30 caracteres.

1. Clique em **[!UICONTROL Create pixel]**.

1. Na caixa de diálogo **[!UICONTROL Copy pixel code]**, clique em **[!UICONTROL Copy pixel code]** para copiar o código.

   Você também pode clicar em **[!UICONTROL Copy pixel ID]** para copiar a ID separadamente.

1. Clique em **[!UICONTROL Done]**.

1. Adicione o código de pixel do para cada página do site na qual deseja medir a atividade.

Para obter informações sobre como implementar o pixel e enviar eventos, consulte a [!DNL OpenAI] [documentação de medição de conversão](https://help.openai.com/en/articles/20001409-conversion-measurement){target="_blank"}.

Em seguida, [crie um evento de conversão que use o pixel](conversion-event-create.md).

>[!MORELIKETHIS]
>
>* [Sobre [!DNL ChatGPT Ads] no DSP](about.md)
>* [Criar um evento de conversão](conversion-event-create.md)
>* [Gerenciar campanhas de anúncios conversacionais](campaign-manage.md)
