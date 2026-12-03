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
source-git-commit: 939c2d3f0d6f9230313d7f68423a05bb39512c08
workflow-type: tm+mt
source-wordcount: '2151'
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

* **[!UICONTROL Edit Audience Library]:** Crie e edite públicos com suporte, selecione linhas e exclua públicos com suporte.

### Ações disponíveis

* [Criar um público-alvo personalizado  [!DNL ChatGPT Ads]  a partir de uma lista de clientes](#audience-chatgpt-create)

* [Criar um público-alvo de correspondência do cliente a partir de uma lista de dados do cliente](#audience-customer-list-create)

* [Criar um [!DNL Google Ads] público-alvo de [!DNL Adobe] públicos-alvo](#audience-adobe-create)

* [Criar um público de remarketing dinâmico do Microsoft Advertising](#audience-dynamic-create)

* [Atualizar um público-alvo de correspondência do cliente usando uma lista de dados do cliente](#audience-customer-list-edit)

* [Editar um público de remarketing dinâmico](#audience-dynamic-edit)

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

## Criar um público-alvo de correspondência do cliente a partir de uma lista de dados do cliente {#audience-customer-list-create}

Contas de *[!DNL Google Ads]e [!DNL Microsoft Advertising] qualificadas somente para correspondência de cliente*

Para [!DNL Microsoft Advertising], o arquivo pode incluir endereços de email. Para [!DNL Google Ads], o arquivo pode incluir endereços de email, endereços de correspondência, números de telefone, IDs de usuário ou IDs de dispositivo móvel.

1. Prepare um arquivo CSV de até 10 MB com os dados do cliente no formato necessário.

   O nome e o sobrenome, os endereços de email e os números de telefone devem ser transformados em hash usando SHA-256. Siga os requisitos de formatação da rede de publicidade para o tipo de identificador selecionado. Consulte as [diretrizes de formatação do Google Ads](https://support.google.com/google-ads/answer/7476159) ou as [instruções do Microsoft Advertising para preparar listas de correspondência de clientes](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** no menu **[!UICONTROL Network]**.

1. Clique em **[!UICONTROL Create Audience]**.

1. Em **[!UICONTROL Basic Settings]**, selecione a rede de publicidade e a conta.

1. Em **[!UICONTROL Data Source]**, selecione a opção de lista de clientes.

1. Insira o **[!UICONTROL Audience Name]** e selecione o **[!UICONTROL Data Upload Type]**:

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * ([!DNL Google Ads]) **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**, **[!UICONTROL User IDs]** ou **[!UICONTROL Mobile Device IDs]**.

     Usar listas de ID de usuário somente quando a conta [!DNL Google Ads] estiver qualificada e aceitar segmentos de ID de usuário.

1. (Somente listas de ID de dispositivo móvel) Select o **[!UICONTROL OS Type]** e insira o **[!UICONTROL App ID]**.

   Para um aplicativo Android, use seu nome de pacote em [!DNL Google Play], como `com.example.game` de `https://play.google.com/store/apps/details?id=com.example.game`. Para um aplicativo iOS, use sua ID de aplicativo do [!DNL App Store], como `id284882215`. Sua equipe de desenvolvimento pode fornecer a ID.

1. No **[!UICONTROL Select File]**, selecione o arquivo CSV do seu dispositivo ou rede.

1. Marque a caixa de seleção para indicar que você concorda com o [!DNL Adobe] e com as políticas de privacidade de rede de anúncios.

1. ([!DNL Google Ads]; opcional) Se você faz negócios no Espaço Econômico Europeu (EEE) ou Reino Unido (Reino Unido) e coletou todos os consentimentos necessários do usuário, marque a caixa de seleção de consentimento para enviar o status de consentimento como **[!UICONTROL GRANTED]** para publicidade e personalização de anúncios.

   Se você deixar a caixa de seleção desmarcada, o status do consentimento será enviado como **[!UICONTROL UNSPECIFIED]**. O [!DNL Google Ads] ignora dados de usuários do EEE e do Reino Unido com um status de consentimento não especificado, o que pode causar discrepâncias de dados e problemas de desempenho.

1. Clique em **[!UICONTROL Upload File]** e aguarde a conclusão do upload.

1. Defina todas as configurações restantes do público-alvo, incluindo **[!UICONTROL Membership Days]** quando disponível.

   Os dias de associação especificam quanto tempo os usuários <!-- cookies --> permanecem na audiência. Siga os limites mostrados no formulário para a conta e o tipo de público-alvo selecionados.

1. Clique em **[!UICONTROL Review and Save]**.

1. Revise as configurações. Para alterar uma configuração, clique em **[!UICONTROL Edit]** na seção aplicável.

1. Clique em **[!UICONTROL Create]**.

A rede de publicidade pode levar até 24 horas para processar o arquivo. Consulte a [documentação do Google Ads sobre correspondência do cliente e suas limitações](https://support.google.com/displayvideo/answer/9539301).

## Criar [!DNL Google Ads] públicos-alvo de correspondência do cliente de [!DNL Adobe] públicos-alvo {#audience-adobe-create}

*Somente anunciantes com uma integração Adobe Advertising-Adobe Audience Manager ou Adobe Advertising-Adobe Analytics*

Um público-alvo [!DNL Google Ads] separado foi criado para cada segmento [!DNL Adobe] selecionado. Cada novo público-alvo tem o mesmo nome que o público-alvo [!DNL Adobe] original. Não é possível editar esses públicos-alvo na biblioteca.

1. Conclua os pré-requisitos:

   1. Peça a um administrador ou gerente de conta do [!DNL Adobe] para habilitar os públicos-alvo de correspondência do cliente para o anunciante.

   1. Implemente o [Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=pt-BR){target="_blank"} versão 2.0 ou superior.

   1. Implante a seguinte tag o mais alto possível nas páginas da Web do anunciante nas quais o público-alvo deve ser rastreado:

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      Substitua `Advertising_Cloud_UserID` pela ID de usuário numérico exclusiva do anunciante.

   1. Ter um usuário autorizado [a configurar a sincronização com a conta da organização do anunciante no Adobe CX Enterprise](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md).

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** no menu **[!UICONTROL Network]** e clique em **[!UICONTROL Create Audience]**.

1. Em **[!UICONTROL Basic Settings]**, selecione [!DNL Google Ads] e a conta.

1. Em **[!UICONTROL Data Source]**, selecione a opção de público [!DNL Adobe].

   Se o formulário solicitar que você entre em contato com o Gerente de conta da Adobe, o recurso não será habilitado para o anunciante. Você não pode continuar até que ele esteja habilitado.

1. Em **[!UICONTROL Adobe Audience]**, selecione um ou mais segmentos disponíveis. Você pode pesquisar na lista.

1. Select a opção de ID de usuário da lista de clientes disponível em **[!UICONTROL Audience Type]**.

1. Marque a caixa de seleção para indicar que você concorda com o [!DNL Adobe] e com as políticas de privacidade de rede de anúncios.

1. Defina todas as configurações restantes do público-alvo, incluindo **[!UICONTROL Membership Days]** quando disponível.

   Siga os limites mostrados no formulário para a conta e o tipo de público-alvo selecionados.

1. Clique em **[!UICONTROL Review and Save]**, revise as configurações e clique em **[!UICONTROL Create]**.

O Search, Social e Commerce envia automaticamente uma URL de rastreamento [!DNL Google] de volta para cada segmento de origem, para que [!DNL Google] possa rastrear o público-alvo. [!DNL Google] pode levar até 24 horas para processar o público.

>[!TIP]
>
>Para segmentação em tempo real, use públicos criados pela Audience Manager. [!DNL Analytics] segmentos sincronizados com o Adobe CX Enterprise podem ter populações menores porque são sincronizados diariamente. Os usuários que se qualificam para um segmento podem não ser incluídos até o dia seguinte.

## Criar um público de remarketing dinâmico do Microsoft Advertising {#audience-dynamic-create}

Você pode criar vários públicos de remarketing dinâmicos usando a mesma tag de rastreamento.

1. Implemente a [marca UET (rastreamento universal de eventos) do Microsoft Advertising com a ID do produto necessária e os parâmetros de tipo de página](https://help.ads.microsoft.com/#apex/ads/en/56910/1/#exp85) nas páginas da Web relevantes. Identifique o nome da tag.

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** no menu **[!UICONTROL Network]** e clique em **[!UICONTROL Create Audience]**.

1. Em **[!UICONTROL Basic Settings]**, selecione [!DNL Microsoft Advertising] e a conta.

1. Em **[!UICONTROL Data Source]**, selecione a opção de lista de remarketing dinâmica.

1. Insira o **[!UICONTROL Audience Name]**.

1. Em **[!UICONTROL Tag Name]**, selecione a tag UET nas páginas da Web cujos usuários compõem o público-alvo.

1. Em **[!UICONTROL Whom to add to your audience]**, selecione **[!UICONTROL General Visitors]**, **[!UICONTROL Product Searchers]**, **[!UICONTROL Product Viewers]**, **[!UICONTROL Past Buyers]** ou **[!UICONTROL Shopping Cart Abandoners]**.

1. Defina todas as configurações restantes do público-alvo, incluindo **[!UICONTROL Membership Days]** quando disponível. Siga os limites mostrados no formulário.

1. Clique em **[!UICONTROL Review and Save]**, revise as configurações e clique em **[!UICONTROL Create]**.

Os públicos de remarketing dinâmicos são qualificados para direcionamento uma vez que incluem pelo menos 300 usuários.

## Atualizar um público-alvo de correspondência do cliente usando uma lista de dados do cliente {#audience-customer-list-edit}

*[!DNL Google Ads]e [!DNL Microsoft Advertising] contas apenas*

Você pode atualizar públicos-alvo de correspondência do cliente criados de arquivos de dados, mas não [!DNL Google Ads] públicos-alvo criados de [!DNL Adobe] públicos-alvo. É possível adicionar ou excluir membros, ou substituir todos os membros existentes. Não é possível editar vários públicos-alvo da biblioteca de uma só vez ou alterar o **[!UICONTROL Audience Name]**, **[!UICONTROL Data Source]** ou **[!UICONTROL Data Upload Type]**.

1. Prepare um arquivo CSV de até 10 MB no formato necessário, usando o mesmo tipo de dados que a lista original.

   O nome e o sobrenome, os endereços de email e os números de telefone devem ser transformados em hash usando SHA-256. Siga os requisitos de formatação da rede de publicidade para o tipo de identificador selecionado. Consulte as [diretrizes de formatação do Google Ads](https://support.google.com/google-ads/answer/7476159) ou as [instruções do Microsoft Advertising para preparar listas de correspondência de clientes](https://help.ads.microsoft.com/#apex/ads/en/56921).

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** no menu **[!UICONTROL Network]**.

1. Marque a caixa de seleção ao lado de um público-alvo e clique em **[!UICONTROL Edit]** na barra de ferramentas de ações em massa.

1. (Somente listas de IDs de dispositivos móveis) Select o **[!UICONTROL OS Type]** e insira o **[!UICONTROL App ID]** novamente, usando o mesmo aplicativo e sistema operacional da lista original.

1. Em **[!UICONTROL Select Action]**, selecione:

   * **[!UICONTROL Add]:** Adicione membros do arquivo carregado que ainda não estão no público-alvo.

   * **[!UICONTROL Delete]:** Remover membros do arquivo carregado do público.

   * **[!UICONTROL Replace]:** Substituir todos os membros de público existentes pelos dados carregados.

1. Em **[!UICONTROL Select File]**, selecione o arquivo CSV, aceite as políticas de privacidade e defina a configuração de consentimento aplicável.

   Um novo upload de arquivo e a aceitação das políticas de privacidade são necessários sempre que você atualizar o público-alvo.

1. Clique em **[!UICONTROL Upload File]** e aguarde a conclusão do upload.

1. Clique em **[!UICONTROL Review and Save]**, revise as configurações e clique em **[!UICONTROL Update]**.

A rede de publicidade pode demorar um pouco para processar as atualizações do público-alvo.

## Editar um público de remarketing dinâmico {#audience-dynamic-edit}

Você pode alterar o nome, a tag UET e o tipo de visitante de um público de remarketing dinâmico [!DNL Microsoft Advertising]. Não é possível editar vários públicos-alvo da biblioteca de uma só vez.

1. No menu principal, clique em **[!UICONTROL Targeting]>[!UICONTROL Audiences]** e depois clique na guia **[!UICONTROL Library]**.

1. Select **[!UICONTROL All Other Network]** no menu **[!UICONTROL Network]**.

1. Marque a caixa de seleção ao lado de um público de remarketing dinâmico e clique em **[!UICONTROL Edit]** na barra de ferramentas de ações em massa.

1. Edite o **[!UICONTROL Audience Name]**, **[!UICONTROL Tag Name]** ou **[!UICONTROL Whom to add to your audience]**.

1. Defina quaisquer outras configurações editáveis no formulário.

1. Clique em **[!UICONTROL Review and Save]**, revise as configurações e clique em **[!UICONTROL Update]**.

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
