---
title: Sobre as tags de rastreamento de conversão do Adobe Advertising
description: Saiba mais sobre como usar as tags de rastreamento de conversão do Adobe Advertising.
exl-id: 8194d5eb-9a5d-4c4e-bb02-e578ffb84d18
feature: Search Tracking
TQID: 'https://experienceleague.adobe.com/SKNAm2olxXOI-qdf67XVYpo9GtQCpQO9acywqE7YTv0'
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
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: ae9c98046013fddda4d90b2e1fc7f678049e56d6
workflow-type: tm+mt
source-wordcount: '511'
ht-degree: 0%
---
# Sobre as tags de rastreamento de conversão do Adobe Advertising

O Adobe Advertising rastreia as conversões resultantes de cliques em anúncios usando as tags de rastreamento de conversão do Adobe Advertising inseridas nas páginas da Web que abrem quando ocorre um evento de conversão, como uma página de &quot;sucesso&quot;. As tags incluem informações incorporadas para enviar os dados da transação, juntamente com o cookie Adobe Advertising do usuário, a um servidor de rastreamento, do qual a transação é creditada ao clique ou impressão de anúncio apropriado (de acordo com as configurações de atribuição de conversão do anunciante).

Você pode [gerar tags de rastreamento de conversão](/help/search-social-commerce/goals/conversions/conversion-tag-generate.md) no Search, Social e Commerce ou usar tags na Adobe Experience Platform (anteriormente conhecida como Adobe Experience Platform Launch).

>[!NOTE]
>
>Se o usuário não tiver um cookie válido, a Adobe Advertising não relatará a conversão.

Para cada conjunto de métricas de conversão que você deseja rastrear, é necessário criar e implementar uma tag de conversão separada. Você pode gerar qualquer um dos seguintes tipos de tags de conversão.

* (Recomendado) Tags do JavaScript (Versão 3 ou Versão 2), que não estão visíveis nas páginas da Web.

* Marcas de imagem do HTML para exibir imagens transparentes (pixels) de 1 pixel x 1 pixel, que são invisíveis para os usuários finais, nas páginas da Web. Use tags de imagem somente quando a empresa tiver uma política contra o uso de tags da JavaScript.

Para obter mais informações sobre as diferenças entre os tipos de tags, consulte &quot;[Perguntas frequentes sobre tags de rastreamento de conversão da Advertising Cloud](/help/search-social-commerce/tracking/faqs-conversion-page-view-tracking-tags.md).&quot;

>[!NOTE]
>
>* Esse recurso não adiciona tags de imagem ou tags JavaScript às páginas da Web do anunciante. As tags devem ser adicionadas de acordo com o procedimento normal do anunciante para atualização de páginas da Web.
>* Considere quanto tempo leva para implementar as tags. Dependendo das políticas da empresa, a implementação pode levar semanas ou até meses.

## Recursos das tags de rastreamento de conversão do Adobe Advertising

O pixel de rastreamento de conversão permite que o Adobe Advertising faça o seguinte:

* Rastreie e relate os dados de conversão no nível de palavra-chave para campanhas de pesquisa.

* Rastreie e relate os dados de conversão no nível de anúncio (criativo) em todos os canais de marketing (pesquisa e exibição pagas), o que pode facilitar o teste criativo.

* Rastreie e relate os dados de conversão no nível da transação em todos os canais de marketing.

* Mostre como suas conversões são distribuídas em seus diferentes canais de marketing para que você possa ver qual é mais eficaz.

* Relate e otimize em diferentes níveis de atribuição (como atribuir conversões ao último evento relacionado ou ponderar todos os eventos uniformemente).

* Forneça visibilidade sobre as assistências a cliques (palavras-chave de pesquisa ou disposições que contribuíram para um funnel de conversão) e assistências de canal (eventos de usuário que contribuíram para um funnel de conversão, possivelmente em vários canais de marketing).

* Forneça visibilidade sobre a distribuição geográfica e os domínios de referência do tráfego e das conversões do site para que você possa refinar o direcionamento geográfico e de site.

* Analise as tendências diárias ou intradiárias, que podem ser usadas para melhorar as taxas de conversão.

>[!MORELIKETHIS]
>
>* [Opções de rastreamento de conversão](conversion-tracking-about.md)
>* [Gerar e implementar uma marca de conversão do Adobe Advertising](/help/search-social-commerce/goals/conversions/conversion-tag-generate.md)
>* [Formato das marcas de rastreamento de conversão do JavaScript versão 3](format-conversion-tag-jsv3.md)
>* [Formato das marcas de rastreamento de conversão do JavaScript versão 2](format-conversion-tag-jsv2.md)
>* [Formato das marcas de rastreamento de conversão de imagem](format-conversion-tag-image.md)
>* [Perguntas frequentes sobre tags de rastreamento de conversão e exibição de página](faqs-conversion-page-view-tracking-tags.md)
>* [A marca de mapeamento de conversão do Adobe Advertising JavaScript](/help/search-social-commerce/tracking/itp-conversion-mapping-tag.md)
