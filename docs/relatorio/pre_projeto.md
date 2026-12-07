**INSTITUIÇÃO:** ______________________________________________  
**PROGRAMA DE INICIAÇÃO CIENTÍFICA**  
**PROJETO DE PESQUISA**

# MODELAGEM DE INCÊNDIOS FLORESTAIS VIA REDES NEURAIS INFORMADAS POR FÍSICA

* **Aluno(a):** ______________________________________________
* **Orientador(a):** __________________________________________
* **Curso/Departamento:** ____________________________________

**LOCAL**  
**2026**

---

## PROJETO DE PESQUISA - INICIAÇÃO CIENTÍFICA
### REDES NEURAIS INFORMADAS POR FÍSICA PARA MODELAGEM DA PROPAGAÇÃO DE INCÊNDIOS EM FLORESTAS

| Campo | Descrição |
| :--- | :--- |
| **Área** | Matemática aplicada, física computacional e inteligência artificial |
| **Linha de pesquisa** | Modelagem matemática, redes neurais informadas por física e visão computacional |
| **Natureza** | Projeto de iniciação científica |
| **Palavras-chave** | PINNs; incêndios florestais; equação Fisher-KPP; sistemas estocásticos; imagens temporais |

---

## 1. PROBLEMA E OBJETIVOS

Um relevante problema que aflige boa parte da população do planeta é o incêndio nas florestas. Quando o fogo se propaga através da vegetação nativa de forma não controlada, estragos irreparáveis são provocados tanto na fauna como na flora da região. Além disso, outros prejuízos, tanto de caráter ambiental como social, são flagrantes, como por exemplo, o aumento na poluição do ar e consequente ameaça à saúde das populações vizinhas das florestas. Nos últimos anos, este problema tem se agravado, em decorrência, principalmente, do aquecimento global. Isso foi percebido nos grandes incêndios florestais ocorridos no Brasil em 2022. Em algumas regiões do país, sobretudo nas áreas com maior período de estiagem, como grande parte do cerrado, incluindo o Distrito Federal, o tempo seco ocasiona incêndios ainda mais intensos que no restante do país. Assim, no período de seca, as autoridades responsáveis pela prevenção e combate aos incêndios, como o Corpo de Bombeiros, Defesa Civil, dentre outras, ficam bastante sobrecarregadas e enfrentam dificuldades. Por essa razão, ações que contribuam com a redução das queimadas ou do impacto que elas causam na sociedade são muito bem-vindas.

Dentre as ações mitigadoras dos prejuízos provocados pelas queimadas florestais, os estudos teóricos merecem destaque. Por meio deles, é possível traçar estimativas importantes acerca da propagação do fogo, e assim, mapear as ações de prevenção e controle. Nessa perspectiva, há uma gama de trabalhos científicos que se propõem a atacar tal problemática, dentre os quais podemos citar alguns, quais sejam: estudos empíricos que abordam a química da combustão e os elementos das florestas que influenciam na taxa de propagação do fogo; abordagens estocásticas; análises fenomenológicas fomentadas a partir de equações diferenciais que regem a dinâmica de propagação do incêndio. Ainda nessa perspectiva, sabe-se que o avanço de incêndios em florestas envolve processos acoplados de transferência de calor, consumo de combustível vegetal, ação do vento, umidade, relevo e turbulência atmosférica. Dessa forma, modelos puramente empíricos podem ser rápidos, mas tendem a perder capacidade de generalização quando aplicados a cenários ambientais diferentes daqueles usados em sua calibração. Por outro lado, modelos físicos completos podem exigir grande custo computacional e informações de entrada nem sempre disponíveis em situações reais. 

Nesse caminho, o problema central desta pesquisa é investigar como redes neurais informadas por física podem aprender a evolução espaço-temporal da frente de fogo em florestas a partir de dados provenientes de bancos de imagens, sem abandonar restrições matemáticas fundamentais representadas por equações diferenciais parciais, sistemas não lineares e termos estocásticos. Assim, a questão norteadora é: **em que medida uma rede neural informada por física, treinada com imagens temporais de incêndios florestais e regularizada por modelos do tipo Fisher-KPP, equações de reação-difusão-advecção e sistemas estocásticos, consegue representar e prever a propagação do fogo com consistência física e erro controlado?**

