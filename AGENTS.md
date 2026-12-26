# Instruções para o Codex no VS Code

## Objetivo e fontes

- Este projeto estima uma referência de preço por posição e função a partir do desempenho em campo. A pergunta de negócio é: **o que o atleta precisa entregar para justificar seu custo diante das alternativas disponíveis?**
- Use os scouts históricos do Cartola FC para aprender uma referência em cartoletas e calibre a passagem para euros com avaliações históricas do Transfermarkt. Compare essa abordagem com um modelo que estime euros diretamente a partir dos scouts e do contexto.
- Confirme os caminhos e a cobertura no `README.md` e em `docs/metodologia.md`. A fonte principal é `data/raw/cartola/dataset_cartola_raw.csv`. Preserve os dados brutos. Para cruzar fontes, valide identidade, clube e data. Use apenas informação disponível na data de corte da análise.
- Antes de trabalhar com dados do Cartola, consulte `docs/regras-cartola.md` para entender a pontuação, a aplicação dos scouts por posição e como os preços variam no fantasy game.
- Valor de mercado, taxa de transferência, remuneração e custo total são medidas distintas. Se a calibração usar avaliações públicas, chame a saída de referência de mercado. Valide uma referência de taxa com operações comparáveis efetivamente pagas. Calcule custo total com as parcelas disponíveis da operação, no mesmo horizonte para todas as alternativas.
- Use euros na precificação. Apresente o benefício financeiro e os custos do projeto também em dólares, com fonte, data da taxa de câmbio e convenção registradas. O ROI permanece um percentual.

## Forma de trabalho

1. Execute as etapas abaixo em ordem, uma de cada vez, seguindo CRISP-DM. Antes de implementar cada etapa, grave `docs/etapa-NN-spec.md` e `docs/etapa-NN-plan.md` e solicite a aprovação dos dois. A spec define pergunta, entradas, saídas e critérios de aceitação. O plan define células, verificações e ordem de execução.
2. Implemente uma subetapa ou um bloco pequeno por vez no notebook indicado pelo usuário. Ao fim de cada subetapa, apresente a alteração, a saída e o que foi verificado e aguarde a validação explícita antes de avançar. Ao fim de cada etapa, solicite validação da etapa. Quando coincidir com a última subetapa, a mesma resposta pode aprovar ambas se isso estiver explícito. Registre os resultados e decisões nos arquivos da etapa. Se o notebook ainda não tiver sido indicado, prepare a spec e o plan e peça o caminho antes de editar.
3. Use o MCP do Jupyter para editar e executar as células e confira a saída de cada bloco. Verifique antes se a sessão e o kernel correspondem ao notebook e ao ambiente do projeto. Se faltar um servidor MCP com esses recursos, identifique a instalação compatível com o VS Code, faça a configuração que estiver ao seu alcance e indique ao usuário somente as ações que exigirem a participação dele. Retome após confirmar acesso ao notebook. Combine com o usuário qualquer mudança dessa forma de execução.
4. Mantenha todo o código de análise, modelagem e avaliação em células do notebook. Use um título Markdown por etapa e subtítulos por subetapa, com comentários curtos explicando regras de negócio e pontos de verificação. Os arquivos necessários ao aplicativo Flask e ao deploy serão criados na etapa 13.
5. Aplique “menos é mais” a código, gráficos, saídas e Markdown. Mostre tabelas resumidas, unidades, amostra e verificações relevantes. Use os insights da exploração para orientar o cálculo do ROI, as features e a leitura dos resultados. Distinga hipótese, evidência e premissa.
6. Em commits, o único autor deve ser Guilherme Grandim. Não inclua trailers `Co-Authored-By` nem linhas de atribuição ao Codex.

## Etapas do projeto

### 01 — Potencial de retorno financeiro · Entendimento do negócio

- Use os achados exploratórios já disponíveis para definir público, decisão, horizonte e comparador. Registre as premissas que serão revistas na etapa 12. O caso inicial é comparar a pedida e as alternativas esportivamente viáveis para uma vaga.
- Modele o caminho de scouts para cartoletas e euros. Defina o alvo em cartoletas por perfil e data de corte e as entradas que o usuário poderá fornecer. Avalie o MAPE nessa mesma tarefa. Use como referência técnica um modelo simples admissível no frontend, como a mediana histórica por posição. O erro de repetir o preço anterior é um diagnóstico de rodadas consecutivas.
- Projete cenários conservador, base e favorável, com número de decisões elegíveis, probabilidade de uso e concretização, ganho ou perda por decisão e custos de implantação e operação. Some somente os impactos incrementais em relação ao processo atual, por operação, preservando os critérios esportivos. Diferencie estimativa, simulação histórica e retorno observado.
- Explique a ligação entre MAPE em cartoletas, erro em euros, mudança de recomendação e impacto financeiro. Calcule retorno líquido como benefício incremental menos custo do projeto e ROI como retorno líquido dividido pelo custo. Registre a meta de MAPE inicialmente como hipótese a testar pela curva de ROI.

