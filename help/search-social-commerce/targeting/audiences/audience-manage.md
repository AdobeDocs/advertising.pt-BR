---
title: Gerenciar públicos
description: Saiba mais sobre a biblioteca de público-alvo e como gerenciar públicos-alvo com suporte do [!DNL Google Ads], [!DNL Microsoft Advertising] e [!DNL ChatGPT Ads].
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
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '928'
ht-degree: 0%
---
# Gerenciar públicos

Somente contas *[!DNL Google Ads], [!DNL Microsoft Advertising] e [!DNL ChatGPT Ads]*

Um público é um grupo de usuários que podem ser usados como um [alvo](audience-targets-manage.md) ou uma [exclusão](audience-exclusions.md) para campanhas e grupos de anúncios com suporte na mesma rede de anúncios. A rede de anúncios determina o tamanho que um público-alvo deve ter para ser direcionado.

Para [!DNL ChatGPT Ads], selecione os públicos a serem incluídos ou excluídos nas [configurações de campanha](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md), em vez das exibições [!UICONTROL Targets] e [!UICONTROL Exclusions].

## Sobre a exibição [!UICONTROL Library] {#audience-view-about}

A exibição [!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Library] lista os públicos do anunciante selecionado.

### Públicos-alvo por rede

Use o menu **[!UICONTROL Network]** para escolher os públicos-alvo a serem exibidos:

* **[!UICONTROL All Other Network]:** [!DNL Google Ads] e [!DNL Microsoft Advertising] públicos-alvo, incluindo:

  * **[!DNL Google Ads]:** públicos-alvo do cliente baseados em dados, no mercado e semelhantes.

  * **[!DNL Microsoft Advertising]:** Remarketing, remarketing dinâmico, personalizado, correspondência de cliente, no mercado e públicos semelhantes.

* **[!UICONTROL ChatGPT Ads]:** públicos-alvo da lista de clientes que pertencem a contas individuais do [!DNL ChatGPT Ads].

### Permissões necessárias

* **[!UICONTROL View Audiences]:** Exibir dados de público.

* **[!UICONTROL Edit Audience Library]:** Crie públicos, selecione linhas e exclua os públicos com suporte.

### Ações disponíveis

