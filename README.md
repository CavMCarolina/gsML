# 💼 Classificação de Renda — Adult Dataset

## 👥 Integrantes:
- Carolina Cavalli Machado, 552925;
- Edson Leonardo Pacheco Navia, 553737;
- Lucas Masaki Nagahama, 553084.

## 🎯 Objetivo:
O objetivo deste projeto é desenvolver modelos de Machine Learning capazes de prever se uma pessoa possui renda maior que 50K ou menor/igual a 50K, com base em variáveis demográficas e profissionais.

Mais do que a previsão em si, buscamos evidenciar os fatores que refletem desigualdade e injustiça no ambiente de trabalho, como gênero e raça, mostrando como essas variáveis influenciam fortemente a classificação de renda.

Este projeto faz parte de uma iniciativa maior: uma plataforma digital de aprendizado personalizado para apoiar profissionais a ingressarem em ambientes de trabalho mais igualitários e justos.

## 🧩 Estratégia:
- **Carregamento do dataset**: Utilizar o [Adult Dataset (Census Income)](https://archive.ics.uci.edu/dataset/2/adult).
- **Pré-processamento**:
  - Normalização das variáveis numéricas com `StandardScaler`.
  - Codificação das variáveis categóricas com `OneHotEncoder`.
  - Combinação via `ColumnTransformer`.
- **Modelos escolhidos**:
  - Regressão Logística com regularização (L1 e L2).
  - Support Vector Machine (SVM).
  - K-Nearest Neighbors (KNN).
- **Validação cruzada**: Aplicar `GridSearchCV` com validação cruzada (k-fold) para encontrar os melhores hiperparâmetros.
- **Implementação do melhor modelo**:
  - Selecionar o modelo com melhor desempenho em termos de `accuracy_score` e `roc_auc_score`.
  - Avaliar o modelo final no conjunto de teste.
  - Interpretar os coeficientes (no caso da regressão logística) para identificar os fatores mais relevantes.
  - Gerar visualizações para evidenciar desigualdades de gênero, raça e outros fatores socioeconômicos.

## 📦 Requirements
- numpy  
- pandas  
- scikit-learn  
- matplotlib  
- seaborn  

## 🚀 Como Executar
- Clone o repositório.  
- Instale as dependências:  
    ```
    pip install -r requirements.txt
    ```