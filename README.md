# Unsupervised Machine Learning

A collection of unsupervised machine learning projects in Python covering **K-Means Clustering**, **Hierarchical (Agglomerative) Clustering**, and **Principal Component Analysis (PCA)**.

Unsupervised learning works on data with **no target column**: the model finds hidden patterns, groups, and structure on its own.

| Supervised Learning | Unsupervised Learning |
|---|---|
| Has input (X) and target (y) | Has input (X) only |
| Predicts a known label or value | Discovers patterns and groups |
| Examples: regression, classification | Examples: clustering, dimensionality reduction |

## Projects

| # | Project | Algorithms | Dataset | Notebook |
|---|---|---|---|---|
| 1 | Mall Customer Segmentation | K-Means | Mall Customers | `k_mean_Clustering_unsupervised.ipynb` |
| 2 | Mall Customer Segmentation | Agglomerative Hierarchical Clustering | Mall Customers | `agglomerativeHierarchical_Clustering.ipynb` |
| 3 | Wheat Seeds Clustering | PCA + K-Means + Hierarchical | UCI Seeds | `PCA_Hierarchical_clustering.ipynb` |

---

## Concepts Used

### K-Means Clustering
Splits the data into **K groups**. Each group has a centre (centroid), and every point is assigned to its nearest centroid. The centroids are updated until they stop moving.

- **Elbow Method:** runs K-Means for K = 1 to 10 and plots the **WCSS** (within-cluster sum of squares, also called inertia). The "elbow" of the curve is the best K.

### Hierarchical (Agglomerative) Clustering
A **bottom-up** approach. Every point starts as its own cluster, and the two closest clusters are merged step by step until one cluster remains.

- **Dendrogram:** a tree diagram of the merges. Cutting it at a chosen height gives the number of clusters.
- **Ward linkage:** merges the clusters that increase the variance the least.

### PCA (Principal Component Analysis)
A **dimensionality reduction** technique. It converts many correlated features into a smaller number of new features called **principal components** (PC1, PC2, PC3...), while keeping most of the information (variance).

- Features are **scaled** first with `StandardScaler`, because PCA and distance-based clustering are affected by feature size.
- `PCA(n_components=0.98)` keeps enough components to retain 98% of the variance.

---

## Project 1: Mall Customer Segmentation (K-Means)

Groups mall customers by **Annual Income** and **Spending Score**.

**Dataset:** `Mall_Customers.csv` (199 customers)

| Column | Description |
|---|---|
| CustomerID | Unique ID of the customer |
| Genre | Gender of the customer |
| Age | Age of the customer |
| Annual Income (k$) | Yearly income in thousands of dollars |
| Spending Score (1-100) | Score assigned by the mall based on spending behaviour |

**Workflow:**
1. Load and explore the data (shape, dtypes, missing values)
2. Select features (Annual Income, Spending Score)
3. Remove duplicate rows
4. Find the best K using the **Elbow Method**
5. Train K-Means with **4 clusters**
6. Add the cluster labels to the data
7. Visualize the clusters and centroids with a scatter plot
8. Predict the cluster for new customer data

## Project 2: Mall Customer Segmentation (Hierarchical Clustering)

Uses the same Mall Customers dataset, but with **Agglomerative Clustering** instead of K-Means.

**Workflow:**
1. Load and explore the data (shape, nulls, dtypes, duplicates)
2. Select features (Annual Income, Spending Score)
3. Plot a **dendrogram** (Ward linkage) to find the number of clusters
4. Train `AgglomerativeClustering` with **5 clusters** (Ward linkage, Euclidean distance)
5. Add the cluster labels to the data
6. Visualize the clusters with a scatter plot

## Project 3: Wheat Seeds Clustering (PCA + K-Means + Hierarchical)

Clusters wheat seeds using K-Means and Agglomerative Clustering, with PCA for dimensionality reduction.

**Dataset:** [UCI Seeds Dataset](https://archive.ics.uci.edu/ml/machine-learning-databases/00236/seeds_dataset.txt) (loaded directly from the URL, so no CSV file is needed)

**Features:** Area, Perimeter, Compactness, Length, Width, Asymmetry, Groove Length

**Workflow:**
1. Load the data and drop the `Label` column (unsupervised, so no target)
2. Check the shape, missing values, and data types
3. Scale all the features with `StandardScaler`
4. Train K-Means with **3 clusters**
5. Train Agglomerative Clustering with **3 clusters** (Ward linkage)
6. Apply **PCA** (keeping 98% of the variance) to the scaled data
7. Store the principal components (PC1, PC2, PC3) in a DataFrame
8. Predict the clusters with both algorithms

---

## Comparison of the Three Approaches

| | K-Means | Hierarchical | PCA |
|---|---|---|---|
| Type | Clustering | Clustering | Dimensionality reduction |
| Needs K in advance | Yes (use the Elbow Method) | Chosen from the dendrogram | Chosen by variance kept |
| Output | Cluster labels + centroids | Cluster labels + dendrogram | New reduced features |
| Best for | Large datasets, round clusters | Small datasets, seeing the cluster tree | Fewer features, visualization |

## Repository Structure

```
Unsupervised_Machine_Learning/
|-- k_mean_Clustering_unsupervised.ipynb        # Project 1: K-Means
|-- agglomerativeHierarchical_Clustering.ipynb  # Project 2: Hierarchical clustering
|-- PCA_Hierarchical_clustering.ipynb           # Project 3: PCA 
|-- Mall_Customers.csv                          # Dataset for Projects 1 and 2
|-- README.md
```

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn

## How to Run

```bash
git clone https://github.com/shobanachandran24-lab/Unsupervised_Machine_Learning.git
cd Unsupervised_Machine_Learning
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
jupyter notebook
```

Then open any of the three notebooks and run the cells in order. Projects 1 and 2 read `Mall_Customers.csv` from the same folder. Project 3 needs an internet connection to download the Seeds dataset.

## Author

**Shobana Chandran**
GitHub: [shobanachandran24-lab](https://github.com/shobanachandran24-lab)
