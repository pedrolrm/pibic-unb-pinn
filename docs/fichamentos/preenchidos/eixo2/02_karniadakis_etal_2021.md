# [Karniadakis et al., 2021] — Physics-Informed Machine Learning

* **Título Original:** *Physics-informed machine learning*
* **Referência (ABNT):** KARNIADAKIS, George Em; KEVREKIDIS, Ioannis G.; LU, Lu; PERDIKARIS, Paris; WANG, Sifan; YANG, Liu. Physics-informed machine learning. **Nature Reviews Physics**, v. 3, n. 6, p. 422–440, 2021. DOI: 10.1038/s42254-021-00314-5.
* **Eixo Temático:** Eixo 2 — Physics-Informed Neural Networks (PINNs)
* **Links Diretos:** [DOI](https://doi.org/10.1038/s42254-021-00314-5) | [ResearchGate](https://www.researchgate.net/publication/351814752_Physics-informed_machine_learning)
* **Arquivo Local:** N/A (consulta via periódico oficial *Nature Reviews Physics*)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** Após a explosão inicial das PINNs em 2019, surgiram dezenas de variantes arquiteturais, operadores neurais e diagnósticos teóricos revelando falhas de treinamento das PINNs "vanilla" em problemas multiescala, advectivos dominantes, turbulentos ou com frentes de reação muito íngremes (*spectral bias* e patologias de gradiente). Era necessário consolidar os fundamentos conceituais, as ferramentas de software, as soluções de estabilização de treinamento e as fronteiras abertas do Aprendizado de Máquina Informado por Física (*Physics-Informed Machine Learning* — PIML).
* **Tipo de Problema:** `[x] Direto (Forward)` | `[x] Inverso (Descoberta de Parâmetros)` | `[x] Híbrido`
* **Contribuição-chave:** Estabelece a **taxonomia universal dos três vieses físicos** para injetar conhecimento científico em modelos de aprendizado de máquina — **vieses observacionais (*observational biases*), vieses indutivos (*inductive biases*) e vieses de aprendizado (*learning biases*)** —, classifica os regimes de dados vs. física (*small data / lots of physics* até *big data / little physics*), sistematiza as extensões avançadas de PINNs (cPINNs, XPINNs, VPINNs, fPINNs, B-PINNs, *Fourier feature embeddings*, pesos adaptativos de perda) e compara PINNs com Operadores Neurais (DeepONet e Fourier Neural Operator — FNO).

## 2. Formulação da Física Incorporada

* **EDP / Sistema Resolvido:**
  Abrange sistemas gerais de equações diferenciais parciais, integro-diferenciais, fracionárias e estocásticas sobre domínios espaço-temporais complexos $\Omega \times [0, T]$:

$$
\mathcal{F}\!\left(u(\mathbf{x}, t), \nabla u, \nabla^2 u, \dots; \boldsymbol{\lambda}(\mathbf{x}, t)\right) = 0, \quad (\mathbf{x}, t) \in \Omega \times (0, T]
$$

$$
\mathcal{B}\!\left(u(\mathbf{x}, t)\right) = g(\mathbf{x}, t) \;\; \text{em } \partial\Omega \times (0, T], \qquad \mathcal{I}\!\left(u(\mathbf{x}, 0)\right) = h(\mathbf{x}) \;\; \text{em } \Omega
$$

  organizados em um espectro contínuo de cenários científicos:
  1. **Muita física e poucos dados** (problemas clássicos bem-postos de contorno/valor inicial);
  2. **Física parcial e dados esparsos/ruidosos** (regime intermediário — **exatamente o cenário de incêndios florestais reais!**, onde conhecemos a estrutura de reação-difusão-advecção, mas desconhecemos campos de combustível, difusividade efetiva $D$ e vento local $\mathbf{v}$, dispondo de imagens ruidosas);
  3. **Pouca física e muitos dados** (descoberta simbólica de equações ocultas ou aprendizado de operadores caixa-preta).
* **Definição do Resíduo Diferencial ($f$):**
  Discute três formas distintas de formular o resíduo físico no treinamento:
  * **Forma forte pontual (*strong form* via diferenciação automática):** $f_\theta(\mathbf{x}, t) = \mathcal{F}(u_\theta; \boldsymbol{\lambda})$, simples e *mesh-free*, mas exige derivadas de ordem elevada (2ª ordem para difusão).
  * **Forma fraca / variacional (hp-VPINNs / Deep Ritz):** Multiplica a EDP por funções-teste suaves $v_k(\mathbf{x}, t)$ e integra por partes ($\int_\Omega \nabla u_\theta \cdot \nabla v_k \, d\mathbf{x}$), reduzindo a ordem de derivação exigida da rede e lidando melhor com singularidades e frentes abruptas!
  * **Forma discretizada híbrida (CNN/GNN acoplada a estênceis finitos ou volumes finitos):** Útil quando os dados chegam nativamente em grades regulares de pixels/voxels (vídeos de alta resolução).
* **Parâmetros Físicos Aprendidos vs. Fixos:**
  Mostra que os parâmetros desconhecidos $\boldsymbol{\lambda}$ não precisam ser apenas escalares constantes: podem ser **campos espacialmente ou temporalmente variáveis** representados por uma **segunda sub-rede neural** $\boldsymbol{\lambda}_\phi(\mathbf{x}, t)$ (por exemplo, aprender simultaneamente $u_\theta(x,y,t)$ e uma difusividade/velocidade heterogênea ou termo fonte desconhecido $R_\phi(u)$!).
* **Condições Iniciais e de Contorno Impostas:**
  Contrasta formalmente duas maneiras de impor condições iniciais, de contorno e restrições físicas (como positividade $u \in [0, 1]$):
  * **Restrições suaves (*Soft constraints* — Learning Bias):** Penalizações quadráticas na função de perda; fáceis de implementar em qualquer geometria, mas sujeitas a competição de gradientes e satisfação apenas aproximada.
  * **Restrições rígidas (*Hard constraints* — Inductive Bias):** Transformação algébrica da saída da rede (ansatz) para satisfazer *exatamente* a condição inicial ou limites físicos por construção! Exemplo direto para nosso projeto: aplicar $\hat{u}(x,y,t) = \text{sigmoid}(z_\theta(x,y,t)) \in (0,1)$ garante *por arquitetura* que a fração/probabilidade de queima nunca saia do intervalo físico $[0,1]$, ou $\hat{u}(x,y,t) = u_0(x,y) + (1 - e^{-t}) N_\theta(x,y,t)$ impõe a condição inicial do primeiro frame de vídeo com erro zero!

## 3. Arquitetura e Função de Perda

* **Topologia da Rede (MLP, CNN, Fourier Features, camadas, neurônios):**
  Apresenta os três pilares taxonômicos e as arquiteturas modernas para superar limitações do MLP simples:
  1. **Observational Biases:** Dados multimodais e *data augmentation* respeitando simetrias físicas.
  2. **Inductive Biases:** CNNs (invariância translacional em imagens), GNNs (permutação), Redes Equivariantes, Redes Simpléticas/Hamiltonianas e camadas de projeção rígida (*hard constraints*).
  3. **Arquiteturas avançadas para PINNs multiescala:**
     * **Random Fourier Feature Embeddings** (Tancik et al., 2020; Wang et al., 2021): mapeia $\mathbf{x} \mapsto [\cos(2\pi \mathbf{B}\mathbf{x}), \sin(2\pi \mathbf{B}\mathbf{x})]$ antes da primeira camada oculta para vencer o **viés espectral (*spectral bias*)** — a tendência patológica de MLPs padrão aprenderem apenas baixas frequências suaves e borrarem frentes de chama finas!
     * **Decomposição de Domínio (cPINNs e XPINNs):** Divide domínios espaço-temporais grandes ou frentes móveis em subdomínios acoplados por continuidade de fluxo na interface, permitindo paralelização e redes locais menores.
     * **Operadores Neurais (DeepONet e FNO):** Aprendem o mapeamento funcional inteiro entre espaços de dimensão infinita $\mathcal{G}: (u_0(\cdot), \mathbf{v}(\cdot)) \mapsto u(\cdot, t)$, permitindo inferência instantânea em milissegundos para *novos* cenários de incêndio sem retreinar a rede do zero!
* **Funções de Ativação e Inicialização de Pesos:**
  * Além de $\tanh$ e $\sin$ (SIREN), destaca **funções de ativação adaptativas** (*locally/layer-wise adaptive activations*, Jagtap et al., 2020): $\sigma(n a_\ell x)$, onde o fator de inclinação $a_\ell$ é aprendido por camada durante o treino, acelerando drasticamente a convergência e a captura de gradientes abruptos em frentes de propagação!
* **Função de Perda Composta ($\mathcal{L}$):**

$$
\mathcal{L}(\theta, \boldsymbol{\lambda}) = w_{\text{data}} \mathcal{L}_{\text{data}}(\theta) + w_{\text{pde}} \mathcal{L}_{\text{pde}}(\theta, \boldsymbol{\lambda}) + w_{\text{ic}} \mathcal{L}_{\text{ic}}(\theta) + w_{\text{bc}} \mathcal{L}_{\text{bc}}(\theta)
$$

* **Estratégia de Balanceamento de Pesos ($\lambda_{dados}, \lambda_{pde}, \lambda_{ic}, \lambda_{bc}$):**
  Destaca uma das maiores descobertas teóricas da área (Wang, Teng & Perdikaris, 2021 — *Understanding and mitigating gradient pathologies in PINNs* e análise via **Neural Tangent Kernel — NTK**):
  * Operadores diferenciais de 2ª ordem ($\nabla^2 u$ com gradientes altos na frente) geram gradientes $\nabla_\theta \mathcal{L}_{\text{pde}}$ ordens de grandeza maiores e mais rígidos que $\nabla_\theta \mathcal{L}_{\text{ic}}$ ou $\nabla_\theta \mathcal{L}_{\text{data}}$, fazendo o otimizador ignorar a condição inicial ou os dados!
  * **Solução recomendada (Learning Rate Annealing / NTK Adaptive Weights):** Atualizar dinamicamente os pesos $w_k$ a cada poucas épocas igualando as magnitudes médias dos gradientes retropropagados, $\hat{w}_k = \frac{\max_j \|\nabla_\theta \mathcal{L}_j\|}{\overline{|\nabla_\theta \mathcal{L}_k|}}$ (com média móvel exponencial), ou usar pesos pontuais auto-adaptativos (*Self-Adaptive PINNs*, McClenny & Braga-Neto) que aumentam automaticamente o peso nos pontos de colocação localizados exatamente sobre a frente íngreme!

## 4. Estratégia de Treinamento e Amostragem

* **Amostragem de Pontos de Colocação (LHS, Sobol, Aleatório, Adaptativo):**
  * **Residual-based Adaptive Refinement (RAR, introduzido no DeepXDE por Lu et al., 2021):** Em vez de manter pontos de colocação fixos no espaço-tempo, avalia-se periodicamente onde o resíduo $|f_\theta(x,y,t)|$ é maior (tipicamente **exatamente sobre a frente de chama em movimento!**) e adicionam-se novos pontos de colocação nessa região!
* **Otimizadores e Agendamento de Taxa de Aprendizado (Adam, L-BFGS):**
  * Adam com decaimento exponencial de *learning rate* + L-BFGS; também recomenda **treinamento causal / decomposição temporal (*time-marching / sequence-to-sequence PINNs*)** para longos horizontes de tempo, evitando que a PINN tente ajustar instantes finais $t = T$ antes de resolver corretamente a propagação inicial em $t \approx 0$!
* **Framework Computacional (PyTorch, JAX, DeepXDE, TensorFlow):**
  * Cataloga todo o ecossistema maduro de bibliotecas: **DeepXDE** (Lu et al., suportando PyTorch/TensorFlow/JAX), **NVIDIA Modulus (SimNet)**, **SciANN**, **NeuralPDE.jl** (Julia) e **JAX** (diferenciação automática vetorizada de ordem superior `vmap` + `jacrev` ultrarrápida).

## 5. Resultados e Limitações

* **Precisão na Reconstrução e Recuperação de Parâmetros:**
  * Demonstra aplicações bem-sucedidas de PIML em velocimetria oculta de fluidos 3D a partir de vídeos 2D de fumaça/corante (*Hidden Fluid Mechanics*, Raissi et al., *Science*, 2020 — **analogia espetacular com nosso projeto de inferir dinâmica de fogo a partir de vídeos de chama/fumaça!**), hemodinâmica cardiovascular, geofísica, transferência de calor industrial e incerteza Bayesiana (B-PINNs).
* **Baselines Comparados:**
  * Métodos numéricos tradicionais (FEM, FVM, Espectrais), ML puramente orientado por dados (CNNs/U-Nets/LSTMs sem física) e Operadores Neurais (DeepONet/FNO).
* **Métricas Utilizadas:**
  * Erro $\mathcal{L}_2$ relativo, espectro de frequências do erro, autovalores do *Neural Tangent Kernel* (taxa de convergência espectral), custo de treinamento vs. inferência e cobertura de incerteza.
* **Patologias de Treinamento e Limitações (gradientes rígidos, frentes íngremes, custo):**
  1. **Viés espectral (*Spectral bias*):** MLPs padrão suavizam excessivamente frentes finas se não auxiliadas por *Fourier features* ou ativações adaptativas.
  2. **Rigidez de gradientes e não-convexidade severa:** A presença de derivadas de 2ª ordem na perda piora o número de condicionamento da Hessiana.
  3. **Violação de causalidade temporal em domínios longos:** Sem ponderação causal temporal ou janelas de tempo, a PINN pode convergir para soluções triviais espúrias (ex.: $u \equiv 0$ ou $u \equiv 1$) em equações não lineares de propagação de ondas.
  4. **Custo de retreinamento:** Uma PINN padrão aprende *uma* instância específica de incêndio; mudar a ignição exige retreinar (ou fazer *transfer learning* rápido das camadas internas, ou migrar para DeepONet/PINN parametrizada).

## 6. Citações Diretas Úteis

> "Despite great progress in simulating multiphysics problems using the numerical discretization of partial differential equations (PDEs), one still cannot seamlessly incorporate noisy data into existing algorithms, mesh generation remains complex, and high-dimensional problems governed by parameterized PDEs cannot be tackled." (p. 422, Abstract)

> "Specifically, there are three main pathways that can be followed separately or in tandem to accelerate training and enhance generalization of ML models by embedding physics in them: observational biases, inductive biases and learning biases." (p. 423, Seção *How to embed physics in ML*)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Etapa 2` | `[x] Etapa 4` | `[x] Etapa 5`
* **O que aproveitar na implementação:**
  * Referência central já citada no `pre_projeto.md`. Fornece um **kit de soluções práticas anti-falha** para a **Etapa 4**, prevenindo exatamente os problemas que costumam travar projetos de IC com PINNs em propagação de frentes:
    1. **Inductive Bias na saída:** Aplicar função sigmoide escalonada na camada final $\hat{u}(x,y,t) = \text{sigmoid}(z(x,y,t)) \in (0, 1)$ para forçar *por construção* que a intensidade/fração queimada respeite $0 \le u \le 1$ (evitando explosões numéricas no termo logístico $r u(1-u)$!).
    2. **Amostragem Adaptativa (RAR):** Concentrar maior densidade de pontos de colocação perto da borda da máscara de fogo detectada nos vídeos ($0.05 < u < 0.95$), onde $\nabla u$ e $\nabla^2 u$ são intensos, em vez de desperdiçar $95\%$ dos pontos em floresta intacta distante ($u=0$).
    3. **Balanceamento Automático dos Pesos ($\lambda_{\text{pde}}, \lambda_{\text{ic}}, \lambda_{\text{bc}}$):** Em vez de chutar manualmente os multiplicadores da equação da linha 78 do `pre_projeto.md`, usar o balanceamento por norma de gradiente de Wang et al. (citado neste artigo) ou pesos causais temporais!
    4. **Ativação Adaptativa ou Fourier Features leves:** Caso a MLP simples borre excessivamente a frente de fogo na Etapa 5, adicionar um parâmetro treinável de escala $a_\ell$ em $\tanh(a_\ell x)$ custa apenas 4 escalares extras e acelera a nitidez da frente!
* **Adaptações necessárias:**
  * Manter o escopo enxuto para 12 meses de IC: começar com a PINN contínua padrão + saída sigmoide + RAR simples, introduzindo balanceamento de gradiente / Fourier features apenas como melhoria modular documentada nos experimentos de ablação da Etapa 5.
* **Próximos passos:**
  * [ ] Estruturar o texto teórico do relatório de IC usando os três pilares de Karniadakis et al. (2021): *Observational bias* (vídeos térmicos/RGB do Eixo 4), *Inductive bias* (saída restrita a $[0,1]$) e *Learning bias* (resíduo Fisher-KPP / Reação-Difusão-Advecção do Eixo 1).
  * [ ] Implementar rotina de reamostragem adaptativa baseada em resíduo (RAR) a cada $N_{\text{rar}} = 2000$ épocas de Adam na Etapa 4.
