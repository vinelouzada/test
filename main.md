::: resumo
Este trabalho apresenta *AraraFin*, uma solução web de análise de
sentimentos voltada ao apoio à tomada de decisão no mercado financeiro
brasileiro. A proposta realiza a classificação de sentimentos de forma
sensível ao domínio, por meio de *prompts* especializados para Renda
Fixa, Fundo de Investimentos Imobiliários (FIIs) e Ações. Para a
avaliação experimental, foi construído um *dataset* de notícias anotado
manualmente. Os resultados indicam que a *AraraFin* obteve resultados superiores aos do
*FinBERT-PT-BR* em todas as modalidades analisadas, com
ganhos de acurácia superiores a 100% em FIIs e Renda Fixa, e de 12% em
Ações. Além disso, a análise evidencia que modelos menores podem
alcançar desempenho competitivo quando combinados a *prompts* adequados,
com melhor relação entre custo e qualidade de classificações.
:::

# Introdução

A era da informação, intensificada pela expansão da Internet, gerou um
volume massivo de dados não estruturados, muitos dos quais contêm
informações valiosas capazes de sustentar decisões estratégicas em
diversos setores. No mercado financeiro, a análise desses dados por meio
de técnicas computacionais tem demonstrado desempenho superior na
previsão de variações nos preços de ativos quando comparada às
abordagens puramente estatísticas [@darwish2025stockforecasting].

Diante deste contexto da mineração de dados, destaca-se a Análise de
Sentimentos, um subcampo do Processamento de Linguagem Natural (PLN) que
busca identificar, classificar e interpretar emoções ou opiniões
expressas em textos. Por meio da Classificação Léxica, Modelos de
Linguagem e Aprendizado de Máquina, a análise de sentimentos é um
processo que analisa as palavras e o contexto para determinar a
polaridade (positiva, negativa ou neutra), bem como quantifica opiniões
subjetivas em dados mensuráveis [@caseli2024processamento].

Textos financeiros, como notícias, relatórios de analistas e publicações em redes sociais, 
possuem uma característica singular: capturam expectativas e reações emocionais dos agentes 
de mercado antes que essas percepções se reflitam nos preços dos ativos. Isso posiciona a 
análise de sentimentos não apenas como técnica de mineração de texto, mas como componente 
preditivo em sistemas de apoio à decisão de investimento, aplicável a ações, títulos de 
renda fixa e fundos imobiliários [@darwish2025stockforecasting]. Contudo, essa 
aplicabilidade traz consigo desafios específicos do domínio financeiro.

Conforme evidenciado por[@mahendran2025comparative], os modelos de linguagem requerem adaptações
substanciais para diferentes mercados regionais e idiomas, uma vez que a
terminologia financeira assume significados específicos e nuances
interpretativas que variam conforme o contexto cultural e econômico.
Tecnicamente, essas adaptações podem ser realizadas por meio de
*fine-tuning* de modelos como o BERT, que requer datasets rotulados e
treinamento computacionalmente custoso, ou através de *prompt
engineering* em Grandes Modelos de Linguagem (do inglês *Large Language
Models* - LLMs) disponibilizados via API por empresas como a OpenAI e a
Anthropic, que dispensam re-treinamento mas implicam custos recorrentes
por requisição.

No panorama brasileiro, esta questão se torna ainda mais relevante, pois
existe uma notável escassez de ferramentas específicas tanto para o
setor financeiro quanto para o português brasileiro, como apontado por
[@santos2023finbert]. Este fator limita significativamente a eficácia
das análises de sentimento para investidores e instituições que atuam no
mercado nacional. Esta lacuna representa não apenas um desafio técnico,
mas também uma oportunidade para o desenvolvimento de soluções adaptadas
à realidade local.

Diante desse cenário, este artigo apresenta a *AraraFin*, uma ferramenta
baseada em LLM para análise de sentimentos que atua no apoio à decisão
para investidores brasileiros. A aplicação busca preencher uma lacuna
relevante no domínio financeiro em português brasileiro, com adaptação
da análise de sentimentos aos contextos específicos das três modalidades
de investimento mais populares no país: Renda Fixa, Fundos de
Investimento Imobiliário (FIIs) e Ações [@anbima2024]. Além disso, o
trabalho avalia a escolha de um LLM a ser integrado, com base no
desempenho e na relação custo-benefício. Os resultados indicam que a
*AraraFin* obteve desempenho superior ao da ferramenta de referência da área
em todas as modalidades avaliadas, com ganhos de acurácia, e que o
*Sabiazinho 3* oferece a melhor relação custo-benefício entre os modelos
avaliados.

O artigo está organizado da seguinte forma. A Seção 2 apresenta os
trabalhos relacionados. A Seção 3 descreve a metodologia, a Seção 4
apresenta a *AraraFin* e a Seção 5 discute os resultados. Por fim, a
Seção 6 apresenta as conclusões.

# Trabalhos Relacionados {#sec:firstpage}

