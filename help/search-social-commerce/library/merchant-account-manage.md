---
title: Gerenciar contas do centro de comércio
description: Saiba como criar e gerenciar detalhes de contas para contas do Google Merchant Center e do Microsoft Merchant Center.
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 0%
---
# Gerenciar contas do centro de comércio

Search, Social e Commerce podem baixar e exibir dados de produtos todos os dias para as contas [!DNL Google Merchant Center] e [!DNL Microsoft Merchant Center] de um anunciante. Para trabalhar diretamente com os dados do produto no Search, Social e Commerce, crie um registro de conta correspondente que contenha as credenciais de acesso da conta e com acesso ativado.

Para exibir contas da central de comércio, você deve ter a permissão [!UICONTROL View Products]. Para criar, editar ou reautenticar contas, você deve ter a permissão [!UICONTROL Edit Products].

## Sobre a guia [!UICONTROL Accounts] {#account-view-about}

Em [!UICONTROL Library] > [!UICONTROL Products], a guia [!UICONTROL Accounts] lista suas contas da central de comércio. Nesta guia, é possível criar e editar detalhes da conta. A guia [!UICONTROL Products] lista dados do produto.

### Ações disponíveis

* [Criar detalhes da conta de comerciante](#create-merchant-account)

* [Editar detalhes da conta de comerciante](#edit-merchant-account)

* [Autenticar novamente uma conta de comerciante](#reauthenticate)

* [Habilitar ou desabilitar o acesso a uma conta de comerciante](#enable-disable-merchant-account)

## Criar detalhes da conta de comerciante {#create-merchant-account}

Para recuperar dados de produto de uma conta de comerciante, crie um registro de conta correspondente e habilite o acesso à conta.

>[!NOTE]
>
>Para criar uma conta real na rede do comerciante, vá para o site da rede.

1. No menu principal, clique em **[!UICONTROL Library]>[!UICONTROL Products]** e depois clique na guia **[!UICONTROL Accounts]**.

1. Clique em **[!UICONTROL Create Account]** ou **[!UICONTROL +]**.

   O botão exibido depende da largura do navegador.

1. Select **[!UICONTROL Google Merchant Center]** ou **[!UICONTROL Bing Merchant Center]** (para [!DNL Microsoft Merchant Center]) e clique em **[!UICONTROL Next]**.

1. Na guia [!UICONTROL Authenticate], preencha o logon na janela pop-up usando as credenciais do anunciante e conceda acesso à conta solicitada.

   A tela de instalação é atualizada automaticamente e exibe [!UICONTROL Authentication Successful] quando a autenticação é bem-sucedida. Se precisar reabrir a janela de logon, clique em **[!UICONTROL Open login again]**. Se o navegador bloquear a janela, edite as configurações do navegador para permitir pop-ups para o site.

1. Clique em **[!UICONTROL Next]**.

1. Na guia [!UICONTROL Create Account], especifique as [configurações da conta do comerciante](#merchant-account-settings), incluindo o nome da conta e a ID do armazenamento. Deixe **[!UICONTROL EF Account Type]** definido como **[!UICONTROL Enabled]** para recuperar dados do produto.

1. Clique em **[!UICONTROL Save]**.

   Os dados do produto ficam disponíveis após a próxima sincronização diária.

## Editar detalhes da conta de comerciante {#edit-merchant-account}

Para alterar o nome da conta, ativar ou desativar o acesso ou atualizar a conexão, edite os detalhes da conta. Você pode editar somente uma conta de comerciante por vez.

>[!NOTE]
>
>Para editar uma conta real na rede do comerciante, vá para o site da rede.

1. No menu principal, clique em **[!UICONTROL Library]>[!UICONTROL Products]** e depois clique na guia **[!UICONTROL Accounts]**.

1. Select a conta de uma das seguintes maneiras:

   * Marque a caixa de seleção ao lado do nome da conta e clique em **[!UICONTROL Edit]** na barra de ferramentas de ações em massa.

   * Mantenha o cursor sobre o nome da conta, clique em **[!UICONTROL ...]** e em **[!UICONTROL Edit]**.

1. Na guia [!UICONTROL Account Details], edite as [configurações da conta do comerciante](#merchant-account-settings).

   Você não pode alterar a origem do produto, a ID da loja ou o fuso horário de uma conta existente.

1. Clique em **[!UICONTROL Save]**.

## Autenticar novamente uma conta de comerciante {#reauthenticate}

Para atualizar a conexão ou as permissões de atualização, autentique novamente a conta.

1. [Abra as configurações da conta de comerciante para edição](#edit-merchant-account).

1. Em [!UICONTROL Account Authentication], na guia [!UICONTROL Account Details], clique em **[!UICONTROL Re authenticate]**.

1. Conclua o logon na janela pop-up e conceda acesso à conta solicitada.

   Quando a autenticação é bem-sucedida, as novas credenciais são salvas.

1. Se você também alterou o nome da conta ou o status de habilitado, clique em **[!UICONTROL Save]** para salvar essas alterações.

## Habilitar ou desabilitar o acesso a uma conta de comerciante {#enable-disable-merchant-account}

Ao desativar uma conta de comerciante, o Search, o Social e o Commerce não fazem logon na conta e, portanto, não recuperam os dados atualizados do produto. Os dados coletados enquanto a conta estava habilitada ainda são armazenados e os anúncios existentes criados usando os dados do produto não são atualizados, pausados ou excluídos de acordo com o modelo de feed e as configurações de dados do feed. Posteriormente, é possível habilitar a conta para continuar a recuperar os dados do produto.

1. [Abra as configurações da conta de comerciante para edição](#edit-merchant-account).

1. Em [!UICONTROL Account Synchronization and Management], na guia [!UICONTROL Account Details], ative ou desative o **[!UICONTROL Account Enabled]**.

1. Clique em **[!UICONTROL Save]**.

## Configurações da conta de comerciante {#merchant-account-settings}

### Guia [!UICONTROL Create Account]

*Somente novas contas*

**[!UICONTROL Account Name]:** (obrigatório) o nome exibido para a conta no Search, Social e Commerce.

**[!UICONTROL Store ID]:** (Obrigatório) A ID da conta ou do armazenamento da central de comércio.

**[!UICONTROL EF Account Type]:** Se o Search, Social e Commerce acessam a conta:

* *[!UICONTROL Enabled]* (padrão): Search, Social e Commerce podem fazer logon na conta para recuperar dados do produto.

* *[!UICONTROL Disabled]:* O Search, Social e Commerce não faz logon na conta nem recupera dados atualizados do produto.

**[!UICONTROL Time Zone]:** O fuso horário da conta. O fuso horário do anunciante é selecionado por padrão quando um fuso horário correspondente está disponível. Você não pode alterar o valor de uma conta existente.

### Guia [!UICONTROL Account Details]

*Somente contas existentes*

**[!UICONTROL Account Name]:** O nome exibido para a conta no Search, Social e Commerce.

**[!UICONTROL Store ID]:** (Somente leitura) A ID da conta ou do armazenamento central do comerciante.

**[!UICONTROL Time Zone]:** (Somente leitura) O fuso horário da conta.

**[!UICONTROL Account Enabled]:** Se o Search, Social e Commerce acessam a conta para recuperar dados do produto.

**[!UICONTROL Re authenticate]:** Use para atualizar a conexão ou as permissões de atualização.

>[!MORELIKETHIS]
>
>* [Sobre contas de rede de anúncios](/help/search-social-commerce/manage/accounts/ad-network-account-about.md)
>* [Implementar [!DNL Google Ads] campanhas de compras](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
>* [Implementar [!DNL Microsoft Advertising] campanhas de compras](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)
