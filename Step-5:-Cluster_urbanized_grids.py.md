This script is used to cluster the sufficiently urbanized grids (i.e Urban and PeriUrban grids) of all districts.  

* **Execution Platform-** Any terminal with Python3 installed

***

* **Input-** The grid-level urban indicators are stored in the folder **Grid\_wise\_urban\_indicators/&lt;District\_Name&gt;** with each file named as **&lt;District\_Name&gt;\_urban\_indicators\_&lt;Year&gt;.csv**. The grid-level road indicators are fetched from the folder **Grid\_wise\_road\_indicators** with each district's filename as **&lt;District\_Name&gt;\_road\_indicators.csv**

***

* **Description-** In this script we cluster the urbanized grids of all districts together for the year 2019. Based on the visual interpretation of the clusters, each grid is labeled as the ClassI-ClassV grid based on its value of **#3-way intersections, #4-way intersections, walkability ratio, and urban extent**. 
Based on the cluster found using the data of 2019, the grids of 2016 are clustered by checking their distance from the centroids of the clusters previously found.
  * First merge the dataframes of both the road indicators and urban indicators and append the data of each district one after another.
  * **Agglomerative clustering** is performed only on the urbanized grids, i.e. the grids having grid-type either Urban or PeriUrban. A Dendrogram plot is used to visualize the clusters and determine the appropriate number of clusters.
  * Once the clusters are found, their **Boxplots** are used to interpret their meaning and assign relevant class-labels to them.

> It is to be noted that this script is completely based on manual interpretation of number of clusters and the label of clusters. The clustering using k-means clustering and Elbow plots did not render any concrete number of clusters which is why agglomerative clustering is opted.

***

* **Output-** The grid-wise complete information, including the class-label are stored in the directory file **Grid\_wise\_all\_indicators/&lt;District\_Name&gt;**. Each district's filename has the convention: **&lt;District\_Name&gt;\_&lt;Year&gt;\_all\_indicators.csv**.
