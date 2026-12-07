# Pendências da revisão linguística

Esta revisão se limita à redação. As ocorrências abaixo exigem confirmação do autor; não constituem uma revisão científica nem uma proposta de reorganização. Os trechos são transcritos do estado anterior à revisão. Citações diretas, dados, fórmulas e chaves foram preservados. Referências bibliográficas e materiais incorporados de terceiros não foram reescritos.

## 1. Problema e motivação / Motivação

- **Arquivo:** `2-textuais/1-introducao.tex`
- **Seção:** Problema e motivação / Motivação
- **Trecho original:**

```latex
A tabela 1 abaixo, demonstra a a ausencia de ferramentas voltadas especificamente para o cenario de ingressar do ensino superior inserido no contexto educacional do ensino medio. Dessa forma se mostrou mais que necessario o desenvolvimento de uma aplicação de predição utilizando tecnicas de ML a fim de axuliar alunos no ensino medio a ingressar no ensino superior.
```

**Problema:** A afirmação de ausência de ferramentas convive com uma tabela que apresenta ferramentas identificadas. Confirmar se a ausência diz respeito a um recorte específico. A afirmação e os valores foram preservados.

## 2. Machine Learning — redação corrigida

- **Arquivo:** `2-textuais/2-fundamentacao-teorica.tex`
- **Seção:** Machine Learning
- **Trecho original:**

```latex
\cite{mitchell1997machine} Mitchell em sua obra, fundamenta o que é machine learning, afirmando que é Machine Learning é o estudo de algoritimos computacionais que permitem programas melhorem automaticamente por meio de experiencia, em conjunto com \cite{bishop2006pattern} Bishop, que afirma que o reconhecimetno de padrões e o Machine learning se convergem para formar estruturas e regularidades dos dados observados, realçando que a engenharia que da origem ao reconhecimento de padrões. Mas, o conceito do que é Machine Learning se adaptou muito conforme o tempo e, no tempo conteporaneo, se encontra como um ramo da inteligencia artificial que aprende com dados ao invez de depender unicamente de regras programadas, utilizando dados e algoritimos a fim de imitar a aprendizagem humana, \cite{tahiru2023machine}.
```

**Problema:** A oração sobre Bishop termina em uma construção incompleta ("realçando que a engenharia que da origem ao reconhecimento de padrões"). O sentido da afirmação precisa ser definido pelo autor; foram feitas apenas correções linguísticas seguras, sem completar a proposição.

## 3. Machine Learning — redação corrigida

- **Arquivo:** `2-textuais/2-fundamentacao-teorica.tex`
- **Seção:** Machine Learning
- **Trecho original:**

```latex
Como esclarecido inicialmente as organizações e instituições estão diariamente produzindo grandes volumes de conjuntos de dados, e com base nessa afirmação \cite{hastie2009elements}  afirma que o dever estatico do Machine Learning é extrair padrões e tendencias importantes desse alto volume de dados e então tradiz-lo e encontrar padrões, em outras palavras comprender "o que os dados dizem".
```

**Problema:** Não é possível determinar se "estatico" significa estático, estatístico ou outro termo técnico. A expressão foi mantida sem escolher uma interpretação.

## 4. Desenvolvimento do modelo

- **Arquivo:** `2-textuais/3-metodologia.tex`
- **Seção:** Desenvolvimento do modelo
- **Trecho original:**

```latex
\item \textbf{Engenharia de atributos temporais:} extração de inconsistencias , janelas expansivas e indicadores de demanda capaz de analisar tendencias e anomalias.
```

**Problema:** A expressão "extração de inconsistências" e o vínculo entre janelas, indicadores e capacidade de análise precisam de confirmação terminológica. Não foram substituídos por outro procedimento.

## 5. Desenvolvimento do modelo — redação corrigida

- **Arquivo:** `2-textuais/3-metodologia.tex`
- **Seção:** Desenvolvimento do modelo
- **Trecho original:**

