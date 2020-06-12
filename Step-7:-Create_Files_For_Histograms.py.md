This script is used to create data files using which the histograms can be created which have been published in the final paper.

* **Execution Platform-** Any terminal with Python3 installed

***

* **Input-** All grid-level urban indicators are stored in the folder **Grid\_wise\_all\_indicators/&lt;District\_Name&gt;**. Each district's filename has the convention: **&lt;District\_Name&gt;\_&lt;Year&gt;\_all\_indicators.csv**. A reference figure to identify background pixels is taken from directory **CBU\_CNBU\_Changing\_Maps** with each district's image name as **&lt;District\_Name&gt;\_CBU\_CNBU\_Changing.png**


***

* **Description-** In this script, different results generated previously are used to compile data files with results from which the histograms are created in the main paper. These histograms were created using Google Sheets. These csv files can be processed using matplotlib codes too.

  * Percentage of urban/periurban/rural pixels are found using the map visualizations stored in the directory path- **"Visualization\_Results/U\_PU\_R\_maps/&lt;District\_Name&gt;/&lt;District\_Name&gt;\_U\_PU\_R\_colored\_prediction\_&lt;year&gt;.png"**. The color codes of pixels are used to get these percentages. These images are also used to compute the amount of rural area that has converted into urban/periurban. 

  * The percentage of C1-C5 grid classes are computed using the grid label stored in the input file for each grid of the district. The same input file is used to compute the percentage increase in the density of these classes from 2016-2019.

  * The transition matrix of the C1-C5 grids are simply created using **crosstab functionality of pandas dataframe**
 
***

* **Output-** All the datafiles are stored as csv files in the directory **Visualization\_Results/Files\_for\_histograms**. The names of different files inside this directory are-
  * **District\_level\_grid\_class\_densities.csv-** These are density of C1-C5 classes in each district
  * **District\_level\_urban\_densities.csv-** These are percentage of urban/periurban/rural pixels in both 2016 and 2019/
  * **Increase\_In\_Class\_Density.csv-** This is the increase in the class density of C1-C5 grids from 2016 to 2019.

> The remaining outputs are displayed on the terminal.