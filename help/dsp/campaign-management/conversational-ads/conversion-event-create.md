---
title: Criar um evento de conversão para [!DNL ChatGPT Ads]
description: Saiba como criar um evento de conversão baseado em pixels para rastrear ou otimizar as campanhas de ChatGPT Ads.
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
source-wordcount: '198'
ht-degree: 0%
---
# Criar um evento de conversão para [!DNL ChatGPT Ads]

*recurso do Beta*

Um evento de conversão define uma ação de site a ser medida para suas campanhas do [!DNL ChatGPT Ads]. Ao configurar uma [campanha](campaign-manage.md#campaign-settings), você pode selecionar eventos de conversão para definir quais ações do site contam como conversões para a campanha.

Antes de criar um evento, [crie um pixel de rastreamento](conversion-pixel-create.md) para a mesma conta de anúncio conversacional a ser usada como origem da atividade de conversão.

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu, clique em **[!UICONTROL Conversions]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. Clique na guia **[!UICONTROL Conversion Events]**.

1. Clique em **[!UICONTROL Create event]**.

1. Especifique as configurações do evento:

   * **[!UICONTROL Conversion name]:** Digite um nome de 1 a 30 caracteres. Esse nome aparece nos relatórios e na configuração da campanha.

   * **[!UICONTROL Data source]:** Select o pixel que envia o evento.

   * **[!UICONTROL Base event]:** Select a ação a ser monitorada, como *Pedido criado* ou *Lead criado*. Para especificar uma ação personalizada, selecione **[!UICONTROL Enter custom event]** e insira o **[!UICONTROL Custom event name]**. Use de 1 a 64 letras minúsculas, números, sublinhados (`_`) ou hifens (`-`). Um nome de evento personalizado não pode ser um nome de evento interno ou `custom`.

   * **[!UICONTROL Attribution window]:** Select *7 dias*, *14 dias* ou *30 dias* (o padrão).

1. Clique em **[!UICONTROL Create event]**.

>[!MORELIKETHIS]
>
>* [Sobre [!DNL ChatGPT Ads] no DSP](about.md)
>* [Criar um pixel de rastreamento](conversion-pixel-create.md)
>* [Gerenciar campanhas de anúncios conversacionais](campaign-manage.md)
