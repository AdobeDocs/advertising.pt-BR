---
title: Gerenciar públicos-alvo personalizados para [!DNL ChatGPT Ads]
description: Saiba como criar e excluir públicos-alvo da lista de clientes para campanhas de ChatGPT Ads.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 0%
---
# Gerenciar públicos-alvo personalizados para [!DNL ChatGPT Ads]

*recurso do Beta*

Crie públicos-alvo personalizados a partir de listas de clientes para direcionar ou excluir pessoas em suas campanhas do [!DNL ChatGPT Ads]. Esses públicos-alvo pertencem à [conta de anúncio conversacional](account-manage.md) selecionada e são gerenciados separadamente dos seus públicos-alvo regulares da DSP.

A exibição [!UICONTROL Conversational Ads Beta] > [!UICONTROL Audiences] lista o status, a contagem de usuários correspondentes, a descrição e a ID de público de cada público. As contagens de usuários correspondentes são mostradas como intervalos, não como o número de identificadores carregados.

## Criar um público-alvo personalizado {#audience-create}

Não é possível editar um público-alvo depois de criá-lo. Para usar uma lista de clientes diferente, crie um novo público-alvo e atualize o [direcionamento de campanha](campaign-manage.md#campaign-settings).

### Preparar o arquivo de público

Use um arquivo CSV ou TXT não vazio de até 500 MB. Os identificadores compatíveis incluem endereços de email e números de telefone brutos ou com hash SHA-256, além de IDs de publicidade brutas da Android (GAIDs).

* **CSV:** Inclua cabeçalhos que identifiquem os dados em cada coluna. Os cabeçalhos com suporte são `email`, `phone_number`, `phone`, `email_sha256`, `phone_number_sha256` e `gaid`.

* **TXT:** Incluir um identificador por linha. Você selecionará o tipo de identificador ao fazer upload do arquivo.

### Fazer upload da lista e criar o público

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu, clique em **[!UICONTROL Audiences]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. Clique em **[!UICONTROL Create audience]**.

1. Insira um **[!UICONTROL Audience name]** e um **[!UICONTROL Description]** opcional.

1. Para **[!UICONTROL Audience file]**, clique em **[!UICONTROL Choose file]**, localize e selecione o arquivo.

1. (Somente arquivos TXT) Select o **[!UICONTROL Identifier type]**: *Email*, *Telefone*, *ID de anúncio da Android (GAID)*, *Email com Hash (SHA-256)* ou *Telefone com Hash (SHA-256)*.

1. Leia as políticas de privacidade vinculadas e selecione **[!UICONTROL I agree to these privacy policies.]**.

1. Clique em **[!UICONTROL Create audience]**.

O processamento pode levar algum tempo. Clique em **[!UICONTROL Refresh]** para atualizar o status do público-alvo e a contagem de usuários correspondentes. Se a criação demorar mais do que o normal, verifique a lista novamente após alguns minutos antes de tentar criar o público-alvo novamente.

### Usar um público em uma campanha {#audience-eligibility}

Use os campos [!UICONTROL Include audience] e [!UICONTROL Exclude audience] nas [configurações da campanha](campaign-manage.md#campaign-settings):

* **Inclusão:** o público-alvo deve estar pronto e ter pelo menos 25.000 usuários correspondentes.

* **Exclusão:** o público-alvo deve estar pronto, mas não há uma contagem mínima de usuários correspondentes.

Os públicos-alvo que ainda estão processando, falharam no processamento ou não têm usuários correspondentes não podem ser selecionados. Não é possível incluir e excluir o mesmo público-alvo.

## Excluir um público-alvo personalizado {#audience-delete}

A exclusão de um público-alvo o arquiva em [!DNL OpenAI]. Não é possível desfazer a ação.

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. No submenu, clique em **[!UICONTROL Audiences]**.

1. No canto superior direito, selecione um anunciante e uma conta [!DNL ChatGPT Ads].

1. Na coluna **[!UICONTROL Actions]** para a audiência, clique em **[!UICONTROL ...]>[!UICONTROL Delete]**.

1. Na mensagem de confirmação, clique em **[!UICONTROL Delete audience]**.

>[!MORELIKETHIS]
>
>* [Sobre [!DNL ChatGPT Ads] no DSP](about.md)
>* [Gerenciar campanhas de anúncios conversacionais](campaign-manage.md)
>* [Gerenciar contas de anúncios conversacionais](account-manage.md)
