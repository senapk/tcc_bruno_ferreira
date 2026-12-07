# Revisão estrutural e conceitual — TCC I

## Justificativa e delimitação

A pergunta anterior tratava da construção de uma aplicação para calcular probabilidades individuais de ingresso. As evidências documentadas consistem principalmente em regressão de notas de corte agregadas por curso/semestre, comparação de quatro modelos de ML com duas estratégias de referência e uma simulação numérica. Não há avaliação de desfechos individuais de aprovação nem de impacto da ferramenta nas decisões dos candidatos.

O novo eixo é investigar a previsão de notas de corte futuras do SISU para a UFC, comparando ML com estratégias estatísticas. A aplicação é produto derivado. A simulação probabilística permanece como funcionalidade complementar exploratória, sem alegação de calibração empírica. O resultado favorável à persistência é mantido como achado principal, sem justificar Random Forest por sua capacidade teórica.

Título adotado: **Predição de notas de corte do SISU utilizando técnicas de aprendizado de máquina para apoio à tomada de decisão de candidatos ao ensino superior**.

Pergunta adotada: **Em que medida técnicas de aprendizado de máquina podem prever notas de corte futuras do SISU, a partir de dados históricos, em comparação com estratégias estatísticas de referência?**

Esta revisão não executa novos experimentos e não modifica código, bases, fórmulas ou valores experimentais. O repositório não contém o notebook experimental nem o CSV consolidado. Assim, “realizado” significa documentado no texto anterior, não reproduzido ou auditado nesta etapa. As referências existentes foram reaproveitadas de forma delimitada; não foram acrescentadas entradas bibliográficas nem realizadas novas verificações de fontes.

## Objetivos anteriores e novos

### Objetivo geral anterior

O objetivo geral deste trabalho é desenvolver, utilizando técnicas de ML, uma aplicação capaz de auxiliar alunos a ingressar no ensino superior.

### Objetivo geral novo

Investigar a capacidade de técnicas de aprendizado de máquina na previsão de notas de corte do SISU para os cursos de graduação da Universidade Federal do Ceará, comparando seu desempenho com estratégias estatísticas de referência, visando subsidiar o desenvolvimento de uma ferramenta de apoio à tomada de decisão dos candidatos.

### Objetivos específicos anteriores

1. Realizar uma análise bibliográfica a fim de compreender e analisar o funcionamento do ingresso no ensino superior, considerando os fatores influentes e as teorias relacionadas à questão;
2. Identificar quais dados e informações relevantes para o modelo, conforme o levantamento realizado, estão disponíveis para acesso e coleta;
3. Selecionar, relacionar e coletar os dados e as informações disponíveis de maior relevância a fim de compor o(s) banco(s) de dados de amostra(s);
4. Preparar os conjuntos de dados para treinamento e teste do modelo;
5. Treinar, testar e validar o modelo.

### Objetivos específicos novos

1. Identificar os dados históricos disponíveis e os atributos potencialmente relevantes para a previsão das notas de corte do SISU.
2. Construir uma base de dados histórica adequada à modelagem preditiva das notas de corte dos cursos de graduação da UFC.
3. Investigar e implementar diferentes técnicas de aprendizado de máquina e estratégias estatísticas de referência para a previsão das notas de corte.
4. Avaliar comparativamente o desempenho preditivo das abordagens por meio de métricas de erro e estratégias de validação temporal.
5. Investigar mecanismos de representação da incerteza associada às previsões.
6. Desenvolver uma ferramenta de apoio à tomada de decisão dos candidatos, utilizando as previsões obtidas e suas respectivas estimativas de incerteza.

A conclusão anterior enumerava seis objetivos que não correspondiam aos cinco da introdução. A nova conclusão acompanha os seis objetivos reformulados; a lista anterior é preservada acima como histórico.

## Alterações por parte do documento

