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
