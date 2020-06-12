In this step, we download the Open Street Maps (OSM) data and process it to extract the components corresponding to the road network for each district.

To do so, the following two scripts are executed in order-
1) Download\_OSM\_data.py
2) Extract\_Roads\_From\_OSM.py

Let's walk through the details of each script.

# Download\_OSM\_data.py
* **Execution Platform-** Any terminal with Python3 installed

***

* **Input-** The minimum and maximum latitude and longitude values of each district stored in a csv file named **district\_coordinates.csv**

***

* **Description-** In this script we use Overpass API to download the OSM data of each district against the values of its bounding box as fetched from the input file. The completeness of downloaded OSM data is ensured by checking the presence of &lt;/osm&gt; tag at the end of the downloaded file. 

***

* **Output-** The downloaded OSM files are stored in the directory name **Raw\_OSM\_data**. Each district's filename has the convention: **&lt;District\_Name&gt;.osm**. The already downloaded OSM data for 7 districts Bangalore, Chennai, Delhi, Gurgaon, Hyderabad, Kolkata, and Mumbai can be downloaded from the google drive link- 


# Extract\_Roads\_From\_OSM.py
* **Execution Platform-** Any terminal with Python3 installed

***

* **Input-** The raw OSM data stored by the folder name **Raw\_OSM\_data**, where each district's file is named **&lt;District\_Name&gt;.osm**.

***

* **Description-** In this script, the lxml python library is used to iteratively ingest the XML file and find the **way** and **node** components of OSM data associated with the road information. In OSM data, the ways with the tag of **highway** indicate roads. For this purpose, we first find all the ways with tag highway and then we iterate over all the nodes referred to in these ways. The ways refer to these nodes using <nd> tag. 
All these ways and nodes are written to a new XML file for further processing. 

> Even the iterative parsing of raw XML files reads the entire file in the RAM. For this reason, the bigger districts like Bangalore might require extra memory space and thus it is recommended to execute this script for one district at a time.  

***

* **Output-** The processed OSM files are stored in the directory name **Processed\_OSM\_data**. Each district's filename has the convention: **processed\_&lt;District\_Name&gt;.osm**. This folder is available as a zipped file in this git repository. It should be unzipped after downloading for further processing.
 
