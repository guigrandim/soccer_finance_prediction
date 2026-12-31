# Etapa 06 — Análise exploratória

**Status:** aprovada. 06.1 e 06.2 validadas. 06.3 validada. 06.3.1 executada, aguardando validação.

## Objetivo e recortes

Descrever os perfis de desempenho, avaliar as cinco hipóteses escolhidas no 04.3, identificar variáveis que carregam informação semelhante e investigar a equivalência entre cartoletas e euros. A variável resposta do modelo é o preço mediano em cartoletas das participações confirmadas do perfil. As hipóteses sobre valorização usam a variação publicada por rodada, em cartoletas.

- Usar os 4.675 cortes civis consolidados dos 11.576 perfis por rodada de treino de 2023–2024 como ponto de partida para 06.1 e 06.3. Manter a distinção entre zero observado, ausência e scout inaplicável.
- No 06.2, usar registros de atleta por rodada de 2023–2024, com o recorte de elegibilidade específico de cada hipótese. As conclusões são exploratórias porque reutilizam observações do 04.3.
- Manter 2025 para validação de modelagem e 2026 para teste final. As análises desta etapa não usam os dois períodos para selecionar features, janelas ou modelos.

## 06.1 — Análise univariada

Mostrar cobertura, variabilidade e extremos da resposta em cartoletas e das explicativas. Selecionar gráficos de distribuição e boxplots para as variáveis mais relevantes, com unidades e tamanho da amostra. Para scouts especializados, usar a população da posição elegível. Sinalizar perfis com pouco histórico por scout e extremos plausíveis.

## 06.2 — Avaliação das cinco hipóteses

| Hipótese | Comparação planejada |
| --- | --- |
| H1 — Desempenho relativo | Comparar rodadas acima e abaixo da média anterior do mesmo atleta, dentro de cada temporada. Mostrar taxas por atleta e conferir faixas de preço anterior. |
| H2 — Preço de partida | Cruzar faixas de pontuação e preço anterior dentro de posição e temporada. Verificar o padrão em recortes de média anterior semelhante. |
| H4 — Participação | Comparar altas, quedas e estabilidade para quem jogou, quem ficou fora e quem tem participação desconhecida. Mostrar cobertura por temporada. |
| H6 — Posição | Comparar taxas de alta entre posições em faixas de pontuação e preço anterior semelhantes, verificando se o padrão se repete de um ano ao outro. |
| H8 — Assimetria | Comparar magnitudes medianas para surpresas positivas e negativas de tamanho semelhante, dentro de posição e faixa de preço anterior. |

Reportar registros e atletas distintos. Para cada hipótese, apresentar ao menos um gráfico que exponha diretamente o contraste investigado (taxas, faixas, grupos ou magnitudes), com legenda, unidade e tamanho da amostra, junto de tabela com os valores e denominadores. Quando a cobertura ou a consistência forem insuficientes, classificar a evidência como inconclusiva. Usar 20 registros e 10 atletas distintos por grupo como referência inicial para comparações por faixa. Indicar que observações do mesmo jogador se repetem e que as comparações não identificam causalidade.

## 06.3 — Análise multivariada

Examinar correlações numéricas com Spearman, incluindo suporte de valores conhecidos, e mostrar heatmap comparativo entre features. Calcular V de Cramér para pares de explicativas categóricas elegíveis quando houver variação e cobertura suficientes e mostrar heatmap comparativo. Complementar os heatmaps com painéis de ranking das associações mais fortes: |rho| de Spearman e V de Cramér em painéis separados, identificando escalas e cobertura; as métricas não são equivalentes. Destacar features que correspondem às hipóteses selecionadas, sem substituir os gráficos e vereditos da análise bivariada. Para relações entre categoria e variável numérica, usar resumos por grupo. Examinar separadamente a dependência temporal entre perfis consecutivos do mesmo jogador, considerando a sobreposição de histórico.

### 06.3.1 — Diagnóstico do preço

Examinar persistência do preço inicial confiável aos 10, 15, 20 e 25 jogos, dispersão entre semelhantes, ações decisivas e participação. Controlar posição, exposição e ano. Repetir sem o primeiro preço na mediana. Usar somente atributos esportivos para definir semelhança.

