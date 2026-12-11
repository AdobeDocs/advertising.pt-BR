---
title: Perguntas frequentes sobre relatórios personalizados
description: Saiba mais sobre relatórios personalizados, incluindo relatórios domésticos e relatórios de análise do caminho de conversão.
exl-id: 3ffd178e-de41-4663-b85f-bd8ce3eb0dad
TQID: https://experienceleague.adobe.com/3AN4vKu3BF-c4jwMusI402Z7lTLY0Nf30uwLZWBUE1E
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '1443'
ht-degree: 0%
---
# Perguntas frequentes sobre relatórios personalizados

## [!DNL Google Sheets] destinos conectados a [!DNL Google Data Studio]

### O DSP se conecta diretamente a [!DNL Google Data Studio]?

Não. A DSP fornece dados de relatório personalizados para [!DNL Google Sheets] usando um destino [!DNL Google Sheets]. Você pode conectar a planilha ao [!DNL Google Data Studio] usando seu conector [!DNL Google Sheets] nativo. Consulte &quot;[Usar dados de relatório personalizados no Google Data Studio](report-google-data-studio.md)&quot;.

### Um novo relatório do DSP atualiza imediatamente meu painel?

A entrega de relatórios do DSP e a atualização de dados [!DNL Google Data Studio] são separadas. Verifique os dados mais recentes na planilha e as configurações de atualização da fonte de dados em [!DNL Google Data Studio].

### É possível enriquecer os dados do relatório com dados de outras fontes?

Sim. Use uma planilha dedicada para entrega do DSP e mantenha os dados e fórmulas de enriquecimento em planilhas separadas. Não configure relatórios diferentes para gravar na mesma planilha de entrega.

## Relatórios de conversão

### Qual a diferença entre o relatório [!UICONTROL Conversion] e o relatório [!UICONTROL DSP Self-Attributed Conversions]?

Ambos os relatórios usam as mesmas dimensões, métricas e modelos de atribuição, incluindo detalhamentos de click-through e view-through.

Na maioria dos relatórios, incluindo o relatório [!UICONTROL Conversion], uma conversão é creditada ao último clique antes da conversão. Quando um cliente vê um anúncio do DSP e depois clica em um anúncio de pesquisa antes da conversão, essa exposição do DSP geralmente não aparece nos números de conversão.

No entanto, o relatório [!UICONTROL DSP Self-Attributed Conversions] conecta as conversões de volta às impressões do DSP e aos cliques que as precederam, para que você possa entender a contribuição mais ampla do DSP para a jornada. Pense nesse relatório como uma visão complementar da contribuição da DSP, não como uma correção para o relatório [!UICONTROL Conversion]. É mais útil para anunciantes que usam Advertising DSP e Advertising Search, Social e Commerce.

Como os dois relatórios usam métodos diferentes para conectar conversões a anúncios, os totais de sua métrica não corresponderão. Isso é esperado, não uma discrepância.

## Relatórios do agregado

### O relatório [!UICONTROL Household Reach & Frequency]

#### Qual a diferença entre os relatórios do [!UICONTROL Household Reach & Frequency] e de outros relatórios personalizados?

O relatório [!UICONTROL Household Reach & Frequency] mede o alcance, a impressão e a frequência em várias dimensões em um nível doméstico com base no endereço IP. Os outros relatórios personalizados são gerados no nível do dispositivo ou do cookie.

Por exemplo, mesmo que uma impressão seja transmitida a três dispositivos em uma família, a métrica Casa única atingida é uma.

##### Dimensões suportadas

O relatório [!UICONTROL Household Reach & Frequency] oferece suporte às [seguintes dimensões](/help/dsp/reports/report-columns.md): &quot;[!UICONTROL Campaign],&quot; &quot;[!UICONTROL Package],&quot; &quot;[!UICONTROL Placement],&quot; &quot;[!UICONTROL Site/Apps]&quot; (que não fornece acesso a métricas de sobreposição), &quot;[!UICONTROL Media Type],&quot; &quot;[!UICONTROL Feed Type],&quot; &quot;[!UICONTROL Device],&quot; &quot;[!UICONTROL Publisher],&quot; &quot;[!UICONTROL Audience],&quot; &quot;[!UICONTROL Creative Length]&quot; e ao posicionamento criado pelo usuário &quot;[!UICONTROL Tags].&quot; |

##### Métricas compatíveis

As [métricas disponíveis](/help/dsp/reports/report-columns.md) incluem:

* Métricas de sobreposição: [!UICONTROL Frequency Overlap], [!UICONTROL Measurable Impressions (Overlap)] e [!UICONTROL Unique Household (Overlap)].

  Métricas de sobreposição são os valores que ocorrem apenas para a dimensão ou combinação de dimensões relatada, e não para outras dimensões. <!-- For example, it might show the ?? -->

* Métricas não sobrepostas: [!UICONTROL Frequency], [!UICONTROL Incremental Household Reached], [!UICONTROL % Incremental Household Reached], [!UICONTROL Impressions], [!UICONTROL Measurable Impressions] e [!UICONTROL Unique Household Reached]

