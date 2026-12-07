# [Rothermel, 1972] — A Mathematical Model for Predicting Fire Spread in Wildland Fuels

* **Título Original:** *A mathematical model for predicting fire spread in wildland fuels*
* **Referência (ABNT):** ROTHERMEL, Richard C. **A mathematical model for predicting fire spread in wildland fuels**. Ogden, UT: USDA Forest Service, Intermountain Forest and Range Experiment Station, 1972. 40 p. (Research Paper INT-115).
* **Eixo Temático:** Eixo 1 — Modelagem Matemática Clássica e Equações de Reação-Difusão-Advecção
* **Links Diretos:** [PDF Oficial (USDA)](https://research.fs.usda.gov/download/treesearch/32533.pdf) | [Página USDA Treesearch](https://research.fs.usda.gov/treesearch/32533)
* **Arquivo Local:** N/A (consulta via repositório oficial USDA Treesearch)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** Antes de 1972, a previsão operacional de propagação de incêndios florestais dependia ou de tabelas puramente estatísticas restritas a biomas específicos (sem generalização física para novos combustíveis), ou de equações fundamentais de transferência de calor intratáveis na prática por exigirem parâmetros de chama desconhecidos *a priori*. Faltava um modelo matematicamente fechado capaz de prever a taxa de propagação (*Rate of Spread* — ROS) e a intensidade da frente de fogo em qualquer leito de combustível florestal superficial a partir apenas de propriedades físicas mensuráveis do combustível, da umidade, do vento e da topografia.
* **Objetivo principal:** Desenvolver e calibrar experimentalmente um modelo matemático quase-estacionário de conservação de energia para prever a velocidade de avanço ($R$) e a intensidade de reação ($I_R$) de incêndios superficiais em combustíveis florestais homogêneos ou mistos (multiclasse/multicamada), sem exigir conhecimento prévio das características de queima do combustível.
* **Tipo de modelo (Físico, Empírico, Quase-empírico, Análogo Matemático):** **Quase-empírico** (ou semi-empírico / quase-físico na classificação clássica): a estrutura central deriva rigorosamente do balanço físico de conservação de energia de Frandsen (1971) aplicado a um volume diferencial de combustível poroso, mas os termos de fechamento — fluxo propagante $\xi$, velocidade de reação $\Gamma'$, fatores de vento $\phi_w$ e declive $\phi_s$ — foram ajustados empiricamente em túnel de vento e leitos controlados no *Northern Forest Fire Laboratory* (Missoula, Montana).

## 2. Formulação Matemática e Física

* **Variáveis de Estado e Domínio Espaço-Temporal:**
  * Modelo **unidimensional ($1\text{D}$) em regime quase-estacionário** ao longo da direção normal de avanço da frente principal (*head fire*).
  * Não resolve um campo espaço-temporal contínuo $u(x,y,t)$ via EDP evolutiva; em vez disso, calcula algebricamente a **taxa de propagação estacionária** $R$ (originalmente em $\text{ft/min}$, conversível para $\text{m/min}$ ou $\text{m/s}$) e a **intensidade de reação** $I_R$ ($\text{Btu/ft}^2\cdot\text{min}$ ou $\text{kW/m}^2$).
  * Em simuladores $2\text{D}$ posteriores (como BEHAVE, FARSITE e modelos *level-set*), esse escalar $R$ fornece a velocidade normal local da interface da frente de chama.
* **Equações Governantes (EDPs / EDOs):**
  Partindo da equação integral de conservação de energia de Frandsen (1971) — que iguala o fluxo térmico absorvido pelo combustível virgem à frente da chama à energia térmica necessária para levá-lo até a temperatura de ignição — Rothermel formula a equação fundamental da taxa de propagação:

$$
R = \frac{I_R \, \xi \, (1 + \phi_w + \phi_s)}{\rho_b \, \varepsilon \, Q_{ig}}
$$

  Os submodelos constitutivos que fecham o numerador (fonte térmica) e o denominador (sorvedouro térmico) são:

$$
I_R = \Gamma' \, w_n \, h \, \eta_M \, \eta_s
$$

$$
\Gamma' = \Gamma'_{\max} \left( \frac{\beta}{\beta_{\text{op}}} \right)^A \exp\!\left[ A \left( 1 - \frac{\beta}{\beta_{\text{op}}} \right) \right], \qquad \Gamma'_{\max} = \frac{\sigma^{1.5}}{495 + 0.0594\,\sigma^{1.5}}
$$

$$
\beta_{\text{op}} = 3.348\,\sigma^{-0.8189}, \qquad A = \frac{1}{4.774\,\sigma^{0.1} - 7.27}
$$

$$
\xi = \frac{\exp\!\left[ (0.792 + 0.681\,\sigma^{0.5})(\beta + 0.1) \right]}{192 + 0.2595\,\sigma}
$$

$$
\varepsilon = \exp\!\left( -\frac{138}{\sigma} \right), \qquad Q_{ig} = 250 + 1116\,M_f
$$

$$
\phi_w = C \, U^B \left( \frac{\beta}{\beta_{\text{op}}} \right)^{-E}, \qquad \phi_s = 5.275 \, \beta^{-0.3} (\tan\phi)^2
$$

  com coeficientes de amortecimento por umidade ($\eta_M$) e conteúdo mineral ($\eta_s$):

$$
\eta_M = 1 - 2.59\left(\frac{M_f}{M_x}\right) + 5.11\left(\frac{M_f}{M_x}\right)^2 - 3.52\left(\frac{M_f}{M_x}\right)^3, \qquad \eta_s = 0.174\,S_e^{-0.19} \le 1.0
$$

  *(Nota: as constantes numéricas acima estão no sistema inglês original do relatório INT-115: massa em $\text{lb}$, comprimento em $\text{ft}$, tempo em $\text{min}$, energia em $\text{Btu}$ e velocidade do vento $U$ em $\text{ft/min}$ medida à meia-altura da chama).*

* **Termos de Difusão, Advecção (Vento/Declive) e Reação (Combustão):**
  * **Difusão / Transferência de calor base (sem vento e em terreno plano):** Representada pelo produto $I_R\,\xi$ dividido pelo sorvedouro térmico $\rho_b\,\varepsilon\,Q_{ig}$, correspondendo à velocidade base $R_0 = \frac{I_R\,\xi}{\rho_b\,\varepsilon\,Q_{ig}}$. Em uma EDP de reação-difusão como Fisher-KPP ($c^* = 2\sqrt{Dr}$), esse mecanismo equivale ao transporte difusivo local de calor por radiação de curto alcance e condução/convecção interna no leito poroso.
  * **Advecção (Vento e Declive):** Incorporada de forma aditiva-multiplicativa pelo fator adimensional $(1 + \phi_w + \phi_s)$, que amplifica o fluxo térmico propagante na direção do vento ($\phi_w \propto U^B$) e aclive acima ($\phi_s \propto \tan^2\phi$) devido à inclinação das chamas sobre o combustível não queimado (aumento do fator de forma radiativo e aquecimento convectivo direto).
  * **Reação (Combustão e Pirólise):** Governada pela intensidade de reação $I_R$, que modela a taxa de liberação de energia por unidade de área da zona ativa de reação, modulada não linearmente pela razão de compactação $\beta/\beta_{\text{op}}$ (equilíbrio entre disponibilidade de oxigênio e transferência térmica entre partículas) e penalizada cubicamente pela umidade $M_f/M_x$ até a extinção ($M_f \ge M_x \implies \eta_M = 0$).
* **Condições Iniciais e de Contorno:**
  * Assume que a ignição já ocorreu e que o incêndio já superou a fase transiente de aceleração inicial, atingindo equilíbrio dinâmico com o ambiente local. Não há condições de contorno espaciais explícitas, pois o leito de combustível é tratado como localmente uniforme na escala da zona de reação.
* **Hipóteses Simplificadoras:**
  1. **Estado quase-estacionário:** $R$ é constante para condições ambientais e de combustível fixas (ignora aceleração pós-ignição).
  2. **Combustível superficial contínuo e estatisticamente uniforme** na vizinhança da frente: não modela fogo de copa (*crown fire*), lançamento de fagulhas (*spotting*) nem turbilhões de fogo.
  3. **Desacoplamento fogo-atmosfera:** o vento $U$ à meia-chama (*midflame wind*) é um parâmetro externo imposto; não há retroalimentação hidrodinâmica da pluma convectiva sobre o campo de vento.
  4. **Ponderação por área superficial para combustíveis heterogêneos:** misturas de classes de tamanho (ex.: $1\text{ h}$, $10\text{ h}$, $100\text{ h}$) e categorias vivo/morto são homogeneizadas ponderando-se cada subclasse pela sua fração de área superficial específica ($f_{ij}$).

## 3. Parâmetros Físicos e Escalas

* **Parâmetros do Combustível (umidade, densidade, carga):**
  O modelo requer propriedades intrínsecas da partícula e propriedades estruturais do leito:
  * $w_0$: Carga total de combustível seco por unidade de área ($\text{lb/ft}^2$); $w_n = w_0(1 - S_T)$ é a carga líquida livre de minerais.
  * $\delta$: Profundidade/altura do leito de combustível ($\text{ft}$).
  * $\sigma$: Razão área-superficial/volume característica da partícula ($\text{ft}^{-1}$) — controla fortemente o número de aquecimento efetivo $\varepsilon = e^{-138/\sigma}$ e a velocidade máxima de reação $\Gamma'_{\max}$ (combustíveis finos como gramíneas possuem $\sigma$ alto, aquecem rápido e propagam velozmente).
  * $h$: Poder calorífico inferior do combustível ($\approx 8000\text{ Btu/lb}$).
  * $\rho_p$: Densidade da partícula seca ($\approx 32\text{ lb/ft}^3$); combinada com a densidade aparente do leito $\rho_b = w_0/\delta$, define a **razão de compactação** (*packing ratio*) $\beta = \rho_b/\rho_p$.
  * $S_T, S_e$: Fração mineral total ($\approx 0.0555$) e fração mineral efetiva livre de sílica ($\approx 0.010$).
  * $M_f$: Teor de umidade do combustível (base seca, $\text{lb}_{\text{água}}/\text{lb}_{\text{madeira}}$).
  * $M_x$: Umidade de extinção ($0.12$ a $0.40$ tipicamente), acima da qual a chama não se sustenta.
* **Parâmetros Ambientais e Dinâmicos ($D$, $r$, $v$):**
  * $U$: Velocidade do vento à meia-altura da chama ($\text{ft/min}$). Os expoentes de sensibilidade ao vento dependem exclusivamente de $\sigma$: $B = 0.02526\,\sigma^{0.54}$, $C = 7.47\exp(-0.133\,\sigma^{0.55})$ e $E = 0.715\exp(-3.59\times 10^{-4}\sigma)$.
  * $\tan\phi$: Declividade topográfica (elevação vertical dividida pela distância horizontal).
  * **Ponte direta com $(D, r, \mathbf{v})$ da PINN:** Na equação de reação-difusão-advecção do projeto, a velocidade assintótica sem vento ($R_0$) fixa o vínculo $2\sqrt{Dr} \approx R_0$, a taxa de liberação energética $I_R/(\rho_b \varepsilon Q_{ig})$ parametriza a escala de reação $r$ (incluindo o amortecimento por umidade $\eta_M(M_f)$), e o termo advectivo $\mathbf{v}$ absorve o incremento vetorial $(R_0 \phi_w \hat{\mathbf{u}}_w + R_0 \phi_s \hat{\mathbf{u}}_s)$.
* **Adimensionalização e Análise de Velocidade de Frente:**
  * Três grupos adimensionais governam toda a física interna do modelo: a razão de compactação relativa $\beta/\beta_{\text{op}}$ (que atinge máximo de eficiência reativa em $\beta = \beta_{\text{op}}$), a umidade relativa normalizada $M_f/M_x \in [0,1]$, e o número de aquecimento efetivo $\varepsilon \in (0,1]$ (fração da massa da partícula que precisa atingir ignição, refletindo o número de Biot térmico).
  * A velocidade de frente $R$ escala linearmente com $(1 + \phi_w + \phi_s)$, o que permite decompor perfeitamente a propagação em uma componente isotrópica difusivo-reativa ($R_0$) e componentes direcionais forçadas por vento e topografia.

## 4. Resolução Numérica / Analítica e Validação

* **Método de Solução (Diferenças Finitas, Volumes Finitos, Analítico):**
  * **Solução algébrica fechada (analítica explícita):** Não requer malha espacial nem integração temporal iterativa para obter $R$ e $I_R$. Para combustíveis compostos por múltiplas classes $i$ (morto/vivo) e subclasses de tamanho $j$, aplica-se um procedimento algébrico matricial de ponderação pelas frações de área superficial $f_{ij} = \frac{A_{ij}}{A_T}$.
* **Assimilação de Dados (se aplicável):**
  * Não possui assimilação de dados nativa no artigo de 1972 (posteriormente modelos baseados em Rothermel foram acoplados a filtros de Kalman e B-PINNs, como em Dabrowski et al., 2023).
* **Cenários de Teste / Dados Experimentais:**
  * Calibrado e validado com extensas baterias de queimas laboratoriais no *Northern Forest Fire Laboratory* (Missoula, MT) usando leitos artificiais controlados de palha excelsior (*wood wool*), palitos de madeira (*wooden cribs*) de meia polegada e um quarto de polegada, e acículas de pinheiro (*ponderosa pine* e *white pine*), sob túneis de vento climatizados (variação sistemática de $U$, $M_f$, $\beta$ e $\sigma$) e plataformas inclináveis para $\phi_s$, além de comparações preliminares com incêndios experimentais em campo na Austrália e nos EUA.

## 5. Resultados e Limitações

* **Comportamento Qualitativo e Quantitativo:**
  * Reproduziu com sucesso o pico não monotônico da velocidade de reação em função da compactação ($\beta_{\text{op}}$): leitos muito esparsos ($\beta \ll \beta_{\text{op}}$) falham em transferir calor entre partículas, enquanto leitos muito compactos ($\beta \gg \beta_{\text{op}}$) sofrem restrição de ventilação/oxigênio e excesso de massa térmica no denominador.
  * Capturou o decaimento abrupto de $R$ próximo à umidade de extinção $M_x$ e a forte sensibilidade de combustíveis finos ($\sigma$ elevado) ao vento.
* **Pontos Fortes:**
  * **Custo computacional desprezível** (avaliação instantânea em microssegundos), tornando-se a espinha dorsal operacional mundial por mais de cinco décadas (sistemas BEHAVE, BehavePlus, FARSITE, FlamMap, NFDRS, WRF-SFIRE).
  * **Generalidade paramétrica:** Ao parametrizar o combustível por propriedades geométricas e termofísicas ($\sigma, w_0, \delta, M_f, h$) em vez de nomes botânicos fixos, permite criar "modelos de combustível" (*fuel models*) para qualquer ecossistema, inclusive o Cerrado brasileiro.
* **Limitações (custo computacional, perda de generalização, estado estacionário):**
  * **Incapacidade de representar transientes e geometria $2\text{D}$ isoladamente:** Só prevê a velocidade escalar $1\text{D}$ do *head fire* em estado estacionário; falha em prever *backing fire* (fogo contra o vento) ou *flanking fire* sem regras geométricas auxiliares (como elipses de Huygens).
  * **Singularidade/corte em combustíveis vivos e misturas:** A ponderação original por área superficial subestima o fluxo propagante em certas misturas multimodais (corrigida parcialmente por Albini em 1976) e trata a umidade de extinção de combustíveis vivos de modo aproximado.
  * **Extrapolação em ventos fortes:** Para velocidades de vento acima da faixa do túnel de vento laboratorial, a lei de potência $\phi_w \propto U^B$ pode superestimar $R$ (ultrapassando a própria velocidade do vento se não houver limite superior imposto).

## 6. Citações Diretas Úteis

> "A mathematical fire model for predicting rate of spread and intensity that is applicable to a wide range of wildland fuels and environment is presented. Methods of incorporating mixtures of fuel sizes are introduced by weighting input parameters by surface area. The input parameters do not require a prior knowledge of the burning characteristics of the fuel." (p. 1, Abstract)

> "Prior to ignition, a unit volume of fuel ahead of the flame front must absorb sufficient heat to drive off moisture and raise the woody material to ignition temperature." (p. 3)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Justificativa` | `[x] Etapa 2` | `[x] Etapa 5`
* **O que aproveitar na formulação:**
  * Fundamenta teoricamente a **Justificativa** do pré-projeto (citado explicitamente na Seção 2 do `pre_projeto.md`) quanto ao papel físico da carga de combustível ($F$), da umidade ($M$) e do vento ($\mathbf{v}$).
  * Fornece uma estrutura física consagrada para parametrizar o termo reativo $R(u, F, M)$ na **Etapa 2**: o polinômio de amortecimento por umidade $\eta_M(M/M_x)$ de Rothermel pode multiplicar diretamente a taxa de reação $r$ na equação de reação-difusão-advecção ($\frac{\partial u}{\partial t} + \mathbf{v}\cdot\nabla u = D\nabla^2 u + r\,\eta_M(M)\,F\,u(1-u)$), garantindo extinção física quando $M \ge M_x$.
  * Na **Etapa 5** (validação e análise de sensibilidade), a velocidade estacionária $R$ de Rothermel serve como *sanity check* físico para verificar se a velocidade de frente aprendida pela PINN ($c_{\text{PINN}}$) respeita ordens de grandeza realistas para gramíneas/campo sujo (típicos do Cerrado).
* **Adaptações necessárias:**
  * Converter as fórmulas empíricas do sistema imperial ($\text{ft}, \text{lb}, \text{Btu}, \text{min}$) para o Sistema Internacional ($\text{m}, \text{kg}, \text{kJ}, \text{s}$) — tarefa facilitada pelo relatório de Andrews (2018) e por Wilson (1980) — e traduzir a velocidade algébrica $1\text{D}$ de Rothermel em restrições sobre os parâmetros $(D, r, \mathbf{v})$ de uma EDP contínua $2\text{D}$ em domínio de imagem.
* **Próximos passos:**
  * [ ] Tabelar faixas típicas de velocidade de frente $R$ ($\text{m/s}$) em combustíveis campestres/florestais a partir de Rothermel para balizar a inicialização e os limites físicos (*bounds*) de $D$ e $r$ na PINN.
  * [ ] Testar o fator de amortecimento cúbico $\eta_M(M_f/M_x)$ como modulação física da taxa de reação no modelo estendido da Etapa 2.
