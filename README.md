# Wine-Data-Clustering
## Project Overview
This project analyzes and clusters a wine dataset using unsupervised learning techniques. It begins with exploratory data analysis (EDA), outlier treatment, feature scaling, dimensionality reduction, and implements clustering algorithms such as K-Means, Hierarchical Clustering, and DBSCAN. The notebook visualizes key steps and evaluates clustering performance.

## File Structure
project.ipynb: Main Jupyter Notebook containing all analysis steps, code, outputs, and visualizations.

wine-clustering.csv: Dataset with wine attributes (e.g., Alcohol, Ash, ColorIntensity).

Generated plots: Boxplots for outlier analysis, PCA scatterplots for cluster visualization.

## Requirements


Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn

## Workflow Description
1. Data Loading & Exploration
Reads data from wine-clustering.csv.

Displays dataset shape, column summary, and checks for missing values and data types.

2. Data Cleaning
Outlier cap using Interquartile Range (IQR) for each numeric feature.

Handles missing values and validates input integrity.

3. Feature Scaling & Dimensionality Reduction
Applies StandardScaler for normalization.

Performs Principal Component Analysis (PCA) to reduce to 2D for visualization.

4. Clustering Algorithms
K-Means Clustering: Fits model, plots clusters, reports silhouette score.

Hierarchical Clustering: Agglomerative method, labels, silhouette score.

DBSCAN: Density-based clustering, scatterplots for clusters.

Compares cluster assignments and performance visually and quantitatively.

5. Visualization
Boxplots for raw and capped data.

2D PCA scatterplots colored by cluster labels for each algorithm.

6. Evaluation
Reports silhouette scores for K-Means and Hierarchical Clustering.

Examines clustering quality and distribution.

## Usage Instructions
Install dependencies:

bash
pip install pandas numpy matplotlib seaborn scikit-learn
Open project.ipynb in Jupyter, VS Code, or Google Colab.

Run all cells sequentially.

Inspect outputs and plots for EDA and clustering results.