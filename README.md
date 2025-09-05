# CRM Sales Deal Prediction and Forecasting using Machine Learning

## 📌 Overview
This project builds a machine learning system to **analyze CRM sales data** and:
1. Predict whether a sales deal will be **Won or Lost** (Classification).
2. Forecast the **time required to close a deal (in days)** (Regression).

By leveraging historical CRM data (accounts, products, sales teams, and pipeline records), the model helps improve decision-making, prioritize deals, and optimize business development strategies.

---

## 📊 Dataset
Extracted from a CRM system (`crm_sales_dataset`) with the following tables:

- **accounts** → 85 rows, 7 columns (company/customer information)  
- **products** → 7 rows, 3 columns (product details)  
- **sales_pipeline** → 8,800 rows, 8 columns (deal stages, outcomes, timelines)  
- **sales_teams** → 35 rows, 3 columns (team and rep assignments)  

---

## 🎯 Objectives
- Clean and preprocess structured CRM data.  
- Encode categorical variables (products, accounts, sales reps).  
- Train **classification models** for deal outcome prediction.  
- Train **regression models** to predict days-to-close.  
- Evaluate performance using **MAE, RMSE, R², Accuracy, F1-score**.  
- Provide business insights for sales teams.  

---

## 🛠 Tech Stack
- **Python 3.x**  
- **Pandas, NumPy** (data processing)  
- **Scikit-learn** (ML models, preprocessing)  
- **Matplotlib / Seaborn** (visualizations)  
- **Jupyter Notebook** (experimentation)  

---

## 🔄 Workflow
1. **Data Loading & Exploration**  
   - Load CSV/Excel files into Pandas.  
   - Explore relationships between accounts, products, and deals.  

2. **Data Preprocessing**  
   - Merge datasets into a single pipeline table.  
   - Handle missing values.  
   - Encode categorical features with **LabelEncoder / OneHotEncoder**.  
   - Scale numeric features where necessary.  

3. **Modeling**  
   - **Random Forest Classifier** → Predict Deal Outcome (Won/Lost).  
   - **Random Forest Regressor** → Predict Days-to-Close.  

4. **Evaluation**  
   - Classification: Accuracy, Precision, Recall, F1.  
   - Regression: MAE, RMSE, R².  

---

## 📈 Results (Baseline)
- **Random Forest Regressor** → Predicting Days-to-Close  
  - MAE : **29.01 days**  
  - RMSE: **36.03 days**  
  - R²  : **0.2428**  

- **Random Forest Classifier** → (To be added after evaluation)  

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/crm-sales-forecasting.git
   cd crm-sales-forecasting
