* **Execution Platform-** Any terminal with Python3 installed

***

* **Input-** The png images of the final land-cover predictions made using the classifiers of [IndiaSat](https://github.com/ChahatBansal8060/IndiaSat) project. These images are stored in the directory Landcover\_Predictions\_Using\_IndiaSat and the predictions against each district are stored at &lt;DistrictName&gt;/&lt;DistrictName&gt;\_prediction\_&lt;Year&gt;.png

***

* **Description-** This script is used to convert the pixel-level landcover mapping of 4 classes (green, water, builtup, and barren land) into 2 superclasses- Built-up (BU) and Non-built-up (NBU). The land-cover classes like green, water, and barren land are categorized as NBU. 
This is done because built-up pixels are an indication of human activity in an area and thus act as a proxy to urbanization. For better image visualization, the background pixels are given label (0), BU pixels are assigned value 65 (1*65), and finally NBU are assigned value 130 (2*65).

***

* **Output-** The results of this script are stored in the directory BU\_NBU\_maps and for each district these image mappings are stored in &lt;DistrictName&gt;/&lt;DistrictName&gt;\_BU\_NBU\_&lt;Year&gt;.png 