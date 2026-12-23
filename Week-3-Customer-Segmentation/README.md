# Customer Segmentation using K-Means Clustering

## Project Overview
Customer Segmentation using K-Means Clustering is a Machine Learning project that groups customers based on their Annual Income and Spending Score. It helps businesses understand customer behaviour and identify different customer segments.

## Objective
- Analyze customer data using Exploratory Data Analysis (EDA).
- Identify customer groups based on income and spending behaviour.
- Apply K-Means Clustering to segment customers.
- Evaluate clustering performance using the Silhouette Score.

## Dataset
**Dataset Name:** Mall_Customers.csv

The dataset contains 200 customer records and 5 columns.

### Dataset Features
- CustomerID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1-100)

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Load the customer dataset using Python.
2. Display the first five records.
3. Perform Exploratory Data Analysis (EDA).
4. Check dataset shape, information, missing values and duplicates.
5. Generate descriptive statistics.
6. Visualize Annual Income and Spending Score using histograms and box plots.
7. Select Annual Income and Spending Score features.
8. Apply StandardScaler for feature scaling.
9. Use the Elbow Method to identify the optimal number of clusters.
10. Train the K-Means Clustering algorithm.
11. Group customers into five clusters.
12. Visualize customer segments and cluster centroids.
13. Calculate the Silhouette Score.
14. Interpret customer groups based on income and spending behaviour.

## Algorithm Used

### K-Means Clustering
K-Means is an unsupervised machine learning algorithm that groups similar data points into clusters based on their distance from cluster centroids.

### Elbow Method
The Elbow Method helps identify the suitable number of clusters by analyzing the Within-Cluster Sum of Squares (WCSS).

### Silhouette Score
The Silhouette Score evaluates how well the data points are grouped into their respective clusters.

## Results
- Total customer records: 200
- Selected features: Annual Income and Spending Score
- Optimal number of clusters: 5
- Silhouette Score: Approximately 0.5547

## Customer Segment Interpretation

The model identifies five customer groups:

1. Average Customers – Medium income and medium spending.
2. High-Income High-Spending Customers – Customers with high income and high spending.
3. Low-Income High-Spending Customers – Customers with low income and high spending.
4. High-Income Low-Spending Customers – Customers with high income and low spending.
5. Low-Income Low-Spending Customers – Customers with low income and low spending.

## Expected Output
- First five rows of the dataset.
- Dataset information and descriptive statistics.
- Missing value and duplicate analysis.
- EDA visualizations.
- Selected and scaled features.
- Elbow Method graph.
- Customer cluster labels.
- Cluster visualization with centroids.
- Silhouette Score.
- Customer segment interpretation.

## How to Run the Project

1. Clone this repository.
2. Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
```

3. Place `Mall_Customers.csv` in the project folder.
4. Open the Jupyter Notebook.
5. Run all cells to execute the customer segmentation model.

## Conclusion
This project demonstrates how K-Means Clustering can be used to segment customers based on their annual income and spending behaviour. The identified customer groups can help businesses understand purchasing patterns and develop suitable marketing strategies.

