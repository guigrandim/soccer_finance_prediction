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

## Revisão de 05.1 — Experimento aprovado no treino

Aplicar a [regra da 03.13](etapa-03-spec.md) apenas aos pares aproveitados em 2023–2024. Comparar a versão conservadora e a experimental nos mesmos cortes, preservando contagens anteriores desconhecidas. Informar registros por scout, atuações distintas, soma das ações, perfis afetados e médias em suporte comum. Identificar novos valores com uma só partida conhecida. A elegibilidade e o preço mediano independem dessa recuperação. Antes da modelagem, resolver a compatibilidade com validação e teste ou usar o desenho conservador em todos os cortes.

## 03.13.1 · Regra aprovada e aplicada em 03.12 e 05.1–05.3

Aplicar as [regras de reconstrução](regras-cartola.md) em cópia e preservar o bruto. Esta decisão substitui o uso exclusivamente simulado dos zeros. Conferir que nenhuma diferença de várias partidas alimenta os scouts. Foram bloqueados 244 registros de jogadores com participação confirmada na rodada 2 de 2025.

No treino de 2023–2024, 16.600 pares válidos produziram 133.153 zeros inferidos em 19 ações. Comparar com a versão sem inferência, mantendo as primeiras contagens. Dos 11.576 perfis elegíveis, a cobertura de gols passou de 6.861 para 11.576 e a de assistências de 6.247 para 11.576. Nos mesmos perfis com média anterior, gols por jogo passaram de 0,2137 para 0,1365 e assistências de 0,1935 para 0,1042. Cobertura por perfil não garante histórico completo.

## Revalidação após a 03.14.3

A 05.1 recebe 16.032 pares válidos no treino, com 5.009 primeiras contagens e 128.162 zeros inferidos. O perfil principal tem 11.576 registros por atleta e rodada e 4.675 combinações de atleta, temporada e data de disponibilidade. A sensibilidade de participação mantém 10.089 perfis a 50% e 6.137 a 70%. O comparador compartilha 9.758 registros com a mesma rodada, data e Y1. A janela própria tem mediana apenas diagnóstica.

A 05.2 seleciona a maior rodada acumulada disponível antes de cada avaliação na mesma temporada. Das 960 avaliações preliminares, 471 passam por dez atuações usando apenas a data da rodada final e 320 de 190 jogadores passam pela disponibilidade acumulada. São 48, 99, 171 e 2 avaliações por temporada, respectivamente. A rodada 4 de 2026 terminou em 02/09, após a última avaliação de 26/05. A aproximação de fechamento integral pode atrasar registros de outros clubes. Duas avaliações são insuficientes para concluir sobre desempenho financeiro em 2026. Investigar evidência de publicação antes de alterar a regra.

A 05.3 mantém 23 candidatas e trata cobertura da flag como diagnóstico. Todos os 19 scouts atingem 60% em sua população aplicável. Em 2.915 perfis a contagem conhecida de G e A cobre todas as atuações confirmadas. Nenhum par numérico atingiu Spearman absoluto de 0,80 com pelo menos 100 perfis comuns. A 05.4 avaliará repetição e risco de vazamento.

### 05.2 — Sensibilidade à data por clube

Nas mesmas 960 avaliações, exigir dez participações e manter a identidade e os bloqueios. Comparar a disponibilidade acumulada vigente à primeira entre ela e o último jogo do histórico do atleta acrescido de 1, 3 ou 7 dias. Selecionar uma rodada por atleta e avaliação estritamente posterior à disponibilidade. As 320 avaliações passam respectivamente a 435, 429 e 428. Em 2026 são 2, 82, 76 e 76. Com um dia, há 212 jogadores distintos e sete avaliações anteriores recebem perfil mais recente. A disponibilidade de preços e contadores carece de confirmação documental. Cenários exploratórios, base principal preservada.

### 05.2 — Sensibilidade ao horizonte do desempenho

Sobre 1.255 avaliações com evidência de identidade anterior, exigir dez participações com preço positivo. Com disponibilidade estimada pelo cenário de três dias, a temporada até o corte cobre 429 avaliações de 211 atletas. Os 365 dias anteriores cobrem 833 de 237 e o ano corrente até o corte mais a temporada anterior cobrem 880 de 243. A temporada inteira cobre 928 de 245, com 621 avaliações incluindo partidas futuras e 696 com dados ainda indisponíveis. Uso retrospectivo apenas. A base começa em 2023. O teste mede cobertura e não estima erro de conversão. Recalcular médias de ações e alvo por janela antes de comparar desempenho em validação temporal, com atenção à repetição de atletas e às mudanças de pesos.

