---
title: Gerenciar contas de anúncios conversacionais de [!DNL ChatGPT Ads]
description: Saiba como criar e gerenciar contas de anúncios conversacionais do ChatGPT Ads e definir as configurações da conta no DSP.
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '904'
ht-degree: 0%
---
# Gerenciar contas de anúncios conversacionais de [!DNL ChatGPT Ads]

*recurso do Beta*

Crie e gerencie [[!DNL ChatGPT Ads] contas de anúncios conversacionais no DSP](about.md).&quot;

## A visualização [!UICONTROL Conversational Ads Beta] > [!UICONTROL Accounts] {#accounts-view}

A guia [!UICONTROL Conversational Ads Beta] > [!UICONTROL Accounts] lista as contas [!DNL OpenAI] do anunciante selecionado. As informações de cada conta incluem:

**[!UICONTROL Status]:** Se a conta está oferecendo anúncios: *Ativa* ou *Pausada*. Não é possível alterar o status de uma conta; entre em contato com a equipe de conta da Adobe se desejar pausar ou reativar uma conta.

**[!UICONTROL Review status]:** O estado de revisão [!DNL OpenAI]: *Em Revisão*, *Aprovado* ou *Desaprovado*. Mantenha o cursor sobre o status do motivo, se disponível.

**[!UICONTROL Active campaigns]:** O número de campanhas ativas atualmente na conta.

**[!UICONTROL Media Cost]:** Gastos com mídia da conta.

**[!UICONTROL Total Cost]:** O gasto com mídia da conta mais [!DNL Adobe] taxas de tecnologia e imposto estimado.

**[!UICONTROL Conversions]:** O número de conversões relatadas para a conta.

### Ações disponíveis