Métricas de conversão e metas personalizadas não são compatíveis.

#### Qual é a diferença entre as métricas de sobreposição e não sobreposição?

A figura a seguir mostra três métricas (Família única atingida, Família incremental atingida e Família incremental (sobreposição)) para três campanhas (A, B e C).

![Ilustração de métricas de sobreposição doméstica](/help/dsp/assets/household-overlap-metrics-illustration.png "Ilustração de métricas de sobreposição doméstica")

* Unique Household Reached (Total) fornece a Unique Household atingida por cada uma das campanhas ou a área total de cada um dos círculos. Na figura, Agregado único alcançado por A = Agregado incremental alcançado por A + (A+B) + (A+C) + (A+B+C)

* Domicílio Incremental Alcançado é o Domicílio Único que foi alcançado apenas por uma campanha. Na figura, Família Incremental Alcançada por A, B, C são a Família Incremental Alcançada por A, B, C respectivamente.

* Família Incremental (Sobreposição) é a Família Exclusiva atingida pela campanha ou combinação de campanhas. Na figura, o agregado incremental alcançado por A, C é A+C.

#### Fluxo de trabalho (WRK)

Siga as etapas normais para [criar um relatório personalizado](report-create.md).

O relatório [!UICONTROL Household Reach & Frequency] pode incluir apenas uma dimensão. Também pode incluir a) métricas de sobreposição por qualquer dimensão, exceto por sites/aplicativos ou b) métricas de não sobreposição, mas não ambas.

#### Quais são algumas limitações do relatório [!UICONTROL Household Reach & Frequency]?

Relatórios com interseções de saída de métricas de sobreposição de até três valores. Por exemplo, se você usar a métrica [!UICONTROL Unique Household (Overlap)] para 10 posicionamentos, será possível ver os ambientes únicos alcançados por posicionamentos individuais, ambientes comuns alcançados por uma combinação de dois posicionamentos quaisquer e ambientes comuns alcançados por combinações de três posicionamentos quaisquer. Não é possível ver famílias comuns atingidas por quatro ou mais posicionamentos.

Para dimensões diferentes de campanha, pacote ou posicionamento, o relatório suporta até 10 valores em cada dimensão. Por exemplo, para gerar um relatório [!UICONTROL Unique Household Reached] para a dimensão [!UICONTROL Audience], o número de públicos-alvo únicos deve ser menor ou igual a 10. Se você incluir mais de 10 públicos-alvo exclusivos, será gerado um relatório em branco.

#### Por que a frequência e os valores de alcance exclusivos são diferentes entre meus relatórios [!UICONTROL Custom] e o relatório [!UICONTROL Household Reach & Frequency]?

Essas métricas nos relatórios [!UICONTROL Household] são calculadas com a contagem real de endereços IP, enquanto as métricas no relatório [!UICONTROL Custom] usam números estimados calculados com modelos. No entanto, a discrepância deve ser inferior a 10%.

#### Como configurar o relatório para a dimensão [!UICONTROL Placement Tags]?

Para criar marcas para o posicionamento, [abra as configurações de posicionamento](/help/dsp/campaign-management/placements/placement-edit.md) e insira valores no campo [[!UICONTROL Placement Tags]](/help/dsp/campaign-management/placements/placement-settings.md).

Quando um posicionamento inclui várias tags, o relatório considera a string inteira como uma tag. O relatório inclui uma linha para cada sequência exclusiva.

### O relatório [!UICONTROL Household Conversions]

#### Quais métodos de atribuição são suportados no relatório [!UICONTROL Household Conversions]?

Há suporte para dois tipos de métodos de atribuição:

* [!UICONTROL Unique]: Conta o número de vezes que um valor de dimensão (como um dispositivo ou posicionamento) estava no caminho para conversão.

* [!UICONTROL Multi-Touch Attribution (MTA)]: distribui o crédito de cada conversão com base na frequência de ocorrência do valor da dimensão (como um dispositivo ou posicionamento) no caminho para a conversão. Por exemplo, se houvesse um total de 10 impressões antes da conversão, com 8 no CTV e 2 no Mobile, então 80% do crédito (0,8) é dado para telas de CTV e 0,2 para o Mobile.

#### Como os relatórios de conversão doméstica diferem dos relatórios de view-through de CTV no Adobe Analytics?

* Em [!DNL Analytics], o relatório [!DNL CTV View-Through Conversion] mostra o número de conversões para as quais uma impressão de CTV foi o último ponto de contato antes da conversão. Por outro lado, o relatório [!UICONTROL Household Conversions] do DSP mostra o número de famílias exclusivas que foram expostas a uma impressão de CTV em qualquer ponto dentro da janela de retrospectiva definida antes da conversão.

* Em [!DNL Analytics], a lógica de atribuição atribui conversões exclusivamente ao último ponto de contato do Adobe Advertising. Por outro lado, o relatório do DSP [!UICONTROL Household Conversions] dá suporte a modelos de atribuição adicionais, *[!UICONTROL Unique]* e *[!UICONTROL Multi-Touch Attribution (MTA)]*.

