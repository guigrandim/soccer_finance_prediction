# Metodologia inicial

## O que será estimado

| Medida | Unidade de análise | Referência proposta |
| --- | --- | --- |
| Salário bruto anualizado | Jogador, clube e data de corte | Remuneração esperada para jogadores com desempenho e contexto comparáveis |
| Valor de mercado publicado | Jogador e data da avaliação | Avaliação esperada para o perfil e o desempenho observados até aquela data |
| Taxa de transferência divulgada | Jogador e transferência | Taxa esperada para operações comparáveis, se houver cobertura suficiente para estimá-la |
| Folha salarial e valor de mercado do elenco | Clube e temporada, com uma data de corte comum | Soma das estimativas individuais de cada medida para o mesmo conjunto de jogadores |

O valor de mercado do elenco representa os jogadores sob análise. A avaliação financeira do clube como empresa exigiria outros dados, como receitas, ativos e dívida.

## Preparação dos dados

- Registrar fonte, data de referência, moeda, unidade e cobertura por liga e temporada. Identificar valores estimados e valores divulgados.
- Vincular jogadores e clubes por identificadores consistentes. Registrar mudanças de clube, empréstimos e o elenco válido na data de corte.
- Padronizar os salários em uma mesma base anual e explicitar quais parcelas foram incluídas. Registrar a data e a taxa usadas na conversão de moeda. Manter valores ausentes como ausentes.
- Usar apenas dados disponíveis na data em que a estimativa teria sido produzida. Para uma análise de contratação, usar o histórico anterior à operação como referência e avaliar o desempenho posterior em uma análise própria.

## Validação e interpretação

1. Treinar com temporadas anteriores, ajustar os modelos em um período posterior e reservar a temporada mais recente como teste. Usar a mediana histórica por posição e liga como referência simples, com um agrupamento mais amplo quando houver poucas observações.
2. Medir o erro absoluto médio (MAE) em moeda comum e reportar o erro e a cobertura por liga e posição. Avaliar também a cobertura das faixas de previsão em dados fora do treino.
3. Calcular a diferença como valor observado menos valor previsto. Valores abaixo ou acima da faixa esperada indicam possíveis casos de subprecificação ou superprecificação em relação à referência adotada. Duração contratual, poder de negociação, lesões e potencial de revenda podem explicar parte dessas diferenças.
4. Na comparação por clube, somar valores observados e estimados dos mesmos jogadores e informar a proporção do elenco coberta. A diferença no total do clube pode ocultar diferenças de sinais opostos entre jogadores.
