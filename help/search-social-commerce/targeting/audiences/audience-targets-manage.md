---
title: Gerenciar metas de público-alvo para [!DNL Google Ads] e [!DNL Microsoft Advertising]
description: Saiba como gerenciar metas de público-alvo e seus ajustes de oferta para o Google Ads e o Microsoft Advertising.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: cab5e6126ed2f5a2a5a5e2c67a56f54f98363129
workflow-type: tm+mt
source-wordcount: '787'
ht-degree: 0%
---
# Gerenciar metas de público-alvo para [!DNL Google Ads] e [!DNL Microsoft Advertising]

*[!DNL Google Ads]e [!DNL Microsoft Advertising] contas apenas*

>[!NOTE]
>
>Os procedimentos desta página não se aplicam a [!DNL ChatGPT Ads]. Para direcionar públicos-alvo personalizados em uma campanha [!DNL ChatGPT Ads], selecione-os na configuração &quot;[!UICONTROL Include audience]&quot; nas [configurações da campanha](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), em vez de na exibição [!UICONTROL Targets].

[!DNL Google Ads] campanhas e grupos de anúncios, e [!DNL Microsoft Advertising] grupos de anúncios, podem direcionar [públicos-alvo](audience-manage.md) específicos da mesma rede de anúncios. A rede de anúncios determina o tamanho que um público-alvo deve ter para ser direcionado.

Uma meta de público-alvo associa um público-alvo existente a uma campanha ou grupo de anúncios. É possível editar o ajuste de oferta e o status das metas existentes.

>[!NOTE]
>
>[Exclusões de público](audience-exclusions.md) sempre substituem destinos.

## Sobre a exibição [!UICONTROL Targets] {#audience-targets-view-about}

A exibição [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Targets] lista os destinos de público-alvo na exibição filtrada para o anunciante selecionado.

A visualização dos dados requer a permissão [!UICONTROL View Audiences]. Criar, editar, alterar o status e excluir destinos requer a permissão [!UICONTROL Edit Audience Targets].

### Ações disponíveis

