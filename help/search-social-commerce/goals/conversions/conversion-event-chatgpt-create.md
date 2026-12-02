---
title: Criar um evento de conversão de [!DNL ChatGPT Ads]
description: Saiba como criar um evento de conversão para uma conta do [!DNL ChatGPT Ads] e associá-lo a uma campanha.
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 0%
---
# Criar um evento de conversão de [!DNL ChatGPT Ads]

*Anúncios em [!DNL ChatGPT] são um recurso piloto de[!DNL OpenAI]*

Um evento de conversão define a ação que deseja medir, como uma compra ou um registro. Crie o evento para uma conta [!DNL ChatGPT Ads] e associe-o a uma campanha.

Antes de começar, [crie e implemente um pixel](conversion-pixel-chatgpt-create.md) para a conta. A criação de um evento de conversão requer permissão para editar conversões.

## Criar um evento de conversão

1. No menu principal, clique em **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Clique na guia **[!UICONTROL ChatGPT Ads]**.

1. Na lista **[!UICONTROL ChatGPT ad account]**, selecione a conta.

1. Clique em **[!UICONTROL Conversion Events]** e depois em **[!UICONTROL Create conversion event]** no canto superior direito.

1. Especifique as [configurações do evento de conversão](#conversion-event-settings).

1. Clique em **[!UICONTROL Create event]**.

A criação de um evento no Search, Social e Commerce não implementa o evento em seu site. Siga as [!DNL OpenAI] [instruções de medição de conversão](https://help.openai.com/en/articles/20001409-conversion-measurement) para enviar o evento correspondente do seu site.

## Configurações de evento de conversão {#conversion-event-settings}

**[!UICONTROL Conversion name]:** Um nome com 1-30 caracteres. O nome aparece em relatórios e configuração de campanha.

**[!UICONTROL Data source]:** O pixel que envia o evento. Select um pixel existente para a conta. Se não houver pixels disponíveis, [crie um pixel](conversion-pixel-chatgpt-create.md) primeiro.

**[!UICONTROL Base event]:** A ação a ser monitorada, como *[!UICONTROL Order created]* ou *[!UICONTROL Registration completed]*.

Para especificar um evento personalizado, selecione *[!UICONTROL Enter custom event]* e digite o nome do evento. Use de 1 a 64 letras minúsculas, números, sublinhados ou hifens. O nome não pode ser um nome de evento interno e deve corresponder ao evento personalizado enviado do seu site.

**[!UICONTROL Attribution window]:** O período usado para atribuir conversões para interações de anúncio: *[!UICONTROL 7 days]*, *[!UICONTROL 14 days]* ou *[!UICONTROL 30 days]*. O padrão é *[!UICONTROL 30 days]*.

## Associar o evento a uma campanha

Ao [criar ou editar uma campanha](/help/search-social-commerce/manage/campaigns/campaign-manage.md), selecione o evento em **[!UICONTROL Conversion events]**, na guia **[!UICONTROL Campaign Details]**.

* Para uma nova campanha com o objetivo *[!UICONTROL Conversions]*, selecione exatamente um evento. Você não pode alterar o evento depois de salvar a campanha.

* Para campanhas com o objetivo *[!UICONTROL Clicks]* ou *[!UICONTROL Reach]*, você pode selecionar vários eventos.

Para exibir o desempenho da conversão, [adicione as métricas de conversão à exibição da campanha](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

>[!MORELIKETHIS]
>
>* [Criar um [!DNL ChatGPT Ads] pixel](conversion-pixel-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] configurações da campanha](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
