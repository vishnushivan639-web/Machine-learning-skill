# Week 4 – Regularized Price Prediction Using Ridge Regression

## Project Overview

This project implements **Ridge Regression**, a supervised machine learning algorithm, to predict the prices of electric vehicles using the Indian Electric Vehicle Dataset.

Ridge Regression uses L2 regularization to reduce overfitting and control model complexity by reducing the impact of large coefficients.

## Objective

- Predict electric vehicle prices using vehicle-related features.
- Understand the working of Ridge Regression.
- Apply feature scaling using StandardScaler.
- Experiment with different alpha values.
- Evaluate model performance using regression metrics.
- Identify a suitable alpha value based on prediction performance.

## Dataset Details

- **Dataset Name:** Indian Electric Vehicle Dataset
- **Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/visnukumar/indian-electric-vehicle-dataset
- **Problem Type:** Supervised Machine Learning – Regression
- **Algorithm:** Ridge Regression (L2 Regularization)
- **Target Variable:** Price

## Tools and Technologies

- Python
- Google Colab / Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## Project Implementation

### 1. Import Libraries

Imported the required Python libraries for data processing, visualization, model training, and evaluation.

### 2. Load the Dataset

- Loaded the electric vehicle dataset using Pandas.
- Displayed the first five records using `head()`.
- Checked dataset shape using `shape`.
- Displayed dataset information using `info()`.
- Generated descriptive statistics using `describe()`.

### 3. Exploratory Data Analysis

Performed basic dataset analysis:

- Checked column names and data types.
- Identified missing values using `isnull().sum()`.
- Checked duplicate records using `duplicated().sum()`.
- Reviewed descriptive statistics.

### 4. Data Preprocessing

- Converted categorical variables into numerical values using `pd.get_dummies()`.
- Used `drop_first=True` to avoid redundant dummy columns.
- Selected `Price` as the target variable.
- Separated input features (X) and target variable (y).

### 5. Train-Test Split

Split the dataset into training and testing sets.

- Training Data: 80%
- Testing Data: 20%
- Random State: 42

### 6. Feature Scaling

Applied `StandardScaler` to standardize the input features.

- Fitted the scaler using training data only.
- Transformed both training and testing data using the fitted scaler.

Feature scaling is important because Ridge Regression applies regularization to model coefficients, and features with different scales can affect the regularization process.

### 7. Ridge Regression Model

Implemented Ridge Regression using `sklearn.linear_model.Ridge`.

- Initialized the model with `alpha=1.0`.
- Trained the model using the training dataset.
- Displayed model coefficients and intercept.
- Predicted vehicle prices for training and testing data.

### 8. Experiment with Different Alpha Values

Tested the following alpha values:

- 0.01
- 0.1
- 1
- 10
- 100

Compared model performance using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R2 Score

### 9. Model Evaluation

Evaluated the model using the following regression metrics:

- **MAE:** Measures the average absolute difference between actual and predicted prices.
- **RMSE:** Measures prediction error while giving more importance to larger errors.
- **R2 Score:** Measures how well the model explains variations in vehicle prices.

### 10. Performance Visualization

Created visualizations to understand model performance:

- Alpha vs R2 Score
- Alpha vs RMSE
- Alpha vs MAE
- Alpha vs MSE
- Actual Price vs Predicted Price

Identified the best alpha value based on the minimum RMSE from the alpha comparison results.

## Expected Results

The notebook displays:

- First five dataset records.
- Dataset shape and information.
- Descriptive statistics.
- Missing value and duplicate analysis.
- Preprocessed dataset.
- Training and testing data shapes.
- Standardized input features.
- Model coefficients and intercept.
- Predicted vehicle prices.
- Training MAE, RMSE, and R2 Score.
- Comparison of different alpha values.
- Best alpha value and corresponding evaluation metrics.
- Actual vs Predicted Price visualization.

## How to Run the Project

1. Download the Indian Electric Vehicle Dataset from Kaggle.
2. Upload the dataset to Google Colab or place it in the Jupyter Notebook working directory.
3. Make sure the dataset file is named `ev_car_India_dataset.csv`.
4. Open `Week4_Ridge_Regression.ipynb`.
5. Run all the notebook cells.
6. Observe the model evaluation results and visualizations.

## Project Folder Structure

```text
ML-Skill/
│
└── Week-4-Regularized-Price-Prediction/
    │
    ├── Week4_Ridge_Regression.ipynb
    ├── README.md
    └── ev_car_India_dataset.csv (Optional)
```

## Conclusion

This project demonstrates how Ridge Regression can be used to predict electric vehicle prices based on available vehicle features.

By experimenting with different alpha values, the project compares model performance and demonstrates how L2 regularization affects prediction accuracy and model complexity.

The project provides practical experience in data preprocessing, feature scaling, regression modelling, model evaluation, and performance analysis using Python and Scikit-learn.
