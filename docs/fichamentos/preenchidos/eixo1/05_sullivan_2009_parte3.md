# [Sullivan, 2009 — Parte 3] — Wildland Surface Fire Spread Modelling, 1990–2007. 3: Mathematical Analogues and Simulation Models

* **Título Original:** *Wildland surface fire spread modelling, 1990–2007. 3: Mathematical analogues and simulation models*
* **Referência (ABNT):** SULLIVAN, Andrew L. Wildland surface fire spread modelling, 1990–2007. 3: Mathematical analogues and simulation models. **International Journal of Wildland Fire**, v. 18, n. 4, p. 387–403, 2009. DOI: 10.1071/WF06144.
* **Eixo Temático:** Eixo 1 — Modelagem Matemática Clássica e Equações de Reação-Difusão-Advecção
* **Links Diretos:** [Preprint Completo (arXiv:0706.4130)](https://arxiv.org/pdf/0706.4130.pdf) | [DOI](https://doi.org/10.1071/WF06144) | [Artigo (ConnectSci)](https://connectsci.au/wf/article/18/4/387/23110/Wildland-surface-fire-spread-modelling-1990-2007-3)
* **Arquivo Local:** N/A (texto integral verificado via preprint arXiv `0706.4130`)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** Mesmo dispondo de um modelo local unidimensional de taxa de propagação ($R$, seja físico ou empírico), resta o desafio matemático e computacional de propagar um perímetro fechado de incêndio em **duas dimensões ($2\text{D}$)** sobre paisagens reais heterogêneas (relevo variável, mosaicos de vegetação e campos de vento variáveis no espaço e no tempo), ou alternativamente modelar a evolução espacial diretamente por abstrações matemáticas contínuas ou discretas de propagação de frentes.
* **Objetivo principal:** Revisar criticamente duas grandes classes complementares desenvolvidas entre 1990 e 2007: (1) **Modelos de Simulação Espacial** (algoritmos vetoriais e matriciais/raster que convertem modelos $1\text{D}$ preexistentes em evolução de perímetro $2\text{D}$ sobre plataformas SIG/GIS, como FARSITE, Prometheus, SiroFire e WRF-SFIRE/CAWFE) e (2) **Análogos Matemáticos** (formulações baseadas em construtos matemáticos abstratos cujo comportamento macroscópico mimetiza a expansão de uma frente — autômatos celulares, teoria da percolação, criticalidade auto-organizada, cadeias de Markov, redes neurais e equações fenomenológicas de reação-difusão/level-set).
* **Tipo de modelo (Físico, Empírico, Quase-empírico, Análogo Matemático):** **Artigo de Revisão Crítica** dedicado especificamente a **Modelos de Simulação ($2\text{D}$ Vetorial/Raster)** e **Análogos Matemáticos** (Autômatos Celulares, Percolação, Equações de Reação-Difusão Hiperbólicas/Parabólicas, Equações de Hamilton-Jacobi / Level-Set).

## 2. Formulação Matemática e Física

* **Variáveis de Estado e Domínio Espaço-Temporal:**
  Divide as representações espaciais do incêndio em $\Omega \subset \mathbb{R}^2$ em três paradigmas:
  1. **Representação Vetorial (*Lagrangiana de contorno*):** O perímetro da frente é uma curva fechada parametrizada $\Gamma(t) = \{ (x(s,t), y(s,t)) : s \in [0, L(t)] \}$ discretizada por nós interligados.
  2. **Representação Matricial / Raster Discreta (*Autômatos Celulares / Percolação*):** Grade regular $(i,j)$ onde cada célula assume estados discretos $S_{i,j}(t) \in \{\text{combustível virgem}, \text{queimando}, \text{extinto}\}$ ou fração queimada.
  3. **Representação Euleriana Contínua por Campos Escalares (*Reação-Difusão e Level-Set*):** Campo contínuo $u(x,y,t) \in [0,1]$ (densidade/probabilidade de queima ou temperatura adimensional) ou função de nível $\varphi(x,y,t)$ cuja curva de nível zero $\varphi(x,y,t) = 0$ define a frente $\Gamma(t)$.
* **Equações Governantes (EDPs / EDOs):**
  1. **Equações Diferenciais de Propagação Elíptica de Huygens — Formulação de Richards (1990, 1995), núcleo matemático do FARSITE (Finney, 1998) e Prometheus:**
  Cada ponto $(x,y)$ do perímetro com derivadas espaciais $(x_s, y_s)$ ao longo da curva gera uma *wavelet* elíptica local com semieixos $a$ (lateral), $b$ (frontal+retaguarda) e deslocamento focal $c$ (na direção do vento/declive resultante $\theta$). A envoltória externa evolui segundo o sistema de EDPs acopladas:

$$
\frac{\partial x}{\partial t} = \frac{a^2 \cos\theta\,(x_s \sin\theta + y_s \cos\theta) - b^2 \sin\theta\,(x_s \cos\theta - y_s \sin\theta)}{\sqrt{b^2(x_s \cos\theta - y_s \sin\theta)^2 + a^2(x_s \sin\theta + y_s \cos\theta)^2}} + c\sin\theta
$$

$$
\frac{\partial y}{\partial t} = \frac{-a^2 \sin\theta\,(x_s \sin\theta + y_s \cos\theta) - b^2 \cos\theta\,(x_s \cos\theta - y_s \sin\theta)}{\sqrt{b^2(x_s \cos\theta - y_s \sin\theta)^2 + a^2(x_s \sin\theta + y_s \cos\theta)^2}} + c\cos\theta
$$

  2. **Formulação Euleriana de Hamilton-Jacobi / Level-Set e Tempo de Chegada (Margerit & Sero-Guillaume, 1998; Mallet et al.):**
  Equivalente euleriana ao princípio de Huygens, livre de problemas topológicos de cruzamento de laços (*loop clipping*):

$$
\frac{\partial \varphi}{\partial t} + R(\mathbf{x}, t, \hat{\mathbf{n}}) \, \|\nabla \varphi\| = 0, \qquad \hat{\mathbf{n}} = \frac{\nabla \varphi}{\|\nabla \varphi\|}
$$

  No caso estacionário monotônico ($R > 0$), reduz-se à equação Eikonal $\|\nabla T_{\text{chegada}}(x,y)\| = \frac{1}{R(x,y,\hat{\mathbf{n}})}$.

  3. **Análogos de Reação-Difusão Parabólicos e Hiperbólicos (ex.: Fisher-KPP e Méndez & Llebot, 1997):**
  Enquanto a equação parabólica clássica $\partial_t u = D\nabla^2 u + f(u)$ possui velocidade de propagação de perturbações infinita nas caudas exponenciais (embora frente viajante com velocidade finita $c^* = 2\sqrt{Df'(0)}$), Méndez & Llebot (1997) introduzem um tempo de relaxação térmico $\tau$ (lei de Cattaneo) gerando a **equação de reação-difusão hiperbólica** (telegrafista não linear):

$$
\tau \frac{\partial^2 u}{\partial t^2} + \left(1 - \tau \frac{df}{du}\right)\frac{\partial u}{\partial t} = D \nabla^2 u + f(u)
$$

  cuja velocidade assintótica de frente fica estritamente limitada superiormente por $c_{\text{hip}} = \frac{2\sqrt{Dr}}{1 + \tau r} < \sqrt{D/\tau}$.

* **Termos de Difusão, Advecção (Vento/Declive) e Reação (Combustão):**
  * Nos simuladores de Huygens (Richards/FARSITE), a difusão isotrópica e a advecção direcional são codificadas geometricamente nos parâmetros $(a, b, c, \theta)$ da elipse geradora em cada nó do perímetro.
  * Nos autômatos celulares (ex.: Karafyllidis & Thanailakis, 1997; Berjak & Hearne, 2002), a difusão corresponde às regras de transição entre vizinhos de von Neumann (4 vizinhos) ou Moore (8 vizinhos — que sofrem distorção octogonal na grade se não corrigidos), e o vento/relevo entram como matrizes de pesos direcionais nas probabilidades de ignição.
  * Nos análogos de reação-difusão, a difusão $\nabla^2 u$ suaviza e avança continuamente a frente, enquanto $f(u)$ (logístico tipo KPP ou biestável com limiar de ignição tipo Nagumo/Zeldovich) sustenta a transição $u: 0 \to 1$.
* **Condições Iniciais e de Contorno:**
  * Polígono, ponto ou linha de ignição inicial georreferenciada sobre camadas GIS (modelo digital de elevação — MDE, mapa de combustível, grade meteorológica); barreiras incombustíveis (rios, estradas, aceiros) atuam como regiões onde $R = 0$ (ou condição de contorno de fluxo nulo / reação nula $r = 0$).
* **Hipóteses Simplificadoras:**
  * No princípio de Huygens: cada ponto do perímetro atua como fonte independente sem interação convectiva mútua com segmentos adjacentes durante $\Delta t$.
  * Nos análogos contínuos de reação-difusão: assume-se que a propagação do incêndio é um **processo espacialmente contínuo e local**, omitindo processos descontínuos de longo alcance como lançamento de fagulhas (*spotting* / *firebrands*), a menos que acoplados a termos estocásticos não locais.

## 3. Parâmetros Físicos e Escalas

* **Parâmetros do Combustível (umidade, densidade, carga):**
  * Nos simuladores GIS (FARSITE, SiroFire, Prometheus), são lidos célula a célula de mapas temáticos rasterizados ou vetoriais (modelos de combustível de Rothermel/Scott-Burgan, cobertura de copa, altura da base da copa). Nos análogos de percolação (ex.: Favier, 2004), reduzem-se a dois tempos característicos macroscópicos: *ignitabilidade do meio* (tempo até ignição) e *combustibilidade do sítio* (duração da queima), que definem limiares críticos de transição de fase (fogo que se extingue vs. fogo que percola indefinidamente).
* **Parâmetros Ambientais e Dinâmicos ($D$, $r$, $v$):**
  * Nos análogos matemáticos e redes neurais (Sullivan já cita tentativas pioneiras de *Artificial Neural Networks* por McCormick et al., 1999, p. 17!), os parâmetros dinâmicos são ajustados diretamente aos padrões observados de propagação espacial, funcionando como descritores fenomenológicos macroscópicos em escala de paisagem ($10^1\text{–}10^4\text{ m}$).
* **Adimensionalização e Análise de Velocidade de Frente:**
  * Compara representação vetorial vs. raster (French, 1992 — p. 18): métodos **vetoriais** preservam a curvatura suave e propagação fora dos eixos da grade sem viés geométrico de malha, mas exigem algoritmos caros e delicados para remover auto-interseções e fusão de ilhas não queimadas (*crossover/loop clipping*); métodos **raster/eulerianos** lidam naturalmente com mudanças topológicas (fusão de frentes, ilhas) e com a heterogeneidade pixel a pixel de imagens de sensoriamento remoto/GIS!

## 4. Resolução Numérica / Analítica e Validação

* **Método de Solução (Diferenças Finitas, Volumes Finitos, Analítico):**
  * Sistemas de EDOs/EDPs lagrangianos (Richards/FARSITE com integração preditor-corretor e reamostragem de vértices); caminhos mínimos em grafos / *Minimum Travel Time* (Finney, 2002); autômatos celulares síncronos ou eventos discretos (DEVS); e diferenças finitas / *level-set* em grades eulerianas acopladas (como Clark et al., 2004 — CAWFE, acoplando modelo atmosférico $3\text{D}$ mesoescala com rastreamento submalha da frente).
* **Assimilação de Dados (se aplicável):**
  * Ressalta na conclusão (p. 19) que a precisão de qualquer simulador é estritamente limitada pela incerteza dos dados espaciais de entrada e defende que **quantificar a faixa de erros esperada nas entradas e na própria previsão** é muito mais útil e eficiente operacionalmente do que buscar precisão determinística ilusória.
* **Cenários de Teste / Dados Experimentais:**
  * Testes geométricos canônicos de validação de frente (expansão elíptica uniforme, refração de frente em fronteira entre dois combustíveis, contornamento de obstáculos — Knight & Coleman, 1993; Richards, 1995) e reconstruções retrospectivas de grandes incêndios florestais em SIG.

## 5. Resultados e Limitações

* **Comportamento Qualitativo e Quantitativo:**
  * Mostra que análogos matemáticos e modelos eulerianos em grade rodam muito mais rápido que o tempo real e se integram diretamente a dados matriciais (imagens/GIS), enquanto redes neurais puramente orientadas por dados (McCormick et al., 1999) exigem bases de dados massivas e completas e sofrem para generalizar fora delas.
* **Pontos Fortes:**
  * Sintetiza com clareza cirúrgica as vantagens e armadilhas de representar o fogo em grade contínua/raster (natural para imagens e fusão topológica de frentes) versus polígonos vetoriais (FARSITE).
  * Posiciona exatamente **onde a equação Fisher-KPP e sistemas de reação-difusão se enquadram na ciência do fogo**: como modelos contínuos fenomenológicos/quase-físicos rápidos e matematicamente tratáveis, desde que cientes de suas hipóteses de continuidade espacial.
* **Limitações (custo computacional, perda de generalização, estado estacionário):**
  * Autômatos celulares simples sofrem com anisotropia artificial da grade quadrada/hexagonal (frentes quadradas ou octogonais em vez de circulares/elípticas).
  * Modelos de reação-difusão pura tratam o fogo como processo estritamente contínuo e local, não capturando *spotting* (fagulhas saltando barreiras) nem a coluna convectiva não local sem termos adicionais.

## 6. Citações Diretas Úteis

> "Other approaches, such as reaction-diffusion models, have had a more physical basis to the modelling of fire spread but their application to fire assumes that fire behaviour is essentially a spatially continuous process that does not include any discontinuous processes such as spotting." (pp. 18–19 do preprint / p. 399 IJWF)

> "Other mathematical methods that have been used to model the spread of wildland fires include artificial neural networks (McCormick et al., 1999)... Weightings can be non-linear but necessarily needs a large dataset on which to learn and assumes that the dataset is complete and comprehensive." (p. 17 do preprint / p. 398 IJWF)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Justificativa` | `[x] Etapa 2` | `[x] Etapa 5`
* **O que aproveitar na formulação:**
  * **Ponte conceitual perfeita do projeto de PIBIC:** Sullivan aponta simultaneamente (1) que *redes neurais puras* exigem datasets gigantescos e completos (p. 17), (2) que *representações em grade/campo contínuo* se alinham perfeitamente a imagens e lidam naturalmente com topologias complexas de frentes sem *loop clipping*, e (3) que *quantificar erros e incertezas* é prioritário (p. 19). As **PINNs com termos estocásticos** propostas no `pre_projeto.md` unem exatamente a representação contínua livre de malha $u(x,y,t)$ com leis de reação-difusão-advecção, eliminando a necessidade de datasets gigantescos!
  * Alerta sobre **limites explícitos do escopo do projeto (Seção 2 e Etapa 5):** devemos declarar claramente no relatório de IC que o modelo contínuo Fisher-KPP / Reação-Difusão-Advecção modela a propagação contínua da frente superficial, não contemplando saltos descontínuos por fagulhas (*spotting*) a longa distância (embora ruído estocástico local $\sigma\eta(x,y,t)$ represente flutuações turbulentas de pequena escala).
* **Adaptações necessárias:**
  * Diferentemente de autômatos celulares que sofrem distorção octogonal na grade de pixels da imagem, a PINN recebe coordenadas contínuas $(x,y,t) \in \mathbb{R}^3$ e calcula o Laplaciano isotrópico exato $\nabla^2 u = u_{xx} + u_{yy}$ por diferenciação automática, preservando simetria rotacional perfeita sem viés de grade!
* **Próximos passos:**
  * [ ] Destacar no relatório da IC a vantagem geométrica da formulação contínua *mesh-free* da PINN (isotropia exata do Laplaciano $\nabla^2 u$ e fusão natural de múltiplas frentes) frente a autômatos celulares em grade e algoritmos vetoriais de Huygens.
