---
title: (Nova interface) Alterar o status de um portfólio
description: Saiba como alterar o status de um portfólio ou excluir um ou mais portfólios inativos sem abrir as configurações do portfólio.
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 0%
---
# (Nova interface) Alterar o status de um portfólio

*recurso do Beta*

Você pode alterar rapidamente o [status do portfólio](/help/search-social-commerce/manage/portfolios/portfolio-about.md#portfolio-status) sem abrir as configurações completas do portfólio.

Para interromper a coleta de dados de custo/clique/impressão e dados de receita para as campanhas relevantes, exclua o portfólio. A exclusão de um portfólio o torna indisponível no Search, Social e Commerce.

Todas as alterações no status do portfólio são registradas no histórico de alterações do portfólio.

>[!NOTE]
>
>Você pode alterar o status de vários portfólios usando [bulksheets de portfólios](portfolio-bulksheets.md).

## Otimizar, ativar ou desativar um portfólio da exibição [!UICONTROL Portfolios]

1. No menu principal, clique em **[!UICONTROL Manage]>[!UICONTROL Portfolios]**.

1. Mantenha o cursor sobre a linha do portfólio e clique em ![Editar](/help/search-social-commerce/assets/edit.png "Editar") ao lado de [!UICONTROL Portfolio Status].

1. Alterar o status:

   * Para ativar um portfólio inativo ou otimizado, selecione **[!UICONTROL Active]**.

   * Para desativar um portfólio ativo ou otimizado, selecione **[!UICONTROL Inactive]**.

   * Para otimizar (iniciar) um portfólio ativo:

     1. Select **[!UICONTROL Optimized]**.

     1. Na mensagem de confirmação, clique em **[!UICONTROL Update]**.

     1. Se mensagens de confirmação adicionais forem exibidas, siga os prompts para aplicar a alteração.

     >[!NOTE]
     >
     >* Você pode alterar o status para otimizado somente se o portfólio já estiver ativo e contiver pelo menos uma campanha ativa com pelo menos um anúncio ativo e palavra-chave/posicionamento.
     >* Antes de alterar o status para otimizado, você deve implementar as tags de rastreamento de conversão nas páginas da Web do anunciante. Além disso, a prática recomendada é [executar uma análise de linha de base](portfolio-establish-baseline.md).
     >* Ao iniciar um novo portfólio, verifique se a data de início é hoje ou posterior.
     >* Evite alterar o portfólio na primeira semana após a otimização, mesmo que o desempenho seja volátil.
     >* Quando a Search, Social e Commerce começar a otimizar um portfólio, permita que ele gerencie todo o orçamento de campanha futura e (quando aplicável) as alterações de oferta (quando aplicável). Search, Social e Commerce substituirão todas as alterações feitas na rede de anúncios.
     >* Você pode definir lances manuais temporariamente para qualquer campanha CPC otimizada no portfólio, criando e publicando bulksheets de campanha. Quaisquer alterações de lance resultantes dos dados publicados são aplicáveis por um dia. Depois disso, o Search, Social e Commerce retoma a definição de ofertas de acordo com sua própria estratégia de otimização.

## Exclua um ou mais portfólios inativos da exibição [!UICONTROL Portfolios]

Você pode excluir apenas portfólios inativos. Se o portfólio estiver otimizado ou ativo, altere primeiro seu status para inativo antes de ter a opção de excluí-lo.

1. No menu principal, clique em **[!UICONTROL Manage]>[!UICONTROL Portfolios]**.

1. Siga um destes procedimentos:

   * Para excluir um único portfólio inativo:

     1. Mantenha o cursor sobre a linha do portfólio e clique em **[!UICONTROL ...]>[!UICONTROL Delete]**.

     1. Na mensagem de confirmação, clique em **[!UICONTROL Confirm]**.

   * Para excluir um ou mais portfólios inativos:

     1. Marque a caixa de seleção ao lado de cada portfólio inativo que você deseja excluir.

     1. Na barra de ferramentas de ações em massa, clique em ![Excluir](/help/search-social-commerce/assets/delete-new.png "Excluir").

     1. Na mensagem de confirmação, clique em **[!UICONTROL Confirm]**.

>[!MORELIKETHIS]
>
>* [Criar um portfólio](portfolio-create.md)
>* [(Nova interface do usuário) Editar um portfólio](portfolio-edit.md)
>* [Sobre portfólios](portfolio-about.md)
