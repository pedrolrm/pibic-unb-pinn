# Índice Geral de Fichamentos — PIBIC UnB (PINNs para Incêndios Florestais)

Este diretório reúne os **17 fichamentos técnicos completos**, organizados nos **4 Eixos Temáticos** do projeto de Iniciação Científica (*Redes Neurais Informadas por Física para Modelagem da Propagação de Incêndios em Florestas*), elaborados seguindo rigorosamente os templates oficiais em [`../modelos/`](../modelos/) e conectados diretamente às etapas do [`pre_projeto.md`](../../relatorio/pre_projeto.md).

---

## Eixo 1 — Modelagem Matemática Clássica e Equações de Reação-Difusão-Advecção

Fundamenta o comportamento físico e fenomenológico da propagação de incêndios superficiais, desde o modelo operacional clássico de conservação de energia de Rothermel até sistemas acoplados de equações diferenciais parciais (Fisher-KPP e Reação-Difusão-Advecção com depleção de combustível).

| # | Artigo / Relatório | Tipo de Modelo | Papel Principal no Projeto de IC | Fichamento |
| :-: | :--- | :--- | :--- | :--- |
| 01 | **Rothermel (1972)** — *Research Paper INT-115* | Quase-empírico ($1\text{D}$ estacionário) | Equação clássica de taxa de propagação ($R$), intensidade de reação ($I_R$) e amortecimento cúbico por umidade $\eta_M(M_f/M_x)$. | [`eixo1/01_rothermel_1972.md`](./eixo1/01_rothermel_1972.md) |
| 02 | **Andrews (2018)** — *RMRS-GTR-371* | Quase-empírico + Geometria Elíptica $2\text{D}$ | Manual definitivo de Rothermel/Albini, Fator de Ajuste de Vento (WAF), elipse $2\text{D}$ $R(\omega)$ e espessura da zona de chama $D_f = R \cdot t_r$. | [`eixo1/02_andrews_2018.md`](./eixo1/02_andrews_2018.md) |
| 03 | **Sullivan (2009) — Parte 1** (*IJWF*, 18(4), 349–368) | Revisão: Físicos e Quase-Físicos | Taxonomia da área, química da celulose e prova quantitativa do custo proibitivo de CFD $3\text{D}$ (WFDS $\sim 450\times$ mais lento que tempo real; FIRETEC $\Delta t = 0.002\text{ s}$). | [`eixo1/03_sullivan_2009_parte1.md`](./eixo1/03_sullivan_2009_parte1.md) |
| 04 | **Sullivan (2009) — Parte 2** (*IJWF*, 18(4), 369–386) | Revisão: Empíricos e Quase-Empíricos | Limite de generalização de modelos empíricos, erros de escala laboratorial e patologia física $R > U$ em funções convexas de vento. | [`eixo1/04_sullivan_2009_parte2.md`](./eixo1/04_sullivan_2009_parte2.md) |
| 05 | **Sullivan (2009) — Parte 3** (*IJWF*, 18(4), 387–403) | Revisão: Análogos Matemáticos e Simulação | Comparação Vetorial (Huygens/Richards/FARSITE) vs. Raster/Autômatos Celulares vs. Reação-Difusão contínua e Level-Set. | [`eixo1/05_sullivan_2009_parte3.md`](./eixo1/05_sullivan_2009_parte3.md) |
| 06 | **Mandel et al. (2008)** (*Math. Comput. Simul.*, 79(3)) | EDP Quase-Física $(T, S)$ + EnKF | Sistema acoplado Temperatura-Combustível com Arrhenius modificado ($T - T_a$, sem *cold boundary problem*) e adimensionalização em $(\lambda, \beta)$. | [`eixo1/06_mandel_etal_2008.md`](./eixo1/06_mandel_etal_2008.md) |
| 07 | **SIAM GSMMC Group A (2026)** (*SIAM Report*) | EDPs Fisher-KPP & $(T, F)$ + Vento Estocástico | Hierarquia exata do nosso pré-projeto: Huygens $\to$ Fisher-KPP advectiva $\to$ Reação-Difusão com depleção de combustível e vento estocástico $\mathbf{u}(t)$. | [`eixo1/07_siam_gsmmc_group_a_2026.md`](./eixo1/07_siam_gsmmc_group_a_2026.md) |

---

## Eixo 2 — Physics-Informed Neural Networks (PINNs)

Estabelece a arquitetura, o cálculo de resíduos diferenciais via diferenciação automática, o balanceamento da função de perda e o aprendizado inverso de parâmetros físicos de incêndios florestais.

