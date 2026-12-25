# Artificial Intelligence Scripts

> Notebooks de inteligência artificial: um estudo com CRISP-DM, IA responsável e classificação de vinhos.

## CRISP-DM: movimento de bando

- Prevê se há movimento de bando em *boids*, a partir do dataset Swarm Behaviour.
- Percorre a metodologia da compreensão do negócio à avaliação dos modelos.
- Reduz o grande número de atributos com VarianceThreshold, SelectKBest e RFECV.
- Compara árvore de decisão, SVM, KNN, MLP, Random Forest, LVQ e comitês, com testes de Kruskal-Wallis e Tukey.

<p align="center">
  <img alt="Comparação entre os classificadores no estudo de movimento de bando" src="./comparison.png" width="80%">
</p>

## IA responsável

- **Explicabilidade:** Global Surrogate, Feature Importance, PDP, ICE e Local Surrogate, com dados de doenças cardíacas.
- **Recomendação justa:** implementa, de forma simplificada, uma dissertação sobre recomendação calibrada, comparando algoritmos no MovieLens com um protocolo de decisão para escolher o mais bem calibrado.

<p align="center">
  <img alt="Gráfico de dependência parcial entre idade e colesterol" src="./pdp_knn.png" width="70%">
</p>

## Classificação de vinhos

- Prevê se um vinho é branco ou tinto a partir das suas características.
- Compara árvore de decisão, Bayes ingênuo, regressão logística e K-vizinhos.
- Inclui tratamento dos dados, busca de hiperparâmetros, PCA, validação cruzada e matriz de confusão.

<p align="center">
  <img alt="Árvore de decisão da classificação de vinhos" src="./wine-tree.svg" width="100%">
</p>

## Como foi feito

Python em Jupyter Notebooks, com scikit-learn, pandas, Matplotlib, LIME e Surprise.

## Contexto

Os estudos de CRISP-DM e de vinhos são projetos de Aprendizagem de Máquina feitos em equipe; o de CRISP-DM, na disciplina IF699. O repositório é de 2024.

[Ver o código no GitHub](https://github.com/JDaniloC/Artificial-Intelligence-Scripts)
