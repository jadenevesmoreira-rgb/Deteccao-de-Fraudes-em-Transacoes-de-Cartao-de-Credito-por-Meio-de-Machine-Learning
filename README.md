# Detecção de Fraudes em Transações de Cartão de Crédito por Meio de Machine Learning

## Sobre o projeto

Este projeto desenvolve modelos de **Machine Learning Supervisionado** para identificar transações fraudulentas em cartões de crédito, utilizando técnicas de classificação e otimização de modelos.

A fraude financeira representa um dos principais desafios enfrentados por instituições bancárias e empresas de meios de pagamento. Nesse contexto, o projeto busca construir modelos capazes de distinguir transações legítimas de fraudulentas, minimizando falsos negativos e contribuindo para sistemas de prevenção mais eficientes.

Além da construção dos modelos, foram avaliadas diferentes estratégias para lidar com o forte desbalanceamento presente na base de dados.

---

## Objetivos

* Detectar transações fraudulentas utilizando algoritmos de Machine Learning.
* Comparar diferentes modelos de classificação.
* Avaliar o impacto do desbalanceamento das classes.
* Otimizar hiperparâmetros para melhoria do desempenho.
* Comparar métricas de avaliação voltadas para problemas de fraude.

---

## Base de dados

Foi utilizada uma base pública contendo transações realizadas por cartões de crédito.

### Características da base

* Transações financeiras reais anonimizadas
* Classes altamente desbalanceadas
* Variáveis numéricas pré-processadas por PCA
* Variável alvo indicando fraude ou transação legítima

---

## Fluxo do projeto

1. Importação dos dados
2. Análise exploratória
3. Verificação do desbalanceamento
4. Separação entre treino e teste
5. Construção dos modelos
6. Ajuste de hiperparâmetros
7. Comparação de desempenho
8. Avaliação dos resultados

---

## Modelos implementados

✔ Regressão Logística

✔ Árvore de Decisão

✔ Random Forest

✔ Naive Bayes

✔ Support Vector Machine (SVM)

✔ XGBoost

---

## Técnicas utilizadas

* Machine Learning Supervisionado
* Classificação Binária
* Grid Search
* Random Search
* Ajuste de Threshold
* Cross Validation
* Avaliação por Matriz de Confusão
* Curva ROC
* Precision
* Recall
* F1-Score
* AUC-ROC

---

## Tecnologias

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Matplotlib
* Seaborn
* Google Colab

---

## Estrutura do projeto

```text
├── Projeto_Final.ipynb
├── dados/
├── imagens/
├── README.md
```

---

## Principais resultados

Foram treinados e comparados diferentes algoritmos de classificação para identificar o modelo com melhor desempenho na detecção de fraudes.

A análise demonstrou a importância da escolha adequada das métricas de avaliação em problemas altamente desbalanceados, evidenciando que métricas como Recall, Precision e F1-Score são mais informativas do que a acurácia isoladamente.

O projeto também explorou técnicas de otimização de hiperparâmetros e ajuste do limiar de decisão (threshold), buscando reduzir falsos negativos — aspecto crítico em sistemas de detecção de fraude.

---

## Principais habilidades demonstradas

* Limpeza e preparação de dados
* Análise Exploratória de Dados (EDA)
* Feature Engineering
* Modelagem supervisionada
* Comparação de modelos
* Otimização de hiperparâmetros
* Avaliação de desempenho
* Interpretação de métricas
* Comunicação de resultados

---

## Possíveis aplicações

* Bancos
* Fintechs
* Seguradoras
* E-commerce
* Sistemas de pagamento
* Monitoramento de transações financeiras
* Gestão de risco

---

## Autor

**Jade Neves**

Cientista de Dados | Mestre em Ciência Política

**Áreas de interesse**

* Machine Learning
* Inteligência Artificial
* Ciência de Dados
* Políticas Públicas
* Análise Preditiva