Com isso, o **objetivo geral** é desenvolver e avaliar um protótipo computacional baseado em *Physics-Informed Neural Networks* (PINNs) para modelar a propagação de incêndios florestais em sequências de imagens, combinando dados observacionais e conhecimento físico-matemático.

Os **objetivos específicos** são:
* Estudar modelos matemáticos clássicos de propagação, incluindo a equação Fisher-KPP, modelos de reação-difusão, sistemas de equações diferenciais não lineares e formulações estocásticas;
* Construir uma base de dados com sequências de imagens e vídeos de fogo, fumaça e frentes de propagação em ambientes florestais;
* Extrair máscaras ou campos escalares associados à intensidade do fogo e à posição da frente de chama;
* Implementar uma rede neural informada por física que minimize simultaneamente o erro de ajuste aos dados e o resíduo das equações diferenciais;
* Comparar o desempenho do modelo proposto com uma rede neural puramente orientada por dados;
* Avaliar métricas como erro de previsão da frente de fogo, interseção sobre união, erro médio quadrático e coerência física;
* Analisar a influência de parâmetros como difusão efetiva, taxa de reação, vento, umidade e incerteza estocástica.

---

## 2. JUSTIFICATIVA

Incêndios florestais representam ameaça ambiental, social e econômica, pois afetam biodiversidade, qualidade do ar, disponibilidade hídrica, infraestrutura e segurança de comunidades humanas. A previsão da propagação do fogo é uma tarefa complexa porque o fenômeno depende de interações não lineares entre combustível, topografia, meteorologia e processos turbulentos. Modelos de referência, como o modelo de Rothermel e suas extensões, demonstram a importância de parâmetros físicos para estimar taxa de espalhamento e intensidade do fogo (ROTHERMEL, 1972; SULLIVAN, 2009).

Nesse cenário, métodos de inteligência artificial oferecem alta capacidade de extração de padrões em imagens, mas podem gerar previsões fisicamente inconsistentes quando não são restringidos por leis de conservação ou por modelos diferenciais. As redes neurais informadas por física constituem uma alternativa promissora, pois incorporam diretamente equações diferenciais à função de perda do treinamento, combinando dados observacionais, condições iniciais, condições de contorno e leis físicas (RAISSI; PERDIKARIS; KARNIADAKIS, 2019; KARNIADAKIS et al., 2021).

A equação Fisher-KPP é relevante por descrever fenômenos de propagação de frentes em meios reativos e difusivos, sendo uma aproximação útil para estudar a expansão de uma região queimada ou de alta intensidade térmica (FISHER, 1937; KOLMOGOROV; PETROVSKY; PISKUNOV, 1937). Já os sistemas de equações diferenciais não lineares permitem representar acoplamentos entre intensidade do fogo, combustível disponível, umidade e velocidade de propagação. A introdução de termos estocásticos é importante porque imagens reais possuem ruído, o ambiente florestal é heterogêneo e variáveis como vento e umidade podem flutuar no tempo.

O uso de bancos de imagens e vídeos, como sequências captadas por câmeras fixas, drones e sensores térmicos, permitirá treinar e validar o modelo em dados visuais com evolução temporal. Bases como FLAME, HPWREN FIgLib, conjuntos de imagens para visão computacional em incêndios e bases UAV recentes fornecem material útil para extração de frentes, máscaras e indicadores visuais de fogo ou fumaça (SHAMSOSHOARA et al., 2021; TOULOUSE et al., 2017; PESONEN et al., 2025; HPWREN, 2024). Assim, o projeto poderá produzir um protótipo de baixo custo computacional para estudos exploratórios de previsão de frentes de incêndio, sem a pretensão de substituir sistemas operacionais especializados. O principal ganho científico esperado é demonstrar como a combinação entre modelos diferenciais e redes neurais pode melhorar a robustez, a interpretabilidade e a consistência física de previsões baseadas em imagens.

