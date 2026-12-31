# Especificação da revisão metodológica · Soccer Finance

**Proposta para aprovação conjunta com o [plano de execução](revisao-metodologica-plan.md).** Segunda iteração de entendimento e preparação dos dados no primeiro ciclo CRISP-DM. Nenhuma correção ou hipótese abaixo está validada por esta proposta.

## Decisão a sustentar

Quanto da referência de preço de um jogador pode ser explicado pela produção conhecida na data da decisão? Queremos verificar se o modelo seria reproduzível pelo scout sem conhecer a pedida, o preço do Cartola ou a avaliação financeira que será comparada.

A revisão tem dois marcos. Antes de 06.1, resolver os problemas de construção dos dados e documentar as limitações restantes. Nas etapas 06–12, medir se as escolhas melhoram a generalização e o resultado financeiro. Não se pode concluir que as métricas estão infladas antes de treinar e avaliar os modelos.

## Entradas e referência para comparação

- [Notebook](../notebooks/soccer_finance.ipynb), [regras do Cartola](regras-cartola.md), [metodologia](metodologia.md), [AGENTS.md](../AGENTS.md) e documentos das etapas 01–06.
- Fontes preservadas em `data/raw/cartola/dataset_cartola_raw.csv` e `data/raw/transfermarkt/` (avaliações, cadastro e transferências). Usar o calendário versionado de 03.9 e os vínculos de 03.10. A cópia `data/interim/dataset_cartola_auditado.csv` é derivada.
- Referência anterior à revisão: 114.990 registros brutos, 703 excluídos em 2023, 114.287 registros analíticos e 703 bloqueios de diferença na rodada seguinte. No treino, 16.600 pares aproveitados, 11.576 perfis acumulados e 24 candidatas. As 506 avaliações financeiras candidatas exigiam apenas uma participação anterior. Esses números servem para reconciliar mudanças.
- Regra principal mantida até nova decisão explícita: ao menos dez participações confirmadas na temporada, todas as atuações conhecidas até o corte, sem exigir sequência. Alvo Y1 igual à mediana dos preços publicados nas atuações. O desenho de dez rodadas consecutivas com pelo menos cinco participações permanece como comparador.

## Contrato temporal e prevenção de circularidade

1. Usar 2023–2024 para exploração e desenvolvimento, 2025 para validação e 2026 para teste final, respeitando a cobertura financeira até 26/05. Documentar a exposição descritiva esportiva das quatro temporadas em 04.3. As hipóteses resultantes são exploratórias. Não reutilizar 2026 para escolher regras, variáveis ou métodos.
2. Distinguir ordem dos registros, data do jogo e disponibilidade da informação. Um perfil esportivo usa apenas registros disponíveis até o corte. Para avaliação financeira, exigir disponibilidade estritamente anterior à publicação, inclusive dos dois registros de cada diferença, dos preços históricos e dos atributos de contexto. Identificar a aproximação de 03.11 (fim da rodada mais um dia) e quantificar suas limitações.
3. Manter uma linha por atleta e data de avaliação BRA1. Guardar fonte, data da evidência de identidade, data máxima dos insumos e motivo de exclusão. Um vínculo retrospectivo pode apoiar a auditoria. Avaliar separadamente os casos confirmáveis na data da decisão.
4. Impedir que a avaliação comparada determine o fator usado para estimá-la. Reservar EUR/C$ observado para exploração. Ajustar a calibração com previsões esportivas de blocos posteriores ao respectivo treino. Separar treino e avaliação da própria calibração. Excluir pedida, valor comparado e derivados das entradas. Comparar a rota via C$ com mediana em EUR por posição e regressão direta nas mesmas avaliações.
5. Ajustar imputações, escalas, agrupamentos, seleção, pesos e parâmetros somente no treino de cada bloco temporal. Impedir duplicação do mesmo alvo entre partições. Registrar sobreposição de histórico e atletas recorrentes. Avaliar separadamente novos jogadores. A repetição de um atleta em temporadas diferentes, por si só, não comprova vazamento.

## Correções na origem e alcance da revalidação

