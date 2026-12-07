# [Dewangan et al., 2022 & HPWREN, 2024] — FIgLib & SmokeyNet: Dataset and Deep Learning Model for Real-Time Wildland Fire Smoke Detection

* **Título Original:** *FIgLib & SmokeyNet: Dataset and Deep Learning Model for Real-Time Wildland Fire Smoke Detection*
* **Referência (ABNT):** DEWANGAN, Anshuman; PANDE, Yash; BRAUN, Hans-Werner; VERNON, Frank; PEREZ, Ismael; ALTINTAS, Ilkay; COTTRELL, Garrison W.; NGUYEN, Mai H. FIgLib & SmokeyNet: Dataset and Deep Learning Model for Real-Time Wildland Fire Smoke Detection. **Remote Sensing**, v. 14, n. 4, art. 1007, 2022. DOI: 10.3390/rs14041007. *(Portal contínuo: HPWREN Fire Ignition Image Library — FIgLib, UC San Diego, 2021–2024).*
* **Eixo Temático:** Eixo 4 — Visão Computacional, Segmentação e Bases de Dados
* **Links Diretos:** [Artigo Completo (MDPI)](https://www.mdpi.com/2072-4292/14/4/1007) | [PDF Direto (MDPI)](https://www.mdpi.com/2072-4292/14/4/1007/pdf) | [DOI](https://doi.org/10.3390/rs14041007) | [Portal Oficial da Base (HPWREN FIgLib)](https://www.hpwren.ucsd.edu/FIgLib) | [Código Oficial SmokeyNet (GitLab)](https://gitlab.nrp-nautilus.io/anshumand/pytorch-lightning-smoke-detection)
* **Arquivo Local:** N/A (texto integral de 15 páginas verificado via *MDPI Remote Sensing*)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Objetivo do trabalho / dataset:** Apresentar a **Fire Ignition Library (FIgLib)** — uma base pública de grande escala com quase **$25\,000$ imagens temporais rotuladas** cobrindo **$315$ eventos reais de ignição e crescimento inicial de incêndios florestais** capturados por **câmeras fixas em topos de montanhas** da rede *High Performance Wireless Research and Education Network* (HPWREN, contínuamente expandida até 2024+) no Sul da Califórnia — e propor o **SmokeyNet**, uma arquitetura espaço-temporal híbrida (**CNN + LSTM + Vision Transformer**) com supervisão intermediária em grade (*tiled intermediate supervision*) capaz de detectar e localizar fumaça de ignições reais em tempo real ($\sim 3\text{ min}$ após o início do fogo), superando a acurácia humana.
* **Tipo de Dado:** `[ ] Vídeo Contínuo` | `[x] Sequência Temporal de Imagens` | `[ ] Imagens Estáticas`
* **Plataforma de Captura:** `[ ] Drone (UAV)` | `[x] Torre Fixa` | `[ ] Satélite` | `[ ] Solo`

## 2. Especificações Técnicas da Base de Dados

* **Modalidades / Bandas Espectrais (RGB, Infravermelho/Térmico, Multiespectral):**
  * Imagens ópticas no espectro visível (**RGB diurno**; sequências noturnas monocromáticas/IR de baixa luz existem no arquivo bruto HPWREN, mas $10$ incêndios P&B e $19$ noturnos foram filtrados no benchmark padrão do SmokeyNet, p. 3). Cada estação de montanha possui um *cluster* de 4 câmeras cobrindo $90^\circ+$ cada ($360^\circ$ permanentes ao longo de anos!).
* **Resolução Espacial e Taxa de Quadros (FPS / Intervalo Temporal):**
  * **Altíssima resolução espacial nativa:** **$1536 \times 2048$ pixels** ou **$2048 \times 3072$ pixels**, dependendo do modelo da câmera da torre.
  * **Cadência temporal fixa ($\Delta t = 60\text{ s}$):** Imagens capturadas a intervalos regulares de **aproximadamente $1$ minuto ($60\text{ s}$)**, cobrindo tipicamente **$40$ minutos antes da ignição até $40$ minutos após a ignição** ($81$ quadros sequenciais por incêndio = $80\text{ min}$ de evolução espaço-temporal real!).
* **Volume de Dados (total de quadros, vídeos, eventos de incêndio):**
  * Versão benchmark do artigo (dezembro/2021): **$315$ sequências reais de incêndios florestais** registradas entre junho de 2016 e julho de 2021 por **$101$ câmeras em $30$ estações montanhosas**, somando **$24\,800$ imagens de alta resolução** ($270$ incêndios elegíveis na divisão rigorosa *por evento de incêndio*: $144$ incêndios / $11.3\text{ K}$ imagens para treino, $64$ incêndios / $4.9\text{ K}$ imagens para validação, e $62$ incêndios / $4.9\text{ K}$ imagens para teste — Tabela 1, p. 4). O portal HPWREN FIgLib (2024) continua adicionando novos eventos verificados de ignição da Califórnia!
* **Tipo de Anotação / Ground Truth (Máscaras pixel a pixel, Bounding Boxes, Rótulos):**
  1. **Rótulos temporais binários por quadro (`smoke` / `no-smoke`)** em todas as sequências (ancorados no instante exato $t = 0$ da ignição);
  2. **Máscaras poligonais de contorno (*contour masks*) e *bounding boxes* anotadas por humanos** (equipe do *Argonne National Laboratory*) para **$144$ incêndios de treinamento**, que o SmokeyNet converte em **rótulos espaciais localizados por ladrilho (*tile-level binary labels*)** (ladrilho positivo se contiver $> 250$ pixels da máscara de contorno, equivalente a $0.5\%$ da área do *tile*, p. 5)!
* **Metadados Auxiliares Disponíveis (vento, temperatura, umidade, telemetria GPS/IMU):**
  * **Câmeras com posição, orientação azimutal e geometria $100\%$ fixas!** Além disso, a rede **HPWREN / WIFIRE** (UC San Diego) opera estações meteorológicas co-localizadas nas mesmas torres montanhosas do Sul da Califórnia (fornecendo séries históricas de vento, rajadas, umidade relativa e temperatura nos horários exatos dos timestamps de cada incêndio!).

## 3. Pipeline de Visão Computacional e Extração

* **Pré-processamento e Alinhamento (Registro RGB-IR, Estabilização/Homografia):**
  * **Enorme vantagem operacional de câmeras fixas:** Não há movimento nem deriva de câmera! O alinhamento temporal pixel a pixel entre $t_k$ e $t_{k-1}$ já é nativo e exato (dispensando SIFT/RANSAC quadro a quadro e viabilizando subtração direta de fundo, como o canal `MOG2` testado no Apêndice C, p. 13!).
  * No pipeline do SmokeyNet: redimensiona-se a imagem para $1392 \times 1856$, remove-se a faixa superior de $352$ linhas (céu alto acima do horizonte para eliminar nuvens irrelevantes) e particiona-se o quadro em uma **grade de $45$ ladrilhos sobrepostos (*overlapping tiles*) de $224 \times 224$ pixels**.
* **Modelo / Método de Segmentação (U-Net, Threshold Térmico, Vision Transformer):**
  * **Arquitetura espaço-temporal em 3 estágios — SmokeyNet (Seção 4.2–4.3, pp. 5–6):**
    1. **CNN Backbone (ResNet-34 ou MobileNetV3Large pré-treinada no ImageNet):** Extrai *embeddings* visuais espaciais independentemente para cada um dos $45$ ladrilhos no instante atual $t$ e no instante anterior $t - 60\text{ s}$ ($2$ ou $3$ quadros consecutivos);
    2. **LSTM Temporal por Ladrilho:** Combina temporalmente os *embeddings* de $t-1$ e $t$ no mesmo ladrilho $(i,j)$, capturando o **movimento ascendente/expansivo** que diferencia fumaça real de neblina estática ou reflexos solares;
    3. **Vision Transformer (ViT) Espacial Global:** Aplica *self-attention* entre todos os $45$ ladrilhos do quadro, integrando o contexto espacial global da paisagem + um *token* `CLS` para decisão global da imagem!
    * **Supervisão Intermediária Ponderada:** Aplica cabeças lineares (`256 -> 64 -> 1 -> Sigmoid`) em *cada ladrilho* na saída da CNN, da LSTM e do ViT ($\mathcal{L} = \text{BCE}_{\text{image}} + \sum_{i=1}^{45}(\text{BCE}_i^{\text{CNN}} + \text{BCE}_i^{\text{LSTM}} + \text{BCE}_i^{\text{ViT}})$, com peso positivo $5$ na imagem e $40$ nos ladrilhos para compensar o desbalanceamento de classe!).
* **Como extrair o campo escalar $u(x,y,t) \in [0,1]$ a partir dos quadros:**
  1. **Mapa espacial de probabilidade/densidade da frente de fumaça/ignição:** Tanto as **máscaras poligonais de contorno** dos $144$ incêndios anotados quanto o mapa espacial de probabilidades das cabeças por ladrilho $\hat{p}_{i,j}(t) \in (0, 1)$ (interpolado bicubicamente ou refinado por subtração de fundo `MOG2` / **SAM** dentro dos ladrilhos ativos) fornecem diretamente uma sequência temporal de $40$ quadros pós-ignição espaçados de $\Delta t = 60\text{ s}$!
  2. **Transformação de Perspectiva Oblíqua (Torre de Montanha $\to$ Plano Topográfico $(x,y)$):** Como as câmeras HPWREN filmam a paisagem em **visada oblíqua panorâmica** a partir do topo de montanhas, a expansão vertical da coluna de fumaça mistura coordenada horizontal $(x,y)$ com altitude $z$; para modelar propagação horizontal no solo $(x,y)$, deve-se rastrear a **base inferior (pé) do contorno da pluma/chama** ancorada ao terreno e projetá-la por homografia planar/MDE!

## 4. Resultados e Métricas

* **Métricas de Segmentação / Detecção (IoU, Dice, F1-Score, Precisão/Recall):**
  * **SmokeyNet (`ResNet34 + LSTM + ViT`, Tabela 2, p. 8):**
    * **Accuracy:** **$83.49\%$** ($83.62\%$ com 3 frames) — **superando a acurácia média de avaliadores humanos ($78.5\% \pm 1.52\%$, p. 9)!**
    * **F1-Score:** **$82.59\%$** ($82.83\%$ com 3 frames, empatado com humanos em $82.8\%$)
    * **Precision:** **$89.84\%$** ($90.85\%$ com 3 frames) e **Recall:** **$76.45\%$** (superior ao recall humano de $74.4\%$)
    * **Tempo Médio até Detecção (*Time-to-Detection* — TTD):** apenas **$3.12$ minutos** após o início da ignição ($2.43\text{ min}$ na variante `MobileNetFPN + LSTM + ViT` com $32.5\text{ ms/img}$!), superando amplamente Faster R-CNN ($F_1 = 66.92\%, \text{TTD} = 5.01\text{ min}$), Mask R-CNN ($F_1 = 69.94\%$) e ResNet-50 estática de 1 quadro ($A = 68.51\%$).
* **Desempenho em Condições Adversas (oclusão por fumaça, iluminação):**
  * Excelente rejeição a *glare* solar intenso e bruma seca (*haze*, Fig. 1a–b), graças ao módulo temporal LSTM; a principal fonte remanescente de falsos positivos são **nuvens baixas em movimento** que cruzam as encostas das montanhas (se corrigidas, a acurácia subiria para $85.8\%$ e a precisão para $94.8\%$, p. 9), enquanto os falsos negativos concentram-se nos primeiros $1\text{–}3$ minutos onde o fio de fumaça inicial é quase invisível.

## 5. Limitações e Desafios de Uso

* **Problemas de Movimento de Câmera / Variação de Ângulo:**
  * **Zero movimento de câmera** (grande ponto forte!), porém **geometria de projeção fortemente oblíqua/panorâmica** (visão lateral da encosta/vale distante a quilômetros, e não visão aérea nadir vertical como nos drones do FLAME 1/2). Consequentemente, a maior parte da área visível da máscara corresponde à **pluma atmosférica $3\text{D}$ de fumaça** transportada pelo vento, e não diretamente ao perímetro planar $2\text{D}$ de chama no chão (exceto em incêndios próximos à torre ou noturnos/incandescentes).
* **Restrições de Licença, Tamanho ou Qualidade das Máscaras:**
  * Totalmente público e gratuito (`hpwren.ucsd.edu/FIgLib` + código PyTorch Lightning aberto no GitLab).
  * Faltam máscaras de contorno em $\sim 20\%$ ($1\,213$) das imagens positivas dos $144$ incêndios anotados (p. 5), e $114$ das $315$ sequências possuem em média $6.6$ quadros faltantes ao longo dos $81$ minutos (lacunas temporais de $1\text{–}3\text{ min}$ que, felizmente, **uma PINN de tempo contínuo lida com total naturalidade**, pois não exige $\Delta t$ uniforme!).

## 6. Citações Diretas Úteis

> "Splitting the data by fires instead of images ensures that no data related to the test set are in the training set, to obtain a more representative evaluation of the model's real-world performance. Otherwise, the model would be evaluated on images of fires for which it has already trained on using other frames of the video sequence; the performance of the model in this scenario might be overstated..." (p. 4, Seção 3.2)

> "When trained on the FIgLib dataset, SmokeyNet outperforms comparable baselines and rivals human performance... SmokeyNet achieved a higher accuracy [83.49% vs 78.5%] and similar F1-score [82.59% vs 82.8%] compared to human performance." (p. 1, Abstract e p. 9, Seção 6.2)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Etapa 3` | `[x] Etapa 5`
* **Como integrar no pipeline $(x, y, t, u)$:**
  * Referência já citada no `pre_projeto.md` (Seções 2 e 4)! Contribui de maneira decisiva em três frentes do nosso projeto:
    1. **Regra metodológica obrigatória na Etapa 5 (prevenção de *data leakage*):** A citação da p. 4 de Dewangan et al. fundamenta exatamente a exigência escrita na Etapa 5 do nosso `pre_projeto.md`: *"O conjunto de dados será separado em treinamento, validação e teste, evitando que quadros muito semelhantes do mesmo vídeo contaminem diferentes partições"*. Devemos citar Dewangan et al. (2022) ao justificar a divisão *por evento de incêndio* (para os extratores de visão computacional) e *por horizonte temporal futuro* ($t \in [0, T_{\text{treino}}]$ para assimilação $\to t \in (T_{\text{treino}}, T_{\text{teste}}]$ para extrapolação preditiva da PINN)!
    2. **Vantagem natural da PINN para quadros faltantes (*irregular timestamps*):** No FIgLib, $114$ incêndios têm quadros faltantes ($\Delta t$ irregular de $60\text{ s}, 120\text{ s}, 180\text{ s}$). Enquanto redes recorrentes discretas (LSTM/ConvLSTM) sofrem quando faltam quadros na sequência, nossa PINN recebe a coordenada contínua real $t \in \mathbb{R}^+$ de cada timestamp e interpola/extrapola fisicamente através de lacunas arbitrárias!
    3. **Modelagem complementar de dispersão espaço-temporal de fumaça / frente lateral:** Como as câmeras são $100\%$ fixas e possuem $40\text{ min}$ pós-ignição a $\Delta t = 60\text{ s}$ com $144$ incêndios já anotados com máscaras de contorno, o FIgLib serve como excelente benchmark de **câmera fixa** para testar a equação de advecção-difusão-reação sobre a evolução espacial da pluma/frente de ignição em encostas sem nenhum erro de movimento de drone!
* **Tratamento necessário antes de alimentar a PINN:**
  * Selecionar entre os $144$ incêndios com máscaras de contorno aqueles filmados contra encostas inclinadas voltadas para a câmera (onde o plano da encosta é bem visível, minimizando oclusão de horizonte), extrair os timestamps exatos $t_k$ dos nomes dos arquivos HPWREN, converter as máscaras poligonais (ou mapas de diferença `MOG2` ponderados pela máscara) em $u(x,y,t_k) \in [0,1]$ e reservar os últimos $10\text{–}15\text{ min}$ da sequência para avaliar a previsão futura (*forecast*) da PINN na Etapa 5.
* **Próximos passos:**
  * [ ] Selecionar 3 a 5 sequências completas de $81$ quadros do FIgLib com encosta bem visível e máscaras de contorno completas para compor o estudo de caso de **câmera fixa com timestamps irregulares** na Etapa 3/5, complementando o estudo de caso aéreo nadir do **FLAME 2**.
