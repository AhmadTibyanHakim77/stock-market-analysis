\# 📈 Stock Market Analysis \& Next-Day Closing Price Prediction



!\[Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)

!\[Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab)

!\[Scikit-learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikitlearn)

!\[Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)

!\[License](https://img.shields.io/badge/License-MIT-green)



An end-to-end Data Science project that analyzes historical stock market data and develops a machine learning model to estimate the \*\*next trading day's closing price\*\*.



> \*\*Disclaimer:\*\* This project is intended for educational and research purposes. The generated predictions should not be interpreted as financial or investment advice.



\---



\# 📑 Table of Contents



\- Project Overview

\- Business Problem

\- Dataset

\- Technology Stack

\- Project Workflow

\- Exploratory Data Analysis (EDA)

\- Feature Engineering

\- Machine Learning Modeling

\- Hyperparameter Tuning

\- Time Series Cross Validation

\- Model Evaluation

\- Next-Day Closing Price Prediction

\- Business Insight

\- Project Structure

\- Future Improvements

\- Author



\---



\# 📌 Project Overview



Financial markets generate massive amounts of historical price data every trading day. Extracting meaningful patterns from this data is an important task in financial analytics.



This project demonstrates a complete end-to-end machine learning workflow, beginning with data collection and ending with predictive modeling and business insight generation.



The project focuses on analyzing the historical performance of \*\*BBCA.JK (Bank Central Asia)\*\* and estimating the next trading day's closing price using machine learning techniques.



\---



\# 🎯 Business Problem



Investors and analysts continuously evaluate stock price movements to support financial decision-making.



This project aims to answer the following questions:



\- How has BBCA's stock price changed over time?

\- Which historical variables contribute most to future price estimation?

\- Which machine learning model performs best for this prediction task?

\- Can engineered financial features improve model performance?



\---



\# 📊 Dataset



\*\*Source\*\*



Yahoo Finance



\*\*Stock\*\*



BBCA.JK (Bank Central Asia)



\*\*Period\*\*



2015 – 2026



The dataset contains daily historical market information including:



\- Open Price

\- High Price

\- Low Price

\- Close Price

\- Volume



\---



\# 🛠 Technology Stack



| Category | Technology |

|----------|------------|

| Programming Language | Python |

| Development Environment | Google Colab |

| Data Analysis | Pandas, NumPy |

| Data Visualization | Matplotlib |

| Machine Learning | Scikit-learn |

| Financial Data | yfinance |

| Model Persistence | Joblib |

| Version Control | Git \& GitHub |



\---



\# ⚙️ Project Workflow



```text

Business Understanding

&#x20;       │

&#x20;       ▼

Data Collection

&#x20;       │

&#x20;       ▼

Data Understanding

&#x20;       │

&#x20;       ▼

Data Cleaning

&#x20;       │

&#x20;       ▼

Exploratory Data Analysis

&#x20;       │

&#x20;       ▼

Feature Engineering

&#x20;       │

&#x20;       ▼

Data Preparation

&#x20;       │

&#x20;       ▼

Machine Learning Modeling

&#x20;       │

&#x20;       ▼

Hyperparameter Tuning

&#x20;       │

&#x20;       ▼

Time Series Cross Validation

&#x20;       │

&#x20;       ▼

Model Evaluation

&#x20;       │

&#x20;       ▼

Next-Day Price Prediction

&#x20;       │

&#x20;       ▼

Business Insight

```



\---



\# 📈 Exploratory Data Analysis (EDA)



The exploratory analysis includes:



\- Closing Price Trend

\- Trading Volume Analysis

\- High vs Low Price Analysis

\- Open vs Close Price Analysis

\- Daily Return Analysis

\- Return Distribution

\- Moving Average Analysis

\- Volatility Analysis

\- Correlation Analysis



\---



\# ⚙️ Feature Engineering



The following financial indicators were created:



\- Daily Return

\- Moving Average (MA5, MA20, MA50)

\- Volatility

\- Lag Features

\- Target Variable (Next-Day Closing Price)



These engineered features provide additional information that improves predictive performance.



\---



\# 🤖 Machine Learning Models



Three regression algorithms were evaluated:



\- Linear Regression

\- Random Forest Regressor

\- Gradient Boosting Regressor



The best-performing model was selected based on evaluation metrics.



\---



\# 🎯 Hyperparameter Tuning



Random Forest was optimized using:



\- RandomizedSearchCV



This process identifies the optimal combination of parameters to improve predictive accuracy.



\---



\# ⏳ Time Series Cross Validation



Unlike traditional datasets, stock prices are sequential.



TimeSeriesSplit was implemented to preserve chronological order and avoid data leakage during model validation.



\---



\# 📊 Model Evaluation



Model performance was evaluated using:



\- Mean Absolute Error (MAE)

\- Root Mean Squared Error (RMSE)

\- R² Score

\- Time Series Cross Validation



\---



\# 🔮 Next-Day Closing Price Prediction



The trained model estimates the next trading day's closing price using the most recent historical observations.



This prediction demonstrates how machine learning can be applied to financial time series analysis.



\---



\# 💼 Business Insight



Key findings from this project include:



\- Historical closing prices strongly influence future price estimation.

\- Moving Average indicators effectively capture market trends.

\- Lag Features significantly improve predictive performance.

\- Trading Volume reflects investor activity.

\- Volatility provides additional information during unstable market conditions.



The developed model should be considered as a supporting analytical tool rather than a standalone investment decision system.



\---



\# 📂 Project Structure



```text

stock-market-analysis

│

├── notebook/

│   └── Stock\_Market\_Analysis.ipynb

│

├── README.md

├── requirements.txt

├── .gitignore

└── LICENSE

```



\---



\# 🚀 Future Improvements



Possible future enhancements include:



\- XGBoost Regressor

\- LightGBM

\- LSTM Deep Learning

\- SHAP Explainability

\- Interactive Dashboard using Streamlit

\- Docker Deployment

\- Real-Time Prediction

\- Multi-Stock Analysis



\---



\# 👨‍💻 Author



\*\*Ahmad Tibyan Hakim\*\*



GitHub:

https://github.com/AhmadTibyanHakim77



\---



⭐ If you find this project useful, consider giving this repository a star.

