# [Raissi, Perdikaris & Karniadakis, 2019] — Physics-Informed Neural Networks: A Deep Learning Framework for Solving Forward and Inverse Problems Involving Nonlinear PDEs

* **Título Original:** *Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations*
* **Referência (ABNT):** RAISSI, Maziar; PERDIKARIS, Paris; KARNIADAKIS, George Em. Physics-informed neural networks: A deep learning framework for solving forward and inverse problems involving nonlinear partial differential equations. **Journal of Computational Physics**, v. 378, p. 686–707, 2019. DOI: 10.1016/j.jcp.2018.10.045.
* **Eixo Temático:** Eixo 2 — Physics-Informed Neural Networks (PINNs)
* **Links Diretos:** [DOI](https://doi.org/10.1016/j.jcp.2018.10.045) | [Preprint Parte I (arXiv)](https://arxiv.org/pdf/1711.10561.pdf) | [Preprint Parte II (arXiv)](https://arxiv.org/pdf/1711.10566.pdf) | [ResearchGate (PDF)](https://www.researchgate.net/publication/328720075_Physics-Informed_Neural_Networks_A_Deep_Learning_Framework_for_Solving_Forward_and_Inverse_Problems_Involving_Nonlinear_Partial_Differential_Equations) | [Código Oficial (GitHub)](https://github.com/maziarraissi/PINNs)
* **Arquivo Local:** N/A (texto integral verificado via preprints arXiv `1711.10561` e `1711.10566` + artigo JCP)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** No estudo de sistemas físicos, biológicos e ambientais complexos, a aquisição de dados experimentais/observacionais é cara e esparsa (*small data regime*). Nesse regime, redes neurais profundas convencionais (MLPs, CNNs, RNNs) carecem de robustez, não têm garantias de convergência e violam leis fundamentais de conservação. Por outro lado, métodos numéricos clássicos (Elementos Finitos, Diferenças Finitas, Volumes Finitos) exigem geração de malhas complexas e têm enorme dificuldade computacional para assimilar dados esparsos/ruidosos ou resolver problemas inversos não lineares.
* **Tipo de Problema:** `[x] Direto (Forward)` | `[x] Inverso (Descoberta de Parâmetros)` | `[x] Híbrido`
* **Contribuição-chave:** Introduz formalmente o paradigma das **Physics-Informed Neural Networks (PINNs)** (unificando as duas partes originais de 2017: *data-driven solutions* e *data-driven discovery of PDEs*), em que uma rede neural aproximadora universal $u_\theta(t, \mathbf{x})$ compartilha seus pesos $\theta$ com uma rede residual $f_\theta(t, \mathbf{x})$ obtida por **diferenciação automática exata** (*automatic differentiation*) sobre EDPs não lineares arbitrárias, tanto em **formulações de tempo contínuo** quanto em **formulações de tempo discreto** (baseadas em esquemas implícitos de Runge-Kutta de altíssima ordem, até $q = 500$ estágios).

## 2. Formulação da Física Incorporada

* **EDP / Sistema Resolvido:**
  Formula o framework geral para qualquer EDP evolutiva parametrizada e não linear em $\mathbf{x} \in \Omega \subset \mathbb{R}^D, \; t \in [0, T]$:

$$
u_t + \mathcal{N}[u; \boldsymbol{\lambda}] = 0, \qquad \mathbf{x} \in \Omega, \; t \in [0, T]
$$

  validando-o em seis sistemas clássicos da física matemática:
  1. **Equação de Burgers viscosa $1\text{D}$** (formação de choque íngreme — análogo direto a frentes finas de propagação!): $u_t + \lambda_1 u u_x - \lambda_2 u_{xx} = 0$, com $\lambda_1 = 1, \lambda_2 = \frac{0.01}{\pi}$.
  2. **Equação de Schrödinger não linear $1\text{D}$** (campo complexo $h = u + iv$, condições periódicas): $i h_t + 0.5 h_{xx} + |h|^2 h = 0$.
  3. **Equação de Allen-Cahn $1\text{D}$** (reação-difusão biestável rígida!): $u_t - 0.0001 u_{xx} + 5 u^3 - 5 u = 0$.
  4. **Equações de Navier-Stokes incompressíveis $2\text{D}$** (esteira de vórtices de von Kármán atrás de cilindro): $u_t + \lambda_1(u u_x + v u_y) = -p_x + \lambda_2(u_{xx} + u_{yy})$, $v_t + \lambda_1(u v_x + v v_y) = -p_y + \lambda_2(v_{xx} + v_{yy})$, com $u_x + v_y = 0$ imposto exatamente via função corrente latente $\psi(t,x,y)$ tal que $u = \psi_y, v = -\psi_x$!
  5. **Equação de Korteweg–de Vries (KdV)** (derivada espacial de 3ª ordem): $u_t + \lambda_1 u u_x + \lambda_2 u_{xxx} = 0$.
* **Definição do Resíduo Diferencial ($f$):**
  * **Modelo de Tempo Contínuo:** Define-se o resíduo pontual diretamente pelo operador diferencial:

$$
f(t, \mathbf{x}; \theta, \boldsymbol{\lambda}) := \frac{\partial u_\theta}{\partial t}(t, \mathbf{x}) + \mathcal{N}[u_\theta(t, \mathbf{x}); \boldsymbol{\lambda}]
$$

  onde todas as derivadas parciais ($\partial_t u_\theta, \nabla u_\theta, \nabla^2 u_\theta, \dots$) são calculadas analiticamente na precisão de máquina aplicando a regra da cadeia no grafo computacional (`tf.gradients` / `torch.autograd.grad`), **sem qualquer erro de truncamento de malha** ($\Delta x, \Delta t$).
  * **Modelo de Tempo Discreto (Runge-Kutta de $q$ estágios entre dois *snapshots* $t^n$ e $t^{n+1}$ separados por $\Delta t$ grande):** A rede recebe apenas $\mathbf{x}$ e prevê simultaneamente os $q$ estágios internos $[u^{n+c_1}(\mathbf{x}), \dots, u^{n+c_q}(\mathbf{x}), u^{n+1}(\mathbf{x})]$, impondo $u^n_j(\mathbf{x}) = u^{n+c_j}(\mathbf{x}) + \Delta t \sum_{k=1}^q a_{jk} \mathcal{N}[u^{n+c_k}(\mathbf{x}); \boldsymbol{\lambda}]$ para $j=1,\dots,q+1$.
* **Parâmetros Físicos Aprendidos vs. Fixos:**
  * Nos **problemas diretos (Seção 2–3 / Parte I)**, $\boldsymbol{\lambda}$ é fixo e conhecido; apenas os pesos e vieses $\theta = \{\mathbf{W}_\ell, \mathbf{b}_\ell\}$ da rede são otimizados a partir de dados exclusivamente nas fronteiras/condição inicial ($N_u \sim 100\text{–}200$).
  * Nos **problemas inversos (Seção 4–5 / Parte II)**, $\boldsymbol{\lambda}$ (ex.: viscosidade $\lambda_2$, advecção $\lambda_1$, além do campo oculto de pressão $p(t,x,y)$ não medido em Navier-Stokes!) torna-se um vetor de variáveis treináveis conjuntamente com $\theta$ a partir de observações internas esparsas no domínio espaço-temporal.
* **Condições Iniciais e de Contorno Impostas:**
  * Impostas como **restrições suaves (*soft constraints*)** na função de perda de dados $\text{MSE}_u$: condições de Dirichlet (Burgers), condições periódicas de valor e derivada normal $u(t,-L) = u(t,L)$ e $u_x(t,-L) = u_x(t,L)$ (Schrödinger e Allen-Cahn). No caso de Navier-Stokes, a condição física de divergência nula ($\nabla \cdot \mathbf{u} = 0$) é imposta como **restrição rígida (*hard constraint*)** na arquitetura via potencial escalar $\psi$.

## 3. Arquitetura e Função de Perda

* **Topologia da Rede (MLP, CNN, Fourier Features, camadas, neurônios):**
  * **Perceptron Multicamadas Totalmente Conectado (MLP / Feedforward DNN):**
    * Burgers direto e inverso: **9 camadas** (8 camadas ocultas com **20 neurônios** cada, total de $3021$ parâmetros) ou estudos de ablação variando $\{2, 4, 6, 8\}$ camadas e $\{10, 20, 40\}$ neurônios.
    * Schrödinger: 4 camadas ocultas com 100 neurônios cada; Allen-Cahn (discreto RK com $q=100$ estágios): 4 camadas ocultas com 200 neurônios cada; Navier-Stokes $2\text{D}$: 9 camadas com 20 neurônios por camada.
* **Funções de Ativação e Inicialização de Pesos:**
  * Função de ativação **tangente hiperbólica ($\tanh$)** em todas as camadas ocultas (essencial por ser infinitamente diferenciável $C^\infty$ e não ter derivadas de segunda/terceira ordem identicamente nulas, ao contrário da ReLU cuja segunda derivada $\text{ReLU}''(x) = 0$ inviabiliza o Laplaciano $\nabla^2 u$!).
  * Inicialização de pesos **Xavier (Glorot normal)** sem regularização $L_1/L_2$ adicional sobre os pesos (a própria EDP atua como o regularizador físico estrutural!).
* **Função de Perda Composta ($\mathcal{L}$):**
  Para o modelo de tempo contínuo:

$$
\mathcal{L}(\theta, \boldsymbol{\lambda}) = \text{MSE}_u + \text{MSE}_f = \frac{1}{N_u} \sum_{i=1}^{N_u} \left| u_\theta(t_u^i, \mathbf{x}_u^i) - u^i \right|^2 + \frac{1}{N_f} \sum_{j=1}^{N_f} \left| f_\theta(t_f^j, \mathbf{x}_f^j; \boldsymbol{\lambda}) \right|^2
$$

  *(Em problemas diretos onde IC e BC são separadas explicitamente, $\text{MSE}_u$ subdivide-se em $\text{MSE}_{\text{IC}} + \text{MSE}_{\text{BC}}$; em problemas inversos, $\{t_u^i, \mathbf{x}_u^i\}$ são as medições internas esparsas).*
* **Estratégia de Balanceamento de Pesos ($\lambda_{dados}, \lambda_{pde}, \lambda_{ic}, \lambda_{bc}$):**
  * Neste artigo seminal de 2019, os autores utilizam pesos unitários ($\lambda_{\text{dados}} = \lambda_{\text{pde}} = 1$). *(Observação: justamente em equações rígidas de reação-difusão como Allen-Cahn em tempo contínuo, pesos unitários causam dificuldades de convergência, o que motivou tanto a formulação de tempo discreto RK no próprio artigo quanto os métodos modernos de pesos auto-adaptativos revisados em Karniadakis et al., 2021).*

## 4. Estratégia de Treinamento e Amostragem

* **Amostragem de Pontos de Colocação (LHS, Sobol, Aleatório, Adaptativo):**
  * **Latin Hypercube Sampling (LHS)** no hipercubo espaço-temporal $[0, T] \times \Omega$: por exemplo, no problema direto de Burgers, apenas $N_u = 100$ pontos de contorno/condição inicial combinados com $N_f = 10\,000$ pontos de colocação internos via LHS (onde nenhum rótulo experimental é necessário, apenas a avaliação do resíduo $f_\theta = 0$!). No problema inverso de Burgers, $N = 2\,000$ pontos esparsos aleatórios servem simultaneamente como pontos de dados e de colocação.
* **Otimizadores e Agendamento de Taxa de Aprendizado (Adam, L-BFGS):**
  * Otimizador quase-Newton **L-BFGS *full-batch*** (memória limitada de Broyden–Fletcher–Goldfarb–Shanno) para conjuntos moderados de pontos; para conjuntos maiores (como Navier-Stokes com milhões de dados disponíveis, dos quais apenas $N = 5\,000$ são amostrados), pré-treinamento estocástico com **Adam** seguido de refinamento de alta precisão com **L-BFGS**.
* **Framework Computacional (PyTorch, JAX, DeepXDE, TensorFlow):**
  * **TensorFlow 1.x** (repositório oficial `maziarraissi/PINNs` em Python/TensorFlow, treinando o problema direto de Burgers em $\sim 60$ segundos em uma única GPU NVIDIA Titan X).

## 5. Resultados e Limitações

* **Precisão na Reconstrução e Recuperação de Parâmetros:**
  * **Burgers Direto:** Erro relativo $\mathcal{L}_2$ de **$6.7 \times 10^{-4}$** usando apenas $N_u = 100$ pontos de fronteira/iniciais e $N_f = 10\,000$ pontos LHS, capturando perfeitamente o choque vertical em $x = 0$ sem oscilações de Gibbs! Em contraste, uma rede neural pura sem o termo físico ($\text{MSE}_f = 0$) erra grosseiramente todo o interior do domínio.
  * **Burgers Inverso:** Identifica $\lambda_1 = 1.0$ e a pequena viscosidade $\lambda_2 = 0.01/\pi \approx 0.0031831$ com erro percentual de $0.007\%$ e $0.13\%$ sem ruído (e apenas $\sim 0.05\%$ e $0.57\%$ sob $1\%$ de ruído gaussiano!).
  * **Navier-Stokes Inverso:** Recupera $\lambda_1 = 1.0$ (erro $0.07\%$) e $\lambda_2 = 0.01$ (erro $2.5\%$ mesmo com ruído) **e reconstrói o campo inteiro de pressão $p(t,x,y)$ a menos de uma constante aditiva sem nenhuma medição direta de pressão**!
  * **Allen-Cahn (Reação-Difusão):** Com o esquema PINN de tempo discreto ($q = 100$ estágios RK entre apenas dois *snapshots* $t=0.1$ e $t=0.9$, $\Delta t = 0.8$), atinge erro relativo $\mathcal{L}_2 = 6.99 \times 10^{-3}$.
* **Baselines Comparados:**
  * Redes neurais convencionais puramente orientadas por dados ($\mathcal{L} = \text{MSE}_u$, sem física), regressão por Processos Gaussianos linearizados e soluções espectrais/elementos finitos de referência (Chebfun / NekTar).
* **Métricas Utilizadas:**
  * Erro relativo na norma $\mathcal{L}_2$: $\| \hat{u} - u_{\text{exato}} \|_2 / \| u_{\text{exato}} \|_2$ e erro percentual relativo na identificação dos parâmetros $\frac{|\hat{\lambda}_k - \lambda_k|}{|\lambda_k|} \times 100\%$.
* **Patologias de Treinamento e Limitações (gradientes rígidos, frentes íngremes, custo):**
  * Os autores apontam honestamente que: (1) **EDPs de reação-difusão fortemente rígidas (como Allen-Cahn com difusão $10^{-4}$ e reação cúbica rápida)** podem falhar ou convergir lentamente na formulação ingênua de tempo contínuo com amostragem uniforme devido às frentes abruptas e competição de gradientes na perda; (2) PINNs não devem ser vistas como substitutas diretas de solvers clássicos (FEM/FVM) para problemas diretos bem-postos padrão em geometrias simples, mas sim como **ferramentas insuperáveis para problemas inversos, assimilação de dados esparsos/ruidosos e descoberta de campos latentes** (como a pressão em fluidos ou o combustível $F$ não visível em vídeos de incêndio!); e (3) falta ainda uma teoria completa de estabilidade e escolha ótima de arquitetura.

## 6. Citações Diretas Úteis

> "Let it be the principled physical laws that govern the time-dependent dynamics of a system, or some empirical validated rules or other domain expertise, this prior information can act as a regularization agent that constrains the space of admissible solutions to a manageable size... amplifying the information content of the data that the algorithm sees, enabling it to quickly steer itself towards the right solution and generalize well even when only a few training examples are available." (Parte I, p. 2 / JCP 2019, p. 686–687)

> "It is worth highlighting that the parameters of the differential operator $\lambda$ turn into parameters of the physics informed neural network $f(t, x)$." (Parte II, p. 3 / JCP 2019)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Etapa 2` | `[x] Etapa 4` | `[x] Etapa 5`
* **O que aproveitar na implementação:**
  * **Referência fundacional da Etapa 4 do `pre_projeto.md`**! Define todo o esqueleto algorítmico que implementaremos:
    1. MLP recebendo $(x, y, t)$ normalizados em $[-1, 1]$ ou $[0, 1]$ com ativação suave **`tanh`** (nunca `ReLU`!) e inicialização **Xavier/Glorot**.
    2. Amostragem **Latin Hypercube Sampling (LHS)** para $N_f \sim 10\,000\text{–}30\,000$ pontos de colocação no cilindro espaço-temporal do vídeo, desacoplando a avaliação da física da grade fixa de pixels!
    3. Estratégia de otimização em dois estágios: **Adam** inicial seguido de **L-BFGS** para convergência fina dos parâmetros físicos $(D, r, \mathbf{v})$.
    4. **Inferência de variável oculta (análogo à pressão $p$ em Navier-Stokes):** Se usarmos o modelo acoplado Temperatura-Combustível $(u, F)$ de Mandel et al. (2008), as câmeras observam apenas a intensidade do fogo $u(x,y,t)$, mas *não enxergam diretamente a fração de combustível restante* $F(x,y,t)$. Exatamente como Raissi et al. reconstruíram a pressão $p$ sem sensores de pressão, nossa PINN com 2 saídas $[\hat{u}, \hat{F}]$ pode reconstruir o campo latente $F(x,y,t)$ a partir apenas de $F(x,y,0)=1$ e da equação acoplada!
  * Define também o **baseline obrigatório da Etapa 5**: treinar a *exata mesma arquitetura MLP* com $\lambda_{\text{pde}} = 0$ (rede puramente orientada por dados) e comparar erro $\mathcal{L}_2$ relativo e IoU em quadros futuros/esparsos.
* **Adaptações necessárias:**
  * Como observado pelos autores no benchmark de reação-difusão (Allen-Cahn), frentes de chama estreitas podem gerar desequilíbrio entre $\mathcal{L}_{\text{dados}}$ e $\mathcal{L}_{\text{pde}}$ no modelo contínuo puro — portanto, na Etapa 4 devemos monitorar a norma dos gradientes de cada termo da perda e concentrar mais pontos de colocação próximos à frente de chama observada.
* **Próximos passos:**
  * [ ] Implementar em PyTorch o módulo base `PINN_FisherKPP` com `torch.autograd.grad(..., create_graph=True)`, ativação `nn.Tanh()`, amostragem LHS (`scipy.stats.qmc.LatinHypercube`) e ciclo híbrido `Adam` + `LBFGS`, validando-o primeiro contra uma onda viajante $1\text{D}/2\text{D}$ sintética antes dos dados de imagem.
