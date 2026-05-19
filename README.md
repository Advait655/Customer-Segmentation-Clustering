# Customer Segmentation using Clustering

## Project Overview

This project performs **Customer Segmentation** using **Machine Learning Clustering Algorithms** to group mall customers based on their **Annual Income** and **Spending Score**.

The goal is to identify different customer groups and understand customer behavior for better business decision-making.

This project uses:

- K-Means Clustering
- Hierarchical Clustering (Agglomerative)
- Elbow Method
- Dendrogram Visualization

---

## Dataset

Dataset used: **Mall Customers Dataset**

Features available in the dataset:

- Customer ID
- Gender
- Age
- Annual Income (k$)
- Spending Score (1–100)

For clustering, the following features were selected:

- Annual Income
- Spending Score

---

## Problem Statement

Businesses often have different types of customers with different spending habits.

Using clustering, we can group customers into categories such as:

- High-income high spenders
- High-income low spenders
- Low-income high spenders
- Low-income low spenders
- Average customers

This helps businesses improve:

- Marketing strategies
- Customer targeting
- Personalized offers
- Revenue optimization

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- SciPy

---

## Machine Learning Techniques Used

### 1. Elbow Method

The Elbow Method is used to determine the optimal number of clusters (`K`) for K-Means Clustering.

It calculates **WCSS (Within Cluster Sum of Squares)** for multiple values of K and helps identify the best number of clusters visually.

---

### 2. K-Means Clustering

K-Means groups customers into clusters by:

1. Selecting centroids
2. Assigning customers to the nearest centroid
3. Updating centroids repeatedly

The project uses:

- `K = 5`
- `k-means++` initialization

---

### 3. Hierarchical Clustering

Agglomerative Hierarchical Clustering is applied to compare results with K-Means.

A **Dendrogram** is created to visualize how clusters merge and determine the appropriate number of clusters.

Configuration used:

- Linkage Method: `ward`
- Distance Metric: `euclidean`

---

## Project Workflow

1. Import libraries  
2. Load dataset  
3. Select features (`Annual Income`, `Spending Score`)  
4. Apply Elbow Method  
5. Perform K-Means Clustering  
6. Visualize customer clusters and centroids  
7. Create Dendrogram  
8. Apply Hierarchical Clustering  
9. Compare clustering results

---

## Visualizations

The project includes:

### Elbow Method Graph
Used to determine the optimal number of clusters.

### K-Means Cluster Visualization
Displays customer groups and centroids.

### Dendrogram
Visualizes hierarchical merging of clusters.

### Hierarchical Clustering Visualization
Shows segmented customer groups.

---

## Results and Insights

The model successfully segmented customers into different groups based on spending behavior and annual income.

Examples of customer segments include:

- High income, high spending customers (premium customers)
- High income, low spending customers
- Low income, high spending customers
- Low income, low spending customers
- Average customers

These insights can help businesses improve customer engagement and marketing strategies.

---

## Future Improvements

Possible improvements for this project:

- Add feature scaling
- Use more customer features
- Compare additional clustering algorithms
- Build an interactive dashboard using Streamlit
- Perform deeper business analysis on clusters

---

## Conclusion

This project demonstrates how **Unsupervised Machine Learning** can be used to identify hidden customer patterns using clustering techniques.

By applying **K-Means Clustering** and **Hierarchical Clustering**, meaningful customer segments can be discovered without predefined labels.

---

## Author

**Advait Sinha**