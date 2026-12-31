# Etapa 03 — Plano de execução de Data Quality

**Status:** Etapa 03 executada, validada e encerrada pelo usuário.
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
- [x] Obter validação de 03.7 antes de iniciar 03.8.

- [x] Complemento de 03.7 validado: posicoes e status rotulados para as 114.990 linhas, sem IDs ausentes ou desconhecidos.

## 03.8 — Separação inicial


- [x] Registrar o recorte estrutural do Cartola e os cortes temporais. Documentar a ordem dos períodos, a regra de janelas e as lacunas de cobertura em euros. A extensão 03.9–03.11 detalha calendário, vínculo e elegibilidade temporal. A Etapa 07 aplicará os cortes ao conjunto preparado.

- [x] Cortes executados via MCP: treino 2023-2024 (57.587), validacao 2025 (28.589), teste reservado 2026 (28.814). Chave completa e unica, precos positivos e periodos sem sobreposicao. Janelas restritas a temporada. BRA1 antes do vinculo: 2.575, 1.354 e 798; ultima avaliacao de 2026 em 26/05. A calibracao exige identidade confirmada e data civil da rodada.
## Extensão aprovada — Calendário, identidade e elegibilidade temporal

- [x] Aprovar a especificação e este plano antes de editar o notebook.

### 03.9 — Calendário
- [x] **03.9 — Calendário.** Executado via MCP e em validação. O Parquet da versão `422b32966ea3158ebf716a24ce627ea018a18266` tem 380 partidas e 38 rodadas por temporada. O vínculo por rodada e clube encontrou datas candidatas para 114.988 de 114.990 registros. As duas exceções são linhas de 2023 sem nome de clube. Há 25 rodadas com partidas separadas por mais de sete dias e 703 divergências de ID de rodada em 2023. A regra de triagem sinalizou 705 registros para revisão de alinhamento. Na fonte externa, a data máxima de 2026 é 03/12, enquanto a CBF lista a rodada final em 02/12 no horário de Brasília. Verificar fuso e divergências antes de usar datas no corte. Manter a disponibilidade dos scouts pendente até aplicar a regra conservadora.
- [x] **Tratamento aprovado para 2023.** Excluir 703 linhas divergentes da base analítica de desempenho, que passa a ter 114.287 registros. Preservar a fonte bruta. Manter as linhas da rodada 2 e marcar 703 delas para impedir o cálculo de diferenças de scout com base na rodada 1. Das 705 linhas sinalizadas, 703 têm ID divergente e duas não têm clube. Os 18.720 registros em rodadas com intervalo superior a sete dias continuam elegíveis nesta checagem. Para definir o corte temporal, usar a data de cada partida e verificar a disponibilidade dos scouts.
- [x] **Complemento do calendário.** Confirmar os clubes dos dois técnicos da rodada 18 de 2023 com as fontes indicadas pelo usuário. Vagner Mancini corresponde ao América-MG (06/08) e Paulo Turra ao Santos (05/08). Preencher apenas a chave analítica de clube para esses IDs nessa rodada. O calendário agora tem datas candidatas para as 114.990 linhas e sinaliza as 703 divergências já tratadas na base de desempenho.
- [x] Validação do calendário registrada. A duração da rodada é diagnóstica. Partidas remarcadas seguem elegíveis pela data do jogo.

### 03.10 — Identidade

- [x] **03.10 — Identidade.** Validação registrada. A tabela `revisao_vinculos` mantém 613 atletas e 2.732 avaliações pendentes para a segunda passagem do CRISP-DM.
  - [x] Validação de 03.9 registrada. Inventário inicial de 03.10 executado via MCP. As 4.727 avaliações BRA1 têm ID no cadastro de jogadores, que possui chave única. A coluna `current_club_name` inclui clubes de fora da Série A e `Unknown`. Sua associação à avaliação não comprova o clube na data. Usar presenças datadas (`appearances.csv.gz`, campo `player_club_id`) como evidência de clube e manter o nome informado na avaliação como diagnóstico.
  - A triagem inicial por nome, sem clube na chave, encontrou 136 avaliações com candidato forte, 3.855 para revisão e 736 sem candidato. O arquivo de participações não contém partidas BRA1. A revisão usou apenas data e clubes das transferências, sem taxa, como evidência adicional de identidade. A regra aceitou 301 pares de IDs sem conflito, cobrindo 1.573 avaliações (386, 459, 467 e 261 por temporada). Restaram 2.418 avaliações para revisão e 736 sem candidato. A associação de avaliações usa o ID do Transfermarkt, independentemente do clube da avaliação.

- **Revisão ampliada de 03.10.** Aprovada a busca adicional de vínculos. Foram investigadas variações de nome completo com pelo menos três palavras relevantes em comum, incluindo primeiro e último nome, e coincidências exatas de apelido. Exigiu-se evidência de transferência compatível com clube e temporada, em duas temporadas para os casos apoiados apenas pelo apelido. A relação permaneceu de um para um. A execução acrescentou 63 pares e 422 avaliações, totalizando 364 pares e 1.995 avaliações vinculadas antes do corte temporal. Em 2026, a cobertura de identidade passou de 261 para 318 das 798 avaliações.