- **Dados pré-textuais:** substituição do título em `documento.tex`. Mantidos autoria, instituição, orientação e configuração de TCC de graduação. O documento é caracterizado como TCC I no texto, sem inventar uma opção de classe não existente.
- **Resumo:** reescrito com recorte UFC/2023.1–2025.1, amostra, protocolo, comparação e resultado favorável à persistência. Explicitadas a natureza preliminar e a ausência de validação individual. O abstract de outro tema, desativado no documento, foi substituído por uma versão equivalente ao novo resumo, sem ativar sua inclusão.
- **Introdução:** progressão de SISU e dificuldades informacionais para notas de corte, previsão histórica e avaliação comparativa. Reduzidas afirmações genéricas sobre benefícios da educação, escassez absoluta de ferramentas e eficácia presumida do ML. A tabela do levantamento exploratório foi preservada integralmente, com ressalva de que suas contagens não provam ausência de ferramentas. Problema e objetivos foram substituídos conforme a solicitação.
- **Fundamentação:** foco em SISU/notas de corte, regressão, temporalidade, atributos, referências, métricas e incerteza. Preservados os gráficos contextuais e seus rótulos. Removidas digressões sobre vocação e afirmações jurídicas não necessárias ao problema. As definições operacionais do experimento foram distinguidas de uma fundamentação bibliográfica ainda incompleta; não se inventou sustentação específica.
- **Trabalhos relacionados:** arquivo promovido a capítulo e movido para antes da metodologia. Preservados os seis trabalhos identificados (Mitchell, Romero e Ventura, Baker e Inventado, Silva e Coelho, Heikal e Khalil, Tavares et al.). Explicitadas as diferenças entre desempenho individual, classificação e regressão temporal de notas de corte. Delimitada a contribuição contextual de trabalhos sem comparação direta demonstrada com SISU.
- **Metodologia:** correspondência explícita entre os seis objetivos e etapas/evidências. Mantidos instrumentos, atributos, parâmetros, recorte, base, imputação descrita, referências e equação do escore Z. Separadas decisões relatadas, ambiguidades da implementação, limitações e atividades futuras. Removidas garantias de ausência de vazamento, de probabilidades corretas e justificativas temporais não demonstradas.
- **Resultados:** mantidas as três tabelas integralmente e todos os valores experimentais e parâmetros. A persistência é a melhor abordagem observada; Random Forest é apenas o melhor dos modelos de ML. Explicações de estabilidade, linearidade, outliers e redução de variância foram delimitadas como hipóteses ou não demonstradas. As saídas percentuais e os rótulos de ingresso foram preservados como demonstração; “100%” e “Passa direto” não são apresentados como garantia de aprovação. Acrescentada discussão de limitações e separação entre desempenho, hipóteses e validação.
- **Conclusão:** substituída a declaração de que todos os objetivos foram cumpridos por avaliação baseada na documentação existente, distinguindo alcance no recorte de validação ainda ausente. Apresentados achados preliminares e continuidade no TCC II.
- **Pendências linguísticas:** preservadas como registro histórico, com aviso de que este documento passa a descrever o estado da revisão científica e estrutural. Nenhuma decisão científica antiga é marcada como resolvida apenas por melhoria da redação.

## Correspondência entre objetivos, metodologia e resultados

| Objetivo | Etapa e evidência documentada | Estado no TCC I | O que ainda falta |
|---|---|---|---|
| 1. Identificar dados/atributos | Fontes institucionais, notas de corte, cursos, vagas, ingressantes, evasão | Alcançado no recorte | Dicionário, condições de observação, disponibilidade temporal e contribuição dos atributos |
| 2. Construir base histórica | Limpeza e organização; 517 registros/106 cursos; 411 exemplos supervisionados | Alcançado no recorte | Publicar materiais, esclarecer regras conflitantes e elegibilidade dos registros |
| 3. Investigar/implementar abordagens | Ridge, Huber, Random Forest, HistGradientBoosting; persistência e média acumulada | Alcançado no conjunto relatado | Revisão específica, reprodutibilidade e documentação do ajuste/seleção |
| 4. Avaliar comparativamente | Divisão temporal com 311 exemplos de treino e 100 cursos com alvo em 2025.1; MAE, RMSE, R² | Parcialmente alcançado | Mais janelas, análise por curso e teste independente da seleção/calibração |
| 5. Representar incerteza | Combinação 50%/50%, piso 3,00, indicador 8,39 e quartis | Parcialmente alcançado | Definição exata do indicador, cobertura e calibração independente |
| 6. Desenvolver ferramenta | Demonstração com nota 650,00, projeções, dispersão e rótulos | Parcialmente alcançado | Código verificável, avaliação de compreensão/usabilidade/utilidade e validação probabilística se houver desfechos |