---

## 3. METODOLOGIA

A pesquisa será conduzida em cinco etapas integradas:

1. **Revisão Bibliográfica:** Na primeira etapa será realizada uma revisão bibliográfica sobre modelos matemáticos de propagação de incêndios, redes neurais informadas por física, equações de reação-difusão, modelos estocásticos e métodos de segmentação de imagens. O estudante deverá organizar fichamentos dos principais artigos e identificar quais variáveis físicas podem ser extraídas ou estimadas a partir de imagens.
2. **Formulação do Modelo Matemático:** Na segunda etapa será formulado o modelo matemático de referência. Como ponto de partida, será considerada uma variável escalar $u(x,y,t)$, normalizada entre $0$ e $1$, representando a intensidade de fogo, a probabilidade de queima ou a fração local queimada. Um modelo mínimo será dado pela equação Fisher-KPP bidimensional:

$$\frac{\partial u}{\partial t} = D\nabla^2 u + r u(1-u)$$

em que $D$ representa uma difusão efetiva da frente de fogo e $r$ representa uma taxa de crescimento ou reação. Em seguida, serão analisadas extensões com advecção pelo vento e consumo de combustível, do tipo:

$$\frac{\partial u}{\partial t} + \mathbf{v}\cdot\nabla u = \nabla\cdot(D\nabla u) + R(u,F,M) + \sigma \eta(x,y,t)$$

onde $\mathbf{v}$ é o campo efetivo de vento, $F$ representa combustível, $M$ representa umidade, $R$ é um termo reativo não linear e $\eta(x,y,t)$ modela flutuações estocásticas.
3. **Preparação da Base de Dados:** Na terceira etapa será preparada a base de dados. Serão selecionadas sequências de imagens e vídeos de incêndios florestais, queimadas controladas e cenas com fumaça e chama. As imagens serão convertidas em quadros temporais, redimensionadas, normalizadas e, quando possível, associadas a máscaras de fogo ou fumaça. Para isso, poderão ser usados limiares em imagens térmicas, técnicas de segmentação supervisionada ou modelos auxiliares de visão computacional. Cada amostra será organizada como um conjunto de pontos $(x,y,t,u)$, permitindo o treinamento da rede neural em domínio espaço-temporal.
4. **Implementação da PINN:** Na quarta etapa será implementada a rede neural informada por física. A rede receberá como entrada as coordenadas espaciais e temporais, além de variáveis auxiliares quando disponíveis, e retornará uma estimativa de $u(x,y,t)$. A função de perda será composta por quatro parcelas: erro em relação aos dados de imagem; resíduo da equação diferencial calculado por diferenciação automática; penalização de condições iniciais e de contorno; e regularização dos parâmetros físicos. A forma geral será:

$$\mathcal{L} = \mathcal{L}_{\text{dados}} + \lambda_{\text{pde}} \mathcal{L}_{\text{pde}} + \lambda_{\text{ic}} \mathcal{L}_{\text{ic}} + \lambda_{\text{bc}} \mathcal{L}_{\text{bc}}$$

Serão avaliadas arquiteturas perceptron multicamadas, funções de ativação suaves e, se necessário, redes convolucionais para extração prévia de características visuais.
5. **Testes e Validação:** Na quinta etapa serão realizados os testes e a validação. O conjunto de dados será separado em treinamento, validação e teste, evitando que quadros muito semelhantes do mesmo vídeo contaminem diferentes partições. O modelo será comparado com uma rede neural convencional sem termo físico na função de perda. As métricas incluirão erro médio quadrático, erro de chegada da frente de fogo, interseção sobre união entre máscaras previstas e observadas, estabilidade temporal da frente prevista e tamanho do resíduo físico. Também serão realizados testes de sensibilidade para verificar como variações em $D$, $r$, $\mathbf{v}$ e $\sigma$ afetam a propagação estimada.

