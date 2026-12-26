# Etapa 06 — Análise exploratória

**Status:** proposta para aprovação.

## Objetivo e recortes

Descrever os perfis de desempenho, avaliar as cinco hipóteses escolhidas no 04.3 e identificar variáveis que carregam informação semelhante. A variável resposta do modelo é o preço mediano em cartoletas das participações confirmadas do perfil. As hipóteses sobre valorização usam a variação publicada por rodada, em cartoletas.

- Usar os 11.576 perfis acumulados de treino de 2023–2024 como ponto de partida para 06.1 e 06.3. Manter a distinção entre zero observado, ausência e scout inaplicável.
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

Reportar registros e atletas distintos. Quando a cobertura ou a consistência forem insuficientes, classificar a evidência como inconclusiva. Usar 20 registros e 10 atletas distintos por grupo como referência inicial para comparações por faixa. Indicar que observações do mesmo jogador se repetem e que as comparações não identificam causalidade.

## 06.3 — Análise multivariada

Examinar correlações numéricas com Spearman, incluindo suporte de valores conhecidos. Calcular V de Cramér para pares de explicativas categóricas elegíveis quando houver variação e cobertura suficientes. Para relações entre categoria e variável numérica, usar resumos por grupo. Examinar separadamente a dependência temporal entre perfis consecutivos do mesmo jogador, considerando a sobreposição de histórico.

## Critérios de aceitação

- O notebook mostra a amostra usada, o alvo, as unidades, a cobertura e os limites de interpretação.
- O 06.2 entrega gráficos ou tabelas e um veredito sustentada, contrariada ou inconclusiva para cada hipótese. A síntese tem as colunas `Hipótese | Pergunta | Resposta | Justificativa | Relevância`.
- As análises respeitam as regras documentadas de posição, participação e disponibilidade temporal. O diagnóstico registra implicações para a Etapa 07, preservando os cortes principais.
