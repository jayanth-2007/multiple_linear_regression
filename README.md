# 📊 Multiple Linear Regression for Startup Profit Prediction

## 📌 Overview

This project implements a **Multiple Linear Regression** model to predict startup profit based on financial investment metrics. The objective is to analyze how different expenditure categories influence overall company profitability.

The model is trained and evaluated on the **50 Startups dataset**, containing structured financial data from startups across different states.

---

## 🎯 Problem Statement

Given the following independent variables:

* R&D Spend
* Administration Cost
* Marketing Spend
* State (Categorical Variable)

Predict the dependent variable:

* **Profit**

---

## 🛠️ Technologies & Tools

* **Python**
* **Pandas** – Data manipulation
* **NumPy** – Numerical operations
* **Matplotlib** – Data visualization
* **Scikit-learn** – Model building and evaluation

---

## ⚙️ Methodology

### 1️⃣ Data Preprocessing

* Applied **One-Hot Encoding** to transform the categorical `State` feature.
* Used `ColumnTransformer` for structured preprocessing.
* Split dataset into **80% training** and **20% testing** sets.

### 2️⃣ Model Training

* Implemented `LinearRegression()` from scikit-learn.
* Trained on processed feature matrix.

### 3️⃣ Model Evaluation

Performance was evaluated using:

* **Mean Squared Error (MSE)**
* **Root Mean Squared Error (RMSE)**
* **Relative Test Error (%)**
* Visual comparison using an **Actual vs Predicted** scatter plot.

---

## 📈 Model Performance

* **RMSE:** 9,137.99
* **Test Error:** 7.47%

The relatively low error rate indicates that the model generalizes well to unseen data and captures the relationship between investment spending and profit effectively.

---

## 📊 Visualization

The repository includes an **Actual vs Predicted Profit** plot to visually assess model accuracy and prediction alignment.

---

## 📂 Project Structure

```
multiple_regression.ipynb
50_Startups.csv
README.md
```

---

## 🚀 How to Run

1. Clone the repository

   ```
   git clone <your-repo-link>
   ```

2. Install dependencies

   ```
   pip install pandas numpy matplotlib scikit-learn
   ```

3. Open and run the Jupyter Notebook.

---

## 📚 Key Learning Outcomes

* Handling categorical variables using encoding techniques
* Understanding regression assumptions
* Evaluating model performance using statistical metrics
* Visual validation of predictive models

---

## 🔮 Future Improvements

* Feature selection and multicollinearity analysis
* Polynomial regression comparison
* Cross-validation for robust evaluation
* Regularization techniques (Ridge / Lasso)

