# Etapa 03 — Especificação de Data Quality

**Status:** escopo aprovado. Bloco 03.7 em validação.

## Objetivo

Auditar a qualidade do Cartola e fazer um diagnóstico de viabilidade no Transfermarkt. O diagnóstico verifica se há atletas e períodos em comum para estimar, em etapa posterior, uma referência em euros a partir de cartoletas.

## Escopo

| Fonte | Papel na auditoria |
| --- | --- |
| `data/raw/cartola/dataset_cartola_raw.csv` | Atleta por rodada e temporada, preços e variações em cartoletas, scouts e registros de participação. |
| `data/raw/transfermarkt/player_valuations.csv.gz` | Diagnóstico de cobertura das avaliações em euros, por atleta e data, no período compatível com o Cartola. |
| `data/raw/transfermarkt/players.csv.gz` e `clubs.csv.gz` | Consulta pontual a nomes, identificadores e clubes para conferir os vínculos da amostra, caso necessário. |

Limitar o diagnóstico financeiro a avaliações públicas. A investigação de taxas de transferência e a auditoria completa das tabelas auxiliares ficam para análises que precisem dessas fontes. Usar `BRA1` quando o campo histórico da avaliação indicar a liga doméstica do jogador naquela data. Mostrar quantos atletas e datas a fonte cobre por temporada, quantas avaliações têm valor em euros utilizável e quantos casos da amostra puderam ser vinculados ao Cartola.

## Regras de qualidade

- **Granularidade e chaves.** Conferir atleta–temporada–rodada no Cartola e verificar a unicidade de atleta–data no recorte das avaliações públicas.
- **Faltantes e consistência.** Distinguir ausência, zero e não participação nos scouts. Investigar alvos não positivos, valores extremos, datas inválidas e posições ou clubes incompatíveis no Cartola. Nas avaliações, limitar a checagem às chaves, datas e valores em euros necessários para medir a cobertura.
- **Identidade e tempo.** Testar a vinculação em uma amostra pequena e rastreável, distribuída pelos períodos disponíveis. Usar nomes para gerar candidatos e exigir evidência adicional, como clube na época, para confirmar o vínculo. Registrar confirmados, ambíguos e sem correspondência. Verificar se há datas confiáveis para alinhar scouts e avaliações sem olhar para o futuro. A cobertura dessa amostra é diagnóstica.
- **Preparação e partições.** Preservar fontes brutas e registrar conversões e remoções. Propor inicialmente treino em 2023–2024, validação em 2025 e teste em 2026, sujeitos à cobertura temporal do Cartola. Sinalizar se a disponibilidade das avaliações exigirá um recorte menor para a calibração. Fazer o diagnóstico estrutural no conjunto disponível e concentrar a exploração ligada ao alvo no treino. Ajustar tratamentos aprendidos na Etapa 07.

Na etapa de modelagem, testar uma taxa geral em euros por cartoleta, ajustada com dados de treino. Comparar taxas por posição quando houver amostra suficiente e usar a regressão direta em euros como referência. Avaliar a conversão em datas posteriores com cartoletas previstas fora da amostra. O diagnóstico desta etapa mede a disponibilidade de dados para esse teste.

## Critérios de aceitação

- O notebook documenta cobertura, chaves, tipos, faltantes, duplicatas e inconsistências do Cartola, com justificativa e contagem do impacto das decisões de limpeza.
- O diagnóstico do Transfermarkt mostra cobertura de atletas e avaliações em euros por temporada, um teste amostral de vínculo e as limitações de identidade e data relevantes para a futura calibração.
- Os cortes cronológicos do Cartola ficam registrados para a Etapa 07. Cada subetapa é executada via MCP e submetida à validação antes de avançar.