### 02 — Imports e funções auxiliares

- **0.0 – Imports.** Centralize todos os imports em uma célula. Se uma biblioteca se tornar necessária em etapa posterior, faça a inclusão nessa célula quando o bloco for aprovado.
- **0.1 – Helper Functions.** Mantenha todas as funções e classes auxiliares do notebook nessa seção, incluindo medidas de associação como o V de Cramér. Siga PEP 8 e PEP 257 e use docstrings NumPy em português, com propósito, regra de negócio, parâmetros e retorno. Aplique orientação a objetos quando houver estado ou um fluxo reutilizável que justifique uma classe. Use funções simples para cálculos isolados.

### 03 — Data Quality · Entendimento dos dados

- **03.1 – Data Description.** Descreva cada coluna utilizada, unidade, granularidade, origem e momento em que fica disponível.
- **03.2 – Data Dimension.** Informe dimensões, cobertura temporal, granularidade, chaves e duplicatas.
- **03.3 – Data Types.** Confira tipos observados e esperados, incluindo IDs, datas e categorias.
- **03.4 – Check NA.** Mostre faltantes por coluna e, quando relevante, por temporada ou posição. Separe ausência de registro, ausência de participação e zero observado.
- **03.5 – Fillout NA.** Justifique cada tratamento. Se remover linhas, informe onde, quantas e a porcentagem removida. Deixe imputações aprendidas para o pipeline da etapa 07.
- **03.6 – Change Types.** Corrija tipos e confira faixas, unidades, duplicatas, consistência lógica e extremos. Distinga evento plausível de erro de registro.
- Revise a consistência do CSV com as regras do Cartola, incluindo pesos por temporada, ações aplicáveis por posição e exceções verificadas. Registre a evidência e aplique correções confirmadas em uma cópia analítica.
- **03.7 – Descriptive Statistical.** Separe `num_attributes` e `cat_attributes`. Para numéricas, mostre mínimo, máximo, amplitude, média, mediana, desvio padrão, assimetria e curtose. Para categóricas, apresente cardinalidade, contagens e gráficos de distribuição.
- **03.8 – Separação inicial.** Ao terminar as verificações de qualidade, congele os cortes cronológicos de treino, validação e teste. Proteja o teste de EDA orientada pelo alvo, criação aprendida de features e seleção de modelos. A etapa 07 aplica os mesmos cortes ao conjunto preparado e exporta o teste.

### 04 — Inteligência de negócio

- **04.1 – Mapa de hipóteses.** Crie um mapa no notebook ligando a variável resposta às possíveis alavancas de desempenho, disponibilidade, posição e contexto. Distinga associação de causalidade.
- **04.2 – Hipóteses iniciais de negócio.** Formule perguntas testáveis a partir do mapa, com medida, direção esperada e grupo comparável. Priorize por relevância para o clube, qualidade da medida e cobertura.
- **04.3 – Análise descritiva das alavancas.** Use as quatro temporadas do Cartola como contexto de negócio, em conjunto e por temporada. Compare proporções de valorização, desvalorização e estabilidade e a magnitude da variação, com registros e atletas distintos. Refine e selecione cinco hipóteses para a Etapa 06.2. Preserve os cortes congelados para as demais etapas. Fundamente a seleção de features, janelas e modelos em treino e validação.

### 05 — Feature Engineering


- Crie features disponíveis na data de corte e reproduzíveis na aplicação, como médias em janelas, participação, medidas por partida ou por 90 minutos quando houver minutos confiáveis, e indicadores por posição.
- Documente janela, denominador, tratamento de ausência e motivação de cada feature. Verifique multicolinearidade e redundância entre scouts, pontos por scout e pontuação total. Exclua variáveis que revelem o alvo, como valorização contemporânea quando ela reconstrói o preço usado como resposta. Use apenas atributos disponíveis na inferência.

### 06 — Análise exploratória

- **06.1 – Univariada.** Examine faltantes, variabilidade, distribuição e extremos com gráficos de distribuição e boxplots. Destaque casos que podem afetar o modelo.
- **06.2 – Avaliação das cinco hipóteses.** Avalie as cinco hipóteses priorizadas no 04.3 com as comparações definidas, gráficos e tabelas. Para cada hipótese, apresente a pergunta, o veredito (sustentada, contrariada ou inconclusiva), a evidência quantificada e sua interpretação. Rotule como exploratórios os resultados que reutilizem as observações do 04.3. Finalize com a tabela `Hipótese | Pergunta | Resposta | Justificativa | Relevância`.
- **06.3 – Multivariada.** Use heatmaps de correlação entre explicativas numéricas e de associação entre categóricas, com V de Cramér quando aplicável. Para relações mistas, use uma medida apropriada se necessário. Avalie autocorrelação temporal separadamente.