## 06.4 — Equivalência financeira entre cartoletas e euros

**Pergunta central** — Quanto representa uma cartoleta em euros na amostra vinculada e em quais perfis essa relação parece estável?

Cruzar as avaliações BRA1 elegíveis de 03.11 com os perfis acumulados de 05.2. As 306 avaliações preliminares de 2023–2024 tinham ao menos uma participação anterior. Recalcular a cobertura com dez ou mais participações confirmadas na temporada, sem exigir sequência. Usar uma linha por atleta e data de avaliação e apenas informações disponíveis estritamente antes da publicação.

Calcular `eur_por_cartoleta = market_value_in_eur / preco_mediano_alvo` para valores positivos. A razão é exclusivamente descritiva. Seguir os [controles contra circularidade financeira](metodologia.md#risco-de-circularidade-financeira). A dispersão entre atletas e a incerteza sobre a mediana são medidas distintas. O intervalo da mediana não serve como faixa individual de preço.

| ID | Pergunta | Gráfico e comparação |
| --- | --- | --- |
| HF1 | Mais C$ correspondem a maior avaliação em euros? | Dispersão e correlações em escala original e logarítmica |
| HF2 | Uma taxa única parece plausível? | Distribuição da razão e desvios da proporcionalidade por segmento |
| HF3 | A equivalência varia por posição? | Boxplots de EUR/C$ e medianas por posição |
| HF4 | A equivalência cresce nas faixas mais caras? | Boxplots por faixa e tendência de EUR contra C$ para conferir o efeito do denominador comum |
| HF5 | A relação permanece estável entre temporadas? | Medianas e dispersão por ano, com composição por posição |
| HF6 | A mediana acumulada representa melhor o mercado que a média ou o último preço? | Dispersões e associações nos mesmos atletas e datas |
| HF7 | A equivalência varia com a participação? | Dispersão por taxa de participação e cobertura da flag |
| HF8 | A idade influencia a associação em perfis comparáveis? | Dispersão por idade na avaliação, posição e faixa de C$, se houver nascimento confiável |
| HF9 | A regularidade está associada à equivalência? | Boxplots por dispersão dos pontos entre atuações com média semelhante |
| HF10 | A relação entre C$ e EUR muda de forma entre posições? | Dispersões por posição em escalas comuns e tendências por grupo |

Para cada hipótese, informar gráfico, tabela, registros, atletas distintos, medida, interpretação, relevância e veredito exploratório. Registrar como inconclusivos recortes sem suporte. Em HF2 e HF6, reservar a conclusão preditiva para a comparação em 09.8 e a confirmação em 11.2. Levar gráficos de resíduos fora da amostra para essas etapas.

## Critérios de aceitação

- O notebook mostra a amostra usada, o alvo, as unidades, a cobertura e os limites de interpretação.
- O 06.2 entrega gráficos e tabelas e um veredito sustentada, contrariada ou inconclusiva para cada hipótese. A síntese tem as colunas `Hipótese | Pergunta | Resposta | Justificativa | Relevância`.
- As análises respeitam as regras documentadas de posição, participação e disponibilidade temporal. O diagnóstico registra implicações para a Etapa 07, preservando os cortes principais.
- O 06.4 reconcilia as 306 candidatas com a amostra final, reporta perdas, viés potencial de vínculo e incerteza por atleta. Se a cobertura impedir a análise, identifica os recortes inviáveis e a ação necessária.
- A síntese distingue hipóteses financeiras das cinco esportivas e indica quais métodos seguem para comparação. Não fixa uma taxa operacional nem usa 2025 ou 2026 para a exploração.

### Recortes após a revisão

Na 06.1 e 06.3, usar os 4.675 cortes civis de treino e reportar suporte por atleta. Na 06.2, manter o recorte de rodada e um gráfico e tabela por hipótese. Na 06.4, reconciliar 306 avaliações preliminares com 147 elegíveis (48 de 2023 e 99 de 2024). O encerramento da rodada continua como aproximação principal. O cenário de três dias é uma sensibilidade. Incluir HF11 (seleção dos vínculos), HF12 (dispersão entre semelhantes), HF14 (extensão do histórico) e HF17 (peso igual por atleta). Seguir o plano de revisão para as hipóteses complementares.

#### Síntese da 06.1

- **Quanto custa um atleta típico?** A mediana foi de C$ 5,68. Metade dos perfis ficou entre C$ 4,26 e C$ 7,60.
- **Onde o erro pesa mais?** Em 38,3% dos perfis, o preço foi de até C$ 5. Nessa faixa, o mesmo erro em cartoletas gera um erro percentual maior.
- **Quem concentra os preços extremos?** Meias e atacantes responderam por 105 dos 121 perfis acima do limite estatístico. Mantivemos esses casos para avaliar o erro por faixa.
- **Dez atuações garantem dez registros por ação?** Não. Em 228 perfis, as médias de gols e assistências usaram menos de dez jogos conhecidos.

### Síntese da 06.2

**Três hipóteses sustentadas, uma inconclusiva e uma contrariada.** Os resultados descrevem a variação do preço por rodada no Cartola em 2023 e 2024.

| Hipótese | Pergunta | Resposta | Justificativa | Relevância |
|---|---|---|---|---|
| H1 | Superar a própria média aumenta a frequência de valorização? | Sustentada | A taxa de alta foi maior nas 6 comparações. | Comparar o atleta com seu histórico. |
| H2 | Atletas mais caros precisam entregar mais para valorizar? | Sustentada | Com pontuação semelhante, os mais caros valorizaram menos em 31 de 34 comparações. | Considerar o preço inicial ao interpretar a alta. |
| H4 | A participação aumenta a oscilação do preço? | Sustentada | Sem jogar, o preço ficou estável em mais de 99% dos registros. Em campo, em menos de 1%. | Distinguir inatividade de desempenho regular. |
| H6 | A posição influencia consistentemente a valorização? | Inconclusiva | Só 14 de 27 comparações mantiveram o mesmo resultado nos dois anos. | Evitar uma regra fixa de valorização por posição. |
| H8 | Uma atuação ruim penaliza mais do que uma boa recompensa? | Contrariada | Para desvios semelhantes da média, o ganho mediano superou a perda em 19 de 21 grupos com alta e queda. | Evitar presumir uma penalização maior por jogo ruim. |

### Síntese da 06.3

- **Quais entradas se repetem?** Cartões amarelos e frequência de jogos com cartão (ρ = 0,973), finalizações para fora e frequência de finalização (0,898), gols e frequência de ação decisiva (0,833) compartilham ações na construção. Comparar versões na seleção de variáveis.
- **O que muda por posição?** A associação da posição com ter marcado gol (V = 0,428) supera a de ter dado assistência (0,329). Isso ajuda a interpretar H6. O resultado mede ocorrência no histórico e não demonstra efeito sobre valorização.
- **Os cortes trazem informação nova?** Mesmo após nova atuação, o preço mediano preserva quase toda a ordenação (ρ = 0,998 em 2.547 pares), mas fica idêntico em apenas 6,9%. A tendência varia mais (ρ = 0,704). Essas correlações agrupam pares de vários atletas e refletem também diferenças entre jogadores.
- **Como usar na validação?** Na 07, manter a ordem temporal, verificar janelas sobrepostas e recalcular pesos por atleta e temporada dentro de cada treino. Participação informa H4. Tendência e dispersão contextualizam H1 e H8. A relação de H2 com o preço inicial será examinada na 06.3.1.

### 06.3.1 — O primeiro preço ainda distingue atletas com desempenho parecido?

Treino de 2023–2024. Usamos o preço da primeira atuação confirmada em cada temporada. A abertura de 2023 foi excluída. Os marcos seguem a ordem dos registros e podem compartilhar a mesma data de liberação. São comparações retrospectivas. Y1 é a mediana em C$, Y2 a média e Y3 o último preço. Y4 e Y5 registram a mudança absoluta e relativa desde o primeiro preço. O intervalo de 95% usa 400 reamostragens por atleta.

Dentro de cada posição, ano e marco, formamos pares pela menor distância de pontuação média disponível, até 0,5 ponto. Cada atleta entra uma vez por estrato. Para comparar atributos, subtraímos o preço de quem tem o menor valor do atributo do preço de quem tem o maior. Excluímos empates no atributo e exigimos dez jogos conhecidos para ações.

#### Síntese da 06.3.1

| Pergunta | Resultado exploratório |
|---|---|
| O primeiro preço continua associado à mediana? (HP1 e HP6) | Sim. Mesmo retirando a primeira observação, a correlação caiu de 0,847 para 0,782 nos mesmos 172 atletas. Todos são de 2024. A faixa verde mostra o intervalo de 95% da amostra variável sem o primeiro preço. |
| Atletas semelhantes custam o mesmo? (HP7) | Aos dez jogos, a diferença mediana foi de C$ 1,76. Em 90,9% dos 375 pares sem empate, o mais caro na primeira atuação manteve a maior mediana sem o primeiro preço. |
| Mais ações decisivas acompanham preço maior? (HP4) | Em 45,4% de 423 pares com frequências distintas. O recorte não aponta prêmio consistente. |
| Maior participação acompanha preço maior? (HP5) | Em 49,9% de 770 pares. A diferença mediana foi inferior a um centavo de cartoleta em módulo. |

As 830 duplas ao longo dos marcos envolvem 588 jogadores, com repetição. Pontuação próxima pode reunir estilos de jogo diferentes. O primeiro preço pode refletir expectativas e qualidade anterior. A análise não isola sua causa. Manter Y1 como referência do Cartola e o primeiro preço fora das entradas. HP2, HP3 e HP10 têm comparações descritivas. HP8 e HP9 ficam registradas para aprofundar forma recente e posição.

#### 06.3.1 — Qual preço representa melhor a produção?

Comparamos mediana (Y1), média (Y2) e preço da última atuação (Y3) nos mesmos marcos de treino. Dentro de posição, temporada e número de jogos, usamos postos percentuais centrados. Para avaliar os pontos, descontamos a associação linear dos postos com o primeiro preço. Para avaliar o primeiro preço, fazemos o inverso. A produção prévia exclui o jogo do marco. A sensibilidade ao primeiro registro altera Y1 e Y2. Y3 já usa só o último preço.

A estabilidade mede a mudança absoluta desde a atuação anterior. O percentil 90 indica o limite que contém 90% das mudanças. O cruzamento em euros é descritivo, com os cortes conservadores de treino. A associação não mede erro de previsão.

#### Decisão sobre o alvo

- **Produção.** Em 1.783 perfis de 594 atletas, Y3 teve a maior associação parcial com pontos (0,795). Ao excluir o jogo mais recente da pontuação, a diferença para Y1 caiu de 0,097 para 0,019.
- **Estabilidade.** A mudança mediana por atuação foi de C$ 0,040 em Y1, C$ 0,033 em Y2 e C$ 0,400 em Y3. Y2 foi o mais estável e o mais associado ao primeiro preço. Retirar a primeira observação de Y1 reduziu a associação com o preço inicial de 0,885 para 0,876.
- **Euros.** Em 147 avaliações de 116 atletas, Spearman variou entre 0,157 e 0,165. Nenhum alvo apresentou vantagem financeira clara. Os jogadores se repetem e a pontuação faz parte do próprio fantasy.
- **Proposta.** Manter Y1 como referência provisória de temporada. Comparar Y3 e Y2 na mesma tarefa em euros, com previsões fora da amostra e regressão direta pelos scouts como referência. Decidir pelo erro em euros e pela utilidade para a decisão do clube.

#### 06.3.1 — Um índice esportivo acompanha melhor o mercado?

Experimento do Modelo A. Cada ação recebe um percentil de 0 a 100 entre jogadores da mesma posição e temporada com dez atuações e histórico disponível antes da avaliação. Empates recebem o posto médio. Menos gols sofridos, cartões e faltas cometidas rendem notas maiores. A regularidade mede a frequência de jogos com uma ação típica da posição. Algumas ações também compõem a produção.

O índice equilibrado dá 25% a cada dimensão. A segunda versão atribui 55% à produção e 15% a cada outra dimensão. A terceira retira a participação e divide o peso entre as três restantes. Os pesos são hipóteses. Nenhum preço participa da nota. O suporte de dez jogos conhecidos se refere à regularidade.
Em 147 avaliações de 116 jogadores, Spearman com euros foi 0,164 para Y1, 0,226 para o percentil de Y1 na mesma referência por posição, 0,265 para produção isolada e 0,266 para o índice com 55% em produção. A diferença deste índice contra Y1 variou de −0,060 a 0,278 no intervalo de 95% com mil reamostragens por jogador. Somente quatro avaliações de goleiros. Manter como experimento e comparar erro em euros na validação antes de escolher uma referência.

### Extensão aprovada da 06.3.1 — Robustez do índice por posição

Pergunta: qual o efeito dos pesos, de cada scout e de novas atuações na nota relativa? Usar apenas 2023–2024. Comparar 25%, 40%, 55%, 70%, 85% e 100% de produção com o restante dividido igualmente entre disciplina, regularidade e participação. Comparar as mesmas avaliações, sem ajustar pesos a euros. Em cada data civil, reconstruir o grupo de referência por posição com o último perfil já liberado de cada atleta na temporada. Medir a mudança ao omitir uma ação por vez da produção. Comparar cortes seguidos na mesma posição, distinguindo zero, uma e várias novas atuações. Exigir notas entre zero e cem, informar suporte, perdas e limitações, incluir gráficos e síntese. Validar antes da 06.4.

#### Síntese da extensão

- **Qual peso usar?** Nas 147 avaliações de 116 atletas, 70% de produção teve a maior correlação com euros (0,281). O intervalo de 95% da diferença frente a 55% inclui zero (−0,015 a 0,043). A produção isolada também segue candidata. Validar os três desenhos pelo erro em euros em 2025.
- **Quais ações mais alteram a nota?** Ao retirar uma ação, a maior mudança média na produção ocorreu com defesas para goleiros, jogos sem sofrer gols para laterais e zagueiros, desarmes para meias e assistências para atacantes. Isso mede sensibilidade à fórmula. O valor econômico de cada ação segue em aberto.
- **A nota é estável?** Foram pontuados 4.648 de 4.675 cortes. Em 2.166 pares com uma nova atuação, a mudança mediana foi 1,27 ponto com peso de 55% e 1,29 com 70%. Sem atuação nova, as medianas foram 0,55 e 0,49. A posição relativa pode mudar com o grupo de comparação e a participação.
- **Decisão provisória.** Manter Y1 e os índices como alternativas experimentais. Registrar a data, o tamanho do grupo e os jogos conhecidos ao apresentar a nota. A análise usa apenas o treino e inclui quatro avaliações de goleiros.


## 06.4.1 — Elegibilidade e índice de desempenho

Usar Y1 e índices relativos de 0 a 100 com 55%, 70% e 100% de produção nos mesmos pares atleta/data. Calcular EUR/C$ somente para preços positivos em cartoletas. Estimar a relação das notas com euros separadamente, sem dividir euros pela nota ou usar a avaliação como entrada. A escolha depende de validação temporal.

Treino de 2023–2024. Das 306 avaliações preliminares, 144 não tinham perfil de dez jogos disponível pelo critério da rodada isolada e 15 tinham histórico anterior pendente, todas em 2024. Restaram 147 avaliações de 116 atletas com Y1 e as três notas. Foram 48/78 em 2023 e 99/228 em 2024. Por posição, 43/83 atacantes, 4/13 goleiros, 20/40 laterais, 57/111 meias e 23/59 zagueiros. Conferidas unicidade, identidade, partidas e disponibilidade acumulada antes da avaliação.

Em 8 de 10 grupos de data e posição, a mediana de Y1 foi maior entre atletas com vínculo documentado até o corte. Mediana das diferenças de +C$ 0,26, com peso igual por grupo. Indício de seleção por identidade, sem exigir avaliação publicada no dia para essa comparação. A cobertura de goleiros limita conclusões. Aguardando validação da 06.4.1.

## 06.4.2 — Distribuição da equivalência observada

Treino 2023–2024, 147 avaliações positivas de 116 atletas. Mediana de € 418.760 por C$ 1, IC de 95% de € 352.941 a € 547.945 por 10.000 reamostragens de atletas completos (semente 642). Quartis de € 220.244 e € 902.258. Média por avaliação de € 659.264, por atleta de € 685.627 e razão das somas de € 588.477. CV de 102,4%. Extremos preservados. Histograma com densidade, acumulada e boxplot no notebook. Manter a mediana como comparador a recalcular no treino de cada corte. O intervalo da mediana não é uma faixa individual. 06.4.2 validada.

## 06.4.3 — Associação com euros

Treino de 2023–2024, 147 avaliações de 116 atletas. Dispersões e tendências em escala original e logarítmica, boxplots e medianas por faixa de C$. Arredondamento das explicativas a dez casas para preservar empates em log, com diferença absoluta em Spearman inferior a 0,001 frente aos dados originais.

| Indicador | Pearson | Spearman | Kendall | Pearson em log |
| --- | ---: | ---: | ---: | ---: |
| Y1 | 0,128 | 0,164 | 0,116 | 0,181 |
| 55% | 0,271 | 0,266 | 0,183 | 0,204 |
| 70% | 0,283 | 0,281 | 0,192 | 0,207 |
| 100% | 0,287 | 0,265 | 0,178 | 0,199 |

Medianas de € 2 milhões até C$ 5 (51 avaliações), € 3 milhões acima de C$ 5 até C$ 10 (81) e € 3 milhões acima de C$ 10 (15, suporte baixo). Associação positiva fraca. Manter candidatos para validação temporal sem escolher por correlação. 06.4.3 validada.

## 06.4.4 — Hipóteses financeiras

14 vereditos exploratórios na síntese do notebook. Treino 2023–2024, 147 avaliações de 116 atletas. Medianas de € 318.738 e € 517.241 por C$ 1 em 2023 e 2024. Investigar composição na 06.4.5. Idade calculada na avaliação, correlação de postos centrados com euros de −0,556 dentro de posição e faixa (146 avaliações, 115 atletas). Testar contribuição incremental da idade em validação temporal, sem inferir causalidade. Em 95 pares da mesma data e posição com diferenças de até C$ 1 e 5 pontos no índice de 70%, razão mediana entre valores de 2,14 (86 avaliações, 75 atletas, pares dependentes). Limites exploratórios. Acompanhamento da seleção e persistência em R09 mantido. 06.4.4 validada.

## 06.4.5 — Estabilidade

Somente 11/12/2023 (48) e 09/12/2024 (99). A mediana de €/C$ aumentou 62,3% no total, 61,3% fixando a distribuição conjunta das posições e 1,8% entre os mesmos 31 atletas. Mediana das variações individuais de +22% (24 altas e 7 quedas). Sem inferência de tendência de mercado ou estabilidade intra-anual. Nenhuma posição tem 20 avaliações em ambos os anos. Remover as caudas P5/P95 reduziu a média em 14%. Com pesos iguais por atleta, mediana de € 435,8 mil por C$ 1. Y1 e média tiveram resultados próximos, último preço variou mais. Spearman do índice 70% com euros de 0,314 e 0,278 por ano, mas −0,036 em zagueiros. Preservar comparadores e validação por posição. 06.4.5 validada.

## 06.4.6 — Síntese e encerramento técnico

Conferidos no notebook 4.675 perfis civis de 594 atletas de treino e 147 de 306 avaliações (116 atletas, duas datas). Mediana observada de € 418.760 por C$ 1, metade central de € 220.244 a € 902.258. A dispersão e a seleção limitam a aplicação individual da taxa. R09 investigada na 06.3.1 e 06.4. A persistência do primeiro preço exige comparar o alvo provisório Y1 com alternativas de produção. Não extrapolar estabilidade mensal.

07.6 preserva as bases esportiva e financeira separadas, audita cortes e pesos e planeja previsões temporais. 09.8 compara FC01–FC12 conforme metodologia, variantes dos índices de 55%, 70% e produção pura e ganho incremental da idade disponível no corte. Usar C$ previstos fora da amostra, sem incluir avaliação contemporânea, razão observada ou pedida nas entradas. Comparar MAE em euros, viés e cobertura nos mesmos casos em 2025. Manter MAPE em C$ separado e 2026 reservado. R10 e R11 seguem nas etapas previstas.

Aguardando validação conjunta da 06.4.6 e da Etapa 06.
