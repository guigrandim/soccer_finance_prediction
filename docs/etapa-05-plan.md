# Etapa 05 — Plano de engenharia de features

**Status:** Etapa 05 executada e validada.
**Notebook:** `notebooks/soccer_finance.ipynb`.
**Especificação:** [etapa-05-spec.md](etapa-05-spec.md).

## 05.1 — Scouts por rodada

1. Confirmar pelo MCP a sessão e o kernel. Reaproveitar a base analítica e as sinalizações de calendário e divergência da Etapa 03.
2. Ordenar por atleta, temporada e rodada. Verificar participação, consecutividade, clube, validade dos registros e comportamento da diferença dos contadores acumulados.
3. Construir scouts por partida com uma classificação para valores conhecidos, zeros com evidência, ausências e pares inválidos. Quantificar a cobertura por motivo e mostrar exemplos rastreáveis. Solicitar validação antes de avançar.

**Resultado do 05.1:** 16.600 pares aproveitados no treino, sendo 5.845 em 2023 e 10.755 em 2024. A diferença dos pontos acumulados reconciliou com a pontuação publicada nesses pares. Foi verificado que os 703 registros protegidos pelo bloqueio da rodada anterior ficaram sem scouts por diferença. Entre os pares aproveitados, a cobertura de gols foi de 45,3%, assistências de 40,7% e desarmes de 86,7%. Para defesas, a cobertura entre goleiros foi de 96,4%. Um contador igual e preenchido nos dois registros sustenta zero. Ausências permanecem desconhecidas.

**Retomada após 03.12:** a reconstrução usa a cópia analítica auditada e calcula cobertura somente em pares aplicáveis ao scout. Entre os 6.237 pares elegíveis para SG no treino, 5.254 tiveram scout conhecido (84,2%). Os 703 bloqueios permanecem sem diferença de scouts.

## 05.2 — Perfil por atleta e data de corte

Usar a população elegível de cada scout. Gols continuam elegíveis para goleiros, e o perfil de jogadores abrange as posições 1 a 5. Técnicos têm ações próprias.

1. Construir a janela de dez rodadas encerradas na mesma temporada, registrar a cobertura de participação e exigir pelo menos cinco participações confirmadas. Preservar a distinção entre o número de rodadas, o número de participações e o denominador disponível por ação.
2. Calcular as médias por ação, posição, participação e candidatos de desempenho e regularidade. Calcular separadamente o alvo como mediana dos preços da janela.
3. Conferir um perfil completo, as datas de corte e o impacto das regras na cobertura. Registrar o formato das entradas para a aplicação e solicitar validação.

**Resultado do 05.2:** foram construídos 14.078 perfis elegíveis no treino (4.693 em 2023 e 9.385 em 2024), de 677 jogadores distintos. Entre 55.390 registros de jogadores no treino, 16.046 não tinham janela completa e 25.266 tinham janela completa, mas menos de cinco participações confirmadas. As rodadas fora do denominador de cada scout permanecem representadas nos indicadores de disponibilidade. Para a aplicação, a entrada candidata é posição, taxa de participação confirmada, pontos médios e dispersão quando jogou, e médias de scouts conhecidos em dez rodadas. Os denominadores acompanham o perfil para avaliar cobertura. Preços entram no alvo, calculado como mediana da janela.

**Comparação de elegibilidade solicitada após o 05.2:** na cópia analítica do treino, exigir pelo menos dez participações confirmadas acumuladas na temporada gera 11.576 perfis candidatos. Desses, 1.818 ficam fora da regra inicial, e 4.320 perfis da regra inicial ainda não alcançaram dez participações. Exigir também taxa de participação de pelo menos 50% ou 70%, calculada sobre as flags conhecidas, leva a 10.089 ou 6.137 perfis, respectivamente. A cobertura mediana da flag no recorte de dez participações é de 50% em 2023 e 100% em 2024. Assim, a taxa deve vir acompanhada da cobertura. Contagens conferidas na cópia auditada, antes da reconstrução das features. A execução do quadro no notebook ficou pendente por tempo limite da sessão do MCP.

**Regra principal aprovada:** usar todas as atuações confirmadas na mesma temporada até o corte, desde que haja pelo menos dez. Usar a taxa de participação e a cobertura da flag como informações complementares. Calcular a referência em cartoletas pela mediana dos preços publicados nas participações. Preservar o perfil consecutivo como comparador de cobertura e de features. Usar o mesmo alvo e os mesmos cortes ao comparar o erro dos modelos.

