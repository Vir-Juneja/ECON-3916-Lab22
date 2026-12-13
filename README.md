# **Clustering Economies with K-Means**

## **Objective**

I used K-Means clustering to group countries based on their development indicators and compared the resulting clusters with the World Bank's income groups.

## **Methodology**

- I downloaded 10 World Bank development indicators and kept [YOUR VALUE] countries.
- I filled missing Gini values using the median, which accounted for [YOUR VALUE]% of the Gini values.
- I standardized the indicators using StandardScaler so that differences in measurement scales would not disproportionately influence the clustering.
- I fitted a K-Means model with K=4 and examined the resulting cluster sizes.
- I compared K values from 2 to 10 using silhouette scores to determine the best number of clusters.
- I used Principal Component Analysis (PCA) to visualize the clusters on two principal components.
- I compared the resulting clusters with the World Bank's income groups.
- I wrote my own AI prompt to generate a function that selects K based on silhouette scores, went through [YOUR VALUE] rounds, and checked its output against my calculations.

## **Key Findings**

- My K-Means model with K=4 produced clusters of [YOUR VALUE] countries.
- The highest silhouette score was [YOUR VALUE] at K=[YOUR VALUE], compared with [YOUR VALUE] at K=4.
- The two principal components retained [YOUR VALUE]% of the total variance in the standardized indicators.
- My comparison between the clusters and the World Bank's income groups showed [YOUR RESULT].
- When I checked the AI-generated function against my own calculations, I found [YOUR RESULT].
- I learned how standardization affects clustering, how silhouette scores help select the number of clusters, and how PCA can visualize patterns in multidimensional data.
