# Plano de execução da revisão metodológica

**Plano aprovado · execução de R01–R08 encerrada** · [Especificação e critérios de aceitação](revisao-metodologica-spec.md)

Objetivo imediato: corrigir as etapas 01–05 na origem, revalidar os resultados afetados e só então iniciar 06.1. O planejamento abaixo separa correções identificadas, investigações pendentes e comparações que exigem modelos treinados.

## Ordem e aprovações

1. Após aprovação deste par, atualizar [AGENTS.md](../AGENTS.md), [metodologia.md](metodologia.md) e [README.md](../README.md). Incorporar a ordem abaixo, os controles R01–R11, a convenção de diferencial, as limitações temporais e as responsabilidades futuras. Não publicar resultados ainda não medidos.
2. Revisar os pares `docs/etapa-NN-spec.md` e `docs/etapa-NN-plan.md` de 01–06. Preservar as validações originais com data ou versão disponível, identificar os trechos reabertos e apresentar os pares revisados antes da execução de cada etapa. Atualizar [regras-cartola.md](regras-cartola.md) somente com regras sustentadas pela auditoria.
3. Conferir pelo MCP a sessão, o kernel do projeto, as saídas e a integridade dos metadados do [notebook](../notebooks/soccer_finance.ipynb). Registrar a versão anterior, os números de referência da spec e os arquivos derivados. Localizar células pelo conteúdo ou ID, pois a numeração pode mudar.
4. Trabalhar pelo MCP, um bloco por vez. Em cada bloco, mostrar a regra anterior, evidência, proposta, impacto e pendências. Aguardar validação antes do seguinte. Quando houver mudança de dados, preservar a referência anterior, corrigir o produtor e reexecutar as dependências em ordem. Não sobrescrever o bruto.

## Matriz de correções nas etapas concluídas