Como produto final, espera-se obter um código computacional, gráficos da evolução temporal prevista, comparação entre dados reais e simulações, e um relatório técnico-científico discutindo limites, potencialidades e possibilidades de continuidade do modelo.

O cronograma sintético proposto para doze meses de iniciação científica é apresentado a seguir.

**Tabela 1 - Cronograma sintético de execução**

| Etapa | Atividade | Período |
| :--- | :--- | :--- |
| 1 | Revisão bibliográfica e fichamentos | Meses 1-2 |
| 2 | Formulação dos modelos KPP, reação-difusão-advecção e estocásticos | Meses 2-4 |
| 3 | Coleta, organização e pré-processamento das imagens | Meses 3-6 |
| 4 | Implementação e treinamento da PINN | Meses 5-8 |
| 5 | Validação, comparação com modelos de referência e análise de sensibilidade | Meses 8-10 |
| 6 | Elaboração de relatório, gráficos e apresentação dos resultados | Meses 11-12 |

---

## 4. REFERÊNCIAS

* ANDREWS, P. L. **The Rothermel surface fire spread model and associated developments: a comprehensive explanation**. Fort Collins: USDA Forest Service, 2018. General Technical Report RMRS-GTR-371.
* DABROWSKI, J. J. et al. **Bayesian Physics Informed Neural Networks for Data Assimilation and Spatio-Temporal Modelling of Wildfires**. arXiv, 2022.
* FISHER, R. A. The wave of advance of advantageous genes. **Annals of Eugenics**, v. 7, n. 4, p. 355-369, 1937.
* KARNIADAKIS, G. E. et al. Physics-informed machine learning. **Nature Reviews Physics**, v. 3, n. 6, p. 422-440, 2021. DOI: 10.1038/s42254-021-00314-5.
* KOLMOGOROV, A.; PETROVSKY, I.; PISKUNOV, N. Étude de l'équation de la diffusion avec croissance de la quantité de matière et son application à un problème biologique. **Bulletin de l'Université d'État de Moscou**, v. 1, p. 1-25, 1937.
* ØKSENDAL, B. **Stochastic Differential Equations: An Introduction with Applications**. 6. ed. Berlin: Springer, 2003.
* PESONEN, J. et al. Boreal Forest Fire: UAV-collected Wildfire Detection and Smoke Segmentation Dataset. **Scientific Data**, v. 12, n. 1, art. 1419, 2025. DOI: 10.1038/s41597-025-05634-0.
* RAISSI, M.; PERDIKARIS, P.; KARNIADAKIS, G. E. Physics-informed neural networks: a deep learning framework. **Journal of Computational Physics**, v. 378, p. 686-707, 2019. DOI: 10.1016/j.jcp.2018.10.045.
* ROTHERMEL, R. C. **A mathematical model for predicting fire spread in wildland fuels**. Ogden: USDA Forest Service, 1972. Research Paper INT-115.
* SHAMSOSHOARA, A. et al. Aerial imagery pile burn detection using deep learning: The FLAME dataset. **Computer Networks**, v. 193, art. 108001, 2021. DOI: 10.1016/j.comnet.2021.108001.
* SULLIVAN, A. L. Wildland surface fire spread modelling, 1990-2007. **International Journal of Wildland Fire**, v. 18, n. 4, p. 349-368, 2009.
* TOULOUSE, T. et al. Computer vision for wildfire research: an evolving image dataset for processing and analysis. **Fire Safety Journal**, v. 92, p. 188-194, 2017. DOI: 10.1016/j.firesaf.2017.06.012.
* VOGIATZOGLOU, K. et al. **Physics-informed neural networks for parameter learning of wildfire spreading**. arXiv, 2024.
* HPWREN. **Fire Ignition image Library (FIgLib)**. San Diego: University of California San Diego, 2024. Disponível em: https://hpwren.ucsd.edu/HPWREN-FIgLib/. Acesso em: 24 jun. 2026.
