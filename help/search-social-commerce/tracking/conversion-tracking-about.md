---
title: Opções de rastreamento de conversão para o Search, Social e Commerce
description: Saiba mais sobre as opções de rastreamento de conversão para o Search, Social e Commerce.
exl-id: 263da6a4-8d72-4882-8784-290a3be6f8fa
feature: Search Tracking
TQID: 'https://experienceleague.adobe.com/Zv-ncIkpwqM24hoF9I2T8Er9Qf8R0j2fJSSk4jI7HSo'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 2206c6aa-b5c2-51b3-88e0-706d57048fe4
    internal-label: Search Tracking
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: ae9c98046013fddda4d90b2e1fc7f678049e56d6
workflow-type: tm+mt
source-wordcount: '904'
ht-degree: 0%
---
# Opções de rastreamento de conversão para o Search, Social e Commerce

Search, Social e Commerce podem usar dados de conversão que são rastreados das seguintes maneiras:

* **Conversões rastreadas pela Adobe Advertising:** o anunciante insere uma marca de rastreamento de conversão do Adobe Advertising em cada página de conversão. A tag envia os dados de conversão para um servidor de rastreamento. Você pode usar o pixel de terceiros herdado ou o pixel de terceiros mais recente. Consulte &quot;[Comparação de cada método de rastreamento de conversão](#conversion-tracking-comparison)&quot; e &quot;[Gerar e implementar uma marca de rastreamento de conversão do Adobe Advertising](/help/search-social-commerce/goals/conversions/conversion-tag-generate.md).&quot;

* **Conversões de Adobe Analytics:** o anunciante usa o rastreamento de Adobe Analytics para todas as conversões. Essa opção requer uma integração Adobe Advertising-Adobe Analytics. Consulte &quot;[rastreamento de conversão do Adobe Analytics](conversion-tracking-analytics.md)&quot; para obter mais informações.

* **[!DNL Google Analytics]conversões:** O anunciante usa a marca [!DNL Google Analytics] para rastrear todas as conversões. Consulte &quot;[[!DNL Google Ads] dados de conversão em Pesquisa, Social e Commerce](google-conversion-data.md)&quot; para obter mais informações sobre as conversões sincronizadas automaticamente.

* **[!DNL ChatGPT Ads]conversões:** O anunciante [cria e implementa um [!DNL ChatGPT Ads] pixel](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md) e [cria eventos de conversão](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md) para a conta de anúncio. [!DNL ChatGPT Ads] conversões rastreadas, conversões click-through e conversões view-through estão disponíveis na [[!UICONTROL Campaigns] visualização](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-view-about). Esta configuração é separada do [rastreamento baseado em sufixo de página de aterrissagem e [!DNL Analytics] relatórios](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#account-details).

* **Conversões rastreadas pelo anunciante:** (somente clientes Search, Social e Commerce) O anunciante fornece ao Search, Social e Commerce um arquivo de feed com qualquer combinação de dados de conversão online e offline. Consulte &quot;[Rastreamento de conversão usando um feed de ID EF](feed-efid.md)&quot; e &quot;[Rastreamento de conversão usando um feed de ID de transação](feed-transaction-id.md).&quot;

## Comparação de cada método de rastreamento de conversão {#conversion-tracking-comparison}

À medida que as políticas de cookies do navegador se tornam mais rigorosas, é importante entender seus recursos de rastreamento atuais e identificar suas melhores opções a longo prazo.

| Método de rastreamento | Descrição | Limitação | Benefícios | Recomendado? |
|----|----|----|----|----|
| Adobe Analytics | Anunciantes com o [Adobe Analytics para Advertising](https://experienceleague.adobe.com/docs/advertising/integrations/analytics/overview.html?lang=pt-BR) importam automaticamente seus eventos padrão e personalizados do [!DNL Analytics] para o Adobe Advertising para relatórios e otimização. | <ul><li>[!DNL Safari] permite somente uma retrospectiva de conversão de sete dias, que é redefinida em visitas repetidas ao site durante a janela de retrospectiva.</li><li> Espere limitações semelhantes em [!DNL Chrome] em 2024.</li></ul> | <ul><li>Integração perfeita com o [!DNL Analytics]</li> <li>Ver dados de pesquisa paga no Analysis Workspace [!DNL Analytics]</li><li>Benefícios além da pesquisa paga</li></ul> | Sim |
| Pixel herdado do Adobe Advertising | Os anunciantes adicionam imagem herdada do Adobe Advertising ou pixels do JavaScript às suas páginas de conversão. O pixel é acionado quando um usuário que clicou em um anúncio chega à página. Esse método depende de cookies de terceiros. | <ul><li>[!DNL Safari] bloqueia todo o controle de conversão usando este método.</li><li>Espere limitações semelhantes em [!DNL Chrome] em 2024.</li></ul> | O pixel já está implementado. No entanto, você ainda deve [implementar a marca de mapeamento ITP adicional](itp-conversion-mapping-tag.md).<br><br>Recomendação: alterne para o pixel primário. | Não |
| Adobe Advertising First-party Pixel | Os anunciantes fazem o seguinte: <ul><li>Implemente a biblioteca do JavaScript para o [Serviço da Adobe Experience Cloud ID (ECID)](https://experienceleague.adobe.com/docs/id-service/using/intro/overview.html?lang=pt-BR) em todo o site.</li><li>Adicione as [marcas JavaScript da Adobe Advertising com mapeamento ITP](itp-conversion-mapping-tag.md) a qualquer página que possa ser uma página de aterrissagem a partir de um clique de pesquisa (idealmente, em todas as páginas, já que as páginas de aterrissagem podem mudar com o tempo). A tag permite que o Adobe Advertising rastreie um evento de conversão que ocorre em uma página que converte números grandes em notação científica para a página inicial.</li><li>Adicione a marca de rastreamento de conversão v3[&#128279;](format-conversion-tag-jsv3.md) do Adobe Advertising JavaScript às páginas de conversão.</li></ul> | <ul><li>[!DNL Safari] permite somente uma retrospectiva de conversão de sete dias, que é redefinida em visitas repetidas ao site durante a janela de retrospectiva.</li><li>Espere limitações semelhantes em [!DNL Chrome] em 2022.</li></ul> | [!DNL Safari] rastreia conversões durante a retrospectiva de sete dias. Como a pesquisa é redefinida em visitas repetidas de site durante a janela de pesquisa, a limitação não afeta todos os usuários [!DNL Safari]. | Não |
| Feed EFID | As contas de pesquisa do anunciante são configuradas para gerar URLs de destino/URLs finais com IDs exclusivas (tokens) do Adobe Advertising. Quando um usuário clica em um anúncio, o Adobe Advertising cria uma ID exclusiva (`EFID`) e a exibe ao final da URL final. O sistema cliente do anunciante captura a EFID como um identificador exclusivo para conversões que resultam do clique e a envia para a Adobe Advertising em um feed de receita que inclui a EFID, a data da transação e a métrica de conversão. O Adobe Advertising usa EFID para corresponder a conversão ao clique original. | <ul><li>O anunciante deve ter uma maneira de capturar a EFID e enviar feeds automatizados para o Adobe Advertising diariamente.</li><li>As conversões podem ser rastreadas por até 180 dias (por Adobe Advertising) ou de acordo com os limites do sistema do anunciante.</li></ul> | <ul><li>Esse método usa dados de conversão primários, de modo que não é afetado pelas limitações de cookies de terceiros.</li><li>As conversões online e offline podem ser enviadas em um feed.</li><li>Não são necessárias alterações de código ou tags para o site.</li></ul> | Sim |
| Feed da ID de transação [feed de combinação] | Os anunciantes adicionam pixels do Adobe Advertising que incluem um parâmetro para uma ID de transação exclusiva (`ev_transid=&lt;transid&gt;`) às suas páginas da Web, e o Adobe Advertising captura a ID de transação exclusiva criada quando o pixel é acionado. O sistema cliente do anunciante também captura o [!UICONTROL Transaction ID] e envia ao Adobe Advertising um feed de receita para conversões offline com valores [!UICONTROL Transaction ID] correspondentes | <ul><li>Se o anunciante estiver usando o pixel herdado, que [!DNL Safari] impede o acionamento, a ID não é capturada para uso para dados offline.</li><li>O feed não é automatizado.</li></ul> | <ul><li>Se você implementar o pixel próprio, então [!UICONTROL Transaction ID] é capturado em [!DNL Safari].</li><li>Fornece rastreamento de eventos de conversão offline/aprovados.</li></ul> | Não |
| [!DNL Google] conversões | As conversões rastreadas com [!DNL Google Analytics] tags são importadas automaticamente para a Adobe Advertising por meio de uma conexão de API. Cada nome de conversão tem um prefixo `&quot;GGL_&quot;`. | <ul><li>[!DNL Google] normalmente não rastreia dados offline.</li><li>[!DNL Microsoft Advertising] conversões não estão incluídas.</li></ul> | [!DNL Google] usa aprendizado de máquina para extrapolar &quot;[conversões modeladas](https://support.google.com/google-ads/answer/10081327).&quot; | Não |

<!--
| [!DNL Microsoft Advertising] Conversions | Conversions tracked with [!DNL Microsoft Advertising] universal event tags (UET) are automatically imported to Adobe Advertising via an API connection. Each conversion name has a &quot;???&quot; prefix. | [!DNL Microsoft Advertising] typically doesn't track offline data. [!DNL Google] conversions aren't included. | ?? | No |
-->

>[!MORELIKETHIS]
>
>* [Sobre as marcas de rastreamento de conversão do Adobe Advertising](/help/search-social-commerce/tracking/conversion-tracking-advertising.md)
>* [Controle de conversão do Adobe Analytics](/help/search-social-commerce/tracking/conversion-tracking-analytics.md)
>* [Rastreamento de conversão usando um feed EF ID](/help/search-social-commerce/tracking/feed-efid.md)
>* [Rastreamento de conversão usando o feed de ID de transação](/help/search-social-commerce/tracking/feed-transaction-id.md)
