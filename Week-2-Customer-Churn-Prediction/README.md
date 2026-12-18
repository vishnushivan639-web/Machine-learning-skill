# Customer Churn Prediction Using Logistic Regression

## Project Overview
This project predicts whether a customer will leave a telecom service (Churn) or continue using it (No Churn) using Machine Learning.

Logistic Regression is used to train the model and predict customer churn based on customer information.

## Objective
- Load and analyze the customer churn dataset.
- Preprocess the dataset by handling missing values.
- Convert categorical data into numerical values.
- Train a Logistic Regression model.
- Predict customer churn (Yes/No).
- Evaluate the model using accuracy.

## Dataset
**Dataset Name:** WA_Fn-UseC_-Telco-Customer-Churn.csv

**Dataset Source:** IBM Telco Customer Churn Dataset.

### Selected Features
- Tenure
- MonthlyCharges
- TotalCharges
- Contract
- InternetService

**Target Variable:** Churn (Yes/No)

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Machine Learning Algorithm
**Logistic Regression**

Logistic Regression is a supervised machine learning algorithm used for binary classification. It predicts whether a customer will churn or stay.

## Project Workflow
1. Import required Python libraries.
2. Load the customer churn dataset.
3. Display the first five records.
4. Select input features and target variable.
5. Handle missing values.
6. Convert categorical data into numerical values.
7. Split the dataset into 80% training and 20% testing data.
8. Train the Logistic Regression model.
9. Predict customer churn values.
10. Calculate model accuracy.
11. Display the confusion matrix.
12. Visualize actual and predicted customer churn using a bar plot.

## Expected Output
- First five rows of the dataset.
- Preprocessed dataset.
- Predicted customer churn values (Yes/No).
- Model accuracy.
- Confusion matrix.
- Actual vs Predicted Customer Churn plot.

## How to Run the Project

### 1. Install Required Libraries
```bash
pip install numpy pandas matplotlib scikit-learn
```

### 2. Download the Project
Clone the repository:
```bash
git clone <your-repository-url>
```

### 3. Open Jupyter Notebook
```bash
jupyter notebook
```

### 4. Run the Notebook
Open the `.ipynb` file and execute all cells.

Make sure the CSV dataset is in the same folder as the notebook.

## Conclusion
This project demonstrates how Logistic Regression can be used to predict customer churn using telecom customer data. It helps identify customers who may leave a service and supports businesses in improving customer retention strategies.



