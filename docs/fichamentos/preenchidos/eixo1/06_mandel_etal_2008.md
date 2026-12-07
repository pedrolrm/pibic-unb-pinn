# [Mandel et al., 2008] — A Wildland Fire Model with Data Assimilation

* **Título Original:** *A wildland fire model with data assimilation*
* **Referência (ABNT):** MANDEL, Jan; BENNETHUM, Lynn S.; BEEZLEY, Jonathan D.; COEN, Janice L.; DOUGLAS, Craig C.; KIM, Minjeong; VODACEK, Anthony. A wildland fire model with data assimilation. **Mathematics and Computers in Simulation**, v. 79, n. 3, p. 584–606, 2008. DOI: 10.1016/j.matcom.2008.03.015.
* **Eixo Temático:** Eixo 1 — Modelagem Matemática Clássica e Equações de Reação-Difusão-Advecção
* **Links Diretos:** [PDF Completo (arXiv:0709.0086)](https://arxiv.org/pdf/0709.0086) | [DOI](https://doi.org/10.1016/j.matcom.2008.03.015)
* **Arquivo Local:** N/A (texto integral verificado via preprint arXiv `0709.0086v2`)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** Modelos acoplados completos de incêndio são lentos demais e dependem de propriedades microscópicas de materiais desconhecidas em campo; por outro lado, equações simples de reação-difusão com lei de Arrhenius padrão sofrem do **"problema da fronteira fria" (*cold boundary difficulty*)** — onde o combustível queima lentamente na temperatura ambiente antes da chegada da onda — e geram frentes de combustão extremamente finas e bimodais que fazem filtros clássicos de assimilação de dados (como o *Ensemble Kalman Filter* — EnKF padrão) divergirem ou ignorarem completamente sensores reais quando a ignição inicial estimada está deslocada.
* **Objetivo principal:** Formular um sistema acoplado minimalista de EDPs $2\text{D}$ de **reação-difusão-advecção para temperatura e fração de combustível** que admita ondas viajantes genuínas (resolvendo o *cold boundary problem*), desenvolver um método sistemático de **adimensionalização para identificar todos os coeficientes físicos a partir de perfis observáveis da onda** (temperatura máxima, largura da frente, velocidade de propagação e tempo de resfriamento), e criar uma variante regularizada com perturbação espacial do EnKF capaz de assimilar dados térmicos mesmo com grande erro na posição inicial do fogo.
* **Tipo de modelo (Físico, Empírico, Quase-empírico, Análogo Matemático):** **Quase-físico baseado em EDPs de Reação-Difusão-Advecção** (derivado das leis de conservação de energia e balanço de massa homogeneizadas verticalmente sobre a camada superficial de fogo, com identificação fenomenológica de coeficientes). **Observação fundamental:** *Este é exatamente o sistema de EDPs adotado posteriormente por Vogiatzoglou et al. (2024/2025, Eixo 2) e pelo relatório SIAM GSMMC Group A (2026, Eixo 1) para modelagem de incêndios via PINNs e EDPs!*

## 2. Formulação Matemática e Física

* **Variáveis de Estado e Domínio Espaço-Temporal:**
  Duas variáveis de estado contínuas homogeneizadas verticalmente sobre uma camada superficial de espessura $h$ em domínio bidimensional $(x,y) \in \Omega \subset \mathbb{R}^2$ e tempo $t \ge t_{\text{init}}$:
  * $T(x,y,t)$: Temperatura homogeneizada da camada de fogo ($\text{K}$).
  * $S(x,y,t) = \frac{F(x,y,t)}{F_0} \in [0, 1]$: Fração mássica de combustível remanescente (adimensional, onde $F$ é a carga superficial em $\text{kg/m}^2$ e $F_0$ é a carga inicial).
* **Equações Governantes (EDPs / EDOs):**
  O sistema acoplado dimensional (Equações 1–2 e 11–12 do artigo, pp. 5 e 11) é dado por:

$$
\frac{\partial T}{\partial t} = \nabla \cdot (k \nabla T) - \mathbf{v} \cdot \nabla T + A \left( S \, r(T) - C (T - T_a) \right)
$$

$$
\frac{\partial S}{\partial t} = -C_S \, S \, r(T)
$$

  com a **taxa de reação de Arrhenius modificada por offset térmico** (Equação 14, p. 12, tomando $T_0 = T_a$):

$$
r(T) = \begin{cases}
\exp\!\left( -\dfrac{B}{T - T_a} \right), & T > T_a \\
0, & T \le T_a
\end{cases}
$$

  *(Nota sobre relação direta com Fisher-KPP: os próprios autores destacam na Seção 3.1, Eq. 4, p. 6, que mantendo combustível inesgotável $S \equiv 1$ e vento nulo $\mathbf{v} = \mathbf{0}$, a primeira equação reduz-se diretamente à equação clássica de reação-difusão $\partial_t T = \nabla\cdot(k\nabla T) + f(T)$, cujo protótipo canônico com ondas viajantes é a equação de Fisher $f(T) = T(1-T)$!)*

* **Termos de Difusão, Advecção (Vento/Declive) e Reação (Combustão):**
  * **Difusão $\nabla \cdot (k \nabla T)$:** Com $k = \frac{k_1}{h \rho c_p}$ ($\text{m}^2/\text{s}$), modela a transferência de calor de curto alcance por radiação térmica interna em meio semitransparente e difusão turbulenta local na borda dianteira da frente.
  * **Advecção $-\mathbf{v} \cdot \nabla T$:** Modela o transporte convectivo de calor pelo vento atmosférico homogeneizado na camada (escalonado por um fator $< 1$ devido à condição de não-escorregamento no solo) **acrescido de um pequeno múltiplo do gradiente topográfico $\nabla z_{\text{terreno}}$** para simular de forma unificada a aceleração aclive acima!
  * **Reação $A \, S \, e^{-B/(T - T_a)}$ e Consumo $-C_S \, S \, e^{-B/(T - T_a)}$:** O deslocamento $T - T_a$ no denominador do expoente força $r(T_a) = 0$ com todas as derivadas nulas em $T = T_a$ ($C^\infty$ suave, ideal para métodos numéricos e diferenciação automática!), eliminando completamente o **efeito da fronteira fria** (*cold boundary difficulty*), onde $e^{-B/T_a} > 0$ consumiria todo o combustível do domínio antes da onda chegar.
  * **Perda Térmica Vertical $-A C (T - T_a)$:** Lei de resfriamento de Newton representando convecção natural por empuxo e radiação perdidas para a atmosfera ambiente à temperatura $T_a$, permitindo que a temperatura caia exponencialmente na retaguarda da chama após a exaustão do combustível $S$ (ao contrário de Fisher-KPP pura, que permanece em $u=1$).
* **Condições Iniciais e de Contorno:**
  * Condição inicial (Eq. 3 e Seção 7.1, p. 23): combustível intacto $S(x,y,t_0) = 1$ em todo o domínio e pulso gaussiano suave de ignição $T(x,y,t_0) = T_a + (T_c - T_a)\exp\!\left(-\frac{\|\mathbf{x} - \mathbf{x}_0\|^2}{\sigma^2}\right)$ (com amplitude e largura $\sigma$ suficientes para superar o limiar crítico de nucleação e gerar onda autossustentada).
  * Condições de contorno: Neumann homogêneas ($\nabla T \cdot \hat{\mathbf{n}} = 0$) ou Dirichlet ambiente ($T = T_a$) longe da frente ativa.
* **Hipóteses Simplificadoras:**
  * Homogeneização vertical $2\text{D}$ em camada fina $h$; capacidade térmica $\rho c_p h$ tratada como constante (o efeito da perda de massa queimada na capacidade térmica da retaguarda é absorvido no coeficiente de resfriamento $AC$, p. 11); cinética global de etapa única sem separar explicitamente secagem, pirólise sólida e combustão gasosa.

## 3. Parâmetros Físicos e Escalas

* **Parâmetros do Combustível (umidade, densidade, carga):**
  Em vez de tentar calcular $k, A, B, C, C_S$ a partir de tabelas microscópicas incertas de madeira/folhagem, Mandel et al. (Seção 5, pp. 12–18) determinam todos os coeficientes analiticamente a partir de **observáveis macroscópicos do incêndio**:
  * A partir da temperatura ambiente $T_a$, da **temperatura de autoignição** $T_i$ (equilíbrio instável no potencial biestável, ex.: $T_i = 670\text{ K}$) e da **temperatura máxima estacionária de combustão** $T_c$ (equilíbrio estável alto, ex.: $T_c = 1200\text{ K}$), as raízes de $e^{-B/(T-T_a)} - C(T-T_a) = 0$ fornecem exatamente (Eq. 17, p. 13):

$$
B = \frac{\ln\!\left(\dfrac{T_i - T_a}{T_c - T_a}\right)}{\dfrac{1}{T_c - T_a} - \dfrac{1}{T_i - T_a}}, \qquad C = \frac{e^{-B/(T_i - T_a)}}{T_i - T_a}
$$

  * A partir do **tempo característico de resfriamento** $t_c$ na retaguarda da onda (decaimento por fator $1/e$, ex.: $t_c = 110\text{ s}$ medido em termopares reais de queimadas), obtém-se imediatamente (Eq. 18, p. 17):

$$
A = \frac{1}{C \, t_c}
$$

* **Parâmetros Ambientais e Dinâmicos ($D$, $r$, $v$):**
  * Valores calibrados em $1\text{D}/2\text{D}$ contra perfil real de incêndio (Seção 7.1, pp. 23–25): $T_a \approx 300\text{ K}$, $T_i = 670\text{ K}$, $T_c = 1200\text{ K}$, $t_c = 110\text{ s}$, largura da frente $w$, velocidade de onda viajante $v_{\text{onda}} \approx 0.173\text{ m/s}$ ($398\text{ m}$ em $2300\text{ s}$, Fig. 5).
* **Adimensionalização e Análise de Velocidade de Frente:**
  Aplicando a mudança de escala $\widetilde{T} = \frac{T - T_a}{B}$, $\widetilde{\mathbf{x}} = \frac{\mathbf{x}}{\sqrt{k B / A}}$ e $\widetilde{t} = \frac{t A}{B}$ (sem vento, Eqs. 21–23, pp. 17–18), os 5 parâmetros dimensionais $(k, A, B, C, C_S)$ colapsam em **apenas 2 parâmetros adimensionais independentes** $(\lambda, \beta)$ que controlam toda a forma qualitativa da onda viajante:

$$
\frac{\partial \widetilde{T}}{\partial \widetilde{t}} = \widetilde{\nabla}^2 \widetilde{T} + \widetilde{S} e^{-1/\widetilde{T}} - \lambda \widetilde{T}, \qquad \frac{\partial \widetilde{S}}{\partial \widetilde{t}} = -\beta \, \widetilde{S} e^{-1/\widetilde{T}}, \qquad \text{com } \lambda = C B, \;\; \beta = \frac{B C_S}{A}
$$

  * **Análise dinâmica e bifurcações (p. 18):** Uma onda viajante sustentada só existe se a perda térmica adimensional $\lambda$ e a taxa de depleção $\beta$ forem suficientemente pequenas! Se $\beta$ cresce demais, a frente sofre bifurcação para propagação pulsante periódica, duplicação de período e regime caótico (ou extinção se $\lambda$ for excessivo). Uma vez ajustados $(\lambda, \beta)$ ao formato do pulso e ao combustível residual, as escalas $(T_1, x_1, t_1)$ recuperam univocamente $k, A, B, C, C_S$ a partir de $(T_{\max}, w, v_{\text{onda}})$ via Eq. 24!

## 4. Resolução Numérica / Analítica e Validação

* **Método de Solução (Diferenças Finitas, Volumes Finitos, Analítico):**
  * Discretização espacial por **Diferenças Finitas** em malha uniforme ($2\text{D}$), termo convectivo discretizado por esquema *upwind*, e integração temporal implícita/semi-implícita ou explícita com passo adaptativo para resolver a fina zona de reação.
* **Assimilação de Dados (se aplicável):**
  * **Ensemble Kalman Filter (EnKF) com duas inovações essenciais para frentes íngremes (Seção 6, pp. 19–23):**
    1. *Perturbação espacial (metamorfose/deslocamento aleatório suave do domínio)* na geração do ensemble inicial, além de ruído aditivo, para representar incerteza na **posição** da linha de fogo (evitando distribuição bimodal degenerada que zera a verossimilhança).
    2. *Regularização de gradiente espacial* via observação sintética auxiliar $\nabla u^a - \nabla \bar{u}^f \sim \mathcal{N}(0, \rho I)$, impedindo que a atualização matricial do EnKF (calculada eficientemente via identidade de Sherman-Morrison-Woodbury, Eq. 34) introduza oscilações espúrias não físicas que derrubem o solver da EDP.
* **Cenários de Teste / Dados Experimentais:**
  * Calibração $1\text{D}$ com registro real de temperatura temporal medido em campo durante passagem de frente de incêndio florestal (dados de Kremens et al., Fig. 6: pico $\sim 700\,^\circ\text{C}$ acima do ambiente e cauda exponencial de resfriamento).
  * Experimento $2\text{D}$ *twin-experiment* de assimilação de dados ($N$ membros do ensemble executados em supercomputador IBM BlueGene/L e TeraGrid, 10 ciclos de análise a cada $100\text{ s}$ até $1000\text{ s}$) onde a simulação é inicializada com a ignição em local completamente errado em relação à referência ("verdade").

## 5. Resultados e Limitações

* **Comportamento Qualitativo e Quantitativo:**
  * O modelo adimensionalizado reproduziu fielmente a assimetria real do perfil térmico de um incêndio: **subida extremamente íngreme na borda de ataque** (*leading edge*, aquecimento difusivo + explosão exponencial de reação) e **cauda longa exponencial na borda de fuga** (*trailing edge*, extinção por falta de combustível $S \to S_{\text{res}}$ seguida de resfriamento convectivo $e^{-ACt}$).
  * Mesmo começando com ignição deslocada longe do fogo real (onde o modelo sem assimilação erra totalmente, Fig. 12), o EnKF regularizado corrigiu e rastreou a frente de fogo real após poucos ciclos de assimilação (Figs. 10–11).
* **Pontos Fortes:**
  * Equilíbrio exemplar entre rigor físico e parcimônia matemática (apenas 2 EDPs acopladas e 2 parâmetros adimensionais qualitativos $\lambda, \beta$).
  * Taxa de reação $C^\infty$ sem *cold boundary difficulty*, perfeita para cálculo de derivadas automáticas em PINNs!
  * Estratégia brilhante de calibração macroscópica (usa velocidade, largura e temperatura observáveis em vez de parâmetros químicos inacessíveis).
* **Limitações (custo computacional, perda de generalização, estado estacionário):**
  * **Zona de reação muito fina (rigidez espacial):** Exige malhas finas em diferenças finitas (e, no contexto de PINNs, amostragem densa ou adaptativa de pontos de colocação perto da frente de chama).
  * **Violação da hipótese Gaussiana no EnKF:** Como a frente é abrupta ($T \approx T_a$ ou $T \approx T_c$), a distribuição a priori em um ponto fixo é fortemente bimodal/não-Gaussiana, exigindo regularização ad hoc no EnKF e grande custo computacional para rodar dezenas/centenas de simulações em paralelo (motivando o uso de B-PINNs no Eixo 3!).

## 6. Citações Diretas Úteis

> "Models that do not guarantee zero combustion at ambient temperature suffer from the 'cold boundary difficulty': by the time a combustion wave gets to a given location, the fuel at that location is depleted by the ongoing reaction at ambient temperature. So, no perpetual traveling combustion waves can exist..." (p. 6 do preprint / Seção 3.1)

> "By separating the parameters that determine the qualitative properties of the solution from the parameters that determine the temperature, time, and space scales, we were able to identify the parameters of the model from actual wildfire observations. Assimilation of data into a wildfire simulation poses a particular challenge because the combustion region is quite thin." (p. 28 do preprint / Seção 8)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Justificativa` | `[x] Etapa 2` | `[x] Etapa 5`
* **O que aproveitar na formulação:**
  * **Peça-chave para a Etapa 2 do PIBIC!** No `pre_projeto.md`, propõe-se partir da equação escalar mínima Fisher-KPP ($\partial_t u = D\nabla^2 u + ru(1-u)$) e avançar para a extensão com vento e consumo de combustível: $\partial_t u + \mathbf{v}\cdot\nabla u = \nabla\cdot(D\nabla u) + R(u, F, M) + \sigma\eta$. O artigo de Mandel et al. (2008) fornece **a forma matemática exata e adimensionalizada** desse sistema acoplado $(u, F)$ — onde $u = \widetilde{T}$ é a intensidade térmica adimensional e $F = \widetilde{S}$ é a fração de combustível:
    * Se nossas imagens (Etapa 3) fornecerem **área acumulada queimada** ($u: 0 \to 1$ permanente), Fisher-KPP é o modelo ideal.
    * Se nossas imagens térmicas (ex.: FLAME / FLAME 2 IR) fornecerem **intensidade ativa de chama/temperatura** ($u$ sobe na frente e volta a $0$ nas cinzas resfriadas), Fisher-KPP pura *não consegue* voltar a zero, mas o sistema adimensional de Mandel ($\partial_t u + \mathbf{v}\cdot\nabla u = D\nabla^2 u + F e^{-1/u} - \lambda u$, $\partial_t F = -\beta F e^{-1/u}$) captura perfeitamente tanto a subida da chama quanto a extinção e resfriamento na retaguarda!
  * Além disso, a incorporação do declive topográfico somando $c_{\text{declive}}\nabla z$ ao vetor velocidade efetivo $\mathbf{v}$ simplifica enormemente a Etapa 2.
* **Adaptações necessárias:**
  * Para evitar divisão por zero numérica em $e^{-1/u}$ quando a rede neural prever valores ligeiramente negativos ou nulos ($u \le 0$) no início do treinamento da PINN, deve-se implementar `r(u) = torch.where(u > eps, torch.exp(-1.0 / torch.clamp(u, min=eps)), 0.0)` com $\varepsilon \approx 10^{-4}$ (ou usar função de saída `softplus`/`sigmoid` para garantir $u \ge 0$).
* **Próximos passos:**
  * [ ] Implementar um solver rápido em Python (diferenças finitas $1\text{D}/2\text{D}$) tanto para Fisher-KPP quanto para o sistema adimensional $(\lambda, \beta)$ de Mandel et al. (2008) para gerar dados sintéticos limpos de validação inicial da PINN antes de treinar nos vídeos reais.
