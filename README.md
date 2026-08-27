# Customer Segmentation using K-Means Clustering

## Project Overview

Customer segmentation is the process of dividing customers into meaningful groups based on their demographic and purchasing behavior.

This project uses Exploratory Data Analysis (EDA), feature selection, feature scaling, K-Means clustering, cluster profiling, and PCA to identify different customer segments.

An interactive Power BI dashboard is also created to visualize customer segments and their characteristics.

## Objectives

- Analyze customer demographic and spending behavior.
- Clean and preprocess the customer dataset.
- Perform exploratory data analysis.
- Analyze gender, age, income, and spending.
- Identify important features for customer segmentation.
- Scale the selected features.
- Determine the optimal number of clusters.
- Apply K-Means clustering.
- Evaluate clusters using the Elbow Method and Silhouette Score.
- Visualize customer clusters.
- Analyze cluster centers.
- Profile customer segments.
- Assign meaningful names to the clusters.
- Apply PCA for dimensionality reduction.
- Generate business insights and recommendations.
- Create an interactive Power BI dashboard.

## Project Workflow

Dataset Loading
↓
Data Cleaning
↓
Missing Value Analysis
↓
Duplicate Analysis
↓
Exploratory Data Analysis
↓
Gender Analysis
↓
Age Analysis
↓
Income Analysis
↓
Spending Analysis
↓
Correlation Analysis
↓
Feature Selection
↓
Feature Scaling
↓
Elbow Method
↓
Silhouette Score
↓
K-Means Clustering
↓
Cluster Visualization
↓
Cluster Centers
↓
Cluster Profiling
↓
Segment Naming
↓
PCA
↓
Business Insights
↓
Recommendations
↓
Conclusion
↓
Future Scope

## Dataset

The dataset contains customer demographic and spending-related information.

Main attributes include:

- Customer ID
- Gender
- Age
- Annual Income
- Spending Score

The dataset is cleaned and preprocessed before applying the clustering algorithm.

## Data Cleaning

The following data preprocessing steps are performed:

- Checking dataset shape
- Checking data types
- Missing value analysis
- Duplicate analysis
- Handling missing values
- Checking outliers
- Feature selection
- Feature scaling

## Exploratory Data Analysis

EDA is performed to understand customer characteristics and purchasing behavior.

The analysis includes:

### Gender Analysis

Analysis of customer distribution and spending behavior based on gender.

### Age Analysis

Analysis of customer age distribution and spending patterns.

### Income Analysis

Analysis of annual income and its relationship with customer spending.

### Spending Analysis

Analysis of customer spending scores and identification of different spending patterns.

### Correlation Analysis

Correlation analysis is performed to understand relationships between numerical variables and identify useful features for clustering.

## Feature Selection

Relevant demographic and behavioral features are selected based on:

- Business relevance
- Exploratory analysis
- Correlation analysis
- Suitability for clustering

## Feature Scaling

Numerical features are scaled before applying K-Means clustering.

StandardScaler from Scikit-learn is used to standardize the selected features.

## Elbow Method

The Elbow Method is used to determine a suitable number of clusters by analyzing the inertia values for different values of K.

## Silhouette Score

The Silhouette Score is used to evaluate the quality of the clusters.

A higher Silhouette Score generally indicates better-defined and better-separated clusters.

## K-Means Clustering

K-Means clustering is applied to group customers with similar demographic and spending characteristics.

Each customer is assigned to a cluster based on similarity to the cluster centroid.

## Cluster Visualization

The identified clusters are visualized using different demographic and behavioral features.

The visualizations help understand differences between customer groups based on:

- Age
- Annual Income
- Spending Score
- Other selected features

## Cluster Centers

Cluster centers are analyzed to understand the average characteristics of customers belonging to each cluster.

## Cluster Profiling

Each cluster is profiled based on:

- Number of customers
- Average age
- Average annual income
- Average spending score
- Other relevant characteristics

## Segment Naming

The clusters are assigned meaningful business names based on their characteristics.

Examples include:

- High-Value Customers
- Careful Spenders
- Budget Customers
- Potential Customers
- Moderate Customers

The final segment names are based on the actual cluster profiles obtained from the dataset.

## PCA

Principal Component Analysis (PCA) is used for dimensionality reduction.

The first two principal components are used to visualize customer clusters in a two-dimensional space.

## Business Insights

The customer segmentation analysis helps businesses:

- Identify high-value customers.
- Understand customer spending behavior.
- Identify potential high-spending customers.
- Develop personalized marketing campaigns.
- Improve customer retention.
- Target customers with relevant offers.
- Allocate marketing resources effectively.

## Recommendations

### High-Value Customers

- Provide loyalty rewards.
- Offer premium products and services.
- Provide personalized offers.

### High-Income and Lower-Spending Customers

- Provide targeted promotions.
- Recommend relevant products.
- Use personalized discounts to increase engagement.

### Lower-Income and Lower-Spending Customers

- Offer budget-friendly products.
- Provide discounts and value bundles.
- Use cost-effective marketing campaigns.

### High-Spending Potential Customers

- Introduce loyalty programs.
- Provide personalized recommendations.
- Encourage repeat purchases.

## Power BI Dashboard

An interactive Power BI dashboard is created to visualize the customer segmentation results.

The dashboard includes:

- Total Customers
- Average Income
- Average Spending Score
- Customer Segments
- Gender Distribution
- Age Distribution
- Income Analysis
- Spending Analysis
- Cluster Distribution
- Segment-level analysis

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Power BI
- Git
- GitHub

## Machine Learning Techniques

- Feature Scaling
- K-Means Clustering
- Elbow Method
- Silhouette Score
- Principal Component Analysis (PCA)

## Project Structure

Customer-Segmentation-KMeans/
│
├── Customer_Segmentation_KMeans.ipynb
├── customer_segments.csv
├── Customer_Segmentation_Dashboard.pbix
├── Customer_Segmentation_Report.pdf
├── README.md
│
└── Dataset/
    └── customer_dataset.csv

## Project Deliverables

- Customer_Segmentation_KMeans.ipynb
- customer_segments.csv
- Power BI Dashboard (.pbix)
- Project Report (.pdf)
- GitHub Repository

## Future Scope

The project can be extended by:

- Applying DBSCAN clustering.
- Applying Hierarchical Clustering.
- Using larger real-world customer datasets.
- Incorporating customer purchase history.
- Adding Customer Lifetime Value analysis.
- Developing customer churn prediction.
- Building recommendation systems.
- Automating customer segmentation.
- Integrating real-time business data.
- Developing advanced Power BI dashboards.

## Conclusion

This project demonstrates how K-Means clustering can be used to identify meaningful customer segments based on demographic and spending characteristics.

Through data cleaning, EDA, feature selection, scaling, clustering, PCA, and cluster profiling, customers are grouped based on similar characteristics.

The identified customer segments can help businesses develop targeted marketing strategies, personalized offers, customer retention strategies, and better business decisions.

## Author

Bhanu Tejaswi

B.Tech – Computer Science and Engineering  
Data Science Specialization  
SRM Institute of Science and Technology