O desenvolvimento do *FinBERT-PT-BR* por [@santos2023finbert]
representou um marco significativo para a análise de texto no mercado
financeiro brasileiro. Este modelo, treinado com um extenso *corpus* de
dados financeiros nacionais, habilitou aplicações diversas como Análise
de Sentimentos, interpretação de relatórios corporativos e classificação
de documentos financeiros. A contribuição foi relevante, em virtude que,
até então, a alternativa mais popular se limitava ao *FinBERT*
[@yang2020finbert], desenvolvido para o mercado americano, na língua
inglesa. Apesar disso, o *FinBERT-PT-BR* foi idealizado para atender
demandas gerais do domínio financeiro, e não especificidades contextuais
que diferentes modalidades de investimento requerem.

Na revisão sistemática conduzida por [@jim2024recent] sobre os avanços e
desafios da Análise de Sentimentos baseada em PLN, foram identificadas
limitações críticas nas abordagens atuais. Segundo os autores, os
modelos especializados como o *FinBERT-PT-BR*, embora eficazes, demandam
custos computacionais elevados e grandes volumes de dados rotulados,
além de operarem como "caixas-pretas\"  sem transparência nos processos
decisórios. Além disso, os pesquisadores enfatizam a necessidade de
aprimoramentos em dois aspectos fundamentais: compreensão contextual e
adaptação de domínio, questões também destacadas por
[@mahendran2025comparative].

Nesse contexto, [@beltramini2024analise] compararam a eficácia do
*FinBERT-PT-BR* e *GPT-3.5 Turbo* na análise de sentimentos sobre o
IBOVESPA em redes sociais. Os resultados demonstraram a superioridade do
*GPT-3.5 Turbo* em acurácia e adequação contextual, apesar de ser uma
solução paga em contraste com o modelo de código aberto. Vale ressaltar
que o estudo utilizou uma versão legada do *GPT-3.5* (2021), e se
limitou a notícias relacionadas ao índice IBOVESPA, não explorando as
especificidades de diferentes tipos de investimento. Além disso, modelos
mais recentes, como o *GPT-5.1* [@openai-docs], já foram lançados e
podem apresentar resultados melhores.

Embora a eficácia dos modelos da *OpenAI* seja amplamente reconhecida,
questões sobre seu desempenho em língua portuguesa motivaram
investigações específicas. O estudo de [@de2024explorando] realizou uma
análise comparativa entre os modelos *GPT-4*, *GPT-3.5 Turbo* e Sabiá 2,
este último desenvolvido exclusivamente para o português e
disponibilizado por meio da Maritaca *AI*. Os resultados confirmaram que
o *GPT-4* apresentou melhor desempenho na classificação de polaridades
dos textos. Entretanto, modelos mais avançados da Maritaca *AI* já foram
lançados, como o Sabiá 3.1 [@maritaca_modelos], o que motiva a
necessidade de reavaliação comparativa com as versões mais recentes,
principalmente neste contexto do mercado financeiro brasileiro.

A
Tabela [\[tab:trabalhos_relacionados\]](#tab:trabalhos_relacionados){reference-type="ref"
reference="tab:trabalhos_relacionados"} resume os trabalhos relacionados
e suas limitações. Diante deste panorama, torna-se relevante investigar
qual provedor de *LLM* oferece a melhor relação entre desempenho e
custos, de modo a apoiar a tomada de decisão dos investidores. Nesse
contexto, este artigo irá apresentar uma análise comparativa do
desempenho dos modelos *GPT-5.1*, *GPT-5-mini* e *GPT-4o* (*OpenAI*),
bem como Sabiá 3.1 e Sabiazinho 3 (Maritaca *AI*), na classificação de
sentimentos de notícias do mercado financeiro quanto ao seu impacto em
FIIs, Ações e Renda Fixa. Diferentemente dos estudos anteriores, esta
investigação concentra-se em versões mais recentes dos modelos, amplia o
escopo de análise para diferentes modalidades de investimento e
considera o *trade-off* entre desempenho e custos de uso. Por fim, os
resultados obtidos serão comparados com a ferramenta *FinBERT-PT-BR*,
com o objetivo de validar a eficácia da aplicação proposta.

# *Metodologia*

Esta seção apresenta a metodologia adotada para a avaliação dos LLMs no
contexto da *AraraFin*. São descritos os procedimentos utilizados para a
construção do *dataset* de referência, a definição da estratégia de
classificação e a organização da *pipeline* experimental.

## Construção do *Dataset* de Referência

Foi construído um *dataset*[^1] próprio, uma vez que não foram
encontrados conjuntos de dados públicos e atualizados referentes aos
anos de 2025 e 2026 que contemplassem simultaneamente as três
modalidades de investimento analisadas neste artigo. A
Figura [1](#fig:resumo-dataset){reference-type="ref"
reference="fig:resumo-dataset"} apresenta o processo de construção do
*dataset* de referência.

<figure id="fig:resumo-dataset" data-latex-placement="ht">
<embed src="./fluxo-dataset.pdf" />
<figcaption>Fluxo resumido do processo de construção do dataset de
referência.</figcaption>
</figure>

