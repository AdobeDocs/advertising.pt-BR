---
title: Usar dados de relatório personalizado em [!DNL Google Data Studio]
description: Saiba como fornecer dados de relatório personalizado do DSP para [!DNL Google Sheets] para uso em [!DNL Google Data Studio].
feature: DSP Custom Reports
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '491'
ht-degree: 0%
---
# Usar dados de relatório personalizado em [!DNL Google Data Studio]

Você pode entregar dados de relatórios personalizados do DSP para [!DNL Google Sheets] e usar o conector nativo [!DNL Google Sheets] em [!DNL Google Data Studio] para criar painéis. O DSP entrega os dados do relatório em uma planilha; [!DNL Google Data Studio] lê a planilha em vez de se conectar diretamente ao DSP.

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied workflow specifies replacement rather than appending; the delivery implementation wasn't found for independent verification. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

Não há suporte para [!DNL Google Sheets] destinos para [!UICONTROL Household Conversions] relatórios.

## Pré-requisitos

* Uma conta de serviço [!DNL Google Cloud] com uma chave JSON válida e permissão para editar a planilha de destino. Consulte &quot;[!UICONTROL Google Sheets] configurações de destino&quot; em &quot;[Configurações de destino do relatório](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)&quot;.
* Uma planilha e uma planilha existentes [!DNL Google Sheets] para os dados do relatório.
* Acesso a [!DNL Google Data Studio] usando uma conta [!DNL Google] que possa ler a planilha.

Use uma planilha dedicada para entrega do DSP. Manter dados e fórmulas de enriquecimento em planilhas separadas e não configurar relatórios diferentes para gravar na mesma planilha.

## Configurar entrega de relatórios

1. Siga o procedimento em &quot;[Criar um destino de relatório](/help/dsp/reports/report-destinations/report-destination-create.md)&quot; para criar um destino [!DNL Google Sheets] usando o **[!UICONTROL GCP Key (JSON content)]** para a conta de serviço. Consulte os [requisitos de credencial](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

1. Siga o procedimento em &quot;[Criar um relatório personalizado](report-create.md)&quot; para configurar os dados do relatório e agendar a entrega. Select **[!UICONTROL Google Sheets]** como **[!UICONTROL Destination Type]**, escolha o destino salvo de **[!UICONTROL GCP Key]** e insira o **[!UICONTROL Spreadsheet ID]** e **[!UICONTROL Sheet Name]**. Consulte as [configurações de entrega](report-settings.md) para obter os requisitos de campo.

1. Depois que o relatório for executado, verifique se os dados esperados estão disponíveis na planilha.

Cada delivery substitui os dados de relatório existentes na planilha de destino em vez de anexar novas linhas.

## Conectar a planilha a [!DNL Google Data Studio]

Para criar painéis e visualizações em [!DNL Google Data Studio], siga as instruções de [!DNL Google] em &quot;[Conectar-se ao Google Sheets](https://docs.cloud.google.com/data-studio/connect-to-google-sheets)&quot; para conectar [!DNL Google Data Studio] à planilha que está definida nas configurações de entrega do relatório do DSP.

Antes de criar o painel, verifique a saída fornecida do DSP. Se linhas de descrição do relatório (como um nome de relatório ou carimbo de data e hora de geração) aparecerem acima dos cabeçalhos da coluna, deixe essas linhas fora do intervalo de dados do conector. Confirme se as datas e métricas do DSP são interpretadas corretamente na fonte de dados.

A geração de relatórios do DSP e a atualização de dados [!DNL Google Data Studio] são separadas. Um agendamento de relatório do DSP controla quando novos dados são entregues na planilha; não garante que um painel aberto exiba imediatamente os novos dados.

## Solução de problemas

* **O destino não pode ser salvo:** Verifique os [requisitos de chave de conta de serviço](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).
* **O destino salvo não está listado:** Verifique as [[!UICONTROL GCP Key] configurações](report-settings.md#google-sheets-delivery) quanto aos requisitos de conta e às instruções para atualizar a lista.
* **A planilha não está atualizada:** Verifique o status do relatório, a ID da planilha e o nome exato da planilha. Verifique se a planilha ainda existe e se a conta de serviço ainda tem permissão para editar a planilha. Se você ainda não receber os dados esperados, entre em contato com a equipe de conta da Adobe.
* **O painel mostra dados mais antigos:** Verifique os dados mais recentes na planilha antes de investigar as configurações de atualização da fonte de dados em [!DNL Google Data Studio].
* **Datas ou métricas têm tipos de campo incorretos:** Verifique os valores de origem e os tipos de campo em [!DNL Google Data Studio]. Mantenha os nomes e a ordem das colunas do relatório consistentes com a fonte de dados do painel.
* **Alterações na chave da conta de serviço:** Siga o procedimento em &quot;[Editar um destino de relatório](/help/dsp/reports/report-destinations/report-destination-edit.md)&quot; usando as [credenciais atualizadas](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets).

>[!MORELIKETHIS]
>
>* &quot;[Sobre relatórios personalizados](report-about.md)&quot;
>* &quot;[Configurações de relatório personalizado](report-settings.md)&quot;
>* &quot;[Sobre destinos de relatório](/help/dsp/reports/report-destinations/report-destination-about.md)&quot;
>* &quot;[Configurações de destino do relatório](/help/dsp/reports/report-destinations/report-destination-settings.md)&quot;
