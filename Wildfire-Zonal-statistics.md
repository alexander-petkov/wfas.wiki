## Overview

The Wildfire Zonal Statistics WPS is intended for calculating raster statistics for user-specified zonal perimeters.

Currently, the raster datasets currently are Elevation, Landform, and Slope.

The calculated statistics for each raster are:

* Raster value at fire origin 
* Minimum, maximum, mean, and median values within the polygon.
* A histogram of raster values within the polygon. The histogram can be binned and calculated as percentages of total pixel count with optional input parameters (see below). The rasters, for which statistics are compiled, are:

     --Elevation

     --Landform

     --Slope

     --ERC Percentile (optional)

     --BI Percentile (optional)

     --Fire Danger Index (optional)

There are 2 versions of generating these zonal statistics--one is a Python script, and the other is developed in Java, and deployed as a Geoserver WPS. 

### 1. Python script

The Python script can be accessed through [https://wfas.firenet.gov:4443/cgi-bin/zonal_stats.py](https://wfas.firenet.gov:4443/cgi-bin/zonal_stats.py)

It takes as input 3 parameters:
1. _**zoneurl**_ (mandatory): A link to a geojson resource with a polygon geometry type, and _**latitude**_ & _**longitude**_ parameters for the fire origin.
2. _**bins**_ (optional): An integer with the number of bins for the histogram. If this optional input is omitted, a count for each pixel value is returned. If the number of bins exceeds the number of unique pixel values, the histogram contains counts for each pixel value. 
3. _**percent**_ (optional, default **false**): Boolean value (true/false). If _**percent**_ is set to **true**, the histogram returns percentages for each unique pixel value. 
4. _**erc**_ (optional,default **false**) Boolean value (true/false). If set to **true**, statistics are computed for each ERC raster for days 1-7.
5. _**bi**_ (optional,default **false**) Boolean value (true/false). If set to **true**, statistics are computed for each BI raster for days 1-7.
6. _**sfdi**_ (optional,default **false**) Boolean value (true/false). If set to **true**, statistics are computed for each Fire Danger raster for days 1-7.

A complete request is as follows:

https://wfas.firenet.gov:4443/cgi-bin/zonal_stats.py?zoneurl=http://wfas.net/tmp/Incident_Perimeters_2022_Nat.geojson&bins=5&percent=true

![Screenshot from 2022-08-05 05-57-41](https://user-images.githubusercontent.com/39599557/183433176-197e56a3-1b01-4800-bdbd-77a514ab092a.png)

Currently, the script computes statistics for CONUS,South America, and North Africa. 
New regions can be added in  [regions.py](https://github.com/alexander-petkov/wfas/blob/master/bin/regions.py)

Example request for CONUS:

https://wfas.firenet.gov:4443/cgi-bin/zonal_stats.py?zoneurl=http://wfas.net/tmp/Incident_Perimeters_2022_Nat.geojson&bins=5&percent=true

Example request for South America with ERC, BI, and SFDI included:

https://wfas.firenet.gov:4443/cgi-bin/zonal_stats.py?zoneurl=http://wfas.net/tmp/sa_buffered_points.geojson&bins=5&erc=true&bi=true&sfdi=true

Example request for North Africa:

https://wfas.firenet.gov:4443/cgi-bin/zonal_stats.py?zoneurl=http://wfas.net/data/jujura.geojson&bins=5&percent=true