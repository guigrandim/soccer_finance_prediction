# Etapa 04 — Plano de inteligência de negócio

**Status:** plano aprovado com o 04.3 descritivo nas quatro temporadas.  
**Notebook:** `notebooks/soccer_finance.ipynb`.  
**Artefato:** `mapa_mental_etapa_04.png`, na raiz do projeto.  
**Especificação:** [etapa-04-spec.md](etapa-04-spec.md).

## 04.1 — Mapa das alavancas da valorização

1. Confirmar pelo MCP a sessão e o kernel do projeto. Usar as temporadas de 2023–2026 para o contexto descritivo e preservar os cortes congelados para as etapas de modelagem.
2. Inserir a célula Markdown da etapa e do bloco 04.1. Explicar a distinção entre variação por rodada, preço em cartoletas e referência em euros.
3. Inserir uma célula de diagnóstico com as contagens por sinal da variação, participação e posição, indicando a amostra, a unidade em cartoletas e o tratamento das linhas de 2023. Reaproveitar o diagnóstico de scouts acumulados do 03.7 e verificar cobertura do mínimo para valorizar antes de formular hipóteses.
4. Inserir a célula da figura. Usar Matplotlib com ramos curvos de cores distintas e rótulos em português. Exibir a figura e exportá-la como `mapa_mental_etapa_04.png` na raiz. Conferir existência, legibilidade, ausência de rótulos cortados e coerência com o diagnóstico.
5. Apresentar as saídas e aguardar validação explícita do 04.1.

## 04.2 — Hipóteses iniciais

1. Registrar as hipóteses candidatas em uma tabela no notebook com pergunta, resposta analisada, direção esperada, grupo comparável, medida, disponibilidade do campo e prioridade.
2. Registrar comparações candidatas e possíveis evidências que contrariariam cada hipótese. A seleção final das cinco hipóteses ocorre após o 04.3.
3. Executar a célula pelo MCP, conferir a saída e solicitar a validação do 04.2.

## 04.3 — Análise descritiva das alavancas

1. Explorar as quatro temporadas em conjunto e por ano. Aplicar as regras de qualidade da Etapa 03, incluindo as 703 exclusões e a proteção das diferenças de scouts na rodada seguinte.
2. Comparar a variação por faixa de pontuação e preço anterior, distância da média anterior, participação, composição dos scouts por posição e mínimo para valorizar quando disponível. Mostrar registros, atletas distintos, proporções de alta, estabilidade e queda e variação mediana em cartoletas. Anotar grupos com pouca cobertura e padrões que mudam por temporada.
3. Registrar os achados descritivos e refinar cinco hipóteses para o 06.2 com pergunta, medida, grupos comparáveis e critério de interpretação. Quando o 06.2 reutilizar observações do 04.3, classificar o resultado como exploratório.
4. Preservar os cortes de treino, validação e teste. Usar o recorte completo como contexto de negócio e fundamentar as escolhas de features, janelas e modelos nos recortes de treino e validação.
5. Executar as células pelo MCP, apresentar as saídas e solicitar a validação do 04.3 e da Etapa 04.
