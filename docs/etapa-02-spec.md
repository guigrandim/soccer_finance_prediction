# Etapa 02 — Especificação de imports e funções auxiliares

**Status:** Etapa 02 executada e validada pelo usuário.

## Objetivo

Organizar o início de `notebooks/soccer_finance.ipynb` para que o notebook possa ser executado em ordem num kernel novo e continue fácil de auditar.

## Entregas

| Seção | Entrega |
| --- | --- |
| 0.0 — Imports | Uma célula para os imports efetivamente usados. Mover `from datetime import date` da célula de avaliação de mercado. |
| 0.1 — Helper Functions | Uma célula para a função que compara a avaliação pública com a faixa estimada. Mover para ela a regra já usada no bloco 01.2. |

A função `comparar_valor_mercado` recebe a referência central, os limites inferior e superior, o valor publicado, as datas de corte e publicação e a defasagem máxima. Retorna o diferencial em euros, o diferencial percentual e a classificação. A classificação fica pendente se o valor estiver ausente ou for não positivo, se a avaliação ainda não tiver sido publicada na data de corte ou se a defasagem ultrapassar o limite. Os limites da faixa são inclusivos.

Use uma função direta e uma docstring NumPy em português com a regra de negócio, os parâmetros e os retornos. Mantenha as premissas e as saídas nas células de análise. Adicione bibliotecas e funções de etapas futuras, incluindo o V de Cramér, à medida que forem usadas.

## Critérios de aceitação

- As seções 0.0 e 0.1 ficam antes da Etapa 01. A célula 0.0 contém o import e a célula 0.1 contém a função chamada pelo bloco 01.2.
- Em kernel novo, a execução em ordem reproduz as saídas validadas de 01.2 e 01.3. As verificações de valores ausentes, zero, avaliações futuras, defasagem e limites continuam passando.
- As edições e execuções são feitas via MCP, com validação do usuário ao fim de cada subetapa.
