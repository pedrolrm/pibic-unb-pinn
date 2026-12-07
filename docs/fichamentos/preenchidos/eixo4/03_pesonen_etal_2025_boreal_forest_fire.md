# [Pesonen et al., 2025] — Boreal Forest Fire: UAV-Collected Wildfire Detection and Smoke Segmentation Dataset

* **Título Original:** *Boreal Forest Fire: UAV-collected Wildfire Detection and Smoke Segmentation Dataset*
* **Referência (ABNT):** PESONEN, Julius; RAITA-HAKOLA, Anna-Maria; JOUTSALAINEN, Jukka; HAKALA, Teemu; AKHTAR, Waleed; KOIVUMÄKI, Niko; MARKELIN, Lauri; SUOMALAINEN, Juha; ALVES DE OLIVEIRA, Raquel; PÖLÖNEN, Ilkka; HONKAVAARA, Eija. Boreal Forest Fire: UAV-collected Wildfire Detection and Smoke Segmentation Dataset. **Scientific Data**, v. 12, n. 1, art. 1419, 2025. DOI: 10.1038/s41597-025-05634-0.
* **Eixo Temático:** Eixo 4 — Visão Computacional, Segmentação e Bases de Dados
* **Links Diretos:** [PDF Oficial (Nature Scientific Data)](https://www.nature.com/articles/s41597-025-05634-0.pdf) | [DOI Oficial](https://doi.org/10.1038/s41597-025-05634-0) | [Dataset Oficial (Fairdata Finland)](https://doi.org/10.23729/fd-72c6cf74-b8eb-3687-860d-bf93a1ab94c9) | [ResearchGate](https://www.researchgate.net/publication/394473461_Boreal_Forest_Fire_UAV-collected_Wildfire_Detection_and_Smoke_Segmentation_Dataset)
* **Arquivo Local:** N/A (texto integral de 11 páginas verificado via *Nature Scientific Data*)
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[x] Fichado`
* **Data:** 07/12/2026

## 1. Síntese Executiva

* **Objetivo do trabalho / dataset:** Suprir a escassez crítica de bases de dados aéreas de acesso aberto com anotações de detecção e **máscaras de segmentação de fumaça e cenas de incêndios florestais reais**, disponibilizando imagens e clipes de vídeo 4K coletados por drone durante **quatro queimadas controladas de restauração florestal em florestas boreais da Finlândia** (verão de 2022), co-anotados por especialistas humanos e pelo modelo fundacional de visão computacional **Segment Anything Model (SAM)** sob licença aberta CC-BY 4.0.
* **Tipo de Dado:** `[x] Vídeo Contínuo` | `[x] Sequência Temporal de Imagens` | `[x] Imagens Estáticas`
* **Plataforma de Captura:** `[x] Drone (UAV)` | `[ ] Torre Fixa` | `[ ] Satélite` | `[ ] Solo`

## 2. Especificações Técnicas da Base de Dados

* **Modalidades / Bandas Espectrais (RGB, Infravermelho/Térmico, Multiespectral):**
  * **Espectro Visível (RGB) em altíssima definição (4K Cinema)** capturado por drone **DJI Phantom 4** em altitudes variando de $10\text{ m}$ a $200\text{ m}$ acima do solo e distâncias $< 500\text{ m}$ da frente de queima, com ângulo de inclinação (*pitch*) da câmera variando continuamente entre **$0^\circ$ (visada horizontal panorâmica) e $-90^\circ$ (visada nadir vertical diretamente para baixo!)** (p. 3).
* **Resolução Espacial e Taxa de Quadros (FPS / Intervalo Temporal):**
  * Resolução espacial nativa **4K Cinema: $4096 \times 2160$ pixels**;
  * Clipes de vídeo (`.MP4`) cortados sem perda de qualidade e sem recodificação (*lossless cutting* via `LosslessCut`/FFmpeg) em segmentos padronizados de **$30$ segundos** contínuos.
* **Volume de Dados (total de quadros, vídeos, eventos de incêndio):**
  Coletado em **4 localidades distintas na Finlândia** durante o verão boreal de 2022 — **Evo** (24/05/2022, $931$ imgs), **Heinola** (28/06/2022, $943$ imgs), **Karkkila** (06/07/2022, $1\,313$ imgs) e **Ruokolahti** (15/08/2022, $1\,767$ imgs) — e estruturado em **três subconjuntos complementares** (Fig. 8, p. 6):
  * **Subset A (Detecção por Bounding Boxes):** **$4\,954$ imagens 4K** ($4\,698$ com fumaça/incêndio + $256$ imagens vazias de controle negativo para evitar falsos positivos em reflexos de lagos e nuvens nórdicas);
  * **Subset B (Clipes de Vídeo Curados):** **$292$ clipes de vídeo de $30\text{ s}$ cada** ($\approx 146$ minutos de vídeo 4K real!), rotulados com presença/ausência de fumaça e contendo abundante material com **chamas visíveis em propagação** (p. 2 e p. 9);
  * **Subset C (Máscaras de Segmentação Pixel a Pixel):** Conjunto completo das imagens com fumaça acompanhado de **máscaras binárias `.PNG`** geradas por *prompting* do **SAM** + um conjunto padrão-ouro (*gold-standard test set*) de **$40$ imagens manualmente segmentadas pixel a pixel** por humanos para validação rigorosa de modelos!
* **Tipo de Anotação / Ground Truth (Máscaras pixel a pixel, Bounding Boxes, Rótulos):**
  1. *Bounding boxes* normalizados no formato **YOLO** (`class_id X_center Y_center Width Height` em $[0,1]$) desenhados manualmente na plataforma `makesense.ai` e inspecionados imagem por imagem;
  2. Rótulos booleanos de nível de vídeo para os $292$ clipes do Subset B;
  3. **Máscaras de segmentação semântica binárias (`.PNG` preto e branco)**: co-anotação humano + Foundation Model (caixa delimitadora humana usada como *box prompt* no **SAM** da Meta AI) + $40$ máscaras manuais puras de teste.
* **Metadados Auxiliares Disponíveis (vento, temperatura, umidade, telemetria GPS/IMU):**
  * Coordenadas geográficas exatas (latitude/longitude WGS84 com 8 casas decimais) e datas de cada uma das 4 campanhas florestais (predominância de *Norway spruce* — abeto, *Scots pine* — pinheiro-silvestre e bétulas), além de Jupyter Notebook oficial para manipulação e conversão geométrica de coordenadas. Não inclui séries temporais anemométricas quadro a quadro embutidas nos arquivos.

## 3. Pipeline de Visão Computacional e Extração

* **Pré-processamento e Alinhamento (Registro RGB-IR, Estabilização/Homografia):**
  * Remoção prévia de segmentos estacionários em solo ou com informações sensíveis via corte sem perdas (`LosslessCut`). Para utilizar os clipes de $30\text{ s}$ do **Subset B** no treinamento da PINN, devemos filtrar prioritariamente os clipes gravados com **pitch próximo a $-90^\circ$ (visada nadir vertical)** e baixa altitude ($10\text{–}100\text{ m}$), aplicando homografia entre quadros consecutivos sobre as copas/troncos não atingidos pelo fogo.
* **Modelo / Método de Segmentação (U-Net, Threshold Térmico, Vision Transformer):**
  * **Descoberta metodológica importantíssima de engenharia de anotação e segmentação (pp. 4, 6–7 e WACV 2025 — Ref. 16):**
    1. *Estratégia de Bounding Box para objetos difusos (fumaça/fogo):* Caixas pequenas tentando isolar sub-fragmentos densos de fumaça tiveram desempenho desastroso no **YOLOv5s** (**precisão de apenas $0.24$!**), enquanto caixas globais englobando a pluma inteira em seu contexto ambiental elevaram a **precisão para $0.94$**!
    2. *Pipeline Teacher-Student com Foundation Model (SAM $\to$ Segmentador Leve em Tempo Real):* Usar caixas humanas (ou de um detector YOLO) como *prompt* espacial para o **Segment Anything Model (SAM)** gera máscaras pixel a pixel de altíssima qualidade com fração mínima do esforço manual, permitindo destilar esse conhecimento para redes leves de segmentação em tempo real (Pesonen et al., WACV 2025).
* **Como extrair o campo escalar $u(x,y,t) \in [0,1]$ a partir dos quadros:**
  1. **Extração da Frente de Chama nos Clipes 4K Nadir do Subset B (usando a própria técnica SAM do artigo!):** Como os autores destacam explicitamente (p. 2 e p. 9) que os $292$ vídeos contêm ricas sequências de **chamas visíveis** ainda não anotadas quadro a quadro, podemos aplicar **YOLO/U-Net (treinada no FLAME) + SAM (ou SAM 2 para rastreamento temporal de vídeo!)** nos clipes nadir de $30\text{ s}$ para extrair máscaras contínuas e suaves de chama/área carbonizada $u_{\text{chama}}(x,y,t) \in [0,1]$!
  2. **Extração da Pluma de Fumaça ($u_{\text{fumaça}}(x,y,t)$ no Subset C):** As máscaras do Subset C e a opacidade/luminância interna da pluma permitem modelar também um campo escalar de transporte advectivo-difusivo da fumaça ($\partial_t c + \mathbf{v}\cdot\nabla c = D_{\text{turb}}\nabla^2 c + S_{\text{fonte}}$), que **revela diretamente a direção e intensidade do vetor vento $\mathbf{v}$** acima do dossel para alimentar como prior a equação da frente de chama!

## 4. Resultados e Métricas

* **Métricas de Segmentação / Detecção (IoU, Dice, F1-Score, Precisão/Recall):**
  * No estudo de validação técnica com YOLOv5s *fine-tuned* em $1\,630$ imagens (Raita-Hakola et al., 2023, citado na p. 7), a mudança de caixas fragmentadas para caixas englobantes elevou a **Precisão de $0.24$ para $0.94$**!
  * No estudo complementar em WACV 2025 (Pesonen et al., Ref. 16), as máscaras geradas por **SAM** no Subset C permitiram treinar modelos estudantis leves de segmentação em tempo real para UAVs avaliados com **IoU/mIoU e F1** contra o conjunto de teste manual de $40$ imagens, demonstrando generalização robusta entre diferentes florestas finlandesas (separando localidades distintas para treino e teste!).
* **Desempenho em Condições Adversas (oclusão por fumaça, iluminação):**
  * O dataset foi deliberadamente coletado em cenários nórdicos desafiadores com **superfícies espelhadas de lagos, céu encoberto por nuvens baixas e neblina florestal** (muito semelhantes visualmente à fumaça!), incluindo $256$ imagens negativas difíceis para treinar e testar a rejeição a falsos positivos.

## 5. Limitações e Desafios de Uso

* **Problemas de Movimento de Câmera / Variação de Ângulo:**
  * Grande diversidade de ângulos de câmera ($0^\circ$ horizontal até $-90^\circ$ nadir) e altitudes ($10\text{–}200\text{ m}$). Imagens com ângulo raso ($0^\circ\text{ a }-30^\circ$) sofrem forte distorção projetiva de perspectiva e oclusão pelas copas das coníferas (abetos e pinheiros altos), não devendo ser projetadas diretamente no plano $(x,y)$ da EDP $2\text{D}$ — apenas os vídeos com inclinação próxima de $-90^\circ$ (ou retificados por transformação projetiva homográfica) servem diretamente para o domínio planar $(x,y)$ da PINN.
* **Restrições de Licença, Tamanho ou Qualidade das Máscaras:**
  * **Licença exemplar CC-BY 4.0** (totalmente aberta para uso, adaptação e publicação acadêmica).
  * As anotações prontas nos Subsets A e C cobrem **apenas a classe `smoke` (fumaça)**, e não `flame` (chama), além de não possuir canal infravermelho térmico (apenas RGB 4K). Portanto, onde a fumaça boreal é muito espessa, a posição exata da linha de fogo sob as árvores fica oculta na banda visível.

## 6. Citações Diretas Úteis

> "The Boreal Forest Fire dataset is composed of 4954 images and 292 video clips collected from four locations in Finland during the boreal summer months. It includes human-annotated bounding boxes and semi-automatically generated segmentation masks using the Segment Anything Model (SAM) for smoke detection." (p. 2, *Background & Summary*)

> "For those who seek to use flames as fire indicators, we recommend looking into our published videos. While not annotated frame-wise, much of the footage contains material that could be extracted, annotated, and used for flame detection and monitoring in wildfire and forest fire scenes." (p. 2, *Background & Summary*)

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[x] Etapa 3` | `[x] Etapa 5`
* **Como integrar no pipeline $(x, y, t, u)$:**
  * Citado diretamente no nosso `pre_projeto.md` (Seções 2 e 4)! Contribui de três formas estratégicas para a **Etapa 3**:
    1. **Metodologia semi-automática com SAM / SAM 2 para anotar frentes de fogo:** Em vez de anotarmos manualmente milhares de quadros de vídeo na IC, podemos replicar exatamente o fluxo validado por Pesonen et al. (2025): gerar *prompts* (caixas/pontos via limiar de cor/IR ou YOLO) e deixar o **SAM / SAM 2** segmentar com precisão cirúrgica as máscaras temporais de fogo e fumaça!
    2. **Clipes de $30\text{ s}$ em 4K do Subset B com chamas visíveis:** Excelente fonte complementar de sequências temporais curtas ($30\text{ s}$ — janela ideal para uma PINN sem exigir decomposição temporal longa!) em ambiente florestal denso real.
    3. **Estimativa visual do vetor vento $\mathbf{v}$ via pluma de fumaça (Subset C):** Mesmo nos vídeos onde apenas a fumaça inicial é anotada, o deslocamento do eixo principal das máscaras de fumaça em clipes nadir fornece uma estimativa física independente da direção do vento $\hat{\mathbf{v}}$!
* **Tratamento necessário antes de alimentar a PINN:**
  * Triar dentro dos $292$ vídeos de $30\text{ s}$ do Subset B aqueles com geometria nadir ($\text{pitch} \approx -90^\circ$) e frente de chama visível; redimensionar de $4096\times 2160$ para resolução manejável ($512\times 512$ ou $256\times 256$), estabilizar por homografia e aplicar segmentação assistida por SAM/U-Net para gerar $(x, y, t, u)$.
  * **Boas práticas de particionamento para Etapa 5:** Seguir a divisão por **localidade geográfica** adotada no artigo (ex.: treinar extrator visual em Karkkila/Ruokolahti e testar em Evo/Heinola), eliminando qualquer contaminação entre treino e teste!
* **Próximos passos:**
  * [ ] Incorporar a Tabela 1 comparativa de datasets de Pesonen et al. (2025, p. 8 — comparando FLAME, HPWREN FIgLib, Corsican, FIRESENSE, DeepFire, Furg-Fire e Boreal Forest Fire) na seção de Revisão de Bases de Dados do relatório parcial da IC!
  * [ ] Testar o pipeline de co-anotação com **SAM** para extrair máscaras suaves em clipes selecionados de $30\text{ s}$ do Subset B.
