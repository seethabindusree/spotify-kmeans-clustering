Spotify Recommendation System using K-Means Clustering
**OVERVEIW**
This project builds a music recommendation system using K-Means clustering on Spotify audio features.
It groups similar songs into clusters and recommends songs based on feature similarity.

**OBJECTIVE**
- Perform data preprocessing on Spotify dataset
- Analyze and visualize feature distributions
- Identify relationships using correlation matrix
- Apply K-Means clustering to group songs
- Build a recommendation system based on clusters

**DATASET**
The dataset contains Spotify track information and audio features such as:
- Danceability
- Energy
- Loudness
- Speechiness
- Acousticness
- Instrumentalness
- Liveness
- Valence
- Tempo
- Playlist Genre
- Playlist Name

**WORKFLOW**
1. Data Preprocessing
- Removed missing values
- Removed duplicate records
- Selected relevant numerical features
- Standardized features using scaling

2. Data Visualization
- Histograms to understand feature distribution
- Boxplots to detect outliers
- Heatmap for correlation analysis

3. Correlation Analysis
- Identified relationships between features
- Observed strong correlation between energy and loudness
- Observed negative correlation between acousticness and energy

4. Clustering (K-Means)
- Used Elbow Method to determine optimal clusters
- Applied K-Means algorithm
- Assigned cluster labels to each song

5. Cluster Visualization
- Used PCA (Principal Component Analysis)
- Reduced data to 2D for visualization
- Plotted clusters for better understanding

6. Cluster Analysis
- Analyzed average feature values for each cluster
- Interpreted clusters as different music types

7. Recommendation System
- Songs in the same cluster are considered similar
- Recommends songs based on cluster membership

**OUTPUT**
- Visual plots (histograms, boxplots, heatmap)
- Elbow method graph
- Cluster visualization using PCA
- Clustered dataset saved as CSV
- Sample song recommendations

 If you like this project
Give it a ⭐ on GitHub!