* [Configurar públicos-alvo](#audience-targets-create)

* [Editar ajustes e status da oferta de público-alvo](#audience-targets-edit)

* [Alterar o status ou excluir alvos de público](#audience-targets-status)

* [Copiar todos os dados nas linhas selecionadas para a área de transferência](#copy-to-clipboard)

## Configurar públicos-alvo {#audience-targets-create}

Criar destinos requer a permissão [!UICONTROL Edit Audience Targets].

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Targets]**.

1. Clique em **[!UICONTROL Create Target]**.

1. Em **[!UICONTROL Basic Settings]**, selecione a rede de publicidade e a conta.

1. Select um ou mais públicos-alvo da conta. Você pode pesquisar na lista.

   [!DNL Google Ads] públicos-alvo de correspondência do cliente estão disponíveis somente para campanhas de pesquisa e compras.

1. O Select deve ter pelo menos uma campanha ou grupo de anúncios para direcionar:

   * Para selecionar uma campanha, clique no círculo de seleção ao lado dela na coluna **[!UICONTROL Campaigns]**.

   * Para selecionar grupos de anúncios individuais, clique na seta ao lado de uma campanha para exibir a coluna **[!UICONTROL Adgroups]** e, em seguida, clique no círculo de seleção ao lado de cada grupo de anúncios aplicável.

   * Para localizar campanhas ou grupos de anúncios específicos, clique no ícone de filtro no cabeçalho da coluna aplicável e insira o texto de pesquisa.

   Suas seleções aparecem em **[!UICONTROL Included]** na área **[!UICONTROL Selection]**. Você pode selecionar campanhas e seus grupos de anúncios independentemente.

1. Clique em **[!UICONTROL Review and Save]**.

1. Revise as seleções. Para fazer alterações, clique em **[!UICONTROL Edit]** na seção aplicável.

1. Clique em **[!UICONTROL Create]**.

Para definir opcionalmente um ajuste de oferta após a criação dos destinos, [edite os destinos](#audience-targets-edit).

## Editar ajustes e status da oferta de público-alvo {#audience-targets-edit}

É possível editar um ou mais direcionamentos de público-alvo por vez. Suas alterações se aplicam a todos os alvos selecionados.

Você também pode editar o ajuste de oferta de um único target diretamente na tabela de dados clicando em seu valor na coluna **[!UICONTROL Bid Adjustment]**.

>[!NOTE]
>
>O Search, Social e Commerce otimiza automaticamente o modificador de oferta quando a campanha principal usa a estratégia de oferta CPC e está em um portfólio configurado para otimizar automaticamente os valores de ajuste de oferta para metas de público-alvo. Os modificadores de oferta para [!DNL Microsoft Advertising] públicos alvo de remarketing dinâmico não estão otimizados.

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Targets]**.

1. Marque a caixa de seleção ao lado de cada público alvo a ser editado.

   Para obter dicas sobre como selecionar várias linhas, consulte &quot;[Várias linhas do Select](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. Na barra de ferramentas de ações em massa, clique em **[!UICONTROL Edit]**.

1. Edite as [configurações do público-alvo](#audience-targets-edit-settings).

   Deixe um campo inalterado para reter o valor existente.

1. Clique em **[!UICONTROL Save]**.

## Alterar o status ou excluir alvos de público {#audience-targets-status}

Você pode pausar um público-alvo ativo para desativar a licitação para esse público-alvo e depois retomar a licitação ativando-o. Também é possível excluir destinos ativos ou pausados.

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Targets]**.

1. (Opcional) Filtre a lista para incluir públicos-alvo específicos.

1. Marque a caixa de seleção ao lado de cada target cujo status você deseja alterar.

1. Na barra de ferramentas de ações em massa, clique em uma das seguintes opções:

   * **[!UICONTROL Activate]** para ativar os destinos selecionados.

   * **[!UICONTROL Pause]** para pausar os destinos selecionados.

   * **[!UICONTROL Delete]** para excluir os destinos selecionados.

1. Na mensagem de confirmação, clique em **[!UICONTROL Confirm]**.

## Copiar todos os dados nas linhas selecionadas para a área de transferência {#copy-to-clipboard}

Copie as informações visíveis nas linhas selecionadas, de acordo com os filtros e colunas aplicados visíveis na exibição. As informações são salvas como valores separados por tabulação (TSV).

1. Select a caixa de seleção ao lado de cada linha cujos dados você deseja copiar.

1. Na barra de ferramentas de ações em massa, clique em **[!UICONTROL Copy]**.

## Configurações de direcionamento de público {#audience-targets-edit-settings}

*Públicos-alvo existentes*

**[!UICONTROL Bid Modifier]:** Como alterar o ajuste da oferta de público:

* *[!UICONTROL Set To]:* Substitua o ajuste de oferta existente pela porcentagem especificada.

* *[!UICONTROL Increase]:* Aumente o valor existente de acordo com a porcentagem especificada.

* *[!UICONTROL Decrease]:* Diminua o valor existente de acordo com a porcentagem especificada.

Para [!UICONTROL Increase] e [!UICONTROL Decrease], insira um valor não negativo.

Para um valor definido, 0% não ajusta a oferta. Outros valores compatíveis variam de -90% a 900%. Por exemplo, se a oferta no nível da palavra-chave for 1 USD e o ajuste de oferta do público-alvo for de 50%, a oferta desse público-alvo aumentará para 1,50 USD.

**[!UICONTROL Status]:** Select **[!UICONTROL Active]** para habilitar lances ou **[!UICONTROL Paused]** para desabilitar lances para o destino.

Quando você edita um único target, seu status atual é selecionado. Ao editar vários destinos, o campo mostra inicialmente **[!UICONTROL No change]**.

**[!UICONTROL Project Name]:** Um nome opcional para o trabalho de edição, disponível em **[!UICONTROL ADDITIONAL DETAILS]**. Um nome é gerado automaticamente, e você pode alterá-lo.

**[!UICONTROL Description]:** Uma descrição opcional do trabalho de edição, disponível em **[!UICONTROL ADDITIONAL DETAILS]**.

>[!MORELIKETHIS]
>
>* [Gerenciar públicos-alvo](audience-manage.md)
>* [Gerenciar exclusões de público-alvo para [!DNL Google Ads] e [!DNL Microsoft Advertising]](audience-exclusions.md)
