# Segmentation Methods Testing

This project focuses on testing and comparing different clustering methods for client segmentation on loan application data.

## Project Overview

The goal of this project is to evaluate various clustering algorithms to identify the best segmentation approach. The notebook systematically tests multiple clustering methods, tunes their hyperparameters, and compares their performance using multiple evaluation metrics.

## Evaluation Metrics

The following metrics are used to evaluate each clustering method:

- **Silhouette Score**: Measures how similar an object is to its own cluster compared to other clusters (higher is better)
- **Davies-Bouldin Score**: Average similarity ratio of clusters 
- **Calinski-Harabasz Score**: Ratio of between-clusters dispersion to within-cluster dispersion (higher is better)
- **AIC/BIC**: Information criteria for GMM 

## Key Findings

Based on the comprehensive testing:

1. **K-Means**: Easiest to tune and provided the most balanced results with well-distributed clusters
2. **DBSCAN**: Struggled with parameter tuning and produced imbalanced cluster distributions
3. **GMM (EM)**: Produced decent results but with uneven cluster sizes (2 major + 4 smaller clusters)
4. **Agglomerative Clustering**: Better than DBSCAN but still produced highly imbalanced clusters

**Overall Winner**: K-Means emerged as the most practical and balanced solution.
