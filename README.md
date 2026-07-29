# Customer Segmentation using K-Means Clustering
**Project Overview**

This project performs customer segmentation using the K-Means clustering algorithm. The objective is to group customers based on
similar characteristics to better understand customer behavior and support targeted marketing strategies.
**Dataset**
 **Dataset:** Mall Customers Dataset
 **Number of Records:** 201
**Features:**
  - CustomerID
  - Gender
  - Age
  - Annual Income (k$)
  - Spending Score (1-100)

 **Objective**

 Perform customer segmentation using K-Means.
 Find the optimal number of clusters using the Elbow Method.
 Apply feature scaling before clustering.
 Visualize the identified customer segments.
**Technologies Used**

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
**Machine Learning Techniques**

- Data Preprocessing
- Feature Selection
- StandardScaler
- Elbow Method
- K-Means Clustering
**Workflow**

1. Load the dataset.
2. Perform Exploratory Data Analysis (EDA).
3. Select relevant numerical features.
4. Apply StandardScaler.
5. Use the Elbow Method to determine the optimal number of clusters.
6. Train the K-Means model.
7. Visualize the customer segments.
8. Interpret the characteristics of each cluster.
**Results**

- Successfully segmented customers into different groups based on income and spending behavior.
- Determined an appropriate number of clusters using the Elbow Method.
- Visualized customer segments to understand purchasing patterns.

**Why PCA was not used**

Principal Component Analysis (PCA) was not applied in this project because the dataset contains only a small
number of relevant numerical features. K-Means clustering performs effectively on these features after scaling, making dimensionality reduction unnecessary.
PCA is generally more beneficial for datasets with many numerical features or when dimensionality reduction is required for visualization or efficiency.
**Project Structure**
customer-segmentation/
 customer_segmentation_kmeans.ipynb
 Mall_Customers.csv
 README.md
 images/
 **Key Learnings**

- Understanding customer segmentation using K-Means.
- Importance of feature scaling before distance-based algorithms.
- Determining the optimal number of clusters with the Elbow Method.
- Interpreting cluster characteristics for business insights.
 **Future Improvements**

- Apply Hierarchical Clustering and compare the results with K-Means.
- Experiment with additional customer features.
- Use PCA on higher-dimensional datasets.
- Evaluate clustering quality using the Silhouette Score.
