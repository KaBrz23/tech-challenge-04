# 📘 Tech Challenge 04  
## Previsão do Valor de Fechamento de Ações com LSTM

## 📌 Descrição do Projeto

Este projeto foi desenvolvido como parte do **Tech Challenge – Fase 04**, com o objetivo de **prever o valor de fechamento de ações utilizando redes neurais recorrentes (LSTM)**.

A ação escolhida foi da empresa **NVIDIA Corporation (NVDA)**, utilizando dados históricos do mercado financeiro obtidos através da biblioteca **yfinance**.  
Além do treinamento do modelo, foi desenvolvida uma **API REST com FastAPI**, permitindo a realização de previsões em tempo real.

## 🏢 Empresa Analisada

- **Empresa:** NVIDIA Corporation  
- **Ticker:** NVDA  
- **Mercado:** NASDAQ  

## 📊 Fonte de Dados

- **Biblioteca:** yfinance  
- **Origem:** Yahoo Finance  
- **Período analisado:**  
  - 01/01/2020 até 31/12/2024  
- **Variáveis utilizadas:**  
  - Open  
  - High  
  - Low  
  - Close  
  - Volume

## 🧪 Etapas do Projeto

### 1️⃣ Coleta de Dados
Os dados históricos foram coletados utilizando a biblioteca `yfinance`.

### 2️⃣ Análise Exploratória de Dados (EDA)
Foram realizadas:
- Análise estatística descritiva
- Identificação de valores ausentes
- Visualização de séries temporais
- Análise de outliers

### 3️⃣ Pré-processamento
- Divisão dos dados em **treino (80%)** e **teste (20%)**
- Normalização com `MinMaxScaler`
- Prevenção de *data leakage*
- Geração de janelas temporais de **60 dias**

### 4️⃣ Modelagem com LSTM
A arquitetura do modelo inclui:
- Camadas LSTM empilhadas
- Dropout para regularização
- Batch Normalization
- Regularização L2
- Otimizador Adam

Formato de entrada:
(samples, timesteps, features)

### 5️⃣ Treinamento
- Função de perda: **MSE**
- Early Stopping
- Salvamento do modelo (`.h5`)
- Salvamento do scaler (`.pkl`)

### 6️⃣ Avaliação do Modelo
Métricas utilizadas:
- MAE
- RMSE
- MAPE
- R² Score

Comparação visual entre valores reais e previstos.

## 🤖 API de Previsão (FastAPI)

A API permite realizar previsões com base nos dados mais recentes da ação NVDA.

### 🔹 Tecnologias utilizadas
- FastAPI
- Uvicorn
- TensorFlow / Keras
- yfinance
- MLflow

## 🚀 Como Executar a API Localmente

### 1️⃣ Criar e ativar ambiente virtual
```bash
python -m venv venv
.\venv\Scripts\activate

Perfeito 👍
Segue **TUDO a partir de “🚀 Como Executar a API Localmente”**, **100% em Markdown**, pronto para colar no README.

---

````md
## 🚀 Como Executar a API Localmente

### 1️⃣ Criar e ativar o ambiente virtual

```bash
python -m venv venv
.\venv\Scripts\activate
````

---

### 2️⃣ Instalar as dependências

```bash
pip install -r requirements.txt
```

---

### 3️⃣ Iniciar o servidor do MLflow

```bash
mlflow ui
```

A interface do MLflow estará disponível em:

```
http://127.0.0.1:5000
```


### 4️⃣ Executar a API com Uvicorn

```bash
uvicorn app:app --reload --port 3000
```

A API estará disponível em:

```
http://127.0.0.1:3000
```


## 🌐 Endpoints da API

### 🔹 Rota principal

```http
GET /
```

Resposta:

```json
"API para prever valor de fechamento da NVDA"
```


### 🔹 Previsão

```http
GET /predict
```

Resposta exemplo:

```json
{
  "Modelo": "modelo_completo.h5",
  "Ultimo_Preço": 125.34,
  "Previsao": [128.56]
}
```

## 📦 Estrutura do Projeto

```text
tech-challenge-04/
│
├── app.py                  # API FastAPI
├── model.ipynb             # Treinamento e análise do modelo
├── requirements.txt        # Dependências do projeto
├── .gitignore
└── README.md
```

## ⚠️ Observações Importantes

* Os arquivos `.h5` e `.pkl` não são versionados no Git
* O scaler utilizado na API é o mesmo do treinamento
* A API busca automaticamente os dados mais recentes da ação NVDA
* O modelo é carregado no momento da requisição

## 👨‍💻 Autores

**Gabriel Fernandes**

**Jean Franco do Nascimento**

**Kauê Fernandes Braz**

**Kaue Matheus Santana**

**Thomas Nícolas de Melo Mendonça**
