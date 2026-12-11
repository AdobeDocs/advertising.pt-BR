---
title: Sobre destinos de relatórios
description: Saiba mais sobre como gerenciar locais de entrega para seus relatórios personalizados.
feature: DSP Custom Reports
exl-id: f1cc7a0d-13cb-4a27-816b-897f373984a6
TQID: 'https://experienceleague.adobe.com/l9Fbughu2gYhR6rZujlWI0NNXtvMXtk3flVcmYZTceQ'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '223'
ht-degree: 3%
---
# Sobre destinos de relatórios

Você pode criar e gerenciar os locais de entrega, chamados *[!DNL report destinations]*, para seus relatórios personalizados. Depois de configurar os destinos do relatório, é possível configurar cada um dos relatórios personalizados para serem entregues a um ou mais locais de um único tipo de destino. Depois de salvar um relatório, não é possível alterar o tipo de destino.

## Disponível [!UICONTROL Destination Types]

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL (na versão beta)
* [!DNL Google Sheets]: o destino salvo contém credenciais de conta de serviço. Cada relatório especifica sua planilha e planilha de destino separadamente e o formulário de relatório aceita um destino ativo. Para usar os dados entregues nos painéis de [!DNL Google Data Studio], consulte &quot;[Usar dados de relatório personalizado no Google Data Studio](/help/dsp/reports/report-google-data-studio.md)&quot;.
* SFTP

>[!NOTE]
>
> Você também pode enviar seus relatórios personalizados para destinatários de email, que não exigem um destino de relatório salvo. Você pode especificar destinatários de email nas configurações do relatório, em vez de destinos salvos.

## A Visão [!UICONTROL Report Destinations]

A exibição [!UICONTROL Report Destinations] mostra todos os seus destinos existentes e o número de relatórios vinculados a cada um. Você pode filtrar a lista por tipo de destino.

É possível criar novos destinos, além de editar e excluir destinos existentes nessa visualização.

>[!NOTE]
>
>Atualizar as credenciais para seus destinos de relatório existentes não interrompe a entrega do relatório, desde que as credenciais sejam válidas.

![Destinos do relatório](/help/dsp/assets/report-destinations.png)

>[!MORELIKETHIS]
>
>* [Criar um destino de relatório](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [Configurações de destino do relatório](/help/dsp/reports/report-destinations/report-destination-settings.md)
>* [Editar um [!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)
>* [Excluir um destino de relatório](/help/dsp/reports/report-destinations/report-destination-delete.md)