Nenhum dos seis objetivos está inteiramente sem evidência documental. Isso não implica conclusão da pesquisa. **Não alcançados:** validação independente dos percentuais individuais, demonstração de cobertura da incerteza e comprovação de benefícios da ferramenta para candidatos.

## Lacunas científicas e metodológicas

### Bibliografia

1. **SISU e notas de corte:** definir nota parcial/final, modalidade de concorrência, chamada, campus, turno e mudanças de regras. O texto não pressupõe equivalência entre todas as observações.
2. **Regressão supervisionada:** aprofundar a sustentação específica dos regressores usados; as obras gerais existentes são ponto de partida, não prova de adequação neste problema.
3. **Predição temporal:** aprofundar desenho de janelas, horizonte de previsão, seleção/calibração/teste e disponibilidade de informações no instante da previsão.
4. **Engenharia de atributos:** justificar atrasos, estatísticas expansivas e indicadores de demanda, distinguindo associação de causalidade.
5. **Modelos de referência:** fundamentar persistência e média histórica como comparadores e investigar literatura específica de notas de corte.
6. **Métricas:** completar definições e limitações de MAE, RMSE e R²; planejar análise de variabilidade do desempenho.
7. **Incerteza:** sustentar e avaliar a medida de dispersão, a hipótese normal, o uso de resíduos e os rótulos de confiança. O ajuste de lista de espera precisa de justificativa própria.
8. **Trabalhos relacionados:** aprofundar estudos diretamente voltados a previsão temporal de notas de corte do SISU, registrando busca, critérios, amostra, horizonte e comparadores. Confirmar a fidelidade das paráfrases às fontes existentes; não presumir que Tavares et al. demonstrem assimetria informacional específica do SISU.

### Dados e protocolo

- Ausência do notebook e da base consolidada impede conferir implementação e reproduzir métricas nesta etapa.
- Justificativa de 2023–2025 não é demonstrada por referências à pandemia ou a regras posteriores do ENEM. Conservar o recorte realizado e justificar com evidências, sem alterar resultados.
- Esclarecer diferença entre os 106 cursos consolidados e os 100 alvos de validação; registrar exclusões e históricos incompletos.
- Confirmar identidade dos cursos, modalidades e significado da nota-alvo, e se há mistura de regimes de concorrência ou chamadas.
- Conferir regra de vagas: o texto anterior dizia tanto “paridade do semestre” como “última nota do respectivo semestre”. A divergência foi explicitada, não solucionada por suposição.
- Auditar imputação por mediana do curso/geral, janelas e estatísticas para garantir que não usem dados futuros; não declarar vazamento nem sua ausência sem auditoria.
- Explicitar protocolo de ajuste dos parâmetros e seleção. O mesmo recorte de validação foi descrito para comparar modelos e obter resíduos; não pode ser apresentado como teste independente final.
- Confirmar a definição de “erro mediano global de calibração” de 8,39 pontos. Não é seguro identificá-lo automaticamente com sigma ou com erro residual puro.
- A amostra é agregada e não demonstra probabilidade individual. Evasão não pode ser equiparada automaticamente a convocação por lista de espera.
- O mapeamento de ferramentas da introdução precisa de lista de plataformas, critérios e data da busca; suas contagens foram preservadas.
- Os arquivos auxiliares e exemplos de template fora dos capítulos ativos não foram transformados em evidência científica. Pendências de banca, agradecimentos e materiais de exemplo permanecem conforme o registro linguístico.

## Atividades para o TCC II