* [Criar um público-alvo personalizado  [!DNL ChatGPT Ads]  a partir de uma lista de clientes](#audience-chatgpt-create)

<!--
Restricted to internal beta users:

* [Create a customer match audience from a customer data list](#audience-customer-list-create)

* [Create a Google Ads audience from Adobe audiences](#audience-adobe-create)

* [Create a Microsoft Advertising dynamic remarketing audience](#audience-dynamic-create)

* [Update a customer match audience using a customer data list](#audience-customer-list-edit)

* [Edit a dynamic remarketing audience](#audience-dynamic-edit)
-->

* [Excluir um público de remarketing dinâmico](#audience-delete)

* [Copiar todos os dados nas linhas selecionadas para a área de transferência](#copy-to-clipboard)

## Fontes de dados de público {#audience-data-sources}

Você pode usar públicos-alvo com base nas seguintes fontes de dados:

* **Segmentos de público-alvo da Adobe:** anunciantes com contas Adobe Audience Manager ou Adobe Analytics aceitas podem usar [!DNL Google Ads] públicos-alvo de correspondência do cliente com base nos segmentos [!DNL Adobe] existentes.

  * Para anunciantes com contas do [!DNL Analytics] que também não têm o Audience Manager, os públicos-alvo usam IDs de usuário de [!DNL Analytics] segmentos compartilhados com o Adobe CX Enterprise.

  * Para anunciantes com contas do Audience Manager, os públicos-alvo usam IDs de usuário de segmentos do Audience Manager que têm Pesquisa, Social e Commerce como destino. Eles podem incluir [!DNL Analytics] segmentos publicados na Adobe CX Enterprise e segmentos criados usando a Biblioteca de público-alvo da Adobe CX Enterprise.

  A conta [!DNL Google Ads] deve ser [qualificada para correspondência de cliente](https://support.google.com/adspolicy/answer/6299717) e aceita para [segmentos de ID de usuário](https://support.google.com/google-ads/answer/9199250). A conta do anunciante em Search, Social e Commerce também deve ser configurada para permitir a criação de públicos-alvo de correspondência do cliente. Entre em contato com a equipe de conta da Adobe para ativar o recurso.

  [!DNL Adobe] dados de segmento e arquivos de sincronização de cookies para públicos com base em dados do cliente são sincronizados com [!DNL Google Ads] diariamente.

* **Listas de email do Adobe Campaign:** sua equipe de conta da Adobe pode ajudá-lo a configurar um fluxo de trabalho para criar e atualizar uma audiência de correspondência com o cliente [!DNL Google Ads] de uma lista de email no [!DNL Campaign]. O fluxo de trabalho está configurado em [!DNL Campaign], não na biblioteca de público-alvo. Consulte &quot;[Criar um público-alvo de correspondência do cliente a partir de uma lista de emails do Adobe Campaign](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/google-audience-from-campaign-email-list.md).&quot;

* **Listas de dados do cliente:** anunciantes com contas [!DNL Google Ads] ou [!DNL Microsoft Advertising] qualificadas podem usar audiences de correspondência de clientes com base em arquivos CSV que contêm identificadores primários de seus sistemas de CRM (relacionamento com o cliente). [!DNL ChatGPT Ads] contas oferecem suporte a [públicos-alvo personalizados criados a partir de listas de clientes CSV ou TXT](#audience-chatgpt-create).

* **Listas de remarketing dinâmicas:** anunciantes com contas do [!DNL Microsoft Advertising] podem usar públicos com base em usuários que interagiram recentemente com seus produtos, como visualizadores de produtos ou compradores anteriores. Esses públicos-alvo exigem a tag de rastreamento de conversão e público-alvo do JavaScript da rede de anúncios nas páginas da Web relevantes.

  Os públicos de remarketing dinâmicos podem ser usados com campanhas de compras nas redes de pesquisa e público-alvo para redirecionar usuários com anúncios de produtos e com campanhas de pesquisa para redirecionar usuários com anúncios de texto e anúncios de pesquisa dinâmicos.

  >[!NOTE]
  >
  >Os modificadores de oferta para públicos alvo de remarketing dinâmico não são otimizados em portfólios com a configuração [!UICONTROL Auto-optimize Bid Adjustment Values].

>[!NOTE]
>
>Para [!DNL Google Ads] e [!DNL Microsoft Advertising] públicos-alvo, o Search, Social e Commerce não armazena dados do cliente que você carrega ou dados do cliente de [!DNL Adobe] segmentos usados para criar ou editar um público-alvo.

## Criar um público-alvo personalizado de [!DNL ChatGPT Ads] a partir de uma lista de clientes {#audience-chatgpt-create}

*Anúncios em [!DNL ChatGPT] são um recurso piloto de[!DNL OpenAI]*

Crie um público-alvo personalizado a partir de uma lista de clientes para direcionar ou excluir pessoas em suas campanhas do [!DNL ChatGPT Ads]. A criação de uma audiência requer a permissão [!UICONTROL Edit Audience Library].

Você não pode editar um público-alvo de [!DNL ChatGPT Ads] depois de criá-lo. Para usar uma lista de clientes diferente, crie um novo público e atualize as [configurações da campanha](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md).

### Preparar o arquivo de público

Use um arquivo CSV ou TXT de até 500 MB. Os identificadores compatíveis incluem endereços de email e números de telefone brutos ou com hash SHA-256, além de IDs de publicidade brutas da Android (GAIDs).

* **CSV:** Inclua cabeçalhos que identifiquem os dados em cada coluna. Os cabeçalhos com suporte são `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` e `gaid`.

* **TXT:** Incluir um identificador por linha, sem uma linha de cabeçalho. Você selecionará o tipo de identificador ao fazer upload do arquivo.

### Fazer upload da lista e criar o público

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Library]**.

1. Select **[!UICONTROL ChatGPT Ads]** no menu **[!UICONTROL Network]**.

1. Clique em **[!UICONTROL Create Audience]**.

1. Em **[!UICONTROL Basic Settings]**, selecione [!DNL ChatGPT Ads] e a conta.

1. Em **[!UICONTROL Audience Details]**, insira um **[!UICONTROL Audience Name]** e um **[!UICONTROL Description]** opcional.

1. Leia as políticas de privacidade [!DNL Adobe] e [!DNL ChatGPT] vinculadas e marque a caixa de seleção para indicar que você concorda com os termos delas.

1. Para **[!UICONTROL Audience file]**, selecione o arquivo do seu dispositivo ou rede.

1. (Somente arquivos TXT) Select o **[!UICONTROL Identifier type]**: *[!UICONTROL Email]*, *[!UICONTROL Phone]*, *[!UICONTROL Android advertising ID (GAID)]*, *[!UICONTROL Hashed Email (SHA-256)]* ou *[!UICONTROL Hashed Phone (SHA-256)]*.

1. Clique em **[!UICONTROL Upload File]** e aguarde a conclusão do upload.

1. Clique em **[!UICONTROL Review and Save]**.

1. Revise as configurações. Para alterar uma configuração, clique em **[!UICONTROL Edit]** na seção aplicável.

1. Clique em **[!UICONTROL Create]**.

O processamento pode levar algum tempo. Na exibição [!UICONTROL Library], clique em **[!UICONTROL Refresh]** para atualizar os dados de público-alvo.

Após o processamento, selecione o público em **[!UICONTROL Include audience]** ou **[!UICONTROL Exclude audience]** nas [configurações da campanha](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md). O público-alvo deve pertencer à mesma conta da campanha e atender aos requisitos de qualificação para inclusão ou exclusão.

<!--
Restricted to internal beta users: audience creation and library editing.

## Create a customer match audience from a customer data list {#audience-customer-list-create}

*[!DNL Google Ads] and [!DNL Microsoft Advertising] accounts that are eligible for customer match only*

For [!DNL Microsoft Advertising], the file can include email addresses. For [!DNL Google Ads], the file can include email addresses, mailing addresses, telephone numbers, user IDs, or mobile device IDs.

Creating and editing library audiences requires the [!UICONTROL Edit Audience Library] permission in addition to internal beta access.

1. Prepare a CSV file with the customer data in the required format.

   First and last names, email addresses, and telephone numbers must be hashed using SHA-256. Follow the network's formatting requirements for the selected identifier type. See the [Google Ads formatting guidelines](https://support.google.com/google-ads/answer/7476159) or the [Microsoft Advertising instructions for preparing customer match lists](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu.

1. Click **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, select the ad network and account.

1. In **[!UICONTROL Data Source]**, select the customer-list option.

1. Enter the **[!UICONTROL Audience Name]** and select the **[!UICONTROL Data Upload Type]**:

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**, **[!UICONTROL User IDs]**, or **[!UICONTROL Mobile Device IDs]**.

     User ID lists are available only to eligible [!DNL Google Ads] advertisers in the U.S. who are opted in for user ID segments.

1. (Mobile device ID lists only) Select the **[!UICONTROL OS Type]** and enter the **[!UICONTROL App ID]**.

   For an Android app, use its package name in [!DNL Google Play], such as `com.example.game` from `https://play.google.com/store/apps/details?id=com.example.game`. For an iOS app, use its application ID from the [!DNL App Store], such as `id284882215`. Your development team can provide the ID.

1. In **[!UICONTROL Select File]**, select the CSV file from your device or network.

1. Select the check box to indicate that you agree with the [!DNL Adobe] and ad network privacy policies.

1. ([!DNL Google Ads]; optional) If you do business in the European Economic Area (EEA) or United Kingdom (UK) and have collected all required user consents, select the consent check box to send the consent status as **[!UICONTROL GRANTED]** for advertising and ad personalization.

   If you leave the check box unselected, the consent status is sent as **[!UICONTROL UNSPECIFIED]**. [!DNL Google Ads] ignores data for EEA and UK users with an unspecified consent status, which can cause data discrepancies and performance issues.

1. Click **[!UICONTROL Upload File]** and wait for the upload to finish.

1. Configure any remaining audience settings, including **[!UICONTROL Membership Days]** when available.

   Membership days specify how long a user's cookie stays in the audience. Use the length of time for which you expect the ad to remain relevant. Customer lists don't expire unless you enter a value.

1. Click **[!UICONTROL Review and Save]**.

1. Review the settings. To change a setting, click **[!UICONTROL Edit]** in the applicable section.

1. Click **[!UICONTROL Create]**.

The ad network may take up to 24 hours to process the file. See the [Google Ads documentation on customer match and its limitations](https://support.google.com/displayvideo/answer/9539301).

## Create Google Ads customer match audiences from Adobe audiences {#audience-adobe-create}

*Advertisers with an Adobe Advertising-Adobe Audience Manager or Adobe Advertising-Adobe Analytics integration only*

Each [!DNL Adobe] audience can be used for only one [!DNL Google Ads] audience. Each new audience has the same name as the original [!DNL Adobe] audience.

1. Complete the prerequisites:

   1. Ask an [!DNL Adobe] administrator or account manager to enable customer match audiences for the advertiser.

   1. Implement the [Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=pt-BR){target="_blank"} version 2.0 or higher.

   1. Deploy the following tag as high as possible on the advertiser's webpages from which the audience should be tracked:

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      Replace `Advertising_Cloud_UserID` with the advertiser's unique numeric user ID.

   1. Have an authorized user [configure synchronization with the advertiser's organization account in Adobe CX Enterprise](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md).

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu, and then click **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, select [!DNL Google Ads] and the account.

1. In **[!UICONTROL Data Source]**, select the Adobe audience option.

1. In **[!UICONTROL Adobe Audience]**, select one or more available segments. You can search the list.

   Segments already used for another [!DNL Google Ads] audience aren't available. If you select multiple segments, a separate audience is created for each segment.

1. Select the available customer list user ID option in **[!UICONTROL Audience Type]**.

1. Select the check box to indicate that you agree with the [!DNL Adobe] and ad network privacy policies.

1. Configure any remaining audience settings, including **[!UICONTROL Membership Days]** when available.

   Remarketing lists have a maximum duration of 540 days. Customer lists don't have a maximum duration; enter 10000 to indicate that the cookie never expires.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Create]**.

Search, Social, & Commerce automatically pushes a [!DNL Google] tracking URL back to each source segment so that [!DNL Google] can track the audience. [!DNL Google] may take up to 24 hours to process the audience.

>[!TIP]
>
>For real-time segmentation, use Audience Manager-created audiences. [!DNL Analytics] segments synced to Adobe CX Enterprise may have smaller populations because they're synced daily. Users who qualify for a segment may not be included until the next day.

## Create a Microsoft Advertising dynamic remarketing audience {#audience-dynamic-create}

You can create multiple dynamic remarketing audiences using the same tracking tag.

1. Implement the [Microsoft Advertising universal event tracking (UET) tag with the required product ID and page type parameters](https://help.ads.microsoft.com/#apex/ads/en/56910/1/#exp85) on the relevant webpages. Identify the tag's name.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu, and then click **[!UICONTROL Create Audience]**.

1. In **[!UICONTROL Basic Settings]**, select [!DNL Microsoft Advertising] and the account.

1. In **[!UICONTROL Data Source]**, select the dynamic remarketing list option.

1. Enter the **[!UICONTROL Audience Name]**.

1. In **[!UICONTROL Tag Name]**, select the UET tag on the webpages whose users comprise the audience.

1. In **[!UICONTROL Whom to add to your audience]**, select **[!UICONTROL General Visitors]**, **[!UICONTROL Product Searchers]**, **[!UICONTROL Product Viewers]**, **[!UICONTROL Past Buyers]**, or **[!UICONTROL Shopping Cart Abandoners]**.

1. Configure any remaining audience settings, including **[!UICONTROL Membership Days]** when available. For dynamic remarketing audiences, membership can range from 1-180 days.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Create]**.

Dynamic remarketing audiences are eligible for targeting once they include at least 300 users.

## Update a customer match audience using a customer data list {#audience-customer-list-edit}

You can update customer match audiences created from data files, but not [!DNL Google Ads] audiences created from [!DNL Adobe] audiences. You can add or delete members, or replace all existing members. You can't edit multiple library audiences at once.

1. Prepare a CSV file in the required format, using the same data type as the original list. For mobile device IDs, use the same app and operating system.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu.

1. Select the check box next to one audience, and then click **[!UICONTROL Edit]** in the bulk actions toolbar.

1. In **[!UICONTROL Select Action]**, select:

   * **[!UICONTROL Add]:** Add members from the uploaded file who aren't already in the audience.

   * **[!UICONTROL Delete]:** Remove members in the uploaded file from the audience.

   * **[!UICONTROL Replace]:** Replace all existing audience members with the uploaded data.

1. In **[!UICONTROL Select File]**, select the CSV file, accept the privacy policies, and configure the applicable consent setting.

1. Click **[!UICONTROL Upload File]** and wait for the upload to finish.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Update]**.

The ad network may take a while to process audience updates.

## Edit a dynamic remarketing audience {#audience-dynamic-edit}

You can change a [!DNL Microsoft Advertising] dynamic remarketing audience's name, UET tag, and visitor type. You can't change its membership duration or edit multiple library audiences at once.

1. In the main menu, click **[!UICONTROL Targeting] > [!UICONTROL Audiences]**, and then click the **[!UICONTROL Library]** tab.

1. Select **[!UICONTROL All Other Network]** from the **[!UICONTROL Network]** menu.

1. Select the check box next to one dynamic remarketing audience, and then click **[!UICONTROL Edit]** in the bulk actions toolbar.

1. Edit the **[!UICONTROL Audience Name]**, **[!UICONTROL Tag Name]**, or **[!UICONTROL Whom to add to your audience]**.

1. Click **[!UICONTROL Review and Save]**, review the settings, and then click **[!UICONTROL Update]**.
-->

## Excluir um público de remarketing dinâmico {#audience-delete}

Você pode excluir [!DNL Microsoft Advertising] públicos de remarketing dinâmicos, um de cada vez. Você não pode excluir outros tipos de público-alvo [!DNL Google Ads] ou [!DNL Microsoft Advertising] da biblioteca.

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** no menu **[!UICONTROL Network]**.

1. Marque a caixa de seleção ao lado de um público de remarketing dinâmico.

1. Na barra de ferramentas de ações em massa, clique em **[!UICONTROL Delete]**.

1. Na mensagem de confirmação, clique em **[!UICONTROL Confirm]**.

## Copiar todos os dados nas linhas selecionadas para a área de transferência {#copy-to-clipboard}

Copie as informações visíveis nas linhas selecionadas, de acordo com os filtros e colunas aplicados visíveis na exibição. As informações são salvas como valores separados por tabulação (TSV).

1. Select a caixa de seleção ao lado de cada linha cujos dados você deseja copiar.

1. Na barra de ferramentas de ações em massa, clique em **[!UICONTROL Copy]**.

>[!MORELIKETHIS]
>
>* [Gerenciar destinos de público-alvo para [!DNL Google Ads] e [!DNL Microsoft Advertising]](audience-targets-manage.md)
>* [Gerenciar exclusões de público-alvo para [!DNL Google Ads] e [!DNL Microsoft Advertising]](audience-exclusions.md)
