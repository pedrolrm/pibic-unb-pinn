# [Sullivan, 2009 — Parte 2] — Wildland Surface Fire Spread Modelling, 1990–2007. 2: Empirical and Quasi-Empirical Models

* **Título Original:** *Wildland surface fire spread modelling, 1990–2007. 2: Empirical and quasi-empirical models*
* **Referência (ABNT):** SULLIVAN, Andrew L. Wildland surface fire spread modelling, 1990–2007. 2: Empirical and quasi-empirical models. **International Journal of Wildland Fire**, v. 18, n. 4, p. 369–386, 2009. DOI: 10.1071/WF06142.
* **Eixo Temático:** Eixo 1 — Modelagem Matemática Clássica e Equações de Reação-Difusão-Advecção
* **Links Diretos:** [Preprint Completo (arXiv:0706.4128)](https://arxiv.org/pdf/0706.4128.pdf) | [DOI](https://doi.org/10.1071/WF06142) | [ResearchGate](https://www.researchgate.net/publication/263019300_Wildland_surface_fire_spread_modelling_1990-2007_2_Empirical_and_quasi-empirical_models)
* **Arquivo Local:** N/A (texto integral verificado via preprint arXiv `0706.4128`)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** Os sistemas operacionais de previsão de incêndios mais utilizados no mundo (EUA, Canadá, Austrália e Europa Mediterrânea) baseiam-se em regressões estatísticas de queimas experimentais em campo ou em laboratório. Todavia, diferentes autores adotaram formas funcionais conflitantes (exponenciais, leis de potência côncavas ou convexas, lineares) para o efeito do vento e da umidade na velocidade da frente, frequentemente extrapolando ajustes de micro-experimentos laboratoriais para incêndios reais de paisagem com graves distorções físicas.
* **Objetivo principal:** Revisar e comparar sistematicamente todos os **modelos empíricos** (puramente estatísticos, sem arcabouço físico subjacente, subdivididos em *baseados em campo* e *baseados em laboratório*) e **modelos quase-empíricos** (regressões estatísticas estruturadas sobre uma relação física ou adimensional, como conservação de energia ou número de Froude) publicados entre 1990 e 2007, avaliando suas funções de vento, funções de umidade e erros de escala.
* **Tipo de modelo (Físico, Empírico, Quase-empírico, Análogo Matemático):** **Artigo de Revisão Crítica** sobre **Modelos Empíricos** (ex.: CSIRO Grassland — Cheney et al., 1998; McArthur; Marsden-Smedley & Catchpole; Fernandes) e **Modelos Quase-Empíricos** (ex.: Rothermel, 1972; Canadian FBP System, 1992; Nelson, 2002; Catchpole et al., 1998).

## 2. Formulação Matemática e Física

* **Variáveis de Estado e Domínio Espaço-Temporal:**
  * Modelos pontuais/unidimensionais ($1\text{D}$) que preveem diretamente a velocidade escalar de avanço frontal (*forward Rate of Spread* — $R$ ou $\text{ROS}$, em $\text{m/s}$ ou $\text{km/h}$) em função de variáveis ambientais rápidas (velocidade do vento $U$, temperatura do ar, umidade relativa) e variáveis lentas do combustível/terreno (teor de umidade do combustível fino $\text{FMC}$ ou $M_f$, carga $w$, altura/estrutura do dossel, grau de cura $C$ e declividade $\theta$).
* **Equações Governantes (EDPs / EDOs):**
  Sullivan compara as famílias funcionais algébricas empregadas nos principais sistemas mundiais (Tabelas 1 a 3 do artigo):

  1. **Família Australiana de Pastagens — CSIRO Grassland Fire Spread Meter (Cheney et al., 1998, empírico de campo em parcelas $\ge 1\text{ ha}$):**

$$
R = \begin{cases}
(0.054 + 0.209\,U_{10}) \, \phi_M \, \phi_C, & U_{10} < 5\text{ km/h} \\
(1.1 + 0.715\,(U_{10} - 5)^{0.844}) \, \phi_M \, \phi_C, & U_{10} \ge 5\text{ km/h}
\end{cases}
$$

  onde o expoente sublinear $0.844 < 1$ garante fisicamente que a taxa de propagação desacelere seu crescimento relativo em ventos extremos e nunca ultrapasse a velocidade do próprio vento, e $\phi_M = \exp(-k_m M_f)$ modela o amortecimento exponencial pela umidade.

  2. **Família Canadense — Canadian Fire Behavior Prediction (FBP) System (Forestry Canada, 1992, quase-empírico baseado em $\sim 500$ incêndios, sendo $\sim 400$ experimentais de campo):**

$$
\text{RSI} = a \left[ 1 - \exp(-b \cdot \text{ISI}) \right]^c
$$

  uma curva sigmoidal assintótica (tipo Chapman-Richards) onde o *Initial Spread Index* ($\text{ISI} \propto e^{0.05039\,U} f(M_f)$) combina vento e umidade fina, limitando naturalmente $R$ em ventos muito altos ($c$ controla o ponto de inflexão).

  3. **Família Geral de Leis de Potência e Exponenciais em Modelos de Campo/Laboratório:**

$$
R(U, M_f) = a_0 \, U^{b_w} \, \exp(-c_m \, M_f) \, f_{\text{combustível}}(w, h_f) \, f_{\text{declive}}(\theta)
$$

* **Termos de Difusão, Advecção (Vento/Declive) e Reação (Combustão):**
  * Não há operadores diferenciais explícitos ($\nabla^2 u$, $\mathbf{v}\cdot\nabla u$), mas Sullivan demonstra que **em todos os modelos empíricos analisados, a velocidade do vento $U$ emerge estatisticamente como a variável primária dominante** (análogo direto da advecção $\mathbf{v}$) e o **teor de umidade do combustível ($\text{FMC}$)** emerge como a **variável secundária universal** (modulador direto da taxa líquida de reação $r$).
  * Já a **carga total de combustível ($w$)** apresentou efeito controverso: enquanto McArthur assumia $R \propto w$, os grandes experimentos de campo do CSIRO (Cheney et al., 1993/1998) provaram que, em pastagens contínuas cortadas vs. naturais, a carga $w$ afeta drasticamente a *intensidade da chama*, mas tem influência mínima ou nula sobre a *velocidade de propagação* $R$!
* **Condições Iniciais e de Contorno:**
  * Destaca uma descoberta experimental crucial de Cheney et al. (1993) discutida nas pp. 21–22: **a velocidade de propagação depende fortemente da largura inicial da frente de fogo ($W_{\text{frente}}$)**! Um incêndio iniciado em um ponto não atinge instantaneamente $R_{\infty}$; ele precisa crescer lateralmente até uma largura crítica ($\sim 50\text{–}100\text{ m}$ em campo aberto) para que a zona convectiva/radiativa atinja seu potencial pleno ("fogo livre" vs. fogo estreito de laboratório).
* **Hipóteses Simplificadoras:**
  * Correlação estatística estacionária válida estritamente dentro do domínio amostral (tipo de vegetação, faixa de vento $U_{\min}\text{–}U_{\max}$ e faixa de umidade) em que os experimentos foram conduzidos.

## 3. Parâmetros Físicos e Escalas

* **Parâmetros do Combustível (umidade, densidade, carga):**
  * Teor de umidade do combustível fino morto ($\text{FMC}$, tipicamente $2\%\text{–}35\%$), grau de cura da vegetação herbácea ($C \in [50\%, 100\%]$), altura da camada de combustível ($h_f$), densidade aparente ($\rho_b$) e cobertura percentual. Sullivan dedica uma seção inteira (*Measurement issues*, p. 20) às enormes incertezas experimentais na medição destrutiva de $\text{FMC}$ (variação horária, sol vs. sombra, estrato superficial vs. perfil) e na medição do vento sob dossel florestal.
* **Parâmetros Ambientais e Dinâmicos ($D$, $r$, $v$):**
  * **Análise crítica da função de vento $R(U)$ (Tabela 3 e Figura 1, p. 18):** Sullivan revela uma patologia matemática grave na maioria dos modelos empíricos calibrados em ventos baixos ($U < 3\text{ m/s}$, comuns em laboratório): ao usarem leis de potência convexas ($R \propto U^{b_w}$ com $b_w > 1$) ou exponenciais puras sem saturação para ajustar dados próximos a $U = 0$, esses modelos preveem curvas superlineares onde, em ventos fortes, **a velocidade do fogo prevista supera a velocidade do vento que o impulsiona ($R > U$)**, o que é fisicamente absurdo (Beer, 1991)! Apenas modelos com expoente côncavo $b_w < 1$ (como CSIRO Grass com $0.844$, TRW e USFS) ou assíntota sigmoidal (CFBP corrigido) respeitam o limite físico.
* **Adimensionalização e Análise de Velocidade de Frente:**
  * Discute a **impossibilidade de escalonamento dimensional completo em laboratório** (Byram, 1966; Williams, 1969 — p. 21): preservar simultaneamente os números de Froude, Reynolds e transferência radiativa em escala reduzida exigiria ou leitos laboratoriais de no mínimo $6\text{ a }16\text{ m}$ de largura (Byram, 1966), ou uma centrífuga operando a $10\,g$ de aceleração gravitacional (Williams, 1969). Por isso, leitos de túnel de vento de $0.5\text{–}1\text{ m}$ sofrem inevitavelmente de efeitos de borda e subdimensionamento convectivo.

## 4. Resolução Numérica / Analítica e Validação

* **Método de Solução (Diferenças Finitas, Volumes Finitos, Analítico):**
  * Equações algébricas explícitas obtidas por regressão não linear (mínimos quadrados, modelos lineares generalizados ou análise dimensional assistida por dados), executáveis instantaneamente até em réguas/discos de papelão (*cardboard meters*) ou calculadoras de bolso.
* **Assimilação de Dados (se aplicável):**
  * Não aplicável internamente nos artigos originais, mas as incertezas de medição de vento e $\text{FMC}$ apontadas por Sullivan motivam diretamente abordagens estocásticas/Bayesianas (Eixo 3).
* **Cenários de Teste / Dados Experimentais:**
  * Contrasta experimentos **laboratoriais** (ex.: Weise & Biging, 1997 em túnel inclinável com $U \in [0, 1.1]\text{ m/s}$ e declive $-30^\circ\text{ a }+30^\circ$; Catchpole et al., 1998 com 357 queimas em túnel de vento) com grandes experimentos **de campo** (CSIRO no Território do Norte da Austrália com parcelas $\ge 1\text{ ha}$ até centenas de metros; banco de 500 incêndios do sistema canadense FBP; experimentos em *shrublands* de Portugal por Fernandes, 2001).

## 5. Resultados e Limitações

* **Comportamento Qualitativo e Quantitativo:**
  * Quanto ao efeito da umidade ($\text{FMC}$), a maioria dos modelos robustos converge para um decaimento **fracamente exponencial** ($R \propto e^{-k M_f}$, com $k$ moderado) ou quase-linear em uma ampla faixa de $\text{FMC}$, enquanto modelos fortemente exponenciais geralmente resultam de bases experimentais pequenas ou com forte colinearidade com o vento.
* **Pontos Fortes:**
  * **Rapidez imbatível e simplicidade operacional:** Utilizam exatamente as variáveis meteorológicas disponíveis em campo e entregam previsões imediatas com alta acurácia *dentro do ecossistema específico* para o qual foram calibrados (especialmente quando calibrados em campo com frentes largas).
* **Limitações (custo computacional, perda de generalização, estado estacionário):**
  * **Perda severa de generalização fora do domínio de calibração:** Um modelo empírico ajustado para eucalipto australiano ou *chaparral* californiano falha drasticamente se aplicado a outra estrutura vegetal ou acima da velocidade máxima de vento medida nos testes.
  * **Viés de escala laboratorial:** Modelos calibrados em pequenos leitos de laboratório subestimam a propagação real em campo aberto porque não capturam a interação entre largura da frente ($W_{\text{frente}}$), turbulência atmosférica de camada-limite e radiação de chamas altas.

## 6. Citações Diretas Úteis

> "Unlike physical or quasi-physical models of fire behaviour, these systems are simple, utilise readily available fuel and weather input data, and can be calculated rapidly. However, there is a significant difference between those models developed from field experimentation and those developed from laboratory experimentation." (p. 21 do preprint / p. 381 IJWF)

> "The remaining wind functions all result in non-linear increases (Figure 1) in the ROS that will result in a speed greater than the wind speed driving it, which is unphysical (Beer, 1991). The reason for this choice of function appears to be the desire by the modellers to fit data at low wind speeds (including zero)." (p. 18 do preprint / p. 379 IJWF)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Justificativa` | `[x] Etapa 2` | `[x] Etapa 5`
* **O que aproveitar na formulação:**
  * Fundamenta a segunda metade do dilema central na **Seção 1 (Problema)** do `pre_projeto.md`: *"modelos puramente empíricos podem ser rápidos, mas tendem a perder capacidade de generalização quando aplicados a cenários ambientais diferentes daqueles usados em sua calibração"*.
  * Oferece duas restrições físicas valiosíssimas para a **Etapa 2 e Etapa 4 (regularização da PINN)**:
    1. **Restrição física na advecção:** A velocidade da frente induzida pelo vento nunca deve exceder a velocidade do vento ($c_{\text{frente}} \le \|\mathbf{U}\|$); no modelo advectivo-difusivo $\partial_t u + \mathbf{v}\cdot\nabla u = D\nabla^2 u + ru(1-u)$, a velocidade da frente na direção do vento é $\|\mathbf{v}\| + 2\sqrt{Dr}$, logo o vetor efetivo $\mathbf{v}$ aprendido pela PINN deve satisfazer $\|\mathbf{v}\| < \|\mathbf{U}_{\text{vento}}\|$ (consistente com o WAF de Andrews, 2018).
    2. **Dependência funcional da umidade:** Justifica parametrizar o efeito da umidade $M$ sobre a taxa de reação $r(M)$ por um decaimento exponencial suave $r(M) = r_0 \exp(-k_m M)$, diferenciável em todo o domínio (ideal para *automatic differentiation* na PINN, sem pontos angulosos).
  * Explica por que trabalhar com **datasets reais em escala de campo / queima prescrita** (FLAME, FLAME 2, Boreal Forest Fire, FIgLib — **Etapa 3**) é muito superior a usar vídeos de pequenas chamas de laboratório, evitando o erro de escala de Byram/Cheney!
* **Adaptações necessárias:**
  * Em vídeos reais de incêndios recém-iniciados (frente ainda estreita), a velocidade aparente da frente pode acelerar com o tempo à medida que o perímetro se alarga (efeito Cheney). Na PINN, isso pode exigir permitir que parâmetros efetivos variem suavemente ou usar o acoplamento com temperatura/combustível (Mandel et al., 2008) em vez de assumir onda viajante estacionária desde $t=0$.
* **Próximos passos:**
  * [ ] Impor na parametrização inversa da PINN (Etapa 4) restrições de positividade e limite superior físico para $\|\mathbf{v}\|$ em relação à velocidade do vento reportada nos metadados do dataset.