### 07 — Data Preparation

- **07.1 – Split dataframe into training, validation and test.** Aplique os cortes congelados da etapa 03, respeite a disponibilidade temporal dos alvos e confira observações duplicadas e janelas sobrepostas nos limites. Salve o teste em `data/processed/test.csv` com esquema reproduzível.
- **07.2 – Standardization.** Padronize as variáveis quando o modelo ou o PCA precisar.
- **07.3 – Rescaling.** Aplique reescalonamento quando justificável. Registre quais modelos recebem cada transformação.
- **07.4 – Data Transformation (Encoding).** Defina o tratamento de categorias desconhecidas e imputações no pipeline. Ajuste estatísticas, encoders e demais transformações somente no treino de cada fold.
- **07.5 – Validation Data Preparation.** Aplique as transformações ajustadas à validação e confira ordem, esquema e consistência com o formato de entrada do frontend.

### 08 — Feature Selection

- **08.1 – Feature Selection.** Compare Boruta, importância por árvores e uma variante com PCA usando apenas treino e validação temporal. Teste a combinação em um pipeline, com PCA após a seleção quando fizer sentido. Escolha com base em desempenho, estabilidade e interpretação. Componentes do PCA recebem identificação própria.
- **08.2 – Feature Ranking.** Apresente uma tabela ordenada de features originais com método, importância e estabilidade quando disponível.

### 09 — Machine Learning

- Abra uma subetapa por modelo: **09.1** Dummy/Baseline, **09.2** Linear Regression, **09.3** Polynomial Regression, **09.4** Random Forest Regressor, **09.5** XGBoost Regressor e **09.6** LightGBM Regressor. Use XGBoost Classifier se for aprovado um alvo categórico independente com rótulos observáveis.
- **09.7 – Performance Results Comparative.** Compare os modelos nos mesmos cortes temporais. Apresente MAPE em cartoletas para alvos positivos, MAE em cartoletas e euros nos respectivos alvos, métricas por posição e cobertura das faixas estimadas. Teste a calibração em euros com previsões fora da amostra da primeira etapa e compare com a regressão direta em euros.

### 10 — Fine Tuning

- Aplique Optuna com validação cruzada temporal ao(s) modelo(s) selecionado(s) na etapa 09. Ajuste pré-processamento e seleção dentro de cada fold. Registre período, métrica objetivo, espaço de busca e parâmetros escolhidos. Preserve o teste final.

### 11 — Métricas e resultados

- **11.1 – Tuned Model Performance.** Congele as escolhas, retreine com treino e validação e avalie no teste reservado. Mostre MAPE, erro em euros, cobertura e resultados por posição e faixa de preço.
- **11.2 – ROI Curve.** Compare versões do modelo com MAPEs observados fora da amostra pela mesma calibração e regra de decisão. Avalie como erros em diferentes segmentos alteram classificação, decisão e valor capturado. Use o conjunto de validação para escolher a meta e reserve o teste para confirmar o resultado. Indique o nível de erro que atende ao retorno mínimo acordado, se houver evidência.
- **11.3 – Business Q&A.** Construa o recomendador que recebe o perfil do jogador, apresenta referência e faixa em euros, compara a pedida com a faixa e mostra a diferença em euros e percentual. Explique que combinações plausíveis de desempenho e disponibilidade sustentariam o preço com base em atletas comparáveis. Sem pedida, apresente a estimativa e a faixa.

### 12 — Resultado final

- Refaça o cálculo da etapa 01 usando os gaps e o MAPE medidos. Compare a estimativa inicial com a atualizada e explique o delta. Reporte retorno realizado quando houver evidência de uso e captura em operações reais. Identifique os cenários históricos e as premissas ainda abertas quando essa evidência estiver pendente.

### 13 — Apresentação e deploy

- Apresente a pergunta de negócio, a metodologia, os resultados e os limites de uso. Construa uma página Flask com HTML, CSS e gráficos responsivos. Use os fluxos `/frontend design` e `/impecable` se estiverem disponíveis no VS Code. Registre a alternativa utilizada se algum deles estiver indisponível.
- Configure a Vercel e exponha a inferência via API Handler para consultas individuais e em lote. Reutilize o pré-processamento treinado, valide as entradas e documente formato, unidades e erros. Confirme que o frontend e a API devolvem resultados coerentes para as mesmas entradas.
- Retorne estimativa, faixa e, quando houver pedida compatível com a referência, classificação abaixo, dentro ou acima da faixa. Se houver uma distribuição preditiva calibrada ou um classificador com probabilidades validadas, mostre a probabilidade do evento definido, com indicação do que ela mede. Registre na spec o alvo, a calibração e o critério para exibir a probabilidade.
- Confira fluxo individual, lote, erros de entrada e responsividade antes de solicitar a validação final e seguir para a publicação aprovada.
