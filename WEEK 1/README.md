
# Sales Prediction Using Simple Linear Regression

## Project Overview

This project implements a Linear Regression model to predict sales using a real-world retail dataset called the Superstore Dataset.

The model uses Quantity and Discount as input features to predict Sales.

## Objective

To understand and implement a basic Linear Regression model using Python and Machine Learning techniques to predict sales based on numerical input features.

## Dataset Details

- Dataset Name: Superstore Dataset – Final
- Dataset File: Sample - Superstore.csv
- Source: Kaggle
- Dataset Link: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final

The dataset contains retail transaction details, including order information, customer segments, product categories, quantity, discount, sales and profit.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook
- GitHub

## Input Features and Target Variable

**Input Features (X):**
- Quantity
- Discount

**Target Variable (y):**
- Sales

## Implementation Steps

1. Load the dataset using Pandas.
2. Explore the dataset using head(), shape, columns and dtypes.
3. Select Quantity and Discount as input features.
4. Select Sales as the target variable.
5. Split the dataset into 80% training data and 20% testing data.
6. Create a Linear Regression model using Scikit-learn.
7. Train the model using the fit() method.
8. Predict sales values using the predict() method.
9. Evaluate the model using Mean Absolute Error (MAE) and R² Score.

## Model Evaluation

The model performance is evaluated using:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted sales values.
- **R² Score:** Measures how well the model explains the variation in sales.

## Project Files

- `Week1_Sales_Prediction.ipynb` - Jupyter Notebook containing the Python code and execution outputs.
- `README.md` - Project description and implementation details.
- `Sample - Superstore.csv` - Dataset file (optional).

## Learning Outcomes

- Understand how to load and explore datasets using Pandas.
- Identify input features and target variables.
- Understand training and testing datasets.
- Implement Linear Regression using Scikit-learn.
- Predict sales values using a trained model.
- Evaluate model performance using MAE and R² Score.
- Learn to upload and manage projects using GitHub.

## Author

Navaneethan S
