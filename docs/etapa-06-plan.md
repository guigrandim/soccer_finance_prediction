# Etapa 06 — Plano de análise exploratória

**Status:** aguardando aprovação do plano e da especificação.
**Notebook:** `notebooks/soccer_finance.ipynb`.
**Especificação:** [etapa-06-spec.md](etapa-06-spec.md).

## 06.1 — Análise univariada

1. Conectar ao notebook pelo MCP. Recuperar os perfis acumulados e o catálogo de features do 05.3. Conferir a amostra de 2023–2024 sem combinar validação e teste.
2. Gerar tabelas de cobertura, distribuição, variabilidade e extremos. Usar a população aplicável para cada scout. Exibir distribuições e boxplots do preço mediano e de uma seleção de explicativas de desempenho e participação.
3. Apresentar síntese, verificar as saídas e solicitar validação do 06.1.

## 06.2 — Avaliação das cinco hipóteses

1. Preparar, somente no treino, a variação por rodada e as comparações definidas na especificação. Usar preço e média da rodada anterior quando houver registros comparáveis. Manter participação desconhecida como categoria no recorte de H4.
2. Comparar H1, H2, H4, H6 e H8 com medidas de taxa, mediana, número de atletas e cobertura por ano. Identificar comparações reutilizadas do 04.3 como exploratórias e aplicar o critério de cobertura para comparações por faixa.
3. Consolidar os cinco vereditos, com justificativas e relevância para o clube. Apresentar as saídas e solicitar validação do 06.2.

## 06.3 — Análise multivariada

1. Montar o mapa de Spearman e informar o suporte das associações. Calcular V de Cramér onde houver pares categóricos elegíveis e usar resumos para relações mistas. Registrar quando a cobertura limita a leitura.
2. Examinar a associação entre perfis sucessivos do mesmo atleta e discutir o efeito da sobreposição no split e na interpretação das métricas. Registrar os pontos que a Etapa 07 deve tratar.
3. Conferir a execução pelo MCP e solicitar a validação do 06.3 e da Etapa 06.
