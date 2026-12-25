# Etapa 01 — Plano de execução

**Status:** Etapa 01 executada e validada pelo usuário.  
**Objetivo:** comparar a referência de preço derivada da produção do atleta com seu valor de mercado publicado e testar a sensibilidade ao MAPE.  
**Ambiente:** notebook indicado pelo usuário, Python do projeto e MCP `soccer-jupyter`.  
**Especificação:** [etapa-01-spec.md](etapa-01-spec.md).

## Antes da primeira célula

- [x] Obter aprovação da especificação e do plano.
- [x] Confirmar o caminho do notebook. O usuário aprovou `notebooks/soccer_finance.ipynb`.
- [x] Conferir os notebooks existentes, criar o notebook indicado via MCP e confirmar o kernel do `.venv` e a disponibilidade das três fontes locais.

Após cada subetapa, apresentar as células editadas, a saída e as verificações. Registrar decisões neste plano e aguardar validação explícita. A análise e os cálculos permanecem nas células do notebook.

## 01.1 — Decisão, fontes e alvo

- [x] Inserir uma célula Markdown com o caso de contratação, a definição de alternativa viável, o comparador, o horizonte e a pergunta a responder.
- [x] Inserir o quadro de fontes e achados exploratórios já disponíveis, com cobertura conhecida e limitações da informação sobre custos.
- [x] Registrar a janela, a elegibilidade, o alvo em cartoletas, as entradas do frontend e a mediana de treino como referência. Explicar como serão comparadas as duas abordagens em euros.
- [x] Conferir que as entradas propostas usam apenas dados disponíveis na data de corte e que o diagnóstico de preços consecutivos está identificado como tal. As três células Markdown foram verificadas no notebook salvo.
- [x] Obter validação explícita de 01.1 antes de iniciar 01.2. O usuário confirmou a validação.

## 01.2 — Valor da produção e comparação com o mercado

- [x] Aprovar a revisão da especificação e do plano antes de editar as células.
- [x] Substituir as três células do bloco 01.2 via MCP, com explicação, entradas ilustrativas e cálculo.
- [x] Executar e conferir o exemplo. A referência de EUR 1,2 milhão e o preço-base de EUR 1 milhão resultaram em diferencial de EUR 200 mil e retorno de 20%. A faixa de retorno foi de −10% a +40%, com pedida dentro da faixa de valor.
- [x] Conferir preço zero ou ausente, diferença negativa, limites inclusivos, classificação fora da faixa e igualdade do percentual em EUR e USD.
- [x] Aprovar a revisão que adota a avaliação pública como comparador.
- [x] Atualizar as células via MCP para mostrar scouts ilustrativos, cartoletas estimadas, referência em euros e avaliação pública com data. Registrar o diferencial em moeda e percentual e classificar o valor publicado em relação à faixa estimada.
- [x] Executar e conferir o exemplo de EUR 1,2 milhão de referência central e EUR 1 milhão de valor publicado, com diferencial de EUR 200 mil e 20%. Conferir avaliação ausente, não positiva, futura ou defasada, limites inclusivos e consistência em EUR e USD.
- [x] Obter validação de 01.2. O usuário autorizou avançar para 01.3.

Registro da revisão. O exemplo usa um lateral fictício, uma conversão didática e uma premissa de defasagem máxima de 90 dias a validar. O import de data será centralizado na seção 0.0 na Etapa 02.

## 01.3 — Sensibilidade ao MAPE e conclusão

- [x] Inserir e executar via MCP um exemplo com dois atletas fictícios e mercados fixos. Calcular o MAPE com e sem erro e aplicar a conversão didática comum.
- [x] Verificar a estimativa, o diferencial e a classificação. Com MAPE de 10%, o cenário com erro em A mudou uma classificação e o cenário com erro em B manteve as duas. Conferir os dois diferenciais em euros e validar o notebook salvo.
- [x] Registrar a meta técnica provisória de superar a mediana por posição e as verificações futuras de erro em euros, cobertura e estabilidade. Identificar a premissa ilustrativa.
- [x] Obter validação de 01.3 e da Etapa 01.