* Os dados do relatório do [!DNL Analytics] são particularmente valiosos para serem analisados por canais de marketing, métricas de envolvimento com o site e assim por diante. O relatório [!UICONTROL Household Conversions] do DSP oferece insights mais granulares ao permitir que os dados de conversão sejam divididos por várias dimensões, como tipo de mídia e editor.

### [!UICONTROL Household Reach & Frequency] e [!UICONTROL Household Conversions] relatórios vs. dados de [!DNL Advanced Measurement Services]

Para relatórios avançados sobre alcance e frequência ou conversões domésticos, a [[!DNL Strategic Advertising Consulting] equipe](/help/dsp/introduction/advanced-measurement-services.md) pode fornecer relatórios altamente personalizáveis, juntamente com recomendações estratégicas holísticas. Para obter mais informações sobre [!DNL Advanced Measurement Services], contate a equipe de conta da Adobe.

#### Se eu já estiver usando o [!DNL Advanced Measurement Services], por que devo usar os relatórios [!UICONTROL Household Reach & Frequency] e [!UICONTROL Household Conversions]?

Os relatórios [!UICONTROL Household Reach & Frequency] e [!UICONTROL Household Conversions] capacitam os clientes a obter métricas de alcance, frequência e conversão de nível doméstico, respectivamente, de forma independente e em tempo real.

#### Posso usar os relatórios [!UICONTROL Household Reach & Frequency] e [!UICONTROL Household Conversions] e o [!DNL Advanced Measurement Services]?

O caso de uso ideal é usar o relatório [!UICONTROL Household] e os serviços de relatórios e consultoria [!DNL Advanced Measurement Services] juntos. Considere o relatório [!UICONTROL Household] como transacional, destinado a informar otimizações diárias, e [!DNL Advanced Measurement Services] como mais estratégico, destinado a informar aprendizados holísticos e vantagens vinculados a objetivos comerciais abrangentes.

## Relatórios de análise do caminho de conversão

### Como o relatório [!UICONTROL Path to Conversion] se compara aos relatórios criados por [!DNL Advanced Measurement Services] e pelo Adobe Analytics Analysis Workspace?

| | Relatório de [!UICONTROL Path to Conversion] | Efeito de Halo dos Serviços de Medição Avançados nos Relatórios de Pesquisa | Relatórios no Analysis Workspace |
| --- | --- | --- |---|
| Valor para o cliente | Gerar um relatório personalizado de autoatendimento para entender quais caminhos da jornada de anúncios levaram a mais conversões para aumentar a otimização | Compreender a influência das táticas de TV conectada (CTV) nos cliques de pesquisa | Entenda a influência de seu investimento holístico em Adobe Advertising, juntamente com outros canais de marketing, nos cliques de pesquisa |
| Nível da família | Sim | Sim | Não |
| O CTV é compatível? | Sim | Sim | Sim |
| Metodologia de atribuição | O evento de último toque (impressão ou clique) deve estar dentro da janela da pasta de pesquisa. | Únicos | Último contato |
| | Pontos de interação mais de 30 dias antes do evento de último toque são considerados para o caminho de conversão. | (O CTV recebe crédito, independentemente de onde a exposição ao CTV ocorre no caminho para clicar do usuário) | (O CTV recebe crédito se a impressão for o último evento na janela de pesquisa E não houver clique pago de outros formatos antes ou depois da exposição do CTV) |
| Nível de relatório | Granular | Granular | Amplo |
| | (Tipo De Canal, Creative/Ad, Palavra-Chave, Caminhos, Duração, Tempo Para Conversão) | (Tática de CTV, aplicativo/editor de CTV) | (Adobe Advertising e outros canais de marketing) |
| Canais de marketing | DSP + Search (do Search, Social e Commerce) | DSP + Search (do Search, Social e Commerce) | Canais de marketing não rastreados pela ID EF de clickthrough do Adobe Advertising (como Pesquisa orgânica, Social orgânico, Email e Afiliado) |
| Métricas de conversão compatíveis | Métricas rastreadas usando o pixel de evento do Adobe Advertising (AMO ID) e o rastreamento do Adobe Analytics | Cliques (sem conversões) | Métricas rastreadas usando o rastreamento do Adobe Analytics |

Para obter mais informações sobre o Efeito Halo dos Serviços de Medição Avançados nos Relatórios de Pesquisa, consulte &quot;[Soluções de medição avançadas](/help/dsp/introduction/advanced-measurement-services.md)&quot;.

>[!MORELIKETHIS]
>
>* [Sobre relatórios personalizados](/help/dsp/reports/report-about.md)
>* [Criar um relatório personalizado](/help/dsp/reports/report-create.md)
>* [Editar um relatório personalizado](/help/dsp/reports/report-edit.md)
>* [Configurações de relatório personalizado](/help/dsp/reports/report-settings.md)
>* [Colunas de relatório disponíveis](/help/dsp/reports/report-columns.md)