### 03.11 — Elegibilidade temporal

- [x] Executar via MCP e conferir chave única por atleta e data, datas válidas e preços positivos. Das 4.727 avaliações BRA1, 1.226 têm identidade vinculada e pelo menos uma participação explícita, alinhada e com disponibilidade estimada anterior à avaliação na mesma temporada (156 em 2023, 350 em 2024, 451 em 2025 e 269 em 2026). Outras 769 têm identidade vinculada sem esse histórico e 2.732 têm identidade pendente.
- [x] Registrar a regra temporal e seu limite. O dia seguinte ao último jogo da rodada é uma aproximação da disponibilidade dos scouts. Para cada avaliação, considerar apenas históricos com disponibilidade estimada anterior à data da avaliação. Confirmar a disponibilidade e aplicar a elegibilidade pelas janelas finais de features antes da modelagem.
- [x] Registrar a decisão aprovada de usar a rota desempenho → cartoletas → euros como abordagem principal. Depois da exclusão das 703 linhas divergentes, há 56.884 registros candidatos do Cartola no treino, antes dos filtros de features. A comparação em euros parte das 506 avaliações candidatas de treino, 451 de validação e 269 de teste. Conferir também o número de atletas distintos por posição antes de segmentar a calibração.
- [ ] Na Etapa 09, gerar previsões em cartoletas fora da amostra com cortes cronológicos e ajustar no treino a mediana da razão euros/cartoleta e a alternativa logarítmica. Comparar as duas com uma referência simples por posição e o modelo direto em euros nas mesmas observações de 2025, usando MAE em euros. Reservar 2026 para a avaliação final.
- [x] Validação explícita do 03.11 e encerramento da Etapa 03 registrados.

### 03.12 — Revisão das regras e correções do Cartola

- [x] Conferir os pesos por temporada e a aplicabilidade das ações com [Regras do Cartola](regras-cartola.md) e o CSV. A auditoria confirmou SG para as posições 1 a 3 e identificou dois casos de goleiro improvisado que explicam os 64 registros acumulados de GS em jogadores de linha. Preservar scouts e pontuações publicados.
- [x] Executar pelo MCP e exportar `data/interim/dataset_cartola_auditado.csv`. A cópia tem 114.287 linhas após a exclusão já aprovada de 703 registros. Corrigir os clubes dos dois técnicos da rodada 18 de 2023. Registrar indicadores de aplicabilidade, os dois jogos com goleiro improvisado e o bloqueio da rodada anterior. Conferir unicidade da chave e consistência de SG. Preservar o arquivo bruto.

## 03.13 — Auditoria das primeiras contagens

1. Transições validadas. O diagnóstico descritivo de 2023–2026 encontrou primeiras contagens positivas nos 19 scouts, sem reduções nem retornos a ausente. Em 2023, a participação era desconhecida em 214 dos 311 primeiros registros de G e 178 dos 289 de A. Em 2024, os 317 de G e 285 de A tinham participação confirmada.
2. A diferença dos pontos acumulados coincidiu com os pontos publicados nos 1.159 candidatos de 2023 e 4.172 de 2024. Em 2025, DS teve 405 de 575 (70,4%). Manter essa divergência em investigação, sem ajustar a regra pelo teste.
3. Segunda conferência apenas no treino. Recalcular pontos pelas contagens e pesos documentados, simulando zero para ausentes apenas na soma. Conferir primeira ocorrência, clube, alinhamento, posição, participação e avanço de um jogo. Passaram 1.159 registros em 910 atuações em 2023 e 4.168 em 2.850 atuações em 2024, incluindo ao todo 382 registros de G e 375 de A. Quatro registros de 2024 mudaram de clube apesar da pontuação compatível. Alex Santana (85465, R17), Dudu (97133, R23) e Patrick de Paula (107172, R24) iniciaram DS, e Dudu também FC. Excluir esses pares da recuperação. Uma atuação corresponde a atleta, temporada e rodada.

4. Regra experimental validada pelo usuário para 2023–2024. A aplicação em 05.1 recuperou 5.327 registros de scout em 3.760 atuações, preservando os 16.600 pares e as ausências anteriores. O impacto nas médias está no [plano da Etapa 05](etapa-05-plan.md).

## 03.13.1 — Diagnóstico dos zeros implícitos

1. Medir no treino as sequências vazias e a concordância com o placar. Relatar o histórico até o fim do campeonato separadamente.
2. Auditar as divergências de 2025 por rodada e avanço dos jogos, sem ajuste de modelos.
3. Em 05.3, simular zeros sob condições estritas, comparar com as médias atuais e com o denominador de todas as participações nos mesmos perfis e apresentar limites para validação.

**Execução pelo MCP, aguardando validação.** No treino, 42.839 células de 2023 e 90.314 de 2024 são compatíveis com zero em 16.600 atuações. Entre elas estão 8.705 de G e 9.461 de A. O placar recalculado confere em todas sob a hipótese de zero. A conferência usa a mesma fonte e não prova cada evento. Entre 1.176 combinações atleta-temporada com registro na rodada 38 e ao menos um par elegível, 602 nunca apresentaram registro de G e 648 de A. O diagnóstico do fim da temporada não orienta o preenchimento de cortes anteriores.