1. Validar o recorte, a pergunta e os critérios de sucesso com o orientador; aprofundar a revisão bibliográfica específica sem antecipar conclusões.
2. Disponibilizar e documentar dados e código, suas versões, proveniência e dicionário; conferir a relação curso/semestre/modalidade/chamada e a regra dos valores ausentes.
3. Auditar a separação temporal e reproduzir o experimento já relatado antes de ampliar comparações.
4. Planejar novas avaliações em janelas temporais compatíveis com os dados disponíveis, mantendo persistência e média histórica como comparadores. Não alegar que essas avaliações já foram executadas.
5. Separar seleção, construção da incerteza e avaliação final; analisar erros por curso e estabilidade da diferença de desempenho.
6. Investigar mecanismos de incerteza e avaliar cobertura/adequação; documentar hipóteses e limites de interpretação.
7. Reexaminar o modelo utilizado na ferramenta, incluindo persistência como candidata. Nenhum algoritmo deve ser escolhido apenas por pertencer a ML.
8. Se houver desfechos apropriados, planejar validação dos percentuais de ingresso e do ajuste de lista de espera. Caso contrário, restringir a comunicação à comparação de notas e à incerteza, sem prometer aprovação.
9. Planejar avaliação de compreensão e utilidade com candidatos e os procedimentos necessários para participação de pessoas; executar somente após definição do protocolo e das aprovações aplicáveis.

## Decisões para validação do orientador

- Adequação do novo título, da delimitação UFC e da unidade curso–semestre, incluindo modalidade/chamada e distinção entre semestre e edição SISU.
- Critério de conclusão dos objetivos 1–3 no TCC I: o status adotado significa alcançado no recorte documentado, condicionado à reprodutibilidade futura.
- Protocolo temporal viável, períodos de seleção/calibração/teste e requisitos mínimos de evidência para o TCC II.
- Tratamento das ambiguidades de imputação, do indicador 8,39 e dos atributos cuja data de disponibilidade não é comprovada.
- Se o módulo probabilístico deve permanecer, ser reformulado ou ter comunicação limitada até a validação; como substituir rótulos de garantia preservados nas saídas históricas.
- Critérios para escolha do modelo da ferramenta, considerando a vantagem observada da persistência, e extensão da avaliação com candidatos.
- Permanência dos gráficos sociais contextuais na fundamentação e inclusão futura do abstract, hoje alinhado ao resumo, mas desativado.

## Preservação e verificação

Os resultados negativos não foram removidos. As tabelas originais do levantamento, dos atributos removidos e dos resultados foram conservadas integralmente, bem como a equação Z e os parâmetros relatados. Não houve mudança no mecanismo de build (pdfLaTeX/BibTeX) ou no código de exemplo/aplicação. A ordem principal passa a ser introdução, fundamentação, trabalhos relacionados, metodologia, resultados preliminares e conclusão. Os rótulos existentes dos capítulos ativos foram preservados; novas referências utilizam rótulos adicionais, sem números de capítulo fixos.

### Resultado da validação final

- `make` executado em diretório temporário limpo, com o Makefile original (pdfLaTeX, BibTeX, glossários e índice); PDF atualizado no projeto.
- PDF final: 43 páginas. Inspeção visual da capa, listas, nova sequência de capítulos, figuras, tabelas e conclusão.
- Sem erros fatais, referências indefinidas, rótulos duplicados ou avisos `Overfull`. Permanecem os avisos do template e o ajuste automático de posicionamento de figura de `!h` para `!ht`, já observado na revisão linguística. O `make` mantém o aviso de datas `Clock skew`.
- Conferência automática da identidade das tabelas, figuras (desconsiderando espaços finais), equação e presença dos valores numéricos dos resultados. Chaves de citação conferidas contra a bibliografia existente; arquivo `.bib` inalterado.
- Diff revisado para verificar a coerência de título, pergunta, seis objetivos, etapas metodológicas, interpretação da persistência, limites da simulação e classificação dos objetivos. Nenhum código ou novo experimento foi introduzido.
