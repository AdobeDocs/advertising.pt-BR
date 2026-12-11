---
title: Implementar campanhas de compras de [!DNL Google Ads]
description: Saiba mais sobre o fluxo de trabalho para configurar campanhas de compras do [!DNL Google Ads].
exl-id: d80370d9-534d-4854-b7d3-1384a84320ad
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/9xk2sCRBNJdRI1az99RyUkAlL-8P9s3OD70Htmnt4r8'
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
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '467'
ht-degree: 0%
---
# Implementar campanhas de compras de [!DNL Google Ads]

Os anúncios em campanhas de compras usam dados sobre produtos no feed de produto existente do [!DNL Google Merchant Center], em vez de palavras-chave, para decidir como e onde mostrar seus anúncios.

[!DNL Google Ads] campanhas podem direcionar [!DNL Google Shopping Network] usando [!UICONTROL Campaign Type] &quot;[!UICONTROL Shopping Network].&quot; As configurações das campanhas [!DNL Google Shopping] incluem uma prioridade ([!UICONTROL High], [!UICONTROL Medium] ou [!UICONTROL Low]). Como opção, você pode mostrar as informações do inventário local nos anúncios de compra usando uma configuração de nível de campanha.

Você pode controlar quais produtos são mostrados com seus anúncios de compras configurando *[grupos de produtos](/help/search-social-commerce/manage/product-groups-manage.md)* de vários níveis no nível do grupo de anúncios. Os grupos de produtos são baseados em quaisquer atributos de produto (categoria, tipo de produto, marca, condição, ID de produto e rótulos personalizados), e você pode criar até sete níveis de grupos de produtos para incluir ou excluir de lances, sem incluir &quot;[!UICONTROL All Products]&quot;. Você pode definir ofertas no nível mais baixo de grupos de produtos, usando a mesma oferta para todos os produtos correspondentes. Quando o mesmo produto é incluído em mais de uma campanha, o [!DNL Google Ads] usa a prioridade de nível de campanha primeiro para determinar qual campanha (e ofertas associadas) está qualificada para o leilão de anúncios. Quando todas as campanhas têm a mesma prioridade, a campanha com a maior oferta é qualificada.

## Etapas para configurar campanhas de compras do [!DNL Google Ads]

Você pode configurar campanhas de compras usando [modelos de feed de inventário](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md) para [!DNL Google Shopping] (interface herdada), com [bulksheets](/help/search-social-commerce/set-up/bulksheets/about.md) ou individualmente. As instruções a seguir incluem links para a criação de entidades individuais.

1. Configure sua conta do [!DNL Google Merchant Center] e preencha-a com dados do produto.

1. [Permitir que o Search, Social e Commerce baixem dados da [!DNL Google Merchant Center] conta](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account).

1. [Crie uma campanha](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create) com **[!UICONTROL Campaign Type]** definido como **[!UICONTROL Shopping Network]** na guia [!UICONTROL Basic Settings].

1. [Crie um grupo de anúncios](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create) na campanha e defina o padrão **[!UICONTROL Bid]** na guia [!UICONTROL Budget Options].

   Você pode substituir a oferta padrão para grupos de produtos individuais.

1. Criar grupos de produtos para o grupo de publicidade:

   1. [Criar um grupo de produtos &quot;[!UICONTROL All Products]&quot;](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products).

   1. (Opcional) [Criar grupos de produtos derivados](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child).

   >[!NOTE]
   >Você não precisa criar anúncios de compras. Mesmo que o grupo de anúncios não inclua entidades de anúncio, [!DNL Google Ads] ainda exibirá anúncios para os produtos.

1. (Opcional) Para rastrear cliques no anúncio, crie uma URL de rastreamento usando o [formato de modelo de rastreamento para anúncios de compras](/help/search-social-commerce/tracking/formats-click-tracking-google.md) e adicione-a a **[!UICONTROL Tracking Template]** nas configurações de conta, campanha ou grupo de produtos.

1. Monitore o desempenho [gerando relatórios](/help/search-social-commerce/reports/management/report-manage.md): o &quot;[[!UICONTROL AdWords Shopping Performance Report]](/help/search-social-commerce/reports/management/specialty/adwords-shopping-performance-report.md)&quot; e o &quot;[[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md).&quot;

1. Conforme necessário:

   1. [Edite as configurações da campanha](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit) para ajustar o orçamento da campanha.

      Se a campanha fizer parte de um portfólio, a configuração de portfólio &quot;[!UICONTROL Auto adjust campaign budget limits]&quot; permitirá que o Search, Social e Commerce otimize os orçamentos para todas as campanhas no portfólio.

   1. [Ajuste a oferta máxima para grupos de produtos existentes](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc), [exclua grupos de produtos](/help/search-social-commerce/manage/product-groups-manage.md#node-delete) para os quais não deseja mais criar anúncios ou adicione um [novo &quot;[!UICONTROL All Products]&quot; grupo de produtos](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products) ou [novos grupos de produtos filhos](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child) para criar anúncios para produtos adicionais.

>[!NOTE]
>
>* Consulte os campos obrigatórios para gerenciar campanhas e grupos de produtos do [!DNL Google Shopping] usando [bulksheets](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-google.md) e [modelos de feed de inventário](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-google-shopping.md) (interface herdada).
>* Para obter mais informações sobre [!DNL Google Shopping] campanhas, consulte a [[!DNL Google Ads] documentação](https://support.google.com/google-ads/answer/2454022).
