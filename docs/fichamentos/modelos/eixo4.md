# \[Autor(es), Ano\] — Título do Artigo

* **Título Original:**
* **Referência (ABNT):**
* **Eixo Temático:** Eixo 4 — Visão Computacional, Segmentação e Bases de Dados
* **Links Diretos:** [PDF]() | [DOI]() | [Dataset / GitHub]()
* **Arquivo Local:**
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[ ] Fichado`
* **Data:**

## 1. Síntese Executiva

* **Objetivo do trabalho / dataset:**
* **Tipo de Dado:** `[ ] Vídeo Contínuo` | `[ ] Sequência Temporal de Imagens` | `[ ] Imagens Estáticas`
* **Plataforma de Captura:** `[ ] Drone (UAV)` | `[ ] Torre Fixa` | `[ ] Satélite` | `[ ] Solo`

## 2. Especificações Técnicas da Base de Dados

* **Modalidades / Bandas Espectrais (RGB, Infravermelho/Térmico, Multiespectral):**
* **Resolução Espacial e Taxa de Quadros (FPS / Intervalo Temporal):**
* **Volume de Dados (total de quadros, vídeos, eventos de incêndio):**
* **Tipo de Anotação / Ground Truth (Máscaras pixel a pixel, Bounding Boxes, Rótulos):**
* **Metadados Auxiliares Disponíveis (vento, temperatura, umidade, telemetria GPS/IMU):**

## 3. Pipeline de Visão Computacional e Extração

* **Pré-processamento e Alinhamento (Registro RGB-IR, Estabilização/Homografia):**
* **Modelo / Método de Segmentação (U-Net, Threshold Térmico, Vision Transformer):**
* **Como extrair o campo escalar $u(x,y,t) \in [0,1]$ a partir dos quadros:**

## 4. Resultados e Métricas

* **Métricas de Segmentação / Detecção (IoU, Dice, F1-Score, Precisão/Recall):**
* **Desempenho em Condições Adversas (oclusão por fumaça, iluminação):**

## 5. Limitações e Desafios de Uso

* **Problemas de Movimento de Câmera / Variação de Ângulo:**
* **Restrições de Licença, Tamanho ou Qualidade das Máscaras:**

## 6. Citações Diretas Úteis

> "" (p. )

> "" (p. )

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[ ] Etapa 3` | `[ ] Etapa 5`
* **Como integrar no pipeline $(x, y, t, u)$:**
* **Tratamento necessário antes de alimentar a PINN:**
* **Próximos passos:**
  * [ ]