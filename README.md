# Customer Segmentation Project

Segmenting customers by behaviour and demographics using K-Means clustering (Python, scikit-learn).

## Files
- `Customer_Segmentation.ipynb`: full analysis with outputs and charts
- `customer_data.csv`: sample customer dataset (500 rows)
- `customer_segments.csv`: dataset with the assigned segment for each customer

## Approach
1. Explore and clean the data (missing values, duplicates, distributions, correlations)
2. Standardize features (Age, Income, Spending Score, Purchase Frequency, Avg Order Value)
3. Choose k using the Elbow method and Silhouette score (k = 4)
4. Fit K-Means and visualize segments with PCA and scatter plots
5. Profile each segment and suggest targeted marketing actions

## Segments
Premium Big Spenders, Affluent Savers, Young Trendy Shoppers, Budget Conscious

## Tools
Python, pandas, NumPy, scikit-learn, matplotlib, seaborn
