# [Sullivan, 2009 — Parte 1] — Wildland Surface Fire Spread Modelling, 1990–2007. 1: Physical and Quasi-Physical Models

* **Título Original:** *Wildland surface fire spread modelling, 1990–2007. 1: Physical and quasi-physical models*
* **Referência (ABNT):** SULLIVAN, Andrew L. Wildland surface fire spread modelling, 1990–2007. 1: Physical and quasi-physical models. **International Journal of Wildland Fire**, v. 18, n. 4, p. 349–368, 2009. DOI: 10.1071/WF06143.
* **Eixo Temático:** Eixo 1 — Modelagem Matemática Clássica e Equações de Reação-Difusão-Advecção
* **Links Diretos:** [Preprint Completo (arXiv:0706.3074)](https://arxiv.org/pdf/0706.3074.pdf) | [DOI](https://doi.org/10.1071/WF06143) | [ResearchGate](https://www.researchgate.net/publication/263019299_Wildland_surface_fire_spread_modelling_1990-2007_1_Physical_and_quasi-physical_models)
* **Arquivo Local:** N/A (texto integral verificado via preprint arXiv `0706.3074`)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Problema abordado:** Entre 1990 e 2007, o aumento exponencial da capacidade computacional impulsionou dezenas de modelos baseados em mecânica dos fluidos computacional (CFD), transferência de calor multifásica e cinética química para incêndios florestais. Contudo, a literatura carecia de uma taxonomia rigorosa e de uma avaliação crítica sobre a viabilidade computacional, os requisitos de dados de entrada e a real capacidade preditiva desses modelos físicos em escala de paisagem.
* **Objetivo principal:** Estabelecer uma taxonomia unificada para toda a modelagem de propagação de fogo superficial (dividida em 3 artigos) e revisar criticamente os **modelos físicos** (que resolvem simultaneamente a física de transferência de calor/fluidos e a química da combustão) e **quase-físicos** (que resolvem explicitamente balanços físicos de transferência de energia, mas parametrizam ou omitem a cinética química da combustão) desenvolvidos entre 1990 e 2007.
* **Tipo de modelo (Físico, Empírico, Quase-empírico, Análogo Matemático):** **Artigo de Revisão Taxonômica** focado especificamente em **Modelos Físicos** (ex.: Grishin, FIRETEC, WFDS, Larini/IUSTI, Porterie, Morvan & Dupuy) e **Modelos Quase-Físicos** (ex.: Albini, de Mestre, Catchpole, Balbi/UC, Sero-Guillaume & Margerit).

## 2. Formulação Matemática e Física

* **Variáveis de Estado e Domínio Espaço-Temporal:**
  * Nos **modelos físicos completos ($2\text{D}$ vertical ou $3\text{D}$ acoplado solo-atmosfera)**, o estado é um vetor multifásico em $(x,y,z,t)$ contendo: densidade de cada fase sólida/gasosa ($\rho_\alpha$), frações mássicas de espécies químicas ($Y_i$: celulose, água líquida, vapor d'água, gases de pirólise $\text{CO}, \text{CH}_4, \text{H}_2$, oxigênio $\text{O}_2$, *char* carbonoso e cinzas), campo tridimensional de velocidade do gás $\mathbf{u}(x,y,z,t)$, pressão $p$, temperatura do gás $T_g$, temperatura da matriz sólida vegetal $T_s$ e intensidade radiativa $I(\mathbf{x}, \mathbf{\Omega}, t)$.
  * Nos **modelos quase-físicos ($1\text{D}$ ou $2\text{D}$ horizontal)**, o sistema é reduzido por integração vertical sobre a camada de combustível para equações de balanço da temperatura média $T(x,y,t)$ e massa de combustível $m_s(x,y,t)$, ou equações integro-diferenciais para a velocidade da frente $R$.
* **Equações Governantes (EDPs / EDOs):**
  Os modelos físicos multifásicos completos (como Grishin, 1997; Larini et al., 1998 — IUSTI; Linn, 1997 — FIRETEC; Mell et al., 2007 — WFDS) acoplam as equações de conservação de Navier-Stokes reativas em meios porosos multifásicos com a Equação de Transferência Radiativa (RTE):

$$
\frac{\partial \rho_s}{\partial t} = -\dot{\omega}_{\text{secagem}} - \dot{\omega}_{\text{pirólise}} - \dot{\omega}_{\text{char}}
$$

$$
\frac{\partial (\rho_g Y_i)}{\partial t} + \nabla \cdot (\rho_g \mathbf{u} Y_i) = \nabla \cdot (\rho_g \mathcal{D}_i \nabla Y_i) + \dot{\omega}_{g,i}
$$

$$
\frac{\partial (\rho_g \mathbf{u})}{\partial t} + \nabla \cdot (\rho_g \mathbf{u} \otimes \mathbf{u}) = -\nabla p + \nabla \cdot \boldsymbol{\tau} + \rho_g \mathbf{g} - \mathbf{F}_{\text{arrasto}}(\text{vegetação})
$$

$$
c_{p,g}\rho_g \left(\frac{\partial T_g}{\partial t} + \mathbf{u}\cdot\nabla T_g\right) = \nabla\cdot(k_g \nabla T_g) + h_{\text{conv}} a_v (T_s - T_g) + Q_{\text{comb}} + \nabla\cdot \mathbf{q}_{\text{rad},g}
$$

$$
c_{p,s}\rho_s \frac{\partial T_s}{\partial t} = h_{\text{conv}} a_v (T_g - T_s) - \Delta H_{\text{vap}}\dot{\omega}_{\text{secagem}} - \Delta H_{\text{pir}}\dot{\omega}_{\text{pirólise}} + \nabla\cdot \mathbf{q}_{\text{rad},s}
$$

  onde as taxas químicas seguem leis de Arrhenius $\dot{\omega}_k = A_k \rho_k \exp\!\left(-\frac{E_{a,k}}{R_u T}\right)$ e a transferência radiativa resolve $\mathbf{\Omega}\cdot\nabla I = -\kappa I + \kappa \frac{\sigma_{\text{SB}} T^4}{\pi}$.
  Já modelos quase-físicos reduzidos (como o modelo *UC* de Balbi et al., 1999, destacado por Sullivan por rodar mais rápido que o tempo real) colapsam essa hierarquia em uma EDP $2\text{D}$ de reação-difusão para a temperatura equivalente da camada superficial acoplada ao decaimento exponencial de combustível após ignição em $T_{\text{ig}}$.
* **Termos de Difusão, Advecção (Vento/Declive) e Reação (Combustão):**
  * **Difusão / Radiação:** Detalha os três mecanismos físicos clássicos de transporte térmico: condução molecular (desprezível entre partículas distantes, mas relevante no interior de troncos espessos), **radiação térmica** (historicamente tratada como dominante em laboratório sem vento, modelada via RTE ou aproximação difusiva de Rosseland para meios opticamente espessos $\mathbf{q}_{\text{rad}} \approx -k_{\text{rad}}\nabla T$) e difusão turbulenta de submalha (fechamento LES ou $k\text{-}\varepsilon$).
  * **Advecção / Convecção:** Demonstra que, na presença de vento ou declive, a **convecção forçada e flutuante (empuxo da pluma)** torna-se crucial — modelos que ignoram advecção gasosa quente (considerando apenas radiação) subestimam severamente a propagação em campo.
  * **Reação (Química da Celulose):** Descreve detalhadamente a decomposição térmica da biomassa vegetal (celulose $(\text{C}_6\text{H}_{10}\text{O}_5)_n$, hemicelulose e lignina): desidratação endotérmica até $\sim 100\,^\circ\text{C}$; pirólise lenta endotérmica gerando *char* e água ($< 250\text{–}300\,^\circ\text{C}$); e pirólise rápida ($> 300\,^\circ\text{C}$) liberando alcatrão (*tar*) e gases inflamáveis voláteis cuja oxidação exotérmica em fase gasosa produz a chama visível ($800\text{–}1200\text{ K}$), seguida da oxidação heterogênea lenta sem chama (*smouldering/glowing*) do carvão residual.
* **Condições Iniciais e de Contorno:**
  * Exigem perfis verticais atmosféricos completos de velocidade do vento $\mathbf{u}(z)$, turbulência na camada-limite atmosférica, temperatura ambiente, topografia $z_{\text{solo}}(x,y)$ e distribuição tridimensional da densidade aparente, umidade e razão superfície-volume de cada estrato vegetal. Sullivan enfatiza (p. 29) que, em incêndios reais, **as condições de contorno raramente são conhecidas** e praticamente nunca medidas no local exato do fogo.
* **Hipóteses Simplificadoras:**
  * Mesmo os modelos "puramente físicos" (FIRETEC e WFDS) são obrigados a homogeneizar a vegetação em células de malha de $\sim 1\text{ m}^3$ a dezenas de metros, parametrizando gradientes térmicos submalha na superfície das folhas/galhos e simplificando centenas de reações radicais da celulose em 1 a 4 etapas globais de Arrhenius.

## 3. Parâmetros Físicos e Escalas

* **Parâmetros do Combustível (umidade, densidade, carga):**
  * Composição química elementar e polimérica (celulose $\approx 40\text{–}50\%$, hemicelulose $\approx 25\%$, lignina $\approx 20\text{–}30\%$, minerais/cinzas), energias de ativação $E_a$, fatores pré-exponenciais $A_k$, entalpias de vaporização e pirólise, emissividade/absortividade óptica $\kappa$, coeficiente de arrasto aerodinâmico $C_d$, área superficial específica $\sigma$ e teor de umidade $M_f$.
* **Parâmetros Ambientais e Dinâmicos ($D$, $r$, $v$):**
  * Destaca o **abismo multiescala** (Tabela 1 do artigo): a cinética química ocorre em escalas moleculares ($\sim 10^{-9}\text{ m}$, $10^{-6}\text{ s}$), a chama e transferência térmica entre partículas ocorrem em milímetros a metros ($10^{-3}\text{–}10^0\text{ m}$, $10^{-2}\text{–}10^1\text{ s}$), enquanto a propagação da frente e o acoplamento atmosférico ocorrem em centenas de metros a dezenas de quilômetros ($10^2\text{–}10^4\text{ m}$, minutos a dias).
* **Adimensionalização e Análise de Velocidade de Frente:**
  * Discute números adimensionais críticos: Número de Damköhler (razão tempo fluido / tempo químico), Número de Froude / Byram Convection Number (balanço entre inércia do vento horizontal e empuxo vertical da pluma de calor), espessura óptica do leito de combustível e número de Reynolds turbulento.

## 4. Resolução Numérica / Analítica e Validação

* **Método de Solução (Diferenças Finitas, Volumes Finitos, Analítico):**
  * **Volumes Finitos / Diferenças Finitas $3\text{D}$** com *Large Eddy Simulation* (LES, no WFDS) ou médias ensemble/volume resolvido com passo de tempo ultracurto ($\Delta t \approx 0.002\text{ s}$ no FIRETEC devido à condição CFL acústica/reativa), além de métodos de ordenadas discretas ou Monte Carlo para a Equação de Transferência Radiativa.
* **Assimilação de Dados (se aplicável):**
  * Inviável diretamente em modelos CFD $3\text{D}$ completos em tempo real devido ao custo proibitivo de rodar dezenas de membros de ensemble (cada simulação já é ordens de grandeza mais lenta que o tempo real).
* **Cenários de Teste / Dados Experimentais:**
  * Modelos europeus multifásicos $2\text{D}$ (IUSTI, PIF97) foram validados majoritariamente em leitos laboratoriais curtos (frequentemente sem vento e sem declive, onde falhavam ao extrapolar para vento forte). Apenas **FIRETEC** e **WFDS** tentaram validação sistemática contra incêndios experimentais de campo em grande escala (os experimentos australianos em pastagens de Cheney et al., 1993), revelando sensibilidades críticas à resolução da malha.

## 5. Resultados e Limitações

* **Comportamento Qualitativo e Quantitativo:**
  * **Custo computacional proibitivo (Tabela 5 de Sullivan):** O WFDS operava a cerca de **$450\times$ mais lento que o tempo real** em um cluster de 11 processadores; o FIRETEC era descrito como **"várias ordens de grandeza mais lento que o tempo real"** ($\Delta t = 0.002\text{ s}$). Apenas modelos quase-físicos fortemente reduzidos (como o modelo $2\text{D}$ *UC* de Balbi et al. na Universidade da Córsega) rodavam mais rápido que o tempo real.
  * Modelos modulares quase-físicos que tentavam acoplar submodelos independentes sem advecção gasosa (ex.: Coimbra/Vaz et al., 2004) subestimavam a taxa de propagação em até $46\%$.
* **Pontos Fortes:**
  * Explica de forma definitiva *por que* modelos CFD multifásicos completos não podem ser usados diretamente para resposta rápida operacional, mas servem como laboratórios virtuais para entender regimes extremos (interação entre frentes, transição superfície-copa, *firebreaks*) onde experimentos reais são perigosos ou impossíveis.
* **Limitações (custo computacional, perda de generalização, estado estacionário):**
  * **Paradoxo da complexidade física:** Para caber nos computadores disponíveis em domínios $> 100\text{ m}$, modelos físicos precisam engrossar a malha espacial ($\ge 1\text{–}2\text{ m}$), perdendo justamente a resolução milimétrica da frente de chama onde as leis químicas de Arrhenius são válidas — obrigando-os a introduzir aproximações empíricas submalha que reduzem a confiança teórica e dificultam isolar erros de validação, além de exigirem dados ambientais $3\text{D}$ impossíveis de medir em emergências reais.

## 6. Citações Diretas Úteis

> "Wildland fire is the complicated combination of energy released (in the form of heat) due to chemical reactions (broadly categorised as an oxidation reaction) in the process of combustion and the transport of that energy to surrounding unburnt fuel and the subsequent ignition of said fuel... It is the interaction of these processes over the wide range of temporal and spatial scales that makes the modelling of wildland fire behaviour a not inconsiderable problem." (p. 4 do preprint / p. 350 IJWF)

> "The basis for fire behaviour models of operational use is unlikely to be one of purely physical origin, simply because of the computational requirements to solve the equations of motion at the resolutions necessary to ensure model stability... The level of detail of data (type and resolution of parameters and variables) required for input into these models will not be generally available for some time and will necessarily have a high degree of imprecision." (p. 30 do preprint / p. 363 IJWF)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Justificativa` | `[x] Etapa 2` | `[ ] Etapa 5`
* **O que aproveitar na formulação:**
  * Sustenta diretamente o argumento central da **Seção 1 e Seção 2 (Problema e Justificativa)** do `pre_projeto.md`: *"modelos físicos completos podem exigir grande custo computacional e informações de entrada nem sempre disponíveis em situações reais"*. A citação quantitativa de Sullivan (WFDS $\sim 450\times$ mais lento que tempo real; FIRETEC com $\Delta t = 0.002\text{ s}$) fortalece enormemente o relatório final de PIBIC!
  * Inspira a estratégia de **redução física (modelos quase-físicos $2\text{D}$)** para a **Etapa 2**: em vez de tentar resolver Navier-Stokes $3\text{D}$ + RTE na PINN (o que seria intratável e sem dados $3\text{D}$ em vídeos), integra-se verticalmente a camada superficial e aproxima-se a radiação de curto alcance + mistura turbulenta por um operador difusivo efetivo $\nabla\cdot(D\nabla u)$ e o transporte convectivo por $\mathbf{v}\cdot\nabla u$.
* **Adaptações necessárias:**
  * Como câmeras visuais/térmicas de drones e torres observam apenas a projeção $2\text{D}$ superior ou oblíqua da chama/fumaça sem medir concentrações químicas de pirólise ($Y_i$), todas as variáveis termoquímicas microscópicas devem ser absorvidas em parâmetros efetivos aprendidos pela PINN ($D$ efetivo e taxa de reação $r$).
* **Próximos passos:**
  * [ ] Incorporar a taxonomia de Sullivan (Físico vs. Quase-Físico vs. Quase-Empírico vs. Empírico vs. Análogo Matemático) e os dados de custo computacional (FIRETEC/WFDS) no capítulo de Revisão Bibliográfica do relatório parcial e final da IC.