| # | Artigo | Tipo de Problema | Papel Principal no Projeto de IC | Fichamento |
| :-: | :--- | :--- | :--- | :--- |
| 01 | **Raissi, Perdikaris & Karniadakis (2019)** (*JCP*, 378) | Direto, Inverso e Campos Latentes | Artigo seminal das PINNs: diferenciação automática, amostragem LHS, ciclo `Adam` + `L-BFGS` e inferência de campos ocultos não medidos. | [`eixo2/01_raissi_perdikaris_karniadakis_2019.md`](./eixo2/01_raissi_perdikaris_karniadakis_2019.md) |
| 02 | **Karniadakis et al. (2021)** (*Nature Reviews Physics*, 3) | Revisão Geral PIML (Direto/Inverso/Operadores) | Taxonomia dos 3 vieses (*observational, inductive, learning*), mitigação de *spectral bias* e patologias de gradiente (RAR, pesos adaptativos, *hard constraints*). | [`eixo2/02_karniadakis_etal_2021.md`](./eixo2/02_karniadakis_etal_2021.md) |
| 03 | **Vogiatzoglou et al. (2024/2025)** (*arXiv:2406.14591v3*) | Híbrido / Inverso em Incêndios ($1\text{D}/2\text{D}$ + IR Real) | Referência direta em incêndios: MLP compacta ($4 \times 20$), adimensionalização prévia, difusão anisotrópica $(D_x, D_y)$, vento $(u_x, u_y)$ e imagens térmicas reais (*Troy Fire*). | [`eixo2/03_vogiatzoglou_etal_2024.md`](./eixo2/03_vogiatzoglou_etal_2024.md) |

---

## Eixo 3 — Modelagem Estocástica e Quantificação de Incerteza

Trata o ruído inerente às imagens reais, a variabilidade turbulenta do ambiente florestal e a estimação de intervalos de credibilidade calibrados para previsões e parâmetros inferidos.

| # | Artigo | Técnica de Incerteza | Papel Principal no Projeto de IC | Fichamento |
| :-: | :--- | :--- | :--- | :--- |
| 01 | **Dabrowski et al. (2023)** (*Spatial Statistics*, 55) | B-PINN com Inferência Variacional (*Bayes-by-Backprop*) | Assimilação de frentes de fogo reais (CSIRO S03/E06), perda de continuidade temporal (*Forecast Likelihood*), métrica Jaccard/IoU e cobertura de $95\%$ PPI. | [`eixo3/01_dabrowski_etal_2023.md`](./eixo3/01_dabrowski_etal_2023.md) |
| 02 | **Yang, Meng & Karniadakis (2021)** (*JCP*, 425) | B-PINN com HMC vs. VI vs. MC Dropout | Prevenção de *overfitting* sob alto ruído em sistemas de difusão-reação $1\text{D}/2\text{D}$, ponderação por variância de sensor $1/\sigma^2$ e superioridade do HMC sobre Dropout. | [`eixo3/02_yang_meng_karniadakis_2021.md`](./eixo3/02_yang_meng_karniadakis_2021.md) |
| 03 | **Zhang et al. (2019)** (*JCP*, 397) | NN-aPC (Caos Polinomial Arbitrário) + MC Dropout | Decomposição da incerteza total (paramétrica/aleatória da SPDE vs. epistêmica da rede), redução Karhunen-Loève e taxa ótima `Dropout(0.01)` em PINNs. | [`eixo3/03_zhang_etal_2019.md`](./eixo3/03_zhang_etal_2019.md) |

---

## Eixo 4 — Visão Computacional, Segmentação e Bases de Dados (Datasets)

Constrói o pipeline empírico de pré-processamento, estabilização geométrica, segmentação de chama/fumaça e extração do tensor espaço-temporal $(x, y, t, u)$ a partir de drones e torres fixas.

| # | Artigo & Base de Dados | Plataforma e Modalidade | Volume e Papel Principal no Projeto de IC | Fichamento |
| :-: | :--- | :--- | :--- | :--- |
| 01 | **Shamsoshoara et al. (2021)** — **FLAME 1** (*Comput. Netw.*, 193) | Drone UAV (RGB 4K/HD + Térmico FLIR) | $47\,992$ frames classificados + **$2\,003$ máscaras pixel a pixel** + U-Net com ELU ($\text{IoU}=78.17\%, F_1=87.75\%$) e queima sem vento ($\mathbf{v}\approx\mathbf{0}$). | [`eixo4/01_shamsoshoara_etal_2021_flame.md`](./eixo4/01_shamsoshoara_etal_2021_flame.md) |
| 02 | **Chen / Hopkins et al. (2022)** — **FLAME 2** (*IEEE Access*, 10) | Drone UAV Dual Sincronizado (RGB + LWIR) | **$53\,451$ pares RGB/IR** de propagação livre (*broadcast fire*) + **meteorologia, plano de queima e ortomosaico**; IR atravessa fumaça densa para extrair $u(x,y,t)$! | [`eixo4/02_chen_hopkins_etal_2022_flame2.md`](./eixo4/02_chen_hopkins_etal_2022_flame2.md) |
| 03 | **Pesonen et al. (2025)** — **Boreal Forest Fire** (*Sci. Data*, 12) | Drone UAV (RGB 4K Cinema, 4 florestas) | $4\,954$ imagens + **$292$ clipes de $30\text{ s}$** + máscaras co-anotadas com **Segment Anything Model (SAM)** sob licença aberta CC-BY 4.0. | [`eixo4/03_pesonen_etal_2025_boreal_forest_fire.md`](./eixo4/03_pesonen_etal_2025_boreal_forest_fire.md) |
| 04 | **Dewangan et al. (2022) & HPWREN (2024)** — **FIgLib & SmokeyNet** | Torres Fixas em Montanha (RGB temporal, $\Delta t=60\text{ s}$) | **$315$ incêndios reais ($24\,800$ imgs, $144$ com máscaras)**, zero movimento de câmera, timestamps com lacunas e regra anti-*leakage* de particionamento por incêndio. | [`eixo4/04_dewangan_etal_2022_figlib_smokeynet.md`](./eixo4/04_dewangan_etal_2022_figlib_smokeynet.md) |

