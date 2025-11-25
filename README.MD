## 🚀 ResNet e Skip Connections

Este repositório contém o projeto de seminário da disciplina de Redes Neurais (NES), focado na **Arquitetura ResNet (Residual Network)** e na importância das **Skip Connections**. O objetivo é demonstrar, através de um exemplo prático, como as conexões residuais superam os desafios de treinamento em Redes Neurais Convolucionais (CNNs) profundas.

---

### 💡 Conceito Central: O Problema da Profundidade

Ao treinar redes neurais com mais de 15-20 camadas, a precisão de treinamento inesperadamente começa a piorar. Este fenômeno é chamado de **Degradação**, e não é causado apenas por *overfitting*, mas pela dificuldade da rede em otimizar as camadas iniciais.

#### A Solução: Bloco Residual (Skip Connection)

A ResNet aborda o problema introduzindo as **Conexões Residuais** (*Skip Connections*). 

* **Mapeamento Residual:** Em vez de a camada aprender a função completa $H(x)$, ela aprende apenas o **Resíduo** $\mathcal{F}(x)$, que é o que falta para transformar a entrada $x$ na saída desejada.
* **Fórmula:** A saída do bloco é dada por: $$H(x) = \mathcal{F}(x) + x$$
* **Benefício:** Isso simplifica o processo de otimização. Se o bloco for apenas uma identidade, o modelo só precisa aprender $\mathcal{F}(x) = 0$, o que é muito mais fácil e evita o *vanishing gradient*.

---

### 💻 Exemplo Computacional: CNN vs MiniResNet

Um experimento foi realizado no `ExPratico_isabel_RN_AV2.ipynb` para comparar o desempenho de uma **CNN Sequencial** tradicional e uma **MiniResNet** (com profundidade similar) na tarefa de classificação de imagens.

| Característica | Detalhes |
| :--- | :--- |
| **Dataset** | **CIFAR-10** (10 classes) |
| **Dados** | Imagens coloridas de $32 \times 32 \times 3$ (normalizadas para [0,1]) |
| **Treinamento** | 30 Épocas, utilizando *EarlyStopping* e *ReduceLROnPlateau* |
| **Métricas** | Acurácia e Loss de Validação |

#### 📊 Resultados Obtidos

Os resultados após 30 épocas demonstram a superioridade da arquitetura residual:

| Modelo | Melhor Acurácia de Validação | Melhor Loss de Validação |
| :--- | :--- | :--- |
| **CNN Sequencial** | **0.7475** | **0.7304** |
| **MiniResNet** | **0.7882** | **0.6414** |

**Conclusão Principal:**

> As **conexões residuais** permitiram que a MiniResNet convergisse de forma mais eficiente e estável, resultando em maior acurácia (aproximadamente **4% superior**) e uma perda significativamente menor em comparação com a CNN sequencial.

---

### ⚙️ Estrutura do Repositório

| Arquivo | Descrição |
| :--- | :--- |
| `ExPratico_isabel_RN_AV2.ipynb` | **Código-fonte** com a implementação em Keras das duas arquiteturas, treinamento e gráficos. |
| `relatorio_ResNet_Av2.pdf` | **Relatório** breve explicando o exemplo computacional e análise dos resultados. |
| `slides_ResNet_Av2.pdf` | **Slides** de apresentação (teoria e resultados). |


**Tecnologias:** Python, TensorFlow/Keras, NumPy e Matplotlib.

### ▶️ Como Executar



 **Instale as bibliotecas:**

     pip install tensorflow matplotlib numpy
     pip install requirements.txt


  **Execute o Notebook:**
    Abra o arquivo `ExPratico_isabel_RN_AV2.ipynb` (em JupyterLab, VS Code, ou similar) e execute todas as células para carregar os dados, treinar os modelos e visualizar a comparação de desempenho.

---

### 🎓 Autoria

* **Autora:** Isabel Santos Costa
* **Disciplina:** Redes Neurais (NES)
* **Data:** Novembro de 2025