# Cartola — Scouts, posições e pontuação

Referência para interpretar os dados do Cartola do Brasileirão Série A de 2023 a 2026 neste projeto. Os pesos abaixo foram conferidos pela razão entre `<scout>_pontos` e `<scout>` nas linhas do CSV com contador positivo e pontos registrados. As diferenças de elegibilidade devem considerar a edição do jogo e a posição cadastrada no Cartola.

## Posições e aplicabilidade

| ID | Posição | Regras relevantes |
| ---: | --- | --- |
| 1 | Goleiro | Pode marcar gol e dar assistência. É elegível para `SG`, `DE` e `GS`. Impedimento (`I`) não é pontuado para goleiros. |
| 2 | Lateral | É elegível para `SG` e para scouts de jogador de linha. |
| 3 | Zagueiro | É elegível para `SG` e para scouts de jogador de linha. |
| 4 | Meia | Scouts de jogador de linha. `SG` é inaplicável. |
| 5 | Atacante | Scouts de jogador de linha. `SG` é inaplicável. |
| 6 | Técnico | Pontuação do time dividida por 11, mais um ponto por vitória (`V`) desde 2023. Scouts individuais, como gol, são inaplicáveis. |

- **SG — Jogo sem sofrer gols.** Vale **5 pontos** para goleiros, laterais e zagueiros que participaram de uma partida em que a equipe não sofreu gols. O jogador que fica no banco o jogo todo não recebe SG. O bônus depende da partida inteira, inclusive se o gol sair depois que o jogador for substituído. O CSV apresenta SG positivo apenas nas posições 1, 2 e 3 nas quatro temporadas. [FAQ oficial do Cartola](https://ge.globo.com/cartola/tutoriais/noticia/2023/04/12/cartola-2023-confira-as-perguntas-e-respostas-mais-frequentes-sobre-o-game.ghtml) · [Comparação oficial entre regras de competições](https://ge.globo.com/cartola/cartola-express/noticia/2023/08/10/cartola-express-entenda-as-diferencas-entre-os-scouts-do-brasileirao-e-das-demais-competicoes.ghtml)
- **DE e DP.** A defesa comum é atribuída ao goleiro. O Cartola descreve uma exceção para defesa de pênalti quando um jogador de linha assume a função de goleiro. No CSV, DE e DP positivos aparecem apenas na posição 1. [Mudanças de defesa e desarme em 2025](https://ge.globo.com/cartola/noticia/2025/03/12/cartola-2025-defesa-e-desarme-tem-acrescimo-de-pontuacao-para-a-temporada-confira.ghtml)
- **GS.** O desconto publicado é −1 por gol sofrido. As 64 linhas com contador positivo em jogadores de linha são o acúmulo de dois casos confirmados de goleiro improvisado. Danilo Avelar assumiu a meta do América-MG e sofreu gol na rodada 4 de 2023. Luiz Fernando fez o mesmo pelo Atlético-GO na rodada 10 de 2024. A auditoria preserva o contador e a posição cadastrada. A marcação de atuação improvisada vale apenas nas rodadas dos eventos. [Danilo Avelar no gol](https://ge.globo.com/espiao-estatistico/noticia/2023/12/09/america-mg-quebra-recorde-de-gols-sofridos-no-brasileiro-por-pontos-corridos-com-20-times.ghtml) · [Partida do Atlético-GO na CBF](https://www.cbf.com.br/futebol-brasileiro/jogos/campeonato-brasileiro/serie-a/2024/190389/atletico-goianiense-saf-x-criciuma/826555) · [Relato da atuação de Luiz Fernando no gol](https://esportegoiano.com.br/gol-ultimo-lance-expulsao-goleiro-atletico-go-perde-criciuma-virada/)
- **Técnico.** O bônus de vitória compõe a pontuação do técnico com a pontuação coletiva. Usar o peso de V para ler seu scout e manter o técnico fora dos perfis de jogador. [Pontuação dos técnicos no Cartola](https://ge.globo.com/cartola/noticia/2024/05/24/cartola-voce-escolhe-o-tecnico-com-as-cartoletas-que-sobram-repense-a-sua-estrategia.ghtml)

## Pontos por ocorrência

| Scout | Ação | 2023–2024 | 2025–2026 |
| --- | --- | ---: | ---: |
| G | Gol | +8 | +8 |
| A | Assistência | +5 | +5 |
| FT | Finalização na trave | +3 | +3 |
| FD | Finalização defendida | +1,2 | +1,2 |
| FF | Finalização para fora | +0,8 | +0,8 |
| FS | Falta sofrida | +0,5 | +0,5 |
| PS | Pênalti sofrido | +1 | +1 |
| PP | Pênalti perdido, componente isolado | −4 | −4 |
| I | Impedimento | −0,1 | −0,1 |
| SG | Jogo sem sofrer gols | +5 | +5 |
| DP | Defesa de pênalti | +7 | +7 |
| DE | Defesa de goleiro | +1 | +1,3 |
| DS | Desarme | +1,2 | +1,5 |
| GC | Gol contra | −3 | −3 |
| CV | Cartão vermelho | −3 | −3 |
| CA | Cartão amarelo | −1 | −1 |
| GS | Gol sofrido | −1 | −1 |
| FC | Falta cometida | −0,3 | −0,3 |
| PC | Pênalti cometido | −1 | −1 |
| V | Vitória para o técnico | +1 | +1 |
| PI | Passe incompleto | Sem pontuação | Sem pontuação |

Em um pênalti perdido, o placar do lance pode combinar PP com FF, FD ou FT. O total usual da combinação é −3,2, −2,8 ou −1, respectivamente. Em 2025, DE e DS tiveram seus pesos elevados. O Cartola informou que a edição 2026 manteve os critérios e pesos da edição 2025. PI saiu da pontuação em 2023. As contagens residuais de PI em 2023 e 2024 têm zero ponto no CSV. [Detalhe do pênalti perdido](https://ge.globo.com/cartola/tutoriais/noticia/2022/03/09/cartola-2022-penalti-perdido-vai-gerar-prejuizo-menor-na-pontuacao-dos-cartoleiros.ghtml) · [Tabela oficial de pontuação de 2025](https://ge.globo.com/cartola/noticia/2025/03/17/quanto-vale-a-pontuacao-de-cada-scout-no-cartola.ghtml) · [Regras de 2026](https://ge.globo.com/cartola/noticia/2026/01/28/cartola-2026-tudo-o-que-voce-precisa-saber-sobre-a-rodada-1.ghtml) · [Mudanças de 2023](https://ge.globo.com/gato-mestre/estatisticas/noticia/2023/04/04/quem-ganhara-mais-pontos-com-o-fim-do-passe-incompleto-no-cartola-2023-gato-mestre-responde.ghtml)

## Uso no notebook e no modelo

- Distinguir **ação inaplicável**, **zero observado**, **scout desconhecido** e **sem exposição** (o jogador não participou). Uma média por ação usa as partidas em que o jogador participou, a ação era aplicável e o scout é conhecido. Por exemplo, a cobertura de SG deve usar goleiros, laterais e zagueiros elegíveis no denominador.
- Os contadores brutos podem ser acumulados e carregados entre rodadas. Para calcular ações da partida, comparar registros consecutivos do mesmo atleta, temporada e clube conforme o 05.1. Dois contadores válidos e iguais sustentam zero na rodada. Preservar ausências salvo nas condições documentadas abaixo. Usar a reconciliação com a pontuação publicada para conferir o par.
- Comparações de pontos entre temporadas devem considerar os pesos de DE e DS. Contagens de ações e pontos derivados têm informação redundante. Avaliar essa redundância no treino e preservar os pesos originais para a reconciliação de cada ano.
- A pontuação individual publicada, a variação de preço em cartoletas e o valor de mercado em euros são medidas distintas. Capitão e banco de reservas influenciam o placar da equipe virtual e ficam fora da reconstrução de scouts do atleta. Mudanças no preço são estudadas com a variação publicada por rodada. [Como jogar Cartola](https://ge.globo.com/cartola/tutoriais/noticia/2025/03/13/como-jogar-cartola-saiba-criar-a-sua-conta-e-escalar-seu-time.ghtml)

## Preço e valorização no fantasy

- O preço é expresso em cartoletas. A variação publicada indica a diferença registrada para a rodada. O tutorial do Cartola relaciona boas pontuações à valorização provável. As parciais de preço podem mudar conforme os jogos da rodada avançam e outros atletas pontuam. A documentação consultada descreve o comportamento, com fórmula exata de preço pendente de confirmação. [Tutorial](https://ge.globo.com/cartola/tutoriais/noticia/2024/04/02/como-jogar-cartola-aprenda-a-criar-a-sua-conta-e-escalar-o-seu-time.ghtml) · [Valorização nas parciais](https://ge.globo.com/cartola/pro/noticia/2023/08/16/cartola-mostra-resumo-de-ligas-depois-das-rodadas-veja-outras-novidades-para-o-returno.ghtml)
- No 04.3, atletas com pontuações semelhantes tiveram frequências de alta diferentes por faixa de preço anterior. O padrão é uma associação observada no Cartola e é avaliado na H2. Preço e variação da própria rodada são informações a conferir quanto à data de corte antes de qualquer uso na modelagem.

## Reconstrução por partida · 03.13.1

Na cópia auditada, exigir o mesmo atleta, temporada e clube, rodadas consecutivas alinhadas, participação confirmada, avanço de exatamente uma partida, contadores sem regressão e pontuação reconciliada pelos pesos da temporada e pelos pontos publicados. Bloquear diferenças de várias partidas mesmo quando a soma coincidir.

Para ação aplicável, contadores iguais observados geram zero observado. Se nem o contador nem seus pontos apareceram até a rodada, registrar zero inferido. Aceitar a primeira contagem positiva com peso conferido. Preservar desconhecidos e ações inaplicáveis separadamente. A inferência é uma hipótese baseada no CSV. Consultar partida_*, origem_*, motivo_par e avanco_jogos para auditoria.
