# Spatio-Temporal Crime Trend Analysis and Future Risk Prediction Using Explainable AI

## 📌 Project Overview
Crime analysis plays a crucial role in ensuring public safety and effective law enforcement. 
This project focuses on analyzing historical crime data to identify spatio-temporal patterns and predict future crime risks using machine learning models integrated with Explainable AI (XAI).

The goal is to provide accurate predictions along with transparent explanations to support informed decision-making.

---

## 🎯 Objectives
- Analyze crime patterns based on **location and time**
- Predict **future crime risk** across different regions
- Apply **machine learning models** for crime forecasting
- Use **Explainable AI (SHAP)** to interpret model predictions
- Categorize crime risk levels as **Low, Medium, and High**

---

## 📊 Dataset Description
- **Dataset Name:** Indian Crimes Dataset  
- **Source:** Kaggle  
- **Total Records:** ~40,000  
- **Features:** Crime location, time, type, victim details, police deployment, case status  

The dataset supports both **spatial** and **temporal** analysis of crime trends.

---

## 🧠 Methodology
1. Data collection and cleaning  
2. Handling missing values and date-time conversion  
3. Spatio-temporal feature engineering  
4. Aggregation of crime data (city-wise, month-wise)  
5. Time-series feature creation (lag features, rolling averages)  
6. Model training and evaluation  
7. Explainable AI using SHAP  
8. Risk level classification  

---

## 🤖 Models Implemented
- Baseline Model (Previous month crime count)
- Random Forest Regressor
- XGBoost Regressor
- LightGBM Regressor

---

## 📈 Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

---

## 🔍 Explainable AI
- SHAP (SHapley Additive exPlanations) is used to:
  - Identify important features
  - Explain individual predictions
  - Analyze temporal variation in feature importance

---

## 🛠 Tools & Technologies
- **Programming Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn, XGBoost, LightGBM, SHAP, Matplotlib  
- **Platform:** Jupyter Notebook / Google Colab  
