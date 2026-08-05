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

## KMeansForIris.ipynb

This notebook applies K-Means clustering to the classic Iris dataset and demonstrates data scaling, optional dimensionality reduction, model selection using the elbow method, and cluster visualization.

### 1. Loading the Iris dataset

- Imports `load_iris` from `sklearn.datasets`.
- Loads the dataset into the `iris` object.
- Extracts feature matrix `X = iris.data` and label vector `y = iris.target`.
- `X` contains four numeric features: sepal length, sepal width, petal length, and petal width.
- `y` stores the true species labels, which are used for coloring the initial visualization only.

### 2. Data inspection and shape

- Evaluates `X.shape` to confirm the dataset dimensions.
- The Iris dataset has 150 samples and 4 features.

### 3. Visualization of two features

- Uses `seaborn.scatterplot` to plot two selected features from the dataset: the first feature (`X[:, 0]`) on the x-axis and the third feature (`X[:, 2]`) on the y-axis.
- Colors points using the true label vector `y` so the underlying class structure can be seen before clustering.
- This plot helps verify whether natural grouping is visible in the selected feature pair.

### 4. Feature scaling with StandardScaler

- Imports `StandardScaler` from `sklearn.preprocessing`.
- Instantiates `scaler = StandardScaler()`.
- Fits and transforms `X` into `X_scaled`.
- Standardization is important for K-Means because the algorithm is distance-based and sensitive to feature scale.

### 5. Optional dimensionality reduction using PCA

- Imports `PCA` from `sklearn.decomposition`.
- Creates `PCA(n_components=2)` to reduce data to two principal components.
- Transforms the scaled features into `pca_data`.
- Reducing to 2D enables easier visualization and still preserves the principal structure of the data.

### 6. Elbow method for choosing K

- Computes Within-Cluster Sum of Squares (WCSS) for `k` from 1 to 10.
- For each value of `k`, fits a `KMeans` model on `pca_data` and records `kmeans.inertia_`.
- Stores the inertia values in the `wcss` list.
- Plots the WCSS values using `seaborn.lineplot` with markers.
- The elbow point on this curve suggests a good number of clusters; for Iris data, the expected elbow is near `k = 3`.

### 7. Training and visualizing K-Means clustering

- Creates a `KMeans` model with `n_clusters=3` and `random_state=10`.
- Fits the model to `pca_data` and computes cluster labels with `fit_predict(pca_data)`.
- Draws a scatter plot of the PCA-transformed points colored by their assigned cluster labels.
- Overlays cluster centers using red `x` markers and a larger marker size.
- This visualization shows how the K-Means algorithm partitions the reduced Iris data and where the centroids fall.

### 8. Interpretation

- The notebook illustrates how to apply K-Means to a real dataset rather than synthetic examples.
- It highlights the role of preprocessing: scaling features and optionally reducing dimensionality.
- It demonstrates a simple model selection technique with the elbow plot.
- The chosen cluster count `k = 3` matches the known number of Iris species, making this a useful classroom example.

### Dependencies for this notebook

- `scikit-learn`
- `seaborn`
- `pandas`

>If you need to install these packages, run:
>
>```bash
>pip install scikit-learn seaborn pandas
>```
