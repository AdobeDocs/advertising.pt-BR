---
title: Implementar [!DNL Google Ads] conversões aprimoradas para clientes potenciais
description: Saiba mais sobre o fluxo de trabalho para configurar conversões avançadas do [!DNL Google Ads] para clientes potenciais.
feature: Search Campaign Management, Conversions
exl-id: b708c9f2-2962-45d9-8780-4e96ef2ae8f7
TQID: 'https://experienceleague.adobe.com/yFJJ662wcsm2KLzCIpxXo6F8nPsklVItHMTBk1h6wHg'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '430'
ht-degree: 0%
---
# Implementar [!DNL Google Ads] conversões aprimoradas para clientes potenciais

*[!DNL Google Ads]somente contas*

[[!DNL Google Ads] as conversões aprimoradas para clientes potenciais](https://support.google.com/google-ads/answer/9888656) permitem mapear usuários para conversões offline usando seus dados de conversão primários. Use conversões aprimoradas para clientes potenciais em ambientes em que as IDs de clique não estão disponíveis, como para rastrear vendas por telefone ou email resultantes de clientes potenciais do site.

No Search, Social e Commerce, você pode:

* [Exibir suas conversões aprimoradas existentes de clientes potenciais](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md) em [!UICONTROL Goals] > [!UICONTROL Conversions] na guia [!UICONTROL Other Networks].

  O Search, Social e Commerce sincroniza suas conversões aprimoradas existentes para leads diariamente às 05:00 no fuso horário do anunciante.

* Criar conversões aprimoradas para clientes potenciais.

* Fazer upload de dados de conversão originais e offline para mapear para suas conversões aprimoradas de clientes potenciais.

* Inclua suas conversões aprimoradas para clientes potenciais como métricas nos relatórios e como métricas ponderadas nos objetivos de otimização.

Para usar esse recurso, conclua as etapas a seguir. As etapas para criar tags de rastreamento de conversão e criar ações de conversão podem, opcionalmente, ser revertidas.

1. Em [!DNL Google Ads], aceitar conversões aprimoradas para clientes potenciais:

   1. Abra as configurações de conversão da conta.

   1. A Select oferece a opção de conversões aprimoradas para clientes potenciais e aceita os termos de serviço.

   1. Select se deve usar uma marca [!DNL Google] ou [!DNL Google Tag Manager] para criar a marca de conversão.

1. Configure e implemente uma tag para rastrear a ação de conversão.

   Para obter instruções, consulte a ajuda do [!DNL Google Ads] para criar marcas para conversões aprimoradas de clientes potenciais [usando uma [!DNL Google] marca](https://support.google.com/google-ads/answer/11021502) ou [usando [!DNL Google Tag Manager]](https://support.google.com/google-ads/answer/11347292).

1. Crie uma ação de conversão para a conversão aprimorada de clientes potenciais no [Search, Social e Commerce](/help/search-social-commerce/goals/conversions/conversion-action-google-create.md) ou no [Google Ads](https://support.google.com/google-ads/answer/12216226).

   Se você criar a ação de conversão em Pesquisa, Social e Commerce, selecione **[!UICONTROL Create Conversion]** como **[!UICONTROL Setup Method]** e **[!UICONTROL Import conversion]** como **[!UICONTROL Type of conversions]**. Você pode criar ações de conversão para contas individuais do [!DNL Google Ads], não no nível de uma conta de gerente.

1. Sempre que necessário, carregue dados primários, incluindo endereços de email com hash ou números de telefone, para atribuir à conversão de uma conta especificada. Você pode concluir esta etapa no [Search, Social e Commerce](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md) ou usando o [!DNL Google Data Manager].

   * Em Pesquisa, Social e Commerce, você pode baixar um modelo no formato [!DNL Microsoft Excel], inserir seus dados de conversão e salvar o arquivo localmente e, em seguida, carregar o arquivo editado. O modelo inclui colunas para indicar se o usuário consentiu em fazer upload de dados para [!DNL Google] para fins de publicidade e personalização de anúncios.

     Todos os dados carregados são sincronizados em tempo real para [!DNL Google Ads].

   * Para obter mais informações sobre como carregar dados usando o [!DNL Google Data Manager], consulte &quot;[Sobre o Gerenciador de dados](https://support.google.com/google-ads/answer/14639041).&quot;

>[!MORELIKETHIS]
>
>* [Criar uma ação de conversão para uma [!DNL Google Ads] conversão aprimorada para clientes potenciais](/help/search-social-commerce/goals/conversions/conversion-action-google-create.md)
>* [Carregar dados de conversão offline para conversões aprimoradas](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)
