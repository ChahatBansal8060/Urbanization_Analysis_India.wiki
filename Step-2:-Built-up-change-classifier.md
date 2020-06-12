In this step, we detect the change in the built-up (BU) status of pixels between 2016 and 2019. This is an additional smoothing mechanism over the temporal correction performed in the [IndiaSat project](https://github.com/ChahatBansal8060/IndiaSat). The pixels which remain BU from 2016 till 2019 are called **Constantly_built_up (CBU)**, the ones remaining NBU through all years are called **Constantly_non_built_up (CNBU)**, and finally the pixels which convert from NBU to BU through the years are called **Changing**.

To determine these three types of pixel, following scripts are executed in order-
1) Linear\_regression\_on\_pixels.py
2) Change\_classifier.py
3) Test\_accuracy\_change\_classifier.py

Let's walk through the details of each script.

# Linear\_regression\_on\_pixels.py
* **Execution Platform-** Any terminal with Python3 installed

***

* **Input-** The pixel-wise BU/NBU mapping of district png images as created in [[Step 1|Step 1: compressClasses_to_BU_NBU.py]]. For each district, these images are found at the directory path BU\_NBU\_maps/&lt;District\_Name&gt;. Each file at this path has the naming convention &lt;District\_Name&gt;\_BU\_NBU\_&lt;Year&gt;.png

***

* **Description-** In this script we apply linear regression on the values of a particular pixel over different years. The intuition is that a well fit regression line with minimum cost value (mean squared error) corresponds to non-changing pixel (i.e. either CBU or CNBU). However, a higher cost indicates changing pixel due to the variation in their label values. Each pixel has its own regression line which fits its temporal values. In this script we record the cost value of each pixel for every district.

Before applying linear regression, the value of each pixel is converted into [1,25] using two successive filters- convolution filter followed by gaussian filter. The parameters of both these filters are the hyper-parameters of this script and their values are determined by hit-and-trial efforts. Before applying these filters, the background and BU pixels are re-labelled as 0 and NBU as 1. After the image is smoothed using these filters, the background pixels are removed and the 2D array is flattened for further processing.

The **smoothing of boundary pixels** of a district are compromised by the effect of background pixels (having value 0). For this reason, next, we remove these boundary pixels from further analysis of linear regression. This is done using a 3x3 kernel and another convolution filter is applied. For this purpose each background pixel is represented by label 0 and BU/NBU pixels are represented by label 1. All the interior and non-boundary pixels of the image will have a mask of 9 resulting from convolution using this 3x3 filter. 

For each, non-background, and non-boundary pixel, a regression line is fitted on its value over different years and its cost value (mean squared error) is recorded.       

***

* **Output-** The cost array corresponding to each district is stored in the directory path **Cost\_results\_from\_Regression/&lt;District\_Name&gt;**. The cost array is stored by the naming convention &lt;District\_Name&gt;\_regression\_cost\_array.txt and a CDF plot is also stored by the filename &lt;District\_Name&gt;\_linear\_regression\_cdf.png


# Change\_classifier.py
* **Execution Platform-** Any terminal with Python3 installed

***

* **Input-** The cost array stored for the non-background and non-boundary pixels of each district as created in the previous script. The path for this file is: **Cost\_results\_from\_Regression/&lt;District\_Name&gt;** and the file is stored as &lt;District\_Name&gt;\_regression\_cost\_array.txt

***

* **Description-** In this script, the primary aim is to determine a threshold on the cost value (MSE) which determines if a pixel is constant over the years (CBU or CNBU) or it changes over the years (Changing). For this purpose, a smooth spline is fitted over the CDF plot of the cost values. This spline is further smoothed using the convolution filter and eventually, a double derivative is computed to find the point of local minima. 
A value of 2 is added to this local minima to obtain the threshold cost value. 
> This value of 2 is experimental and is decided by a hit and trial method. 

All the pixels with their MSE value below the threshold are considered constant and the ones above it are taken as changing. Since the temporal correction in IndiaSat project works the best on intermediate years, we choose 2017 as the base year to decide on the final label of each pixel. The constant pixels which are BU in 2017 are considered CBU and the ones which are NBU in 2017 are labeled as CNBU. The changing pixels are the ones which are NBU in 2016 and eventually become BU in 2019.        

***

* **Output-** The CBU/CNBU/Changing maps of each district are stored in the directory: **CBU\_CNBU\_Changing\_Maps** with each district image as &lt;District\_Name&gt;\_CBU\_CNBU\_Changing.png 


# Test\_accuracy\_change\_classifier.py
* **Execution Platform-** Any terminal with Python3 installed

***

* **Input-** The CBU/CNBU/Changing map of Gurgaon district stored in the directory: **CBU\_CNBU\_Changing\_Maps** with image name as **Gurgaon\_CBU\_CNBU\_Changing.png**. Gurgaon's image is used because the groundtruth has been manually created for this district (as of now). In addition to the predicted CBU/CNBU/Changing map, the groundtruth is taken from the CSV file named: **change\_classifier\_groundtruth\_gurgaon.csv**

***

* **Description-** In this script, the manually created pixel points are read from the ground-truth file and their value (CBU/CNBU/Changing) is compared against the predicted values stored in the png image of CBU\_CNBU\_Changing\_Map. The pixels are matched using their row and column index (also available in the groundtruth). The confusion matrix is created and the precision and recall values are recorded for each label.

***

* **Output-** The output is displayed on the terminal. It can be written to any other file as per convenience.