A coleta dos dados foi realizada por meio de um processo automatizado de
*web scraping* [^2], aplicado a quatro veículos especializados em
economia e mercado financeiro: *InfoMoney*, *FIIs Notícias*,
*MoneyTimes* e *CNN Brasil*. O procedimento foi executado diariamente ao
longo de um período de 24 dias, entre 12 de agosto e 05 de setembro
de 2025. Para cada notícia coletada, foram armazenados o título, o
conteúdo textual, a data de publicação, a data de coleta, a fonte e a
respectiva URL, de modo a garantir rastreabilidade e organização do
conjunto de dados. Inicialmente, foram obtidos 780 textos. Em seguida,
aplicou-se uma etapa de pré-processamento automatizada por meio de um
script em Python, responsável pela remoção de duplicatas e de registros
com corpo textual vazio. Após essa etapa de limpeza, o conjunto final
passou a conter 628 textos, aos quais foi acrescentado um campo
adicional contendo um resumo do conteúdo original, elaborado com o
auxílio de um LLM. Tanto a classificação manual realizada pelos
avaliadores quanto as classificações automatizadas executadas pelos
modelos nas etapas experimentais utilizaram esses resumos como entrada,
o que contribui para a redução do custo com *tokens* [^3] e para a
padronização do processo de avaliação.

A composição do *dataset* final apresenta a seguinte distribuição por
fonte: *MoneyTimes* (299 notícias, 47,6%), *InfoMoney* (141 notícias,
22,5%), *FIIs Notícias* (122 notícias, 19,4%) e *CNN Brasil* (66
notícias, 10,5%). A classificação do conjunto de dados foi realizada
manualmente por quatro avaliadores, dos quais três são engenheiros e um
profissional credenciado atuante no mercado financeiro. Cada avaliador
realizou a classificação de forma independente e atribuiu a cada notícia
uma categoria de impacto (positivo, negativo ou neutro) em relação a
cada uma das modalidades de investimento analisadas. Para a definição do
rótulo final, adotou-se o critério da moda, no qual a classe mais
frequentemente atribuída pelos avaliadores para cada texto e domínio foi
considerada como rótulo definitivo. Nos casos em que houve empate entre
as classificações, a anotação fornecida pelo especialista do mercado
financeiro foi utilizada como critério de desempate. A escolha metodológica
de incluir múltiplos avaliadores, ao invés de depender exclusivamente do
especialista, justifica-se pela necessidade de mitigar possíveis vieses
individuais e reduzir o risco de erro sistemático, dado que mesmo
profissionais experientes estão sujeitos a interpretações enviesadas em
determinados contextos. Esse procedimento contribuiu para aumentar a
consistência e a confiabilidade do conjunto de dados anotado.

Em relação à distribuição das classes de sentimento resultantes em cada
domínio, observa-se que, para Renda Fixa, predominam classificações
neutras (90,0%), seguidas de positivas (6,1%) e negativas (4,0%). No
domínio de FIIs, a distribuição é de 65,0% neutras, 25,6% positivas e
9,4% negativas. Já no domínio de Ações, verifica-se maior equilíbrio
entre as classes: 45,7% neutras, 31,1% positivas e 23,2% negativas.

O desbalanceamento observado reflete características intrínsecas de cada modalidade. 
A predominância de neutras em Renda Fixa (90,0%) é consistente com a menor volatilidade 
desse mercado, cujos ativos respondem principalmente a indicadores macroeconômicos estruturais 
como Selic e inflação, com divulgação predominantemente descritiva. Os FIIs apresentam distribuição 
intermediária (65,0% neutras), característica de sua natureza híbrida entre renda fixa e variável. 
O maior equilíbrio em Ações (45,7% neutras) decorre da alta sensibilidade desse mercado a eventos
corporativos e mudanças nas expectativas econômicas. A opção por preservar a distribuição natural 
garante avaliação em condições representativas do cenário real, o que aumenta a 
validade ecológica da ferramenta.

