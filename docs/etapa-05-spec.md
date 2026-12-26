# Etapa 05 — Engenharia de features

**Status:** Etapa 05 executada e validada.

## Objetivo

Construir perfis de desempenho que possam ser calculados da mesma forma no notebook e na aplicação. Cada perfil representa um jogador em uma data de corte, com informações publicadas até essa data.

## Regras do perfil

- A regra principal aprovada exige pelo menos dez participações confirmadas acumuladas na temporada até a data de corte. Usar todas as atuações confirmadas até esse ponto e calcular a mediana dos preços publicados nessas atuações como alvo candidato em cartoletas. Manter como comparador o desenho inicial da Etapa 01, com dez rodadas consecutivas e pelo menos cinco participações confirmadas. Ao comparar modelos, fixar a mesma resposta e o mesmo conjunto de avaliações.
- Registrar a taxa de participação em rodadas com flag conhecida e a cobertura da flag entre as rodadas em que o atleta tem registro no CSV. Esses indicadores complementam as médias de desempenho e ficam fora da regra de elegibilidade por percentual.
- Recuperar o scout por partida apenas a partir de registros acumulados comparáveis do mesmo atleta, temporada e clube, em rodadas consecutivas. Respeitar a exclusão de 703 linhas de 2023 e o bloqueio na rodada seguinte. Tratar saltos, reinícios e diferenças negativas de contagem como pontos de verificação.
- Distinguir participação confirmada, ausência de participação e participação desconhecida. Uma ação só recebe zero quando a documentação ou a reconciliação oferece evidência de que não ocorreu. Médias por ação usam as participações com scout conhecido e registram o denominador. Usar métricas por partida enquanto a cobertura de minutos confiáveis não estiver estabelecida.
- Tratar aplicabilidade por posição. Gol é possível para todas as posições de jogador, inclusive goleiros. Técnicos ficam fora do perfil de jogadores e têm scouts próprios. Calcular cobertura e denominadores na população em que cada ação se aplica.
- Propor posição, médias de ações ofensivas, defensivas e disciplinares, desempenho médio, medidas de regularidade e participação. Comparar redundância entre contagem de ações, pontos por scout e pontuação total nos dados de treino. Preço, variação, mínimo para valorizar e identificadores ficam fora das entradas do modelo em cartoletas. Preço e variação permanecem disponíveis para diagnóstico e para definir a resposta onde previsto.
- Preservar treino em 2023–2024, validação em 2025 e teste em 2026. Usar treino para escolher ou ajustar transformações. Reservar a aplicação formal do split e das transformações aprendidas para a Etapa 07. A calibração posterior usa os vínculos e as datas elegíveis do Transfermarkt definidos na Etapa 03.

## Critérios de aceitação

- Mostrar exemplos rastreáveis de scouts por rodada, incluindo pelo menos um par aproveitável e um par bloqueado, e medir cobertura e perdas por motivo.
- Documentar para cada feature o nome, fonte, janela, unidade, denominador, disponibilidade, tratamento de ausência e justificativa.
- Mostrar um exemplo de perfil com o corte, as atuações que entraram no histórico acumulado e a mediana usada como alvo. Conferir que o perfil usa dados de rodadas publicadas até o corte.
- Identificar grupos redundantes de explicativas e registrar a decisão de manter ou remover cada candidato. Reportar o impacto dos filtros na cobertura sem usar os resultados do teste para tomar decisões.