### 05.2 — Teste retrospectivo por frequência

Uma linha por atleta, todas as temporadas e vínculos retrospectivos. Com dez participações, 289 atletas representam 1.784 avaliações e 286 têm dez registros conhecidos de G e A. Medianas individuais de preços em jogos e avaliações, frequência por atuação conhecida de cada ação e posição modal. A razão EUR/C$ tem quartis 200.753, 371.287 e 804.829. Spearman entre medianas de C$ e euros de 0,231. Uso exploratório das quatro temporadas, sem alterar o desenho principal.

### 05.4 — Repetição e vazamento no Modelo A

Treino 2023–2024. Auditar as 23 entradas permitidas, suas origens e disponibilidade. Verificar duplicidade por chave e por vetor de entradas dentro do atleta e temporada. Dos 11.576 perfis por rodada, 3.889 mudam só a participação. Entre 4.675 cortes civis, 1.328 mudam apenas a taxa. Nenhuma repetição integral ou chave duplicada. A sobreposição média dos jogos é 94,6% em 2023 e 93,0% em 2024 por data.

Comparar 4.675 cortes, 3.347 primeiros cortes e novas atuações, e todos os cortes com peso inverso por atleta e temporada recalculado dentro de cada treino. O peso de 2024 passa de 67,0% para 59,4% com ponderação. Preservar a base. A cobertura da flag é incompleta em 1.510 de 1.541 cortes de 2023 e zero de 3.134 de 2024. Usar como diagnóstico. Nenhum campo proibido nas listas. Investigar a influência indireta da coleta e da pontuação na validação. Modelo B reservado para solicitação própria.

### 05.5 — Estabilidade e seleção

No Modelo A, a estratégia C é a preferência inicial. Usar todos os cortes civis com peso inverso ao número de perfis de cada atleta na temporada, recalculado no treino de cada divisão temporal. Comparar com A e B na validação antes da escolha definitiva.

Usar 2023–2024. Medir a mudança absoluta após mais uma atuação e o erro absoluto contra a média das três próximas atuações confirmadas. Exigir três valores conhecidos por ação, jogos posteriores ao corte em ordem civil e mesma temporada. Comparar faixas de 1–4, 5–9, 10–14, 15–24 e 25+ e detalhar o décimo jogo. Medir perdas e seleção por posição.

Resultado no treino. De 1.814 combinações atleta-temporada, 800 atingiram dez participações, incluindo 44 de 175 goleiros. Entre 8.054 cortes, 3.513 ficaram sem três atuações posteriores. A mudança média absoluta em pontos caiu de 0,395 (5–9) para 0,218 (10–14) e 0,156 (15–24). O erro frente às três seguintes foi 2,053, 1,981 e 1,979. Dos 227 cortes civis com exatamente dez atuações, 124 tinham dez registros de gols e assistências. A comparação usa posições típicas por scout. As amostras variam com o seguimento e o corte civil. Manter dez como mínimo inicial e registrar denominadores. A estratégia C continua como preferência de modelagem. As curvas descrevem cada corte com nova atuação sem ponderação.

### 05.6 — Entradas reproduzíveis do Modelo A

Conferir os 4.675 cortes civis de treino usando somente atuações até a rodada do perfil e anteriores à liberação acumulada. A taxa vem de participações confirmadas divididas por flags conhecidas. As médias e denominadores dos 19 scouts coincidiram com a reconstrução. O básico combina posição, taxa e médias (21 entradas). As exposições são campos de cálculo e auditoria.

O avançado acrescenta frequências de pontos positivos e negativos, gol ou assistência, finalização e cartão, mediana, intervalo interquartil e diferença da média das cinco últimas atuações para as anteriores em ordem civil (29 entradas). Preservar ausências, exigir todos os componentes por jogo e usar pontuação completa para tendência. O catálogo ampliado catalogo_056 estende 05.3. A estratégia C será aplicada no treinamento. Os resumos descritivos dão peso igual a cada corte.

Comparar separadamente pontos oficiais e harmonizados nas mesmas atuações reconciliadas. Referência fixa DE 1,3 e DS 1,5. Médias de 3,290 e 3,635 pontos respectivamente no treino. A diferença de pesos não estima ganho de desempenho. 05.6 validada pelo usuário.
