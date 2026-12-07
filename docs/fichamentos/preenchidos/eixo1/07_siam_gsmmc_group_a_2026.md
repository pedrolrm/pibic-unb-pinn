# [SIAM GSMMC Group A, 2026] — Fire Containment: PDE Modeling of Wildfire Spread (Fisher-KPP & Reaction-Diffusion)

* **Título Original:** *GSMMC 2026 Group A: Fire Containment* (Relatório Técnico: *PDE Modeling of Wildfire Spread & Containment Strategies*)
* **Referência (ABNT):** CHEN, Nuo; KHATUN, Tajkera; NURMINEN, Terhi; ELEE, Solari; GILLANDERS, Tomás; NGUYEN, Van Hoang; TAYLOR, W. Hayden. **GSMMC Group A: Fire Containment**. Philadelphia: Society for Industrial and Applied Mathematics (SIAM), Graduate Student Mathematical Modeling Camp (GSMMC), 2026. Relatório Técnico.
* **Eixo Temático:** Eixo 1 — Modelagem Matemática Clássica e Equações de Reação-Difusão-Advecção
* **Links Diretos:** [PDF Oficial (SIAM)](https://www.siam.org/media/yjwdavuz/gsmmc_group_a__fire_containment_report.pdf)
* **Arquivo Local:** N/A (consulta via portal oficial SIAM)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** A teoria matemática clássica de contenção de incêndios (como o problema variacional de Bressan de construir uma barreira/aceiro em tempo real com velocidade finita para cercar uma região em expansão) historicamente apoiava-se em modelos puramente geométricos isotrópicos (discos em expansão de Huygens), desconectados da dinâmica física governada por equações diferenciais parciais com depleção finita de combustível e ventos variáveis/estocásticos.
* **Objetivo principal:** Construir uma hierarquia progressiva de modelos matemáticos de propagação de incêndios florestais — partindo da expansão geométrica de Huygens, passando pela **equação de Fisher-KPP com advecção** até um **sistema acoplado de reação-difusão-advecção com exaustão de combustível e vento estocástico dependente do tempo** — e testar sobre essas EDPs algoritmos geométricos e matriciais de construção dinâmica de barreiras de contenção para minimizar a área total queimada.
* **Tipo de modelo (Físico, Empírico, Quase-empírico, Análogo Matemático):** **Híbrido Análogo Matemático $\to$ Quase-Físico Estocástico baseado em EDPs** (combina a equação fenomenológica de Fisher-KPP e o sistema termoquímico reduzido de Mandel et al., 2008 com formulação estocástica temporal para o campo de vento e controle geométrico de barreiras).

## 2. Formulação Matemática e Física

* **Variáveis de Estado e Domínio Espaço-Temporal:**
  Em domínio espacial planar $\Omega \subset \mathbb{R}^2$ e tempo $t \ge 0$:
  * **Nível 1 (Modelo Fenomenológico Fisher-KPP Advectivo):** Variável escalar normalizada $u(x,y,t) \in [0, 1]$, representando a intensidade local de fogo ou estado/fração de ignição.
  * **Nível 2 (Modelo Físico Acoplado Temperatura-Combustível):** Par $(T(x,y,t), F(x,y,t))$, onde $T$ representa a anomalia/temperatura da camada em combustão (proxy de intensidade ativa do fogo) e $F \in [0, 1]$ representa a proporção remanescente de combustível vegetal disponível.
  * **Vento Estocástico $\mathbf{u}(t)$ (ou $\mathbf{v}(t)$):** Campo vetorial dependente do tempo com flutuações estocásticas em módulo (velocidade) e direção angular $\theta_w(t)$.
* **Equações Governantes (EDPs / EDOs):**
  1. **Modelo Base Fisher-KPP com Advecção pelo Vento:**

$$
\frac{\partial u}{\partial t} = D \nabla^2 u - \mathbf{v}(t) \cdot \nabla u + r \, u (1 - u)
$$

  onde $D \nabla^2 u$ modela a difusão espacial de calor e brasas de curto alcance, $-\mathbf{v}(t)\cdot\nabla u$ modela a advecção imposta pela dinâmica do vento e $r u(1-u)$ é o termo logístico de reação autossustentada de Fisher-KPP sobre combustível fresco.

  2. **Modelo Acoplado Reação-Difusão-Advecção com Depleção de Combustível (inspirado em Mandel et al., 2008):**

$$
\frac{\partial T}{\partial t} = D \nabla^2 T - \mathbf{u}(t) \cdot \nabla T - \lambda T + q \, F \, r(T)
$$

$$
\frac{\partial F}{\partial t} = -\beta \, F \, r(T)
$$

  em que $-\lambda T$ contabiliza a dissipação/resfriamento convectivo para o ambiente, $q$ é o calor liberado pela combustão, $\beta$ é a taxa de consumo de biomassa e $r(T)$ é a função de ativação térmica (nula abaixo de um limiar de ignição $T_{\text{ign}}$ ou com offset de Arrhenius suave para evitar combustão fria).

  3. **Modelagem de Barreiras / Aceiros (*Firebreaks*) e Vento Estocástico:**
     * A construção dinâmica de uma barreira $\gamma(t)$ com velocidade máxima de equipe/máquina $\sigma_b$ (comprimento construído $\|\dot{\gamma}(t)\| \le \sigma_b$) é acoplada diretamente à EDP zerando localmente o combustível ($F(x,y,t) = 0$) e/ou impondo condição de bloqueio difusivo ao longo da curva $\gamma(t)$.
     * O vetor vento $\mathbf{u}(t) = U(t)(\cos\theta_w(t), \sin\theta_w(t))$ evolui via processo estocástico em tempo contínuo (tipo Ornstein-Uhlenbeck / passeio aleatório amortecido para velocidade e ângulo), capturando rajadas e mudanças realistas de direção durante o combate.

* **Termos de Difusão, Advecção (Vento/Declive) e Reação (Combustão):**
  * **Comparação direta entre reação logística (Fisher-KPP) e reação com depleção ($T\text{-}F$):** O relatório evidencia matematicamente a diferença estrutural entre ambos: na Fisher-KPP, o estado atrás da frente permanece indefinidamente em $u = 1$ (platô saturado representando toda a região já atingida pelo fogo), enquanto no modelo acoplado $(T, F)$ o esgotamento $F \to 0$ desliga a fonte $q F r(T)$ e o termo $-\lambda T$ resfria o interior queimado ($T \to 0$), formando um **anel/pulso ativo de chama** que avança para fora deixando cinzas frias no interior!
  * **Advecção Estocástica:** Desloca e alonga assimetricamente o pulso de chama na direção instantânea $\mathbf{u}(t)$; variações estocásticas de direção provocam alargamento dos flancos e podem fazer o fogo contornar barreiras projetadas sob hipótese ingênua de vento constante.
* **Condições Iniciais e de Contorno:**
  * Ignição localizada no centro do domínio (ex.: disco unitário ou perfil gaussiano suave $u(\mathbf{x}, 0) = u_0(\mathbf{x})$, com combustível inicial $F(\mathbf{x}, 0) = 1$ fora de obstáculos preexistentes) e condições de contorno absorventes/Neumann homogêneas nas bordas distantes da caixa computacional.
* **Hipóteses Simplificadoras:**
  * Terreno plano com difusividade escalar homogênea $D$ nos testes comparativos de contenção; barreira idealmente indestrutível (sem salto por *spotting* de longa distância sobre o aceiro, desde que a largura discretizada da barreira bloqueie o estêncil difusivo).

## 3. Parâmetros Físicos e Escalas

* **Parâmetros do Combustível (umidade, densidade, carga):**
  * Representados de forma agregada pela densidade normalizada inicial $F_0 = 1$, parâmetro energético $q$, taxa de exaustão $\beta$ e temperatura crítica de ignição $T_{\text{ign}}$ (que reflete indiretamente a umidade do combustível: maior umidade $\implies$ maior $T_{\text{ign}}$ e menor $q$).
* **Parâmetros Ambientais e Dinâmicos ($D$, $r$, $v$):**
  * Coeficiente de difusão térmica/brasas $D$, taxa logística $r$, taxa de perda de calor $\lambda$, velocidade média e variância/tempo de correlação do processo estocástico de vento $\mathbf{u}(t)$, e velocidade máxima de construção da barreira $\sigma_b$.
* **Adimensionalização e Análise de Velocidade de Frente:**
  * Conecta diretamente a velocidade teórica mínima de onda viajante da equação Fisher-KPP advectiva na direção $\hat{\mathbf{n}}$,

$$
c(\hat{\mathbf{n}}) = \mathbf{v}\cdot\hat{\mathbf{n}} + 2\sqrt{D r}
$$

  com o **problema da velocidade crítica de contenção de Bressan**: no modelo geométrico isotrópico com velocidade radial $v_f$, sabe-se que uma equipe única construindo barreira precisa de velocidade $\sigma_b > 2 v_f$ (ou estratégias espirais/cone específicas) para cercar o incêndio em tempo finito. O relatório investiga como a advecção $\mathbf{v}(t)$ e a difusão $D\nabla^2 u$ alteram essa razão crítica $\sigma_b / c_{\text{frente}}$.

## 4. Resolução Numérica / Analítica e Validação

* **Método de Solução (Diferenças Finitas, Volumes Finitos, Analítico):**
  * Solução numérica das EDPs $2\text{D}$ em grade espacial por **Diferenças Finitas** (Laplaciano de 5 pontos e diferenças *upwind* para o termo advectivo $-\mathbf{u}(t)\cdot\nabla T$) acoplada à atualização passo a passo da máscara espacial da barreira construída pelos algoritmos de contenção:
    1. *Free-Burning Fire Boundary Containment Algorithm* (antecipação do contorno livre);
    2. *Geometric Firefighter's Algorithm*;
    3. *"Ice Cream Cone" Containment Algorithm* (envoltória tangente em forma de casquinha de sorvete para frentes circulares/elípticas sob vento);
    4. *SVD (Singular Value Decomposition) Containment Algorithm* (usa os eixos principais da decomposição em valores singulares da distribuição espacial ativa do incêndio para orientar dinamicamente a barreira sob vento variável!).
  * A área total contida/queimada é avaliada analítico-numericamente aplicando o **Teorema de Green** ($\text{Área} = \frac{1}{2}\oint_{\partial \Omega_b} (x\,dy - y\,dx)$) sobre o polígono fechado da barreira e integrando a fração de combustível consumido $\iint_{\Omega} (1 - F(x,y,t_{\infty}))\,dx\,dy$.
* **Assimilação de Dados (se aplicável):**
  * Embora não implemente assimilação estatística de sensores externos, o algoritmo baseado em **SVD** atua como um extrator geométrico em tempo real dos eixos principais de propagação a partir de *snapshots* matriciais $2\text{D}$ do campo $T(x,y,t)$ — técnica diretamente aplicável a máscaras de imagens na Etapa 3/5 do nosso projeto!
* **Cenários de Teste / Dados Experimentais:**
  * Baterias comparativas de simulações numéricas $2\text{D}$ confrontando: (i) vento nulo vs. vento constante vs. vento estocástico variante no tempo; (ii) modelo geométrico de Huygens vs. Fisher-KPP vs. sistema acoplado $(T, F)$; e (iii) eficiência dos 4 algoritmos de contenção em função da razão de velocidade barreira/fogo.

## 5. Resultados e Limitações

* **Comportamento Qualitativo e Quantitativo:**
  * Demonstra que estratégias geométricas estáticas (como o *Ice Cream Cone* alinhado à direção inicial do vento) são altamente eficientes sob vento constante, mas **podem falhar catastroficamente (escape da frente pelas bordas da barreira)** quando o vento sofre rotações estocásticas realistas; métodos adaptativos orientados pelo estado instantâneo do campo (como SVD e rastreamento dinâmico de contorno) mostram robustez superior.
  * Confirma que a equação Fisher-KPP com advecção é um excelente modelo reduzido para a **envoltória externa** da região queimada, enquanto o sistema acoplado $(T, F)$ é indispensável quando se deseja distinguir a frente ativa em chamas da região interna já extinta.
* **Pontos Fortes:**
  * **Alinhamento quase 1-para-1 com a formulação matemática do nosso `pre_projeto.md`!** Reúne no mesmo documento exatamente a progressão metodológica da nossa Etapa 2: Fisher-KPP $2\text{D} \to$ Advecção por vento $\to$ Reação-Difusão com combustível $F \to$ Flutuações estocásticas de vento.
  * Introduz métricas geométricas elegantes (SVD dos quadros espaciais para extrair direção principal e excentricidade da frente; Teorema de Green para área contida).
* **Limitações (custo computacional, perda de generalização, estado estacionário):**
  * Estudo puramente direto (*forward modeling*) com parâmetros sintéticos arbitrados: não resolve o **problema inverso** de aprender $(D, r, \lambda, \beta, \mathbf{u}(t))$ a partir de sequências reais de vídeo/imagens — lacuna que constitui exatamente a contribuição científica da nossa PINN!

## 6. Citações Diretas Úteis

> "In this report, we investigate the existing literature on the subject, and propose a model for wildfire spread which includes the effects of fuel and wind, as well as a stochastic time-dependent wind formulation that captures temporal variations in wind speed and direction." (Seção 1, Introduction)

> "The stochastic wind model enables comparisons of wildfire spread under constant and time-dependent wind conditions, providing insight into the influence of realistic atmospheric variability on fire propagation." (Seção 1, Introduction)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Justificativa` | `[x] Etapa 2` | `[x] Etapa 5`
* **O que aproveitar na formulação:**
  * Valida integralmente a **hierarquia de modelos da Etapa 2** do `pre_projeto.md` (Equações das linhas 68 e 72 do pré-projeto):
    1. Modelo base: $\frac{\partial u}{\partial t} + \mathbf{v}\cdot\nabla u = D\nabla^2 u + r u(1-u)$ (perfeito para máscaras cumulativas de área queimada).
    2. Modelo com depleção: sistema $(T, F)$ acoplado (perfeito para máscaras térmicas instantâneas da frente ativa).
    3. Vento estocástico: sugere modelar a incerteza ambiental não apenas como ruído branco aditivo $\sigma\eta(x,y,t)$ na EDP, mas também como flutuação estocástica de Ornstein-Uhlenbeck no vetor velocidade efetivo $\mathbf{v}(t)$!
  * Na **Etapa 3 e Etapa 5**, podemos usar a ideia de **SVD sobre as máscaras binárias/escalares $u(x,y,t_k)$** dos vídeos de drones para estimar automaticamente o eixo principal de propagação (direção efetiva do vento $\hat{\mathbf{v}}$) e a velocidade de expansão longitudinal vs. transversal antes mesmo de iniciar o treino da PINN!
* **Adaptações necessárias:**
  * Em atenção ao sinal na convenção euleriana: na mecânica dos meios contínuos, o transporte de um escalar na direção do vetor velocidade $\mathbf{v}$ escreve-se $\frac{\partial u}{\partial t} + \mathbf{v}\cdot\nabla u = D\nabla^2 u + f(u)$ (ou seja, $\frac{\partial u}{\partial t} = D\nabla^2 u - \mathbf{v}\cdot\nabla u + f(u)$, exatamente como no relatório SIAM e no `pre_projeto.md`). Manter atenção redobrada a esse sinal ($-\mathbf{v}\cdot\nabla u$ no lado direito $\iff +\mathbf{v}\cdot\nabla u$ no lado esquerdo) na codificação do resíduo da PINN para não inverter a direção aprendida do vento!
* **Próximos passos:**
  * [ ] Adotar a convenção de sinais verificada ($\mathcal{R}_{\text{pde}} = u_t + v_x u_x + v_y u_y - D(u_{xx} + u_{yy}) - r u(1-u) = 0$) na implementação PyTorch da Etapa 4.
  * [ ] Testar extração via SVD da direção dominante de propagação em sequências de máscaras de fogo como inicialização inteligente (*warm start*) de $(v_x, v_y)$ na PINN.
