# Fraud Detection in Unlabeled Transaction Data

**Author:** Abraham Ighalo - Data Engineering & Analytics

## Executive Summary

This project develops a comprehensive anomaly detection framework for identifying fraudulent patterns in loyalty program transactions using unsupervised machine learning techniques. By analyzing unlabeled transaction data, the system automatically flags suspicious activities that could indicate fraud, abuse, or system manipulation without requiring pre-classified training examples.

## Problem Statement

Loyalty and promotional systems are increasingly vulnerable to sophisticated fraud schemes including account takeovers, point farming, and coordinated abuse patterns. Traditional rule-based detection methods fail to identify novel attack vectors, while supervised approaches require extensive labeled fraud examples that are costly and time-intensive to obtain.

## Dataset

- **Source:** E-commerce transaction data (2019-Oct_2.csv)
- **Size:** 5,000 transaction records
- **Features:** 9 columns including event_time, event_type, product_id, category_id, category_code, brand, price, user_id, user_session
- **Missing Data:** 1,605 null values in category_code, 742 null values in brand

## Methodology

### 1. Statistical Methods

#### Z-Score Analysis
- **Threshold:** 3.5 standard deviations
- **Method:** Identifies outliers based on distance from mean
- **Limitation:** Sensitive to skewed data distributions

#### Modified Z-Score Analysis  
- **Threshold:** 3.5 median absolute deviations
- **Method:** Uses median and median absolute deviation (MAD) for robustness
- **Advantage:** More resilient to skewed distributions than standard Z-score

### 2. Machine Learning Algorithms

#### Isolation Forest
- **Parameters:** n_estimators=10, contamination=0.05
- **Approach:** Isolates anomalies by randomly selecting features and split values
- **Optimization:** Hyperparameter tuning using silhouette scores (tested n_estimators 1-120)

#### Local Outlier Factor (LOF)
- **Parameters:** n_neighbors=90, contamination=0.01
- **Approach:** Measures local density deviation of data points
- **Optimization:** Tested n_neighbors from 40-100 for optimal performance

#### One-Class SVM
- **Parameters:** nu=0.02, kernel="rbf", gamma="auto"
- **Approach:** Learns decision boundary around normal data points
- **Method:** Identifies outliers as points outside the learned boundary

#### DBSCAN
- **Parameters:** eps=0.3, min_samples=10
- **Approach:** Density-based clustering identifying noise points as anomalies
- **Preprocessing:** Applied PCA dimensionality reduction to 2 components

### 3. Feature Engineering

- **Temporal Features:** Converted event_time to datetime format
- **Categorical Encoding:** Label encoding for event_type and brand
- **Feature Scaling:** StandardScaler applied to numerical features
- **Selected Features:** event_type_encoded, brand_encoded, price

## Evaluation Metrics

### Clustering Quality Assessment

1. **Silhouette Score:** Measures cohesion and separation of clusters (range: -1 to 1, higher better)
2. **Davies-Bouldin Index:** Average similarity between clusters (lower better)  
3. **Calinski-Harabasz Index:** Ratio of between-cluster to within-cluster dispersion (higher better)

### Performance Results

| Algorithm | Silhouette Score | Davies-Bouldin Score | Calinski-Harabasz Index |
|-----------|------------------|---------------------|------------------------|
| **Isolation Forest** | **0.71** | 0.80 | **1,057** |
| DBSCAN | 0.64 | **0.74** | 1,044 |
| One-Class SVM | 0.59 | 1.56 | 315 |
| LOF | 0.48 | 1.23 | 113 |

## Key Findings

1. **Best Overall Performance:** Isolation Forest achieved the highest silhouette score (0.71) and Calinski-Harabasz index (1,057), indicating superior cluster separation and cohesion.

2. **Most Compact Clusters:** DBSCAN produced the lowest Davies-Bouldin score (0.74), suggesting the most compact and well-separated clusters.

3. **Hyperparameter Sensitivity:** Isolation Forest performance peaked at n_estimators=41 with silhouette score of 0.7072.

4. **Feature Importance:** Price emerged as the primary discriminating feature for anomaly detection across all algorithms.

## Impact and Benefits

### Business Impact
- **Automated Fraud Detection:** Eliminates need for manually labeled training data
- **Novel Pattern Recognition:** Identifies previously unknown fraud patterns that rule-based systems miss
- **Cost Reduction:** Reduces manual review overhead by pre-filtering suspicious transactions

## Technical Implementation


### Key Components
1. **Data Processing Pipeline:** Polars for efficient data manipulation
2. **Feature Engineering:** Label encoding and standardization
3. **Model Training:** Multiple unsupervised algorithms with hyperparameter tuning  
4. **Evaluation Framework:** Comprehensive clustering metrics
5. **Visualization:** Interactive plots and performance comparisons

## Limitations with ths project

- **Single Feature Focus:** Primary analysis concentrated on price-based anomalies
- **Limited Temporal Analysis:** Time-based patterns not fully exploited
- **Threshold Sensitivity:** Performance depends on contamination parameter tuning
- **Validation Challenges:** No ground truth labels for accuracy assessment

## Future Enhancements
- **Deep Learning Integration:** Convolutional and Variational Autoencoders
- **Temporal Pattern Analysis:** Time-series anomaly detection
- **Multi-dimensional Features:** Incorporation of user behavior patterns
- **Real-time Processing:** Stream processing for live fraud detection
