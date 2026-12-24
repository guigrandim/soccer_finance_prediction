# ⚽ Soccer Finance

Projeto de ciência de dados para estimar salários e valores de mercado de jogadores e avaliar, por equipe, como os gastos com o elenco se comparam ao desempenho em campo.

## 🚨 Problema de negócio

Um clube paga salários para manter seus jogadores e, em algumas contratações, paga uma taxa de transferência. Uma avaliação de mercado estima quanto um jogador vale em determinada data. Cada um desses valores ajuda a responder uma pergunta diferente sobre o custo de montar um elenco.

**Pergunta central:** em relação a jogadores comparáveis, quais atletas custam mais ou menos do que seu desempenho em campo sugere? Como essas diferenças se acumulam por clube?

**Minha tarefa:** construir referências de remuneração e valor de mercado que ajudem a identificar casos de possível subprecificação ou superprecificação.

## 🗺️ Planejamento da solução

1. Reunir dados de desempenho, contratos, valores de mercado e transferências. Registrar fonte, data e cobertura de cada medida.
2. Estimar salários e valores de mercado com modelos separados. Usar posição, minutos, liga e temporada para comparar jogadores em contextos semelhantes. Comparar os modelos com uma referência simples obtida de temporadas anteriores.
3. Validar as estimativas em temporadas futuras em relação ao treino. Investigar os casos em que o valor observado fica acima ou abaixo da faixa esperada.
4. Agregar os resultados por equipe e temporada para comparar a folha salarial e o valor de mercado do elenco com as respectivas referências. A análise de taxas efetivamente pagas depende da cobertura dos dados de transferências.

O [plano metodológico](docs/metodologia.md) detalha os alvos, a validação temporal e a interpretação das diferenças.

## 🛠️ Desenvolvimento

### Estrutura do projeto

Gerada com [Cookiecutter Data Science v2.3.0](https://github.com/drivendataorg/cookiecutter-data-science/tree/v2.3.0).

```text
soccer_finance/
├── data/
│   ├── external/      # Dados auxiliares de terceiros
│   ├── raw/           # Dados originais, preservados como recebidos
│   ├── interim/       # Dados tratados e tabelas intermediárias
│   └── processed/     # Bases consolidadas para análise e modelagem
├── docs/              # Metodologia do projeto
├── models/            # Artefatos locais de treinamento
├── notebooks/         # Exploração dos dados e experimentos
├── references/        # Inventário de fontes e dicionários de dados
├── reports/
│   └── figures/       # Gráficos e resultados para apresentação
├── soccer_finance/    # Pacote Python para código reutilizável
└── pyproject.toml     # Dependências e configuração do projeto
```

### Como executar localmente

Na raiz do repositório, com Python 3.13 e PowerShell:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e .
.\.venv\Scripts\python.exe -m jupyterlab
```

## 📊 Resultados

A estrutura do projeto, o ambiente Python e a metodologia inicial estão preparados. O conjunto de dados, o treinamento e os resultados empíricos ainda estão pendentes.

## ✅ Conclusões

A primeira etapa da investigação é confirmar quais fontes oferecem histórico de desempenho, remuneração e valores de mercado com datas e cobertura comparáveis. Onde houver salários estimados ou taxas de transferência não divulgadas, a análise vai explicitar a qualidade da fonte e a cobertura.

## 👨‍💻 Autor

Guilherme Grandim