| Trecho existente | Correção proposta na origem | Recalcular ou conferir |
| --- | --- | --- |
| 01.1 · Perfil que será precificado | Substituir a janela inicial como definição principal por dez ou mais atuações acumuladas. Explicitar que o modelo estima o nível de preço da produção conhecida no corte. | Texto, entradas do exemplo e alinhamento com Y1 em 05.2. |
| 01.2–01.3 · Comparação e MAPE | Preservar o sinal validado de referência menos publicado. Corrigir a metodologia divergente. Centralizar a conta repetida do cenário na função comum. Diferenciar pedida e avaliação pública e identificar simulação, faixa ilustrativa e ROI. | Reexecutar exemplos após a revisão da função. Conferir sinais, percentual, classificação, datas e os cenários com mesmo MAPE. |
| 02 · 0.0 e 0.1 | Centralizar imports e funções usadas nas correções. Na função de comparação, impedir que NaN ou infinito seja classificado dentro da faixa. Tratar referência inválida, limites invertidos, datas inconsistentes e defasagem. Manter docstrings NumPy em português. | Revisar primeiro o contrato em 01, depois a função e suas chamadas. Conferir exemplos abaixo, dentro, acima e pendentes. |
| 03.1–03.3 · Dicionário, dimensão e tipos | Distinguir data do jogo, publicação estimada, corte e avaliação. Identificar contadores acumulados, papéis dos campos e chaves de cada base. | Conferir tipos, unicidade e contagens no bruto e na cópia analítica separadamente. |
| 03.4–03.7 · Ausências e estatísticas | Separar ausência estrutural, sem participação, flag desconhecida, zero e contador não iniciado. Identificar como preliminares as somas brutas comparadas a pontos da partida. Usar diferenças reconciliadas para produção por partida. | Após 03.13, refazer tabelas afetadas de cobertura, distribuição e extremos no treino, com denominadores por posição. |
| 03.8–03.9 · Cortes e calendário | Manter cortes por temporada e corrigir a disponibilidade dos insumos em partidas remarcadas. Não excluir uma rodada pela duração. | Após 03.14, conferir ausências de datas, inversões cronológicas, limites e os bloqueios de 2023. |
| 03.10–03.11 · Identidade e elegibilidade | Preservar a data completa da evidência de transferência antes de agregar por ano. Separar confirmação retrospectiva e disponível no corte. Renomear a elegibilidade de uma participação como preliminar. | Reconciliar vínculos e pendências. Após 05.2, gerar o recorte de dez atuações para 06.4 sem repetir a mesma avaliação. |
| 03.12 · Base auditada | Propagar somente correções aprovadas em 03.13–03.14, incluindo motivo e procedência. Manter exceções documentadas, técnicos separados e bloqueio da rodada 2 de 2023. | Regerar a cópia intermediária e conferir a leitura pelas etapas posteriores. |
| 04.1–04.3 · Mapa e hipóteses | Alinhar a base usada nas comparações à cópia auditada. Separar valorização da rodada e preço mediano. Manter o contexto original de quatro anos identificado como exploratório. | Revisar tabela, mapa e textos atingidos. Preservar o PNG original se não houver mudança. Usar treino para análises novas. |
| 05.1 · Scouts por partida | Aplicar as regras validadas de primeira ocorrência, pares consecutivos, disponibilidade, aplicabilidade e reconciliação. Bloquear diferenças após lacuna ou reinício sem evidência. | Comparar pares válidos, zeros, desconhecidos e ações recuperadas por scout, posição e ano. |
| 05.2 · Janelas e alvo | Construir separadamente os dois desenhos, evitando sobrescrever o perfil principal ao reexecutar a célula. Vincular Y1 por atleta, temporada e corte comum. Registrar a última disponibilidade dos componentes. | Reconciliar elegibilidade, preços, denominadores, novos cortes sem atuação e exemplos individuais. Reproduzir a sensibilidade de participação antes pendente no notebook. |
| 05.3 · Catálogo e redundância | Rever o limiar inicial de 60% após a recuperação dos scouts. Separar metadados, candidatas e campos proibidos. Distinguir ter um valor de ter cobertura adequada nas atuações. | Atualizar as 24 candidatas de referência, grupos de features, suporte das correlações e justificativas para G e A. |

## Blocos de investigação que orientam as correções

### 03.13 — Como os contadores começam e se interrompem

1. No treino, tabular ausente → ausente, ausente → valor, valor → ausente e valor → valor. Separar primeiro registro, troca de clube, reinício, salto e repetição sem atuação. Começar por G e A e estender aos demais scouts aplicáveis.
2. Mostrar sequências reais anonimizadas por ID com contador, pontos derivados e total publicado. Confrontar hipóteses com as regras por temporada. Proibir usar uma primeira ação futura para preencher retrospectivamente um perfil anterior.
3. Comparar o cálculo conservador e a recuperação sustentada. Relatar ambiguidades, ganhos e perdas. Validar a regra antes de aplicá-la em 03.4–03.7, 03.12 e 05.1.

### 03.14 — Calendário e identidade

1. Rastrear casos normais e remarcados. Comparar ordem de rodada e disponibilidade civil, incluindo os dois registros usados no delta. Se faltar confirmação, marcar a aproximação e apresentar a sensibilidade em recorte mais restrito.
2. Para cada vínculo, identificar quando se completou a evidência exigida, inclusive a segunda temporada quando aplicável. Comparar cobertura retrospectiva e no corte. Manter pendências rastreáveis sem forçar correspondências.
3. Corrigir 03.8–03.12 e apresentar perdas por motivo. Revalidar a Etapa 03 antes de atualizar as etapas dependentes.

### 05.4 — Repetição e vazamento de variáveis

