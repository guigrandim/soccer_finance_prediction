# ⚽ Soccer Finance

**O que um atleta precisa entregar para justificar seu custo quando analisamos seu desempenho técnico?**

O projeto usa o desempenho no Brasileirão para estimar uma referência individual de mercado. A rota principal estima cartoletas (C$) pelos scouts e calibra essas previsões em euros com avaliações históricas do Transfermarkt. Uma regressão direta em euros e a mediana por posição servem de comparação.

A aplicação prevista mostrará uma faixa em euros, a diferença para a pedida e a classificação abaixo, dentro ou acima da faixa. Salários, taxas de transferência e análises agregadas por clube ficam para estudos futuros.

## Planejamento pelo CRISP-DM

| Etapas | Entrega |
| --- | --- |
| 01–05 | Definição do problema, funções, qualidade, hipóteses e perfis esportivos |
| 06.1–06.3 | Distribuições, cinco hipóteses esportivas e associações entre variáveis |
| 06.4 | Investigação da equivalência entre cartoletas observadas e euros |
| 07–08 | Preparação das bases, cortes temporais e seleção de variáveis |
| 09–10 | Comparação esportiva, calibração financeira, regressão direta e ajustes |
| 11–12 | Avaliação final, impacto nas recomendações e retorno financeiro |
| 13 | Aplicação, API e conversão de euros para outras moedas |

Consulte a [metodologia](docs/metodologia.md), o [fluxo das 13 etapas](AGENTS.md) e o [notebook](notebooks/soccer_finance.ipynb).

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

### Dados do piloto do Brasileirão

O piloto usa `data/raw/cartola/dataset_cartola_raw.csv` (2023–2026) e `data/raw/transfermarkt/player_valuations.csv.gz` (avaliações BRA1). A cobertura financeira de 2026 vai até 26/05. Consulte as [regras do Cartola](docs/regras-cartola.md). O SofaScore é uma fonte complementar para expansão.

Os scouts do Cartola definem as métricas do piloto. Para expandir a outras ligas, registre os dados por jogador e partida e confira a definição de cada scout antes de aplicar os pesos do Cartola da temporada escolhida. Métricas sem equivalente confirmado ficam ausentes. Compare a pontuação calculada com a pontuação publicada nas rodadas do Brasileirão com cobertura nas duas fontes.

### Coleta opcional de scouts

O projeto adota o [ScraperFC](https://github.com/oseymour/ScraperFC) para consultar os scouts do SofaScore em ligas e temporadas com cobertura. Instale a dependência opcional de coleta com:

```powershell
.\.venv\Scripts\python.exe -m pip install -e ".[scout]"
```

Em uma coleta autorizada, use `scrape_player_match_stats` para obter os scouts por jogador e partida. A granularidade de partida permite agregar por rodada e aplicar os pesos do Cartola aos scouts com definição equivalente. Para conferência, use `scrape_player_league_stats` com `accumulation="total"` para obter os totais por jogador na liga e temporada. Consulte a [lista de competições do ScraperFC](https://github.com/oseymour/ScraperFC/blob/v4.5.0/src/ScraperFC/comps.yaml) e a [documentação do módulo SofaScore](https://scraperfc.readthedocs.io/en/stable/sofascore.html).

Salve os arquivos originais em `data/raw/sofascore/` e registre liga, temporada, data da coleta e IDs da partida, do jogador e do clube.

Na versão 4.5.0, o Brasileirão fica fora do catálogo de coleta por liga do módulo SofaScore. O método por partida aceita um ID ou URL do SofaScore e pode ser avaliado para complementar o piloto em uma coleta autorizada.

## 📊 Estado do projeto

As etapas 01–05 foram validadas. O treino tem 11.576 perfis acumulados com pelo menos dez participações. As 506 avaliações financeiras candidatas de treino exigiam apenas uma participação anterior. A [Etapa 06](docs/etapa-06-plan.md) recalculará a cobertura com a regra atual.

Ainda não há uma taxa validada de euros por cartoleta. Os [controles de circularidade financeira](docs/metodologia.md#risco-de-circularidade-financeira) separam as avaliações usadas no ajuste das usadas para medir o erro.

## 👨‍💻 Autor

Guilherme Grandim
