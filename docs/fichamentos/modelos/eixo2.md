# \[Autor(es), Ano\] — Título do Artigo

* **Título Original:**
* **Referência (ABNT):**
* **Eixo Temático:** Eixo 2 — Physics-Informed Neural Networks (PINNs)
* **Links Diretos:** [PDF]() | [DOI]() | [Código]()
* **Arquivo Local:**
* **Status:** `[ ] Não lido` | `[ ] Em leitura` | `[ ] Fichado`
* **Data:**

## 1. Síntese Executiva

* **Problema abordado:**
* **Tipo de Problema:** `[ ] Direto (Forward)` | `[ ] Inverso (Descoberta de Parâmetros)` | `[ ] Híbrido`
* **Contribuição-chave:**

## 2. Formulação da Física Incorporada

* **EDP / Sistema Resolvido:**

$$

$$

* **Definição do Resíduo Diferencial ($f$):**
* **Parâmetros Físicos Aprendidos vs. Fixos:**
* **Condições Iniciais e de Contorno Impostas:**

## 3. Arquitetura e Função de Perda

* **Topologia da Rede (MLP, CNN, Fourier Features, camadas, neurônios):**
* **Funções de Ativação e Inicialização de Pesos:**
* **Função de Perda Composta ($\mathcal{L}$):**

$$

$$

* **Estratégia de Balanceamento de Pesos ($\lambda_{dados}, \lambda_{pde}, \lambda_{ic}, \lambda_{bc}$):**

## 4. Estratégia de Treinamento e Amostragem

* **Amostragem de Pontos de Colocação (LHS, Sobol, Aleatório, Adaptativo):**
* **Otimizadores e Agendamento de Taxa de Aprendizado (Adam, L-BFGS):**
* **Framework Computacional (PyTorch, JAX, DeepXDE, TensorFlow):**

## 5. Resultados e Limitações

* **Precisão na Reconstrução e Recuperação de Parâmetros:**
* **Baselines Comparados:**
* **Métricas Utilizadas:**
* **Patologias de Treinamento e Limitações (gradientes rígidos, frentes íngremes, custo):**

## 6. Citações Diretas Úteis

> "" (p. )

> "" (p. )

## 7. Conexão com o Projeto de IC

* **Etapas Impactadas:** `[ ] Etapa 2` | `[ ] Etapa 4` | `[ ] Etapa 5`
* **O que aproveitar na implementação:**
* **Adaptações necessárias:**
* **Próximos passos:**
  * [ ]