Como forma de avaliar a consistência desse processo, a concordância
entre os avaliadores foi mensurada por meio do coeficiente de Fleiss
(*Fleiss' Kappa*), apropriado para cenários com mais de dois anotadores
e categorias nominais. O coeficiente de Fleiss é definido conforme a
Equação [\[eq:fleiss\]](#eq:fleiss){reference-type="ref"
reference="eq:fleiss"}, que expressa a concordância observada entre os
avaliadores, ajustada pela concordância esperada ao acaso.

$$\begin{equation}
\kappa = \frac{\bar{P} - \bar{P_e}}{1 - \bar{P_e}}
\label{eq:fleiss}
\end{equation}$$

Onde $\bar{P}$ é a concordância média observada, calculada como a média
das proporções de concordância entre todos os avaliadores para cada
item, e $\bar{P_e}$ é a concordância esperada ao acaso, obtida a partir
das proporções marginais de cada categoria sobre todos os avaliadores. O
valor de $\kappa$ varia de $-1$ a $1$, sendo $\kappa = 1$ indicativo de
concordância perfeita, $\kappa = 0$ de concordância equivalente à
esperada ao acaso, e valores negativos sinalizam discordância
sistemática. Os valores obtidos [^4] indicaram concordância moderada
para FIIs ($\kappa = 0{,}56$) e Ações ($\kappa = 0{,}57$), e
concordância razoável para Renda Fixa ($\kappa = 0{,}35$), que reflete a
maior subjetividade envolvida na interpretação desse domínio.

## Seleção de LLMs {#sec:selecao-llms}

A seleção dos *LLMs* foi orientada por dois critérios centrais: (i) a
capacidade de compreender e gerar respostas em português brasileiro; e
(ii) a viabilidade econômica para uso em aplicações práticas. Com base
nesses critérios, foram selecionados cinco modelos candidatos à
integração no sistema: *GPT-5.1*, *GPT-5-mini*, *GPT-4o*, Sabiá 3.1 e
Sabiazinho 3. Especificamente, o ***GPT-5.1*** é um dos modelos mais
recentes da *OpenAI*, voltado para tarefas de codificação e interação
com agentes [@openai-docs]. O ***GPT-5-mini*** é uma versão compacta do
*GPT-5*, indicada para tarefas bem definidas e instruções precisas, com
menor custo operacional [@openai-docs]. O ***GPT-4o*** é um modelo
multimodal da *OpenAI* flexível e caracterizado como o melhor modelo
para a maioria das tarefas [@openai-docs]. O **Sabiá 3.1** é um modelo
que apresenta desempenho notável em tarefas que exigem conhecimento
recente [@maritaca_modelos]. Por fim, o **Sabiazinho 3** é um modelo
projetado para aplicações que priorizam velocidade e custo
[@maritaca_modelos].

Esses LLMs são baseados na arquitetura Transformer, com diferenças em
capacidade de resolução de tarefas complexas, cobertura linguística e
suporte multimodal. GPT-5.1 e GPT-5-mini são *reasoning models*
otimizados para tarefas que exigem múltiplas etapas de processamento
lógico, sendo o GPT-5-mini orientado à menor latência e custo
computacional [@openai-docs]. GPT-4o é um modelo multimodal e
multilíngue de propósito geral, capaz de processar texto, áudio e imagem
em uma única arquitetura [@openai-docs]. Sabiá 3.1 e Sabiazinho 3 são
LLMs especializados em português brasileiro, treinados por *continual
learning* a partir de um modelo generalista com corpus contextualizado
ao domínio brasileiro, sem mecanismos nativos de raciocínio deliberativo
estendido [@maritaca_modelos]. A
Tabela [\[tab:preco\]](#tab:preco){reference-type="ref"
reference="tab:preco"} apresenta a estrutura de precificação dos modelos
avaliados, onde os valores originalmente expressos em dólar americano
foram convertidos para real brasileiro, com base na taxa de câmbio de
US\$ 1,00 = R\$ 5,52, conforme cotação vigente em 24/12/2025. Observa-se
que o *Sabiazinho 3* possui o menor custo por milhão de tokens, enquanto
o *GPT-4o* apresenta os maiores valores de entrada e saída entre os
modelos analisados.

## *Prompts* e Estratégias de Classificação

A *AraraFin* utiliza uma estratégia de classificação segmentada, na qual
são definidos *prompts* [^5] distintos para cada categoria de
investimento. Essa escolha decorre do fato de que diferentes domínios
respondem de maneira distinta a indicadores macroeconômicos e a notícias
financeiras, o que exige interpretações contextualizadas para a correta
identificação do sentimento associado.

Para isso, adota-se a estratégia de *role prompting*, na qual cada
modelo é instruído a assumir o papel de um analista especializado em seu
respectivo domínio e a considerar características próprias de cada
segmento. Conforme descrito pela [@b3_2025], no caso das ações, devem
ser considerados fatores relacionados ao desempenho corporativo e ao
ambiente macroeconômico. Por exemplo, para os FIIs, deve-se considerar
aspectos associados ao mercado imobiliário, enquanto, para a renda fixa,
consideram-se elementos vinculados às taxas de juros, à inflação e ao
risco de crédito.

Como referência adicional, adota-se o estudo de
[@andrade2022influencia], que analisa a influência de variáveis
macroeconômicas, como desemprego, inflação e taxa Selic, sobre o mercado
acionário. Os princípios discutidos neste trabalho são considerados, de
forma análoga, na atribuição de polaridade aos textos em cada domínio. A
Tabela [\[tab:exemplos-noticias\]](#tab:exemplos-noticias){reference-type="ref"
reference="tab:exemplos-noticias"} apresenta exemplos de trechos de
notícias e suas polaridades atribuídas por domínio e ilustra como um
mesmo evento pode ser interpretado de forma distinta, conforme o
segmento de investimento.

Além disso, emprega-se a técnica de *one-shot prompting*, na qual cada
instrução contém um exemplo de classificação no formato *JSON*,
utilizado como referência estrutural para a resposta esperada
[@boonstra2024prompt]. Essa prática contribui para padronizar as saídas
e reduzir ambiguidades no processo de classificação. Por fim, as
inferências são realizadas com temperatura igual a zero, o que assegura
comportamento determinístico.

## *Pipeline* Experimental {#subsec:pipeline-experimental}

A Figura [2](#fig:estrutura){reference-type="ref"
reference="fig:estrutura"} apresenta uma visão geral do fluxo de
processamento do sistema em um cenário de uso convencional, no qual sete
passos são executados obrigatoriamente em cada requisição. No contexto
experimental, o fluxo permanece o mesmo, sendo alterada apenas a origem
da entrada, que passa a ser fornecida pelo *script* mencionado.

<figure id="fig:estrutura" data-latex-placement="ht">
<embed src="./fluxo-ararafin.pdf" />
<figcaption>Fluxo de processamento da AraraFin.</figcaption>
</figure>

A AraraFin recebe um texto em linguagem natural fornecido pelo usuário,
juntamente com a seleção do tipo de investimento (FIIs, Renda Fixa ou
Ações) que o texto deve ser analisado. A partir dessas informações, o
sistema seleciona automaticamente o *prompt* correspondente ao domínio
escolhido e realiza uma chamada síncrona a um modelo. O modelo processa
a entrada e retorna uma resposta no formato *JSON*, que contém a classe
de sentimento prevista e sua respectiva justificativa. Essa resposta é
armazenada em uma base de dados para fins de análise.

No contexto experimental, esse fluxo é executado de forma automatizada
por meio de um *script* em *Python*, responsável por percorrer todo o
*dataset* de referência e submeter cada instância ao sistema. Como cada
texto é classificado nos três domínios, são geradas 1.884 classificações
a partir dos 628 textos do dataset. Esse procedimento foi repetido para
cada modelo avaliado, o que permitiu uma comparação sistemática sob
condições equivalentes de execução.

# *AraraFin*

Esta seção apresenta uma visão geral do desenvolvimento da *AraraFin*,
com foco nas motivações que orientaram a escolha das tecnologias, da
arquitetura, bem como dos aspectos relacionados à identidade visual e à
interface web.

## Tecnologias Utilizadas

A solução foi desenvolvida segundo a arquitetura monolítica com
*Server-Side Rendering* (SSR). O back-end utilizou *Spring Boot* 3.4.5 e
*Java* 21, enquanto o front-end empregou *Thymeleaf* para a geração
dinâmica de *HTML*. A integração com *LLMs* ocorreu por meio da
biblioteca *Spring AI*, o que possibilitou o uso de modelos da *OpenAI*
e da Maritaca AI. Os *prompts*, textos analisados e respostas foram
armazenados em um banco de dados *MySQL*, e o código-fonte foi
versionado no *GitHub*.

A aplicação foi implantada na *Oracle Cloud*, em razão da
disponibilidade de recursos gratuitos (*Always Free*), que permitiram o
uso da instância *VM.Standard.E2.1.Micro* (1 OCPU e 1 GB de memória) e
do serviço *MySQL HeatWave* (50 GB de armazenamento, 1 ECPU e 8 GB de
memória). A infraestrutura utilizou contêineres *Docker*, *NGINX* como
*proxy* reverso e *Cloudflare* para gestão de DNS. As tecnologias foram
selecionadas com base em critérios de custo-benefício e na experiência
prévia dos autores.

## Identidade Visual e Interface Web

A identidade visual da *AraraFin* foi produzida para remeter ao contexto
brasileiro; para isso, foi utilizada como elemento simbólico a
arara-azul, bem como uma paleta de cores inspirada na bandeira nacional.
O nome da solução resulta da combinação entre "Arara" e "Financeiro". A
tipografia *Sora* [^6] foi escolhida por ser gratuita e amplamente
compatível com navegadores. A interface [^7] adota padrões de *design*
comuns a plataformas como *ChatGPT* e *Gemini*, com o objetivo de
reduzir a curva de aprendizado e favorecer a usabilidade. A
Figura [\[fig:identidade\]](#fig:identidade){reference-type="ref"
reference="fig:identidade"} apresenta o resumo da identidade visual, e a
Figura [3](#fig:interface){reference-type="ref"
reference="fig:interface"}, a interface.

<figure id="fig:interface" data-latex-placement="htbp">
<div class="minipage">
<embed src="./ararafin-artigo copy.pdf" />
</div>
<div class="minipage">
<img src="./interface da tela.png" />
</div>
<figcaption>Interface da <em>AraraFin</em>.</figcaption>
</figure>

# Resultados

Nesta seção, são apresentados os resultados obtidos a partir da
*pipeline* experimental, com o objetivo de identificar o modelo mais
adequado para integração à *AraraFin*. Adicionalmente, realiza-se uma
discussão crítica dos resultados, para destacar implicações, limitações
e observações relevantes do experimento.

Foi adotada uma infraestrutura local para a realização dos experimentos,
pois reduz custos operacionais, minimiza atrasos de comunicação e
garante maior controle sobre o ambiente de execução. Os experimentos
foram conduzidos em um MacBook Air equipado com processador Apple M2 e
16 GB de memória RAM, configuração suficiente para a orquestração das
chamadas aos modelos, o armazenamento dos resultados e a execução dos
scripts de avaliação.

Para avaliar o desempenho dos modelos, foram selecionadas métricas
amplamente utilizadas em tarefas de classificação: Acurácia, Precisão e
*F1-score*. Tais métricas permitem uma análise tanto do desempenho geral
quanto do equilíbrio entre as diferentes classes. A **Acurácia** mede a
proporção de classificações corretas em relação ao total de amostras. A
**Precisão** indica a proporção de instâncias corretamente classificadas
como pertencentes a uma classe em relação ao total de instâncias
atribuídas a essa classe. Em cenários multiclasse, a métrica é obtida
por meio da média aritmética das precisões individuais de cada classe
[@caseli2024processamento]. O ***F1-Score*** corresponde à média
harmônica entre a precisão e o recall. O ***F1-Score*** é especialmente útil
em contextos com classes desbalanceadas, pois considera simultaneamente
erros de falso positivo e falso negativo [@caseli2024processamento]. As
métricas encontram-se normalizadas no intervalo $[0,1]$, no qual valores
mais elevados indicam melhor desempenho.

## Análise Comparativa entre *LLMs*

A
Tabela [\[tab:comparacao-gpt-sabia\]](#tab:comparacao-gpt-sabia){reference-type="ref"
reference="tab:comparacao-gpt-sabia"} apresenta os resultados da
classificação de sentimentos por domínio de investimento, obtidos a
partir da *pipeline* experimental, o que permite a comparação direta
entre os modelos avaliados. A partir da
Tabela [\[tab:comparacao-gpt-sabia\]](#tab:comparacao-gpt-sabia){reference-type="ref"
reference="tab:comparacao-gpt-sabia"}, observa-se que o *GPT-4o*
apresentou o melhor desempenho global, ao concentrar os maiores valores
nas métricas avaliadas e na maioria dos domínios considerados. Esse
resultado sugere maior robustez do modelo na identificação de
sentimentos em diferentes contextos do mercado financeiro, uma
característica desejável para a aplicação proposta. Entretanto, essa
superioridade não se manifestou de forma homogênea no domínio de FIIs,
especificamente em termos de Acurácia, o *Sabiazinho 3* apresentou
desempenho superior ao do *GPT-4o*, além de valores equivalentes nas
métricas de Precisão e *F1-score*. De modo semelhante, nos domínios de
Renda Fixa e Ações, observou-se que os resultados dos dois modelos
permaneceram muito próximos entre si. Esse comportamento indica que,
embora o *GPT-4o* seja um modelo de maior porte e capacidade geral, o
*Sabiazinho 3*, por ser um modelo menor, pode alcançar desempenho
comparável em determinados contextos, especialmente quando associado a
*prompts* bem estruturados e adequados à tarefa.

Ao incorporar o custo à análise, conforme valores apresentados na
Tabela [\[tab:preco\]](#tab:preco){reference-type="ref"
reference="tab:preco"}, observa-se que o desempenho adicional do
*GPT-4o* está associado a um custo substancialmente mais elevado por
milhão de *tokens*, tanto na entrada quanto na saída. Nesse contexto, o
*Sabiazinho 3* destaca-se por apresentar desempenho próximo ao do
*GPT-4o*, aliado a um custo significativamente inferior. Essa relação o
posiciona como a alternativa mais eficiente sob a ótica de
custo-benefício para aplicações em escala. No caso do *GPT-5-mini*,
apesar do menor custo, apresentou desempenho inferior nas métricas
avaliadas, com redução mais acentuada na Acurácia de Renda Fixa. Esse
resultado sugere que a economia proporcionada por esse modelo tende a
ocorrer à custa de menor qualidade na classificação, o que pode limitar
sua adequação em cenários que exigem maior robustez analítica.

De forma transversal a todos os modelos, o domínio de Ações apresentou
os menores níveis de desempenho, independentemente da métrica
considerada. Esse padrão sugere maior ambiguidade semântica e maior
dificuldade na delimitação do impacto do conteúdo textual sobre esse
tipo de ativo. Adicionalmente, identificaram-se casos em que notícias
relacionadas exclusivamente a FIIs foram classificadas como positivas
para Ações, enquanto o *dataset* de referência as rotulou como neutras
por ausência de impacto direto. Esse comportamento evidencia limitações
na distinção entre domínios correlatos e reforça a necessidade de
ajustes no *prompt* para explicitar essas fronteiras semânticas.

A análise do tempo de processamento também foi considerada, uma vez que
reforça as diferenças operacionais entre os modelos. O *GPT-5-mini*
apresentou o maior tempo total de execução, com aproximadamente 253
minutos para classificar 1.884 textos. Em contrapartida, o *Sabiazinho
3* demonstrou maior eficiência, pois concluiu a mesma tarefa em 32
minutos e 52 segundos, conforme ilustrado na
Figura [4](#fig:tempo-total){reference-type="ref"
reference="fig:tempo-total"}.

<figure id="fig:tempo-total" data-latex-placement="h!">
<embed src="./tempo_total_para_1884.pdf" style="width:55.0%" />
<figcaption>Tempo total de 1884 classificações por LLM.</figcaption>
</figure>

Este resultado reflete no tempo médio que a *AraraFin* levou para
classificar cada notícia para cada *LLM*. O GPT-5-mini registrou a maior
média, com 8.06 segundos por notícia, enquanto o *Sabiazinho-3* foi o
mais eficiente, com apenas 1.05 segundos por item, conforme mostra a
Figura [5](#fig:tempo-por-seg){reference-type="ref"
reference="fig:tempo-por-seg"}.

<figure id="fig:tempo-por-seg" data-latex-placement="h!">
<embed src="./tempo_medio_por_noticia.pdf" style="width:55.0%" />
<figcaption>Tempo médio de processamento por notícia.</figcaption>
</figure>

Esse comportamento pode ser explicado pelo fato de o GPT-5-mini e o
GPT-5.1 pertencerem à classe de *reasoning models*, os quais executam
etapas adicionais de raciocínio antes de gerar a resposta. Esse
processamento extra introduz um custo computacional fixo por requisição
e aumenta o tempo de execução em cenários com chamadas síncronas. Por
outro lado, o Sabiá 3.1, o Sabiazinho-3 e o GPT-4o não utilizam
mecanismos explícitos de raciocínio, o que contribui para seus menores
tempos de processamento.

Diante dos resultados obtidos, optou-se pela adoção do *Sabiazinho 3*
como modelo principal da *AraraFin*, pois apresentou desempenho
competitivo em relação aos modelos da família *GPT*, aliado a um custo
significativamente inferior. Conforme a
Tabela [\[tab:preco\]](#tab:preco){reference-type="ref"
reference="tab:preco"}, seu custo por milhão de tokens é aproximadamente
14 vezes menor na entrada e 18 vezes menor na saída quando comparado ao
*GPT-4o*. Essa diferença, associada ao menor tempo de processamento
observado, torna o *Sabiazinho 3* a alternativa mais eficiente sob a
perspectiva de custo-benefício, sem prejuízo relevante à qualidade da
classificação.

## Análise Comparativa com *FinBERT-PT-BR*

Após a definição do LLM principal da *AraraFin*, foi conduzido um estudo
comparativo com a ferramenta mais difundida na área (i.e.,
*FinBERT-PT-BR* [@santos2023finbert]). A avaliação foi realizada com o
mesmo *dataset* e no mesmo ambiente computacional descritos na
Seção [3.4](#subsec:pipeline-experimental){reference-type="ref"
reference="subsec:pipeline-experimental"}.   Diferentemente dos modelos baseados em API, o *FinBERT-PT-BR*
foi executado localmente, por se
tratar de um modelo disponibilizado pela biblioteca *Hugging Face*, o
que elimina custos e latências associadas a requisições externas. Nessas
condições, o modelo levou aproximadamente 18,5 segundos para classificar
628 notícias, o que corresponde a um tempo médio de cerca de 0,03
segundos por instância. Ressalta-se que o *FinBERT-PT-BR* não permite a
parametrização explícita do domínio de investimento, pois realiza a
classificação de sentimento sob uma perspectiva geral.

Os resultados apresentados na
Tabela [\[tab:gpt-fin\]](#tab:gpt-fin){reference-type="ref"
reference="tab:gpt-fin"} indicam que *AraraFin* superou o
*FinBERT-PT-BR* em todas as métricas. Destaca-se, em especial, o
desempenho em FIIs e Renda Fixa, nos quais a *AraraFin* alcançou valores
de acurácia duas ou mais vezes superiores. Na categoria de Ações, também
foram observados ganhos consistentes, com aumento em torno de 12% na
acurácia. Esses resultados indicam que a abordagem baseada em *LLMs* com
*prompts* especializados por domínio é mais eficaz para capturar nuances
semânticas específicas do mercado financeiro do que modelos treinados de
forma genérica.

Durante os testes com o *FinBERT-PT-BR*, observou-se uma tendência dele
classificar como positivas, notícias que continham termos como
"aumentou" ou "cresceu", independentemente do contexto. Tal
comportamento resultou em interpretações equivocadas, especialmente no
caso de FIIs: por exemplo, "aumento da vacância de um imóvel", embora
seja uma notícia negativa para o contexto de FIIs, foi classificado
erroneamente como positivo. O mesmo se aplicou a notícias sobre o
aumento da taxa SELIC, que foram interpretadas como positivas, mesmo que
o impacto dependa do tipo de ativo analisado.

Nesse sentido, *AraraFin* se mostra uma ferramenta mais eficaz para o
investidor brasileiro, especialmente na análise de notícias relacionadas
às opções de investimento mais populares no país. Embora o
*FinBERT-PT-BR* seja um modelo treinado em língua portuguesa, sua
abordagem generalista no tratamento do sentimento financeiro revela
limitações importantes. *AraraFin*, por sua vez, considera as nuances
semânticas e contextuais específicas do mercado nacional, e demonstra
ser mais adequada como ferramenta de apoio à tomada de decisão.

# Conclusão

Este trabalho apresentou a *AraraFin*, uma solução baseada em LLMs para
análise de sentimentos no mercado financeiro brasileiro, com
classificação sensível ao domínio de investimento. Os resultados
demonstraram desempenho superior ao do *FinBERT-PT-BR* em todas
as modalidades, com ganhos de acurácia superiores a 100% em FIIs e Renda
Fixa, e de aproximadamente 12% em Ações. A abordagem baseada em *prompt
engineering* com segmentação por domínio mostrou-se uma alternativa
viável e economicamente eficiente em relação ao *fine-tuning*, ao
eliminar a necessidade de grandes conjuntos de dados rotulados e
viabilizar a incorporação de conhecimento de domínio diretamente nas
instruções fornecidas ao modelo.

A ferramenta contribui para preencher uma lacuna identificada na literatura, marcada
pela escassez de soluções voltadas à Análise de Sentimentos em textos
financeiros escritos em português: um domínio dinâmico e repleto de
nuances específicas. Além disso, a *AraraFin* oferece maior transparência nas classificações em relação
a ferramentas frequentemente descritas como "caixas-pretas", conforme
apontado por [@jim2024recent].
A aplicação desenvolvida evidencia as justificativas que sustentam cada
classificação, por isso promove uma maior confiabilidade. Este trabalho
disponibiliza ainda, como contribuição à comunidade, o *dataset* anotado
manualmente com 628 notícias financeiras classificadas por domínio de
investimento[^1], com o objetivo de fomentar pesquisas futuras neste campo.

De modo geral, os resultados obtidos foram satisfatórios, especialmente
pela capacidade da solução de lidar com eventos cuja carga semântica
varia conforme o contexto, o que evidencia limitações presentes em
modelos como o *FinBERT-PT-BR*. Este trabalho abre perspectivas para
desenvolvimentos futuros com amplo potencial de evolução.

Espera-se que versões futuras da ferramenta incorporem dados
multimodais, tais como áudios, vídeos e imagens, e ampliem a cobertura
analítica. O refinamento das diretrizes de anotação para o domínio de Renda Fixa constitui uma direção prioritária, com vistas a elevar a concordância entre avaliadores nesse subdomínio. Ainda assim, mesmo com concordância razoável ($\kappa = 0{,}35$), a *AraraFin* superou o *FinBERT-PT-BR* em mais de 100% nesse domínio — resultado expressivo dado que, por sua natureza, Renda Fixa é o segmento de menor volatilidade e impacto entre os analisados. Além disso, pretende-se aprimorar os *prompts* utilizados
para incluir dados históricos e indicadores macroeconômicos atualizados
dinamicamente. Essa abordagem poderá contribuir significativamente para
o desempenho e a precisão das análises. Por fim, é importante destacar
que a *AraraFin* deve ser utilizada como uma ferramenta complementar,
para suporte à análise e à previsão de movimentos do mercado financeiro,
com o objetivo de promover decisões mais embasadas e seguras.

[^1]: ***Dataset* de referência:** disponível em [[repositório anônimo
    no
    GitHub]{style="color: blue"}](https://github.com/pesquisador-anonimo/ararafin-research/blob/master/analise_sentimentos_textos_financeiros_gabarito.csv)
    (perfil ocultado para avaliação cega; na versão final será
    disponibilizado no Zenodo)

[^2]: *AraraFin Crawling*, desenvolvido para a coleta automatizada de
    notícias financeiras, disponível em [[repositório anônimo no
    GitHub]{style="color: blue"}](https://github.com/pesquisador-anonimo/ararafin-crawling)
    (perfil ocultado para avaliação cega; o repositório original será
    disponibilizado publicamente na versão final)

[^3]: Em LLMs, *tokens* representam unidades mínimas de texto, sendo o
    custo proporcional à quantidade processada.

[^4]: **Análise e geração do *dataset*:** disponível em [[repositório
    anônimo no
    GitHub]{style="color: blue"}](https://github.com/pesquisador-anonimo/ararafin-research/blob/master/Consolida%C3%A7%C3%A3o_do_Dataset_de_Refer%C3%AAncia_not%C3%ADcias_rotuladas_do_mercado_financeiro_brasileiro.ipynb)
    (perfil ocultado para avaliação cega)

[^5]: ***Prompts* utilizados:** disponíveis em [[repositório anônimo no
    GitHub]{style="color: blue"}](https://github.com/pesquisador-anonimo/ararafin-research/blob/master/prompts.md)
    (perfil ocultado para avaliação cega).

[^6]: **Tipografia *Sora*:** disponível em [[Google
    Fonts]{style="color: blue"}](https://fonts.google.com/specimen/Sora).

[^7]: ***Screenshots* da solução:** disponíveis em [[repositório anônimo
    no
    GitHub]{style="color: blue"}](https://github.com/pesquisador-anonimo/ararafin-research/tree/master/ararafin-interfaces)
    (perfil ocultado para avaliação).
