# FIFA 20 Player Analysis and Clustering

## Project Overview
This project explores FIFA 20 player data using Python and machine learning. The main objective is to analyse player attributes and group players based on their football skills using the K-Means clustering algorithm.

## Dataset
- Dataset: FIFA 20 Player Dataset
- Original records: 18,278 players
- Original features: 104 columns
- The analysis focuses on six football skills.

## Project Workflow

1. Dataset loading and initial inspection
2. Data quality and missing-value analysis
3. Exploratory Data Analysis (EDA)
4. Numerical and categorical analysis
5. Distribution analysis using histograms and boxplots
6. Feature selection
7. Correlation analysis
8. Data scaling using StandardScaler
9. Elbow method for selecting the number of clusters
10. Silhouette score comparison
11. K-Means clustering
12. Cluster visualisation and interpretation

## Selected Features

The following six football attributes were selected for clustering:

- Pace
- Shooting
- Dribbling
- Passing
- Defending
- Physic

## Machine Learning Algorithm

**K-Means Clustering**

K-Means was used to group players with similar football skill characteristics.

The elbow method and silhouette score were used to evaluate the number of clusters.

Three clusters were selected based on the comparison performed in the analysis.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Key Learnings

- Learned how to explore and analyse real-world player data.
- Understood how to investigate missing values.
- Practised feature selection and standardisation.
- Learned how K-Means clustering groups similar observations.
- Understood how to evaluate and interpret clustering results.

## Conclusion

This project helped me understand how unsupervised machine learning can identify groups of football players based on their playing skills. The analysis produced three groups with different skill characteristics and provided practical experience with data analysis, visualisation and K-Means clustering.
