# Mall Customer Segmentation using K-Means Clustering

An unsupervised machine learning project that groups mall customers into segments based on their **Annual Income** and **Spending Score** using the **K-Means clustering** algorithm.

## Project Overview

Unsupervised learning works on data with **no target column**. Here, K-Means finds natural groups of customers so a business could target each group differently (for example, with marketing offers).

## Dataset

**File:** `Mall_Customers.csv` (199 customers)

| Column | Description |
|---|---|
| CustomerID | Unique ID of the customer |
| Genre | Gender of the customer |
| Age | Age of the customer |
| Annual Income (k$) | Yearly income in thousands of dollars |
| Spending Score (1-100) | Score assigned by the mall based on spending behaviour |

## Project Workflow

1. Load the dataset with pandas
2. Explore the data (`head`, `dtypes`, `shape`, missing values)
3. Select the features: Annual Income and Spending Score
4. Remove duplicate rows
5. Find the best number of clusters using the **Elbow Method** (WCSS for K = 1 to 10)
6. Train the K-Means model with **4 clusters**
7. Add the cluster labels to the data
8. Visualize the clusters with a scatter plot and cluster centroids
9. Predict the cluster for new customer data

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

## Files in this Repository

- `k_mean_Clustering_unsupervised.ipynb`: Jupyter notebook with the full code
- `Mall_Customers.csv`: dataset used for clustering

## How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/shobanachandran24-lab/Unsupervised_Machine_Learning.git
   cd Unsupervised_Machine_Learning
   ```
2. Install the required libraries
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```
3. Open the notebook
   ```bash
   jupyter notebook k_mean_Clustering_unsupervised.ipynb
   ```

## Predicting New Data

```python
new_value = np.array([[60, 40]])   # [Annual Income, Spending Score]
model.predict(new_value)
```

The model returns the cluster number the new customer belongs to.

## Author

**Shobana Chandran**
GitHub: [shobanachandran24-lab](https://github.com/shobanachandran24-lab)
