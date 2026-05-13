# Credit Card Customer Segmentation using K-Means

## Project Overview

This project applies the K-Means clustering algorithm to segment credit card customers based on their financial behavior. The goal is to identify different customer groups using unsupervised machine learning techniques.

The project includes:

* Data cleaning
* Exploratory Data Analysis (EDA)
* Feature scaling
* K-Means clustering
* Elbow Method
* Silhouette Score evaluation
* Cluster analysis
* PCA visualization

---

## Dataset

The dataset used is:

`CC_GENERAL.csv`

It contains customer-level credit card usage information such as:

* Balance
* Purchases
* Cash advance
* Credit limit
* Payments
* Purchase frequency
* Tenure

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## Machine Learning Techniques

### 1. Data Preprocessing

* Removed the `CUST_ID` column
* Handled missing values using mean imputation
* Applied feature scaling using `StandardScaler`

### 2. Clustering

Used the K-Means clustering algorithm to group customers into segments.

### 3. Choosing K

Two methods were used:

* Elbow Method
* Silhouette Score

Final selected value:

```python id="x9s9wb"
K = 4
```

---

## Cluster Summary

### Cluster 0

Customers with moderate balances and regular purchases.

### Cluster 1

High-value customers with very high purchases and active credit card usage.

### Cluster 2

Customers who rely heavily on cash advance and maintain high balances.

### Cluster 3

Customers with lower balances and low overall activity.

---

## Visualization

The project includes:

* Histograms
* Correlation heatmap
* Scatter plots
* PCA 2D cluster visualization

---

## Results

The clustering process successfully identified different customer behavior patterns, which can help companies:

* Improve marketing strategies
* Personalize offers
* Increase customer retention
* Understand spending behavior

---

## How to Run the Project

1. Install required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

2. Open the notebook:

```bash
jupyter notebook
```

3. Run all notebook cells.

---