---

## Síntese Arquitetural: Como os 17 Artigos se Conectam no Protótipo da IC

1. **Escolha Coerente entre Variável Extraída da Imagem (Eixo 4) e EDP Governante (Eixo 1):**
   * **Rota A — Área Queimada Acumulada ($u_{\text{acum}}(x,y,t) = \max_{\tau \le t} u_{\text{ativo}}(x,y,\tau) \in [0,1]$):** Produz uma frente monotônica $0 \to 1$ que satisfaz exatamente a **Equação Fisher-KPP com Advecção** (`pre_projeto.md`, Etapa 2; *SIAM GSMMC 2026*):

$$
\frac{\partial u}{\partial t} + \mathbf{v}\cdot\nabla u = D_x \frac{\partial^2 u}{\partial x^2} + D_y \frac{\partial^2 u}{\partial y^2} + r \, u(1 - u)
$$

   * **Rota B — Intensidade Térmica Instantânea da Chama ($u_{\text{ativo}}(x,y,t) \in [0,1]$ no canal IR do FLAME 2):** Sobe abruptamente na borda de ataque e decai a zero nas cinzas resfriadas, sendo governada pelo **Sistema Acoplado Adimensional Temperatura-Combustível** (*Mandel et al., 2008*; *Vogiatzoglou et al., 2024*):

$$
\frac{\partial u}{\partial t} + \mathbf{v}\cdot\nabla u = D_x \frac{\partial^2 u}{\partial x^2} + D_y \frac{\partial^2 u}{\partial y^2} + F \, r(u) - \lambda u, \qquad \frac{\partial F}{\partial t} = -\beta \, F \, r(u)
$$

  em que o campo de combustível $F(x,y,t)$ não visível diretamente durante a fumaça é inferido como **variável latente** pela PINN (*Raissi et al., 2019*) a partir de $F(x,y,0)$ estimado no quadro RGB pré-fogo!

2. **Receita Prática de Treinamento da PINN (Eixo 2 + Eixo 3):**
   * **Adimensionalização obrigatória** de $(x, y, t, u)$ para $[0, 1]$ (*Mandel 2008*; *Vogiatzoglou 2024*);
   * **Inductive Bias na saída:** camada final `Sigmoid` para garantir $u \in (0, 1)$ (*Karniadakis et al., 2021*);
   * **Topologia base enxuta:** MLP com $4$ camadas ocultas de $20\text{ a }64$ neurônios (`Tanh` ou `Sigmoid` adaptativa), amostragem **LHS + refinamento adaptativo RAR** na borda da frente (*Raissi 2019*; *Karniadakis 2021*);
   * **Otimização:** `Adam(lr=3e-4)` para alinhar rapidamente a advecção $(v_x, v_y)$, seguido de **`L-BFGS`** para convergir difusão $(D_x, D_y)$ e reação $r$ (*Vogiatzoglou 2024*), com termo opcional de continuidade temporal (*Forecast Likelihood* de *Dabrowski 2023*) se o vento girar bruscamente;
   * **Quantificação de Incerteza:** Ponderação heteroscedástica $1/\sigma_u(x,y,t)^2$ reduzindo o peso de pixels ocluídos por fumaça no RGB (*Yang et al., 2021*) e geração de intervalos preditivos de $95\%$ (via VI / HMC em rede compacta ou Ensemble/Dropout com $p=0.01$ de *Zhang et al., 2019*), avaliados por **MSE, Erro de Posição da Frente, IoU/Jaccard temporal e Cobertura Empírica de $95\%$** (*Dabrowski et al., 2023*; *Dewangan et al., 2022*).
