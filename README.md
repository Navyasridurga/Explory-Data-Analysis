# 📊 Delinquency Prediction & Exploratory Data Analysis

## 📌 Project Overview

This project focuses on analyzing customer financial data to understand patterns in **credit utilization** and predict **delinquent accounts**. The workflow includes data preprocessing, exploratory data analysis (EDA), visualization, and preparation for machine learning models.

---

## 🎯 Objectives

* Perform **data cleaning and preprocessing**
* Analyze **credit behavior patterns**
* Visualize relationships between features
* Prepare dataset for **delinquency prediction**
* Identify key factors influencing delinquent accounts

---

## 📂 Dataset

The dataset used:

* `Delinquency_prediction_dataset.xlsx`

### Features include:

* Credit Card Type
* Credit Utilization
* Delinquent Account (Target Variable)
* Other financial attributes

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🔍 Exploratory Data Analysis (EDA)

### ✔️ Data Understanding

* Checked dataset structure using:

  * `df.info()`
  * `df.describe()`
  * Missing values analysis

### ✔️ Data Cleaning

* Removed null values using:

  * `df.dropna()`
* Handled categorical variables using:

  * One-hot encoding (`pd.get_dummies`)

### ✔️ Visualizations

* 📊 Bar Chart: Average Credit Utilization by Card Type
* 📦 Box Plot: Credit Utilization vs Delinquency
* 🔥 Heatmap: Correlation between features

---

## ⚙️ Data Preprocessing

* Converted target variable:

  * `Yes → 1`, `No → 0`
* Split dataset into:

  * Training set (80%)
  * Testing set (20%)

```python
train_test_split(X, y, test_size=0.2, random_state=42)
```

---

## 🤖 Machine Learning Preparation

* Feature set: `X`
* Target variable: `y (Delinquent_Account)`
* Data ready for models like:

  * Logistic Regression
  * Decision Trees
  * Random Forest

---

## 📈 Key Insights

* Credit utilization varies significantly by card type
* Higher utilization often correlates with delinquency
* Certain features show strong correlation with delinquent accounts

---

## 🚀 Future Improvements

* Apply multiple ML models and compare performance
* Hyperparameter tuning
* Deploy model using Flask/Streamlit
* Add more real-world financial features

---

## 📁 Project Structure

```
├── Explory_Data_Analysis.ipynb
├── Delinquency_prediction_dataset.xlsx
└── README.md
```

---

## 👩‍💻 Author

**Navya Sri Durga**
Aspiring Data Scientist | Machine Learning Enthusiast | Data Analyst

---

