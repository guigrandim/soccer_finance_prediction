# Etapa 03 — Especificação de Data Quality

**Status:** Etapa 03 executada via MCP, validada e encerrada pelo usuário.

## Objetivo

Auditar a qualidade do Cartola e medir quantas avaliações públicas do Transfermarkt têm identidade vinculada e histórico de desempenho anterior à data da avaliação. A abordagem principal aprovada para a modelagem tem duas etapas. Primeiro, treinar o modelo com os registros elegíveis do Cartola e o preço em cartoletas como alvo. Depois, calibrar as previsões em cartoletas com avaliações publicadas em euros do Transfermarkt. A regressão direta em euros será um comparador.

## Escopo

| Fonte | Papel na auditoria |
| --- | --- |
| `data/raw/cartola/dataset_cartola_raw.csv` | Atleta por rodada e temporada, preços e variações em cartoletas, scouts e registros de participação. |
| `data/raw/transfermarkt/player_valuations.csv.gz` | Diagnóstico de cobertura das avaliações em euros, por atleta e data, no período compatível com o Cartola. |
| `data/raw/transfermarkt/players.csv.gz` | Nomes e IDs para gerar candidatos. |
| `data/raw/transfermarkt/clubs.csv.gz` e `transfers.csv.gz` | IDs, clubes e datas de mudanças de clube para revisar identidades. |
| `data/raw/transfermarkt/appearances.csv.gz` | Fonte examinada para verificar participações. O arquivo local não inclui partidas BRA1. |
| [brasileirao-dataset](https://github.com/leeofernandes1980/brasileirao-dataset) e [CBF](https://www.cbf.com.br/futebol-brasileiro/tabelas/campeonato-brasileiro/serie-a) | Calendário de partidas e referência oficial para conferir datas e remarcações. |

Limitar o diagnóstico financeiro a avaliações públicas. A investigação de taxas de transferência e a auditoria completa das tabelas auxiliares ficam para análises que precisem dessas fontes. Usar `BRA1` quando o campo histórico da avaliação indicar a liga doméstica do jogador naquela data. Mostrar quantos atletas e datas a fonte cobre por temporada, quantas avaliações têm valor em euros utilizável e quantos casos da amostra puderam ser vinculados ao Cartola.

## Regras de qualidade

- **Granularidade e chaves.** Conferir atleta–temporada–rodada no Cartola e verificar a unicidade de atleta–data no recorte das avaliações públicas.
- **Faltantes e consistência.** Distinguir ausência, zero e não participação nos scouts. Investigar alvos não positivos, valores extremos, datas inválidas e posições ou clubes incompatíveis no Cartola. Nas avaliações, limitar a checagem às chaves, datas e valores em euros necessários para medir a cobertura.
- **Identidade e tempo.** Testar a vinculação em uma amostra pequena e rastreável, distribuída pelos períodos disponíveis. Usar nomes para gerar candidatos e exigir evidência adicional, como clube na época, para confirmar o vínculo. Registrar confirmados, ambíguos e sem correspondência. Verificar se há datas confiáveis para alinhar scouts e avaliações sem olhar para o futuro. A cobertura dessa amostra é diagnóstica.
- **Preparação e partições.** Preservar fontes brutas e registrar conversões e remoções. Propor inicialmente treino em 2023–2024, validação em 2025 e teste em 2026, sujeitos à cobertura temporal do Cartola. Sinalizar se a disponibilidade das avaliações exigirá um recorte menor para a calibração. Fazer o diagnóstico estrutural no conjunto disponível e concentrar a exploração ligada ao alvo no treino. Ajustar tratamentos aprendidos na Etapa 07.

Na modelagem, gerar previsões em cartoletas fora da amostra com cortes cronológicos. Para cada avaliação do treino, usar uma previsão baseada no desempenho que já estaria disponível na data de corte. Começar com a mediana da razão entre avaliação em euros e previsão positiva em cartoletas. Comparar esse fator geral com uma regressão entre o log da avaliação em euros e o log das cartoletas previstas. Avaliar fatores por posição apenas quando a cobertura de atletas distintos permitir. Comparar as calibrações com uma referência simples em euros por posição e uma regressão direta em euros, usando as mesmas avaliações e datas na validação de 2025. Medir MAPE em cartoletas no primeiro modelo e MAE em euros nas comparações financeiras. Reservar 2026 para a avaliação final. A saída em euros representa uma referência de mercado calibrada a partir de avaliações publicadas.

## Critérios de aceitação

- O notebook documenta cobertura, chaves, tipos, faltantes, duplicatas e inconsistências do Cartola, com justificativa e contagem do impacto das decisões de limpeza.
- O diagnóstico do Transfermarkt mostra a cobertura por temporada, os vínculos de identidade, as pendências rastreáveis e as perdas na checagem temporal. A base candidata mantém chave única por ID do Transfermarkt e data de avaliação, com data válida e valor positivo.
- Os cortes cronológicos do Cartola ficam registrados para a Etapa 07. Cada subetapa é executada via MCP e submetida à validação antes de avançar.

## Extensão aprovada — Calendário, identidade e elegibilidade temporal

A pergunta é quantas avaliações históricas em euros podem ser associadas a um atleta do Cartola com desempenho disponível antes da data da avaliação.

- Avaliar o calendário de partidas do [brasileirao-dataset](https://github.com/leeofernandes1980/brasileirao-dataset) para 2023–2026. Registrar versão, fonte, cobertura e divergências. Usar a [CBF](https://www.cbf.com.br/futebol-brasileiro/tabelas/campeonato-brasileiro/serie-a) como referência para conferir partidas realizadas e adiamentos.
- Relacionar temporada, rodada e clube à partida. Conferir o alinhamento com o Cartola, incluindo divergências de IDs em 2023 e partidas que o fantasy possa ter tratado em outra rodada. A data do jogo é uma referência temporal. Quando a publicação dos scouts não puder ser comprovada, aplicar uma regra conservadora de disponibilidade e registrar os casos incertos. Com avaliações sem horário, excluir scouts cuja disponibilidade caia no mesmo dia.
- Usar nome completo e apelido normalizados para gerar candidatos. Usar evidência adicional, como clube histórico, para resolver identidades ambíguas. Associar avaliações pelo ID confirmado do Transfermarkt, independentemente do clube da avaliação. Gerar um diagnóstico com uma linha por atleta e data de avaliação, mantendo os identificadores de origem.
- Manter 2023–2024 como treino candidato, 2025 como validação e as 798 avaliações BRA1 de 2026 como universo inicial do teste em euros. A cobertura de identidade e histórico anterior determina a amostra candidata à calibração e à comparação em euros. O treinamento do primeiro modelo usa os registros elegíveis do Cartola, inclusive os que não têm avaliação correspondente no Transfermarkt.

### 03.9 — Calendário

Manter a data de cada partida. Intervalos longos entre jogos da mesma rodada são parte do calendário. A exclusão da base de desempenho se aplica às 703 linhas divergentes da rodada 1 de 2023. Nas linhas afetadas da rodada 2, bloquear a diferença de scouts calculada a partir da rodada anterior. Preservar o CSV bruto.

### 03.10 — Identidade

Manter uma relação de um para um entre os IDs aceitos. Permitir evidência de transferências datadas para confirmar variantes de nome. Para aceitações apoiadas apenas em apelido, exigir correspondência de clube em duas temporadas. Associar os valores pelo ID do Transfermarkt. Manter candidatos, conflitos e IDs sem vínculo em `revisao_vinculos` para a segunda passagem do CRISP-DM.

### 03.11 — Elegibilidade temporal

Na triagem inicial, exigir ao menos uma participação explícita, com clube e rodada alinhados, na mesma temporada da avaliação. Estimar a disponibilidade como o dia seguinte ao último jogo da rodada e exigir uma data estritamente anterior à avaliação. A regra aproxima a disponibilidade dos scouts. A confirmação das datas e a elegibilidade pelas janelas finais de features ainda precisam ser verificadas.

### 03.12 — Revisão das regras e correções do Cartola

Usar [Regras do Cartola](regras-cartola.md) como referência de domínio. Conferir consistência por posição e temporada, corrigir somente campos com evidência e documentar as exceções válidas. Exportar uma cópia analítica com os indicadores e as correções, preservando o CSV bruto.

## 03.13 — Auditoria das primeiras contagens

Determinar quando uma primeira contagem positiva pode representar ações da rodada. Distinguir a primeira linha disponível, ausência persistente, início, repetição, aumento, redução e interrupção. Separar participação, posição, temporada, clube, lacunas e bloqueios de 2023.

A confirmação proposta exige par contíguo do mesmo atleta, temporada e clube, IDs alinhados, ausência anterior, primeira contagem positiva, ação aplicável, participação confirmada, avanço de um jogo, peso compatível e total reconciliado. Preservar os bloqueios de 05.1. Não preencher as rodadas anteriores nem deduzir ausência de ação de um campo vazio. A conferência é interna ao Cartola e não identifica eventos de forma independente.

Reportar candidatos por scout e atuações distintas, exemplos, exclusões e limitações. Antes de atualizar a cópia analítica ou 05.1, validar a regra e documentar o impacto frente aos 16.600 pares de treino.

## 03.13.1 — Diagnóstico dos zeros implícitos

Investigar no treino se o contador ainda vazio é compatível com zero em atuação confirmada. Exigir posição elegível, par alinhado e contíguo no mesmo clube, avanço de um jogo, ausência do contador e dos pontos específicos até o corte e reconciliação. Separar evidência interna de confirmação externa. Examinar retrospectivamente atletas sem registro até a última rodada, sem usar esse fato para imputar. Isolar o diagnóstico de 2025. Comparar denominadores em perfis equivalentes, sem alterar a base principal.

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
