# [Shamsoshoara et al., 2021] — Aerial Imagery Pile Burn Detection Using Deep Learning: The FLAME Dataset

* **Título Original:** *Aerial imagery pile burn detection using deep learning: The FLAME dataset*
* **Referência (ABNT):** SHAMSOSHOARA, Alireza; AFGHAH, Fatemeh; RAZI, Abolfazl; ZHENG, Liming; FULÉ, Peter Z.; BLASCH, Erik. Aerial imagery pile burn detection using deep learning: The FLAME dataset. **Computer Networks**, v. 193, art. 108001, 2021. DOI: 10.1016/j.comnet.2021.108001.
* **Eixo Temático:** Eixo 4 — Visão Computacional, Segmentação e Bases de Dados
* **Links Diretos:** [Preprint Completo (arXiv:2012.14036)](https://arxiv.org/abs/2012.14036) | [PDF Direto](https://arxiv.org/pdf/2012.14036.pdf) | [DOI](https://doi.org/10.1016/j.comnet.2021.108001) | [Dataset (IEEE DataPort)](https://dx.doi.org/10.21227/qad6-r683) | [Código e Modelos (GitHub)](https://github.com/AlirezaShamsoshoara/Fire-Detection-UAV-Aerial-Image-Classification-Segmentation-UnmannedAerialVehicle)
* **Arquivo Local:** N/A (texto integral de 27 páginas verificado via `arXiv:2012.14036v1`)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Objetivo do trabalho / dataset:** Criar e disponibilizar publicamente o primeiro conjunto de dados multimodais aéreos de referência — **FLAME (*Fire Luminosity Airborne-based Machine learning Evaluation*)** — capturado por múltiplos drones durante uma queima prescrita de pilhas de resíduos florestais (*pile burns*) em floresta de *ponderosa pine* no Arizona (Observatory Mesa, Flagstaff, 16/01/2020), estabelecendo baselines completos de aprendizado profundo para (1) classificação binária quadro a quadro (*Fire* vs. *No-Fire* via rede Xception) e (2) **segmentação semântica pixel a pixel das bordas de chama** (via arquitetura U-Net customizada com máscaras *ground truth*).
* **Tipo de Dado:** `[x] Vídeo Contínuo` | `[x] Sequência Temporal de Imagens` | `[x] Imagens Estáticas`
* **Plataforma de Captura:** `[x] Drone (UAV)` | `[ ] Torre Fixa` | `[ ] Satélite` | `[ ] Solo`

## 2. Especificações Técnicas da Base de Dados

* **Modalidades / Bandas Espectrais (RGB, Infravermelho/Térmico, Multiespectral):**
  Quatro paletas espectrais/térmicas gravadas a partir de 3 sensores embarcados em 2 drones (**DJI Matrice 200** + **DJI Phantom 3 Professional**, Tabela 1, p. 5):
  1. **Espectro Visível Normal (RGB):** Câmeras DJI Zenmuse X4S ($20\text{ MP}$, FOV $84^\circ$, gimbal estabilizado no Matrice 200) e câmera nativa do Phantom 3 ($12.4\text{ MP}$, FOV $94^\circ$);
  2. **Infravermelho Térmico (FLIR Vue Pro R):** Lente térmica de $6.8\text{ mm}$, FOV $45^\circ$ (sem gimbal), gravado em três paletas radiométricas/pseudocor: **WhiteHot**, **GreenHot** e **Fusion**!
* **Resolução Espacial e Taxa de Quadros (FPS / Intervalo Temporal):**
  * Vídeos RGB Zenmuse X4S: **$1280 \times 720$ (HD) a $29\text{ FPS}$** (codec H.264, `.MP4`), incluindo gravação contínua de $6$ minutos desde o instante inicial de ignição de uma pilha!
  * Vídeo RGB Phantom 3: **$3840 \times 2160$ (4K UHD) a $30\text{ FPS}$** (`.MOV`).
  * Vídeos Térmicos FLIR Vue Pro R (*WhiteHot*, *GreenHot*, *Fusion*): **$640 \times 512$ a $30\text{ FPS}$** (`.MOV`).
  * Quadros extraídos prontos para ML: **$254 \times 254$ pixels** (para classificação) e **$3840 \times 2160$ redimensionados para $512 \times 512$ pixels** (para segmentação U-Net).
* **Volume de Dados (total de quadros, vídeos, eventos de incêndio):**
  * **6 vídeos brutos completos** (Tabela 2, p. 7): $966\text{ s}$ + $399\text{ s}$ (Zenmuse RGB), $89\text{ s}$ (*WhiteHot*), $305\text{ s}$ (*GreenHot*), $25\text{ min}$ (*Fusion* térmico, $2.83\text{ GB}$) e $17\text{ min}$ (Phantom 4K RGB, $32\text{ GB}$).
  * **Classificação ($47\,992$ quadros rotulados):** $39\,375$ quadros de treino/validação ($25\,018$ *Fire* e $14\,357$ *No-Fire*, capturados pelo Matrice 200/Zenmuse) + $8\,617$ quadros independentes de teste ($5\,137$ *Fire* e $3\,480$ *No-Fire*, capturados pelo Phantom 3 — **zero sobreposição de sensor entre treino e teste**!).
  * **Segmentação ($2\,003$ pares imagem + máscara):** $2\,003$ quadros RGB UHD com máscaras binárias `.PNG` correspondentes.
* **Tipo de Anotação / Ground Truth (Máscaras pixel a pixel, Bounding Boxes, Rótulos):**
  * Rótulos binários por quadro (*Fire* / *No-Fire*) para $47\,992$ imagens;
  * **Máscaras binárias pixel a pixel (`.PNG`) desenhadas manualmente por especialistas humanos** (*Subject Matter Experts* — SME) via polígonos precisos no *MATLAB Image Labeler* sobre $2\,003$ quadros de alta resolução!
* **Metadados Auxiliares Disponíveis (vento, temperatura, umidade, telemetria GPS/IMU):**
  * Condições meteorológicas gerais documentadas do experimento em Flagstaff, AZ (16 de janeiro de 2020: temperatura ambiente de $43\,^\circ\text{F} \approx 6\,^\circ\text{C}$, céu parcialmente nublado com neve residual no solo circundante e **vento praticamente nulo** — excelente cenário de controle para testar **difusão-reação isotrópica pura $\mathbf{v} \approx \mathbf{0}$**!). Não inclui logs contínuos quadro a quadro de GPS/IMU sincronizados nos arquivos JPEG.

## 3. Pipeline de Visão Computacional e Extração

* **Pré-processamento e Alinhamento (Registro RGB-IR, Estabilização/Homografia):**
  * No FLAME 1, as câmeras RGB e FLIR não foram disparadas em par perfeitamente corregistrado (a FLIR Vue Pro R operava sem gimbal, com FOV de $45^\circ$ vs. $84^\circ/94^\circ$ das câmeras RGB). Para extrair séries espaço-temporais $u(x,y,t)$ em referencial fixo no solo a partir dos trechos de voo pairado (*hovering*), é indispensável aplicar **registro por homografia planar** (SIFT/ORB + RANSAC sobre árvores/rochas estáticas do entorno) para cancelar a deriva e vibração do drone.
* **Modelo / Método de Segmentação (U-Net, Threshold Térmico, Vision Transformer):**
  1. **Filtro de Classificação (Xception enxuta, Fig. 3, p. 10):** Entrada $254\times 254\times 3$ reescalonada por $1/255$, convoluções separáveis em profundidade (*depthwise separable convolutions*) com conexões residuais, Batch Normalization, ReLU e saída Sigmoid com perda Binary Cross-Entropy (`Adam(lr=1e-3)`, 40 épocas).
  2. **Segmentação Pixel a Pixel (U-Net Customizada com ELU, Fig. 4, p. 14):** Entrada $512 \times 512 \times 3$, 4 blocos codificadores (*downsampling*: $16 \to 32 \to 64 \to 128$ filtros $3\times 3$, `MaxPooling2D(2,2)`) + gargalo (*bottleneck* de $256$ filtros) + 4 blocos decodificadores (`Conv2DTranspose` + *skip connections*), substituindo ReLU pela ativação suave **ELU (*Exponential Linear Unit*)** e regularização `Dropout(0.1–0.3)`, concluindo com `Conv2D(1)` + **Sigmoid** pixel a pixel!
* **Como extrair o campo escalar $u(x,y,t) \in [0,1]$ a partir dos quadros:**
  O FLAME permite duas extrações complementares diretamente compatíveis com a nossa PINN:
  * **Via U-Net nos quadros RGB:** Em vez de binarizar rigidamente a saída da última camada em $\{0, 1\}$, utilizar diretamente o **mapa contínuo de probabilidade Sigmoid** $p_{\text{U-Net}}(x,y,t) \in (0, 1)$ (ou suavizar a máscara binária com filtro Gaussiano de largura física equivalente à zona de difusão) como observação escalar $u(x,y,t)$!
  * **Via vídeo térmico *WhiteHot* ($640\times 512$, $30\text{ FPS}$):** A luminância monocromática $I_{\text{IR}}(x,y,t) \in [0, 255]$ na paleta *WhiteHot* é monotonamente proporcional à temperatura radiométrica superficial; normalizando-a acima do fundo ambiente $I_a$ por $u(x,y,t) = \text{clip}\!\left(\frac{I_{\text{IR}}(x,y,t) - I_a}{I_{\max} - I_a}, 0, 1\right)$, obtém-se um campo escalar térmico contínuo $u \in [0,1]$!

## 4. Resultados e Métricas

* **Métricas de Segmentação / Detecção (IoU, Dice, F1-Score, Precisão/Recall):**
  * **Classificação Cross-Drone (Treino no Matrice/Zenmuse $\to$ Teste no Phantom 3, Tabela 3, p. 15):** Acurácia de treino $96.79\%$, validação $94.31\%$ e **teste em câmera distinta $76.23\%$** (comprovando generalização entre sensores sem viés de hardware, porém sem vazamento temporal entre quadros do mesmo vídeo!).
  * **Segmentação U-Net das Bordas de Fogo (Tabela 4, p. 17):**
    * **Precisão (*Precision*):** **$91.99\%$**
    * **Revocação (*Recall*):** **$83.88\%$**
    * **F1-Score (equivalente ao coeficiente Dice!):** **$87.75\%$**
    * **Mean IoU (*Intersection-over-Union*):** **$78.17\%$**
    * **AUC:** **$99.85\%$** e Especificidade: **$99.96\%$**!
* **Desempenho em Condições Adversas (oclusão por fumaça, iluminação):**
  * Supera amplamente limiares clássicos de cor RGB/HSV (que confundem reflexos solares/pôr do sol e solo avermelhado com fogo). Nos quadros RGB onde a pluma de fumaça encobre parcialmente a base da pilha em chamas, a U-Net perde parte do contorno oculto (motivando o uso dos vídeos térmicos FLIR do próprio dataset ou a fusão RGB+IR introduzida no FLAME 2!).

## 5. Limitações e Desafios de Uso

* **Problemas de Movimento de Câmera / Variação de Ângulo:**
  * O drone se desloca, gira e muda de altitude ao longo dos vídeos longos ($17\text{–}25\text{ min}$), e a câmera térmica FLIR Vue Pro R não tinha estabilização mecânica (gimbal). Portanto, **não se pode empilhar quadros brutos $(i,j,k)$ diretamente como coordenadas físicas $(x,y,t)$** sem antes selecionar janelas temporais de voo estacionário e aplicar estabilização/homografia planar!
* **Restrições de Licença, Tamanho ou Qualidade das Máscaras:**
  * Licença aberta acadêmica (IEEE DataPort); pacote completo pesa $\sim 43\text{ GB}$ (mas os subconjuntos de segmentação `.PNG`/`.JPEG` e vídeos térmicos *WhiteHot* têm apenas $45\text{ MB}\text{–}5.3\text{ GB}$, muito leves!).
  * **Atenção física importante:** Como o experimento foi uma queima de **pilhas delimitadas de galhos (*pile burn*) cercadas por neve/solo frio**, o fogo cresce dentro da pilha (excelente para o vídeo de $6\text{ min}$ desde a ignição!), mas não se propaga livremente por quilômetros de floresta contínua — para propagação livre (*broadcast fire*), o **FLAME 2** complementa perfeitamente o FLAME 1!

## 6. Citações Diretas Úteis

> "Fire detection using segmentation methods to precisely determine fire borders. A deep learning method is designed based on the U-Net up-sampling and down-sampling approach to extract a fire mask from the video frames. Our FLAME method approached a precision of 92%, and recall of 84%." (pp. 1–2, Abstract)

> "Perhaps, another important research direction would be developing integrative imagery-based fire spread models by incorporating other environmental factors such as the terrain model, and the vegetation fuel profile of the region. Extracting such factors from the images and videos and comparing with alternative sources can advance the image-based fire modeling algorithms." (p. 19, Seção 5 — *Open Challenges*)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Etapa 3` | `[x] Etapa 5`
* **Como integrar no pipeline $(x, y, t, u)$:**
  * **Ponte pronta para a Etapa 3 do `pre_projeto.md`!** Podemos usar diretamente os **$2\,003$ pares de imagens + máscaras manuais** do FLAME 1 (e o código aberto da U-Net com ativação ELU no GitHub oficial dos autores) para treinar/validar nosso extrator de máscaras de chama em menos de 1 hora em GPU!
  * Além disso, o **vídeo contínuo de $6$ minutos desde o início da ignição de uma pilha em condição sem vento** e o **vídeo térmico *WhiteHot* ($89\text{ s}$, $45\text{ MB}$)** fornecem o **primeiro teste experimental real controlado (quase-isotrópico, $\mathbf{v} \approx \mathbf{0}$)** para calibrar nossa PINN Fisher-KPP radial antes de enfrentar frentes fortemente advectivas!
* **Tratamento necessário antes de alimentar a PINN:**
  1. Selecionar clipes contíguos ($30\text{ s}\text{–}120\text{ s}$) com visada aproximadamente nadir/oblíqua estável;
  2. Aplicar homografia planar (`cv2.findHomography` sobre pontos-chave do fundo estático fora da zona de fumaça) para fixar o sistema de coordenadas $(x,y)$ no solo;
  3. Subamostrar temporalmente de $30\text{ FPS}$ para $1\text{–}2\text{ FPS}$ (evitando redundância massiva e respeitando o alerta da Etapa 5 do `pre_projeto.md` de **separar partições por blocos temporais/vídeos distintos** para não vazar quadros vizinhos quase idênticos entre treino e teste!).
* **Próximos passos:**
  * [ ] Baixar o subconjunto de segmentação ($2\,003$ máscaras) e os vídeos térmicos *WhiteHot*/*GreenHot* do FLAME 1 e replicar a U-Net baseline ($F_1 \approx 87.8\%, \text{IoU} \approx 78.2\%$) como extrator automático de $u(x,y,t)$ da Etapa 3.