Na auditoria de 2025, entre rodadas contíguas com participação atual confirmada, houve 10.523 pares com avanço de um jogo e nenhuma divergência de pontos. Todos os 244 avanços de zero para dois jogos ocorreram na rodada 2. Houve 229 divergências e 15 coincidências. Em DS, as 170 divergências das 575 primeiras contagens ocorreram entre os 179 avanços de dois jogos. Proposta para 05.1 — exigir avanço de um jogo em toda diferença por partida, além dos filtros anteriores. Manter as linhas e bloquear a atribuição individual dos pares ambíguos. Revisar separadamente a participação na abertura de 2025. Nenhuma alteração nas features de validação ou teste.

## 03.13.1 · Regra aprovada e aplicada em 03.12 e 05.1–05.3

Aplicar as [regras de reconstrução](regras-cartola.md) em cópia e preservar o bruto. Esta decisão substitui o uso exclusivamente simulado dos zeros. Conferir que nenhuma diferença de várias partidas alimenta os scouts. Foram bloqueados 244 registros de jogadores com participação confirmada na rodada 2 de 2025.

No treino de 2023–2024, 16.600 pares válidos produziram 133.153 zeros inferidos em 19 ações. Comparar com a versão sem inferência, mantendo as primeiras contagens. Dos 11.576 perfis elegíveis, a cobertura de gols passou de 6.861 para 11.576 e a de assistências de 6.247 para 11.576. Nos mesmos perfis com média anterior, gols por jogo passaram de 0,2137 para 0,1365 e assistências de 0,1935 para 0,1042. Cobertura por perfil não garante histórico completo.

#### 03.14.1 — Auditoria das datas dos pares

Primeiro bloco executado no notebook. Dos 37.952 pares aprovados na 03.12, 36.700 têm datas em ordem civil e 1.252 têm data da partida atual igual ou anterior à do registro anterior. Nenhum par ficou com data ausente. O recorte de sensibilidade com até sete dias nas duas rodadas contém 27.627 pares. A aproximação de disponibilidade usa o dia seguinte ao maior fechamento entre as duas rodadas. O CSV não informa o momento de publicação. A duração da rodada não determina exclusão.

Os resultados são de diagnóstico e não alteram a base intermediária neste bloco. A propagação das restrições aos perfis por data de corte e a auditoria da evidência de identidade seguem no restante da 03.14.

#### 03.14.2 — Evidência de identidade antes da avaliação

A 03.10 preserva a data completa da transferência. A 03.14.2 cruza a primeira disponibilidade do nome ou apelido com a evidência do clube na temporada, quando exigida. Para apelidos que exigem duas temporadas, vale a segunda confirmação anual. A data da transferência aproxima a divulgação do evento e o dia após o fim da rodada aproxima a disponibilidade no Cartola. O cadastro nominal e a unicidade dos candidatos são retrospectivos.

Em 4.727 avaliações, os 364 pares aceitos respondem por 1.995 avaliações retrospectivas. Em 1.255 a evidência antecede o corte (148, 333, 464 e 310 de 2023 a 2026). As demais 740 ficam sinalizadas. Todos os pares possuem data calculada. Com o histórico preliminar da 03.11 a cobertura passa de 1.226 para 960. Consultar auditoria_id e avaliacoes_id no notebook. A revalidação dos perfis e o requisito de dez atuações permanecem pendentes.

#### 03.14.3 — Aplicação e revalidação

A 03.12 prepara a reconstrução e a 03.14.3 publica a cópia auditada após conferir sua leitura, chaves e bloqueios. A base contém 114.287 linhas. Dos 37.952 pares inicialmente aceitos, 1.252 perdem os scouts derivados por ordem civil incompatível. Restam 36.700, dos quais 16.032 no treino. Participações e contadores brutos são preservados. O campo motivo_antes_calendario permite conferir a decisão original.

O campo disponibilidade_acumulada usa a maior disponibilidade estimada até a rodada por atleta e temporada. Em 24.202 pares válidos, esse limite supera o da própria rodada. A próxima revisão de 05.2 deve aplicar o limite aos perfis e medir a sensibilidade ao atraso. As saídas anteriores de 04 e 05 ainda refletem a versão pré-calendário.

Das 4.727 avaliações, 2.732 aguardam identidade, 740 dependem de confirmação tardia e 295 carecem de participação anterior entre os vínculos disponíveis. A base_euros_preliminar contém 960 avaliações únicas por jogador e data. O vínculo depende de cadastro retrospectivo e datas estimadas. Exigir o histórico completo disponível antes da avaliação e pelo menos dez atuações ao formar os perfis. Resultados apresentados para revalidação da Etapa 03.

## Revalidação após a 03.14.3

O usuário validou a 03.14.3. A revisão da Etapa 03 foi encerrada. O efeito da data estimada consta na 05.2.