```latex
\item \textbf{Validação temporal:} avaliação fora da amostra respeitando para seleção do melhor modelo e calculo de confiança das previsões.
```

**Problema:** Frase truncada: falta o complemento de "respeitando". Não se inferiu qual restrição temporal ou procedimento deve ser descrito.

## 6. Desenvolvimento do modelo

- **Arquivo:** `2-textuais/3-metodologia.tex`
- **Seção:** Desenvolvimento do modelo
- **Trecho original:**

```latex
\item \textbf{Perdas informacionais em colunas estruturais:} lacunas na oferta de vagas são recuperadas respeitando a ultima nota do respectivo semestre.
```

**Problema:** Confirmar o significado de "última nota" na recuperação de vagas, especialmente diante da descrição por paridade do semestre na subseção Limpeza. Nenhum procedimento foi alterado.

## 7. Desenvolvimento do modelo — redação corrigida

- **Arquivo:** `2-textuais/3-metodologia.tex`
- **Seção:** Desenvolvimento do modelo
- **Trecho original:**

```latex
Diferentemente de abordagens  baseadas em pesos fixos , o projeto formula a projeção da nota de corte como um problema de aprendizado supervisionado. Para cada curso no semestre $t$, o modelo utiliza apenas informações observadas até $t$  como os cortes recentes ($c_t, c_{t-1}, c_{t-2}$), a média e o desvio-padrão expansivos, a variação semestral ($\Delta c_1$), a taxa de evasão, a razão entre ingressantes e vagas e a paridade do semestre subsequente, para estimar a nota de corte do próximo processo seletivo ($\hat{c}_{t+1}$). O pipeline compara quatromodelos contra baselines estatísticas o modelo com menor Erro Médio Absoluto (MAE) na validação temporal.
```

**Problema:** A última frase não explicita a relação sintática entre a comparação dos modelos e o modelo com menor MAE. Confirmar a redação pretendida sem inferir a regra de seleção.

## 8. Desenvolvimento do modelo

- **Arquivo:** `2-textuais/3-metodologia.tex`
- **Seção:** Desenvolvimento do modelo
- **Trecho original:**

```latex
A partir da nota de corte projetada pelo modelo vencedor ($\hat{c}_{t+1}$) e da incerteza calibrada ($\sigma$) — obtida pela combinação equitativa entre a dispersão histórica do curso e o erro residual absoluto observado no conjunto de teste —, calcula-se o escore padronizado $Z$ do candidato:
```

**Problema:** A calibração é descrita com "conjunto de teste", enquanto o capítulo de resultados utiliza "validação temporal". A padronização depende de confirmar se são o mesmo conjunto.

## 9. Coleta e compreensão dos dados / Coleta

- **Arquivo:** `2-textuais/3-metodologia.tex`
- **Seção:** Coleta e compreensão dos dados / Coleta
- **Trecho original:**

```latex
A principio a amostra da pesquisa iria abranger as maiores instituições de ensino superior do pais mas, devido ao enorme fluxo de dados deveriam ser coletados e trabalhados, tal amostra foi reduzida para apenas uma instituição o que apesar da enorme redução ainda manteve um grande volume de dados a serem trabalhados, agora, de forma mais minuciosa e de maior confiança. A instituição pesquisada disponibiliza de forma gratuita uma plataforma digital chamada de Paineis de Indicadores da Graduação, é um banco de dados que atua na plataforma Microsoft Power Bi, la é guardado os dados relevantes a graduação dos semestres 1 e 2 do ano de 2013 ate o ano de 2025. Para fins de melhores resultados foi utilizado uma amostra apenas dos anos de 2023 ate 2025, tal escolha é justificada pelos eventos relacionados diretamente ao sistema de seleção como a alteração que permite alunos utilizarem notas dos ultimas 3 provas do ENEM \cite{uol2025mec} e a Pandemia que assolou o pais \cite{werneck2020pandemia}.
```

