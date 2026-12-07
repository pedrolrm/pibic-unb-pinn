# [Yang, Meng & Karniadakis, 2021] — B-PINNs: Bayesian Physics-Informed Neural Networks for Forward and Inverse PDE Problems with Noisy Data

* **Título Original:** *B-PINNs: Bayesian physics-informed neural networks for forward and inverse PDE problems with noisy data*
* **Referência (ABNT):** YANG, Liu; MENG, Xuhui; KARNIADAKIS, George Em. B-PINNs: Bayesian physics-informed neural networks for forward and inverse PDE problems with noisy data. **Journal of Computational Physics**, v. 425, art. 109913, 2021. DOI: 10.1016/j.jcp.2020.109913.
* **Eixo Temático:** Eixo 3 — Modelagem Estocástica e Quantificação de Incerteza
* **Links Diretos:** [Preprint Completo (arXiv:2003.06097)](https://arxiv.org/pdf/2003.06097.pdf) | [DOI](https://doi.org/10.1016/j.jcp.2020.109913) | [ResearchGate](https://www.researchgate.net/publication/347391626_B-PINNs_Bayesian_physics-informed_neural_networks_for_forward_and_inverse_PDE_problems_with_noisy_data)
* **Arquivo Local:** N/A (texto integral de 32 páginas verificado via `arXiv:2003.06097v1`)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** As PINNs determinísticas originais (Raissi et al., 2019) sofrem de duas deficiências críticas quando aplicadas a medições reais de sensores (câmeras, satélites, termopares) contaminadas por ruído elevado ou heteroscedástico: (1) não possuem mecanismo intrínseco para quantificar a incerteza das predições e dos parâmetros físicos inferidos, e (2) tendem a sofrer **severo *overfitting* ao ruído** devido à sobreparametrização da rede neural. Por outro lado, Processos Gaussianos (GPR) quantificam incerteza naturalmente em EDPs lineares, mas quebram ou exigem linearizações frágeis em **EDPs não lineares** (como reação-difusão e dinâmica de fluidos).
* **Fonte de Incerteza Tratada:** `[ ] Aleatória (Ruído nos dados / Forçamento)` | `[ ] Epistêmica (Modelo / Parâmetros)` | `[x] Ambas` *(quantifica a incerteza aleatória oriunda de dados esparsos ruidosos com variâncias heterogêneas por sensor e propaga-a rigorosamente para a incerteza epistêmica posterior sobre os pesos da rede $\boldsymbol{\theta}$ e sobre os parâmetros físicos desconhecidos $\boldsymbol{\lambda}$ da EDP)*.
* **Contribuição-chave:** Formula o framework geral das **Bayesian Physics-Informed Neural Networks (B-PINNs)** para problemas diretos e inversos não lineares com dados ruidosos, acoplando uma *Bayesian Neural Network* (BNN) como priori funcional ao operador diferencial da PINN na verossimilhança, e realiza o **benchmark comparativo definitivo entre métodos de inferência posterior** — **Hamiltonian Monte Carlo (HMC)** vs. **Variational Inference (VI)** vs. **MC Dropout** vs. **Expansão de Karhunen-Loève truncada** vs. **PINN determinística** — demonstrando (inclusive em sistemas $1\text{D}$ e $2\text{D}$ de **difusão-reação não linear**!) que B-PINN-HMC elimina o *overfitting* sob alto ruído e entrega intervalos de credibilidade muito superiores ao VI e ao Dropout.

## 2. Formulação Estocástica / Bayesiana

* **EDP Estocástica (SPDE) ou Modelo Probabilístico:**
  Considera sistemas gerais de EDPs não lineares parametrizadas por $\boldsymbol{\lambda}$ em um domínio $d$-dimensional $D$ com fronteira $\Gamma$ (Eq. 1, p. 4):

$$
\mathcal{N}_{\mathbf{x}}\!\left(u(\mathbf{x}); \boldsymbol{\lambda}\right) = f(\mathbf{x}), \quad \mathbf{x} \in D, \qquad\qquad \mathcal{B}_{\mathbf{x}}\!\left(u(\mathbf{x}); \boldsymbol{\lambda}\right) = b(\mathbf{x}), \quad \mathbf{x} \in \Gamma
$$

  incluindo nos experimentos numéricos sistemas de **difusão-reação não linear $1\text{D}$ e $2\text{D}$** da forma:

$$
D_{\text{diff}} \nabla^2 u - k \, r(u) = f(\mathbf{x}) \quad \text{(ex.: } \lambda \partial_x^2 u + k \tanh(u) = f \text{ ou reação quadrática/cúbica com } k \text{ desconhecido)}
$$

  além de transporte de contaminantes (advecção-difusão) e escoamentos não lineares.
* **Modelagem do Termo Estocástico ($\sigma \eta(x,y,t)$) ou Ruído Observacional:**
  O conjunto de medições esparsas $\mathcal{D} = \mathcal{D}_u \cup \mathcal{D}_f \cup \mathcal{D}_b$ nos pontos sensores $\{\mathbf{x}_u^{(i)}\}_{i=1}^{N_u}$, $\{\mathbf{x}_f^{(i)}\}_{i=1}^{N_f}$ e $\{\mathbf{x}_b^{(i)}\}_{i=1}^{N_b}$ é corrompido por ruído aditivo gaussiano independente (podendo ter **escalas de ruído diferentes para cada sensor individual** $\sigma_u^{(i)}, \sigma_f^{(i)}, \sigma_b^{(i)}$ — ruído heteroscedástico, Eq. 3, p. 5):

$$
\bar{u}^{(i)} = u(\mathbf{x}_u^{(i)}) + \epsilon_u^{(i)}, \;\; \epsilon_u^{(i)} \sim \mathcal{N}\!\left(0, (\sigma_u^{(i)})^2\right)
$$

$$
\bar{f}^{(i)} = f(\mathbf{x}_f^{(i)}) + \epsilon_f^{(i)}, \;\; \epsilon_f^{(i)} \sim \mathcal{N}\!\left(0, (\sigma_f^{(i)})^2\right), \qquad \bar{b}^{(i)} = b(\mathbf{x}_b^{(i)}) + \epsilon_b^{(i)}, \;\; \epsilon_b^{(i)} \sim \mathcal{N}\!\left(0, (\sigma_b^{(i)})^2\right)
$$

  *(Nota prática: quando a EDP é homogênea $f(\mathbf{x}) \equiv 0$, os pontos de colocação física impõem $\bar{f}^{(i)} = 0$ com uma tolerância pequena $\sigma_f$, atuando como "sensores virtuais" da lei física!).*

* **Distribuições a Priori e Verossimilhança (se Bayesiano):**
  * **Priori $P(\boldsymbol{\theta}, \boldsymbol{\lambda}) = P(\boldsymbol{\theta})P(\boldsymbol{\lambda})$:** Pesos e vieses $\boldsymbol{\theta}$ da rede neural recebem prioris gaussianas independentes $\mathcal{N}(0, \sigma_{w,\ell}^2)$ escalonadas pela largura da camada ($N_\ell \sigma_{w,\ell}^2$ constante). *Observação teórica brilhante dos autores (Fig. 2, p. 7):* embora $\tilde{u}(\mathbf{x}; \boldsymbol{\theta})$ aproxime um Processo Gaussiano no limite de largura infinita, para largura finita ($N_\ell = 50$) as derivadas espaciais $\partial_x \tilde{u}$ e $\partial_x^2 \tilde{u}$ induzidas pela priori BNN têm caudas pesadas **fortemente não-Gaussianas**, dando maior flexibilidade que GPR para capturar gradientes abruptos!
  * **Verossimilhança Conjunta (Eqs. 5–7, pp. 5–6):** Com $\tilde{f}(\mathbf{x}; \boldsymbol{\theta}, \boldsymbol{\lambda}) = \mathcal{N}_{\mathbf{x}}(\tilde{u}(\mathbf{x};\boldsymbol{\theta}); \boldsymbol{\lambda})$ e $\tilde{b}(\mathbf{x}; \boldsymbol{\theta}, \boldsymbol{\lambda}) = \mathcal{B}_{\mathbf{x}}(\tilde{u}(\mathbf{x};\boldsymbol{\theta}); \boldsymbol{\lambda})$ obtidos por diferenciação automática:

$$
P(\mathcal{D} \mid \boldsymbol{\theta}, \boldsymbol{\lambda}) = P(\mathcal{D}_u \mid \boldsymbol{\theta}, \boldsymbol{\lambda}) \, P(\mathcal{D}_f \mid \boldsymbol{\theta}, \boldsymbol{\lambda}) \, P(\mathcal{D}_b \mid \boldsymbol{\theta}, \boldsymbol{\lambda})
$$

$$
P(\boldsymbol{\theta}, \boldsymbol{\lambda} \mid \mathcal{D}) \propto P(\mathcal{D}_u \mid \boldsymbol{\theta}, \boldsymbol{\lambda}) \, P(\mathcal{D}_f \mid \boldsymbol{\theta}, \boldsymbol{\lambda}) \, P(\mathcal{D}_b \mid \boldsymbol{\theta}, \boldsymbol{\lambda}) \, P(\boldsymbol{\theta}) \, P(\boldsymbol{\lambda})
$$

## 3. Método de Inferência e Quantificação de Incerteza

* **Técnica Utilizada (HMC, Variational Inference, SVGD, MC Dropout, Ensemble, PCE):**
  Implementa e confronta diretamente **dois estimadores Bayesianos principais** (além de comparar com **MC Dropout** e **KL truncada**):
  1. **Hamiltonian Monte Carlo (HMC):** Simula um sistema dinâmico Hamiltoniano fictício $H(\boldsymbol{\Theta}, \mathbf{r}) = U(\boldsymbol{\Theta}) + \frac{1}{2}\mathbf{r}^\top \mathbf{M}^{-1}\mathbf{r}$ sobre a energia potencial posterior $U(\boldsymbol{\Theta}) = -\ln P(\mathcal{D}\mid\boldsymbol{\Theta}) - \ln P(\boldsymbol{\Theta})$ (onde $\boldsymbol{\Theta} = [\boldsymbol{\theta}, \boldsymbol{\lambda}]$) usando integrador simplético *leapfrog* seguido de teste de aceitação de Metropolis-Hastings, gerando amostras assintoticamente exatas da verdadeira distribuição posterior multimodal não-Gaussiana!
  2. **Variational Inference (VI — Mean-Field Gaussian com reparametrização):** Aproxima $P(\boldsymbol{\Theta}\mid\mathcal{D})$ por $Q(\boldsymbol{\Theta}; \boldsymbol{\zeta}) = \prod_i \mathcal{N}(\Theta_i \mid \mu_i, \sigma_i^2)$ via descida de gradiente estocástica.
* **Arquitetura da Rede e Função Objetivo / ELBO:**
  * Redes MLP compactas (tipicamente 2 a 3 camadas ocultas com $50$ neurônios por camada e função de ativação $\tanh$ ou $\sin$).
  * **Energia Potencial para HMC / Log-Posterior Negativa:**

$$
U(\boldsymbol{\theta}, \boldsymbol{\lambda}) = \sum_{i=1}^{N_u} \frac{(\tilde{u}(\mathbf{x}_u^{(i)}) - \bar{u}^{(i)})^2}{2(\sigma_u^{(i)})^2} + \sum_{i=1}^{N_f} \frac{(\tilde{f}(\mathbf{x}_f^{(i)}) - \bar{f}^{(i)})^2}{2(\sigma_f^{(i)})^2} + \sum_{i=1}^{N_b} \frac{(\tilde{b}(\mathbf{x}_b^{(i)}) - \bar{b}^{(i)})^2}{2(\sigma_b^{(i)})^2} - \ln P(\boldsymbol{\theta}) - \ln P(\boldsymbol{\lambda})
$$

  * **Função Objetivo para VI (Divergência KL / Negativo do ELBO):**

$$
\mathcal{L}_{\text{VI}}(\boldsymbol{\zeta}) = \text{KL}\!\left( Q(\boldsymbol{\Theta}; \boldsymbol{\zeta}) \,\|\, P(\boldsymbol{\Theta} \mid \mathcal{D}) \right) \simeq \mathbb{E}_{Q}\!\left[ \ln Q(\boldsymbol{\Theta}; \boldsymbol{\zeta}) - \ln P(\boldsymbol{\Theta}) - \ln P(\mathcal{D} \mid \boldsymbol{\Theta}) \right]
$$

* **Assimilação de Dados Espaço-Temporais (se aplicável):**
  * Ao ponderar cada observação individual pela precisão real do seu sensor $1/(\sigma^{(i)})^2$ (Eq. 5), a B-PINN realiza fusão estatística ótima de sensores multi-fidelidade: por exemplo, pixels térmicos limpos (baixo $\sigma_u^{(i)}$) ancoram fortemente a frente de chama, enquanto pixels parcialmente ocluídos por fumaça densa (alto $\sigma_u^{(i)}$) recebem peso menor, deixando a lei física da EDP preencher a lacuna!

## 4. Avaliação Experimental e Calibração

* **Níveis de Ruído e Esparsidade Testados:**
  * Dois regimes sistemáticos de ruído gaussiano em sensores esparsos: **baixo ruído ($\sigma = 0.01$, $\sim 1\%$)** e **alto ruído ($\sigma = 0.10$, $\sim 10\%$)**, em problemas diretos e inversos $1\text{D}$ e $2\text{D}$ (Poisson, difusão-reação não linear $1\text{D}$ e $2\text{D}$, advecção-difusão / transporte inverso de alta dimensão paramétrica).
* **Métricas de Qualidade da Incerteza (Intervalos de Credibilidade, Cobertura, NLL):**
  * Média preditiva posterior $\hat{\mu}(\mathbf{x}) = \frac{1}{M}\sum_{m=1}^M \tilde{u}(\mathbf{x}; \boldsymbol{\theta}^{(m)})$ e desvio-padrão posterior $\hat{\sigma}(\mathbf{x})$ (bandas de $\pm 1\hat{\sigma}$ e $\pm 2\hat{\sigma}$ verificando se a solução exata permanece contida no envelope onde faltam sensores), além de média $\pm$ desvio-padrão dos parâmetros físicos inferidos (ex.: taxa de reação $k$).
* **Custo Computacional vs. PINN Determinística:**
  * No benchmark inverso $1\text{D}$ de difusão-reação em 2 CPUs Intel Xeon (Seção 4, p. 22): **PINN determinística ($200\,000$ passos de Adam) levou $\sim 10$ minutos**, enquanto **B-PINN-HMC levou $\sim 20$ minutos** (apenas $\sim 2\times$ mais tempo para redes moderadas, entregando precisão muito maior sob ruído + incerteza calibrada!). Porém, os autores alertam que o custo do HMC cresce rapidamente quando o volume de dados ($N_u, N_f$) e o tamanho da rede escalam para problemas massivos.

## 5. Resultados e Limitações

* **Robustez frente a Dados Ruidosos:**
  * **B-PINN-HMC vs. PINN Determinística sob alto ruído ($\sigma = 0.1$, Difusão-Reação $1\text{D}$, $k_{\text{exato}} = 0.7$, Fig. 9, pp. 21–22):** A PINN determinística sofre *overfitting* severo às oscilações ruidosas e estima $k = 0.591$ (**erro de $15.6\%$**, sem barra de erro!), enquanto a B-PINN-HMC filtra naturalmente o ruído graças à priori Bayesiana e recupera $k$ com alta acurácia e desvio-padrão realista!
  * **B-PINN-HMC vs. VI vs. MC Dropout (Difusão-Reação Não Linear $2\text{D}$, $k_{\text{exato}} = 1.000$, Tabela 2, p. 21):**
    * Com $\sigma = 0.01$: **B-PINN-HMC** $= 1.003 \pm 0.00575$ (excelente!) vs. **B-PINN-VI** $= 0.895 \pm 0.00283$ (enviesado e superconfiante!) vs. **Dropout-$5\%$** $= 1.168 \pm 0.00304$.
    * Com $\sigma = 0.10$: **B-PINN-HMC** $= 0.978 \pm 0.0498$ (o erro verdadeiro $|0.978 - 1.0| = 0.022$ cai perfeitamente dentro de $1\sigma = 0.0498$!) vs. **B-PINN-VI** $= 1.116 \pm 0.0345$ vs. **Dropout-$1\%/5\%$** cujo desvio-padrão ($0.0042$) **praticamente não aumentou quando o ruído nos dados subiu $10\times$**, provando que *MC Dropout padrão não é adequado para quantificar incerteza aleatória de dados ruidosos*!
* **Pontos Fortes:**
  * Fundamentação Bayesiana cristalina; demonstra matematicamente como transformar pesos arbitrários de perda em precisões de sensores $1/\sigma^2$; e desmascara falhas comuns de MC Dropout e Mean-Field VI em EDPs não lineares de reação-difusão.
* **Limitações (escalabilidade, convergência da amostragem):**
  * **Escalabilidade do HMC:** Como o HMC exige calcular o gradiente *full-batch* sobre todos os dados a cada subpasso *leapfrog* (sem *mini-batches* estocásticos, que quebrariam a conservação simplética e o balanço detalhado), ele torna-se lento quando $N_u + N_f > 50\,000$ ou em redes muito profundas.
  * Exige conhecimento aproximado (ou estimação empírica prévia) do nível de ruído $\sigma_u, \sigma_f$ dos sensores.

## 6. Citações Diretas Úteis

> "Compared with PINNs, in addition to uncertainty quantification, B-PINNs obtain more accurate predictions in scenarios with large noise due to their capability of avoiding overfitting." (p. 1, Abstract)

> "In addition, the influence of the noise scales on the standard deviations is not significant, indicating dropout is not suitable for quantifying uncertainty from noisy data... Considering the accuracy as well as the reliable uncertainty provided, the B-PINN-HMC may be a better approach than the PINNs for scenarios with large noise." (pp. 21–22, Seções 3.3.2 e 4)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Etapa 2` | `[x] Etapa 4` | `[x] Etapa 5`
* **O que aproveitar:**
  * **Insight metodológico valiosíssimo para as Etapas 3, 4 e 5:**
    1. **Pesos de perda baseados em incerteza heteroscedástica por pixel ($\sigma_u^{(i)}$):** Em imagens reais de incêndios florestais (FLAME 2 / Boreal / FIgLib), a fumaça cria regiões de alta incerteza visual! Usando a verossimilhança de Yang et al. (Eq. 5), podemos atribuir $\sigma_u^{(i)}$ pequeno para pixels com chama nítida/IR forte ou vegetação limpa, e $\sigma_u^{(i)}$ grande para pixels cobertos por fumaça espessa — fazendo a PINN confiar nos dados onde a imagem é clara e confiar na equação Fisher-KPP / Reação-Difusão onde a fumaça esconde o solo!
    2. **Alerta contra usar apenas MC Dropout para ruído de imagem:** Graças à Tabela 2 deste artigo, sabemos que MC Dropout sozinho subestima grosseiramente a incerteza aleatória de sensores ruidosos; se quisermos intervalos de confiança rigorosos para $(D, r, \mathbf{v})$ em subconjuntos moderados de pontos ($N \sim 5\,000\text{–}10\,000$), **B-PINN com HMC (via `hamiltorch` ou `NumPyro`/JAX) ou Deep Ensembles / VI** é muito mais confiável e custa apenas $\sim 2\times$ o tempo da PINN em redes enxutas ($4\times 20$ neurônios como a de Vogiatzoglou et al.!).
* **Adaptações necessárias (viabilidade para 12 meses):**
  * Como nossa arquitetura base inspirada em Vogiatzoglou et al. (2024) tem apenas $\sim 1\,400$ parâmetros, **rodar HMC (com No-U-Turn Sampler — NUTS em PyTorch/NumPyro) em um subconjunto amostrado por LHS de $5\,000\text{–}10\,000$ pontos espaço-temporais é 100% viável em poucos minutos em GPU!** Isso daria ao relatório final de PIBIC uma distribuição posterior completa (histogramas e correlações conjuntas entre $D$, $r$ e $\mathbf{v}$) de altíssimo nível científico!
* **Próximos passos:**
  * [ ] Na Etapa 4/5, após convergir a PINN determinística, testar amostragem posterior B-PINN (HMC/NUTS ou Ensemble) para reportar intervalos de credibilidade $D \pm \sigma_D$, $r \pm \sigma_r$ e $\mathbf{v} \pm \sigma_{\mathbf{v}}$ em vez de apenas estimativas pontuais.
