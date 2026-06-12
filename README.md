# Task 10: Clustering (K-Means)

## 📌 Objective

To implement K-Means clustering on the Mall Customers dataset and identify customer segments based on income and spending patterns.

## 🛠 Tools Used

* Python
* Pandas
* Matplotlib
* Scikit-learn

## 📂 Dataset

Mall Customers Dataset containing:

* Customer ID
* Gender
* Age
* Annual Income
* Spending Score

## ⚙️ Steps Performed

1. Loaded dataset using Pandas
2. Selected relevant features (Income & Spending Score)
3. Used Elbow Method to find optimal K
4. Applied K-Means clustering
5. Assigned cluster labels
6. Visualized clusters and centroids

## 📊 Output

* Elbow Plot for optimal K selection
* Cluster visualization
* Dataset with cluster labels

## 🎯 Final Outcome

The model grouped customers into clusters based on purchasing behavior, helping understand customer segmentation.

## ❓ Interview Questions

### 1. How do you choose K?

Using the Elbow Method, where WCSS starts decreasing slowly.

### 2. What are centroids?

Centroids are the center points of clusters.

### 3. What is K-Means?

An unsupervised algorithm that groups data into K clusters.

## 🚀 Conclusion

This project demonstrates how unsupervised learning can be used to identify hidden patterns in customer data.