**Problema:** Esta passagem menciona inicialmente as maiores instituições do país, enquanto Determinar objetivos menciona instituições do Ceará. A justificativa temporal que relaciona 2023–2025 à alteração nas provas do ENEM também depende de confirmação do autor. Os recortes e as justificativas foram preservados.

## 10. Testes e resultados obtidos

- **Arquivo:** `2-textuais/4-resultados.tex`
- **Seção:** Testes e resultados obtidos
- **Trecho original:**

```latex
\item O Baseline de persistência assume que a nota de corte do próximo ano será exatamente igual à nota de corte do ano anterior. No entanto, a persistência não consegue prever tendências de mudança (por exemplo, se um curso está se tornando muito mais popular ou perdendo vagas).
```

**Problema:** A persistência é descrita neste item em termos anuais e, em outro item, semestrais. Não foi escolhida uma unidade temporal.

## 11. Conclusões e trabalhos futuros

- **Arquivo:** `2-textuais/5-conclusao.tex`
- **Seção:** Conclusões e trabalhos futuros
- **Trecho original:**

```latex
O sexto objetivo foi treinar, testar e validar os modelos. Para cumprir esse objetivo utilizou-se a metodologia CRISP-DM para guiar o fluxo experimental e \texttt{scikit-learn} (com \texttt{ColumnTransformer}, \texttt{Pipeline}, \texttt{Ridge}, \texttt{HuberRegressor}, \texttt{RandomForestRegressor} e \texttt{HistGradientBoostingRegressor}) e \texttt{scipy} para o treinamento comparativo, a validação temporal e o cálculo probabilístico de ingresso.
```

**Problema:** A conclusão apresenta seis objetivos, enquanto a introdução lista cinco objetivos específicos. A numeração e a organização foram mantidas.

## 12. Conclusões e trabalhos futuros

- **Arquivo:** `2-textuais/5-conclusao.tex`
- **Seção:** Conclusões e trabalhos futuros
- **Trecho original:**

```latex
Com estudo futuros da presente pesquisa, espera se utilizar outros algoritimos e calculos mais refinados e comparar os resultados com os atuais que serão coletados futuramente.
```

**Problema:** A expressão "resultados [...] atuais que serão coletados futuramente" não permite determinar se a comparação será com resultados atuais ou ainda a coletar. A relação temporal permaneceu pendente.

## 13. Trabalhos relacionados

- **Arquivo:** `2-textuais/trabalhos-relacionados.tex`
- **Seção:** Trabalhos relacionados
- **Trecho original:**

```latex
O aprendizado de máquina é um subcampo da inteligência artificial que se concentra em criar algoritmos que conseguem melhorar seu desempenho em tarefas específicas. Na obra clássica de Mitchell \cite{mitchell1997machine}, o autor descreve que um programa aprende a partir de uma experiência $E$, em relação a uma classe de tarefas $T$ e a uma medida de desempenho $P$, quando o desempenho do aprendizado de máquina em $T$, medido por $P$, melhora com a experiência $E$.
```

**Problema:** A expressão "desempenho do aprendizado de máquina" pode se referir ao programa ou à área. A definição e suas variáveis foram preservadas; a mudança depende de interpretação conceitual.

## 14. Agradecimentos

- **Arquivo:** `1-pre-textuais/agradecimentos.tex`
- **Seção:** Agradecimentos
- **Trecho original:**

```latex
Aos professores entrevistados, pelo tempo concedido nas entrevistas.
```

**Problema:** Confirmar a existência de entrevistas e a pertinência deste agradecimento ao trabalho. Não se excluiu a passagem.

## 15. Agradecimentos

- **Arquivo:** `1-pre-textuais/agradecimentos.tex`
- **Seção:** Agradecimentos
- **Trecho original:**

```latex
Aos colegas da turma de mestrado, pelas reflexões, críticas e sugestões recebidas.
```

**Problema:** O documento está configurado como TCC de graduação; confirmar a menção à turma de mestrado. Não se substituiu o nível de formação.

## 16. Agradecimentos

