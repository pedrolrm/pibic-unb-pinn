# [Chen et al. / Hopkins et al., 2022] — FLAME 2: Wildland Fire Detection and Monitoring Using a Drone-Collected RGB/IR Image Dataset

* **Título Original:** *FLAME 2: Fire detection and modeLing: Aerial Multi-spectral imagE dataset* (Dataset) & *Wildland Fire Detection and Monitoring Using a Drone-Collected RGB/IR Image Dataset* (Artigo)
* **Referência (ABNT):** CHEN, Xiwen; HOPKINS, Bryce; WANG, Hao; O'NEILL, Leo; AFGHAH, Fatemeh; RAZI, Abolfazl; FULÉ, Peter; COEN, Janice; ROWELL, Eric; WATTS, Adam. Wildland Fire Detection and Monitoring Using a Drone-Collected RGB/IR Image Dataset. **IEEE Access**, v. 10, p. 121301–121317, 2022. DOI: 10.1109/ACCESS.2022.3222805. *(Dataset associado: HOPKINS, B. et al. FLAME 2. IEEE DataPort, 2022. DOI: 10.21227/swyw-6j78).*
* **Eixo Temático:** Eixo 4 — Visão Computacional, Segmentação e Bases de Dados
* **Links Diretos:** [Artigo (IEEE Access DOI)](https://doi.org/10.1109/ACCESS.2022.3222805) | [DOI do Dataset (IEEE DataPort)](https://doi.org/10.21227/swyw-6j78) | [Repositório Oficial (GitHub)](https://github.com/XiwenChen-Clemson/Flame_2_dataset) | [Localização de Chama (GitHub Auxiliar)](https://github.com/bot0231019/Wildfire-Flame) | [Página do Projeto FLAME](https://arazi2.github.io/aisends.github.io/project/flame)
* **Arquivo Local:** N/A (especificações técnicas verificadas via IEEE Access, IEEE DataPort e repositório oficial `XiwenChen-Clemson/Flame_2_dataset`)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Objetivo do trabalho / dataset:** Superar as duas maiores limitações do dataset FLAME 1 (que registrava apenas pilhas isoladas sem vento e sem sincronização entre câmeras RGB e IR): o **FLAME 2** captura **incêndios superficiais em propagação livre (*free-burning broadcast prescribed fire*)** em floresta aberta de pinheiros (*Kaibab National Forest*, Norte do Arizona, novembro de 2021) utilizando drones equipados com **câmeras duplas RGB e Infravermelho Térmico (LWIR) sincronizadas lado a lado**, enriquecido com ortomosaico georreferenciado pré-queima, nuvem de pontos $3\text{D}$ LiDAR/fotogramétrica, plano de queima e dados meteorológicos reais — tornando-se a **melhor base de dados existente para modelagem física espaço-temporal de frentes de incêndio via PINNs**!
* **Tipo de Dado:** `[x] Vídeo Contínuo` | `[x] Sequência Temporal de Imagens` | `[x] Imagens Estáticas`
* **Plataforma de Captura:** `[x] Drone (UAV)` | `[ ] Torre Fixa` | `[ ] Satélite` | `[ ] Solo`

## 2. Especificações Técnicas da Base de Dados

* **Modalidades / Bandas Espectrais (RGB, Infravermelho/Térmico, Multiespectral):**
  * Pares sincronizados **Visível (RGB)** + **Infravermelho Térmico de Onda Longa (LWIR)** capturados simultaneamente pelo drone **DJI Mavic 2 Enterprise Advanced** (sensor duplo integrado no mesmo gimbal estabilizado de 3 eixos, eliminando a dessincronia mecânica do FLAME 1!), complementados por nuvem de pontos $3\text{D}$ RGB pré-fogo e ortomosaico georreferenciado da área experimental.
* **Resolução Espacial e Taxa de Quadros (FPS / Intervalo Temporal):**
  * **Vídeos Brutos Originais:** RGB em **$1920 \times 1080$ (FHD) ou $3840 \times 2160$ (4K) a $30\text{ FPS}$**; Térmico IR em **$640 \times 512$ a $30\text{ FPS}$**.
  * **Pares Alinhados e Recortados para Deep Learning (`254p Frame Pairs`):** **$254 \times 254$ pixels** tanto para RGB quanto para IR, perfeitamente pareados temporalmente e recortados para o mesmo campo de visão (*Field of View* — FOV)!
* **Volume de Dados (total de quadros, vídeos, eventos de incêndio):**
  * **7 pares de vídeos sincronizados (RGB + Térmico)** cobrindo diferentes estágios e frentes de propagação contínua da queima prescrita na Floresta Nacional de Kaibab;
  * **$53\,451$ pares de quadros sincronizados RGB/IR** ($106\,902$ imagens no conjunto `254p Frame Pairs.zip`, tamanho compacto de **$8.30\text{ GB}$**!).
* **Tipo de Anotação / Ground Truth (Máscaras pixel a pixel, Bounding Boxes, Rótulos):**
  * Cada um dos $53\,451$ pares de quadros recebeu **dupla rotulagem binária por múltiplos especialistas humanos**, gerando 3 classes operacionais compostas (fogo/fumaça):
    1. **Flame / No-Flame ($Y_{\text{fire}} \in \{0, 1\}$):** Presença de chama/combustão ativa detectável visualmente no RGB ou termicamente no IR;
    2. **Smoke / No-Smoke ($Y_{\text{smoke}} \in \{0, 1\}$):** Marcado como positivo quando a pluma de fumaça encobre uma fração substancial ($\ge 50\%$) do quadro RGB (exatamente o cenário crítico onde câmeras comuns cegam, mas o canal IR enxerga a frente de fogo por baixo da fumaça!).
  *(Combinações testadas nos benchmarks de 3 classes: `Flame with Smoke`, `Flame with No Smoke`, `No Flame with No Smoke`).*
  * Além dos rótulos de classe, o repositório complementar dos autores (`bot0231019/Wildfire-Flame`) fornece rotinas de **localização espacial pixel a pixel da frente de chama** explorando a assinatura radiométrica do canal IR pareado!
* **Metadados Auxiliares Disponíveis (vento, temperatura, umidade, telemetria GPS/IMU):**
  * **Diferencial extraordinário para nossa PINN (ausente na maioria dos datasets de visão computacional!):** Inclui explicitamente na pasta `Supplementary Data` do IEEE DataPort:
    1. **Dados meteorológicos completos (*Weather Data*):** velocidade e direção do vento, temperatura ambiente e umidade relativa durante a queima;
    2. **Plano oficial da queima prescrita (*Burn Plan*):** descrição detalhada da vegetação/combustível florestal, topografia e padrão de ignição;
    3. **Ortomosaico RGB georreferenciado e Nuvem de Pontos $3\text{D}$ pré-queima:** permite converter distâncias em pixels para **metros reais no solo ($\text{m/pixel}$)** e extrair inclinação do terreno e distribuição espacial de copas/combustível $F_0(x,y)$!

## 3. Pipeline de Visão Computacional e Extração

* **Pré-processamento e Alinhamento (Registro RGB-IR, Estabilização/Homografia):**
  * Como o sensor RGB tem FOV mais largo que o sensor LWIR no Mavic 2 Enterprise Advanced, os autores realizaram **calibração geométrica e alinhamento de perspectiva/homografia cross-modal RGB $\leftrightarrow$ IR** para gerar os pares corregistrados $254 \times 254$.
  * Para uso na PINN: selecionar trechos nos 7 vídeos onde o drone opera em *hover* quase-estacionário (visada nadir/oblíqua fixa sobre a frente avançando) e aplicar **registro quadro a quadro no tempo ($t_k \to t_0$) por homografia** usando o ortomosaico pré-queima (ou feições estáticas fora da frente) para projetar todos os quadros em uma grade métrica fixa $(x, y) \in [0, L_x]\times[0, L_y]$ em metros!
* **Modelo / Método de Segmentação (U-Net, Threshold Térmico, Vision Transformer):**
  * O artigo avalia sistematicamente arquiteturas CNN de **fluxo único (*One-Stream*: apenas RGB ou apenas IR)** vs. **fluxo duplo multimodal (*Two-Stream Early/Late Fusion*: RGB + IR concatenados no nível de entrada ou no espaço latente de *features*)** usando backbones **LeNet-5, MobileNetV2, ResNet-18, VGG-16** e as redes customizadas leves **`Flame_one_stream` / `Flame_two_stream`** (`Adam`, `lr=1e-3` ou `1e-4`, `batch_size=64`).
  * Para localização/segmentação espacial fina da frente sem exigir milhares de polígonos manuais, combina-se **limiarização adaptativa/radiométrica e filtragem morfológica no canal IR** (que isola instantaneamente a zona ativa em combustão sem interferência da fumaça!) validada pela confirmação visual/contextual do canal RGB.
* **Como extrair o campo escalar $u(x,y,t) \in [0,1]$ a partir dos quadros:**
  **O FLAME 2 é o dataset dos sonhos para extrair $u(x,y,t)$ com fidelidade física!**
  1. **Modo Intensidade Ativa (compatível com o sistema acoplado Temperatura-Combustível de Mandel 2008 / Vogiatzoglou 2024):** Extrair diretamente do canal térmico IR corregistrado $I_{\text{IR}}(x,y,t)$ normalizado entre a temperatura/intensidade de fundo $I_a$ e o pico de chama $I_{\max}$:

$$
u_{\text{ativo}}(x,y,t) = \text{clip}\!\left(\frac{I_{\text{IR}}(x,y,t) - I_a}{I_{\max} - I_a}, \, 0, \, 1\right)
$$

  2. **Modo Fração Queimada Acumulada (compatível diretamente com a equação mínima Fisher-KPP $\partial_t u + \mathbf{v}\cdot\nabla u = D\nabla^2 u + ru(1-u)$ da Etapa 2 do `pre_projeto.md`!):** Tomar o envelope temporal monotônico acumulado até o instante $t$:

$$
u_{\text{acum}}(x,y,t) = \max_{0 \le \tau \le t} u_{\text{ativo}}(x,y,\tau) \in [0, 1]
$$

  *Por que essa transformação $u_{\text{acum}}(x,y,t) = \max_{\tau \le t} u_{\text{ativo}}(x,y,\tau)$ é genial?* Porque converte o pulso térmico instantâneo em uma **onda viajante monotônica $0 \to 1$** (onde $0$ = floresta virgem e $1$ = área já atingida pela frente de fogo), obedecendo **exatamente** à estrutura matemática assintótica da equação Fisher-KPP!

## 4. Resultados e Métricas

* **Métricas de Segmentação / Detecção (IoU, Dice, F1-Score, Precisão/Recall):**
  * Avalia **Accuracy, Precision, Recall, Macro-Precision, Macro-Recall e F1-Score** nas tarefas de classificação multiclasse (chama + fumaça).
  * Os modelos **Two-Stream (Fusão RGB + IR)** superam consistentemente os modelos unimodais (RGB-only ou IR-only) em todos os backbones (ResNet18, VGG16, MobileNetV2 e `Flame_two_stream`), elevando F1-score e acurácia acima de $95\%\text{–}99\%$ nos cenários de divisão padrão e reduzindo drasticamente falsos alarmes e falsos negativos.
* **Desempenho em Condições Adversas (oclusão por fumaça, iluminação):**
  * **Principal triunfo científico do FLAME 2:** Nos mais de $50\%$ de quadros com fumaça densa (`Flame with Smoke`), câmeras RGB sozinhas sofrem forte degradação porque a pluma branca/cinza esconde completamente a linha de fogo no solo. Como a radiação infravermelha de onda longa (LWIR, $8\text{–}14\,\mu\text{m}$) **atravessa a fumaça de aerossóis finos com atenuação mínima** (Lei de espalhamento de Mie/Rayleigh, pois o comprimento de onda $\lambda_{\text{IR}} \gg d_{\text{partícula}}$), o canal IR revela com nitidez cristalina a posição exata da frente de chama sob a cortina de fumaça!

## 5. Limitações e Desafios de Uso

* **Problemas de Movimento de Câmera / Variação de Ângulo:**
  * Assim como em todo vídeo coletado por UAV, há trechos em que o piloto move ou rotaciona o Mavic 2 Enterprise Advanced para acompanhar a queima prescrita. É obrigatório inspecionar os 7 pares de vídeos e recortar **sub-sequências de voo estacionário (ou movimento lento compensado por homografia sobre o ortomosaico)** para garantir que $(x,y)$ corresponda a pontos materiais fixos na superfície florestal.
* **Restrições de Licença, Tamanho ou Qualidade das Máscaras:**
  * Acesso aberto gratuito no IEEE DataPort (`254p Frame Pairs.zip` tem apenas $8.30\text{ GB}$, muito prático para download e armazenamento local!).
  * Os rótulos oficiais de fábrica dos $53\,451$ pares são em nível de quadro (*frame-level*), e não polígonos manuais pixel a pixel; todavia, como o canal IR já está alinhado pixel a pixel com o RGB, a extração contínua ou por limiar térmico radiométrico no canal IR é até **mais precisa e fisicamente fiel à intensidade térmica $u(x,y,t)$** do que polígonos binários desenhados a olho nu sobre chamas RGB ocluídas por fumaça!

## 6. Citações Diretas Úteis

> "Current forest monitoring technologies including satellite remote sensing, manned/piloted aircraft, and observation towers leave uncertainties about a wildfire's extent, behavior, and conditions in the fire's near environment, particularly during its early growth... Drone systems' unique features of 3D mobility, low flight altitude, and fast and easy deployment make them a valuable tool for early detection and assessment of wildland fires..." (p. 121301, Abstract)

> "The dataset provides rich RGB-thermal image pairs for wildfire flame... Infrared feeds help bypass heavy smoke constraints that usually obstruct standard cameras." (Descrição técnica do projeto FLAME 2 / IEEE Access, 2022)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Etapa 3` | `[x] Etapa 5`
* **Como integrar no pipeline $(x, y, t, u)$:**
  * **Candidato nº 1 a dataset principal de treinamento e validação da PINN no projeto de PIBIC!** Reúne tudo o que precisamos em um único pacote de $8.3\text{ GB}$:
    1. Propagação real de frente superficial em vegetação natural (*broadcast burn*, e não apenas fogueira estática);
    2. Canal térmico IR imune à fumaça $\implies$ fornece $u(x,y,t)$ limpo mesmo sob fumaça densa!
    3. Metadados reais de **vento, umidade, plano de queima e ortomosaico georreferenciado** $\implies$ permite comparar os parâmetros físicos $(D, r, \mathbf{v})$ descobertos inversamente pela PINN na **Etapa 5** contra o vento real medido em campo e a escala métrica real do terreno!
    4. Canal RGB pareado $\implies$ permite extrair em $t = 0$ um mapa espacial proxy de combustível inicial $F(x,y,0) \in [0,1]$ (ex.: índice de vegetação visível *Excess Green* $\text{ExG} = 2G - R - B$ separando copa/gramínea de solo exposto/estradas!).
* **Tratamento necessário antes de alimentar a PINN:**
  1. Identificar nos 7 vídeos do FLAME 2 as janelas temporais ($30\text{–}180\text{ s}$) de câmera estável mostrando claramente o avanço espacial da frente;
  2. Estabilizar os quadros via homografia em relação ao primeiro quadro $t_0$ (e escalonar pixels para metros usando o ortomosaico);
  3. Gerar ambos os tensores $(x, y, t, u_{\text{ativo}})$ (para o sistema acoplado $(u, F)$ de Mandel) e $(x, y, t, u_{\text{acum}})$ (envelope $\max_{\tau \le t}$ para a equação Fisher-KPP!), aplicando leve suavização Gaussiana espacial ($\sigma \approx 1.5\text{ px}$) para eliminar ruído de quantização de 8 bits antes de treinar a PINN.
* **Próximos passos:**
  * [ ] Baixar o pacote `254p Frame Pairs.zip` ($8.3\text{ GB}$) e a pasta `Supplementary Data` (meteorologia + plano de queima) do FLAME 2 no IEEE DataPort e catalogar os intervalos de quadros com avanço de frente mais limpo.
