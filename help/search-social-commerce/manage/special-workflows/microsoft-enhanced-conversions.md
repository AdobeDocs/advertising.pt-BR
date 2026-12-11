---
title: Implementar [!DNL Microsoft Advertising] conversões aprimoradas para conversões offline
description: Saiba mais sobre o fluxo de trabalho para configurar conversões aprimoradas do [!DNL Microsoft Advertising] para conversões offline.
feature: Search Campaign Management, Conversions
exl-id: 44937db7-9e80-4a5d-85c7-5bd5febc3b96
TQID: 'https://experienceleague.adobe.com/GLFczqDqV8HE5hUZt8ORAlQMNy4OqQTtMdaHoYoN10U'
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
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '281'
ht-degree: 0%
---
# Implementar [!DNL Microsoft Advertising] conversões aprimoradas para conversões offline

*[!DNL Microsoft Advertising]somente contas*

[[!DNL Microsoft Advertising] as conversões aprimoradas](https://help.ads.microsoft.com/#apex/ads/en/60178) permitem mapear usuários para conversões offline usando seus dados de conversão primários. Use conversões aprimoradas em ambientes em que as IDs de clique não estão disponíveis, como para rastrear as vendas por telefone ou email resultantes de leads de sites.

No Search, Social e Commerce, você pode:

* [Exiba suas conversões aprimoradas existentes para conversões offline](/help/search-social-commerce/goals/conversions/conversion-metrics-manage.md) em [!UICONTROL Goals] > [!UICONTROL Conversions] na guia [!UICONTROL Other Networks].

  O Search, Social e Commerce sincroniza suas conversões aprimoradas existentes diariamente às 05:00 no fuso horário do anunciante.

* Faça upload de dados de conversão primários e offline para mapear para suas metas de conversão aprimoradas existentes.

* Inclua suas conversões aprimoradas como métricas nos relatórios e como métricas ponderadas nos objetivos de otimização.

Para usar esse recurso, conclua as etapas a seguir.

1. Siga todos os pré-requisitos na ajuda do [!DNL Microsoft Advertising] em &quot;[Conversões aprimoradas](https://help.ads.microsoft.com/#apex/ads/en/60178)&quot;.

1. [Configure uma meta de conversão aprimorada [!DNL Microsoft Advertising]](https://help.ads.microsoft.com/#apex/ads/en/60178).

1. Sempre que necessário, carregue dados primários, incluindo endereços de email com hash ou números de telefone, para atribuir à conversão de uma conta especificada. Você pode concluir esta etapa no [Search, Social e Commerce](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md) ou no [!DNL Microsoft Advertising].

   * Em Pesquisa, Social e Commerce, você pode baixar um modelo no formato [!DNL Microsoft Excel], inserir seus dados de conversão e salvar o arquivo localmente e, em seguida, carregar o arquivo editado.

     Todos os dados carregados são sincronizados em tempo real para [!DNL Microsoft Advertising].

   * Para obter mais informações sobre como carregar dados no [!DNL Microsoft Advertising], consulte a seção &quot;Configurar conversões aprimoradas para conversões offline&quot; na ajuda do [!DNL Microsoft Advertising] em &quot;[Conversões aprimoradas](https://help.ads.microsoft.com/#apex/ads/en/60178).&quot;

>[!MORELIKETHIS]
>
>* [Carregar dados de conversão offline para conversões aprimoradas](/help/search-social-commerce/goals/conversions/conversions-upload-offline-enhanced-conversions.md)
