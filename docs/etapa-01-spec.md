# Etapa 01 — Especificação do potencial de retorno financeiro

**Status:** Etapa 01 executada e validada pelo usuário.

## Decisão do clube

O piloto apoia o scout na avaliação do preço de um atleta. A pergunta principal é: dado o que o atleta produziu em campo, quanto ele vale em cartoletas, qual é a referência equivalente em euros e onde o valor de mercado publicado se encontra em relação a ela?

Avalie o atleta na data de corte do perfil. Use comparáveis da mesma posição e função quando houver cobertura. Compare a estimativa em euros com a última avaliação pública vigente na data de corte. Mostre a data da publicação e sinalize coberturas insuficientes ou avaliações que excedam o limite de defasagem definido antes da análise. Use taxas ou custos contratuais em análises próprias.

## Dados e definição da precificação

| Entrada | Uso na etapa |
| --- | --- |
| `data/raw/cartola/dataset_cartola_raw.csv` | Fundamentar a definição de perfil, scouts disponíveis e alvo em cartoletas. |
| `data/raw/transfermarkt/player_valuations.csv.gz` | Definir a referência pública em euros por atleta e data. |
| `data/raw/transfermarkt/transfers.csv.gz` | Identificar dados de taxas divulgadas para validação futura. Taxa ausente permanece ausente. |
| Valor de mercado para comparação | Registrar a avaliação pública do mesmo atleta, com data e origem. Identificar valores ilustrativos. A avaliação usada na comparação fica fora das entradas do modelo. |

A inspeção já registrada encontrou 114.990 linhas com preço positivo no Cartola. Em 2026, repetir o preço anterior deu MAPE de 4,19% para 27.086 pares consecutivos de jogadores. Esse recorte serve como diagnóstico de preços entre rodadas. A tarefa do produto é estimar um preço a partir de um perfil esportivo.

Propõe-se uma observação por atleta e data de corte, com scouts médios das últimas dez rodadas encerradas em que o atleta esteve no elenco e com contagem das partidas disputadas nessa janela. Calcule médias de ações sobre as partidas disputadas com scout conhecido e registre disponibilidade como atributo separado. Exija dez rodadas de histórico e pelo menos cinco participações para a primeira versão. O alvo inicial é a mediana dos preços em cartoletas publicados nessas dez rodadas. As entradas de inferência são posição, médias de scouts e participação, com idade e contexto contratual na calibração em euros quando historicamente verificáveis. Os preços observados, as variações de preço e identificadores do atleta ficam fora das entradas da regressão em cartoletas.

Na avaliação futura, calcule o MAPE por atleta e data nos mesmos perfis elegíveis para todos os modelos. Use a mediana histórica do alvo por posição, calculada apenas no treino, como referência técnica e a mediana geral de treino para uma posição sem histórico. Compare scouts → euros com scouts → cartoletas → euros no mesmo recorte futuro, alinhando atleta, clube e data e usando previsões fora da amostra para ajustar a calibração. Avaliação de mercado em euros, taxa de transferência e custo contratual terão rótulos próprios.

## Diferencial de precificação por atleta

Mostre a produção observada, a referência em cartoletas, a estimativa e a faixa em euros e a avaliação pública vigente. Calcule o diferencial em euros como estimativa menos valor de mercado publicado. Calcule o diferencial percentual dividindo essa diferença pelo valor publicado, quando positivo. Classifique o **valor publicado** em relação à faixa estimada. Se a avaliação estiver ausente, inválida ou fora do limite de defasagem acordado, mostre a referência do modelo e deixe a comparação pendente.

Com referência de €1,2 milhão e valor publicado de €1 milhão, a estimativa fica €200 mil ou 20% acima do valor publicado. Se a faixa vai de €900 mil a €1,4 milhão, o valor publicado fica dentro da faixa. O diferencial descreve a comparação entre a avaliação pública e a referência associada ao perfil observado. Mostre valores em EUR e USD com a referência fixa do BCE de 31/12/2025 já usada no piloto.

Para demonstrar a ligação com o MAPE, mantenha fixos os perfis, as avaliações públicas e a calibração ilustrativa em euros. Varie as previsões em cartoletas, calcule o MAPE da amostra e mostre como mudam o valor, a faixa, o diferencial e a classificação por atleta. Dois cenários com o mesmo MAPE podem produzir diferenças distintas em euros. Na Etapa 11, estime essa sensibilidade com previsões fora da amostra e examine erro em euros, cobertura das faixas e estabilidade da classificação por posição e faixa de valor. Na Etapa 12, atualize a análise com os erros observados. O alvo técnico inicial é superar a mediana por posição. A meta de uso depende do erro em euros tolerável para a avaliação do atleta.

## Critérios de aceitação

- O notebook identifica público, fontes, alvo, entradas de inferência e data de corte.
- O exemplo ilustrativo mostra produção, cartoletas estimadas, referência e faixa em euros, valor publicado com data, diferencial em moeda e percentual e classificação.
- A sensibilidade mostra como o erro em cartoletas altera a avaliação individual após a passagem para euros.
- A conclusão explicita as condições para definir a meta de MAPE e as medidas que serão atualizadas na Etapa 12. Distingue desempenho esportivo observado, referência monetária estimada e retorno financeiro realizado.
