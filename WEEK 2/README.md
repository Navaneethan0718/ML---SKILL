# Customer Churn Prediction Using Logistic Regression

## Machine Learning – Week 2 Task

**GitHub Repository:** `ML-Skill`  
**Folder Name:** `Week-2-Customer-Churn-Prediction`

## 1. Project Objective

The objective of this project is to implement Logistic Regression using Python to predict whether a telecom customer will leave the company (Churn = Yes) or continue using its services (Churn = No).

## 2. Dataset Details

- **Dataset:** Telco Customer Churn
- **CSV File:** `WA_Fn-UseC_-Telco-Customer-Churn.csv`
- **Dataset Source:** [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

Download the CSV file from Kaggle. The dataset file is optional in the GitHub submission, so it does not have to be uploaded if the dataset link is provided.

## 3. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- Scikit-learn

## 4. Input Features and Target

The model uses these five input features:

1. `tenure`
2. `MonthlyCharges`
3. `TotalCharges`
4. `Contract`
5. `InternetService`

**Target variable:** `Churn`

## 5. Implementation Steps

1. Load the Telco Customer Churn dataset using Pandas.
2. Display the first five records.
3. Select the five input features and the target column.
4. Convert `TotalCharges` into numeric data and handle missing values.
5. Convert categorical features into numerical values using One-Hot Encoding.
6. Split the dataset into 80% training data and 20% testing data.
7. Train a Logistic Regression model.
8. Predict whether customers will churn or stay.
9. Calculate and display model accuracy.

## 6. How to Run the Project

1. Download `WA_Fn-UseC_-Telco-Customer-Churn.csv` from the Kaggle dataset link above.
2. Place the CSV file in the same folder as the Jupyter Notebook.
3. Install the required libraries if they are not already installed:

   ```bash
   pip install pandas scikit-learn notebook
   ```

4. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `Week2_Customer_Churn_Prediction.ipynb`.
6. Run all cells from top to bottom.

## 7. Expected Output

- First five rows of the dataset.
- Preprocessed dataset.
- Predicted customer churn values (Yes or No).
- Model accuracy.

## 8. Project Files

```text
Week-2-Customer-Churn-Prediction/
│
├── Week2_Customer_Churn_Prediction.ipynb
└── README.md
```

The dataset CSV can also be added to this folder, but it is optional.

## 9. Conclusion

This project demonstrates how Logistic Regression can be used for a binary classification problem. The model uses customer information to predict whether a customer is likely to leave or stay with the telecom company.
