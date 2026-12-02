---
title: Criar um pixel de [!DNL ChatGPT Ads]
description: Saiba como criar um pixel para uma conta do [!DNL ChatGPT Ads] e copiar seu código de instalação.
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
source-wordcount: '230'
ht-degree: 0%
---
# Criar um pixel de [!DNL ChatGPT Ads]

*Anúncios em [!DNL ChatGPT] são um recurso piloto de[!DNL OpenAI]*

Um pixel [!DNL ChatGPT Ads] mede a atividade do site para uma conta [!DNL ChatGPT Ads]. Após criar e implementar o pixel, você pode usá-lo como fonte de dados para [eventos de conversão](conversion-event-chatgpt-create.md). Cada pixel é salvo para o anunciante selecionado e não pode ser compartilhado entre anunciantes.

Antes de começar, [conecte sua conta publicitária](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account) ao Search, Social e Commerce. A criação de um pixel requer permissão para editar conversões.

Para obter mais informações sobre como a medição de conversão funciona no [!DNL ChatGPT Ads] e como melhorar a qualidade da medição, consulte a [[!DNL ChatGPT Ads] documentação sobre medição de conversão](https://help.openai.com/en/articles/20001409-conversion-measurement).

1. No menu principal, clique em **[!UICONTROL Goals]>[!UICONTROL Conversions]**.

1. Clique na guia **[!UICONTROL ChatGPT Ads]**.

1. Na lista **[!UICONTROL ChatGPT ad account]**, selecione a conta.

1. Clique em **[!UICONTROL Pixel]** e depois em **[!UICONTROL Create pixel]** no canto superior direito.

1. Digite um **[!UICONTROL Pixel name]** com 3-30 caracteres.

1. Clique em **[!UICONTROL Create pixel]**.

1. Na caixa de diálogo **[!UICONTROL Copy Pixel Code]**, clique em ![Copiar código de pixel](/help/search-social-commerce/assets/clone-new.png "Copiar código de pixel ")**[!UICONTROL Copy pixel code]**&#x200B;ao lado do código.

   Para copiar o **[!UICONTROL Pixel ID]** separadamente, clique em ![Copiar ID de pixel](/help/search-social-commerce/assets/clone-new.png "Copiar ID de pixel ")**[!UICONTROL Copy pixel ID]**&#x200B;ao lado da ID.

1. Adicione o código copiado a cada página do site em que deseja medir a atividade e as conversões. Siga as [!DNL OpenAI] [instruções de medição de conversão](https://help.openai.com/en/articles/20001409-conversion-measurement) para implementar o pixel e os eventos que você deseja rastrear.

Em seguida, [crie um evento de conversão](conversion-event-chatgpt-create.md) que use o pixel como sua fonte de dados.

>[!MORELIKETHIS]
>
>* [Criar um [!DNL ChatGPT Ads] evento de conversão](conversion-event-chatgpt-create.md)
>* [[!DNL ChatGPT Ads] configurações da campanha](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
