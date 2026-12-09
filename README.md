Customer Segmentation Using K-Means Clustering

Project Overview

Customer Segmentation is an Unsupervised Machine Learning project that uses the **K-Means Clustering Algorithm** to group customers based on their characteristics and spending behaviour.

The main goal of this project is to identify different customer groups by analyzing their age, annual income, and spending score. This helps understand customer patterns and provides useful insights for businesses to develop better marketing strategies.

Project Objectives

- Understand the concept of Unsupervised Machine Learning.
- Explore and analyze customer data.
- Apply data preprocessing and feature scaling.
- Implement the K-Means Clustering algorithm.
- Find the optimal number of clusters.
- Visualize different customer segments.
- Analyze customer spending behaviour.

Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

Dataset Description

The dataset contains 50 customer records with the following features:

| Feature | Description |
|---|---|
| CustomerID | Unique customer identification |
| Age | Customer's age |
| AnnualIncome_kUSD | Annual income in thousand USD |
| SpendingScore | Customer spending score |

Project Workflow

1. Import the required Python libraries.
2. Load the customer segmentation dataset.
3. Explore the dataset using Pandas.
4. Check data information and missing values.
5. Select the relevant features.
6. Apply StandardScaler for feature scaling.
7. Use the Elbow Method to identify the optimal number of clusters.
8. Calculate Silhouette Scores for different cluster values.
9. Apply K-Means Clustering.
10. Visualize and analyze the customer segments.

Clustering Results

The optimal number of clusters identified through the Silhouette Score is **5**.

The 50 customers are divided into five different clusters:

| Cluster | Number of Customers |
|---|---:|
| Cluster 0 | 15 |
| Cluster 1 | 8 |
| Cluster 2 | 8 |
| Cluster 3 | 9 |
| Cluster 4 | 10 |

Visualizations

This project includes:

- Elbow Method visualization.
- Silhouette Score comparison.
- Customer segmentation scatter plot.
- Age vs Annual Income visualization.
- Annual Income vs Spending Score visualization.
- Cluster-wise customer analysis.

How to Run the Project

1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Upload the customer segmentation CSV dataset.
4. Update the dataset file path in the code if necessary.
5. Run all the cells sequentially.
6. Explore the clustering results and visualizations.

Learning Outcomes

Through this project, I gained practical experience in:

- Understanding Unsupervised Machine Learning.
- Implementing K-Means Clustering.
- Applying feature scaling.
- Finding the optimal number of clusters.
- Using Elbow Method and Silhouette Score.
- Visualizing and interpreting customer segments.
- 
*This project was developed as a practical implementation of Unsupervised Machine Learning using Python.*
