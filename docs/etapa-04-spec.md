# Etapa 04 — Inteligência de negócio

**Status:** Etapa 04 concluída e validada.

## Pergunta

Quais condições observáveis estão associadas à valorização, à desvalorização ou à estabilidade do preço de um atleta entre rodadas do Cartola? Usar essas condições para formular hipóteses sobre a pergunta central do projeto.

**O que um atleta precisa entregar para justificar seu custo quando analisamos seu desempenho técnico?**

## Respostas e escopo

- **Resposta exploratória:** variação publicada em cartoletas (`atletas.variacao_num`), em magnitude e sinal. Usar diferenças de preço em pares alinhados como conferência. Exibir contagens de valorização, desvalorização e estabilidade no conjunto e por temporada.
- **Alvo do projeto:** preço em cartoletas estimado a partir do perfil de desempenho, seguido de calibração em euros. A regressão direta em euros permanece como comparação. A variação da rodada é uma resposta auxiliar para formular hipóteses.
- Usar 2023–2026 para o contexto descritivo. Preservar treino em 2023–2024, validação em 2025 e teste em 2026 para a modelagem. Respeitar a exclusão das 703 linhas divergentes e o bloqueio da diferença de scouts quando a rodada anterior for inválida.

## 04.1 — Mapa de alavancas

Criar um mapa mental com a valorização no centro e ramos curvos coloridos, inspirados na referência visual anexada. Usar rótulos curtos e mostrar os seguintes ramos:

| Ramo | O que observar |
| --- | --- |
| Desempenho da rodada | Pontuação publicada, gols e assistências, ações defensivas, cartões e penalidades. Os scouts brutos são acumulados. Toda leitura por partida exige diferenças entre registros comparáveis. |
| Volta à média e regularidade | Pontuação recente, média anterior e distância entre a pontuação da rodada e o histórico. |
| Participação e disponibilidade | Entrou em campo, número de partidas e status disponível na data de corte. Separar participação ausente, desconhecida e observada. |
| Posição e contexto | Comparáveis por posição, clube e fase da temporada. Verificar a cobertura de cada grupo antes de formular hipóteses por segmento. |
| Preço e expectativa | Preço anterior, faixas de preço e mínimo estimado para valorizar, quando preenchido e com momento de publicação verificável. Usar este ramo para investigar o comportamento do Cartola. |

Marcar fatores candidatos com sinais `+`, `−` ou `±` apenas como hipóteses direcionais. Exibir no notebook a mesma figura exportada para `mapa_mental_etapa_04.png`, na raiz do projeto.

## 04.2 — Hipóteses de negócio

Converter os ramos em perguntas testáveis, com direção esperada, população comparável, fonte, medida, data de disponibilidade e ressalva de interpretação. Registrar uma priorização inicial por relevância para a decisão do clube, qualidade da medida e cobertura.

## 04.3 — Análise descritiva das alavancas

Investigar os padrões nas quatro temporadas, incluindo resultados por ano e por grupo comparável. Medir registros, atletas distintos, proporções de alta, estabilidade e queda e variação mediana em cartoletas. Usar os achados para refinar as cinco hipóteses que serão avaliadas no 06.2. Identificar o que descreve a valorização no Cartola e o que requer uma avaliação separada em euros. As escolhas de modelagem seguem os recortes de treino e validação.

## Critérios de aceitação

- O notebook mostra o mapa legível, a amostra descritiva das quatro temporadas e a contagem por sinal da variação. O PNG correspondente está na raiz do projeto.
- Cada ramo se apoia em campos observados ou medidas propostas com regra explícita. O mapa distingue evidência já observada, hipótese e variáveis ainda sem cobertura confirmada.
- A variação contemporânea, a pontuação contemporânea e o mínimo para valorizar são documentados segundo o momento de disponibilidade. Para prever o preço antes de uma rodada, usar somente informação disponível na data de corte. A análise observacional estima associações.
- A lista final identifica as cinco hipóteses prioritárias e especifica como serão avaliadas no 06.2.

## Revalidação após a 03.14.3

Recalculadas as comparações na base auditada. O mapa continua descrevendo variação por rodada. Y1 mede preço mediano nas atuações. As quatro temporadas já foram exploradas. Mantidas H1, H2, H4, H6 e H8. Em H5, os scouts por partida substituem a subtração dos acumulados brutos. Para meias de preço anterior acima de C$ 5 até C$ 10 e mais de quatro até seis pontos, os pares com G e A conhecidos são 111/116, 177/179, 240/258 e 223/228 de 2023 a 2026, incluindo zeros inferidos.
