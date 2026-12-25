# Etapa 03 — Plano de execução de Data Quality

**Status:** escopo aprovado; subetapas 03.1?03.7 validadas; 03.8 pendente.
**Objetivo:** auditar o Cartola e verificar, em escopo reduzido, se as avaliações públicas do Transfermarkt permitem uma futura calibração em euros.  
**Ambiente:** `notebooks/soccer_finance.ipynb`, kernel do `.venv` e MCP `soccer-jupyter`.  
**Especificação:** [etapa-03-spec.md](etapa-03-spec.md).

Antes da primeira edição, obter aprovação da especificação e do plano. Confirmar sessão, kernel e leitura dos arquivos. Centralizar novos imports e funções em 0.0 e 0.1. Em cada subetapa, editar e executar as células via MCP, mostrar os resultados e aguardar validação explícita.

## 03.1 — Data Description

- [x] Montar o dicionário do Cartola e identificar os campos necessários em `player_valuations.csv.gz`. Conferir via MCP a cobertura dos cabeçalhos. Resultado salvo com 66 colunas do Cartola e seis da base de avaliações.
- [x] Obter validação de 03.1 antes de iniciar 03.2.

## 03.2 — Data Dimension

- [x] Executar e salvar o diagnóstico de dimensões via MCP. O Cartola tem 114.990 linhas, 66 colunas e 38 rodadas por temporada de 2023 a 2026. A chave candidata atleta–temporada–rodada do arquivo é completa e única. Em 703 linhas de 2023, o ID da origem é uma unidade maior que a rodada do arquivo. A interpretação temporal segue pendente.
- [x] Resumir o histórico de avaliações. São 656.301 linhas e seis colunas no total, com chave atleta–data completa e única. Em BRA1, há 1.260, 1.315, 1.354 e 798 avaliações utilizáveis para 2023, 2024, 2025 e 2026, respectivamente. A última avaliação BRA1 no recorte de 2026 data de 26/05/2026. As contagens antecedem o vínculo ao Cartola.
- [x] Obter validação de 03.2 antes de iniciar 03.3.

## 03.3 — Data Types

- [x] Comparar os tipos observados e esperados das 72 colunas via MCP. Não ocorreram incompatibilidades entre valores presentes nas conversões temporárias de inteiros, decimais, datas e flags. Há 23 colunas de contagem lidas como `float64`, a flag de participação veio como `object` e a data do Transfermarkt veio como texto. Manter `atletas.craque` pendente de definição.
- [x] Obter validação de 03.3 antes de iniciar 03.4.

## 03.4 — Check NA

- [x] Executar e salvar as checagens via MCP. No Cartola, 13.280 flags de participação ausentes concentram-se em 2023. Nenhum contador de scout tem zero explícito. Scout e pontos têm preenchimento pareado. Há scouts preenchidos em linhas com flag falsa e linhas com flag verdadeira sem scout. Preservar a distinção até verificar o alinhamento e a representação dos eventos.
- [x] Conferir o histórico de avaliações. As 4.727 linhas do recorte BRA1 têm valor positivo e legível. No arquivo global, 92.973 avaliações não têm liga doméstica informada. O filtro direto por BRA1 deixa essas linhas fora.
- [x] Obter validação de 03.4 antes de iniciar 03.5.

## 03.5 — Fillout NA

- [x] Definir tratamentos e quantificar recortes via MCP. Os campos mínimos preservam as 114.990 linhas do Cartola. A participação explicitamente verdadeira delimita 41.438 linhas para diagnóstico, deixando 73.552 (63,96%) fora desse recorte. Exigir todos os scouts preenchidos excluiria 100%. Foram preservados os faltantes e as fontes brutas.
- [x] Separar filtros de escopo e qualidade no Transfermarkt. O filtro de anos conserva 169.286 avaliações e o recorte BRA1, 4.727. Todas as 4.727 passam na checagem de chave, data e valor.
- [x] Distinguir branco compatível com ação não realizada, sem exposição declarada, fora da função e falta de evidência. Para jogadores de linha com flag verdadeira, IDs de rodada consistentes e pontos reconciliados, a checagem identificou 1.667 brancos compatíveis com zero em G, 1.709 em A e 850 em DS. Um exemplo foi verificado no CSV da rodada original. A reconciliação bateu em 1.790 de 36.514 linhas elegíveis para essa checagem. Investigar o alinhamento e a composição da pontuação antes de aplicar a regra ao restante. Os dados seguem com os campos originais e nenhuma imputação.
- [x] Obter validação de 03.5 antes de iniciar 03.6.

## 03.6 — Change Types

- [x] Aplicar tipos anuláveis em cópias de trabalho. Conferir dimensões e faltantes depois da conversão. Os preços do Cartola vão de C$ 0,63 a C$ 25, sem contagens negativas de scouts.
- [x] Investigar pares consecutivos por atleta e temporada. A variação publicada coincide com a diferença entre preços em 110.733 de 111.055 pares. Em 34.788 de 34.970 pares com flag atual “não jogou” e scout preenchido, o vetor de scouts repete exatamente o da rodada anterior. Tratar o padrão como evidência de valores carregados e preservar a incerteza da regra em outros grupos. O consolidado não tem campo de data civil.
- [x] Conferir vínculos em 80 observações de cinco clubes e quatro temporadas. Nome completo, clube e ano não produziram vínculo firme na amostra. A busca por apelido no mesmo clube e ano gerou 54 candidatos únicos pendentes de confirmação, com 26 casos sem correspondência pela regra. O teste não mede cobertura da população nem valida a vigência em cada rodada.
- [x] Obter validação de 03.6 antes de iniciar 03.7.

## 03.7 — Descriptive Statistical

- [x] Salvar as estatísticas numéricas, a cardinalidade e os gráficos de posição, status, participação e clubes. O recorte preliminar de 2023–2024 tem 57.587 registros de Cartola e 2.575 avaliações BRA1, antes do vínculo. A mediana é C$ 4,15 no Cartola e EUR 2 milhões nas avaliações públicas. Essas medianas vêm de populações ainda não vinculadas.
- [x] Investigar os extremos de scouts. Nos 16.600 pares elegíveis do treino preliminar, a diferença dos pontos de scout entre rodadas coincidiu com a pontuação publicada em todos os pares. A soma bruta da linha coincidiu em 528 pares. Isso sustenta a leitura de scouts acumulados nesse recorte. Para construir desempenho por rodada, testar diferenças por scout em pares consecutivos e tratar inícios de temporada, transferências, valores ausentes e lacunas antes de usar os resultados. O diagnóstico de zeros do 03.5 precisa dessa distinção entre totais acumulados e ações da rodada.
- [ ] Obter validação de 03.7 antes de iniciar 03.8.

## 03.8 — Separação inicial

- [ ] Confirmar o recorte elegível do Cartola e os cortes temporais. Verificar ordem, janelas na fronteira e disponibilidade dos scouts. Registrar as lacunas de cobertura em euros que poderão limitar o recorte da calibração. Deixar para a modelagem a integração completa, o ajuste da taxa geral e a comparação por posição. Apresentar os resultados para validação da subetapa e da Etapa 03.