1. Contar duplicatas de chave, perfis idênticos, cortes sem nova atuação e cortes em que só a participação mudou. Reportar perfis por jogador, sobreposição de partidas e peso de cada temporada.
2. Rastrear cada candidata até a origem. Conferir lista permitida, excluir identificadores, preços, variações, mínimo para valorizar, alvos, pedida e derivados financeiros. Quantificar quanto a cobertura identifica 2023. Separar o indicador de qualidade da taxa esportiva.
3. Preparar três desenhos para avaliação posterior: todos os cortes, apenas novos jogos e peso inverso ao número de perfis por atleta e temporada no treino de cada bloco. Não excluir perfis automaticamente.

### 05.5 — Estabilidade e seleção

Comparar os grupos de R07 com curvas por posição. Medir denominadores por ação, mudança da média após mais uma atuação e erro em relação às próximas atuações em horizonte comum definido antes do cálculo. Usar o futuro apenas como resposta diagnóstica dentro do treino. Comparar quem atinge dez jogos com quem fica de fora, sem atribuir causas de ausência sem evidência.

### 05.6 — Entradas reproduzíveis

Separar perfil básico (posição, exposições, participação e médias informáveis) e avançado (histórico ou estatísticas adicionais). Examinar frequência de pontos positivos e negativos, mediana, IQR, gols e assistências, finalizações, SG, cartões, ações decisivas e tendência das cinco últimas atuações frente às anteriores. Exigir denominadores comuns para somas, retirar equivalências redundantes e distinguir pesos oficiais e harmonizados de DE e DS. Atualizar 05.3 e revalidar 05.

## Retomada da exploração

Manter a ordem 06.1 → 06.2 → 06.3 → 06.4. Para investigar o alvo antes da conversão sem inverter a numeração, propor **06.3.1 — Diagnóstico do preço** dentro da multivariada, em lugar do 06.5 sugerido na revisão. A autocorrelação temporal continua separada dos mapas de Spearman e V de Cramér.

- **06.1–06.2** — Atualizar contagens. H1 exige histórico prévio real. H2 controla fase, posição, média e jogos. H4 separa ausência e desconhecido. H6 compara posições em faixas equivalentes. H8 confronta surpresas de magnitudes semelhantes, preservando o sinal. Manter um gráfico e uma tabela por hipótese.
- **06.3.1** — Priorizar HP1 e HP6 (persistência do primeiro preço aos 10, 15, 20 e 25 jogos), HP7 (dispersão entre semelhantes), HP4 (ações decisivas com pontuação próxima) e HP5 (participação com produção semelhante). Controlar posição, ano e exposição. Excluir a primeira observação da mediana em uma análise de sensibilidade para evitar associação mecânica. Não usar preço para formar os grupos de semelhança esportiva.
- **Complementares** — Registrar HP2 (regularidade), HP3 (frequência acima da média anterior), HP8 (forma recente), HP9 (posição) e HP10 (composição dos scouts, junto a HP4). Comparar Y1 com média e último preço (Y2–Y3). Usar evolução absoluta e relativa (Y4–Y5) só para diagnóstico, sem MAPE para valores nulos ou negativos. Y6 é o valor em euros. Eficiência por C$ ou EUR fica fora das entradas. Agrupamento tático é opcional após os modelos de referência.
- **06.4** — Preservar HF1–HF10. Incorporar HF11 (seleção dos vinculados, comparando preços esportivos e distribuições financeiras disponíveis em cada fonte), HF12 (dispersão em EUR entre semelhantes), HF14 (extensão do histórico) e HF17 (peso igual por atleta). Reaproveitar gráficos e tabelas existentes. Não interpretar associação como causalidade.

## Comparações que ficam para modelagem e avaliação

