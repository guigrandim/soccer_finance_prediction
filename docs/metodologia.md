# Metodologia de precificação por desempenho

**O que um atleta precisa entregar para justificar seu custo quando analisamos seu desempenho técnico?**

O alvo financeiro é a avaliação pública de mercado em euros na data de referência. Salários, taxas de transferência, custo total e folha do elenco exigem fontes e análises próprias.

## Dados e unidades de análise

| Base | Unidade e regra |
| --- | --- |
| Cartola FC · `data/raw/cartola/dataset_cartola_raw.csv` | Perfil por jogador, temporada e corte. Acumular todas as atuações confirmadas até o corte, com mínimo de dez. O alvo é a mediana dos preços publicados nessas atuações. |
| Transfermarkt · `data/raw/transfermarkt/player_valuations.csv.gz` | Uma avaliação BRA1 por atleta e data, em euros. Vincular ao último perfil elegível disponível antes da publicação, na mesma temporada. |

Aplicar as [regras do Cartola](regras-cartola.md). Distinguir ausência, zero e ação inaplicável. Usar a taxa de participação sobre flags conhecidas junto da cobertura dessas flags. Manter o desenho de rodadas consecutivas como comparador. Preservar os perfis esportivos sem vínculo financeiro no treino esportivo.

Conferir identidade, clube na data pertinente e eventuais transferências. A Etapa 03.11 aproxima a disponibilidade pelo dia seguinte ao último jogo da rodada. Conferir cada contribuição do perfil, inclusive em rodadas remarcadas. Se algum dado ainda não estava disponível, reconstruir o histórico elegível ou registrar a exclusão. A ordem numérica das rodadas sozinha não garante o corte.

## Risco de circularidade financeira

Usar a avaliação do atleta para definir sua própria taxa e depois multiplicá-la pelas mesmas cartoletas reproduz exatamente o valor publicado. Esse erro zero decorre da fórmula. Também há otimismo quando se mede a qualidade do fator geral nas mesmas avaliações usadas para ajustá-lo.

| Momento | Controle |
| --- | --- |
| Exploração · 06.4 | Usar apenas 2023–2024. A razão individual EUR/C$ serve para diagnóstico. Proibir a entrada da avaliação comparada, da pedida ou de razões derivadas do alvo nos modelos. |
| Preparação · 07.6 | Registrar identificador, data do alvo, última disponibilidade dos insumos e partição. Evitar que uma publicação seja repetida por rodada ou atravesse partições. |
| Ajuste · 09.8–10 | Para cada bloco temporal de treino, ajustar o modelo esportivo e todo o pré-processamento apenas no passado e prever o bloco seguinte. Ajustar a calibração com essas previsões e os respectivos alvos financeiros. Excluir e quantificar o bloco inicial sem histórico de treino. |
| Validação · 2025 | Escolher modelos, fatores, faixas e regra de decisão com previsões de modelos treinados até 2024. Comparar nas mesmas datas e atletas. Informar também a cobertura total de cada método. |
| Teste · 2026 | Congelar escolhas, retreinar até 2025 regenerando as previsões intermediárias em ordem temporal e avaliar uma vez no período disponível até 26/05. Registrar erros sem reajustar pelo teste. |

Relatar atletas distintos, repetição de perfis e desempenho em atletas já vistos e novos quando houver cobertura. Os resultados esportivos de 04.3 usaram as quatro temporadas como contexto descritivo. Manter essa exposição documentada e preservar os alvos financeiros de teste para a avaliação final.

Mesmo fora da amostra, reproduzir o Transfermarkt mede concordância com essa fonte. Uma diferença para a referência pode refletir idade, contrato, lesão ou potencial de revenda. Para demonstrar economia ou retorno realizado, precisamos de decisões e operações observadas e de um comparador.

## Métodos candidatos para 09.8

Em 06.4, calcular a razão entre euros e cartoletas observadas positivas. Em 09.8, usar cartoletas previstas fora da amostra para os métodos de calibração. Registrar previsões não positivas e perdas de cobertura. Ajustar fatores, limites e alternativas para grupos com poucos dados apenas no treino de cada bloco.

| ID | Método |
| --- | --- |
| FC01 | Mediana histórica em euros por posição |
| FC02 | Média das razões individuais EUR/C$ |
| FC03 | Mediana das razões individuais |
| FC04 | Soma dos euros dividida pela soma das cartoletas |
| FC05 | Mediana das razões por posição |
| FC06 | Fator por faixa de cartoletas previstas |
| FC07 | Regressão linear sem intercepto |
| FC08 | Regressão linear com intercepto |
| FC09 | Regressão log-log com retorno à escala em euros |
| FC10 | Regressão robusta a extremos |
| FC11 | Calibração com cartoletas previstas e contexto disponível na aplicação |
| FC12 | Regressão direta em euros com scouts e contexto |

Comparar apenas métodos viáveis e justificar exclusões. Para testar média ou último preço em lugar da mediana acumulada, gerar previsões esportivas específicas para cada alvo nos mesmos cortes. Uma taxa única permanece uma hipótese até demonstrar erro aceitável e estabilidade por segmento.

## Avaliação e uso

- **09.7 e 11.1** — MAPE sobre alvos positivos e MAE em C$ frente à mediana histórica por posição.
- **09.8 e 11.2** — Priorizar MAE em euros. Complementar com mediana do erro absoluto, RMSE, MAPE, viés (previsto menos observado), cobertura de casos e cobertura das faixas por posição e preço. Comparar o diagnóstico com C$ observadas e calibração própria ao fluxo completo com C$ previstas. Os erros não são aditivos.
- **11.3–12** — Escolher a meta de MAPE na validação e confirmar no teste. Comparar recomendações sob a mesma regra. Calcular o diferencial como valor publicado ou pedida menos referência, dividido pelo valor comparado positivo para o percentual. Identificar qual valor foi usado. Estimar ROI a partir de ganhos incrementais e custos, sem contabilizar o diferencial como ganho automático.
- **13** — Apresentar referência e faixa em EUR. Para outras moedas, multiplicar os valores pela cotação em unidades da moeda por euro, com fonte e data registradas. Usar a mesma convenção para custos e benefícios em USD. O ROI percentual permanece igual sob uma conversão comum.
