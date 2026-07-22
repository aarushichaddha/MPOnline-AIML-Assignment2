<div align="center">
  <h1>🚀 Customer Churn Prediction</h1>
  <p><i>Using Logistic Regression on the Telco Customer Churn Dataset</i></p>
  
  [![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
  [![Pandas](https://img.shields.io/badge/Pandas-Data%20Wrangling-150458?style=flat&logo=pandas)](https://pandas.pydata.org/)
  [![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?style=flat&logo=scikit-learn)](https://scikit-learn.org/)
  [![Kaggle](https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=flat&logo=kaggle)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
</div>

<br>

## 🎯 Objective
The primary goal of this assignment is to build a robust **Logistic Regression** model capable of predicting whether a telecommunications customer is likely to leave (churn). By leveraging demographic information and service usage statistics, we perform a binary classification to identify at-risk customers.

## 📊 Dataset
We use the widely recognized **Telco Customer Churn Dataset**.
- **Source**: [Kaggle Dataset Link](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Features**: Includes customer demographics, account information, and service subscriptions.
- **Target Variable**: `Churn` (Yes / No)

## 🛠️ Libraries Used
| Library | Purpose |
| :--- | :--- |
| **`Pandas`** | Data loading, manipulation, and cleaning. |
| **`Scikit-Learn`** | Machine learning (Label Encoding, Data Splitting, Logistic Regression, Evaluation Metrics). |
| **`Matplotlib` & `Seaborn`** | *(In Notebook)* Data visualization and heatmap generation. |

## ⚙️ Methodology
1. **Data Understanding 🔍**
   - Loaded the dataset and examined the initial records.
   - Categorized features into numerical and categorical data types.
   
2. **Data Preprocessing 🧹**
   - Cleaned the `TotalCharges` column and handled missing values (dropped incomplete records).
   - Dropped irrelevant identifiers such as `customerID`.
   - Transformed categorical strings into numerical formats using `LabelEncoder`.
   - Partitioned the dataset into **80% Training** and **20% Testing** sets.

3. **Model Development 🧠**
   - Initialized the `LogisticRegression` algorithm (with `max_iter=1000`).
   - Trained the model on the preprocessed training split.

4. **Model Evaluation 📈**
   - Predicted the churn status on the unseen test dataset.
   - Evaluated utilizing accuracy, precision, recall, F1-score, and visualized through a confusion matrix.

---

## 🏆 Results

Our Logistic Regression model yielded the following performance metrics on the test set:

| Metric | Score |
| :--- | :---: |
| 🎯 **Accuracy Score** | `78.75%` |
| ⚖️ **Precision** | `62.71%` |
| 🔄 **Recall** | `49.47%` |
| 🧮 **F1-Score** | `55.31%` |

### 📉 Confusion Matrix
![Confusion Matrix](./confusion_matrix.png)

### 📈 ROC Curve
![ROC Curve](./roc_curve.png)

### 📊 Top Predictors (Feature Importance)
![Feature Importance](./feature_importance.png)

### 💡 Key Observations
1. **Overall Performance**: The model achieves a decent accuracy of ~79%, indicating it distinguishes between churn and non-churn fairly well overall.
2. **Recall vs Precision**: The recall metric is relatively lower compared to precision. This means the model produces false negatives and misses some actual churners.
3. **Class Imbalance**: The confusion matrix highlights that the model is much more adept at predicting the majority class (non-churners) than the minority class (churners).

---

## 🏁 Conclusion

- **Key Findings**: Predicting customer churn using basic demographic and service usage data is entirely feasible. The baseline Logistic Regression model provides a strong starting point with near 80% accuracy.
- **Factors Influencing Churn**: Based on exploratory data analysis, features like having a *month-to-month contract*, *higher monthly charges*, and the *lack of technical support* are strong indicators of potential churn.
- **Limitations**: Logistic Regression is fundamentally a linear model. It assumes a linear relationship between the input variables and the log-odds of the target. As a result, it may struggle to capture highly complex, non-linear patterns or interactions between features that more advanced models (like Random Forests or Gradient Boosting) could easily exploit.

<br>

<div align="center">
  <i>Submitted for AI-ML Assignment 2</i>
</div>
