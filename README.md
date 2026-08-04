# K_Mean_Clustering

## Overview

This repository contains a Jupyter notebook, `KMeans.ipynb`, demonstrating the K-Means clustering process using synthetic 2D data. The notebook walks through data generation, visualization, model training, and techniques for selecting the best number of clusters (`K`). It is intended as a learning resource for understanding how K-Means works and how to evaluate clustering quality.

## Notebook Contents

### 1. Data Generation

- Uses `sklearn.datasets.make_blobs` to generate a synthetic dataset.
- Creates 1,000 samples with 2 features and 4 distinct cluster centers.
- The generated data is stored in `X` (feature matrix) and `y` (true cluster labels).

### 2. Data Visualization

- Uses `seaborn.scatterplot` to plot the synthetic points in 2D.
- The plot helps illustrate how the samples are distributed and how clusters are separated in feature space.

### 3. K-Means Clustering

- Imports `KMeans` from `sklearn.cluster`.
- Sets `K = 4`, matching the number of centers used in data generation.
- Creates a `KMeans` model with `n_clusters=K` and `random_state=42` for reproducibility.
- Fits the model to the data using `fit_predict(X)`, which computes cluster assignments for each sample.
- Visualizes the resulting cluster labels with a scatter plot, coloring each point by its assigned cluster.

### 4. Choosing the Best Value of K

The notebook explains two common methods for selecting the optimal number of clusters.

#### Elbow Method

- Computes the Within-Cluster Sum of Squares (WCSS) for `k` values from 1 to 20.
- For each `k`, fits a K-Means model and stores `kmeans.inertia_` as the WCSS.
- Plots WCSS versus `k` using a line plot.
- The elbow point in this curve suggests the value of `k` where adding additional clusters yields diminishing returns.

#### Kneedle Method

- Installs and uses the `kneed` package.
- Imports `KneeLocator` from `kneed`.
- Applies `KneeLocator` to the WCSS curve with `curve='convex'` and `direction='decreasing'`.
- Prints the detected elbow value as the suggested optimal number of clusters.

### 5. Silhouette Score

- Imports `silhouette_score` from `sklearn.metrics`.
- Calculates the silhouette score for values of `k` from 2 to 20.
- The silhouette score measures cluster quality by comparing intra-cluster cohesion to inter-cluster separation.
- Higher silhouette scores indicate better-defined clusters.
- Plots silhouette score versus `k` to visually identify the best cluster count.

## Dependencies

The notebook uses the following Python libraries:

- `scikit-learn`
- `seaborn`
- `kneed`

If you need to install dependencies, run:

```bash
pip install scikit-learn seaborn kneed
```

## How to Use

1. Open `KMeans.ipynb` in Jupyter Notebook or JupyterLab.
2. Execute the notebook cells sequentially.
3. Visualize the scatter plots and the line plots for elbow method and silhouette score.
4. Review the printed optimal `K` value from `KneeLocator`.

## Notes

- The synthetic dataset is built for demonstration and uses clearly separable clusters.
- Real-world data may require additional preprocessing before applying K-Means.
- The notebook shows standard approaches to estimate the number of clusters, but no single method is universally optimal.