A revisão inclui corrigir os trechos originais de 01–05 e suas dependências, conforme a [matriz por subetapa](revisao-metodologica-plan.md#matriz-de-correções-nas-etapas-concluídas). Os novos blocos de auditoria fornecem evidência para essas alterações. Uma nota posterior não resolve uma célula que continue gerando uma base ou uma conclusão incompatível.

- **Divergência confirmada de sinal.** A função de 0.1 e os exemplos 01.2–01.3 calculam referência menos publicado. A metodologia recente descreve a ordem inversa. Proposta de preservar a convenção já validada no notebook, corrigindo a metodologia e rotulando o diferencial como referência menos valor comparado, dividido pelo valor comparado positivo para o percentual. Referência de € 120 e publicado de € 100 devem resultar em +€ 20 e +20%. Classificar o publicado pelos limites da faixa. Manter o viés estatístico identificado separadamente.
- **Divergência de alvo.** A abertura da Etapa 01 e o primeiro trecho de 05.2 descrevem a janela antiga. Identificá-la como comparador e tornar a regra acumulada a única definição principal em texto, código, metadados e documentação. Não comparar métricas de alvos distintos como se medissem a mesma tarefa.
- **Correções condicionais.** Recalcular dados e gráficos somente quando a evidência justificar a mudança. Para cada trecho, registrar corrigido, mantido com justificativa ou inconclusivo com restrição de uso. Toda saída dependente precisa ser atualizada ou explicitamente marcada como histórica e retirada do fluxo ativo.

## Problemas, entregas e critérios de aceitação

| ID e etapa | Evidência ou risco | Entrega exigida antes de seguir |
| --- | --- | --- |
| R01 · 01–02 | A introdução do notebook ainda descreve o comparador como perfil principal | Identificar a premissa histórica, documentar a regra atual e separar avaliação da produção já observada de previsão futura. Revisar exemplos e funções dependentes. |
| R02 · 03.13 | Em 16.600 pares, há 9.087 resultados desconhecidos de G e 9.836 de A. A primeira ocorrência pode se perder | Matriz por scout, ano e posição com transições, primeiras ocorrências, reinícios, zeros, inaplicáveis e desconhecidos. Só recuperar ação ou zero com evidência inequívoca disponível no corte. A soma de pontos isolada pode admitir várias combinações. |
| R03 · 03.14 | Rodadas remarcadas e vínculos apoiados por transferências posteriores | Auditar datas e origem do vínculo. Reconstruir perfis sem informação futura ou excluir com motivo. Zero insumos posteriores ou sem disponibilidade justificável na amostra principal. Quantificar casos dependentes de aproximação ou confirmação retrospectiva. |
| R04 · 04 | A seleção das hipóteses usou as quatro temporadas | Registrar exposição, rever comparações e sinalizar resultados afetados por correções. Preservar a análise original como histórico, sem novas escolhas orientadas pelo teste. |
| R05 · 05.1–05.4 | Sobreposição, perfis sem atuação nova e respostas diferentes no comparador | Contar chaves, repetições integrais e perfis sem produção nova por atleta e ano. Distinguir mudança de participação de mudança esportiva. Para comparar janelas, usar os mesmos cortes, jogadores e Y1. Mostrar também cobertura própria de cada desenho. |
| R06 · 05.4 | Preço, identidade, qualidade da coleta ou derivados podem revelar o alvo ou a temporada | Inventário por campo com origem, dependências, disponibilidade e papel. Zero campos proibidos nas entradas. Quantificar a associação entre cobertura e temporada. Manter cobertura como diagnóstico e avaliar sua inclusão em experimento separado. |
| R07 · 05.5 | Dez atuações podem representar poucos registros conhecidos de um scout e selecionar titulares | Comparar grupos de 1–4, 5–9, 10–14, 15–24 e 25+ atuações por posição. Medir cobertura, variação incremental e estabilidade frente a partidas posteriores no treino. Relatar perdas de seguimento. Nenhuma mudança automática do mínimo. |
| R08 · 05.6 | Pesos de DE e DS mudaram em 2025. Nem toda estatística pode ser informada no frontend | Entregar catálogo básico e avançado com unidades, janela, denominador, ausência e redundância. Separar scouts naturais, pontos oficiais e pontos harmonizados com pesos fixados antes da validação. Preservar a pontuação oficial. |
| R09 · 06 | O preço pode carregar expectativas anteriores. A amostra vinculada pode ser seletiva | Comparar perfis de produção semelhante, preço inicial, vínculo e histórico. Relatar distribuição, suporte e incerteza por atleta. Distinguir preço de abertura de primeiro preço confiável em 2023. |
| R10 · 07–10 | Dependência entre perfis, mudança de temporada e sobreajuste da conversão | Relatar cobertura e erros dos desenhos do plano nos mesmos casos de validação. Registrar perdas, inclusive o primeiro bloco sem histórico para gerar previsões fora da amostra. |
| R11 · 11–13 | Baixo MAPE pode coexistir com erro financeiro alto | Separar erro esportivo, diagnóstico com C$ observadas e erro completo em EUR. Comparar classificação, faixa e decisão. Exigir evidência de operação para atribuir ganho realizado. Reproduzir as entradas e transformações na aplicação. |

## Saídas e decisões

- No notebook, entregar por bloco uma tabela de impacto com regra anterior, regra candidata, casos afetados, denominador, percentual, atletas distintos e exemplo rastreável. Registrar a decisão e as limitações na spec e no plan da etapa. Para hipóteses, incluir gráfico, tabela, veredito e relevância para o clube.
- Preservar as fontes brutas. Manter a versão anterior dos resultados identificável e só atualizar a cópia analítica após validar a regra. Se faltarem evidências, preservar o desconhecido, restringir o uso e quantificar a perda. Se faltar suporte para um segmento, registrar resultado inconclusivo.
- **Liberação para 06.1** depende de R01–R08 revisados, reconciliação das contagens, rastreabilidade temporal, entradas reproduzíveis e validação explícita dos blocos. R09–R11 continuam abertos nas etapas designadas. Não exigir uma taxa estável ou ganho de desempenho para encerrar a auditoria.
- A aprovação desta proposta autoriza preparar os documentos de cada etapa para revisão. A execução segue os pontos de aprovação do [plano](revisao-metodologica-plan.md). Mudanças no alvo principal, na elegibilidade ou nos cortes exigem decisão registrada.
