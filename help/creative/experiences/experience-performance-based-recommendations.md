---
title: Recomendações baseadas em desempenho para anúncios padrão
description: Revise e baixe recomendações baseadas em desempenho no Adobe Advertising Creative, gere variações flexíveis de anúncios HTML5 e atribua novos anúncios às experiências.
feature: Creative Experiences
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f89723691b6140a47782006518a8d49f1598ca09
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 0%
---
# Recomendações baseadas em desempenho para anúncios padrão

*recurso do Beta*

O recurso **[!UICONTROL Recommendations]** fornece sugestões para alterar elementos de anúncios individuais, como títulos, CTAs e imagens de plano de fundo, em anúncios padrão usados em suas experiências. Revise as recomendações e seu impacto projetado nos KPIs (indicadores-chave de desempenho) e use o [!UICONTROL Ad Variations Generator] para criar novas variações de criações de exibição flexíveis qualificadas do HTML5.

O Recommendations ajuda você a decidir qual conteúdo de anúncio alterar. Eles não alteram automaticamente seus anúncios existentes nem substituem as [configurações de rotação de criação e otimização](experience-about.md#ad-serving-and-optimization) que determinam quais anúncios são veiculados.

>[!NOTE]
>
>O impacto projetado é uma estimativa, não uma garantia de melhor desempenho da campanha.

## Disponibilidade {#availability}

O recurso **[!UICONTROL Recommendations]** deve ser habilitado para a sua conta. A coluna **[!UICONTROL Recommendations]** está disponível nas exibições de cartão e tabela de **[!UICONTROL Experiences]** para usuários com acesso ao recurso, independentemente de o **[!UICONTROL Metrics]** estar ou não habilitado.

A geração de anúncios com base em recomendações está disponível para criações de exibição flexíveis do HTML5. Para uma experiência com direcionamento de árvore decisória, o pacote selecionado deve conter pelo menos um criativo flexível. Para uma experiência sem definição de metas da árvore de decisão, o criativo selecionado deve ser flexível.

Você pode revisar recomendações para outras criações padrão quando as recomendações estão disponíveis, mas não pode abrir o gerador baseado em recomendações para uma seleção que não contém criações flexíveis. As recomendações de anúncios dinâmicos não são suportadas no momento.

## Exibir recomendações {#view-recommendations}

1. No menu principal, clique em **[!UICONTROL Creative]** > **[!UICONTROL Experiences]**.

1. Na coluna **[!UICONTROL Recommendations]** da experiência, clique no ícone de informações.

   O resumo mostra o número total de recomendações, as contagens de **[!UICONTROL Addressed]** e **[!UICONTROL Open]** e até três conjuntos ou criações com as recomendações mais abertas.

1. Clique em **[!UICONTROL View all recommendations]**.

   A exibição de recomendações é aberta com a guia **[!UICONTROL Overall]** selecionada. Ela mostra contagens resumidas e o impacto do KPI projetado, seguidos de recomendações organizadas de acordo com a estrutura da experiência:

   * **Experiências com direcionamento de árvore decisória:** cada grupo **[!UICONTROL Target]** representa uma ramificação de direcionamento e contém linhas para seus pacotes criativos.

   * **Experiências sem definição de metas da árvore de decisão:** cada grupo **[!UICONTROL Tag]** representa uma marca de anúncio e contém linhas para seus elementos de criação.

1. Expanda um pacote ou linha criativa para analisar suas recomendações.

   Cada linha inclui a contagem de recomendações e métricas de desempenho, como impressões, cliques, CTR e conversões click-through e view-through. As recomendações incluem a alteração sugerida e o aumento projetado, que pode ser mostrado como um intervalo quando as criações afetadas têm valores de impacto diferentes.

1. (Opcional) Clique em **[!UICONTROL Show more]** ao lado de uma recomendação truncada para ler o texto completo. Clique em **[!UICONTROL Show less]** para recolhê-lo.

>[!NOTE]
>
>Quando uma experiência não tem nenhuma recomendação aberta, **[!UICONTROL View all recommendations]** está desabilitado. O resumo indica se as recomendações ainda não estão disponíveis ou se todas as recomendações foram abordadas.

## Baixar recomendações {#download-recommendations}

1. [Abra a exibição de recomendações](#view-recommendations).

1. Siga um destes procedimentos:

   * Para baixar recomendações na experiência, clique em **[!UICONTROL Download]** no cabeçalho.

   * Para baixar recomendações para uma ramificação de direcionamento ou tag de anúncio, clique no ícone de download desse grupo.

   As recomendações são baixadas como um arquivo CSV.

## Gerar variações de anúncios a partir de recomendações {#generate-variations}

### Abra o gerador {#open-generator}

1. [Abra a exibição de recomendações](#view-recommendations).

1. Ao lado do pacote aplicável ou do criativo, clique em **[!UICONTROL Apply Recommendations]**.

   O [!UICONTROL Ad Variations Generator] é aberto com o contexto criativo de origem. Para experiências com direcionamento de árvore de decisão, a sessão tem escopo para a ramificação e o pacote de direcionamento selecionados. Para experiências sem direcionamento de árvore decisória, ele tem como escopo a tag de anúncio selecionada e o criativo.

   >[!NOTE]
   >
   >Se **[!UICONTROL Apply Recommendations]** estiver desabilitado, mantenha o cursor sobre o botão para ver o motivo. A seleção pode não conter criações flexíveis ou os detalhes do target necessários para abrir o gerador podem estar indisponíveis. Um pacote pausado sozinho não impede que você gere variações.

### Select e aplicar recomendações {#apply-recommendations}

1. No painel **[!UICONTROL AI Assistant]**, clique em **[!UICONTROL Show me all the recommendations]** ou insira uma solicitação no campo de chat.

   Você também pode clicar em **[!UICONTROL Show me recommendations for specific creative]** para iniciar uma solicitação de criação individual.

1. Revise a lista de verificação de recomendação. Cada recomendação mostra o elemento de anúncio, a alteração sugerida, o impacto do KPI e os tamanhos afetados. As variações não em inglês incluem o idioma.

   As recomendações rotuladas **[!UICONTROL Out of scope]** estão visíveis, mas não podem ser selecionadas.

1. Revise as caixas de seleção selecionadas e desmarque as recomendações que você não deseja aplicar. As recomendações dentro do escopo em uma nova lista de verificação são selecionadas por padrão.

1. Clique em **[!UICONTROL Apply selected]**.

   As recomendações selecionadas são enviadas ao assistente de IA para gerar variações de anúncios. Revise os conceitos e as variações resultantes na tela.

1. (Opcional) Refine os resultados enviando solicitações de acompanhamento em bate-papo. Para referenciar um conceito ou variação específica, use a ação **[!UICONTROL Add to chat]**.

   Para controles gerais de tela e edição, consulte [Gerenciar anúncios padrão no Creative Studio](/help/creative/creative-studio/creative-studio-manage-standard-ads.md#generate-standard-ads). Em sessões baseadas em recomendações, você pode excluir um conceito, mas a ação **[!UICONTROL Delete]** não está disponível para variações individuais. Salvar também difere, conforme descrito abaixo.

### Fornecer feedback ou restaurar recomendações {#recommendation-feedback}

* Para marcar uma recomendação como útil, mantenha o cursor sobre a recomendação e clique no botão com miniaturas. Registra feedback; não gera nem ativa anúncios.

* Para ocultar uma recomendação, mantenha o cursor sobre a recomendação e clique no botão com miniaturas. A solicitação é enviada para o Assistente de IA.

* Se uma lista de verificação exibir recomendações ocultas com uma ação **[!UICONTROL Restore selected]**, como opção, selecione as recomendações a serem restauradas e clique em **[!UICONTROL Restore selected]**.

Depois de aplicar as recomendações ou enviar outra mensagem de chat, as listas de verificação anteriores se tornam somente leitura. Use a lista de verificação atual para selecionar recomendações.

## Salvar e atribuir os anúncios gerados {#save-and-assign}

>[!IMPORTANT]
>
>Salvar os anúncios gerados cria novos elementos criativos na biblioteca criativa. Ele não atribui automaticamente os novos elementos de criação ou pacotes à experiência. Conclua as etapas de atribuição e otimização aplicáveis abaixo antes de usar os novos anúncios na experiência do.

### Experiências com direcionamento de árvore de decisão {#save-targeted}

1. Quando estiver satisfeito com os conceitos gerados, clique em **[!UICONTROL Save Standard Ads]** no cabeçalho.

1. No diálogo **[!UICONTROL Save Standard Ads]**:

   * Revise o **[!UICONTROL Advertiser]** e **[!UICONTROL Creative Library]**. Eles são preenchidos previamente a partir do contexto de origem e não são editáveis.

   * Select os conceitos a serem salvos e desmarque os que não quiser salvar.

   * Para cada conceito selecionado, revise ou altere a **[!UICONTROL Bundle name]** à qual os novos elementos de criação estão anexados. Os nomes são pré-preenchidos usando o nome do pacote de origem seguido por `-recommendations-` e um contador. Cada conceito selecionado é salvo em seu pacote nomeado.

   * Revise ou altere cada URL de click-through de variação **[!UICONTROL Name]**, **[!UICONTROL Language]** e.

1. Clique em **[!UICONTROL Save Standard Ads]**.

   As criações e os pacotes são salvos na biblioteca criativa de origem e você retorna à experiência de origem. Para uma árvore de decisão publicada e em tempo real, a caixa de diálogo de atribuição e otimização do pacote da ramificação é aberta.

1. Se a caixa de diálogo de atribuição e otimização de pacote de ramificação for aberta:

   1. Na guia **[!UICONTROL Assign Bundles]**, marque a caixa de seleção ao lado de cada novo pacote a ser atribuído.

   1. (Opcional) Na guia **[!UICONTROL Creative optimisation]**, revise ou altere as [configurações de rotação e agendamento](experience-optimization-scheduling-targeting.md#rotation-settings).

   1. Clique em **[!UICONTROL Save]** para salvar as alterações na ramificação.

   Se a caixa de diálogo não abrir, [edite a experiência](experience-edit-targeting.md) para [atribuir os pacotes](experience-assign-creative-bundles.md) e [configurar a otimização e o agendamento](experience-optimization-scheduling-targeting.md). Siga as etapas aplicáveis de salvar e publicar para o editor que você está usando.

### Experiências sem direcionamento de árvore de decisão {#save-nontargeted}

1. Quando estiver satisfeito com os conceitos gerados, clique em **[!UICONTROL Save Standard Ads]** no cabeçalho.

1. No diálogo **[!UICONTROL Save Standard Ads]**:

   * Revise o **[!UICONTROL Advertiser]** e **[!UICONTROL Creative Library]**. Eles são preenchidos previamente a partir do contexto de origem e não são editáveis.

   * Select os conceitos a serem salvos e desmarque os que não quiser salvar.

   * Revise ou altere cada URL de click-through de variação **[!UICONTROL Name]**, **[!UICONTROL Language]** e.

1. Clique em **[!UICONTROL Save Standard Ads]**.

   As novas criações são salvas sem anexos de pacote na biblioteca de criação de origem e você retorna à tag de anúncio de origem.

1. [Atribua as novas criações à marca de anúncio](experience-tag-assign-creatives.md) e revise as [configurações de otimização criativa e agendamento](experience-optimization-scheduling-no-targeting.md).

>[!MORELIKETHIS]
>
>* [Sobre experiências no Advertising Creative](experience-about.md)
>* [Gerenciar anúncios padrão no Creative Studio](/help/creative/creative-studio/creative-studio-manage-standard-ads.md)
>* [Gerar variações de criações flexíveis do HTML5](/help/creative/creative-libraries/creative-generate-variations.md)
>* [Atribuir e cancelar atribuição de pacotes criativos a um nó final](experience-assign-creative-bundles.md)
>* [Atribuir criações a uma marca de anúncio para experiências sem direcionamento](experience-tag-assign-creatives.md)
