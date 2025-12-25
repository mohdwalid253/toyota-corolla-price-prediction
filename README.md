# 🚗 Toyota Corolla Price Prediction

## 📑 Table of Contents

- [📌 Project Overview](#-project-overview)
- [🎯 Problem Statement](#-problem-statement)
- [📂 Dataset](#-dataset)
- [🔍 Exploratory Data Analysis (EDA)](#-exploratory-data-analysis-eda)
  - [Key Insights](#key-insights)
- [🧠 Feature Selection](#-feature-selection)
- [🤖 Model Building & Evaluation](#-model-building--evaluation)
  - [Model Performance Comparison](#-model-performance-comparison)
- [🏆 Final Model Selection](#-final-model-selection)
- [📈 Results](#-results)
- [⚠️ Assumptions & Limitations](#-assumptions--limitations)
- [🔗 Project Links](#-project-links)
- [⚙️ Tools & Technologies](#-tools--technologies)
- [🧾 Conclusion](#-conclusion)
- [👨‍💻 Authors and Contact](#-authors-and-contact)

---
## 📌 Project Overview
This project focuses on building a machine learning regression model to predict the **price of used Toyota Corolla cars** based on historical vehicle data.

The workflow covers **Exploratory Data Analysis (EDA)**, **feature selection**, **model building**, and **evaluation**, following a structured and industry-aligned data science process.

---

## 🎯 Problem Statement
Predict the **offer price (in Euros)** of a used Toyota Corolla using vehicle specifications, usage details, and comfort/safety features.

- **Problem Type:** Regression  
- **Target Variable:** Price (EUR)

---

## 📂 Dataset
- **Dataset Name:** `ToyotaCorolla.csv`
- Each record represents a used Toyota Corolla car.
- Features include:
  - Vehicle age, kilometers driven, engine specifications
  - Fuel type and transmission
  - Comfort and safety indicators (ABS, Airbags, Airco, etc.)

---

## 🔍 Exploratory Data Analysis (EDA)
EDA was performed to:
- Understand price distribution and outliers
- Analyze relationships between price and key features
- Identify important predictors and multicollinearity

### Key Insights:
- Vehicle age and kilometers driven strongly impact price depreciation
- Higher horsepower and vehicle weight are associated with higher prices
- Diesel and automatic cars tend to have higher median prices
- The dataset is clean and suitable for regression modeling

---

## 🧠 Feature Selection
Feature selection was carried out iteratively using:
- Correlation analysis
- Domain knowledge
- Model coefficient interpretation

### Selected Features:
- Age_08_04  
- KM  
- HP  
- Weight  
- Fuel_Type  
- Automatic  
- Gears  
- Guarantee_Period  
- Selected safety and comfort features  

High-cardinality identifiers and non-informative columns were removed to reduce noise.

---

## 🤖 Model Building & Evaluation
Two regression models were evaluated:

- **Linear Regression**
- **K-Nearest Neighbors (KNN) Regressor**

### Evaluation Metrics:
- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

### 📊 Model Performance Comparison

| Metric | KNN Regressor | Linear Regression |
|------|---------------|------------------|
| R² Score | 0.86 | **0.89** |
| MAE (EUR) | 1009.40 | **849.62** |
| RMSE (EUR) | **1345.98** | 1647.27 |

---

## 🏆 Final Model Selection
**Linear Regression** was selected as the final model due to:
- Higher R² score (better variance explanation)
- Lower MAE (smaller average prediction error)
- Strong interpretability and model stability

Although KNN achieved a lower RMSE, Linear Regression provided better overall performance and transparency.

---

## 📈 Results
The final model demonstrates reliable predictive performance, with an average prediction error of approximately **€850**, making it suitable for real-world car price estimation.

---

## ⚠️ Assumptions & Limitations
- External factors such as vehicle condition, market demand, and location are not included
- Linear Regression assumes linear relationships between features and price
- Model performance depends on historical pricing patterns remaining consistent

---

## 🔗 Project Links
- **📘 Notion Project Page (Process & Timeline):** https://www.notion.so/Toyota-Corolla-Price-Prediction-2d4cdb249a1580aba92fc88cefc3114b
- **📓 HTML Report:** `reports/EDA_Model.html`
- **📁 Jupyter Notebook:** `notebooks/EDA_Model.ipynb`

---

## ⚙️ Tools & Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Jupyter Notebook
- GitHub
- Notion

---

## 🧾 Conclusion
This project demonstrates an end-to-end machine learning workflow for predicting used car prices, combining structured analysis, thoughtful feature selection, and model evaluation. The approach reflects real-world data science practices and provides a solid foundation for future enhancements.

---
```
toyota-corolla-price-prediction/
│
├── data/
│   └── ToyotaCorolla.csv
│
├── notebooks/
│   └── EDA_Model.ipynb
│
├── reports/
│   └── EDA_Model.html
│
├── README.md
└── requirements.txt

```
---

## 👨‍💻 Author & Contact
**Author:** Mohd Walid Ansari  
**Email:** [walidmohd2532001@gmail.com](mailto:walidmohd2532001@gmail.com)  
**GitHub:** [mohdwalid253](https://github.com/mohdwalid253)   
**LinkedIn:** [Mohd Walid Ansari](https://www.linkedin.com/in/mohdwalidansari/)