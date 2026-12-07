# [Vogiatzoglou et al., 2024/2025] — Physics-Informed Neural Networks for Parameter Learning of Wildfire Spreading

* **Título Original:** *Physics-informed neural networks for parameter learning of wildfire spreading*
* **Referência (ABNT):** VOGIATZOGLOU, K.; PAPADIMITRIOU, C.; BONTOZOGLOU, V.; AMPOUNTOLAS, K. Physics-informed neural networks for parameter learning of wildfire spreading. **arXiv preprint arXiv:2406.14591v3** (e **Computer Methods in Applied Mechanics and Engineering / Neural Networks**), 2024/2025. 31 p.
* **Eixo Temático:** Eixo 2 — Physics-Informed Neural Networks (PINNs)
* **Links Diretos:** [Página e PDF (arXiv:2406.14591)](https://arxiv.org/abs/2406.14591) | [PDF Direto](https://arxiv.org/pdf/2406.14591.pdf) | [Versão HTML (v3)](https://arxiv.org/html/2406.14591v3)
* **Arquivo Local:** N/A (texto integral de 31 páginas verificado via `arXiv:2406.14591v3`)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** Embora modelos baseados em EDPs reduzidas de conservação de massa e energia capturem a física essencial da propagação de incêndios florestais com custo muito inferior ao de CFD $3\text{D}$, sua aplicação prática em emergências esbarra na impossibilidade de medir diretamente em campo coeficientes efetivos críticos e incertos — especificamente a dispersão térmica/radiativa efetiva ($\mathbf{D}$), a velocidade média efetiva da fase gasosa através da vegetação ($\mathbf{u}$) e o coeficiente global de perda térmica para o ambiente ($\mathrm{U}$).
* **Tipo de Problema:** `[ ] Direto (Forward)` | `[ ] Inverso (Descoberta de Parâmetros)` | `[x] Híbrido` *(foco primário na identificação inversa dos parâmetros físicos $\boldsymbol{\theta}$ simultaneamente à reconstrução/predição contínua dos campos espaço-temporais $[T, E, X]$ como gêmeo digital informado por física)*.
* **Contribuição-chave:** É **a referência mais próxima e diretamente comparável ao nosso projeto de PIBIC na literatura recente**: propõe e valida uma arquitetura compacta de PINN capaz de aprender simultaneamente até **5 parâmetros físicos desconhecidos** ($\boldsymbol{\theta} = [D_x, D_y, u_x, u_y, \mathrm{U}]^\top$) de um sistema acoplado $2\text{D}$ de reação-difusão-advecção de incêndios florestais, demonstrando convergência precisa em 5 estudos de caso — frentes $1\text{D}$ e $2\text{D}$ sintéticas limpas, frentes $1\text{D}$ e $2\text{D}$ sob perturbações estocásticas correlacionadas no tempo, e um incêndio florestal real com **imagens térmicas infravermelhas aéreas** (*Troy Fire*, Califórnia, 2002).

## 2. Formulação da Física Incorporada

* **EDP / Sistema Resolvido:**
  Utiliza o modelo físico reduzido $2\text{D}$ de três variáveis de estado desenvolvido pelo próprio grupo (Vogiatzoglou et al., 2023/2024, estendendo Mandel et al., 2008 ao separar a fase endotérmica de evaporação da umidade da fase exotérmica de oxidação da madeira):
  * $T(x,y,t)$: Temperatura da camada de incêndio ($\text{K}$);
  * $E(x,y,t)$: Fração mássica de combustível endotérmico (umidade/água evaporável);
  * $X(x,y,t)$: Fração mássica de combustível exotérmico (biomassa lenhosa seca).

  As equações governantes acopladas (1 EDP parabólica-advectiva + 2 EDOs cinéticas locais, Equações 1–5, p. 6) são:

$$
\frac{\partial T}{\partial t} = \alpha_1 \left( D_x \frac{\partial^2 T}{\partial x^2} + D_y \frac{\partial^2 T}{\partial y^2} - u_x \frac{\partial T}{\partial x} - u_y \frac{\partial T}{\partial y} \right) - \alpha_2 E r_e(T) + \alpha_3 X r_x(T) - \alpha_4 \mathrm{U} (T - T_a)
$$

$$
\frac{\partial E}{\partial t} = -E \, r_e(T), \qquad \frac{\partial X}{\partial t} = -X \, r_x(T)
$$

  com taxas cinéticas de Arrhenius para desidratação endotérmica ($r_e$) e combustão exotérmica limitada pela disponibilidade/frequência de oxigênio $r_o$ ($r_x$):

$$
r_e(T) = c_1 \exp\!\left(-\frac{b_1}{T}\right), \qquad r_x(T) = \frac{c_2 \exp(-b_2/T) \, r_o}{c_2 \exp(-b_2/T) + r_o}
$$

  *(Importante: todo o sistema é **convertido para forma adimensional** antes de ser entregue à PINN — Seção 4.1, p. 13 — garantindo que $T, E, X \in \mathcal{O}(1)$ e estabilizando o treinamento neural!)*

* **Definição do Resíduo Diferencial ($f$):**
  Para a saída tripla da rede $\hat{\mathcal{P}}(x,y,t) = [\hat{T}, \hat{E}, \hat{X}]^\top$, definem-se três resíduos pontuais via diferenciação automática ($\mathcal{F}_1, \mathcal{F}_2, \mathcal{F}_3$, Eqs. 9–11, pp. 10–11):

$$
\mathcal{F}_1 := \frac{\partial \hat{T}}{\partial t} - \alpha_1 \left( D_x \hat{T}_{xx} + D_y \hat{T}_{yy} - u_x \hat{T}_x - u_y \hat{T}_y \right) + \alpha_2 \hat{E} r_e(\hat{T}) - \alpha_3 \hat{X} r_x(\hat{T}) + \alpha_4 \mathrm{U}(\hat{T} - T_a) = 0
$$

$$
\mathcal{F}_2 := \frac{\partial \hat{E}}{\partial t} + \hat{E} r_e(\hat{T}) = 0, \qquad \mathcal{F}_3 := \frac{\partial \hat{X}}{\partial t} + \hat{X} r_x(\hat{T}) = 0
$$

* **Parâmetros Físicos Aprendidos vs. Fixos:**
  * **Parâmetros cinéticos e termofísicos fixos:** $\alpha_1, \alpha_2, \alpha_3, \alpha_4$ (constantes geométricas/capacidade térmica da vegetação), $c_1, c_2, b_1, b_2, r_o$ e temperatura ambiente $T_a$.
  * **Parâmetros físicos aprendidos ($\boldsymbol{\theta}$):**
    * Em $1\text{D}$ (Casos 1 e 2): $\boldsymbol{\theta} = [D, u, \mathrm{U}]^\top \in \mathbb{R}^3$.
    * Em $2\text{D}$ (Casos 3, 4 e 5): $\boldsymbol{\theta} = [D_x, D_y, u_x, u_y, \mathrm{U}]^\top \in \mathbb{R}^5$ — permitindo **difusão anisotrópica** ($D_x \neq D_y$, que captura a diferença física entre espessura longitudinal e comprimento lateral da frente e vórtices alinhados ao escoamento!) e **vetor vento $2\text{D}$** $(u_x, u_y)$, além da perda convectiva/radiativa vertical $\mathrm{U}$! Todos os parâmetros desconhecidos são inicializados de forma cega em $1.0$.
* **Condições Iniciais e de Contorno Impostas:**
  * **Casos 1 a 4 (sintéticos):** Ignição gaussiana $T(\mathbf{x}, 0) = T_p \exp\!\left(-\frac{\|\mathbf{x}-\mathbf{x}_0\|^2}{\gamma^2}\right) + T_a$, combustível uniforme $E(\mathbf{x},0)=E_0, X(\mathbf{x},0)=X_0$, e contorno Dirichlet não perturbado ($T = T_a, E = E_0, X = X_0$ em $\partial\Omega$).
  * **Caso 5 (Incêndio Real — Troy Fire):** Condição inicial de temperatura extraída diretamente da matriz de imagem térmica aérea *FireMapper™* às 14h46 ($t=0$), mapa inicial de umidade $E(\mathbf{x},0)$ derivado das 6 classes de vegetação do mapa *LANDFIRE 13FBFM* ($5\%$ a $25\%$, Tabela 2), e **condições de contorno de fluxo aberto (*open outflow boundary conditions*)** para permitir que o fogo atravesse suavemente a janela recortada da imagem!

## 3. Arquitetura e Função de Perda

* **Topologia da Rede (MLP, CNN, Fourier Features, camadas, neurônios):**
  * **Arquitetura surpreendentemente compacta e eficiente (MLP pura):**
    * $1\text{D}$: Camada de entrada com $2$ neurônios $(x, t) \to$ **$4$ camadas ocultas com $20$ neurônios cada** $\to$ camada de saída com $3$ neurônios $[\hat{T}, \hat{E}, \hat{X}]^\top$.
    * $2\text{D}$: Camada de entrada com $3$ neurônios $(x, y, t) \to$ **$4$ camadas ocultas com $20$ neurônios cada** $\to$ camada de saída com $3$ neurônios $[\hat{T}, \hat{E}, \hat{X}]^\top$, totalizando apenas **$1\,403$ pesos e vieses treináveis** ($\mathbf{A} \in \mathbb{R}^{1403}$, p. 21)! Os autores demonstram que essa rede enxuta evita *overfitting* em dados esparsos/ruidosos e alinha-se perfeitamente ao tamanho do conjunto de treinamento.
* **Funções de Ativação e Inicialização de Pesos:**
  * Função de ativação **sigmoide logística** $\sigma(z) = \frac{1}{1 + e^{-z}}$ em todas as camadas ocultas ($C^\infty$, limitada entre $0$ e $1$, muito adequada para variáveis de estado adimensionalizadas em $[0,1]$).
* **Função de Perda Composta ($\mathcal{L}$):**
  Combina perda supervisionada nos dados ($\mathcal{L}_{D|S}$), perda não supervisionada do resíduo das 3 equações ($\mathcal{L}_{\text{PDE}|U}$) e perda de condições iniciais e de contorno ($\mathcal{L}_{B,I|U}$) em norma $\mathcal{L}_2$ (MSE, Eqs. 12–15, pp. 10–12):

$$
\mathcal{L}(\boldsymbol{\theta}, \mathbf{A}) = \lambda_S \, \mathcal{L}_{D|S}(\mathbf{A}) + \lambda_U \, \mathcal{L}_{\text{PDE}|U}(\boldsymbol{\theta}, \mathbf{A}) + \mathcal{L}_{B,I|U}(\boldsymbol{\theta}, \mathbf{A})
$$

$$
\mathcal{L}_{D|S} = \frac{1}{N_D} \sum_{i=1}^{N_D} \left\| \hat{\mathcal{P}}(\mathbf{x}_i) - \mathcal{P}(\mathbf{x}_i) \right\|_2^2, \qquad \mathcal{L}_{\text{PDE}|U} = \frac{1}{N_{\text{PDE}}} \sum_{j=1}^{N_{\text{PDE}}} \left( |\mathcal{F}_1|^2 + |\mathcal{F}_2|^2 + |\mathcal{F}_3|^2 \right)
$$

* **Estratégia de Balanceamento de Pesos ($\lambda_{dados}, \lambda_{pde}, \lambda_{ic}, \lambda_{bc}$):**
  *Graças à **adimensionalização prévia** de todas as equações e variáveis de estado*, pesos simples $\lambda_S = 1.0$ e $\lambda_U = 1.0$ mostraram-se robustos e bem condicionados em todos os 5 estudos de caso!

## 4. Estratégia de Treinamento e Amostragem

* **Amostragem de Pontos de Colocação (LHS, Sobol, Aleatório, Adaptativo):**
  * Malha espaço-temporal uniforme:
    * Em $1\text{D}$: estudo sistemático de ablação da densidade amostral (Tabela 1, p. 17): Caso 1A ($80\,601$ pts, $dx=0.5\text{ m}, dt=0.5\text{ s}$, $15\text{ h}$ CPU), **Caso 1 ótimo ($20\,301$ pts, $dx=1\text{ m}, dt=1\text{ s}$, $4\text{ h}$ CPU)**, Caso 1B ($5\,151$ pts, $2\text{ h}$) e Caso 1C ultra-esparso ($861$ pts, $dx=5\text{ m}, dt=5\text{ s}$, $0.5\text{ h}$).
    * Em $2\text{D}$ ($x, y \in [0, 100]\text{ m}$, $t \in [0, 200]\text{ s}$): amostragem a cada $dx = dy = 4\text{ m}$ e $dt = 4\text{ s}$, totalizando **$34\,476$ pontos de treinamento** por variável ($11\text{ h}$ em CPU AMD Threadripper 32-core, sem usar GPU!).
* **Otimizadores e Agendamento de Taxa de Aprendizado (Adam, L-BFGS):**
  * **Estratégia em duas fases crucial:**
    1. **Adam** com taxa de aprendizado baixa e estável $\eta = 0.0003$ ($3\times 10^{-4}$) por $20\,000\text{–}40\,000$ iterações em $1\text{D}$ e **$60\,000$ iterações em $2\text{D}$** (exploração suave que rapidamente corrige $u_x, u_y$, inclusive recuperando parâmetros caso visitem valores negativos transientes!).
    2. **L-BFGS** na fase final: os autores mostram (Fig. 2 e Fig. 8, pp. 15 e 21) que a informação de curvatura de 2ª ordem (aproximação da Hessiana) do L-BFGS é **indispensável** para fazer os parâmetros mais sensíveis ($D_x, D_y, \mathrm{U}$) convergirem até o valor exato!
* **Framework Computacional (PyTorch, JAX, DeepXDE, TensorFlow):**
  * Pré-processamento de imagens térmicas e geração do solver de diferenças finitas (*central differences* para difusão + *upwind* para advecção) em MATLAB; treinamento da PINN com diferenciação automática em workstation Windows 64-bit (CPU 32 cores; facilmente acelerável em $10\text{–}30\times$ em GPU moderna com PyTorch/JAX!).

## 5. Resultados e Limitações

* **Precisão na Reconstrução e Recuperação de Parâmetros:**
  * **Caso 1 ($1\text{D}$ limpo):** Verdadeiro $\boldsymbol{\theta}^* = [0.41, 0.25, 0.61]^\top \implies$ Estimado $\hat{\boldsymbol{\theta}} = [0.408, 0.250, 0.610]^\top$ (erro $< 0.5\%$!). Mesmo com $4\times$ menos dados que o Caso 1A, a precisão é idêntica.
  * **Caso 2 ($1\text{D}$ com flutuações estocásticas gaussianas correlacionadas no tempo nos parâmetros, $\delta_\varphi = 5\%, \zeta_\varphi = 0.005$, variações de $\sim 15\%$):** Estimado $\hat{\boldsymbol{\theta}} = [0.44, 0.242, 0.613]^\top$, recuperando fielmente as médias nominais!
  * **Caso 3 ($2\text{D}$ limpo, geometria parabólica/*horseshoe* de chama livre):** Verdadeiro $\boldsymbol{\theta}^* = [0.74, 0.41, 0.35, 0.20, 0.40]^\top \implies$ Estimado $\hat{\boldsymbol{\theta}} = [0.724, 0.410, 0.350, 0.200, 0.382]^\top$.
  * **Caso 4 ($2\text{D}$ com flutuações estocásticas de $\sim 15\%$):** Estimado $\hat{\boldsymbol{\theta}} = [0.771, 0.449, 0.351, 0.200, 0.400]^\top$.
  * **Caso 5 (Incêndio Real — Troy Fire, 19/06/2002, janela de 6 minutos entre 14h46 e 14h52 captada pelo sensor aéreo *FireMapper™*):** Parâmetros de referência $\boldsymbol{\theta}^* = [0.10, 0.15, 0.05, 0.07, 1.10]^\top \implies$ Estimado $\hat{\boldsymbol{\theta}} = [0.102, 0.165, 0.022, 0.054, 1.12]^\top$, reproduzindo com boa aderência o perímetro final real da frente de fogo às 14h52 (Fig. 14b, p. 27).
* **Baselines Comparados:**
  * Soluções explícitas de alta fidelidade por diferenças finitas (*central + upwind*), ajuste por mínimos quadrados clássico (usado para gerar a referência do Caso 5) e comparação direta contra o perímetro térmico real do *Troy Fire*.
* **Métricas Utilizadas:**
  * Erro absoluto/relativo de convergência de cada componente do vetor $\hat{\boldsymbol{\theta}}$, perda MSE residual + dados, perfis transversais espaciais de temperatura em $t=0.5$ e $t=1.0$, e sobreposição visual do perímetro final da linha de fogo.
* **Patologias de Treinamento e Limitações (gradientes rígidos, frentes íngremes, custo):**
  1. **Limitação metodológica crucial no Caso 5 (oportunidade direta para nossa IC!):** Como o avião *FireMapper™* só tinha 2 imagens térmicas espaçadas por 6 minutos (14h46 e 14h52) e não havia medição espacial contínua de $E$ e $X$, os autores *primeiro ajustaram uma simulação substituta (surrogate dataset) por mínimos quadrados entre as duas imagens e depois treinaram a PINN sobre esse dataset substituto* (pp. 25–26)! Ao usarmos **vídeos contínuos de drones/torres (FLAME, FLAME 2, Boreal, FIgLib)** com alta taxa de quadros, poderemos treinar a PINN **diretamente nas observações temporais reais**, sem precisar de solver intermediário!
  2. **Domínios espaço-temporais pequenos ($100\text{ m} \times 100\text{ m}$, $200\text{ s}\text{–}360\text{ s}$) e terreno plano:** Escalar a MLP simples de 4 camadas $\times$ 20 neurônios para quilômetros ou horas exige redes maiores, decomposição de domínio e inclusão explícita de topografia.

## 6. Citações Diretas Úteis

> "The innovative aspect lies in restricting the learning process to obey the physical constraints of the dynamic system directly into the training phase, thereby capturing the physics underlying it... Particularly, PiNNs unveiled great efficiency in identifying nominal values using both synthetic and empirical wildfire event data from the Troy fire in California." (p. 28, Seção 5)

> "Specifically, as illustrated in Figure 8, certain model parameters ($u_x, u_y$) reached their nominal values before 30.000 iterations, while the remaining parameters ($D_x, D_y, \mathrm{U}$) required additional steps to achieve complete alignment. The L-BFGS algorithm, taking advantage of the Hessian matrix, accelerated the convergence rate (particularly for the three sensitive parameters) following the completion of the Adam algorithm." (p. 21, Seção 4.3.1)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Etapa 2` | `[x] Etapa 4` | `[x] Etapa 5`
* **O que aproveitar na implementação:**
  * **Artigo-guia prático número 1 para a Etapa 4 do nosso projeto** (já citado no `pre_projeto.md`)! Entrega receitas hiperparâmetros já testadas e validadas especificamente em propagação $2\text{D}$ de incêndios:
    1. **Adimensionalizar SEMPRE a EDP antes do treino:** Foi isso que permitiu usar $\lambda_{\text{dados}} = \lambda_{\text{pde}} = 1.0$ sem instabilidade numérica!
    2. **Topologia inicial enxuta:** $3$ entradas $(x,y,t) \to 4 \text{ camadas} \times 20 \text{ neurônios}$ (ou $32\text{–}64$ neurônios para vídeos reais mais detalhados) com função suave (`Sigmoid` ou `Tanh`) é suficiente para capturar frentes parabólicas (*horseshoe*) $2\text{D}$!
    3. **Difusão Anisotrópica $(D_x, D_y)$:** Excelente ideia para nossa Etapa 2! Substituir $D\nabla^2 u$ escalar por $D_x u_{xx} + D_y u_{yy}$ adiciona apenas 1 escalar treinável e permite capturar o espalhamento diferencial na direção do vento vs. flancos.
    4. **Receita de otimização comprovada:** `Adam(lr=3e-4)` para descobrir rápido a velocidade de advecção $(v_x, v_y)$, obrigatoriamente seguido de `L-BFGS` para cravar a difusividade $(D_x, D_y)$ e taxas reativas/dissipativas!
* **Adaptações necessárias:**
  * Diferentemente do estudo sintético de Vogiatzoglou et al. (onde a perda supervisionada $\mathcal{L}_{D|S}$ media $[T, E, X]$ simultaneamente), em nossos vídeos reais (Etapa 3) teremos medição observacional direta **apenas de $u(x,y,t)$** (intensidade/fração queimada), enquanto o combustível $F(x,y,t)$ será observado apenas em $t=0$ ($F(x,y,0) = 1$ nas áreas vegetadas) e inferido como variável latente pelo resíduo da EDP (ou eliminaremos $F$ no modelo mínimo Fisher-KPP).
* **Próximos passos:**
  * [ ] Reproduzir um experimento sintético $2\text{D}$ análogo ao Caso 3 de Vogiatzoglou et al. ($100\text{ m} \times 100\text{ m}$, MLP $4\times 20$, `Adam(lr=3e-4)` + `L-BFGS`) em GPU via PyTorch, testando a recuperação de $(D_x, D_y, v_x, v_y, r)$ quando apenas $u(x,y,t)$ é observado na perda de dados!
