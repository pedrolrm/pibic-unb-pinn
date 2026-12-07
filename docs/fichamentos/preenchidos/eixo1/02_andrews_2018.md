# [Andrews, 2018] — The Rothermel Surface Fire Spread Model and Associated Developments: A Comprehensive Explanation

* **Título Original:** *The Rothermel surface fire spread model and associated developments: A comprehensive explanation*
* **Referência (ABNT):** ANDREWS, Patricia L. **The Rothermel surface fire spread model and associated developments: A comprehensive explanation**. Fort Collins, CO: U.S. Department of Agriculture, Forest Service, Rocky Mountain Research Station, 2018. 121 p. (General Technical Report RMRS-GTR-371). DOI: 10.2737/RMRS-GTR-371.
* **Eixo Temático:** Eixo 1 — Modelagem Matemática Clássica e Equações de Reação-Difusão-Advecção
* **Links Diretos:** [PDF Direto (USDA)](https://www.fs.usda.gov/rm/pubs_series/rmrs/gtr/rmrs_gtr371.pdf) | [Página Oficial (USDA)](https://research.fs.usda.gov/treesearch/55928) | [DOI](https://doi.org/10.2737/RMRS-GTR-371)
* **Arquivo Local:** N/A (consulta via portal USDA Forest Service)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** Ao longo de mais de 45 anos de uso operacional do modelo de Rothermel (1972), dezenas de modificações matemáticas críticas (como as correções de Albini em 1976, modelos dinâmicos de cura de combustível herbáceo, composição vetorial de vento cruzado com declive, expansão elíptica $2\text{D}$ fora do eixo principal e variantes do *National Fire Danger Rating System* — NFDRS) ficaram dispersas em relatórios técnicos difíceis de acessar ou ocultas diretamente no código-fonte de softwares como BEHAVE e BehavePlus, gerando ambiguidades e erros de implementação.
* **Objetivo principal:** Compilar, unificar e explicar passo a passo toda a formulação matemática atualizada do modelo de propagação superficial de Rothermel e de seus submodelos acoplados (intensidade de linha de fogo de Byram, comprimento de chama, tempo de residência, propagação em duas dimensões com vento oblíquo ao relevo e modelos de combustível padrões e dinâmicos), servindo como manual definitivo para desenvolvedores de sistemas de simulação e pesquisadores.
* **Tipo de modelo (Físico, Empírico, Quase-empírico, Análogo Matemático):** **Quase-empírico acoplado a regras geométricas $2\text{D}$** (manual de referência matemática e algorítmica que estende o modelo quase-empírico $1\text{D}$ de Rothermel/Albini para predição operacional multidirecional).

## 2. Formulação Matemática e Física

* **Variáveis de Estado e Domínio Espaço-Temporal:**
  * Estende o cálculo escalar $1\text{D}$ da velocidade máxima de propagação ($R_{\max}$) para um domínio **bidimensional ($2\text{D}$) no plano tangente ao terreno**, determinando o vetor velocidade de propagação $R(\omega)$ em qualquer direção azimutal $\omega \in [0, 2\pi)$, além de variáveis térmicas integradas da frente de fogo: tempo de residência da chama ($t_r$), calor liberado por unidade de área ($H_A$), intensidade da linha de fogo de Byram ($I_B$) e comprimento de chama ($L$).
* **Equações Governantes (EDPs / EDOs):**
  1. **Equação base de Rothermel com as modificações de Albini (1976)** (padrão em BehavePlus/FARSITE):
  Mantém $R = \frac{I_R\,\xi\,(1 + \phi_w + \phi_s)}{\rho_b\,\varepsilon\,Q_{ig}}$, mas corrige a ponderação multiclasse da carga líquida $w_n$ (evitando dupla penalização de área superficial) e a formulação da umidade de extinção da categoria viva $(M_x)_{\text{live}}$ em função da razão vivo/morto $W'$ e da umidade fina morta $M_{f,\text{dead}}$:

$$
(M_x)_{\text{live}} = 2.9\,W'\left(1 - \frac{M_{f,\text{dead}}}{(M_x)_{\text{dead}}}\right) - 0.226, \qquad \text{com limite inferior } (M_x)_{\text{live}} \ge (M_x)_{\text{dead}}
$$

  2. **Acoplamento vetorial de Vento Cruzado e Declive (*Cross-Slope Wind*):**
  Converte o fator escalar de declive $\phi_s$ e o fator escalar de vento $\phi_w$ em vetores no plano do terreno para obter o fator efetivo combinado $\phi_e$ e a velocidade máxima resultante $R_{\max}$ na direção resultante $\theta_{\max}$, definindo uma **velocidade de vento efetiva equivalente** $U_{\text{eff}}$:

$$
\phi_e = \frac{R_{\max}}{R_0} - 1, \qquad U_{\text{eff}} = \left[ \frac{\phi_e}{C} \left(\frac{\beta}{\beta_{\text{op}}}\right)^{E} \right]^{1/B}
$$

  3. **Geometria Elíptica $2\text{D}$ (Propagação em Flancos e Retaguarda — *Backing/Flanking Spread*):**
  Usando a formulação elíptica de Anderson (1983) / Alexander (1985) adotada no BehavePlus, a razão comprimento-largura ($L_e/W_e$) da elipse de propagação depende de $U_{\text{eff}}$ (em $\text{mi/h}$):

$$
\frac{L_e}{W_e} = 1 + 0.25\,U_{\text{eff}} \quad (\text{BehavePlus}) \qquad \text{ou} \qquad \frac{L_e}{W_e} = 0.936\,e^{0.2566\,U} + 0.461\,e^{-0.1548\,U} - 0.397 \quad (\text{FARSITE})
$$

  A excentricidade da elipse $e = \frac{\sqrt{(L_e/W_e)^2 - 1}}{L_e/W_e}$ fornece a taxa de propagação $R(\omega)$ em qualquer ângulo $\omega$ medido a partir da direção de propagação máxima:

$$
R(\omega) = R_{\max} \, \frac{1 - e}{1 - e\cos\omega}
$$

  Em particular, para o fogo de retaguarda (*backing fire*, $\omega = \pi$), obtém-se $R_{\text{back}} = R_{\max}\frac{1-e}{1+e}$.

  4. **Variáveis energéticas acopladas da frente de chama (Anderson, 1969; Byram, 1959):**

$$
t_r = \frac{384}{\sigma} \;\; (\text{min}), \qquad H_A = I_R \, t_r, \qquad I_B = \frac{H_A \, R}{60} = \frac{I_R \, t_r \, R}{60}, \qquad L = 0.45 \, I_B^{0.46}
$$

* **Termos de Difusão, Advecção (Vento/Declive) e Reação (Combustão):**
  * **Difusão / Propagação isotrópica de base:** Quando $U_{\text{eff}} = 0$ (ausência de vento e declive), $L_e/W_e = 1 \implies e = 0 \implies R(\omega) = R_0$ constante em todas as direções (frente circular puramente difusivo-reativa).
  * **Advecção Anisotrópica ($2\text{D}$):** A composição vetorial entre o vetor declive (sempre aclive acima) e o vetor vento à meia-chama define o eixo principal de advecção ($\theta_{\max}$) e deforma o círculo isotrópico em uma elipse alongada na direção resultante, reproduzindo geometricamente o efeito de $\mathbf{v}\cdot\nabla u$ combinado a difusão anisotrópica.
  * **Reação e Espessura da Zona de Chama:** O produto $D_f = R \cdot t_r$ define explicitamente a **profundidade da zona ativa de chama** (*flame zone depth*), conectando diretamente a largura espacial da frente incandescente observada em imagens aéreas com o tempo de residência $t_r$ e a velocidade $R$.
* **Condições Iniciais e de Contorno:**
  * Ignição pontual (para expansão elíptica livre) ou segmento linear de frente localmente plana sob entradas ambientais constantes por intervalo de tempo. Impõe-se artificialmente um **limite máximo de velocidade efetiva do vento** (*wind limit*, originalmente $U_{\text{eff}} \le 0.9\,I_R$ em Rothermel 1972, revisado e discutido criticamente por Andrews em 2008/2018) para impedir crescimento ilimitado de $R$.
* **Hipóteses Simplificadoras:**
  * Superposição vetorial local entre vento e declive baseada na equivalência de fluxo térmico propagante; independência da razão $L_e/W_e$ em relação ao tipo de combustível (depende apenas de $U_{\text{eff}}$); ausência de interação hidrotermal entre diferentes setores do perímetro.

## 3. Parâmetros Físicos e Escalas

* **Parâmetros do Combustível (umidade, densidade, carga):**
  * Detalha os **13 modelos padrão de combustível** de Albini (1976) / Anderson (1982) e os **40 modelos padrão de Scott e Burgan (2005)**, incluindo **modelos dinâmicos** (*dynamic fuel models*), nos quais uma fração da carga herbácea viva ($w_{\text{herb}}$) é transferida dinamicamente para a classe herbácea morta conforme o grau de senescência/cura $T_c \in [0,1]$ (função linear da umidade herbácea viva entre $30\%$ e $120\%$). Isso é crucial para biomas sazonais como o Cerrado, onde a transição estação chuvosa $\to$ seca converte biomassa herbácea viva em combustível fino morto altamente inflamável.
* **Parâmetros Ambientais e Dinâmicos ($D$, $r$, $v$):**
  * Introduz formalmente o **Fator de Ajuste do Vento** (*Wind Adjustment Factor* — WAF, tipicamente entre $0.1$ sob dossel fechado e $0.4\text{–}0.6$ em áreas abertas), que reduz a velocidade meteorológica padrão medida a $20\text{ ft}$ ($6.1\text{ m}$) ou $10\text{ m}$ para a velocidade efetiva à meia-chama: $U_{\text{midflame}} = \text{WAF} \cdot U_{20\text{ft}}$.
* **Adimensionalização e Análise de Velocidade de Frente:**
  * Apresenta curvas completas de análise de sensibilidade univariada e multivariada mostrando como variações em $\sigma$, $\beta$, $w_0$, $\delta$, $M_f$ e $U$ alteram $R$, $I_R$, $H_A$ e $I_B$. Demonstra matematicamente que a profundidade da frente ativa $D_f = R \, t_r = \frac{384}{\sigma} R$ cresce com a velocidade da frente e diminui com a finura do combustível $\sigma$.

## 4. Resolução Numérica / Analítica e Validação

* **Método de Solução (Diferenças Finitas, Volumes Finitos, Analítico):**
  * **Algoritmo algébrico e trigonométrico exato** organizado em fluxo sequencial de tabelas (Tabelas 1 a 7 para implementação direta em software, mais seção específica contrastando as equações do BehavePlus com as equações distintas do NFDRS 1978/2016).
* **Assimilação de Dados (se aplicável):**
  * Não aborda assimilação estatística direta, mas fornece exatamente o operador de observação direta (relação entre velocidade da frente $R$, profundidade da zona de chama $D_f$, comprimento de chama $L$ e intensidade radiativa $I_B$) utilizado em sistemas modernos de assimilação por imagem térmica/UAV e B-PINNs (p. ex., Dabrowski et al., 2023 usam diretamente o operador $R(\omega)$ descrito neste relatório).
* **Cenários de Teste / Dados Experimentais:**
  * Verifica consistência cruzada entre as implementações históricas (BEHAVE, BehavePlus v5/v6, FARSITE e NFDRS) e realiza análises paramétricas exaustivas sobre os conjuntos de modelos de combustível padrão dos EUA (13 de Albini e 40 de Scott & Burgan).

## 5. Resultados e Limitações

* **Comportamento Qualitativo e Quantitativo:**
  * Esclarece discrepâncias históricas importantes: mostra, por exemplo, que a regra original de *wind limit* ($U_{\text{eff}} \le 0.9\,I_R$) produzia artefatos contra-intuitivos (nos quais aumentar a umidade do combustível em ventos fortes podia paradoxalmente *reduzir* o teto de vento de forma descontínua ou onde certas mudanças de carga invertiam tendências), razão pela qual o BehavePlus removeu ou reformulou esse limite.
  * Demonstra como modelos dinâmicos de cura herbácea provocam saltos expressivos na taxa de propagação durante períodos de estiagem, quando a umidade viva cai abaixo de $120\%$.
* **Pontos Fortes:**
  * **Documento mais completo e livre de ambiguidades da literatura** para codificar o modelo de Rothermel2D: reúne todas as equações, unidades, fatores de conversão, fluxogramas de decisão e casos-limite em um único texto técnico de 121 páginas.
  * Conecta variáveis cinemáticas da frente ($R$) a observáveis ópticos/térmicos ($D_f$, $L$, $I_B$), essencial para relacionar máscaras de imagens de drones com grandezas físicas.
* **Limitações (custo computacional, perda de generalização, estado estacionário):**
  * Herda todas as limitações estruturais do paradigma quase-estacionário de Rothermel: não resolve equações diferenciais parciais de conservação no tempo, não captura interação entre duas frentes que se fundem (*junction fires* acelerados por convecção mútua), nem transientes turbulentos de vento.

## 6. Citações Diretas Úteis

> "The Rothermel surface fire spread model, with some adjustments by Frank A. Albini in 1976, has been used in fire and fuels management systems since 1972. It is generally used with other models including fireline intensity and flame length... System developers will benefit from equations from various sources being in one document." (p. i, Abstract)

> "Because the Rothermel model is one-dimensional, giving rate of spread only in the direction of maximum spread, additional models are needed to calculate spread in all directions from an ignition point or from points on a fire perimeter." (Seção *Fire Spread in Two Dimensions*)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Justificativa` | `[x] Etapa 2` | `[x] Etapa 5`
* **O que aproveitar na formulação:**
  * Referência já listada no `pre_projeto.md` (Seção 4). Na **Etapa 2**, a relação geométrica $2\text{D}$ de vento cruzado + declive e o conceito de **Fator de Ajuste de Vento (WAF)** explicam como relacionar a velocidade meteorológica de estações/metadados de datasets (como FLAME 2, que fornece vento medido em torre/estação) ao campo advectivo efetivo $\mathbf{v}$ que atua sobre a frente de fogo na equação diferencial: $\mathbf{v}_{\text{efetivo}} \neq \mathbf{U}_{10\text{m}}$, exigindo fator redutor $\text{WAF} \in [0.1, 0.5]$.
  * A fórmula da profundidade da zona de chama ativa ($D_f = R \cdot t_r$) e do tempo de residência ($t_r = 384/\sigma$) ajuda diretamente na interpretação física das máscaras segmentadas na **Etapa 3/5**: distingue a "faixa ativa em chamas" ($u \approx 1$ térmico instantâneo) da "área total acumulada queimada" ($u$ monotônico do tipo Fisher-KPP).
* **Adaptações necessárias:**
  * Na equação Fisher-KPP pura ($\partial_t u = D\nabla^2 u + ru(1-u)$), $u$ transita permanentemente de $0$ (virgem) para $1$ (queimado), correspondendo à *área queimada acumulada*, cujo contorno avança com velocidade $R(\omega)$; já se $u$ representar a *intensidade instantânea da chama* (que sobe na frente e decai na retaguarda após o tempo de residência $t_r$), é preciso incluir a equação de depleção de combustível $F$ e resfriamento (como em Mandel et al., 2008). O relatório de Andrews deixa essa distinção física ($R$ vs. $t_r$ vs. $D_f$) perfeitamente transparente.
* **Próximos passos:**
  * [ ] Aplicar o fator WAF ao converter dados anemométricos dos datasets UAV (FLAME 2 / Boreal) para a estimativa inicial do vetor de advecção $\mathbf{v}$.
  * [ ] Usar a equação polar elíptica $R(\omega) = R_{\max}\frac{1-e}{1-e\cos\omega}$ como *baseline* analítico-empírico rápido na Etapa 5 para comparar geometrias previstas pela PINN sob vento constante.
