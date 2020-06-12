This script is used to visualize the grid-level results of previous scripts.  

* **Execution Platform-** Any terminal with Python3 installed

***

* **Input-** All grid-level urban indicators are stored in the folder **Grid\_wise\_all\_indicators/&lt;District\_Name&gt;**. Each district's filename has the convention: **&lt;District\_Name&gt;\_&lt;Year&gt;\_all\_indicators.csv**. A reference figure to identify background pixels is taken from directory **CBU\_CNBU\_Changing\_Maps** with each district's image name as **&lt;District\_Name&gt;\_CBU\_CNBU\_Changing.png**


***

* **Description-** In this script, the background pixels remain black. For non-background pixels, their grid number is identified and a color is associated with it depending on the type of grid. The images are padded as done before to completely fit the 0.01x0.01 grids.
In this script we create 2-types of visualizations-
  * **Class-label of each grid**: ClassI-ClassV are associated with different colors as per their interpretation.
  * **Grid-type of each grid**: Grid type includes Urban, PeriUrban and Rural. They depict the urban extent of each district.

> To plot the geocoordinate heatmaps of road-length of each grid, use the [Heatmapper.ca](http://www.heatmapper.ca/) website. Click on [Geocoordinate](http://www.heatmapper.ca/geocoordinate/) and upload the csv file in desired format. Extract the coordinate values of each grid from the input file and store the Road_length as value. Upload the csv file in this format to get the desired heatmap of each district.

***

* **Output-** All the visualizations are stored in the directory named **Visualization\_Results**. The class-wise grid visualizations are stored in the folder **Class\_wise\_grid\_maps/&lt;District\_Name&gt;** with each filename as **&lt;District\_Name&gt;\_grid\_classes\_&lt;Year&gt;.png**.
The grid-type visualizations are stored in the folder named **Grid\_type\_maps/&lt;District\_Name&gt;** with each filename as **&lt;District\_Name&gt;\_grid\_types\_&lt;Year&gt;.png**.
The grid-wise complete information, including the class-label are stored in the directory file **Grid\_wise\_all\_indicators/&lt;District\_Name&gt;**. Each district's filename has the convention: **&lt;District\_Name&gt;\_&lt;Year&gt;\_all\_indicators.csv**.
