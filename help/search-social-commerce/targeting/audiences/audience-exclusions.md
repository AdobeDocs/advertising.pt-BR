---
title: Gerenciar exclusões de público para [!DNL Google Ads] e [!DNL Microsoft Advertising]
description: Saiba mais sobre as exclusões de público do Google Ads e do Microsoft Advertising, incluindo como excluir exclusões de Google Ads.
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
source-wordcount: '458'
ht-degree: 0%
---
# Gerenciar exclusões de público para [!DNL Google Ads] e [!DNL Microsoft Advertising]

*[!DNL Google Ads]e [!DNL Microsoft Advertising] contas apenas*

>[!NOTE]
>
>Os procedimentos desta página não se aplicam a [!DNL ChatGPT Ads]. Para excluir públicos-alvo personalizados de uma campanha [!DNL ChatGPT Ads], selecione-os na configuração &quot;[!UICONTROL Exclude audience]&quot; nas [configurações da campanha](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), em vez de na exibição [!UICONTROL Exclusions].

Uma exclusão de público-alvo impede que os anúncios em uma campanha ou grupo de anúncios sejam exibidos aos usuários em um [público-alvo](audience-manage.md) específico.

Não é possível editar uma exclusão de público-alvo existente nesta visualização.

Para contas do [!DNL Google Ads], você pode excluir qualquer tipo de público-alvo. Para contas do [!DNL Microsoft Advertising], você pode excluir somente públicos de remarketing dinâmicos.

>[!NOTE]
>
>As exclusões sempre substituem [públicos-alvo](audience-targets-manage.md).

## Sobre a exibição [!UICONTROL Exclusions] {#audience-exclusions-view-about}

A exibição [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Exclusions] lista as exclusões de público-alvo na exibição filtrada para o anunciante selecionado.

A visualização dos dados requer a permissão [!UICONTROL View Audiences]. Criar exclusões, selecionar linhas e excluir exclusões com suporte exigem a permissão [!UICONTROL Edit Audience Exclusions].

### Ações disponíveis

* [Configurar exclusões de público](#audience-exclusions-create)

* [Excluir exclusões de público](#audience-exclusions-delete)

* [Copiar todos os dados nas linhas selecionadas para a área de transferência](#copy-to-clipboard)

## Configurar exclusões de público {#audience-exclusions-create}

Criar exclusões requer a permissão [!UICONTROL Edit Audience Exclusions].

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Exclusions]**.

1. Clique em **[!UICONTROL Create Exclusion]**.

1. Em **[!UICONTROL Basic Settings]**, selecione a rede de publicidade e a conta.

1. Select um ou mais públicos-alvo da conta. Você pode pesquisar na lista.

   [!DNL Google Ads] públicos-alvo de correspondência do cliente estão disponíveis somente para campanhas de pesquisa e compras.

1. O Select deve incluir pelo menos uma campanha ou grupo de anúncios do qual excluir os públicos-alvo:

   * Para selecionar uma campanha, clique no círculo de seleção ao lado dela na coluna **[!UICONTROL Campaigns]**.

   * Para selecionar grupos de anúncios individuais, clique na seta ao lado de uma campanha para exibir a coluna **[!UICONTROL Adgroups]** e, em seguida, clique no círculo de seleção ao lado de cada grupo de anúncios aplicável.

   * Para localizar campanhas ou grupos de anúncios específicos, clique no ícone de filtro no cabeçalho da coluna aplicável e insira o texto de pesquisa.

   Suas seleções aparecem em **[!UICONTROL Excluded]** na área **[!UICONTROL Selection]**. Você pode selecionar campanhas e seus grupos de anúncios independentemente.

1. Clique em **[!UICONTROL Review and Save]**.

1. Revise as seleções. Para fazer alterações, clique em **[!UICONTROL Edit]** na seção aplicável.

1. Clique em **[!UICONTROL Create]**.

## Excluir exclusões de público {#audience-exclusions-delete}

*[!DNL Google Ads]exclusões somente*

Você pode excluir uma ou mais [!DNL Google Ads] exclusões de público-alvo. Não há suporte para a exclusão de [!DNL Microsoft Advertising] exclusões neste modo de exibição.

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Exclusions]**.

1. (Opcional) Filtre a lista para incluir exclusões específicas de público-alvo.

1. Select a caixa de seleção ao lado de cada exclusão de [!DNL Google Ads] a ser excluída. Não inclua exclusões de outra rede de anúncios na seleção.

   Para obter dicas sobre como selecionar várias linhas, consulte &quot;[Várias linhas do Select](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)&quot;.

1. Na barra de ferramentas de ações em massa, clique em **[!UICONTROL Delete]**.

1. Na mensagem de confirmação, clique em **[!UICONTROL Confirm]**.

## Copiar todos os dados nas linhas selecionadas para a área de transferência {#copy-to-clipboard}

Copie as informações visíveis nas linhas selecionadas, de acordo com os filtros e colunas aplicados visíveis na exibição. As informações são salvas como valores separados por tabulação (TSV).

1. Select a caixa de seleção ao lado de cada linha cujos dados você deseja copiar.

1. Na barra de ferramentas de ações em massa, clique em **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Gerenciar públicos-alvo](audience-manage.md)
>* [Gerenciar destinos de público-alvo para [!DNL Google Ads] e [!DNL Microsoft Advertising]](audience-targets-manage.md)
