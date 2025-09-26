# 🏥 Medical Insurance Cost Prediction

This project uses machine learning models to predict medical insurance charges based on patient demographics and health information.

---

## 📌 Objective

Build a regression model that predicts **medical insurance costs** using features such as age, sex, BMI, children, smoking status, and region.

---

## 📊 Dataset

- **Source:** `insurance.csv` (assumed from Kaggle)
- **Features:**
  - `age`: Age of the person
  - `sex`: Gender (`male`, `female`)
  - `bmi`: Body Mass Index
  - `children`: Number of children/dependents
  - `smoker`: Smoking status (`yes`, `no`)
  - `region`: Residential region (`southeast`, `southwest`, etc.)
  - `charges`: Medical insurance charges (**Target variable**)

---

## 🔍 Exploratory Data Analysis (EDA)

- Summary statistics
- Null value check (`.isnull().sum()`)
- Distribution of `charges`
- Count plots for categorical variables (e.g., smoker, region, sex)
- Pair plots to understand interactions

---

## 🧹 Data Preprocessing

- Label Encoding for `sex` and `smoker`
- One-Hot Encoding for `region`
- Feature-target split (`X`, `y`)
- Train-Test split (80-20)

---

## 🤖 Models Implemented

### 1. **Linear Regression**
- Baseline model
- R² Score: **0.74**

### 2. **Random Forest Regressor**
- Captures non-linear relationships
- R² Score: **0.84**

### 3. **XGBoost Regressor**
- Gradient boosting ensemble model
- R² Score: **0.81**

---

## 📈 Evaluation Metrics

- **R-squared (R²) Score**

> 📌 Random Forest achieved the best performance with an R² of 0.84.

---

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:**  
  - pandas, numpy  
  - matplotlib, seaborn  
  - scikit-learn  
  - XGBoost