* [Exibir limites de conta](#account-limits)

<!-- * [Refresh information about your accounts](#refresh) -- Add topic below. -->

* [Criar uma conta](#account-create)

* [Editar uma conta](#account-edit)

* [Atualizar a lista de contas](#account-refresh)

* [Retornar ao menu principal do DSP](#return-to-menu)

## Gerenciar contas

### Exibir limites de conta {#account-limits}

Um limite de conta limita o gasto total de uma conta em um intervalo de datas específico. É possível visualizar os limites de uma conta, mas somente a equipe de conta da Adobe pode criar, editar ou remover os limites.

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. Na exibição **[!UICONTROL Accounts]**, mantenha o cursor sobre a linha da conta e clique em **[!UICONTROL ...]>[!UICONTROL View account limit]**.

A página [!UICONTROL Account limits] lista cada limite da conta:

**[!UICONTROL Name]:** O nome do limite.

**[!UICONTROL Amount]:** O limite de gastos total para o período de limite.

**[!UICONTROL Period]:** O intervalo de datas ao qual o limite se aplica.

**[!UICONTROL Status]:** *Ativo*, *Futuro* ou *Concluído*.

**[!UICONTROL Media Cost]:** O valor gasto até o momento dentro do período de limite.

>[!NOTE]
>
>Não é possível editar ou remover limites concluídos, e os períodos de limite para a mesma conta não podem se sobrepor.

### Crie uma conta de anúncio conversacional [!DNL ChatGPT Ads] {#account-create}

Para criar mais de duas contas do [!DNL ChatGPT Ads] para um anunciante, entre em contato com a equipe de conta da Adobe.

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. Siga um destes procedimentos:

   * (Somente sua primeira conta) Na tela de boas-vindas, clique em **[!UICONTROL Create an Account]**.

   * Na exibição **[!UICONTROL Accounts]**, selecione um anunciante e clique em **[!UICONTROL Create Account]**.

1. Especifique as [configurações da conta](#account-settings).

1. Marque a caixa de seleção **[!UICONTROL I agree to these terms and conditions.]** no Select.

1. Clique em **[!UICONTROL Create account]**.

Novas contas são criadas em um estado pausado enquanto [!DNL OpenAI] as analisa. A DSP ativa a conta após ser aprovada.

### Editar uma conta de anúncio conversacional [!DNL ChatGPT Ads] {#account-edit}

Você pode editar o nome da conta, o nome legal da empresa, o nome da marca, o site, o favicon e a configuração de rastreamento de uma conta após criá-la.

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. Na exibição **[!UICONTROL Accounts]**, mantenha o cursor sobre a linha da conta e clique em **[!UICONTROL ...]>[!UICONTROL Edit account]**.

1. Edite as [configurações da conta](#account-settings).

1. Clique em **[!UICONTROL Save changes]**.

>[!IMPORTANT]
>
>Alterar o nome legal da empresa, nome da marca, site ou favicon reinicia a revisão de [!DNL OpenAI] para a conta. A conta não veiculará os anúncios novamente até que seja aprovada novamente. Alterar apenas a configuração de rastreamento não reinicia a revisão da conta.

### Atualizar a lista de contas {#account-refresh}

Exibe novamente a lista de contas quando outros usuários podem ter feito alterações ou adições.

1. No menu principal, clique em **[!UICONTROL Conversational Ads Beta]**.

1. Na exibição **[!UICONTROL Accounts]**, clique em **[!UICONTROL Refresh]** acima da lista de contas.

### Retornar ao menu principal do DSP {#return-to-menu}

* Acima do menu principal, clique em **[!UICONTROL Back to DSP]**.

### [!DNL ChatGPT Ads] configurações de conversação e conta {#account-settings}

**[!UICONTROL Account name]:** O nome usado para identificar a conta de anúncio quando você a gerencia.

**[!UICONTROL Use this as your brand and legal business name]:** Usa o nome da conta como nome de marca e nome comercial legal. Essa opção é selecionada por padrão. Desmarque a caixa de seleção para inserir nomes separados.

**[!UICONTROL Legal business name]:** (Quando usar nomes separados) O nome comercial registrado da organização, conforme mostrado em documentos oficiais. [!DNL OpenAI] usa este nome para verificação e cobrança.

**[!UICONTROL Brand name]:** (Quando você usa nomes separados) O nome mostrado às pessoas que veem seus anúncios em [!DNL ChatGPT].

Contas, empresas legais e marcas devem ter entre 2 e 1000 caracteres e não podem incluir `<` ou `>`.

**[!UICONTROL Advertiser Website]:** A URL do site do anunciante, começando com `http://` ou `https://`.

**[!UICONTROL Country]:** O país no qual a organização está legalmente registrada (não o país no qual você executará anúncios). Deve ser o mesmo que o país usado para o contrato DSP da organização. Você não pode alterar esse valor depois de salvar a conta.

**[!UICONTROL Currency]:** (Somente leitura) A moeda que sua Equipe de Conta da Adobe configura para a conta [!DNL ChatGPT Ads]. Pode ser diferente da moeda da sua conta do DSP, que pode ser vista em outro lugar no DSP. **Observação:** independentemente desse valor, todas as faturas de uso estarão na *moeda de cobrança* usada para a conta da DSP.

**[!UICONTROL Timezone]:** (Somente leitura) O fuso horário que sua equipe de conta da Adobe configura para a conta [!DNL ChatGPT Ads]. Pode ser diferente do fuso horário usado para sua conta do DSP, que é visível em outro lugar no DSP. **Observação:** independentemente desse valor, todas as faturas de uso representarão o *fuso horário de cobrança* usado para a conta do DSP.

**[!UICONTROL Favicon]:** A imagem exibida com o nome da marca em seus anúncios. O arquivo deve estar no formato JPG, PNG ou WEBP e ter no mínimo 256x256 pixels.

Para carregar um ícone, clique em **[!UICONTROL Upload favicon]** (novas contas) ou **[!UICONTROL Replace favicon]** (contas existentes), localize e selecione um arquivo no seu dispositivo ou rede.

**[!UICONTROL Enable Tracking]:** Define a configuração de rastreamento padrão para novas campanhas. Ative o rastreamento para capturar e medir o desempenho da campanha usando o rastreamento baseado em sufixo de página de destino. O rastreamento é desativado por padrão para novas contas. Para a medição do Adobe Analytics, primeiro [confirme a integração do anunciante](about.md#analytics-tracking); em seguida, habilite o rastreamento para a conta e selecione um ou mais conjuntos de relatórios [!DNL Analytics] para usar no rastreamento e nos relatórios.

Você pode habilitar ou desabilitar o rastreamento para uma campanha individual nas [configurações da campanha](campaign-manage.md#campaign-settings), independentemente das configurações da conta.

A medição de conversão baseada em pixels requer um [pixel de rastreamento](conversion-pixel-create.md) separado e [evento de conversão](conversion-event-create.md).

**[!UICONTROL Adobe Analytics Report Suite]:** Um ou mais conjuntos de relatórios [!DNL Analytics] disponíveis do anunciante para receber dados de rastreamento e relatórios para esta conta [!DNL ChatGPT Ads]. Essa seleção específica da conta é separada das configurações de integração do [!DNL Analytics] do anunciante.

**[!UICONTROL I agree to these terms and conditions.]:** (Somente novas contas) Uma caixa de seleção para indicar que você concorda com os termos legais. Marque a caixa de seleção Select para criar uma conta.

>[!MORELIKETHIS]
>
>* [Sobre [!DNL ChatGPT Ads] no DSP](about.md)
>* [Gerenciar campanhas de anúncios conversacionais](campaign-manage.md)
