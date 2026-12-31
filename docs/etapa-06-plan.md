# Etapa 06 — Plano de análise exploratória

**Status:** aprovado. 06.1 e 06.2 validadas. 06.3 validada. 06.3.1 executada, aguardando validação.
**Notebook:** `notebooks/soccer_finance.ipynb`.
**Especificação:** [etapa-06-spec.md](etapa-06-spec.md).

## 06.1 — Análise univariada

1. Conectar ao notebook pelo MCP. Recuperar os perfis acumulados e o catálogo ampliado da 05.6. Conferir a amostra de 2023–2024 sem combinar validação e teste.
2. Gerar tabelas de cobertura, distribuição, variabilidade e extremos. Usar a população aplicável para cada scout. Exibir distribuições e boxplots do preço mediano e de uma seleção de explicativas de desempenho e participação.
3. Apresentar síntese, verificar as saídas e solicitar validação do 06.1.

## 06.2 — Avaliação das cinco hipóteses

1. Preparar, somente no treino, a variação por rodada e as comparações definidas na especificação. Usar preço e média da rodada anterior quando houver registros comparáveis. Manter participação desconhecida como categoria no recorte de H4.
2. Comparar H1, H2, H4, H6 e H8 com medidas de taxa, mediana, número de atletas e cobertura por ano. Identificar comparações reutilizadas do 04.3 como exploratórias e aplicar o critério de cobertura para comparações por faixa.
3. Responder visualmente a cada hipótese com um gráfico adequado ao contraste (por exemplo, barras de taxas, linhas ou heatmap de faixas e boxplots de magnitudes), acompanhado de tabela resumida com denominadores, atletas distintos e cobertura. Usar unidades e eixos explícitos; não substituir a evidência quantificada por visualização.
4. Consolidar os cinco vereditos, com justificativas e relevância para o clube. Apresentar as saídas e solicitar validação do 06.2.

## 06.3 — Análise multivariada

1. Exibir Spearman em heatmap comparativo das features numéricas e V de Cramér em heatmap comparativo das features categóricas elegíveis. Informar suporte/cobertura e mostrar ao lado um ranking visual das associações mais fortes (|rho| para Spearman e V para Cramér), em painéis separados e escalas identificadas; não interpretar as medidas como equivalentes. Destacar as features relacionadas às cinco hipóteses sem refazer seus vereditos bivariados. Usar resumos visuais para relações mistas e registrar quando a cobertura limita a leitura.
2. Examinar a associação entre perfis sucessivos do mesmo atleta e discutir o efeito da sobreposição no split e na interpretação das métricas. Registrar os pontos que a Etapa 07 deve tratar.
3. Conferir a execução pelo MCP e solicitar a validação do 06.3 antes de iniciar o 06.4.

### 06.3.1 — Diagnóstico do preço

Examinar persistência do preço inicial confiável aos 10, 15, 20 e 25 jogos, dispersão entre semelhantes, ações decisivas e participação. Controlar posição, exposição e ano. Repetir sem o primeiro preço na mediana. Usar somente atributos esportivos para definir semelhança.

## 06.4 — Equivalência financeira entre cartoletas e euros

Executar pelo MCP um bloco por vez, apresentar as saídas e aguardar validação explícita antes do próximo. Usar apenas o treino de 2023–2024 e seguir os [controles de circularidade](metodologia.md#risco-de-circularidade-financeira).

1. **06.4.1 — Elegibilidade.** Partir das 306 avaliações preliminares de treino da 03.14.3. Reconciliar perdas por motivo em um funil até o perfil com dez participações. Conferir chave atleta/data, datas das partidas remarcadas e disponibilidade de todas as atuações. Mostrar cobertura por ano e posição e comparar preços de vinculados e não vinculados em cortes equivalentes.
2. **06.4.2 — Distribuição.** Calcular EUR/C$ para pares positivos. Mostrar média, mediana, razão das somas, média com peso igual por atleta, extremos, quartis, IQR, desvio padrão, coeficiente de variação, assimetria e curtose. Estimar intervalo de confiança da mediana por reamostragem de atletas com todas as suas avaliações. Exibir histograma com densidade, distribuição acumulada e boxplot, incluindo escala logarítmica.
3. **06.4.3 — Associação.** Calcular Pearson, Spearman, Kendall e Pearson dos logaritmos. Mostrar dispersões em escala original e logarítmica com tendências descritivas, boxplots e medianas em euros por faixa de C$. Informar tamanho da amostra.
4. **06.4.4 — Hipóteses.** Responder HF1–HF10 conforme a especificação. Reaproveitar os gráficos anteriores e incluir os recortes faltantes. Acompanhar cada gráfico de tabela, interpretação e veredito exploratório.
5. **06.4.5 — Estabilidade.** Comparar distribuições por ano, posição, faixa e avaliações sucessivas do mesmo jogador. Mostrar sensibilidade aos extremos e à frequência de avaliações por atleta. Comparar mediana, média e último preço nos mesmos casos. Registrar limitações de cobertura.
6. **06.4.6 — Síntese.** Consolidar equivalência descritiva, dispersão, representatividade, riscos e candidatos FC01–FC12. Encaminhar regras de preparação para 07.6 e comparações preditivas para 09.8. Registrar resultados e solicitar validação do último bloco e da Etapa 06.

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

Na 06.4.3, comparar as associações com euros na mesma amostra. Na 06.4.5, verificar estabilidade por temporada e posição. Na 06.4.6, encaminhar para 09.8 a comparação entre C$ previstos fora da amostra, índices e regressão direta com scouts.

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
