# [Dabrowski et al., 2023] — Bayesian Physics Informed Neural Networks for Data Assimilation and Spatio-Temporal Modelling of Wildfires

* **Título Original:** *Bayesian Physics Informed Neural Networks for Data Assimilation and Spatio-Temporal Modelling of Wildfires*
* **Referência (ABNT):** DABROWSKI, Joel Janek; PAGENDAM, Daniel Edward; HILTON, James; SANDERSON, Conrad; MACKINLAY, Daniel; HUSTON, Carolyn; BOLT, Andrew; KUHNERT, Petra. Bayesian Physics Informed Neural Networks for Data Assimilation and Spatio-Temporal Modelling of Wildfires. **Spatial Statistics**, v. 55, art. 100746, 2023. DOI: 10.1016/j.spasta.2023.100746.
* **Eixo Temático:** Eixo 3 — Modelagem Estocástica e Quantificação de Incerteza
* **Links Diretos:** [Preprint Completo (arXiv:2212.00970)](https://arxiv.org/abs/2212.00970) | [PDF Direto](https://arxiv.org/pdf/2212.00970.pdf) | [DOI](https://doi.org/10.1016/j.spasta.2023.100746) | [Código Oficial (GitHub)](https://github.com/jjdabr/BPINN-Wildfire)
* **Arquivo Local:** N/A (texto integral de 35 páginas verificado via `arXiv:2212.00970v2`)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** Solvers operacionais modernos de propagação de incêndios florestais (como SPARK na Austrália e WRF-SFIRE nos EUA) utilizam o **Método de Level-Set** para evoluir o perímetro da chama em $2\text{D}$. Contudo, o método numérico clássico de *level-set* exige malhas finas, esquemas *upwind* hiperbólicos complexos, etapas periódicas de **reinicialização** (que deslocam artificialmente a frente) e, crucialmente, **não oferece suporte nativo nem para assimilação direta de observações esparsas da frente nem para quantificação de incerteza**. Por sua vez, PINNs determinísticas padrão falham severamente ao resolver a equação de *level-set* quando ocorrem mudanças bruscas na direção do vento, colapsando para soluções degeneradas que violam a continuidade temporal.
* **Fonte de Incerteza Tratada:** `[ ] Aleatória (Ruído nos dados / Forçamento)` | `[ ] Epistêmica (Modelo / Parâmetros)` | `[x] Ambas` *(combina incerteza epistêmica nos pesos da rede neural via distribuição posterior Bayesiana $q_\phi(\theta)$ com incerteza observacional/aleatória nas variâncias de verossimilhança $\sigma_i^2, \sigma_p^2, \sigma_f^2, \sigma_o^2$ das condições iniciais e observações assimiladas da frente)*.
* **Contribuição-chave:** Desenvolve uma **Bayesian PINN (B-PINN)** para propagação espaço-temporal de frentes de incêndio florestal via equação de Hamilton-Jacobi / *Level-Set* acoplada ao modelo de taxa de propagação de Rothermel, introduzindo duas inovações fundamentais na função de verossimilhança: (1) uma **Verossimilhança Preditiva de Continuidade Temporal (*Forecast Likelihood*)** que impede o colapso da PINN sob mudanças abruptas de vento, e (2) uma **Verossimilhança de Assimilação de Dados (*Observation Likelihood*)** que atrai a curva de nível zero $\Gamma_t = \{u=0\}$ para observações esparsas de campo/satélite/drones, gerando envelopes preditivos calibrados ($95\%$ PPI) validados em incêndios reais australianos!

## 2. Formulação Estocástica / Bayesiana

* **EDP Estocástica (SPDE) ou Modelo Probabilístico:**
  A frente de fogo bidimensional $\Gamma_t = \{ (x,y) \in \mathbb{R}^2 \mid u(t, x, y) = 0 \}$ é representada implicitamente pela curva de nível zero de uma função superfície auxiliar $u(t, x, y)$ (*signed distance function*: $u < 0$ na área queimada interna, $u = 0$ na frente ativa, $u > 0$ na área externa não queimada), governada pela **Equação de Level-Set Advectiva** (Equações 1–8, pp. 5–6):

$$
\frac{\partial u}{\partial t} + \mathbf{C}(t, x, y) \cdot \nabla u = 0, \qquad \mathbf{C} = s\,\hat{\mathbf{n}} + \mathbf{W}, \qquad \hat{\mathbf{n}} = \frac{\nabla u}{\|\nabla u\|}
$$

  que se expande na EDP não linear de Hamilton-Jacobi:

$$
f(t, x, y, s, w_x, w_y; \theta) := \frac{\partial u_\theta}{\partial t} + s \, \|\nabla u_\theta\| + \mathbf{W}_+ \cdot \nabla u_\theta = 0
$$

  onde $s(t,x,y) \ge 0$ é a taxa endógena normal de propagação (combustível/topografia segundo Rothermel) e $\mathbf{W} = [w_x, w_y]^\top$ é o campo vetorial exógeno de vento, truncado fisicamente por $\mathbf{W}_+ \cdot \hat{\mathbf{n}} = \max(\mathbf{W}\cdot\hat{\mathbf{n}}, 0)$ (Eq. 8) para impedir que o vento faça a frente queimada retroceder sobre si mesma (*backtracking* não físico)!

* **Modelagem do Termo Estocástico ($\sigma \eta(x,y,t)$) ou Ruído Observacional:**
  Em vez de injetar ruído branco aditivo direto na EDP, formula um **modelo hierárquico probabilístico Bayesiano empírico** sobre quatro conjuntos de dados/restrições $\mathcal{D} = \{\mathcal{D}_i, \mathcal{D}_p, \mathcal{D}_f, \mathcal{D}_o\}$, assumindo erros gaussianos independentes com desvios-padrão específicos $(\sigma_i, \sigma_p, \sigma_f, \sigma_o)$:
  1. **Ruído na Condição Inicial ($\mathcal{D}_i$, desvio $\sigma_i$):** $\tilde{u}(0, x_k, y_k) - u_0(x_k, y_k) \sim \mathcal{N}(0, \sigma_i^2)$;
  2. **Tolerância/Incerteza do Resíduo Físico da EDP ($\mathcal{D}_p$, desvio $\sigma_p$):** $f(t_k, x_k, y_k; \theta) \sim \mathcal{N}(0, \sigma_p^2)$ (com $\sigma_p > \sigma_i$ para evitar que a rede ignore a condição inicial);
  3. **Incerteza de Continuidade Temporal / Forecast ($\mathcal{D}_f$, desvio $\sigma_f$):** $\tilde{u}^{(k)} - \hat{u}_{\text{Euler}}^{(k)} \sim \mathcal{N}(0, \sigma_f^2)$, onde $\hat{u}_{\text{Euler}}^{(k)} = \tilde{u}^{(k-1)} - \Delta t \, (\mathbf{C}\cdot\hat{\mathbf{n}})\|\nabla \tilde{u}^{(k-1)}\|$ é uma projeção de Euler de 1 passo a partir de $t - \Delta t$ gerada *on-the-fly* durante o treino;
  4. **Ruído nas Observações Assimiladas da Frente ($\mathcal{D}_o$, desvio $\sigma_o$):** Nos pontos $(t_o^{(k)}, x_o^{(k)}, y_o^{(k)})$ onde sensores, bombeiros, satélites ou drones detectaram a frente ativa, o valor verdadeiro da função de nível é *zero*, logo $\tilde{u}(t_o^{(k)}, x_o^{(k)}, y_o^{(k)}) - 0 \sim \mathcal{N}(0, \sigma_o^2)$!

* **Distribuições a Priori e Verossimilhança (se Bayesiano):**
  * **Priori sobre os pesos da rede $p(\theta)$:** Gaussiana isotrópica independente centrada em zero $\theta \sim \mathcal{N}(\mathbf{0}, \sigma_{\text{prior}}^2 \mathbf{I})$.
  * **Verossimilhança Conjunta Fatorada (Eqs. 30–37, pp. 11–15):**

$$
p(\mathcal{D} \mid \theta) = p(\mathcal{D}_i \mid \theta) \, p(\mathcal{D}_p \mid \theta) \, p(\mathcal{D}_f \mid \theta) \, p(\mathcal{D}_o \mid \theta)
$$

  Notavelmente, os inversos das variâncias $\frac{1}{2\sigma_m^2}$ no logaritmo da verossimilhança desempenham exatamente o papel estatístico fundamentado dos **pesos de balanceamento $\lambda_{\text{ic}}, \lambda_{\text{pde}}, \lambda_{\text{forecast}}, \lambda_{\text{dados}}$** da PINN determinística!

## 3. Método de Inferência e Quantificação de Incerteza

* **Técnica Utilizada (HMC, Variational Inference, SVGD, MC Dropout, Ensemble, PCE):**
  * **Inferência Variacional (*Variational Inference* — VI) via *Bayes-by-Backprop*** (Blundell et al., 2015) com aproximação *mean-field* Gaussiana diagonal $q_\phi(\theta) = \prod_j \mathcal{N}(\theta_j \mid \mu_j, \sigma_j^2)$, onde $\phi = \{(\mu_j, \rho_j)\}$ duplica apenas por um fator $2\times$ o número de parâmetros treináveis da PINN. Na predição, extraem-se $N_{\text{MC}} = 100$ amostras Monte Carlo $\theta^{(m)} \sim q_\phi(\theta)$ para gerar um feixe de 100 isócronas $\Gamma_t^{(m)}$ e calcular o **Intervalo Preditivo Posterior de $95\%$ ($95\%$ PPI)**.
* **Arquitetura da Rede e Função Objetivo / ELBO:**
  * **Arquitetura:** MLP com entradas $(t, x, y)$ (e opcionalmente variáveis exógenas $s, w_x, w_y$), camadas ocultas densas com ativação suave $\tanh$ (ex.: 3 a 4 camadas ocultas com 32–64 neurônios), prevendo escalar $\tilde{u}(t,x,y)$ sem necessidade alguma do passo numérico destrutivo de *reinicialização* da função distância!
  * **Função Objetivo — Minimização da Energia Livre Variacional / Negativo do ELBO (Eq. 39, p. 15):**

$$
\mathcal{L}_{\text{ELBO}}(\phi) = \text{KL}\!\left[ q_\phi(\theta) \,\|\, p(\theta) \right] - \mathbb{E}_{q_\phi(\theta)}\!\left[ \ln p(\mathcal{D}_i \mid \theta) + \ln p(\mathcal{D}_p \mid \theta) + \ln p(\mathcal{D}_f \mid \theta) + \ln p(\mathcal{D}_o \mid \theta) \right]
$$

* **Assimilação de Dados Espaço-Temporais (se aplicável):**
  * Extremamente elegante e flexível (Seção 3.2.6, p. 15): as observações $\mathcal{D}_o$ **não precisam cobrir todo o perímetro nem todos os instantes de tempo**! Um único ponto GPS reportado por uma brigada em $t_1$ e um arco parcial de frente segmentado em imagem aérea em $t_2$ entram diretamente em $\ln p(\mathcal{D}_o \mid \theta) = -\sum_{k=1}^{N_o} \frac{\tilde{u}(t_o^{(k)}, x_o^{(k)}, y_o^{(k)})^2}{2\sigma_o^2} + \text{const}$, deformando fisicamente toda a evolução espaço-temporal da frente para passar pelas observações!

## 4. Avaliação Experimental e Calibração

* **Níveis de Ruído e Esparsidade Testados:**
  * Busca em grade logarítmica para variâncias de verossimilhança em $[(2\pi\cdot 10^4)^{-1}, (2\pi)^{-1}]$; testado em 2 cenários sintéticos complexos (mudança abrupta de $90^\circ/180^\circ$ no vento + 1 a 3 obstáculos incombustíveis quadrados e velocidade espacialmente variável) e **2 incêndios reais em pastagens australianas do CSIRO** (experimentos clássicos de Cheney et al., 1993): **Fire S03** (dinâmica complexa com aceleração inicial) e **Fire E06** (propagação dominada por vento forte), assimilando isócronas parciais mapeadas por fotografia aérea!
* **Métricas de Qualidade da Incerteza (Intervalos de Credibilidade, Cobertura, NLL):**
  * **Índice de Jaccard (equivalente exato ao IoU — *Intersection over Union* entre polígonos queimados previsto e real!)** ao longo do tempo ($t = 30\text{ s}$ a $90\text{ s}$);
  * **Cobertura Empírica Observada (*Observed Coverage*)** do intervalo preditivo posterior de $95\%$ ($95\%$ PPI) calculada sobre 100 simulações MC contra as isócronas reais a cada $10\text{ s}$.
* **Custo Computacional vs. PINN Determinística:**
  * A aproximação *mean-field* VI dobra o número de parâmetros ($\mu, \sigma$) e usa amostras MC do gradiente com otimizador **Adam**, sendo ordens de grandeza mais rápida e escalável que MCMC/HMC (que seria proibitivo para redes maiores), embora ainda mais custosa para treinar que uma execução direta única do solver numérico de *level-set* em grade.

## 5. Resultados e Limitações

* **Robustez frente a Dados Ruidosos:**
  * **Impacto da Continuidade Temporal (*Forecast Likelihood*):** Na mudança brusca de vento, a PINN padrão sem $\mathcal{D}_f$ (*PINN-e*) colapsa completamente a forma da frente; a inclusão de $p(\mathcal{D}_f\mid\theta)$ (*PINN-f*) preserva continuidade perfeita com Jaccard $> 80\%$ em relação ao método numérico de *level-set*!
  * **Ganho expressivo nos incêndios reais com Assimilação + B-PINN (Fig. 9 e Fig. 10, p. 27):**
    * *Fire S03:* O solver numérico clássico de *Level-Set* obtém Jaccard médio de **$0.65$** (e PINN sem assimilação $0.64$); com assimilação de dados, a **PINN-a / B-PINN-a salta para $0.74\text{–}0.76$**, com **cobertura empírica de incerteza de $89.4\%$** (próxima dos $95\%$ nominais)!
    * *Fire E06:* O solver de *Level-Set* obtém Jaccard de **$0.78$** (PINN sem assimilação $0.72$); com assimilação, a **B-PINN-a atinge Jaccard médio de $0.84$** e **cobertura empírica de incerteza de $93.6\%$** (excelente calibração para $95\%$ nominal)! Além disso, a variância preditiva aumenta fisicamente na direção do vento (onde a frente avança mais rápido e o gradiente espacial é maior) e encolhe perto de obstáculos!
* **Pontos Fortes:**
  * Demonstra em dados reais de incêndios em vegetação nativa que B-PINNs superam métodos numéricos clássicos por unificarem solver contínuo livre de reinicialização + assimilação de dados esparsos + bandas de confiança calibradas; código completo aberto em PyTorch (`jjdabr/BPINN-Wildfire`).
* **Limitações (escalabilidade, convergência da amostragem):**
  1. **Artefato topológico em obstáculos (p. 22):** Devido à suavidade global da rede neural (*spectral bias*), a superfície $u_\theta$ pode "tunelar" euclidianamente por baixo de obstáculos estreitos e emergir ligeiramente antes do contorno físico no lado oposto.
  2. **Leve subestimação de variância pelo *Mean-Field VI* ($89.4\%$ vs. $95\%$ no S03, pp. 16 e 28):** Assumir independência entre pesos ignora correlações posteriores e subestima levemente a incerteza total frente ao HMC.

## 6. Citações Diretas Úteis

> "Especially in the context of wildfires, a key disadvantage of the level-set method is that it does not provide any natural means for uncertainty quantification and data assimilation... Given the uncertainty around the driving forces of a fire (such as wind, fuel type, fuel load, etc.), there will be an inherent uncertainty around any predictions of the location and the dynamics of a fire-front." (p. 2, Seção 1)

> "Data assimilation in the PINN-a constrains the fire closer to the data to increase the average Jaccard index from 0.72 to 0.84. The B-PINN-a provides a distribution of MC simulations of the fire providing uncertainty quantification. The variance of the distribution tends to be higher in the directions where the fire moves at higher speeds..." (p. 28, Seção 4.2.4)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Etapa 2` | `[x] Etapa 4` | `[x] Etapa 5`
* **O que aproveitar:**
  * **Referência central do `pre_projeto.md`!** Traz três contribuições diretamente transferíveis para nosso protótipo:
    1. **Termo de Continuidade Temporal (*Forecast Loss*):** Se durante o treino da nossa PINN Fisher-KPP / Reação-Difusão-Advecção em vídeos longos com vento variável surgir descontinuidade temporal, adicionar a penalização de Euler $\left\| u_\theta(t, x, y) - \left(u_\theta(t-\Delta t, x, y) + \Delta t\,\mathcal{N}[u_\theta(t-\Delta t)]\right) \right\|^2$ estabiliza imediatamente a evolução!
    2. **Métricas de validação da Etapa 5:** Adotar exatamente o **Índice de Jaccard / IoU ao longo do tempo** entre áreas queimadas previstas e máscaras reais, aliado à **Cobertura Empírica do Intervalo Preditivo de $95\%$**!
    3. **Repositório de referência (`jjdabr/BPINN-Wildfire`):** Excelente base arquitetural para consultar a implementação prática de *Bayes-by-Backprop* (VI) aplicada a frentes de incêndio.
* **Adaptações necessárias (viabilidade para 12 meses):**
  * Dabrowski et al. modelam apenas a curva da borda ($\varphi = 0$ via *Level-Set*), exigindo extrair polígonos/funções distância assinada ($SDF$) de cada frame. No nosso projeto (`pre_projeto.md`), modelamos diretamente o **campo escalar contínuo de intensidade/fração queimada $u(x,y,t) \in [0,1]$** via Fisher-KPP e Reação-Difusão-Advecção, o que permite alimentar as máscaras/intensidades normalizadas das imagens **diretamente** na perda de dados sem precisar computar transformadas de distância euclidiana! Quanto à quantificação de incerteza nos 12 meses de IC, implementar primeiro a PINN determinística sólida (Meses 5–7) e depois adicionar uma camada Bayesiana Variacional (*Bayes-by-Backprop*) ou Ensemble/MC-Dropout calibrado nos Meses 8–10 é perfeitamente viável.
* **Próximos passos:**
  * [ ] Inspecionar a estrutura do repositório oficial `jjdabr/BPINN-Wildfire` para reutilizar boas práticas de cálculo de cobertura de $95\%$ PPI e plotagem probabilística de isócronas de fogo na Etapa 5.
