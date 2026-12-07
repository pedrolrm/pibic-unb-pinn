# [Zhang et al., 2019] — Quantifying Total Uncertainty in Physics-Informed Neural Networks for Solving Forward and Inverse Stochastic Problems

* **Título Original:** *Quantifying total uncertainty in physics-informed neural networks for solving forward and inverse stochastic problems*
* **Referência (ABNT):** ZHANG, Dongkun; LU, Lu; GUO, Ling; KARNIADAKIS, George Em. Quantifying total uncertainty in physics-informed neural networks for solving forward and inverse stochastic problems. **Journal of Computational Physics**, v. 397, art. 108850, 2019. DOI: 10.1016/j.jcp.2019.07.048.
* **Eixo Temático:** Eixo 3 — Modelagem Estocástica e Quantificação de Incerteza
* **Links Diretos:** [PDF Completo (arXiv:1809.08327)](https://arxiv.org/pdf/1809.08327.pdf) | [DOI](https://doi.org/10.1016/j.jcp.2019.07.048) | [Artigo Complementar Modal SPDEs (arXiv:1905.01205)](https://arxiv.org/abs/1905.01205)
* **Arquivo Local:** N/A (texto integral verificado via `arXiv:1809.08327v1` e artigo complementar `arXiv:1905.01205`)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** Sistemas físicos heterogêneos (como meios porosos naturais e ambientes florestais reais) são governados por **Equações Diferenciais Parciais Estocásticas (SPDEs)**, nas quais os próprios coeficientes físicos (difusividade $D(\mathbf{x}; \omega)$, fonte/forçamento $f(\mathbf{x}; \omega)$) são processos estocásticos contínuos no espaço com distribuição probabilística desconhecida *a priori*. Nesse contexto, a predição de uma PINN sofre simultaneamente de duas incertezas distintas: a **incerteza paramétrica/aleatória** intrínseca à estocasticidade física da equação diferencial e a **incerteza de aproximação/epistêmica** decorrente da capacidade finita da rede neural e da escassez de sensores.
* **Fonte de Incerteza Tratada:** `[ ] Aleatória (Ruído nos dados / Forçamento)` | `[ ] Epistêmica (Modelo / Parâmetros)` | `[x] Ambas` *(decompõe e quantifica explicitamente a **Incerteza Total = Incerteza Paramétrica/Aleatória da SPDE + Incerteza de Aproximação/Epistêmica da DNN**, combinando Caos Polinomial Arbitrário com Monte Carlo Dropout)*.
* **Contribuição-chave:** Propõe o paradigma híbrido **NN-aPC (*Neural Network + Arbitrary Polynomial Chaos*) com MC Dropout**, que resolve problemas diretos e inversos de SPDEs reduzindo a dimensão estocástica via PCA/Karhunen-Loève, expandindo os campos aleatórios em bases polinomiais ortonormais construídas diretamente a partir de *snapshots* de dados (sem exigir distribuição analítica conhecida) cujos modos espaciais determinísticos são aprendidos por PINNs, e utilizando a incerteza epistêmica do *Dropout* para guiar um algoritmo de **Aprendizado Ativo (*Active Learning*)** de posicionamento ótimo de novos sensores! *(Nota: complementado por Zhang, Guo & Karniadakis, `arXiv:1905.01205`, JCP 2019, que estende a aprendizagem modal em PINNs para **SPDEs dependentes do tempo** como Burgers estocástica via decomposição Dinamicamente Ortogonal NN-DO e Bi-Ortogonal NN-BO com erros $< 1\%$ na média e variância).*

## 2. Formulação Estocástica / Bayesiana

* **EDP Estocástica (SPDE) ou Modelo Probabilístico:**
  Considera EDPs estocásticas gerais onde o operador diferencial depende de um evento aleatório $\omega \in \Omega_{\text{prob}}$ no espaço de probabilidade $(\Omega_{\text{prob}}, \mathcal{F}, \mathbb{P})$ (Eq. 1, pp. 4–5):

$$
\mathcal{N}_{\mathbf{x}}\!\left[ u(\mathbf{x}; \omega); \, k(\mathbf{x}; \omega) \right] = f(\mathbf{x}; \omega), \quad \mathbf{x} \in D, \qquad\qquad \mathcal{B}_{\mathbf{x}}\!\left[ u(\mathbf{x}; \omega) \right] = b(\mathbf{x}; \omega), \quad \mathbf{x} \in \Gamma
$$

  tendo como protótipo difusivo estocástico não linear/heterogêneo $-\nabla \cdot \left( k(\mathbf{x}; \omega) \nabla u(\mathbf{x}; \omega) \right) = f(\mathbf{x}; \omega)$ (e, na extensão evolutiva `1905.01205`, EDPs parabólicas/advectivas estocásticas dependentes do tempo $\frac{\partial u}{\partial t} = \mathcal{N}_{\mathbf{x}}[u(t,\mathbf{x};\omega); \omega] + \sigma\eta(t,\mathbf{x};\omega)$).
* **Modelagem do Termo Estocástico ($\sigma \eta(x,y,t)$) ou Ruído Observacional:**
  1. **Redução Dimensional Estocástica via PCA / Expansão de Karhunen-Loève (Eqs. 7–11, pp. 8–9):** A partir de $N$ *snapshots* simultâneos medidos em sensores, extrai-se a matriz de covariância empírica $\mathbf{K} = \boldsymbol{\Phi}^\top \boldsymbol{\Lambda} \boldsymbol{\Phi}$ e projeta-se a aleatoriedade em um vetor aleatório descorrelacionado de baixa dimensão $\boldsymbol{\xi} = (\xi_1, \dots, \xi_M) \in \mathbb{R}^M$:

$$
k(\mathbf{x}; \omega) \approx k_0(\mathbf{x}) + \sum_{l=1}^{M} \sqrt{\lambda_l} \, k_l(\mathbf{x}) \, \xi_l(\omega)
$$

  2. **Expansão em Caos Polinomial Arbitrário (aPC, Eqs. 12–16, pp. 9–11):** A partir da medida discreta empírica $\nu_S(\boldsymbol{\xi}) = \frac{1}{N}\sum_{s=1}^N \delta_{\boldsymbol{\xi}_s}(\boldsymbol{\xi})$, aplica-se ortogonalização de Gram-Schmidt para construir polinômios multivariados ortonormais $\{\psi_\alpha(\boldsymbol{\xi})\}_{\alpha=0}^P$ (com $P+1 = \frac{(r+M)!}{r!\,M!}$ termos até grau $r$), expandindo a solução estocástica:

$$
u(\mathbf{x}; \omega) \approx \sum_{\alpha=0}^{P} u_\alpha(\mathbf{x}) \, \psi_\alpha(\boldsymbol{\xi}(\omega))
$$

  Graças à ortonormalidade $\mathbb{E}[\psi_\alpha \psi_\beta] = \delta_{\alpha\beta}$, a **média e a variância paramétrica/aleatória** saem analítica e instantaneamente dos modos aprendidos pela rede neural:

$$
\mathbb{E}_\omega[u(\mathbf{x}; \omega)] = u_0(\mathbf{x}), \qquad \text{Var}_\omega[u(\mathbf{x}; \omega)] = \sum_{\alpha=1}^{P} \left(u_\alpha(\mathbf{x})\right)^2
$$

* **Distribuições a Priori e Verossimilhança (se Bayesiano):**
  * **Abordagem livre de distribuição paramétrica (*data-driven measure*) + Interpretação Variacional do Dropout:** Em vez de impor arbitrariamente que $\boldsymbol{\xi}$ seja Gaussiano ou Uniforme (como no Caos Polinomial de Wiener-Askey clássico), o **aPC** adapta-se a *qualquer* distribuição empírica arbitrária (inclusive multimodal ou assimétrica!). Já o **MC Dropout** aplica variáveis de Bernoulli $z_{j} \sim \text{Bernoulli}(1 - p_{\text{drop}})$ multiplicando neurônios ocultos tanto no treino quanto na inferência, atuando como aproximação variacional Bayesiana de um Processo Gaussiano profundo (Gal & Ghahramani, 2016) para capturar a incerteza epistêmica dos pesos $\theta$.

## 3. Método de Inferência e Quantificação de Incerteza

* **Técnica Utilizada (HMC, Variational Inference, SVGD, MC Dropout, Ensemble, PCE):**
  * **Fusão de Arbitrary Polynomial Chaos (aPC) + Monte Carlo Dropout + Lei da Variância Total**:
  Denotando $\omega$ como a realização física aleatória da SPDE e $\zeta$ como a máscara aleatória de Bernoulli do Dropout nos pesos das redes modais $\hat{u}_\alpha(\mathbf{x}; \theta(\zeta))$, a **Variância Total** é decomposta rigorosamente pela Lei da Variância Total:

$$
\text{Var}_{\text{total}}\!\left[\hat{u}(\mathbf{x}; \omega, \zeta)\right] = \underbrace{\mathbb{E}_{\zeta}\!\left[ \text{Var}_{\omega}\!\left(\hat{u}(\mathbf{x}; \omega, \zeta) \mid \zeta\right) \right]}_{\text{Incerteza Paramétrica / Aleatória (aPC)}} + \underbrace{\text{Var}_{\zeta}\!\left[ \mathbb{E}_{\omega}\!\left(\hat{u}(\mathbf{x}; \omega, \zeta) \mid \zeta\right) \right]}_{\text{Incerteza de Aproximação / Epistêmica (Dropout)}}
$$

* **Arquitetura da Rede e Função Objetivo / ELBO:**
  * Redes modais determinísticas/dropout separadas para os modos espaciais $\{\hat{u}_\alpha(\mathbf{x}; \theta_u)\}_{\alpha=0}^P$ (ex.: 4 camadas ocultas $\times 32$ neurônios, $\tanh$) e $\{\hat{k}_l(\mathbf{x}; \theta_k)\}_{l=0}^M$ (4 camadas ocultas $\times 128$ neurônios com **taxa de dropout pequena $p_{\text{drop}} = 0.01$**, p. 26).
  * **Função de Perda Estocástica Informada por Física:** Substitui as expansões NN-aPC diretamente na SPDE em cada realização amostrada $\boldsymbol{\xi}_s$ e nos pontos de colocação $\{\mathbf{x}_f^{(j)}\}_{j=1}^{N_f}$:

$$
\mathcal{L}(\theta_u, \theta_k) = \frac{1}{N N_k}\sum_{s,i}\left|\hat{k}(\mathbf{x}_k^{(i)}; \boldsymbol{\xi}_s) - k_s^{(i)}\right|^2 + \frac{1}{N N_u}\sum_{s,i}\left|\hat{u}(\mathbf{x}_u^{(i)}; \boldsymbol{\xi}_s) - u_s^{(i)}\right|^2 + \frac{1}{N N_f}\sum_{s,j}\left|\mathcal{N}_{\mathbf{x}}\!\left[\hat{u}(\mathbf{x}_f^{(j)}; \boldsymbol{\xi}_s); \hat{k}(\mathbf{x}_f^{(j)}; \boldsymbol{\xi}_s)\right] - f_s^{(j)}\right|^2
$$

* **Assimilação de Dados Espaço-Temporais (se aplicável):**
  * **Aprendizado Ativo (*Active Learning*) guiado por Incerteza Epistêmica (Seções 4.2–4.3, pp. 25–26):** Avalia a rede com MC Dropout $10\,000$ vezes, identifica a coordenada espacial $\mathbf{x}^* = \arg\max_{\mathbf{x}} \text{Std}_{\zeta}[\hat{k}_1(\mathbf{x})]$ onde o desvio-padrão epistêmico do modo dominante atinge seu máximo (automaticamente concentrando-se onde a curvatura espacial do campo oculto é mais acentuada!) e aloca o próximo sensor ali!

## 4. Avaliação Experimental e Calibração

* **Níveis de Ruído e Esparsidade Testados:**
  * Campos aleatórios não-Gaussianos/log-normais $\log k(\mathbf{x}; \omega) \sim \mathcal{GP}(0, C(\mathbf{x},\mathbf{x}'))$ com comprimentos de correlação curtos ($l_c = 0.5$), alta dimensionalidade estocástica ($M$ modos) e sensores altamente esparsos no problema inverso (começando com apenas $3$ a $5$ sensores de $k$ e $7$ sensores de $u$ com $N = 1\,000$ *snapshots*).
* **Métricas de Qualidade da Incerteza (Intervalos de Credibilidade, Cobertura, NLL):**
  * Erro relativo $\mathcal{L}_2$ na média $\mathbb{E}[u]$ e no desvio-padrão/variância $\text{Var}[u]$ em relação a simulações Monte Carlo de referência com Elementos Finitos / Diferenças Finitas de alta resolução, além da curva de decaimento do erro relativo por iteração de *Active Learning*.
* **Custo Computacional vs. PINN Determinística:**
  * Treinamento com `Adam(lr=5e-4)` por $50\,000$ épocas. Uma vez treinadas as redes modais, avaliar estatísticas ($\mathbb{E}[u], \text{Var}[u]$) é **instantâneo** via soma quadrática dos modos aPC (sem precisar rodar milhares de simulações de Monte Carlo de um solver numérico!).

## 5. Resultados e Limitações

* **Robustez frente a Dados Ruidosos:**
  * Reconstruiu com erro relativo $\mathcal{L}_2 < 1\%\text{–}2\%$ tanto a média quanto a variância espacial completa de campos estocásticos ocultos em $1\text{D}$ e $2\text{D}$ (e, na extensão evolutiva NN-DO/NN-BO `1905.01205` para Burgers estocástica até $T = 10\pi$, atingiu **$0.40\%$ de erro na média e $0.57\%$ de erro na variância**, superando métodos clássicos DO/BO mesmo durante cruzamentos degenerados de autovalores, Tabela 3, p. 22!).
  * No **Active Learning inverso (Fig. 15–16, pp. 25–26)**, adicionar iterativamente apenas $8$ novos sensores guiados pela variância do MC Dropout reduziu o erro relativo $\mathcal{L}_2$ do campo oculto $k(\mathbf{x};\omega)$ de **$> 5\%$ para $< 1\%$**, superando amplamente a alocação equidistante/aleatória!
* **Pontos Fortes:**
  * Clarifica conceitualmente e matematicamente a **separação entre incerteza aleatória do meio/forçamento ($\sigma\eta$) e incerteza epistêmica da rede neural** — distinção frequentemente confundida na literatura.
  * Mostra que para MC Dropout funcionar em PINNs de regressão contínua sem destruir a precisão física, a **taxa de dropout deve ser muito pequena ($p_{\text{drop}} \approx 0.01$, ou seja, $1\%$)**, e não os $20\%\text{–}50\%$ usados em classificação de imagens!
* **Limitações (escalabilidade, convergência da amostragem):**
  * **Maldição da dimensionalidade no Caos Polinomial ($P+1 = \frac{(r+M)!}{r!\,M!}$):** Quando o ruído estocástico tem comprimento de correlação muito curto (ruído branco espacial puro $\eta(x,y,t)$), o número de modos $M$ de Karhunen-Loève explode, tornando a expansão polinomial aPC custosa.
  * Exige múltiplos *snapshots* ($s = 1, \dots, N$) de realizações do processo aleatório; em um único vídeo histórico de um único incêndio, não temos $1\,000$ repetições independentes do mesmo incêndio sob diferentes realizações de vento.

## 6. Citações Diretas Úteis

> "This framework is effective but is lacking uncertainty quantification of the solution due to the inherent randomness in the data or due to the approximation limitations of the DNN architecture. Here, we propose a new method with the objective of endowing the DNN with uncertainty quantification for both sources of uncertainty." (p. 1, Abstract de `1809.08327` / JCP 397)

> "In practice, we model the modes of $k(x; \omega)$ with a dropout neural network that has 4 hidden layers with 128 neurons per hidden layer, and a dropout rate 0.01... Dropout can be used to efficiently reduce over-fitting..." (p. 26, Seção 4.3)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Etapa 2` | `[x] Etapa 4` | `[x] Etapa 5`
* **O que aproveitar:**
  * Conecta-se diretamente à **equação estocástica proposta na Etapa 2 do `pre_projeto.md` (linha 72)**:

$$
\frac{\partial u}{\partial t} + \mathbf{v}\cdot\nabla u = \nabla\cdot(D\nabla u) + R(u,F,M) + \sigma\eta(x,y,t)
$$

  Zhang et al. ensinam duas lições cruciais sobre como tratar esse termo estocástico $\sigma\eta(x,y,t)$ em uma PINN:
    1. **Não se deve colocar ruído branco descontínuo $\eta(x,y,t)$ ponto a ponto dentro do resíduo pontual determinístico**, pois uma MLP suave não pode igualar derivadas a ruído branco descontínuo sem *overfitting* destrutivo! Em vez disso, há duas rotas matematicamente bem-postas: (a) representar flutuações correlacionadas de baixa dimensão por poucos modos suaves de Karhunen-Loève ($\eta(x,y,t;\boldsymbol{\xi}) = \sum_{l=1}^M \sqrt{\lambda_l}\phi_l(x,y,t)\xi_l$) para propagação direta de incerteza (Etapa 2/5), ou (b) absorver $\sigma\eta(x,y,t)$ na variância da verossimilhança física $\mathcal{N}(0, \sigma_f^2)$ de uma **B-PINN** (como em Yang et al., 2021 e Dabrowski et al., 2023)!
    2. **Regra de ouro prática do MC Dropout em PINNs ($p_{\text{drop}} = 0.005\text{ a }0.01$):** Caso utilizemos MC Dropout como baseline rápido de incerteza epistêmica na Etapa 4/5, jamais usar `Dropout(0.2)` ou `Dropout(0.5)` (que destroem a avaliação das derivadas $\nabla^2 u$); usar $p_{\text{drop}} = 0.01$!
* **Adaptações necessárias (viabilidade para 12 meses):**
  * Implementar NN-aPC completo seria inviável e inadequado para vídeos únicos de incêndio (pois não temos $1\,000$ realizações repetidas da mesma cena). Portanto, a estratégia ideal e 100% viável para os 12 meses de PIBIC é:
    * Usar **MC Dropout leve ($p=0.01$) ou Deep Ensemble ($5$ inicializações)** + **B-PINN Variacional/HMC** na PINN inversa para quantificar incerteza a partir de um único vídeo ruidoso;
    * E, na **análise de sensibilidade estocástica da Etapa 5** (*"verificar como variações em $D, r, \mathbf{v}$ e $\sigma$ afetam a propagação estimada"*), usar o solver direto com perturbações estocásticas correlacionadas (Karhunen-Loève / Ornstein-Uhlenbeck com amplitude $\sigma$, exatamente como em Zhang et al. e SIAM GSMMC 2026) para gerar mapas probabilísticos de risco de queima ($\mathbb{E}[u]$ e $\text{Var}[u]$)!
* **Próximos passos:**
  * [ ] Formalizar na Etapa 2 a representação de $\sigma\eta(x,y,t)$ como campo aleatório gaussiano correlacionado (comprimento espacial $l_c$ e tempo de correlação $\tau_c$) para os testes de sensibilidade estocástica da Etapa 5, e como variância residual $\sigma_{\text{pde}}^2$ na função objetivo probabilística da Etapa 4.
