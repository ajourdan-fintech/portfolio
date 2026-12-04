# Can We Group Wines Based on Their Chemical Properties?

## The business question
Can wines be grouped into meaningful categories based on their chemical properties?

## The data
The dataset contained 176 wine samples from the same region in Italy, representing different cultivars. The analysis focused on Phenols and Flavanoids.

## What I did
I used K-means clustering in Python to group wines based on these two characteristics. I scaled the data and used an elbow plot to examine the appropriate number of clusters.

## What I found
The final model grouped the wines into 3 clusters. Each cluster represents wines with similar Phenol and Flavanoid levels.

## Why it matters
Clustering can help identify groups of wines with similar characteristics, making it easier to understand patterns and differences within the dataset.

## Tools
Python, pandas, matplotlib, seaborn, scikit-learn (KMeans, StandardScaler)

👉 [See my full notebook] (https://github.com/ajourdan-fintech/portfolio/blob/main/projects/Project%205%20(4).ipynb)

