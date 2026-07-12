# 📈 Stock Market Analysis & Next-Day Closing Price Prediction

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![License](https://img.shields.io/badge/License-MIT-green)

An end-to-end Data Science project that analyzes historical stock market data and develops a machine learning model to estimate the **next trading day's closing price**.

> **Disclaimer:** This project is created for educational and research purposes only. The generated predictions should not be considered financial or investment advice.

---

# 📑 Table of Contents

- Project Overview
- Business Problem
- Dataset
- Technology Stack
- Project Workflow
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning Modeling
- Hyperparameter Tuning
- Time Series Cross Validation
- Model Evaluation
- Next-Day Closing Price Prediction
- Business Insight
- Project Structure
- Future Improvements
- Author

---

# 📌 Project Overview

Stock market forecasting is one of the most challenging problems in financial analytics because stock prices are influenced by many factors such as company performance, macroeconomic conditions, and investor sentiment.

This project demonstrates a complete end-to-end Data Science workflow using historical stock market data from **Bank Central Asia (BBCA.JK)**.

The project covers:

- Data Collection
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning Modeling
- Hyperparameter Tuning
- Time Series Cross Validation
- Model Evaluation
- Business Insight

---

# 🎯 Business Problem

The objective of this project is to estimate the next trading day's closing stock price based on historical market information.

The project answers several questions:

- How has BBCA's stock price changed over time?
- Which historical variables contribute the most to future price estimation?
- Which machine learning algorithm provides the best predictive performance?
- Can engineered financial indicators improve prediction accuracy?

---

# 📊 Dataset

**Source**

Yahoo Finance

**Stock**

BBCA.JK (Bank Central Asia)

**Period**

2015 – 2026

Dataset Features:

- Date
- Open
- High
- Low
- Close
- Volume

---

# 🛠 Technology Stack

| Category | Technology |
|----------|------------|
| Programming Language | Python |
| Development Environment | Google Colab |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Financial Data | yfinance |
| Model Persistence | Joblib |
| Version Control | Git & GitHub |

---

# ⚙️ Project Workflow

```text
Business Understanding
        │
        ▼
Data Collection
        │
        ▼
Data Understanding
        │
        ▼
Data Cleaning
        │
        ▼
Exploratory Data Analysis
        │
        ▼
Feature Engineering
        │
        ▼
Data Preparation
        │
        ▼
Machine Learning Modeling
        │
        ▼
Hyperparameter Tuning
        │
        ▼
Time Series Cross Validation
        │
        ▼
Model Evaluation
        │
        ▼
Next-Day Closing Price Prediction
        │
        ▼
Business Insight
```

---

# 📈 Exploratory Data Analysis (EDA)

The exploratory analysis includes:

- Closing Price Trend Analysis
- Trading Volume Analysis
- High vs Low Price Analysis
- Open vs Close Price Analysis
- Daily Return Analysis
- Daily Return Distribution
- Moving Average Analysis
- Volatility Analysis
- Correlation Analysis

---

# ⚙️ Feature Engineering

The following financial indicators were created:

- Daily Return
- Moving Average (MA5, MA20, MA50)
- Volatility
- Lag Features
- Target Variable (Next-Day Closing Price)

These engineered features improve the predictive capability of the machine learning models.

---

# 🤖 Machine Learning Models

The following regression algorithms were implemented:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

The best-performing model was selected using multiple evaluation metrics.

---

# 🎯 Hyperparameter Tuning

Random Forest was optimized using **RandomizedSearchCV** to identify the most suitable parameter combination.

---

# ⏳ Time Series Cross Validation

Unlike ordinary datasets, stock prices are sequential.

This project uses **TimeSeriesSplit** to preserve chronological order and reduce the risk of data leakage during model validation.

---

# 📊 Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
- Time Series Cross Validation

---

# 🔮 Next-Day Closing Price Prediction

The trained model estimates the next trading day's closing price based on the most recent historical observations.

The prediction demonstrates how machine learning techniques can be applied to financial time series analysis.

---

# 💼 Business Insight

Key findings from this project include:

- Historical closing prices have the strongest influence on future predictions.
- Moving Average indicators effectively capture market trends.
- Lag features improve predictive performance.
- Trading volume reflects investor activity.
- Volatility provides additional information during periods of market uncertainty.

The developed model should be considered a supporting analytical tool rather than a standalone investment decision system.

---

# 📂 Project Structure

```text
stock-market-analysis
│
├── notebook
│   └── Stock_Market_Analysis.ipynb
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

# 🚀 Future Improvements

Possible future enhancements include:

- XGBoost Regressor
- LightGBM
- LSTM Deep Learning
- SHAP Explainability
- Streamlit Dashboard
- Docker Deployment
- Real-Time Stock Prediction
- Multi-Stock Analysis

---

# 👨‍💻 Author

**Ahmad Tibyan Hakim**

GitHub: **https://github.com/AhmadTibyanHakim77**

---

⭐ If you found this project useful, consider giving it a star.