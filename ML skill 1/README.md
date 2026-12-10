# Simple Linear Regression – Sales vs Profit Prediction

## Aim
To implement Simple Linear Regression using Python and predict profit based on sales using the Sample Superstore dataset.

## Description
This project uses the Simple Linear Regression algorithm to understand the relationship between Sales and Profit. The model is trained using the Sales column as the independent variable and the Profit column as the dependent variable.

## Dataset
- **Dataset Name:** Sample - Superstore.csv
- **Input Feature (X):** Sales
- **Target Variable (y):** Profit

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Algorithm
1. Import the required Python libraries.
2. Load the Sample Superstore dataset.
3. Perform basic data inspection.
4. Select Sales as the input feature and Profit as the target variable.
5. Split the dataset into training and testing sets (80% training and 20% testing).
6. Create and train the Linear Regression model.
7. Predict profit using the test data.
8. Display the slope and intercept.
9. Evaluate the model using Mean Squared Error (MSE) and R² Score.
10. Visualize actual values and the regression line.
11. Predict profit for a new sales value of 500.

## Model Evaluation
The model is evaluated using:
- **Mean Squared Error (MSE):** Measures the average squared difference between actual and predicted values.
- **R² Score:** Measures how well the model explains the variation in the target variable.

## Visualization
A scatter plot displays the actual Sales and Profit values, while a red regression line represents the model's predictions.

## Sample Prediction
The trained model predicts the expected profit for a new sales value of **500**.

## Result
Simple Linear Regression was successfully implemented using the Sample Superstore dataset. The model was trained, tested, evaluated, and used to predict profit based on sales.