- **Arquivo:** `1-pre-textuais/agradecimentos.tex`
- **Seção:** Agradecimentos
- **Trecho original:**

```latex
Aos professores participantes da banca examinadora Xxxxxx Xxxxx XXXx e Xxxxx Xxxxxx Xxxxxxx pelo tempo, pelas valiosas colaborações e sugestões.
```

**Problema:** Os nomes da banca são marcadores provisórios. Seu preenchimento é uma decisão de conteúdo.

## 17. Abstract

- **Arquivo:** `1-pre-textuais/abstract.tex`
- **Seção:** Abstract
- **Trecho original:**

```latex
In this on the radio waves: popular culture, peasants and the Basic Education Movement we analyze the participation of peasants of the Brazilian northeastern region in the Basic Education Movement. The focus of this thesis is to demonstrate how the labors involved with broadcast schools have elaborated actions for maintaining and spreading the schools in their communities, in order to achieve the necessary means to improve their way of life. Peasants of the Basic Education Movement have been coadjuvant of the modernizing catholic proposition of the early 1960s, by means of quite peculiar political and cultural representations. Some of these representations were: a meaning for the school, a role for the union and for the political participation, precepts of the land use rights and labor rights, and the multiple meanings of the radio as a mass communication, information and leisure medium. This study intends to stress that the actions – and the political enrollment – of the northeastern peasant could not ever be separated from the modernizing process. The connection can be observed in different social movements of the period, such as the Basic Education Movement, rural unions, the Catholic Agrarian Youth and the MCP. In this sense, we consider that, if the Brazilian modernization was a guideline for the institutions, political organisms and parties for the social movement, such a modernization was a guideline of demands based on elements of material life. Those elements included, by that time, the agrarian reform, the educational issue and labor urgencies.
```

**Problema:** O resumo em inglês e suas palavras-chave tratam de educação popular, camponeses e rádio, com aparente origem em outro trabalho. Não se produziu uma tradução substituta nem se reformulou esse conteúdo, pois isso exigiria uma decisão do autor. O arquivo não está incluído na compilação atual.

## 18. Lista de abreviaturas e siglas

- **Arquivo:** `1-pre-textuais/lista-de-abreviaturas-e-siglas.tex`
- **Seção:** Lista de abreviaturas e siglas
- **Trecho original:**

```latex
\newacronym{TEST}{TEST}{Tem que Escrever a Sigla no Texto }
```

**Problema:** A entrada TEST parece um marcador do template. Não foi removida. PROUNI, FIES, SEMESP, IA, CRISP-DM, MAE, RMSE e CC aparecem no texto sem todas as expansões correspondentes; o preenchimento exige confirmação das denominações e do sentido de CC.

## 19. Lista de símbolos

- **Arquivo:** `1-pre-textuais/lista-de-simbolos.tex`
- **Seção:** Lista de símbolos
- **Trecho original:**

```latex
\item[$ Ae $] Área efetiva da antena
```

**Problema:** A lista, não incluída na compilação atual, contém símbolos de antenas e eletricidade. Confirmar sua pertinência antes de substituir ou excluir entradas.

## 20. Errata

- **Arquivo:** `1-pre-textuais/errata.tex`
- **Seção:** Errata
- **Trecho original:**

```latex
\noindent FERRIGNO, C. R. A. \textbf{Tratamento de neoplasias ósseas apendiculares com reimplantação de enxerto ósseo autólogo autoclavado associado ao plasma rico em plaquetas}: estudo crítico na cirurgia de preservação de membro em cães. 2011. 128 f. Tese (Livre-Docência) - Faculdade de Medicina Veterinária e Zootecnia, Universidade de São Paulo, São Paulo, 2011.
```

**Problema:** A errata desativada refere-se a outro trabalho e contém um exemplo de correção. Preservada sem alterar o título bibliográfico ou os termos do exemplo.

## 21. Título do apêndice B

