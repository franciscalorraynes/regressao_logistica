# Predição de Doença Cardíaca com Regressão Logística

Este projeto foi desenvolvido como parte da disciplina:

PAM0466 – Sistemas Inteligentes  
Semestre: 2026.1  

Docente: Pedro Thiago Valério de Souza  

---

## Introdução e Contexto

As doenças cardiovasculares são a principal causa de morte no mundo, sendo responsáveis por milhões de óbitos anuais. O diagnóstico precoce é essencial para aumentar as chances de tratamento eficaz e reduzir riscos à saúde.

Nesse contexto, técnicas de aprendizado de máquina podem ser utilizadas para identificar padrões em dados clínicos e prever a presença de doença cardíaca com base em exames e informações simples coletadas em consultas médicas.

---

## Objetivo

O objetivo deste projeto é desenvolver um modelo de regressão logística capaz de prever a presença de doença cardíaca em pacientes, auxiliando no apoio à decisão médica.

---

## Dataset

Foi utilizado o dataset Heart Disease Cleveland, disponível na UCI:

https://archive.ics.uci.edu/dataset/45/heart+disease

O conjunto de dados contém 303 registros com as seguintes variáveis:

- age – idade do paciente  
- sex – sexo biológico  
- cp – tipo de dor no peito  
- trestbps – pressão arterial em repouso  
- chol – colesterol sérico  
- fbs – glicemia em jejum  
- restecg – eletrocardiograma em repouso  
- thalach – frequência cardíaca máxima  
- exang – angina induzida por exercício  
- oldpeak – depressão do segmento ST  
- slope – inclinação do segmento ST  
- ca – número de artérias obstruídas  
- thal – resultado do exame de tálio  
- target – presença de doença cardíaca (variável alvo)  

---

## Metodologia

O projeto foi desenvolvido nas seguintes etapas:

### 1. Pré-processamento
- Tratamento de valores faltantes ("?")  
- Imputação pela mediana nas variáveis ca e thal  
- Conversão de dados para formato numérico  
- Binarização da variável alvo  

### 2. Divisão dos Dados
- 80% treino  
- 20% teste  
- Utilização de stratify para manter o balanceamento  

### 3. Escalonamento
Padronização das variáveis contínuas utilizando StandardScaler:

- age  
- trestbps  
- chol  
- thalach  
- oldpeak  

### 4. Modelagem
Foi utilizado o algoritmo:

Regressão Logística (LogisticRegression)

Parâmetros:
- solver = liblinear  
- random_state = 42  
- max_iter = 1000  

### 5. Avaliação do Modelo

Foram utilizadas as seguintes métricas:

- Acurácia  
- Precisão  
- Recall  
- F1-score  
- AUC (Área sob a curva ROC)  

---

## Resultados

O modelo apresentou excelente desempenho, com destaque para:

AUC = 0.9545

Esse valor indica alta capacidade do modelo em distinguir pacientes com e sem doença cardíaca.

A curva ROC apresentou comportamento próximo ao canto superior esquerdo, indicando:

- Alta taxa de verdadeiros positivos  
- Baixa taxa de falsos positivos  

---

## Interpretação

O modelo demonstrou forte capacidade preditiva, sendo eficaz na identificação de padrões nos dados clínicos.

Isso sugere que a regressão logística é uma abordagem adequada para esse tipo de problema, especialmente em contextos médicos onde interpretabilidade e desempenho são importantes.

---

## Tecnologias Utilizadas

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## Como Executar

Clone o repositório:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
```
Instale as dependências:
```
pip install pandas numpy matplotlib scikit-learn
```
Execute o notebook:
```
jupyter notebook
```
Ou execute diretamente no Google Colab.

## Autores

- Francisca Lorrayne de Lima Santos
- Francisca Samira Aquino França

---

## Considerações Finais

O modelo de regressão logística apresentou excelente desempenho na tarefa de classificação, sendo capaz de prever com alta precisão a presença de doença cardíaca.

Os resultados demonstram que técnicas de aprendizado de máquina podem ser ferramentas valiosas no apoio à tomada de decisão médica.

---

## Referência

UCI Machine Learning Repository – Heart Disease Dataset
