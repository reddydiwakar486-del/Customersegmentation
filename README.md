# Customersegmentation
This notebook clusters customers using features like income and spending score. It applies EDA, uses the Elbow Method to find the right number of clusters, and performs K-Means to identify customer groups for targeted marketing and business insights.

Customer Segmentation Notebook Documentation
Overview

This notebook performs customer segmentation using unsupervised machine-learning methods. It analyzes customer data to identify distinct groups that share similar behaviors or characteristics. The goal is to help businesses better understand their customers and make data-driven marketing decisions.

1. Data Loading

The notebook begins by importing essential libraries (NumPy, Pandas, Matplotlib, scikit-learn) and loading a dataset that typically includes:

Age

Annual Income

Spending Score

Other customer attributes

The data is stored in a Pandas DataFrame for analysis and preprocessing.

2. Exploratory Data Analysis (EDA)

The notebook examines the data to understand patterns and structure:

Summary statistics

Missing-value checks

Distribution plots

Scatter plots

Feature correlation

These steps highlight trends that may indicate natural customer groupings.

3. Determining the Number of Clusters

To choose the best number of customer groups, the notebook uses:

Elbow Method – analyzes within-cluster variance

Silhouette Score (if included) – evaluates cluster separation

This helps determine the optimal number of clusters before training the model.

4. Clustering Model

The primary model used is:

K-Means Clustering

The algorithm groups customers based on similarity across selected features. Additional clustering techniques (e.g., hierarchical clustering) may also be tested.

5. Visualization

The notebook visualizes cluster results with:

Scatter plots

2D feature plots

PCA-based dimensionality reduction (if applied)

These visualizations show how customer groups differ and how clearly separated the segments are.

6. Cluster Interpretation

Each cluster is analyzed and described, identifying characteristics such as:

High income / high spending

Low income / low spending

Young shoppers

Conservative buyers

These segments can be used for:

Targeted marketing

Customer retention strategies

Product recommendations
