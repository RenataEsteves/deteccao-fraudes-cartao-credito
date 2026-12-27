# Detecção de Fraudes em Cartões de Crédito

## Sobre o projeto

Este projeto tem como objetivo desenvolver modelos de Machine Learning capazes de identificar transações fraudulentas em cartões de crédito.

Foi utilizado um conjunto de dados público contendo transações reais anonimizadas, com forte desbalanceamento entre operações legítimas e fraudulentas.

O projeto foi desenvolvido em Python, utilizando o Google Colab.

## Objetivos

- Explorar e compreender os dados.
- Investigar o desbalanceamento entre as classes.
- Desenvolver modelos de classificação.
- Otimizar hiperparâmetros.
- Ajustar thresholds para melhorar a identificação de fraudes.
- Comparar o desempenho dos modelos.
- Interpretar os resultados utilizando SHAP.

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Google Colab

## Modelos desenvolvidos

Foram utilizados três algoritmos:

1. Regressão Logística
2. Random Forest
3. XGBoost

Os modelos foram avaliados utilizando Precision, Recall, F1-score, ROC-AUC e PR-AUC.

## Resultados

Resultados obtidos no conjunto de teste:

| Modelo | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|
| Regressão Logística | 0.16 | 0.89 | 0.27 | 0.9728 | 0.7023 |
| Random Forest | 0.23 | 0.90 | 0.37 | 0.9478 | 0.8604 |
| XGBoost | 0.15 | 0.91 | 0.26 | 0.9840 | 0.8754 |

O XGBoost apresentou o melhor resultado em ROC-AUC e PR-AUC, enquanto o Random Forest apresentou o melhor F1-score no threshold selecionado.

## Interpretabilidade

Foi utilizada a biblioteca SHAP para investigar a contribuição das variáveis nas previsões do modelo Random Forest.

Entre as variáveis com maior importância SHAP estavam V12, V14, V4, V10 e V3.

## Conclusão

Os resultados demonstram a importância da escolha de métricas adequadas para problemas de classificação desbalanceada.

O projeto também evidencia como o ajuste de threshold pode alterar o equilíbrio entre a identificação de fraudes e a geração de falsos positivos.

## Dataset

[Credit Card Fraud Detection Dataset](https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv)

## Autora

Projeto desenvolvido como estudo prático de Machine Learning e análise de dados.
