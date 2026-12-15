---
title: Visão geral da inicialização e do gerenciamento de portfólios
description: Conheça a configuração inicial e as tarefas de gerenciamento contínuas para iniciar e otimizar portfólios.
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
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '786'
ht-degree: 0%
---
# Visão geral da inicialização e do gerenciamento de portfólios

O Adobe Advertising trabalha com cada anunciante para configurar os dados necessários para iniciar novos portfólios. Após o lançamento, a Equipe de conta, a equipe da agência ou o anunciante da Adobe monitoram os portfólios e ajustam seus componentes e configurações conforme necessário para atender às metas do anunciante. A responsabilidade por essas tarefas depende da service level agreement.

Iniciar um portfólio significa alterar seu status para otimizado para que o Search, Social e Commerce comece a otimizá-lo. As ações executadas dependem do tipo de portfólio e das estratégias de oferta de campanha; consulte &quot;[Sobre portfólios](portfolio-about.md#optimization-by-bid-strategy)&quot;.

Use o [fluxo de trabalho do ciclo de vida do portfólio](#portfolio-workflow) para configuração inicial e gerenciamento contínuo. Para obter orientações específicas para portfólios com otimização de nível de campanha e grupo de anúncios, consulte as [considerações sobre otimização](#campaign-ad-group-optimization).

## Fluxo de trabalho do ciclo de vida do Portfolio {#portfolio-workflow}

### Configuração e inicialização iniciais {#initial-setup}

Depois que os dados da campanha estiverem disponíveis no Adobe Advertising, use o fluxo de trabalho a seguir. Os tópicos vinculados fornecem instruções e requisitos detalhados.

1. Crie um objetivo comercial, a menos que você use um já existente. Consulte &quot;[Criar um objetivo](/help/search-social-commerce/goals/objectives/objective-create.md).&quot;

1. Crie o portfólio, atribua o objetivo e as campanhas e defina as configurações. Consulte &quot;[Criar um portfólio](portfolio-create.md)&quot; e &quot;[Configurações do Portfolio](portfolio-settings.md)&quot;.

   Para portfólios com otimização em nível de campanha e grupo de anúncios, revise também &quot;[Sobre portfólios](portfolio-about.md#conversion-data)&quot; para obter os requisitos de dados de conversão e as [considerações de inicialização](#launch-considerations) abaixo.

1. (Opcional; unidades de oferta elegíveis em portfólios herdados de nível de palavra-chave) Configurar restrições de oferta. Consulte &quot;[Gerenciar restrições](/help/search-social-commerce/goals/constraints-manage.md)&quot;.

1. Colete dados de cliques e receita e estabeleça uma linha de base de desempenho antes da otimização. Consulte &quot;[Estabelecer uma linha de base para o desempenho do portfólio](portfolio-establish-baseline.md).&quot;

1. Ajuste as configurações do portfólio se a análise da linha de base indicar que alterações são necessárias. Consulte &quot;[Editar um portfólio](portfolio-edit.md)&quot;.

1. Revise os requisitos de inicialização e altere o status do portfólio ativo para **[!UICONTROL Optimized]**. Consulte &quot;[Alterar o status de um portfólio](portfolio-change-status.md)&quot;.

### Gerenciamento contínuo {#ongoing-management}

Após o lançamento, continue avaliando os resultados e ajustando o portfólio conforme necessário:

* Monitore problemas de desempenho diariamente usando alertas personalizados. Revise o desempenho do portfólio, entidades de campanha incluídas e relatórios para avaliar tendências.

* Analise o desempenho e as simulações previstos pelo menos semanalmente e investigue diferenças significativas entre o desempenho real e o previsto.

* Ajuste o orçamento do portfólio, o objetivo, os parâmetros de modelagem e as unidades de oferta incluídas quando as metas comerciais ou as condições de mercado mudarem.

* Para portfólios de palavra-chave herdada elegíveis, revise e ajuste as restrições de lance conforme necessário.

* (Opcional) Use grupos de portfólios para exibir dados de desempenho combinados. Os grupos afetam somente os relatórios, não a otimização. Consulte &quot;[Gerenciar grupos de portfólio](portfolio-group-manage.md)&quot;.

Para monitorar a cadência, os relatórios e as orientações sobre como fazer essas alterações, consulte &quot;[Monitorando e gerenciando o desempenho do portfólio](portfolio-monitor-manage-performance.md).&quot;

#### Altere o status do portfólio conforme necessário {#manage-status}

Altere o status do portfólio para pausar ou retomar a modelagem e a otimização ou exclua um portfólio inativo quando não for mais necessário.

Para obter instruções, consulte &quot;[Alterar o status de um portfólio](portfolio-change-status.md)&quot;. Para obter as definições completas de status, consulte &quot;[Sobre portfólios](portfolio-about.md#portfolio-status)&quot;.

#### Entender quando as alterações entram em vigor {#execution-timing}

Para obter os tempos de execução de orçamento de campanha, ajuste de oferta e oferta, consulte &quot;[Ciclos de oferta automatizados para portfólios](portfolio-automated-bid-cycles.md).&quot;

## Considerações para portfólios com otimização de nível de campanha e grupo de anúncios {#campaign-ad-group-optimization}

As considerações de inicialização e teste a seguir complementam o fluxo de trabalho de [configuração inicial e inicialização](#initial-setup) e [gerenciamento contínuo](#ongoing-management) para portfólios com otimização de nível de campanha e grupo de anúncios. Para obter orientação sobre quando usar esses níveis de otimização, consulte &quot;[Sobre portfólios](portfolio-about.md#when-to-use)&quot;.

### Considerações sobre o lançamento {#launch-considerations}

Inicialmente, use uma estratégia de gasto diário com uma meta de gasto com base no gasto real recente e um multiplicador de orçamento de campanha de 1,5 a 2,0. Um multiplicador não é um limite difícil de gastos; use um valor menor se o mercado for volátil ou o orçamento não for flexível. Consulte &quot;[Sobre portfólios](portfolio-about.md#campaign-budgets)&quot; para saber como os limites de orçamento de campanha são calculados.

Na rede de anúncios, desative orçamentos compartilhados e estratégias de oferta compartilhada para campanhas atribuídas ao portfólio.

Antes de habilitar a otimização, siga &quot;[Estabelecer uma linha de base para o desempenho do portfólio](portfolio-establish-baseline.md)&quot;.

### Otimização de testes {#testing}

Use uma comparação de pré-teste e pós-teste para distinguir o efeito de uma alteração de estratégia de oferta do efeito da otimização de portfólio.

#### [!DNL Google Ads] {#testing-google}

1. Teste de alteração da estratégia de oferta da campanha do CPC para oferta inteligente fora dos portfólios.

1. Compare campanhas de lances inteligentes fora de portfólios com campanhas em portfólios com otimização de nível de campanha ou grupo de anúncios.

>[!IMPORTANT]
>
>Não use uma configuração de teste na qual as campanhas de controle e experimento compartilhem um orçamento ou alterar o orçamento de uma campanha altera ambos os orçamentos. O Search, Social e Commerce precisa gerenciar orçamentos de campanha independentemente para testar a otimização do portfólio.

#### [!DNL Microsoft Advertising] {#testing-microsoft}

Ao testar o upload de objetivos, compare o desempenho antes e depois de as campanhas começarem a otimizar para as métricas de objetivos carregadas. Meça as alterações no ROI e na taxa de conversão dessas métricas na rede de anúncios.

Evite períodos sazonais, grandes alterações de orçamento e alterações não relacionadas ao teste, para que a comparação isole o efeito do uso das métricas carregadas.

Para obter a configuração de carregamento de objetivo, consulte &quot;[Habilitar carregamento de objetivos para redes de anúncios](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)&quot;.

>[!MORELIKETHIS]
>
>* [Sobre portfólios](portfolio-about.md)
>* [Criar um portfólio](portfolio-create.md)
>* [Estabeleça uma linha de base para o desempenho do portfólio](portfolio-establish-baseline.md)
>* [Editar um portfólio](portfolio-edit.md)
>* [Alterar o status de um portfólio](portfolio-change-status.md)
>* [Monitoramento e gerenciamento do desempenho do portfólio](portfolio-monitor-manage-performance.md)
>* [Ciclos de oferta automatizados para portfólios](portfolio-automated-bid-cycles.md)
