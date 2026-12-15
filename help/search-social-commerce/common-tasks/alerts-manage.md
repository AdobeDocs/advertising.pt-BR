---
title: (Nova interface) Gerenciar alertas personalizados
description: Saiba como criar, configurar, pausar, ativar, excluir, exibir e exportar alertas e modelos de alerta personalizados.
feature: Search Alerts
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d26a7c77-52b3-5c68-80ee-315aaaaee689
    internal-label: Search Alerts
source-git-commit: 6254e9c53aecc39b28ce288927d3647655f84f1a
workflow-type: tm+mt
source-wordcount: '1867'
ht-degree: 0%
---
# (Nova interface) Gerenciar alertas personalizados

Crie modelos de alerta para identificar quando qualquer portfólio, conta, campanha, grupo de anúncios, anúncio, palavra-chave ou grupo de produtos atende a condições específicas, como uma métrica de desempenho, durante um período especificado, e gerar um alerta. Os alertas estão disponíveis para um único anunciante. Os alertas incluem todas as colunas na visualização padrão relevante. Por exemplo, alertas no nível da campanha incluem todas as colunas na exibição padrão [!UICONTROL Campaigns].

Você pode criar modelos de alerta na guia [!UICONTROL Alert Templates] do painel [!UICONTROL Custom Alerts] ou na parte superior de qualquer página.

Quando uma instância de alerta é acionada para um modelo de alerta:

