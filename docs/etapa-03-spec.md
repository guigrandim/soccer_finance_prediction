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
