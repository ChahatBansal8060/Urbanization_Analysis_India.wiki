This script is used to process the OSM data to compute road-based indicators for each district. These indicators are computed at the grid-level for each district.

* **Execution Platform-** Any terminal with Python3 installed

***

* **Input-** The minimum and maximum latitude and longitude values of each district stored in an excel file named **district\_coordinates.csv**. In addition to this, the processed OSM data is found in the folder named **Processed\_OSM\_data** with each district's OSM file named **processed\_&lt;District\_Name&gt;.osm**.

***

* **Description-** In this script we first construct an adjacency list corresponding to all edges in the district. These edges are recognized by the consecutive &lt;nd&gt; tags in each of the way component. Then, we create a node\_information\_map which stores the coordinates (latitude, longitude) of each node against its node id. Now, each district is divided into grids of 0.01-degree longitude and latitude value.
For each of these grids we compute the following 4 road indicators:
    * **Number of 3-way intersections:** To compute this, an adjacency list is created for each grid. Then, for all the nodes lying within the grid, their degree is computed (its length in adjacency list). The nodes with degree 3 represent 3-way intersections in that grid.
    * **Number of 4-way intersections:** To compute this, an adjacency list is created for each grid. Then, for all the nodes lying within the grid, their degree is computed (its length in adjacency list). The nodes with degree 4 represent 4-way intersections in that grid.
    * **Road length:** To compute the total road length of each grid, we use the Haversine formula to find the distance between 2 coordinates on Earth. For each edge lying completely within the grid, the formula is directly used. For the edges lying partially within the grid, they are interpolated to the bounding box of the grid, and then the Haversine formula is used to get the length of the road lying within the grid. The sum of the length of each edge is the final computed road length for each grid.
    * **Walkability Ratio:** To compute the walkability ratio for a particular grid, its 8-connectivity grids are also taken into account. An adjacency matrix is created for all the edges lying completely within this neighboring bounding box. We generate 200 random pairs of coordinate points lying within the target grid. The distance between these points using Haversine formula is known as **Beeline distance**. Then, for each of these points, the nearest node in the OSM data is found. Dijkstra algorithm is used to compute the shortest distance between these nodes. This shorted distance in addition to the distance between points and their nearest nodes is known as **Shortest path**. The Walkability ratio is computed as the ratio of Beeline distance and shortest path. 
The average of walkability ratio of 200 random pairs is the final walkability ratio of the target grid.

All the 4 road-based parameters are dumped to an excel file against their grid number which increases from bottom left to the top.

> It is important to note that, as done by the OSM data, the longitude values represent the x-axis and the latitude values represent the y-axis

***

* **Output-** The grid-wise road indicators are stored in the directory name **Grid\_wise\_road\_indicators**. Each district's filename has the convention: **&lt;District\_Name&gt;\_road\_indicators.csv**.