* Os recipients especificados recebem um aviso por email. Quando o alerta contém até 1000 registros, o aviso de email inclui um arquivo [CSV](/help/search-social-commerce/glossary.md#c-d) com os dados de alerta, incluindo dados para todas as entidades que acionaram o alerta.

* O alerta está listado na guia [!UICONTROL Triggered Alerts] do painel [!UICONTROL Custom Alert Templates].<!-- Not available as of 5/22 for alerts triggered the day before:  A downloadable report is available for ten days after the alert is triggered. -->

<!-- This doesn't seem to be true as of 5/22 -- check on this behavior:    * The alert is listed in the [!UICONTROL Notifications] center in the applicable entity view, which is available from the right toolbar. Notifications remain in the [!UICONTROL Notifications] center unless you delete them or mark them as read. -->

## Exemplo de casos de uso

Use os exemplos a seguir para identificar problemas de desempenho e falhas na configuração da conta. Substitua os limites de exemplo pelos valores apropriados para a sua empresa e selecione a métrica de conversão que representa sua meta.

As colunas disponíveis em [!UICONTROL Alert me when] dependem do anunciante e da entidade selecionada em [!UICONTROL What entity to monitor?]. Use apenas colunas e operadores disponíveis para essa entidade. Para medidas calculadas, como CPA, ROI ou uma taxa de rastreamento, selecione uma métrica existente ou primeiro [crie uma métrica personalizada](/help/search-social-commerce/common-tasks/custom-metrics/custom-metric-create.md) e confirme se ela aparece na lista de condições. Não é possível inserir uma fórmula diretamente em uma condição de alerta.

Todas as condições em um alerta são unidas usando AND. Para acionar um alerta quando qualquer uma das várias condições for atendida, crie um modelo de alerta separado para cada condição.

Nas expressões abaixo, *X* representa o limite e *Conversões* representa a métrica de conversão selecionada. As expressões resumem as condições a serem selecionadas na interface do usuário; elas não são fórmulas a serem inseridas.

| Caso de uso | Entidade a ser monitorada | Exemplo de condições e janela de dados | Finalidade |
|---|---|---|---|
| CPA alto ou ROI baixo | [!UICONTROL Campaign] ou [!UICONTROL Ad Group] | CPA `>` *X*<br> Alerta separado: ROI `<` *X*<br> Janela: [!UICONTROL Last 7 Days] ou outro intervalo com conversões suficientes. Corresponder cada limite à definição e às unidades da métrica selecionada. | Identifique campanhas ou grupos de anúncios que não estão atingindo as metas de eficiência. Para gastar sem conversões, use o exemplo &quot;Custo alto sem conversões&quot; em vez de um índice CPA com um denominador zero. |
| Alto custo sem conversões | [!UICONTROL Campaign] ou [!UICONTROL Ad Group] | [!UICONTROL Cost] `>` *X* E *Conversões* `= 0`<br>Janela: [!UICONTROL Last 7 Days]. | Identifique os gastos que não estão produzindo as conversões desejadas. |
| CPC alto para tráfego de marca | [!UICONTROL Campaign], [!UICONTROL Ad Group] ou [!UICONTROL Keyword] | [!UICONTROL CPC] `>` *X* E Nome `contains "brand"`<br>Janela: [!UICONTROL Last 7 Days]. Substitua a condição do nome pela sua convenção de nomenclatura de marca ou por uma condição de classificação de etiqueta disponível. | Identifique os custos crescentes de cliques para o tráfego da sua marca. Use uma convenção de nomenclatura ou um rótulo que diferencie de maneira confiável o tráfego da marca. |
| Cliques de palavra-chave sem conversões | [!UICONTROL Keyword] | [!UICONTROL Clicks] `>` *X* E *Conversões* `= 0`<br>Janela: [!UICONTROL Last 7 Days]. | Identifique palavras-chave que atraem cliques sem produzir as conversões desejadas. |
| Impressões de palavra-chave sem cliques | [!UICONTROL Keyword] | [!UICONTROL Impressions] `>` *X* E [!UICONTROL Clicks] `= 0`<br>Janela: [!UICONTROL Last 7 Days]. | Identifique palavras-chave com exposição, mas sem atividade de click-through. |
| Impressões de anúncios sem custo | [!UICONTROL Ad] | [!UICONTROL Impressions] `>` *X* E [!UICONTROL Cost] `= 0`<br>Janela: [!UICONTROL Last 7 Days]. | Identifique anúncios com impressões, mas sem custo registrado. Revise os cliques e a taxa de cliques para avaliar o engajamento. |
| Campanhas ativas sem gastos | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` E [!UICONTROL Cost] `= 0`<br>Janela: [!UICONTROL Yesterday]. | Identifique uma inatividade inesperada. Investigue a entrega, as aprovações, os orçamentos, a cobrança e a sincronização de dados, conforme apropriado. |
| Campanhas ativas sem conversões | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` E *Conversões* `= 0`<br>Janela: [!UICONTROL Yesterday] ou [!UICONTROL Last 7 Days] para campanhas com menor volume de conversão. | Identifique possíveis problemas de entrega, site ou rastreamento. Analise o tráfego e o volume de conversão normal antes de tirar conclusões. |
| Baixa taxa de instâncias por cliques do Adobe Analytics | [!UICONTROL Campaign] | Taxa de instâncias por cliques `< 0.5` E [!UICONTROL Clicks] `> 0`<br>Janela: [!UICONTROL Yesterday]. Primeiro, crie uma métrica numérica personalizada para `instances / clicks` usando a métrica de instâncias [!DNL Analytics] disponível. | Sinalizar uma proporção abaixo de 50% para investigação. Use o nome da métrica importada real e confirme se a métrica personalizada está disponível como uma condição de alerta. |
| Nenhuma exibição de página do Adobe Analytics | [!UICONTROL Campaign] | Exibições de página `= 0`<br>Janela: [!UICONTROL Yesterday]. Requer uma métrica de exibição de página [!DNL Analytics] importada disponível como uma condição de alerta. | Identifique campanhas sem exibições de página registradas. Revise a disponibilidade de tráfego e dados para distinguir a inatividade de um possível site ou problema de rastreamento. |
| Campanhas ativas sem um portfólio | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` E [!UICONTROL Portfolio] `=` [!UICONTROL unassigned]. | Identifique campanhas que podem precisar ser atribuídas a um portfólio. Verifique se a falta de uma atribuição é intencional. |
| Campanhas ativas sem um rótulo | [!UICONTROL Campaign] | [!UICONTROL Status] `= active` E classificação de rótulo `=` [!UICONTROL unassigned]. Exige que a coluna de classificação e o operador estejam disponíveis. | Identifique os rótulos ausentes que podem causar segmentação incompleta nos relatórios. Crie um modelo separado para cada classificação que você precisa verificar independentemente. |

Para exemplos que usam conversões ou métricas [!DNL Analytics], permita atrasos normais de relatórios e atribuição ao escolher a janela de dados e o tempo de notificação. Um alerta identifica condições correspondentes; ele não estabelece a causa de um problema.

## A visualização [!UICONTROL Custom Alerts]

Para abrir o painel [!UICONTROL Custom Alerts], clique em ![Alerta personalizado](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizado") no canto superior direito.

O painel [!UICONTROL Custom Alerts] inclui a exibição [!UICONTROL Alert Templates], que lista todos os modelos de alerta criados para a conta e a partir da qual você pode criar, editar, pausar, reativar e excluir modelos de alerta. A exibição [!UICONTROL Triggered Alerts] lista as instâncias de alerta geradas.

## Ações disponíveis

* [Exibir alertas disparados](#alert-view)

* [Exibir modelos de alerta personalizados](#alert-template-view)

* [Criar um modelo de alerta personalizado](#alert-template-create)

* [Editar um modelo de alerta personalizado](#alert-template-edit)

* [Pausar um modelo de alerta personalizado](#alert-template-pause)

* [Ativar um modelo de alerta personalizado](#alert-template-activate)

* [Excluir um modelo de alerta personalizado](#alert-template-delete)

<!-- Not available as of 5/22:  * [Export data for triggered alerts](#alert-export-data) -->

## Exibir alertas disparados {#alert-view}

1. Na parte superior direita de qualquer página, clique em ![Alerta personalizado](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizado").

1. Clique na guia **[!UICONTROL Triggered Alerts]**.

1. (Opcional) Filtre a lista para incluir alertas para um tipo de entidade específico ou procure uma string de texto no nome do modelo. As consultas de pesquisa não diferenciam maiúsculas de minúsculas.

## Exibir modelos de alerta personalizados {#alert-template-view}

1. No canto superior direito de qualquer página, clique em ![Alerta personalizado](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizado"), que será aberto na guia [!UICONTROL Alert Templates].

1. (Opcional) Filtre a lista para incluir alertas para um tipo de entidade específico ou procure uma string de texto no nome do modelo. As consultas de pesquisa não diferenciam maiúsculas de minúsculas.

1. (Opcional) Para exibir todos os critérios de um modelo de alerta, clique no número de critérios (como ![Botão de exemplos de critérios de alerta personalizados](/help/search-social-commerce/assets/custom-alert-criteria.png "Botão de exemplos de critérios de alerta personalizados").

## Criar um modelo de alerta personalizado {#alert-template-create}

Novos modelos de alerta têm o status &quot;[!UICONTROL Active]&quot;.

1. Siga um destes procedimentos:

   * Na parte superior direita de qualquer página, clique em ![Alerta personalizado](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizado") > **[!UICONTROL Create Custom Alert]**.

   * Na parte superior direita de qualquer página, clique em ![Alerta personalizado](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizado") > **[!UICONTROL View Custom Alerts]**, que abrirá a guia [!UICONTROL Alert Templates]. Clique em **[!UICONTROL Create Alert]**.

1. No formulário [!UICONTROL Create Custom Alert], especifique as [configurações de alerta](#alert-template-settings): **[!UICONTROL Alert name]**, **[!UICONTROL What entity to monitor?]**, **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** e **[!UICONTROL Notify me]**.

1. Clique em **[!UICONTROL Create Alert]**.

## Editar um modelo de alerta personalizado {#alert-template-edit}

1. No canto superior direito, clique em ![Alerta personalizado](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizado") > **[!UICONTROL View Custom Alerts]**, que será aberto na guia [!UICONTROL Alert Templates].

1. (Opcional) Filtre a lista para incluir alertas para um tipo de entidade específico ou procure uma string de texto no nome do modelo. As consultas de pesquisa não diferenciam maiúsculas de minúsculas.

1. Ao lado do nome do modelo, clique em ![Editar](/help/search-social-commerce/assets/edit-new.png "Editar").

1. No formulário [!UICONTROL Edit Custom Alert], edite as [configurações de alerta](#alert-template-settings), incluindo **[!UICONTROL Alert name]** e as configurações em **[!UICONTROL Alert me when]**, **[!UICONTROL Data Window]** e **[!UICONTROL Notify me]**.

   Você não pode alterar o tipo de entidade monitorada ao editar um modelo de alerta.

1. Clique em **[!UICONTROL Update Alert]**.

## Pausar um modelo de alerta personalizado {#alert-template-pause}

1. No canto superior direito, clique em ![Alerta personalizado](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizado") > **[!UICONTROL View Custom Alerts]**, que será aberto na guia [!UICONTROL Alert Templates].

1. (Opcional) Filtre a lista para incluir alertas para um tipo de entidade específico ou procure uma string de texto no nome do modelo. As consultas de pesquisa não diferenciam maiúsculas de minúsculas.

1. Na linha de modelo, selecione *[!UICONTROL Paused]*.

## Ativar um modelo de alerta personalizado {#alert-template-activate}

1. No canto superior direito, clique em ![Alerta personalizado](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizado") > **[!UICONTROL View Custom Alerts]**, que será aberto na guia [!UICONTROL Alert Templates].

1. (Opcional) Filtre a lista para incluir alertas para um tipo de entidade específico ou procure uma string de texto no nome do modelo. As consultas de pesquisa não diferenciam maiúsculas de minúsculas.

1. Na linha de modelo, selecione *[!UICONTROL Active]*.

## Excluir um modelo de alerta personalizado {#alert-template-delete}

Você pode excluir somente os modelos de alerta criados.

1. No canto superior direito, clique em ![Alerta personalizado](/help/search-social-commerce/assets/custom-alert.png "Alerta personalizado") > **[!UICONTROL View Custom Alerts]**, que será aberto na guia [!UICONTROL Alert Templates].

1. (Opcional) Filtre a lista para incluir alertas para um tipo de entidade específico ou procure uma string de texto no nome do modelo. As consultas de pesquisa não diferenciam maiúsculas de minúsculas.

1. Na linha de modelo, clique em ![Excluir](/help/search-social-commerce/assets/delete-new.png "Excluir").

1. Na caixa de mensagem de confirmação, clique em **[!UICONTROL Delete]**.

## Configurações do modelo de alerta personalizado {#alert-template-settings}

| Seção | Parâmetro | Descrição |
|--- |--- |--- |
| | [!UICONTROL Alert name] | Um nome exclusivo para o alerta. Deve incluir pelo menos cinco caracteres. |
| | [!UICONTROL What entity to monitor?] | (Somente novos modelos de alerta) O tipo de entidade a ser avaliado: <i>[!UICONTROL Portfolio]</i>, <i>[!UICONTROL Campaign]</i>, <i>[!UICONTROL Ad Group]</i>, <i>[!UICONTROL Keyword]</i>, <i>[!UICONTROL Ad]</i>, <i>[!UICONTROL Account]</i> ou <i>[!UICONTROL Product Group]</i>. |
| [!UICONTROL Alert me when] | \[Condições definidas\] | As condições para disparar o alerta no horário especificado em [!UICONTROL Notify me]. As colunas disponíveis variam de acordo com o tipo de entidade. Todas as condições são unidas usando a função booleana AND, o que significa que todas as condições especificadas devem ser atendidas.<ul><li><p>Para definir uma condição, faça o seguinte:</p><ol><li><p>No menu [!UICONTROL Select Condition], selecione um nome de coluna. Opcionalmente, digite uma sequência de texto para filtrar os nomes das colunas.</p></li><li><p>Defina a condição na coluna:</p><ul><li><p>(Condições sem campos de entrada) Clique em ![Seta para baixo](/help/search-social-commerce/assets/arrow-down-expand.png "Seta para baixo") ao lado do segundo menu e marque as caixas de seleção ao lado de cada valor a ser incluído.</p></li><li><p>(Todas as outras condições com campos de entrada) Select um operador no segundo menu e, em seguida, insira o valor aplicável.</p><p>Por exemplo, se você selecionou a coluna [!UICONTROL Clicks] e deseja retornar apenas linhas com mais de 100 cliques, selecione [!UICONTROL greater than] e insira 100 no campo de entrada.</p><p>Dependendo do tipo de dados, os operadores disponíveis podem incluir <i>[!UICONTROL greater than]</i>, <i>[!UICONTROL less than]</i>, <i>[!UICONTROL equals]</i>, <i>[!UICONTROL contains]</i>, <i>[!UICONTROL doesn't contain]</i>, <i>[!UICONTROL starts with]</i>, <i>[!UICONTROL ends with]</i>, <i>[!UICONTROL no value]</i>, <i>[!UICONTROL has value]</i>, <i>[!UICONTROL before]</i>, <i>[!UICONTROL after]</i> ou <i>[!UICONTROL no date]</i>.</p><p>Para métricas numéricas com suporte, você também pode selecionar [!UICONTROL increases by] ou [!UICONTROL decreases by] para comparar o desempenho entre intervalos de datas. Esses operadores não estão disponíveis para propriedades como [!UICONTROL Budget]. Insira um valor positivo para identificar um aumento ou diminuição de pelo menos esse valor e selecione a [!UICONTROL Date comparison format] descrita abaixo.</p><p>**Observação:** os valores de texto não diferenciam maiúsculas de minúsculas. Por exemplo, se você filtrar por campanhas com &quot;loan&quot; no nome, os resultados poderão incluir &quot;Consumer Loans&quot; e &quot;loan applications&quot;.</p></li></ul></li></ol></li><li><p>Para adicionar outra condição, clique em [!UICONTROL Add Condition] e defina a condição na nova linha.</p></li><li><p>Para remover uma condição, clique em ![Excluir](/help/search-social-commerce/assets/delete.png "Excluir") ao lado da condição.</p></li></ul> |
| [!UICONTROL Alert me when] | [!UICONTROL Date comparison format] | (Quando pelo menos uma condição usa [!UICONTROL increases by] ou [!UICONTROL decreases by]) Como expressar a alteração entre o período selecionado e o período de comparação:<ul><li><i>[!UICONTROL Variance(#)]</i> (o padrão): expresse a alteração como um valor numérico. Os valores da condição de comparação mostram um sufixo #.</li><li><i>[!UICONTROL Percentage(%)]</i>: Expresse a alteração como uma porcentagem. Os valores da condição de comparação mostram um sufixo %.</li></ul>O formato selecionado se aplica a todas as métricas que usam comparação de datas no alerta. Não afeta outras condições. Alterar o formato não converte os valores inseridos; revise e ajuste os valores da condição de comparação conforme necessário. |
| [!UICONTROL Data Window] | [!UICONTROL Select date range] | O intervalo de datas em andamento para o qual avaliar as condições do alerta. As métricas são avaliadas de forma agregada ao longo do intervalo de datas. Select uma predefinição, de *[!UICONTROL Yesterday]* a *[!UICONTROL Last 180 Days]*, ou selecione *[!UICONTROL Custom]* para especificar um deslocamento de [!UICONTROL Window length] e [!UICONTROL Starting from]. As janelas personalizadas são intervalos relativos, não datas fixas do calendário, e avançam conforme o alerta é executado.<br><br>Para condições que usam [!UICONTROL increases by] ou [!UICONTROL decreases by], o Search, Social e Commerce seleciona automaticamente o período de comparação imediatamente anterior da mesma duração. Por exemplo, compara [!UICONTROL Last 7 Days] com [!UICONTROL Previous 7 Days]. Uma janela personalizada de sete dias é comparada com os sete dias imediatamente anteriores a essa janela. |
| [!UICONTROL Data Window] | [!UICONTROL Window length] | (Quando [!UICONTROL Custom] é selecionado) O número de dias no intervalo acumulado. Insira um número inteiro de pelo menos 1. O valor inicial é de 7 dias. |
| [!UICONTROL Data Window] | [!UICONTROL Starting from] | (Quando [!UICONTROL Custom] é selecionado) O deslocamento, em dias, usado para posicionar o intervalo em andamento. Insira um número inteiro de pelo menos 1. O valor inicial é de 1 dia. Revise o intervalo calculado mostrado abaixo dos campos de janela personalizada. Os valores salvos são restaurados quando você edita o modelo de alerta. |
| [!UICONTROL Notify me] | [!UICONTROL Trigger frequency] | A frequência com que o alerta verifica as condições especificadas e, quando todas as condições são atendidas, envia notificações por email. Select [!UICONTROL Daily], [!UICONTROL Weekly] ou [!UICONTROL Every month] e selecione o dia e a hora aplicáveis. **Observação:** esse valor não afeta o período de avaliação. |
| [!UICONTROL Notify me] | [!UICONTROL Email Recipients] | (Editável somente pelo criador do modelo de alerta; somente leitura para todos os outros) Usuários registrados de pesquisa, social e Commerce para os quais enviar notificações quando um alerta for acionado. Por padrão, o nome da sua conta de usuário é selecionado. Opcionalmente, adicione ou remova usuários com acesso aos dados do anunciante.<br><br>Quando o alerta inclui até 1000 registros, uma versão CSV do alerta é anexada à mensagem de email. |

<!-- Confirm the intended Starting from offset before adding a dated example. The current UI derives the window start by adding Window length and Starting from, rather than treating Starting from as the window's ending date. -->

<!--

Not available as of 5/22:

## Export data for triggered alerts {#alert-export-data}

You can export data for a triggered alert or data for the most recently triggered alert for an alert template as a [!DNL Microsoft Excel] workbook ([XLS](/help/search-social-commerce/glossary.md#w-x) file), a tab-separated values ([TSV](/help/search-social-commerce/glossary.md#s-t)) file, or a comma-separated values ([CSV](/help/search-social-commerce/glossary.md#c-d)) file. Downloadable reports are available for ten days after the alert is triggered and are then automatically deleted.

1. Do either of the following:

   * (To export data for the most recently triggered alert for an alert template) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

   * (To export data for a specific triggered alert) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"). Click **[!UICONTROL Triggered Alerts]**.

1. In the [!UICONTROL Export] column next to the template or report name, click the name of a format, and then open or save the file according to your browser's normal procedure:

   * **[!UICONTROL XLS]:** For an [!DNL Excel] workbook with a single worksheet (XLS). The report includes one worksheet, labeled at the top with the parameters, with one row for each included component when data for the component is available. Rows with no data are omitted. Basic reports include a total for each numeric column.

   * **[!UICONTROL TSV]:** For a TSV file. The report includes the parameters and one row for each included component.

   * **[!UICONTROL CSV]:** For a CSV file. The report includes the parameters and one row for each included component.

-->
