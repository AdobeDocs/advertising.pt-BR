---
title: Sobre o [!DNL ChatGPT Ads] no DSP
description: Saiba mais sobre os anúncios de ChatGPT no DSP, incluindo qualificação, integração, rastreamento de Adobe Analytics, faturamento e gerenciamento de campanha.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 0%
---
# Sobre o [!DNL ChatGPT Ads] no DSP

*recurso do Beta*

Através da integração do DSP [!DNL Adobe] com o [!DNL OpenAI Ads], você pode executar [!DNL ChatGPT Ads] anúncios de cartões de chat, que aparecem dentro de [!DNL ChatGPT] conversas. Para esse recurso, a DSP cria uma conta de anúncio conversacional e compra mídia em nome de sua organização. Você não poderá acessar a conta de anúncio em ads.openai.com. Use este recurso para testar a mídia de IA sem estabelecer uma relação direta com [!DNL ChatGPT Ads].

Você gerenciará suas contas de anúncios conversacionais do [!DNL ChatGPT Ads], incluindo campanhas, grupos de anúncios e anúncios, separadamente das campanhas regulares do DSP, que são estruturadas de forma diferente. Você também [visualizará dados de desempenho de [!DNL ChatGPT Ads] campanhas, grupos de anúncios e anúncios](campaign-manage.md#campaign-views-about) separadamente de suas campanhas do DSP.

Em [!UICONTROL Conversational Ads], você também pode [criar pixels de rastreamento](conversion-pixel-create.md) e [eventos de conversão](conversion-event-create.md), [gerenciar públicos-alvo personalizados](audience-manage.md) e [exibir o histórico de alterações](change-history-view.md) para suas contas.

## Elegibilidade {#eligibility}

Os itens a seguir determinam a qualificação para esse recurso:

* **Clientes [!DNL Search, Social, & Commerce] existentes:** se seu anunciante já usa o [!DNL Search, Social, & Commerce], [crie e gerencie suas [!DNL ChatGPT Ads] campanhas no Search, Social e Commerce](/help/search-social-commerce/manage/campaigns/campaign-manage.md) em vez de no DSP.

* **Setores restritos:** anunciantes de todas as categorias podem criar contas de anúncios conversacionais. Categorias restritas, como serviços financeiros e assistência médica, exigem revisão adicional do [!DNL OpenAI] e são aprovadas caso a caso. A criação de conta não garante a entrega de anúncios.

Se o anunciante selecionado não estiver qualificado, as guias [!UICONTROL Accounts] e [!UICONTROL Campaigns] indicarão o motivo. Você ainda pode alternar para um anunciante diferente usando o seletor de anunciante.

Para usar o recurso, contate a equipe de conta do [!DNL Adobe] para iniciar o processo de integração.

## Rastreamento de [!DNL Adobe Analytics] para [!DNL ChatGPT Ads] {#analytics-tracking}

Com uma integração [!DNL Adobe Analytics for Advertising], você pode medir a atividade do site associada às suas campanhas do [!DNL ChatGPT Ads] em [!DNL Analytics]. O DSP envia as seguintes informações para [!DNL Analytics]: suas métricas de campanha agregadas (impressões, cliques e gastos com mídia) e rastreadores em nível de clique (incluindo o identificador exclusivo [ef_id] e os identificadores em nível de anúncio [ad ID, ad group ID, campaign ID e ad account ID]).

Peça à sua equipe de conta [!DNL Adobe] para confirmar que a integração do anunciante está configurada para receber dados de [!DNL ChatGPT Ads]. Para rastrear e reportar dados da campanha, você especificará os conjuntos de relatórios [!DNL Analytics] para cada conta [!DNL ChatGPT Ads] em vez de usar os conjuntos de relatórios já especificados para a integração [!DNL Analytics] do anunciante.

Ao criar ou editar uma conta, habilite o rastreamento e especifique o conjunto de relatórios nas [configurações da conta](account-manage.md#account-settings). Você também pode ativar ou desativar o rastreamento para campanhas individuais nas [configurações da campanha](campaign-manage.md#campaign-settings).

Esta configuração é diferente de criar um [!DNL OpenAI] [pixel de rastreamento](conversion-pixel-create.md) e [eventos de conversão](conversion-event-create.md).

## Faturamento {#billing}

Você é cobrado pelo uso de [!DNL ChatGPT Ads] no final do mês com suas outras faturas, usando a moeda de cobrança e o fuso horário de cobrança para sua conta da DSP (independentemente da [moeda e do fuso horário usados para a [!DNL ChatGPT Ads] conta](account-manage.md#account-settings)). Em caso de dúvidas sobre cobrança, contate a equipe de conta do [!DNL Adobe].

>[!MORELIKETHIS]
>
>* [Gerenciar [!DNL ChatGPT Ads] contas de anúncios conversacionais](account-manage.md)
>* [Gerenciar [!DNL ChatGPT Ads] campanhas de anúncios conversacionais, grupos de anúncios e anúncios](campaign-manage.md)