- **Arquivo:** `3-pos-textuais/apendices/apendice-b.tex`
- **Seção:** Título do apêndice B
- **Trecho original:**

```latex
\apendice{ Questionário utilizado para}
```

**Problema:** Título incompleto e questionário com texto de exemplo. Não se completou o título nem se substituíram perguntas.

## 22. Título do apêndice C

- **Arquivo:** `3-pos-textuais/apendices/apendice-c.tex`
- **Seção:** Título do apêndice C
- **Trecho original:**

```latex
\apendice{ Códigos-fontes utilizados para}
```

**Problema:** Título incompleto; não se inferiu a finalidade dos códigos de exemplo. Corrigida apenas a grafia de códigos-fonte.

## 23. Glossário e materiais pós-textuais de exemplo

- **Arquivo:** `3-pos-textuais/glossario.tex`
- **Seção:** Glossário e materiais pós-textuais de exemplo
- **Trecho original:**

```latex
name=Braile,
```

**Problema:** O glossário, os apêndices e os anexos desativados contêm materiais de exemplo. Foram revisados linguisticamente quando possível, sem substituir definições, código-fonte, PDFs anexados ou referências a caminhos; confirmar o conteúdo a manter.

## 24. Epígrafe

- **Arquivo:** `1-pre-textuais/epigrafe.tex`
- **Seção:** Epígrafe
- **Trecho original:**

```latex
"Não há vento favorável para aquele que não sabe para onde navega."
```

**Problema:** A citação direta e sua atribuição foram preservadas integralmente, sem verificação de autoria, data ou fidelidade à fonte. O mesmo critério foi aplicado à citação de Menezes na fundamentação e à de Gil na metodologia; "sistematico" foi mantido na transcrição de Gil.

## 25. Dados pré-textuais

- **Arquivo:** `documento.tex`
- **Seção:** Dados pré-textuais
- **Trecho original:**

```latex
\dataaprovacao{xx/xx/xxxx.}
```

**Problema:** Data de aprovação e dados provisórios da banca/instituições precisam de preenchimento pelo autor; nenhuma informação foi inventada.

## Verificação da compilação

Compilação realizada com `make` (pdfLaTeX e BibTeX), mantendo o mecanismo e os comandos de composição existentes. O PDF mantém 43 páginas. Não há erros fatais, referências indefinidas ou avisos `Overfull`. Permanecem os avisos prévios do template e cinco ocorrências de `Underfull`. A redistribuição do texto introduziu um aviso de posicionamento da figura do fluxo CRISP-DM: `!h` foi automaticamente ajustado para `!ht`. A figura foi conferida visualmente; sua opção de posicionamento foi preservada para respeitar o escopo linguístico. O `make` também mantém o aviso prévio `Clock skew`.

## Ajustes após a lista de problemas textuais

Aplicados: título “Objetivo geral”; citação narrativa com `\citeonline{nogueira2017promessas}` e concordância “afirmam”; “processo cíclico e iterativo”; “otimizar o esforço de coleta e análise”; “grau de competitividade do curso”. As chaves bibliográficas e os rótulos foram mantidos.

Aguardam confirmação do autor: sentido da oração sobre engenharia e reconhecimento de padrões; interpretação de “dever estatico” como “papel estatístico”; complemento de “respeitando” na validação; relação entre comparação com baselines e seleção por menor MAE. Essas ocorrências já estão descritas nos itens 2, 3, 5 e 7 e não foram completadas por inferência.

## Correção das quatro passagens após confirmação do autor

As propostas de redação dos itens 2, 3, 5 e 7 foram autorizadas e aplicadas: relação com reconhecimento de padrões, papel na extração de padrões, respeito à ordem temporal na validação e seleção pelo menor MAE entre os modelos de aprendizado de máquina. Esses itens deixam de estar pendentes de redação. A fidelidade da paráfrase atribuída a Bishop à fonte original permanece para a futura revisão científica; nenhuma fonte foi verificada ou acrescentada nesta etapa. O registro anterior foi mantido como histórico.