| Etapa | Decisão e evidência |
| --- | --- |
| 07–08 | Preparar partições e blocos com datas, grupos, pesos e contrato de entradas. Ajustar transformações dentro do treino. Separar ausência estrutural de imputável. Auditar interseções de chaves, datas e histórico. |
| 09.7 | Comparar na validação de 2025 os três desenhos de 05.4 e o treino com 2023–2024, só 2024, peso igual por temporada e peso por atleta/temporada. Variar um fator por vez mantendo casos, alvo e modelo de referência. |
| 09.7 · contribuição das variáveis | E01 mediana por posição, E02 scouts, E03 mais posição, E04 mais participação, E05 mais regularidade, E06 pontos oficiais e posição, E07 pontos harmonizados e posição, E08/E09 mesmo conjunto completo com e sem cobertura. Comparar MAPE, MAE e cobertura. |
| 09.8–10 | Manter FC01–FC12. Avaliar HF13 (ganho com idade conhecida no corte), HF15 (via C$ versus direta) e HF16 (ganho sobre mediana por posição). Comparar MAE em EUR nos mesmos atletas e datas, viés e perdas. Congelar decisões antes do teste. |
| 11–12 | Confirmar no teste reservado. Avaliar HF18 (defasagem da última atuação), erro por jogador com peso igual, conhecidos e novos, exposição, cobertura, preço baixo, posição, ranking e cobertura das faixas. Relatar o período parcial de 2026. Relacionar decisão e ROI sem converter diferença de mercado em ganho automático. |
| 13 | Conferir paridade de entradas e resultados entre notebook, formulário e API. Disponibilizar apenas perfis que tenham sido validados. |

## Encerramento da revisão anterior à 06.1

Apresentar um quadro R01–R11 com evidência, decisão, impacto, limitações e próxima etapa. Confirmar que as células corrigidas alimentam as saídas atuais, que as diferenças foram reconciliadas e que os resultados históricos estão identificados. Solicitar validação de R01–R08 e dos documentos atualizados da Etapa 06. Manter R09–R11 em acompanhamento até as etapas correspondentes.

## Fechamento do Modelo A antes da 06.1

| Controle | Evidência e decisão | Limitação e acompanhamento |
| --- | --- | --- |
| R01 | Y1 acumulado com dez atuações. Exemplos conferidos pela função comum, inclusive datas e números inválidos. | Mesmo MAPE alterou decisões distintas. Rever ROI nas etapas 11–12. |
| R02 | 16.032 pares de treino após calendário, 128.162 zeros inferidos e 5.009 primeiras contagens. | Manter origem e denominador por scout. |
| R03 | 1.252 diferenças bloqueadas. 960 avaliações preliminares e 320 elegíveis nas quatro temporadas. | Publicação estimada e cadastro retrospectivo. Duas avaliações de teste em 2026. Reavaliar suporte na 06.4 e 11. |
| R04 | H1, H2, H4, H6 e H8 mantidas. H5 recalculada. | Quatro anos expostos na exploração. Vereditos exploratórios na 06.2. |
| R05 | 4.675 cortes civis, 1.328 com alteração somente de taxa. Preferência inicial C. | Comparar os três desenhos na 09.7. |
| R06 | Lista de entradas conferida. Cobertura incompleta em 98% dos cortes de 2023 e zero em 2024. | Controlar efeitos indiretos na validação. |
| R07 | Dez atuações mantidas. 3.513 de 8.054 cortes sem seguimento completo. | Investigar seleção por posição na 06.1. |
| R08 | 21 entradas básicas e 29 avançadas. Harmonização acrescentou 0,345 ponto em média no suporte comum. | Comparar versões na 09.7. |
| R09 | Investigação concluída na 06.3.1 e 06.4, aguardando validação da 06. Persistência em 90,9% de 375 pares sem empate aos dez jogos. Apenas 147/306 avaliações elegíveis em duas datas. Ver 06.4.6. | Usar somente treino para escolhas. |
| R10 | Aberto. Recalcular pesos e calibração por divisão temporal na 07–10. | Medir perdas e erro fora da amostra. |
| R11 | Aberto. Medir erro em euros, decisão e ROI na 11–13. | Ganho realizado exige operação observada. |
