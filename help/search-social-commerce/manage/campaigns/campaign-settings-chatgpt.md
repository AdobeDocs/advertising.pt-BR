---
title: Configurações de campanha de [!DNL ChatGPT Ads]
description: Referencie as configurações de [!DNL ChatGPT Ads] campanhas.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '543'
ht-degree: 0%
---
# Configurações de campanha de [!DNL ChatGPT Ads]

*Anúncios em [!DNL ChatGPT] são um recurso piloto de[!DNL OpenAI]*

## Guia [!UICONTROL Basic Settings]

*Somente novas campanhas*

**[!UICONTROL Network]:** A rede de anúncios.

**[!UICONTROL Account]:** A conta da rede de publicidade.

**[!UICONTROL Campaign Type]:** Onde colocar anúncios: a única opção é *[!UICONTROL Standard]* para exibir anúncios em [!DNL ChatGPT].

## Guia [!UICONTROL Campaign Details]

**[!UICONTROL Campaign Name]:** Um nome de campanha exclusivo dentro da conta.

**[!UICONTROL Status]:** O status de exibição da campanha: *Ativa* ou *Pausada*. O padrão para novas campanhas de publicidade é *Ativo*.

**[!UICONTROL Objective]:** O objetivo da campanha: *[!UICONTROL Reach]*, *[!UICONTROL Clicks]* ou *[!UICONTROL Conversions]*. O objetivo determina as [opções de lances de grupo de anúncios](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md) disponíveis: a licitação CPC de destino é compatível com cliques e a licitação CPA de destino é compatível com conversões. O CPC de destino e a oferta de CPA de destino não estão disponíveis para campanhas de alcance. Você não pode alterar o objetivo depois de salvar a campanha.

**[!UICONTROL Billing Event]:** (Campanhas com o objetivo [!UICONTROL Conversions]) Se você é cobrado com base em *[!UICONTROL Impressions (CPM)]* ou *[!UICONTROL Clicks (CPC)]*. O padrão para novas campanhas é *[!UICONTROL Impressions (CPM)]*. O objetivo determina para que a campanha é otimizada; o evento de faturamento determina como você é cobrado.

**[!UICONTROL Conversion events]:** Eventos de conversão existentes para a conta a ser associada à campanha:

* Para uma nova campanha com o objetivo *[!UICONTROL Conversions]*, selecione exatamente um evento. Você não pode alterar o evento depois de salvar a campanha.

* Para campanhas com o objetivo *[!UICONTROL Clicks]* ou *[!UICONTROL Reach]*, você pode selecionar vários eventos.

Você pode [criar um evento de conversão](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md) de [!UICONTROL Goals] > [!UICONTROL Conversions] > [!UICONTROL ChatGPT Ads]. Para exibir o desempenho, [adicione métricas de conversão à exibição de campanha](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md).

**[!UICONTROL Location Targets]:** Localizações geográficas de usuários com suporte para incluir como destinos ou excluir da campanha. Por padrão, todos os locais compatíveis são direcionados.

* Para direcionar todos os locais, não selecione nenhum local.

* Para incluir um local e seus locais secundários, clique no círculo adjacente uma vez.

* Para excluir um local e seus locais secundários, clique no círculo adjacente duas vezes.

* Para expandir um local em seus subcomponentes (como regiões, territórios ou cidades), clique no nome do local.

* Para pesquisar um local, insira ou cole pelo menos os três primeiros caracteres do local no campo de entrada.

**[!UICONTROL Platform Targets]:** (Opcional) As plataformas de dispositivo nas quais os anúncios podem ser executados: *[!UICONTROL Android app]*, *[!UICONTROL Android web]*, *[!UICONTROL Desktop web]*, *[!UICONTROL iOS app]* e *[!UICONTROL iOS web]*. Por padrão, todas as plataformas são selecionadas. Para restringir o direcionamento, remova as plataformas que não deseja direcionar. Você deve direcionar pelo menos uma plataforma.

**[!UICONTROL Landing Page Suffix]:** (Opcional) Quaisquer parâmetros a serem anexados ao final das URLs de página de aterrissagem para rastrear informações. Exemplo: `param1=value1&param2=value2`.

**[!UICONTROL Include audience]:** (Opcional) [públicos-alvo personalizados](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) existentes da conta cujos usuários estão qualificados para ver anúncios na campanha. Somente públicos-alvo que estejam prontos e tenham pelo menos 25.000 usuários correspondentes podem ser selecionados. Os tamanhos do público são mostrados como intervalos, não contagens exatas.

**[!UICONTROL Exclude audience]:** (Opcional) [públicos-alvo personalizados](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create) existentes para a conta cujos usuários não devem ver anúncios na campanha. Somente os públicos-alvo prontos podem ser selecionados. Públicos-alvo prontos com menos de 25.000 usuários correspondentes podem ser excluídos, mesmo que não possam ser incluídos.

Os públicos-alvo que ainda estão processando, não têm usuários correspondentes ou que falharam no processamento não estão disponíveis para inclusão ou exclusão.

**[!UICONTROL Budget type]:** O tipo de orçamento da campanha: *[!UICONTROL Daily budget]* ou *[!UICONTROL Campaign total budget]*. Você não pode alterar o tipo de orçamento depois de salvar a campanha.

**[!UICONTROL Budget]:** O orçamento para o tipo de orçamento especificado, na moeda da conta. O mínimo é 25 para um orçamento diário ou 100 para um orçamento total de campanha.

<!-- **[!UICONTROL Start Date]:** -->

{{$include /help/_includes/start-date.md}}

<!-- **[!UICONTROL End Date]:** -->

{{$include /help/_includes/end-date.md}}

## Guia [!UICONTROL Campaign Tracking]

**[!UICONTROL Enable Tracking]:** Define se o rastreamento baseado em sufixo de página de aterrissagem deve ser habilitado a partir de [!UICONTROL Search, Social, & Commerce Tracking] para a campanha. As novas campanhas usam inicialmente a configuração de rastreamento da conta. Você pode alterar a configuração de uma campanha individual.

Para enviar dados de campanha para [!DNL Adobe Analytics], selecione também os conjuntos de relatórios na guia [[!UICONTROL Set up Adobe Analytics] nas configurações da conta](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#adobe-analytics).

>[!MORELIKETHIS]
>
>* [Gerenciar campanhas](campaign-manage.md)
>* [Criar um [!DNL ChatGPT Ads] pixel](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)
>* [Criar um [!DNL ChatGPT Ads] evento de conversão](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)