**Execução do perfil acumulado:** 11.576 perfis elegíveis no treino (2.386 em 2023 e 9.190 em 2024), comparados aos 14.078 do desenho consecutivo. No exemplo de Fábio Santos até a rodada 37 de 2023, houve 11 participações confirmadas entre 19 rodadas com flag conhecida e 36 rodadas observadas. A taxa foi 57,9%, com 52,8% de cobertura da flag. O alvo mediano dos preços nas 11 participações foi C$ 5,20.

## 05.3 — Cobertura, redundância e documentação

1. Comparar grupos de features redundantes no treino. Documentar disponibilidade, métricas descritivas, janela, denominadores, motivação e tratamento de ausências.
2. Conferir o conjunto de candidatos e a exclusão de preço, variação contemporânea e demais campos que revelem o alvo. Registrar os cortes a aplicar na Etapa 07 e os aspectos temporais que a calibração em euros deve respeitar.
3. Apresentar a saída do notebook executada pelo MCP e solicitar validação do bloco e da Etapa 05.

**Resultado do 05.3:** diagnóstico e catálogo de 24 features candidatas nos 11.576 perfis acumulados de treino. As médias de gols e assistências têm cobertura de 58,2% e 52,6%, respectivamente. SG tem 4.266 de 4.362 perfis aplicáveis com valor (97,8%) e DE tem 721 de 721 (100%). Não houve pares com Spearman absoluto de pelo menos 0,80 entre aqueles com pelo menos 100 perfis em comum. A comparação inicial usa um conjunto de scouts com cobertura de pelo menos 60% no grupo aplicável e um conjunto de pontuação média e dispersão. Ambos incluem posição e indicadores de participação. Gols e assistências permanecem candidatos complementares. Pontos por scout ficam fora das entradas por derivarem das contagens.

## Revisão de 05.1 — Primeira contagem positiva

Regra de 03.13 aprovada e executada pelo MCP no treino. O notebook mantém a versão conservadora em `scouts_conservadores_051` e a máscara por ação em `recuperados_051`. Os valores anteriores de 05.3 são a referência histórica. A nova tabela após 05.3 compara as mesmas chaves de perfil acumulado.

| Ano | Registros de scout recuperados | Atuações distintas | Soma das contagens | Perfis com média nova ou alterada |
| --- | ---: | ---: | ---: | ---: |
| 2023 | 1.159 | 910 | 1.320 | 1.867 de 2.386 |
| 2024 | 4.168 | 2.850 | 5.073 | 9.187 de 9.190 |

Os 16.600 pares e os 11.576 perfis permanecem elegíveis. Houve mudança em 11.054 perfis de 576 jogadores distintos. As contagens somam tipos de ação diferentes e não medem produção comparável entre posições.

| Scout | Perfis com valor antes | Depois | Média antes | Média depois |
| --- | ---: | ---: | ---: | ---: |
| G | 6.732 | 6.861 | 0,1108 | 0,1982 |
| A | 6.086 | 6.247 | 0,0751 | 0,1718 |
| DS | 10.964 | 10.986 | 1,0310 | 1,0609 |
| SG | 4.266 | 4.290 | 0,2828 | 0,3298 |

Médias dos perfis que já tinham valor, por atuação conhecida de cada scout. Os 129 novos valores de G e 161 de A têm denominador de uma única partida. Ambos os scouts permanecem abaixo do limiar exploratório de 60%. A recuperação pode elevar a média por incluir a primeira ocorrência positiva sem incluir jogos anteriores. Em 05.5, medir sensibilidade ao denominador por scout. Tratar o experimento como diagnóstico até definir tratamento reproduzível em todas as temporadas. A divergência de 2025 continua aberta. Aguardar validação do impacto.

## 03.13.1 — Diagnóstico dos zeros implícitos

O usuário validou os resultados da primeira recuperação. Medir a sensibilidade dos denominadores na continuação de 03.13.1, preservando as médias originais e o preço mediano.

**Simulação de 03.13.1 executada no treino.** O número de perfis com alguma informação de G passou de 6.861 a 11.576 e o de A de 6.247 a 11.576. Nos perfis com valor antes da simulação, as médias de G e A passaram de 0,2137 e 0,1935 para 0,1365 e 0,1042 por atuação elegível. O cenário extremo com todas as participações foi 0,1314 e 0,1002. O suporte aqui inclui as primeiras contagens recuperadas, diferentemente da comparação anterior. Em 6.571 perfis ainda faltam atuações nos denominadores de G e A. No corte de Edenílson na rodada 36 de 2023, um gol em uma partida conhecida vira um gol em 11 partidas na simulação. Preservar a origem de cada zero inferido e manter a versão conservadora para comparação. A adoção depende da validação do usuário.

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
