# Etapa 04 — Plano de inteligência de negócio

**Status:** Etapa 04 concluída e validada.
**Notebook:** `notebooks/soccer_finance.ipynb`.
**Artefato:** `mapa_mental_etapa_04.png`, na raiz do projeto.
**Especificação:** [etapa-04-spec.md](etapa-04-spec.md).

## 04.1 — Mapa das alavancas da valorização

1. Confirmar pelo MCP a sessão e o kernel do projeto. Usar as temporadas de 2023–2026 para o contexto descritivo e preservar os cortes congelados para as etapas de modelagem.
2. Inserir a célula Markdown da etapa e do bloco 04.1. Explicar a distinção entre variação por rodada, preço em cartoletas e referência em euros.
3. Inserir uma célula de diagnóstico com as contagens por sinal da variação, participação e posição, indicando a amostra, a unidade em cartoletas e o tratamento das linhas de 2023. Reaproveitar o diagnóstico de scouts acumulados do 03.7 e verificar cobertura do mínimo para valorizar antes de formular hipóteses.
4. Inserir a célula da figura. Usar Matplotlib com ramos curvos de cores distintas e rótulos em português. Exibir a figura e exportá-la como `mapa_mental_etapa_04.png` na raiz. Conferir existência, legibilidade, ausência de rótulos cortados e coerência com o diagnóstico.
5. Apresentar as saídas e aguardar validação explícita do 04.1.

**Resultado do 04.1:** 114.287 registros analíticos, com 20.761 altas, 67.396 estáveis e 26.130 quedas. O mínimo estimado para valorizar está preenchido em 5.866 registros de 2023 (20,7% da temporada analisada) e ausente de 2024 a 2026. O mapa foi salvo no notebook e exportado em PNG para a raiz do projeto.

**Revisão do 04.1:** a comparação usa jogadores com participação confirmada, registros consecutivos e observações acima e abaixo da própria média na mesma temporada. A taxa média por atleta foi maior quando superou sua média anterior nas quatro temporadas. O ramo passou a se chamar **Preço de partida**. Para meias com 4 a 6 pontos, a taxa de alta foi maior na faixa de até C$ 5 em todos os anos, como associação descritiva.

## 04.2 — Hipóteses iniciais

1. Registrar as hipóteses candidatas em uma tabela no notebook com pergunta, resposta analisada, direção esperada, grupo comparável, medida, disponibilidade do campo e prioridade.
2. Registrar comparações candidatas e possíveis evidências que contrariariam cada hipótese. A seleção final das cinco hipóteses ocorre após o 04.3.
3. Executar a célula pelo MCP, conferir a saída e solicitar a validação do 04.2.

**Resultado do 04.2:** 11 hipóteses registradas e apresentadas no notebook, com direção esperada, grupos comparáveis, medida, momento de disponibilidade e evidência que contrariaria cada hipótese. A revisão acrescentou assimetria de altas e quedas, recuperação após queda, associação residual de penalidades e contexto da pontuação dos companheiros. A seleção final das cinco hipóteses permanece no 04.3.

## 04.3 — Análise descritiva das alavancas

1. Explorar as quatro temporadas em conjunto e por ano. Aplicar as regras de qualidade da Etapa 03, incluindo as 703 exclusões e a proteção das diferenças de scouts na rodada seguinte.
2. Comparar a variação por faixa de pontuação e preço anterior, distância da média anterior, participação, composição dos scouts por posição e mínimo para valorizar quando disponível. Mostrar registros, atletas distintos, proporções de alta, estabilidade e queda e variação mediana em cartoletas. Anotar grupos com pouca cobertura e padrões que mudam por temporada.
3. Registrar os achados descritivos e refinar cinco hipóteses para o 06.2 com pergunta, medida, grupos comparáveis e critério de interpretação. Quando o 06.2 reutilizar observações do 04.3, classificar o resultado como exploratório.
4. Preservar os cortes de treino, validação e teste. Usar o recorte completo como contexto de negócio e fundamentar as escolhas de features, janelas e modelos nos recortes de treino e validação.
5. Executar as células pelo MCP, apresentar as saídas e solicitar a validação do 04.3 e da Etapa 04.

**Resultado do 04.3:** as cinco hipóteses escolhidas para o 06.2 são H1 (desempenho relativo), H2 (preço de partida), H4 (participação), H6 (posição) e H8 (assimetria entre altas e quedas). Entre meias com mais de 4 até 6 pontos, a faixa de até C$ 5 teve taxa de alta maior que a faixa acima de C$ 10 nas quatro temporadas. Entre meias de C$ 5–10 com surpresa de 2 a 4 pontos, a diferença de magnitude entre a alta e a queda medianas alternou de direção. A ordem das posições por taxa de alta também mudou por ano. Para H5, o recorte de meias de C$ 5–10 com mais de 4 até 6 pontos teve entre 7 e 15 registros de ação decisiva verificável por temporada, com direção inconsistente. H5 ficou fora da primeira seleção por cobertura.

**Complemento da H2:** o mapa de calor e a tabela mostram a primeira faixa de pontuação observada em que altas superam quedas, com pelo menos 20 registros e 10 atletas distintos. Para meias de até C$ 5, essa faixa foi de mais de 2 até 4 pontos nas quatro temporadas. Para meias de mais de C$ 5 até C$ 10, foi de mais de 4 até 6. Acima de C$ 10, a primeira faixa elegível variou por ano. Ao restringir a média anterior a 3–5 pontos, o resultado se manteve nos quatro anos para a faixa intermediária de preço. A cobertura nas faixas extremas foi menor.

## Revalidação após a 03.14.3

Recalculadas as comparações na base auditada. O mapa continua descrevendo variação por rodada. Y1 mede preço mediano nas atuações. As quatro temporadas já foram exploradas. Mantidas H1, H2, H4, H6 e H8. Em H5, os scouts por partida substituem a subtração dos acumulados brutos. Para meias de preço anterior acima de C$ 5 até C$ 10 e mais de quatro até seis pontos, os pares com G e A conhecidos são 111/116, 177/179, 240/258 e 223/228 de 2023 a 2026, incluindo zeros inferidos.
