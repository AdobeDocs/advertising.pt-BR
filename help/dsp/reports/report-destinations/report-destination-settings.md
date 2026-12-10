---
title: Configurações de destino do relatório
description: Veja os detalhes necessários para os destinos do seu relatório, por tipo de destino.
feature: DSP Custom Reports
exl-id: 1437ceea-111a-4c2e-a439-037b3a35865c
TQID: 'https://experienceleague.adobe.com/VB5UY9vm147LQJMKKyGOlhZdNcq6mVDYTT0Ef4RcwVs'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
  - id: e8b92199-d82f-4b20-9fc3-ffe694f93ce5
    internal-label: Planner
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d5a6146a6904947286f570f9acf0566b21d5b909
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---
# Configurações de destino do relatório

Os detalhes necessários para destinos que não são de relatório de email variam de acordo com o tipo de destino.

>[!NOTE]
>
> Você também pode enviar seus relatórios personalizados para destinatários de email, que não exigem um destino de relatório salvo. Você pode especificar destinatários de email nas configurações do relatório, em vez de destinos salvos.

## [!UICONTROL FTP]

**[!UICONTROL Name]:** Um nome para ajudá-lo a identificar o destino.

**[!UICONTROL Server]:** O nome de host do servidor.

**[!UICONTROL Port]:** O número da porta a ser usada no servidor. O padrão é *[!UICONTROL 21]*.

**[!UICONTROL Username]:** O nome de usuário para entrar no servidor.

**[!UICONTROL Password]:** A senha para entrar no servidor.

**[!UICONTROL Path (Optional)]:** O caminho do servidor para o qual os arquivos são carregados.

## [!UICONTROL FTP SSL]

**[!UICONTROL Name]:** Um nome para ajudá-lo a identificar o destino.

**[!UICONTROL Server]:** O nome de host do servidor.

**[!UICONTROL Port]:** O número da porta a ser usada no servidor. O padrão é *[!UICONTROL 21]*.

**[!UICONTROL Username]:** O nome de usuário para entrar no servidor.

**[!UICONTROL Password]:** A senha para entrar no servidor.

**[!UICONTROL Path (Optional)]:** O caminho do servidor para o qual os arquivos são carregados.

## [!UICONTROL Google Sheets] {#google-sheets}

**[!UICONTROL Name]:** Um nome para ajudá-lo a identificar o destino.

**[!UICONTROL GCP Key (JSON content)]:** O conteúdo completo da chave JSON para a conta de serviço [!DNL Google Cloud] usada para a entrega do relatório, não um nome de arquivo ou caminho. A chave deve ser uma chave de conta de serviço válida aceita por [!DNL Google]. Quando você salva o destino, o DSP valida a chave com [!DNL Google], mas não verifica o acesso à planilha ou planilha de destino do relatório.

Expanda **[!UICONTROL How to create a GCP key]** para obter instruções sobre como habilitar [!DNL Google Sheets API], criar uma conta de serviço, baixar a chave JSON e compartilhar a planilha com a conta de serviço como *[!UICONTROL Editor]*.

Compartilhe cada planilha de destino com o endereço de email da conta de serviço, que é o valor `client_email` na chave JSON, e conceda permissão para editá-la. Se você substituir a chave por credenciais para uma conta de serviço diferente, conceda à nova conta de serviço o acesso a todas as planilhas usadas pelos relatórios vinculados.

Se a chave for rejeitada, verifique se o conteúdo JSON foi concluído e pergunte ao administrador do [!DNL Google Cloud] se a chave foi desabilitada, excluída ou revogada. Se a verificação [!DNL Google] atingir o tempo limite ou não estiver disponível, tente salvar novamente.

>[!IMPORTANT]
>
>A chave JSON contém credenciais privadas. Não o inclua em relatórios, planilhas ou capturas de tela.

O destino armazena somente as credenciais. Especifique a planilha e a planilha de destino nas [configurações de relatório](/help/dsp/reports/report-settings.md#google-sheets-delivery). Para obter o fluxo de trabalho completo para usar os dados entregues nos painéis [!DNL Google Data Studio], consulte &quot;[Usar dados de relatório personalizado no Google Data Studio](/help/dsp/reports/report-google-data-studio.md).&quot;

## [!UICONTROL S3]

**[!UICONTROL Name]:** Um nome para ajudá-lo a identificar o destino.

**[!UICONTROL S3 Bucket URL]:** O caminho completo para a pasta no bucket [!DNL Amazon Simple Storage Service] (S3) para o qual o relatório é carregado. Exemplo: `s3://dsp_account/reports`

**[!UICONTROL Access Key ID]:** A ID da Chave de Acesso para o bucket ([!DNL Amazon S3]) (fornecida por [!DNL Amazon]).

**[!UICONTROL Secret Access Key]:** A Chave de Acesso Secreta para o bucket ([!DNL Amazon S3]) (fornecida por [!DNL Amazon]).

## [!UICONTROL SFTP]

**[!UICONTROL Name]:** Um nome para ajudá-lo a identificar o destino.

**[!UICONTROL Server]:** O nome de host do servidor.

**[!UICONTROL Port]:** O número da porta a ser usada no servidor. O padrão é *[!UICONTROL 21]*.

**[!UICONTROL Username]:** O nome de usuário para entrar no servidor.

**[!UICONTROL Password]:** A senha para entrar no servidor.

**[!UICONTROL Path (Optional)]:** O caminho do servidor para o qual os arquivos são carregados.

>[!MORELIKETHIS]
>
>* [Sobre destinos de relatórios](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Criar um destino de relatório](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Editar um [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [Excluir um destino de relatório](/help/dsp/reports/report-destinations/report-destination-delete.md)
