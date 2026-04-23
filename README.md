# 🏠 End-to-End Airbnb Price Prediction System

## 📌 Introduction

This project is an **AI-powered Airbnb price prediction system** that enables users to input property listing details and receive real-time price estimates through a web interface.

The project follows an **end-to-end machine learning pipeline**, starting from raw data processing to model deployment. The dataset is first cleaned and preprocessed, then split into training and testing sets to ensure proper evaluation.

For the modeling phase, gradient boosting algorithms such as **CatBoost** and **XGBoost** are used along with preprocessing pipelines to handle both numerical and categorical features effectively. Model performance is evaluated using **RMSE** to ensure accuracy and reliability.

Once the model is trained, it is deployed using a **Flask web application**, where user inputs from a form are processed, transformed into the required format, and passed through the prediction pipeline to generate results in real time.

This project demonstrates how machine learning models can be integrated into a complete system, combining **data processing, model training, and deployment** into a practical, user-facing application.

---

## 🚀 Key Features

- End-to-end ML pipeline (data → model → deployment)
- Real-time price prediction via web interface
- Gradient boosting models (CatBoost & XGBoost)
- Data preprocessing and feature engineering
- Model evaluation using RMSE
- Flask-based deployment

---

## 🛠️ Tech Stack

- **Programming Language:** Python  
- **Libraries:** Pandas, NumPy, Scikit-learn  
- **ML Models:** CatBoost, XGBoost  
- **Deployment:** Flask  

---
