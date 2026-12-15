---
title: Estabeleça uma linha de base para o desempenho do portfólio
description: Saiba como avaliar dados históricos, cobertura de modelo e simulações antes de iniciar um portfólio.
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
source-wordcount: '656'
ht-degree: 0%
---
# Estabeleça uma linha de base para o desempenho do portfólio

Antes de iniciar um portfólio, você ou a Equipe de conta da Adobe devem estabelecer uma linha de base de desempenho. O Search, Social e Commerce usa dados históricos de custo e conversão para prever o desempenho, de modo que precisa de dados confiáveis suficientes para criar modelos e avaliar o potencial do portfólio em seu orçamento atual ou meta de desempenho.

1. Colete dados e comece a modelagem:

   * Confirme se o rastreamento de cliques e conversões está implementado e se as métricas do objetivo estão disponíveis. Consulte &quot;[Sobre o rastreamento do Search, Social e Commerce](/help/search-social-commerce/tracking/tracking-about.md)&quot;.

   * Defina o portfólio como **[!UICONTROL Active]** para modelar dados sem otimização. Consulte &quot;[Alterar o status de um portfólio](portfolio-change-status.md)&quot;.

   * Nas configurações do portfólio, use [!UICONTROL Start Modeling From] para selecionar a primeira data com dados completos, ou deixe em branco para iniciar a modelagem quando o portfólio se tornar ativo. Exclua datas com dados imprecisos ou incompletos, conforme necessário.

   * Permita tempo suficiente para coletar dados representativos. Para anunciantes que usam o rastreamento de conversão baseado em pixels do Adobe Advertising, colete dados por pelo menos 14 dias. Use pelo menos duas semanas de dados ao avaliar simulações antes do lançamento.

   Se você fornecer dados históricos de feed de receita para contas de rede de anúncios existentes, o Search, Social e Commerce recuperará dados históricos de cliques quando sincronizar com essas contas.

1. (Unidades de oferta CPC e eCPC) Avalie se unidades de oferta suficientes têm modelos de custo e receita:

   * [Cobertura do modelo de custo](/help/search-social-commerce/glossary.md#c-d) indica as unidades de oferta com exposição suficiente para criar modelos de custo.

   * [Cobertura do modelo de receita](/help/search-social-commerce/glossary.md#q-r) indica as unidades de oferta com modelos de receita.

   A cobertura apropriada depende do orçamento, do tamanho e da combinação de campanhas do portfólio; não há uma porcentagem mínima para cada portfólio. Por exemplo, um portfólio com um orçamento diário de 10.000 USD e apenas 10 unidades de oferta modeladas pode ser um candidato de lançamento ruim, a menos que contenha apenas termos de marca. Um portfólio com milhões de unidades de oferta, mas apenas 1% de cobertura de modelo de custo e 0,05% de cobertura de modelo de receita também pode precisar de mais exposição antes do lançamento.

   Revise as previsões de unidade de oferta individual e o desempenho histórico usando &quot;[Exibir detalhes de desempenho do portfólio](portfolio-details.md)&quot;.

1. (Unidades de oferta de CPC e eCPC) Investigue a cobertura inadequada do modelo:

   * *Baixa exposição:* dê impressões suficientes a palavras-chave relevantes e cliques em níveis de oferta representativos sem atingir repetidamente limites de orçamento de campanha. Aumente as ofertas gradualmente e monitore os resultados.

   * *Cobertura de modelo de baixo custo:* verifique se ofertas baixas ou um volume de mercado limitado estão impedindo a exposição. Revise as configurações de aprendizado e exposição a impressão zero do portfólio. Os controles atuais são [!UICONTROL Set Learning Budget] e [!UICONTROL Manually manage zero impression bid units]; sua aplicabilidade é diferente. Consulte &quot;[Sobre portfólios](portfolio-about.md#learning-and-exposure)&quot;.

   * *Cobertura de modelo de baixa receita:* se o portfólio tiver milhares de unidades de oferta que ainda estão sendo avaliadas, aguarde pelo menos mais uma semana antes de verificar novamente a cobertura. Se os orçamentos da campanha estiverem restringindo o tráfego, revise [!UICONTROL Automatically adjust campaign budget limits]. Se os lances forem muito baixos, analise as configurações de aprendizado e exposição.

   * *Possibilidade de receita baixa:* considere remover unidades de oferta ineficientes, adicionar unidades relevantes ou adicionar palavras-chave negativas. Consulte &quot;[Monitorar e gerenciar o desempenho do portfólio](portfolio-monitor-manage-performance.md#bid-unit-set)&quot;.

   O aprendizado e os ajustes de orçamento automáticos entram em vigor durante a otimização. Um portfólio ativo continua modelando dados sem otimizar ofertas ou orçamentos.

1. Monitore o desempenho real usando um &quot;[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)&quot;. Inclua todas as métricas de conversão no objetivo do portfólio.

1. Execute uma simulação personalizada usando as configurações atuais do portfólio para estimar o desempenho da linha de base no orçamento ou destino atual.

   Executar uma simulação personalizada requer a permissão [!UICONTROL Create Simulation]. Consulte &quot;[Executar e baixar simulações da [!UICONTROL Portfolios] exibição](portfolio-create-simulation.md#run-simulation).&quot;

   Compare as projeções com os resultados históricos e as expectativas do anunciante. Se o desempenho projetado for menor do que o esperado, investigue e resolva o problema antes do lançamento. Talvez seja necessário testar parâmetros diferentes em outra simulação e ajustar as configurações do portfólio.

1. (Vários portfólios ativos ou otimizados com o mesmo objetivo e moeda) Use o [!UICONTROL Spend Planner] para avaliar a distribuição do orçamento no conjunto de portfólios. Consulte &quot;[Usando o [!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md).&quot;

Quando a linha de base der suporte à estratégia planejada e o portfólio atender aos requisitos de inicialização, altere seu status para **[!UICONTROL Optimized]**. Consulte &quot;[Visão geral da inicialização e do gerenciamento de portfólios](portfolio-launch-manage.md#initial-setup).&quot;

>[!MORELIKETHIS]
>
>* [Sobre portfólios](portfolio-about.md)
>* [Visão geral da inicialização e do gerenciamento de portfólios](portfolio-launch-manage.md)
>* [configurações do Portfolio](portfolio-settings.md)
>* [Exibir detalhes de desempenho do portfólio](portfolio-details.md)
>* [Executar e baixar simulações da [!UICONTROL Portfolios] exibição](portfolio-create-simulation.md)
>* [Monitoramento e gerenciamento do desempenho do portfólio](portfolio-monitor-manage-performance.md)
