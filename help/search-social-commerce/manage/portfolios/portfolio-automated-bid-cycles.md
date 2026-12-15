---
title: Ciclos de ofertas automatizados para portfólios
description: Saiba quando ofertas, ajustes de oferta e orçamentos de campanha podem mudar para portfólios otimizados.
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '360'
ht-degree: 0%
---
# Ciclos de ofertas automatizados para portfólios

Search, Social e Commerce podem alterar ofertas e ajustes de oferta automatizados para campanhas CPC em portfólios otimizados nos seguintes horários. Todos os tempos estão no fuso horário do anunciante.

## Execução do ajuste de oferta e oferta {#bid-execution}

| Tempo de execução | Portfólios aplicáveis | Condições |
| --- | --- | --- |
| 00:00 (meia noite) | Todos os portfólios otimizados elegíveis | O ciclo regular de execução diária de lances é iniciado. |
| 07:00-11:00, por hora | Portfólios legíveis em nível de palavra-chave herdada com otimização intradiária habilitada | As alterações são feitas conforme necessário para unidades de oferta em [!DNL Google Ads] e [!DNL Microsoft Advertising] campanhas. |
| 12h (meio-dia) | Portfólios otimizados elegíveis | Quando o [!UICONTROL Automatically adjust campaign budget limits] está habilitado, as alterações na meta de gastos feitas até as 11h30 podem exigir alterações de orçamento e lance entre ciclos de execução regulares. Para portfólios com otimização intradiária, esse ciclo é ignorado quando não são necessárias alterações de oferta. |
| 13:00-17:00, por hora | Portfólios legíveis em nível de palavra-chave herdada com otimização intradiária habilitada | As alterações são feitas conforme necessário para unidades de oferta em [!DNL Google Ads] e [!DNL Microsoft Advertising] campanhas. |

Quando os ajustes automáticos de oferta de dispositivo, localização ou público-alvo estão ativados, os ajustes relevantes podem ser alterados nos mesmos tempos de execução.

>[!NOTE]
>
>Os ajustes de oferta e oferta não são alterados quando as tendências são estáveis e consistentes com as previsões ou quando as alterações não afetam a receita. Elas também não são alteradas quando o portfólio gasta mais de 20% devido a lances de impressão zero.

## Ajustes de orçamento de campanha {#budget-adjustments}

Quando [!UICONTROL Automatically adjust campaign budget limits] está habilitado, os ajustes de orçamento de campanha começam às 21:00, antes da execução normal de lances. Alterações no objetivo de gastos do portfólio entre ciclos de execução regular também podem exigir ajustes no orçamento da campanha ao meio-dia.

Para portfólios herdados de nível de palavra-chave com [!UICONTROL Enable Intraday Model And Optimize], as alterações necessárias nos orçamentos de campanha [!DNL Google Ads] e [!DNL Microsoft Advertising] são executadas na hora seguinte, em vez de esperar até o meio-dia. Por exemplo, uma alteração feita às 10h30 pode resultar em um ajuste de orçamento às 11h.

Os portfólios híbridos têm uma opção [!UICONTROL Enable Intraday Pacing] separada que ajusta os orçamentos da campanha várias vezes ao dia. Este não é o cronograma de execução de oferta intradiária herdado. Para aplicabilidade e uma visão geral de ambas as opções, consulte &quot;[Sobre portfólios](portfolio-about.md#intraday-bidding)&quot;.

Você pode revisar as alterações de oferta usando &quot;[Exibir o histórico de alterações e o histórico de alterações de oferta](portfolio-view-change-history.md) de um portfólio.&quot;

>[!MORELIKETHIS]
>
>* [Sobre portfólios](portfolio-about.md)
>* [configurações do Portfolio](portfolio-settings.md)
>* [Exibir o histórico de alterações e o histórico de alterações de lances de um portfólio](portfolio-view-change-history.md)
>* [Monitoramento e gerenciamento do desempenho do portfólio](portfolio-monitor-manage-performance.md)
